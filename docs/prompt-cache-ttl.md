# Prompt 快取續命與 TTL 分層（研究筆記）

本文記錄一次關於「5 分鐘快取快過期時，自動送一個無意義的 token 續命」的討論結論，以及 Hermes 的實際做法，供後續實作參考。

狀態：尚未實作，只有結論與方向。

---

## 1. 問題

Judge 目前全程開 prompt cache（`src/providers/anthropic-messages.ts`），TTL 是 Anthropic 預設的 5 分鐘。

痛點：長對話中只要離開超過 5 分鐘，快取過期，回來第一則訊息要把整個上下文重新寫入，付全額寫入價。

原始提案：背景計時器每 5 分鐘發一次 max_tokens=1 的請求，讓快取一直續命。

---

## 2. 價格（Opus 5，每 1M token，取自 litellm 價格表）

| 項目 | 價格 | 倍率 |
|---|---|---|
| 輸入（不快取） | $5 | 1x |
| 快取寫入 5m | $6.25 | 1.25x |
| 快取寫入 1h | $10 | 2x |
| 快取讀取 | $0.5 | 0.1x |
| 輸出 | $25 | 5x |

重點澄清（討論中犯過的錯）：

- 快取寫入價**已經包含**輸入，不是「輸入 + 寫入」兩筆。
- miss 一次的代價 = C × (6.25 − 0.5) = C × 5.75 /M，其中 C 是上下文 token 數。
- 1h 的溢價是 (10 − 6.25) = 3.75 /M，而且**每次寫入都要付**，不是一個 session 只付一次。

---

## 3. 純續命（5m）的數學

- miss 代價 = C × 5.75
- 續命一次 = C × 0.5（讀整個上下文）
- 回本次數 = 5.75 / 0.5 = 11.5 次 ≈ 57 分鐘

C 在相除時消掉，所以**平衡點與上下文大小無關**，永遠是約 57 分鐘。上下文大小只影響金額絕對值，不影響決策。

結論：空檔 < 57 分鐘，續命贏「什麼都不做」；超過就虧。

### 三方案比較（C = 90 萬，離開 30 分鐘）

| 方案 | 這次空檔多付 |
|---|---|
| 續命（6 次 ping） | $2.70 |
| 1h 快取 | $3.375（分攤在之前每輪寫入） |
| 什麼都不做 | $5.175 |

但 1h 的 $3.375 保護**整天所有空檔**，續命的 $2.70 只保護這一次。一天離開超過 1.25 次，1h 就贏。

### 保費 vs 理賠問題

1h 快取的回本門檻：3.75 / 5.75 ≈ 65%。
也就是要有 65% 以上的 session 真的會 miss，無條件開 1h 才划算。

用戶的實際情況（一天 10 個 session，只有 3 個會被長時間中斷 = 30%），無條件開 1h 是虧的。這是無條件 1h 的致命傷。

---

## 4. Hermes 的做法

來源：NousResearch/hermes-agent，`website/docs/user-guide/configuration.md`，
程式在 `agent/prompt_cache_lifecycle/`（`warmer.py` 控制器、`economics.py` 算帳、`tier.py` 分層、`edge.py`、`replay.py`）與 `agent/prompt_cache_clock.py`（唯一的 TTL 來源）。

核心洞見：**1h 與續命不是二選一，1h 是讓續命變划算的前提。**

### 4.1 cache_ttl: auto（分層）

- session 從 `5m` 開始。
- 遇到第一次「超過 5 分鐘的暫停」後的那則訊息，升級成 `1h`，之後整個 session 維持 `1h`。
- 壓縮、gateway 重載對話都維持 1h；`/new` 回到 5m。

為什麼聰明：

- 那則訊息反正已經 miss 了，升級不會打斷任何熱快取（零成本切換）。
- 從不暫停的對話永遠不付 1h 溢價。
- **只對「已經證明會被中斷」的 session 付保費**，直接解掉第 3 節的 65% 門檻問題。

官方數據：互動 session 的快取寫入帳單降低約 40%。

機器節奏的 session（subagent、cron、一次性、webhook、API server）一律留在 5m，不升級。

### 4.2 續命時機（1h 讓 ping 變便宜 10 倍）

在生命週期的 5/6 處發一次 keep-alive：

- 5m 快取 → 第 4 分 10 秒
- 30m 自動快取 → 第 25 分
- 1h 快取 → 第 50 分

同樣保護一小時：5m 要 12 次 ping，1h 只要 1 次。這是整個方案的關鍵。

keep-alive 的做法：重送上一個請求，output cap 設成模型接受的最小值（1 token；GPT-5／o 系列是 16）。不加進對話，模型看不到。

### 4.3 次數上限

- 閒置時：每則用戶訊息最多 3 次 keep-alive。1h 的話是 50 / 100 / 150 分，涵蓋近 3 小時，只花 3 次讀取。
- 工具執行中：無次數限制，只受金錢上限約束（因為模型必定會再發請求，穩賺）。上限是「一次工具等待的所有 keep-alive 加起來不得超過它擋下的那一次完整重送」。5m 約 12 次，1h 約 20 次，30m 自動快取約 10 次。兩者的額度分開計算。

### 4.4 每次都先算帳（economics）

送出前比較：這次的快取讀取 + 可能產生的 output（1 或 16 token）+ per-request fee，是否比它擋下的完整重送便宜。不划算就不送。

沒有固定的金額門檻，所以便宜的模型也會被 warm。

