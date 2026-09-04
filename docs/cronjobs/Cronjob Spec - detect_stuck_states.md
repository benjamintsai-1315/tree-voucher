---
title: Cronjob Spec - detect_stuck_states
permalink: /cronjob-specs/detect-stuck-states/
---

## Changelog

| Date | Summary |
| ---- | ------- |
| 2026-09-04 | 初版建立：定義 `detect_stuck_states` 排程批次作業，偵測卡在中間狀態過久的 `orders`（`pending`）與 `coupons`（`consuming`）資料，發送 Sentry 告警轉人工處置。範圍界定為純偵測與告警，不含自動修復；`processing` 訂單排除於偵測範圍（見「範圍排除」） |

# Cronjob: detect_stuck_states

## 目的

`create_order` 清算流程若在最終 transaction 前意外中斷（例如扣點成功但建新券前系統意外中止），會留下兩種卡住的中間狀態資料，且目前系統都**沒有自動回收機制**（見 CLAUDE.md「Coupon 狀態 enum」`consuming` 說明、「Order 狀態 enum」`pending` 滯留說明——兩者已明確標註為同一批次待補充的問題）：

- `orders.status = 'pending'` 長時間未推進（正常情況下 `pending` 應在同一次 `create_order` 請求內同步完成清算，很快轉為 `processing`／`error`）
- `coupons.status = 'consuming'` 長時間未推進（正常情況下應在同一次最終 transaction 內轉為 `consumed`）

在正式的回收/收斂機制補上之前，這類卡住的資料代表金流／點數／券的狀態不一致，且不會自然修復，只能靠人工排查。本 job 的目的**僅止於「儘早發現、發送告警」**，不做任何自動修正，讓卡住的資料不會因為沒有主動掃描機制而被長期忽略。

## 執行時機

- 排程：每日一次，`00:20`（UTC+8）
  - 與既有 `expire_coupon`（`00:10`）錯開執行，避免同時段搶佔資料庫資源；兩支 job 邏輯與資料範圍互不重疊，彼此獨立、無依賴關係
  - 本 job 不像 `expire_coupon` 有「日切」相關的時間依據，`00:20` 純粹是為了與其他排程錯開，實際分鐘數屬執行環境調度細節，可由 RD／維運排程系統調整
- 非 request-driven，無外部呼叫方觸發；不適用 `/coupon/...`、`/bank/...` API 的 API Key／IP 白名單驗證機制

## 篩選條件

```
-- orders
orders.status = 'pending' AND orders.created_at < job_started_at - INTERVAL '30 minutes'

-- coupons
coupons.status = 'consuming' AND coupons.updated_at < job_started_at - INTERVAL '30 minutes'
```

`job_started_at`：比照 `expire_coupon` 慣例，Job 啟動時取當下時間一次，整個執行過程（含 orders、coupons 兩個查詢）共用同一時間值，避免同一次執行內因查詢時間點不同、判斷標準不一致。

時間欄位選用說明：
- `orders` 使用 `created_at`：`orders` 目前未定義 `updated_at` 欄位；但 `pending` 是訂單建立當下的初始狀態，且訂單狀態機為單向推進（`pending` → `processing`／`error` → `completed`／`cancelled`，不會逆向回到 `pending`，見 CLAUDE.md「Order 狀態 enum」），故 `created_at` 即可準確反映「進入 `pending` 已多久」，不需額外欄位
- `coupons` 使用 `updated_at`：`coupons.updated_at` 已有明確定義「狀態轉換時更新」（見 `get_coupons.md`、`expire_coupon.md` 沿用之慣例），可直接反映「進入 `consuming` 已多久」

時間比對邊界（嚴格小於）與 `expire_coupon` 一致。

## 動作

本 job **純偵測與告警，不做任何資料寫入**（不更新 `status`，不寫入 `coupon_event_logs`／`member_event_logs`，與會實際回壓狀態的 `expire_coupon` 不同）。

