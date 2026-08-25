---
title: Cronjob Spec - expire_coupon
permalink: /cronjob-specs/expire-coupon/
---

## Changelog

| Date | Summary |
| ---- | ------- |
| 2026-08-25 | 補充執行時機緩衝依據（ALB timeout 60 秒，前一日 `create_order` 已完成選券，`00:10` 足夠）；篩選條件改用 `job_started_at`（Job 啟動時取值一次、全批次共用，取代逐批呼叫 `now()`）；實作限制與併發考量改為分批處理（每批最多 1,000 張）＋候選數與實際更新數比對機制，不一致時拋出 `UpdateCouponFailed` 並整批 rollback；定案維持此設計不區分「候選券被搶先轉 `consuming`」與「其他非預期異動」，兩者皆整批 rollback、交由下次排程重跑補齊 |
| 2026-08-20 | 初版建立：定義 `expire_coupon` 排程批次作業，將 DB 狀態仍為 `available` 但 `expired_at` 已過期之券，批次回壓為 `expired`。範圍界定為純狀態回壓，不含統計／通知／`consuming` 卡住回收；定案比照 `batch_finalize_orders` 既有 pattern，回壓時同步寫入 `coupon_event_logs`（`type=expired`），維持稽核軌跡與其他觸發路徑一致 |

# Cronjob: expire_coupon

## 目的

系統目前無主動掃描機制批次回壓已過期券的狀態（見 CLAUDE.md「Coupon 狀態 enum」），因此 DB 可能長期存在 `expired_at` 已早於當下時間、但 `status` 仍為 `available` 的券。所有即時 API（`get_coupon_detail`、`get_coupons` 等）與 `create_order` 清算邏輯皆已各自即時比對 `expired_at` 與當下時間，**本 job 不影響任何既有業務判斷的正確性**。

本 job 的價值純粹是資料衛生（housekeeping）：讓 `coupons.status` 欄位如實反映實際狀態，避免：
- 需要直接信任 `status` 欄位的場景（如未來 admin 後台查詢、報表、資料分析）誤判
- 每個新增的讀取路徑都必須重新實作一次「`status=available` 且 `expired_at` 未到期」的雙條件判斷，形成重複邏輯與遺漏風險

## 執行時機

- 排程：每日一次，`00:00` 後盡快執行；建議 `00:10`（UTC+8），保留短暫緩衝以避開日切前後其他排程作業
  - 緩衝時間依據：ALB timeout 為 60 秒，故前一日最晚發起的 `create_order` 請求至多於 `00:01` 前即完成或逾時中止；正常情況下前一日的 `create_order` 已完成選券，`00:10` 已足夠涵蓋此緩衝
  - 確切分鐘數屬執行環境調度細節，可由 RD／維運排程系統決定，不影響業務邏輯結果
  - 與既有「每日 04:00 cronjob」（`create_order` 扣點逾時對帳，見 `create_order.md`）為兩支獨立、互不依賴的排程，職責不同不合併
- 非 request-driven，無外部呼叫方觸發；不適用 `/coupon/...` `/bank/...` API 的 API Key／IP 白名單驗證機制

## 篩選條件

```
coupons.status = 'available' AND coupons.expired_at < job_started_at
```

`job_started_at`：Job 啟動時取當下時間一次，整個執行過程（含所有批次）皆共用此同一時間值，不會隨各批次實際執行的時間點重新取值（即不逐批呼叫 `now()`）。理由：避免同一次執行內，後面批次因實際跑到較晚的時間點、取用不同的時間基準，導致「同一次 job 執行」對「已過期」的判斷標準不一致。

時間比對邊界（嚴格小於，非小於等於）與現行各 API 即時判斷「已過期」的邏輯一致（見 `get_coupon_detail.md`「status 顯示邏輯」：「`expired_at` 已早於當下時間」）。

## 動作

對每一筆符合篩選條件的 coupon：
- `status`：`available` → `expired`
- `updated_at`：更新為執行當下時間（比照現有慣例「狀態轉換時更新」，見 `get_coupons.md`）
- 新增一筆 `coupon_event_logs`（`type=expired`）

### coupon_event_logs 稽核紀錄（已定案）