前提條件：

- 必須有已知的快取價格（訂閱制、未定價的路由不 warm）
- 快取的 prompt 至少 1024 token
- 不 warm 帶 thinking budget 的請求（1 token cap 會改變 Anthropic 用來 key 快取的 budget）
- 只在 Anthropic Messages 與 Chat Completions wire 上 warm；Responses API（codex、xAI）不 warm

### 4.5 失敗就停

- keep-alive 回來沒命中 → 重試一次（可能只是路由到別的 upstream，不算真 miss）
- 連續兩次真 miss（或任何三次 miss）→ 這個 session 剩下的時間永久停止 warming
- `/context` 會顯示 `Keep-alives: off (missed twice).`
- 切換 model 或 provider 會重新開始（那是不同的快取）

### 4.6 放棄之後的補救

idle keep-alive 用完（3 次用盡、warming 停止、算帳不划算、或 chat 被釋放）之後：

1. **Compact**：若快取窗口 ≥ 30 分鐘、上下文 ≥ 壓縮門檻的一半、且上次壓縮後有成長，就做一次壓縮。摘要是獨立請求，不會重讀快取。每個 idle 區間最多做一次。
2. **Expire and offload**：否則讓它過期，過期後把舊的工具結果存到硬碟、留一個指標（`cache/pruned/`），讓回來時上下文已經變小，miss 也沒那麼痛。
3. **Coming back cold**：若下一則訊息在過期後才來、且還沒 offload，先跑 offload。

### 4.7 自學每個模型的快取行為

從每個回應本來就有的 usage（正常回覆與 keep-alive 都算，從不送探測請求）記錄：

- 快取是否真的讀得回來
- 命中時會不會整份重寫
- 實際存活多久

兩個不同 session 的一致樣本後生效：

- 從不讀回 → 停止 keep-alive，也停止送 cache marker（只是白付寫入溢價）
- 命中仍重寫 → 停止 keep-alive
- 比宣稱的短命 → 用學到的壽命排程，若低於 1 分鐘就完全不 warm
- 自動快取短命但 marked 快取撐得住 → 改送 marker

事實 7 天後過期重學，存在 `cache/prompt_cache_routes.json`。

### 4.8 快取時鐘

`agent/prompt_cache_clock.py` 是唯一的 TTL 來源，隨 session 存檔（`sessions.prompt_cache_clock`）。

分兩類：

- **Anthropic spec**（請求帶 cache_control）：信任請求宣告的 5m／1h，受 route ceiling 限制，每次讀取重新計時
- **OpenAI spec**（不帶 marker）：自動快取，假設 30 分鐘，每次命中刷新

狀態分 `proven`（回應指明了 tier）、`declared`（請求宣告的）、`assumed`（resume 後沒有存檔的時鐘）。
`unknown` 或 `assumed` 時什麼都不 warm、也不做 cache-edge 壓縮。

### 4.9 其他設定

```yaml
prompt_caching:
  cache_ttl: "auto"        # 預設；或釘住 "5m" / "1h"；"off" 關閉
  route_ttl_ceilings: {}   # 每個 provider 的上限，例如 {nous: "5m"}
```

- Qwen Cloud 上限 5 分鐘，自動 clamp
- Bedrock、Azure 走各自的預設
- 委派出去的 subagent 一律 clamp 成 5m

---

## 5. 給 Judge 的建議

依性價比排序：

### 第一階段：auto 分層（最划算，優先做）

- 不需要背景計時器，純粹是請求組裝時多一個判斷
- 在 `src/providers/anthropic-messages.ts` 的 `CACHE` 常數加上 `ttl` 欄位
- 需要記錄「上一則訊息的時間」來判斷是否暫停超過 5 分鐘，可能放在 session 狀態
- 升級後要持久化（存進 DB），重啟、resume 後維持
- 用環境變數或設定提供 off／5m／1h／auto 四種選項

注意：Anthropic 的 1h TTL 需要 `extended-cache-ttl-2025-04-11` beta header（實作前要確認目前是否仍需要）。

### 第二階段：keep-alive（複雜度高，可選）

要做的話，必備的保護措施，缺一不可：

- 只在升級到 1h 之後才做 idle keep-alive（5m 的 ping 頻率太貴）
- 在生命週期的 5/6 處發，不是每 5 分鐘
- idle 上限 3 次
- 送出前算帳，不划算就不送
- 連續兩次 miss 就永久停止
- 重送時必須帶**完全相同**的 system prompt 與 tools，否則前綴變了反而 miss（system prompt 若含時間戳會全毀，要先確認 `src/prompt.ts`）
- max_tokens=1，回應不進對話歷史
- 處理 agent 正在執行中、session 已結束、多 session 並存的情況
- keep-alive 的 usage 要跟正常對話分開統計，不然 `/usage` 會看不懂

### 第三階段：冷掉前的補救（可選）

快取確定要過期時，把舊的工具結果搬到硬碟、留指標，縮小上下文。這和現有的壓縮機制（`src/context.ts`）有重疊，要先釐清關係。

---

## 6. 待確認

- Anthropic 1h TTL 現在是否仍需要 beta header
- Judge 的 system prompt 是否含有每次都變的內容（時間戳等），會不會讓快取永遠 miss
- 實際帳單上，寫入與讀取的比例是多少（可從現有的 usage log 統計）
- `src/context.ts` 的壓縮時機與快取過期時機如何協調