- 依上述篩選條件分別查出符合條件的 `orders` 與 `coupons` 清單
- 若任一清單非空，發送一筆 Sentry 告警（同一次執行、兩個清單各自獨立判斷是否非空，個別觸發），內容包含：
  - 該次命中的總筆數
  - 每筆記錄的：資料類型（order／coupon）、ID、目前狀態、進入該狀態的時間點（order 用 `created_at`、coupon 用 `updated_at`）、已停留時長
- 告警發送後即完成本次執行，後續排查與處置（含是否需要人工修正資料）由收到告警的人工判斷，不在本 job 範圍內

### 重複告警為預期行為

在正式回收機制補上之前，同一筆卡住的資料會在**每次**執行（每日）都符合篩選條件、被重複納入告警，直到人工介入處理為止——這是刻意設計，目的正是「避免異常長時間未被發現」；本 job 不做告警抑制或去重。依賴 Sentry 本身的 issue 分組/去重機制（相同 fingerprint 歸為同一 issue、疊加發生次數），避免同一問題每天各自產生一則全新告警而分散注意力（fingerprint 設計屬 RD 實作細節，見「待確認」）。

## 實作限制與併發考量

- 本 job 為純讀取（`SELECT`），不涉及 `UPDATE`，不存在 `expire_coupon` 那類「候選數與實際更新數比對」「並發搶先轉換」的問題，也不需要 rollback 機制
- 查詢仍建議加上筆數上限（如單次最多回傳 1,000 筆，超過則於告警中註明「僅列出前 1,000 筆，實際命中共 N 筆」），避免萬一長期無人處理、卡住資料持續累積時，單次查詢量過大影響資料庫效能；正常情況下卡住資料應極少（僅系統意外中斷才會產生）
- Job 本身具備天然冪等性：多次執行不會造成資料異動（因為不寫入任何資料），重跑無副作用

## 範圍排除（Out of Scope）

- **不含 `orders.status = 'processing'`**：`processing` 代表清算已完成、正常等待銀行後續呼叫 `batch_finalize_orders`（`complete`／`cancel`／`revoke`）終結，屬於設計上就會停留較長時間（可能數小時至數天，視商戶向銀行請款週期而定）的正常狀態，並非異常滯留，故不在本 job 偵測範圍。若未來有需要另外監控「`processing` 逾期未終結」，因正常停留時間與 `pending` 量級不同，須另訂閾值與告警設計，屬另案規格
- **不做任何自動修復**：不將卡住的 `orders`／`coupons` 轉為其他狀態，不釋放 `consuming` 券，不回滾訂單；正式的回收/收斂機制目前待補充（見 CLAUDE.md 相關段落），屬另案規格
- **不含 `coupons` 其他狀態的監控**：僅聚焦 `consuming`——這是唯一因流程中斷而可能長期卡住、且無其他監控涵蓋的暫態；`available`／`consumed`／`settled`／`expired`／`voided` 皆為正常穩定狀態或已有終態，不在範圍內
- **不含 `orders` 的終態**（`completed`／`cancelled`／`error`）：終態不會卡住，天然不符合篩選條件

## 待確認

以下細節目前尚無定案，列出供你確認：

1. **Sentry 告警聚合方式**：目前設計為「每次執行、每個清單（orders／coupons）各發一筆告警、內含當次所有命中記錄清單」，而非每筆卡住記錄各發一則告警——用意是避免同時卡住多筆時告警洪水；是否符合你的預期，或你希望逐筆各自告警（方便個別 track 處理進度）？
2. **執行頻率是否需要比 daily 更即時**：卡住的資料代表金流／點數／券的不一致，理論上發現得越快、人工介入的成本與影響範圍越小；目前依你的草稿定為 daily，但如果考量到即時性，是否要提高頻率（例如每小時）？先依 daily 定案，若之後有需要可再調整排程間隔，不影響本篇其餘邏輯
3. **Sentry 告警的實際發送方式**：是否有既有的 Sentry 整合可直接複用（如既有的錯誤上報 pattern），或這是全新串接，需要 RD 評估 fingerprint／分組策略、告警等級（error／warning）等技術細節
4. **告警後是否需要建立追蹤工單**：例如自動於 Asana 開票追蹤處理進度，或純靠 Sentry 的 alert routing／on-call 機制即可