`batch_finalize_orders` 的 `cancel`／`revoke` 流程中，`consumed` 券依到期與否轉為 `available` 或 `expired` 時，會各自新增一筆 `coupon_event_logs`（轉為 `expired` 者 `type=expired`）。本 job 比照此既有 pattern，回壓為 `expired` 時同步寫入同類型 log，避免「同樣轉為 `expired` 的券，依觸發路徑不同、稽核軌跡完整度不一致」——事後可單純從 `coupon_event_logs` 判斷任一張券何時、經由何種路徑變成 `expired`，不因觸發來源是本 job 或 `batch_finalize_orders` 而有落差。

## 實作限制與併發考量

- **分批處理**：Job 分批取得要回壓過期的候選券，每批最多處理 1,000 張，避免單一長交易鎖表影響其他即時寫入（如 `create_order`）
- **每批候選券以單一條件式 `UPDATE` 更新，不逐張 `UPDATE`**：實際執行 `UPDATE` 時，會再次確認 coupon ID、`status='available'` 及 `expired_at < job_started_at`（而非僅信任取得候選清單當下的查詢結果）。理由：`create_order` 既有券段 FIFO 選券時，可能在同一時間窗把即將到期的券由 `available` 轉為 `consuming`（見 CLAUDE.md「`consuming`」說明）。若本 job 取得候選清單後未在 `UPDATE` 時重新確認條件即直接更新，可能覆蓋掉這個並發轉換；重新確認條件後，一旦某筆券已搶先被轉為 `consuming`，該筆自然不會被本次 `UPDATE` 命中——等同這張券在到期前一刻被使用，屬正常 FIFO 結果，不是需要處理的例外
- **候選數與實際更新數比對**：每批 `UPDATE` 完成後，比對「候選券數量」與「實際更新數量」。數量一致時，寫入對應的 `coupon_event_logs` 並提交該批結果；數量不一致時，視為非預期的併發異動，拋出 `UpdateCouponFailed`，該批 coupon 更新與 event logs 全部 rollback
  - **已定案**：條件式 `UPDATE` 本身無法區分「候選券在 `UPDATE` 當下已被搶先轉為 `consuming`（上一點所述之正常 FIFO 結果）」與「其他非預期原因造成的數量落差」——兩者皆會使實際更新數 < 候選數，依目前定義皆會觸發 `UpdateCouponFailed` 並整批 rollback（含該批中其餘原本合法可更新的券），而非只跳過衝突的那一筆。維持此設計，不特別區分兩種情境：凌晨時段候選券恰好被 `create_order` 搶先選中的機率極低，且此為條件式 `UPDATE` 換取「不逐張加鎖、不逐張判斷」之效能與簡潔性的必然取捨；即使整批因此失敗，下次排程重跑會自然補齊，不影響最終資料正確性，僅是延後該批完成時間
- Job 具備天然冪等性：已轉為 `expired` 的券不再符合候選條件，重複執行無副作用；若某批因上述 rollback 而失敗，下次排程重跑會自然補齊未處理完的部分，不需要額外的執行紀錄表或 checkpoint 機制

## 範圍排除（Out of Scope）

- **不處理卡在 `consuming` 的券**：`create_order` stage 2 若在最終 transaction 前中斷，既有券可能卡在 `consuming` 無法自然轉出。此為另一獨立的待補充回收機制（見 CLAUDE.md「Coupon 狀態 enum」`consuming` 說明，與 `order.status=pending` 滯留問題同性質同批次處理），不在本 job 範圍內
- **不產生任何統計數據、報表或下游通知**（如即將到期提醒）。如未來有此需求，屬另案規格，不隨本 job 附帶實作
- **不影響 `consumed`／`settled`／`voided` 券**：這些狀態皆有各自專責的轉換流程（`batch_finalize_orders`、人工注銷 CLI 等）或已是終態，本 job 篩選條件天然不會命中

## 待確認：監控與失敗處理

以下細節目前尚無定案，列出供你確認：
- 執行失敗（DB 連線中斷、chunk 中途失敗等）的告警機制與重試策略——是否比照現行「每日 04:00 cronjob」的告警管道？目前文件中未定義該管道的具體實作細節，需另外確認後補上
- 是否需要記錄每次執行的處理筆數（本次 `available → expired` 更新了幾筆），供事後稽核執行是否正常；若需要，寫入位置（application log／監控系統）待定
