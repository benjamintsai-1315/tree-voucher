# Changelog

<!-- changelog subagent 會在此處插入最新條目 -->

## 2026-09-04 — 新建 detect_stuck_states cronjob spec：偵測卡住的 pending orders／consuming coupons 並發 Sentry 告警（第二支 cronjob 規格）

**背景**：`create_order` 清算流程若在最終 transaction 前意外中斷，會留下 `orders.status='pending'` 與 `coupons.status='consuming'` 卡住不動的資料（見 `expire_coupon` spec「範圍排除」已標註此為待補充問題）。目前系統無主動掃描機制，此類卡住資料只能靠偶然發現。新建 `detect_stuck_states` cronjob，純粹用於「儘早發現、發送告警」，不做自動修復（自動回收機制屬另案規格）。

**新增文件**：
- `docs/cronjobs/Cronjob Spec - detect_stuck_states.md`
- `docs/README.md` 同步新增該 spec 索引項

**核心決策（已定案）**：
- **偵測範圍**：`orders.status='pending'` 超過 30 分鐘（以 `created_at` 為基準）、`coupons.status='consuming'` 超過 30 分鐘（以 `updated_at` 為基準）；**明確排除 `orders.status='processing'`**——`processing` 是正常等待銀行呼叫 `batch_finalize_orders` 終結的狀態，可能正常停留數小時至數天，非異常滯留，若用同一 30 分鐘閾值判斷會天天誤報
- **排程**：每日一次，`00:20`（UTC+8），與 `expire_coupon`（`00:10`）錯開執行，兩者互不依賴
- **時間欄位選用**：`orders` 無 `updated_at` 欄位，因 `pending` 為訂單建立當下的初始狀態且狀態機單向推進，改用 `created_at` 判斷「進入 `pending` 已多久」不影響正確性；`coupons.updated_at` 沿用 `expire_coupon` 已確立之「狀態轉換時更新」慣例
- **動作範圍**：純讀取＋告警，不寫入任何資料（不同於 `expire_coupon` 會實際回壓狀態）；同一筆卡住資料會在後續每次執行持續被重複告警，直到人工處理為止，此為刻意設計、非缺陷，依賴 Sentry 自身的 issue 分組機制避免告警分散

**待確認**（已在 spec 文件中明確標註為 open，不影響核心邏輯定案）：
- Sentry 告警聚合方式（目前設計為每次執行、每個清單各發一筆彙總告警，而非逐筆各自告警）
- 執行頻率是否需要比 daily 更即時（先依 daily 定案）
- Sentry 告警實際發送方式／fingerprint／分組策略等技術細節
- 告警後是否需要自動建立追蹤工單

## 2026-09-01 — batch_finalize_orders：重新對照銀行 PDF 定案，item 建立與逐行解析改回全非同步架構

**背景**：與銀行提供的 PDF 規格逐項重新比對，發現「item 建立與 `INVALID_JSON`／`INVALID_PAYLOAD`／`DUPLICATE_ORDER_ID` 判定於同步階段執行」與 PDF 的全非同步設計不同——此點原是 2026-07-30 演變出的設計，並於 2026-08-06（見下方同名條目）與 PM 確認保留。本次重新比對後，PM 決議推翻該次確認，改為完全依循 PDF 的非同步架構；同時發現 S3 路徑、檔案大小邊界、cancel 使用情境觸發條件三處為當初謄寫 PDF 時的疏漏，一併訂正。

**改動**：
- **`docs/api/API Spec - batch_finalize_orders.md`**：
  - item 建立、逐行解析（`INVALID_JSON`／`INVALID_PAYLOAD`／`DUPLICATE_ORDER_ID` 判定）全數改回**非同步**階段（background job 內以 100 行一 chunk 執行）；同步階段僅驗證 `request_id` 冪等性與檔案大小、上傳原始檔至 S3，不再逐行解析
  - `finalize_requests.total_count`／`success_count`／`error_count` 改為非同步全部處理完成後才寫入（原為同步階段即設定 `total_count`）
  - S3 原始檔路徑修正為 `tree_coupon_{env}_s3/finalize_requests/{request_id}/source.ndjson`（原誤植為 `orders/finalize_requests/{request_id}.ndjson`，與 PDF 原文不符，屬謄寫疏漏非刻意設計）
  - 檔案大小門檻由 `< 10MB` 修正為 `≤ 10MB`（含邊界，與 PDF 一致）
  - 退刷（cancel）使用情境補回「商戶逾期未申請出帳」之觸發條件（原僅列「商戶申請刷退」，遺漏 PDF 中的第二種觸發情境）

**取代先前決策**：本次推翻 2026-08-06「保留同步階段建立 item」之確認；`DUPLICATE_ORDER_ID` 判定時機維持非同步不變（此點兩版設計一致，未受影響）

## 2026-09-01（訂正） — get_member_orders：與內部參考版本比對後多項事實性訂正

**背景**：與內部參考版本逐項比對，發現 spec 文件中多處與實際設計或實作不符，進行事實性訂正（無業務邏輯變更）。

**改動**：
- 欄位更名：`cash_amount` → `order_amount`（本次刷卡金額欄位）
- Authorization API Key placeholder 訂正：`treecoupon_frontend_api_key` → `treecoupon_cr_api_key`
- 排序欄位訂正：`id ASC` → `order_id ASC`（列表排序時間相同時的 tie-break 欄位）
- `member_id` 限制條件訂正：「最多 64 字」→ `UUID`（精確定義格式與長度）
- `limit` request parameter 補上上限：新增 `max: 1000` 限制條件
- `coupon_usage_summary` 補上排序說明：陣列本身固定依 `(campaign_id, campaign_name)` ASC 排序（先前遺漏之說明）
- 修正 2026-08-05（訂正）之改動：`coupon_discount_amount` 確認為 coupon 建立時寫入的**快照欄位**（而非由聚合列計算而得），欄位說明與邏輯說明回復為快照定義；分組鍵維持不變（單張券折抵金額於 campaign 建立後不可變更，同一 `campaign_id` 底下恆為同一值，故不列入分組鍵）

**檔案異動**：`docs/api/API Spec - get_member_orders.md`

## 2026-08-25 — expire_coupon cronjob spec 補充：執行時機依據、job_started_at、分批併發控管

**背景**：`expire_coupon` spec（2026-08-20 初版）對執行時機的緩衝依據、時間比對基準、批次併發控管三處僅有結論或留白，未說明具體機制。本次針對這三處補充實作細節並定案。

**異動文件**：
- `docs/cronjobs/Cronjob Spec - expire_coupon.md`

**核心決策（已定案）**：
- **執行時機緩衝依據**：`00:10`（UTC+8）並非任意數字——ALB timeout 為 60 秒，前一日最晚發起的 `create_order` 請求至多於 `00:01` 前即完成或逾時中止，且正常情況下前一日的 `create_order` 已完成選券，故 `00:10` 已足夠涵蓋緩衝
- **時間比對基準改為 `job_started_at`**：篩選條件由逐批呼叫 `now()` 改為 `expired_at < job_started_at`；`job_started_at` 於 Job 啟動時取值一次，全部批次共用同一時間值，不隨各批次實際執行時間點重新取值，避免同一次執行內因跨批次時間基準不同造成判斷不一致
- **分批處理與併發控管機制**：
  - 每批最多處理 1,000 張候選券
  - 每批以單一條件式 `UPDATE` 更新（非逐張 `UPDATE`），執行時重新確認 coupon ID、`status='available'`、`expired_at < job_started_at`
  - 每批完成後比對「候選券數量」與「實際更新數量」：一致則寫入 `coupon_event_logs` 並提交；不一致則視為非預期併發異動，拋出 `UpdateCouponFailed`，該批 update 與 event logs 全部 rollback
- **併發異動不細分原因，維持整批 rollback（已定案）**：條件式 `UPDATE` 無法區分「候選券被 `create_order` 搶先轉 `consuming`（2026-08-20 已定案之正常 FIFO 結果）」與「其他非預期原因造成的數量落差」，兩者皆觸發整批 rollback（含批次內其餘原本合法可更新的券），而非僅跳過衝突的那一筆。維持此設計、不特別區分兩種情境：凌晨時段候選券恰好被搶先選中的機率極低，且此為條件式 `UPDATE` 換取「不逐張加鎖、不逐張判斷」效能與簡潔性的必然取捨；整批失敗不影響最終資料正確性，下次排程重跑會自然補齊，僅延後該批完成時間

## 2026-08-20 — 新建 expire_coupon cronjob spec：DB 狀態回壓機制（第一支 cronjob 規格）

**背景**：系統目前各前台 API 與 `create_order` 清算邏輯皆已各自即時比對 `expired_at` 與當下時間判定過期，因此 `coupons.status` 欄位已過期卻仍為 `available` 的 DB 髒資料不影響業務正確性。然「狀態欄位不誠實」會造成未來 admin 後台查詢、報表分析等直接信任 `status` 欄位的場景誤判，且每新增一個讀取路徑都必須重新實作「`status=available` 且 `expired_at` 未到期」的雙條件判斷，形成重複邏輯與遺漏風險。新建 `expire_coupon` cronjob 純粹用於資料衛生（housekeeping）：將 DB 狀態與實際過期事實同步。

**新增文件**：
- `docs/cronjobs/Cronjob Spec - expire_coupon.md`（第一份 cronjob 規格，奠定該目錄與文件格式基礎；監控／告警機制兩項待確認）
- `docs/README.md` 同步新增 `docs/cronjobs/` 目錄描述與該 spec 索引項

**核心決策（已定案）**：
- **篩選條件**：`status='available' AND expired_at < now()`（嚴格小於，與既有 API 即時判定邏輯一致）；範圍明確界定為純狀態回壓，**不含**以下：
  - 統計數據或報表生成
  - 即將到期提醒通知
  - `consuming` 狀態卡住的券回收（該機制待補充，與 `order.status=pending` 滯留問題同批次處理）
- **排程**：每日一次、`00:00` 後盡快執行（建議 `00:10` UTC+8）；與既有每日 04:00 cronjob（create_order 扣點逾時對帳）為兩支獨立排程，職責不合併
- **實作限制**：**必須為單一條件式 `UPDATE ... WHERE status='available' AND expired_at < now()`，不得先 `SELECT` 出候選再逐筆 `UPDATE`**——因併發考量：`create_order` 既有券段可能同時把即將到期的券由 `available` 轉為 `consuming`；條件式 UPDATE 一旦該筆券已搶先轉為 `consuming`，WHERE 條件不再命中，該筆自然跳過，等同該券在到期前一刻被使用，屬正常 FIFO 結果
- **事件日誌**：比照 `batch_finalize_orders` 既有 pattern，回壓為 `expired` 時同步寫入 `coupon_event_logs`（`type=expired`），維持「同樣轉為 `expired` 的券，無論觸發路徑為 cronjob 或 `batch_finalize_orders`，稽核軌跡完整度一致」——事後可單純從 event log 判斷任一張券何時、經由何種路徑變成 `expired`
- **並發容錯**：job 具備天然冪等性，已轉為 `expired` 的券不再符合 WHERE 條件；若單次執行中途失敗，下次排程重跑會自然補齊未處理部分，不需額外的執行紀錄表或 checkpoint

**待確認**（已在 spec 文件中明確標註為 open，不影響業務邏輯定案）：
- 執行失敗（DB 連線中斷、chunk 中途失敗等）的告警機制與重試策略
- 是否需記錄每次執行的處理筆數（本次回壓幾筆 `available → expired`），供事後稽核；若需要，寫入位置（application log／監控系統）待定

## 2026-08-18 — batch_finalize_orders 新增 action=revoke：以 cancelled + cancel_reason=revoked 標記「銀行未確認扣款之撤銷」

**背景**：銀行呼叫 `create_order` 遇連線層 timeout、經 `get_order` 每 5 分鐘重試至第 6 次仍無法確認結果時，需一個機制讓該筆訂單收斂。此類單銀行端從未實際扣款，若沿用 `cancel` 收尾，帳務報表無法與「真退刷」區分（詳見決策紀錄 `docs/misc/2026-08-07-order-manual-revoke-mechanism.md`）。跨端對齊（銀行／帳務／RD／營運）後定案：新增獨立 `action=revoke`，但**不新增 order 狀態**——落在既有 `cancelled`，以新欄位 `cancel_reason` 區分，達成「前端零改 + 帳務可辨識」。

**改動**：
- **`batch_finalize_orders`**：`action` 合法值由 `complete`/`cancel` 擴充為 `complete`/`cancel`/`revoke`；`action=revoke` 處理**完全等同 `cancel`**（訂單→`cancelled`、`discount_amount` 歸零、`consumed` 券依到期轉 `available`/`expired`、點數不返還、`coupon_event_logs` 記 `reverted`/`expired`），**唯一差別**為訂單記 `cancel_reason=revoked`（`action=cancel` 記 `cancel_reason=cancel`）；不合法 action 仍併入 `INVALID_PAYLOAD`；狀態機限制不變（僅 `processing` 可終結，非 processing 沿用既有 `ORDER_*` error_type，不新增 error_type）
- **`get_order`（發卡主機端）**：`order_status` 新增可回傳值 `revoked`——為呈現層衍生值，資料層 `order.status` 仍為 `cancelled`，當 `cancel_reason=revoked` 時本 API 對外呈現 `revoked`；`total_discount_amount`（=0）、`finalized_at`（終結時間）與 `cancelled` 一致
- **不新增 order 狀態**：`order.status` 維持五態；前端 `get_member_orders` 與 DB 皆以 `cancelled` 呈現 revoke 單，零改動
- **CLAUDE.md**：Order 狀態 enum 段補述 `revoke` 機制與 `cancel_reason`；`/bank/...` API 摘要標註 `batch_finalize_orders` 新增 `revoke` action
- **決策紀錄**：`docs/misc/2026-08-07-order-manual-revoke-mechanism.md` 更新為定案版（原「新增 `revoked` 狀態」設計已被「`cancelled` + `cancel_reason`」取代，保留討論脈絡）

**待辦**：`orders` 表新增 `cancel_reason` 欄位（值 `cancel`/`revoked`，非 cancelled 時 null）——schema 尚未更新。帳務端「A 流按 COMPLETED 結算 vs 報表按 processing 計數」之落差，建議帳務團隊內部再對齊一次。

## 2026-08-18 — 品牌顯示排序機制：採用 sort_order 取代生效期間設計，資料以 CLI 暫行維護

**背景**：CUBE Rewards 需求提出品牌於各 rotation 下的可配置顯示順序，因應不同時期的商務策略調整。初步方案設計「生效期間 + 預約排序」機制，但 spec-review 發現涉及 15 項結構性與邊界條件問題（見 `docs/misc/2026-08-14-cube-rewards-brand-ranking-review.md`）。經內部決策，採用更簡化方案：在既有 `brand_rotation_campaigns` 表增加 `sort_order` 欄位取代複雜的事件機制，資料管理方式比照 coupon 人工注銷先例，於後台 CRUD API（第二階段）完成前改用 RD CLI 人工維護，無預約生效或排程機制。

**改動**：
- **Schema 變更**：`brand_rotation_campaigns` 新增兩欄位：
  - `sort_order`（Integer，NOT NULL，DEFAULT 999）：在該 category 分組內，數值越小顯示越前面；未特別設定者使用預設值 999 排在分組最後
  - `updated_at`：記錄欄位最後異動時間
- **API 排序邏輯改寫**：`get_current_rotation` 的 `brands` 排序改為「先依 `category` 分組 → 組內依 `sort_order` 由小到大 → 數值相同時維持 `name` 字母序 tie-break」（原為「依 `category` 分組 + `name` 字母序」）；排序僅對具備 active `auto` campaign 之品牌適用
- **應用邊界**：`sort_order` 應用於該品牌於該 rotation 下的 **active `auto` campaign** 對應之 `brand_rotation_campaigns` 記錄；掛在 `manual` campaign 記錄上的 `sort_order` 不生效
- **資料更新方式**：現階段不提供設定 `sort_order` 的正式 API（待第二階段後台 CRUD API），採暫行方案——operation 開工單，RD 以 CLI（或手動 SQL）人工更正
- **其他 API 不受影響**：本次變更僅涵蓋 `get_current_rotation`；`get_coupon_wallet`、`get_coupons` 等回傳品牌清單的 API 排序邏輯保持既有實作，不受此規則約束
- **相關文件**：新增 `docs/misc/2026-08-14-cube-rewards-brand-ranking-requirement.md`（原始需求轉錄）與 `docs/misc/2026-08-14-cube-rewards-brand-ranking-review.md`（審查問題清單與決策記錄）；CLAUDE.md 同步新增「品牌顯示排序規則」段落；`docs/api/API Spec - get_current_rotation.md` 更新排序邏輯描述與 Sample 輸出順序

**澄清**：此方案不支援「過期品牌失聯」（R-11）與「get_coupon_wallet 是否同步更新」（R-12）的決策；R-11 風險因保留 category 分組而續存，若未來需處理另行決議；R-12 超出本次範疇，`get_coupon_wallet` 排序維持原邏輯

## 2026-08-11 — batch_finalize_orders item error_type 訂正：FILE_PARSE_ERROR 拆回 INVALID_JSON／INVALID_PAYLOAD，INVALID_ACTION 併入 INVALID_PAYLOAD

**背景**：依銀行提供之最新規格文件訂正 item-level error_type 定義，此次訂正影響 `batch_finalize_orders.md`（錯誤碼實際產生處）與 `get_batch_finalize_result_file.md`（結果檔案對外呈現處）

**改動**：
- **`FILE_PARSE_ERROR` 拆分**：推翻 2026-08-06 之合併決定，改回拆分為 `INVALID_JSON`（該行 Json Line 無法解析）與 `INVALID_PAYLOAD`（Payload 無法解析或欄位格式錯誤，含缺必要欄位、欄位過長）
- **`INVALID_ACTION` 移除**：`action` 值不合法（非 `complete`/`cancel`）併入 `INVALID_PAYLOAD` 判定；驗證時機由原本的非同步階段（background job 逐行處理）提前至同步逐行解析階段（原本僅檢查 JSON 格式與必要欄位）。⚠️ 待確認：此驗證時機提前是否為預期設計，尚待與銀行／RD 進一步確認
- **`get_batch_finalize_result_file` Response Body 欄位訂正**：由 `id`/`action`/`status`/`finalized_at`/`error_code`/`raw_data` 改為 `line_no`/`order_id`/`action`/`status`/`error_type`，與 `finalize_request_order_items` 內部欄位命名一致；`finalized_at`／`raw_data` 不再對外提供
- `docs/樹配券2.0_PRD.md` 同步將 `INVALID_ACTION`／`error_code` 引用改為 `INVALID_PAYLOAD`／`error_type`

## 2026-08-11 — get_finalize_batch_status 更名為 get_batch_finalize_status、response 改為檔案外取、status enum 擴展至五態

**背景**：API 名稱對齊銀行提供的最新規格文件用語，命名字序改為「get_批次 finalize_狀態」；同時重構 response 結構、移除內嵌的訂單明細陣列，改由新增之 `get_batch_finalize_result_file` API 提供成行級別的細節檔案下載

**改動**：
- **API 更名**：`docs/api/API Spec - get_finalize_batch_status.md` 更名為 `docs/api/API Spec - get_batch_finalize_status.md`；路徑、標題、所有交叉參照同步更新
- **Response 結構簡化**：移除內嵌 `orders[]` 陣列（含 Item Status Enum 與 Item Error Code 表）；彙總計數 `total_count`、`pending_count`、`success_count`、`error_count` 改為包裹於 `result_statistics` 物件，而非平放於頂層。與銀行規格文件異之處：本系統 `result_statistics` 在整個 batch 處理期間維持填值（不為 null），保留進度可見性
- **Status Enum 擴展**：`status` 從 3 態（大寫：`PENDING`/`PROCESSING`/`COMPLETED`）擴至 5 態（小寫：`receiving`/`pending`/`processing`/`completed`/`error`）；且轉為小寫風格。⚠️ 註記：`error` 狀態的精確觸發條件目前標註為 TBD，尚未明確對應至既有的「Batch 層級 error」或「Batch 內所有 item 皆失敗」等情境定義
- **新增 `get_batch_finalize_result_file` API**（`GET /bank/get_batch_finalize_result_file`）：提供請求對應的成行明細檔案下載，取代先前內嵌於 response 的 `orders[]` 內容。支援 `format` query 參數選擇 CSV 或 JSON Lines；檔案包含原 `orders[]` 所有欄位（`id`/`action`/`status`/`finalized_at`/`error_code`/`raw_data`）
- **重要澄清**（避免與 2026-07-30 決議衝突）：此次改動重新引入「外部檔案交付成行細節」的做法，但**不**推翻 2026-07-30 的決策。兩次決策的區別在於：2026-07-30 係評估「DB 查詢 vs result file」孰優，決定保留 DB 表為唯一查詢來源以支援分頁與即時查詢；本次則針對「外部 API 呈現形式」調整——`finalize_requests`/`finalize_request_order_items` 仍為權威 DB 來源、內部系統依舊 DB-backed query，僅改變外部面向前端的交付方式（從內嵌 JSON 陣列改為可下載的流式檔案）
- 全站現行文件（`CLAUDE.md`、`docs/README.md`、根目錄 `api_list.md`／`api-specs.md`、`docs/api/API Spec - batch_finalize_orders.md` 與其他相關引用）同步將 `get_finalize_batch_status` 改為 `get_batch_finalize_status`、補註新增 `get_batch_finalize_result_file`

## 2026-08-06 — bank_get_order 更名為 get_order，並將已廢除的前台 get_order.md 移至 docs/api/legacy/

**背景**：`bank_get_order` 是 `/bank/...` 這組 API 中唯一帶 `bank_` 前綴的名字，其餘（`create_order`、`batch_finalize_orders`、`get_finalize_batch_status`）皆為純「動詞_目標對象」結構，且路徑本身已含 `/bank/` 前綴、足以標示呼叫端範疇，`bank_` 前綴屬多餘。原本命名時保留此前綴是為了與前台已廢除的 `get_order`（2026-07-08 廢除）區隔

**改動**：
- 前台已廢除的 `docs/api/API Spec - get_order.md` 移至 `docs/api/legacy/`（檔名不變），permalink 由 `/api-specs/get-order/` 改為 `/api-specs/legacy/get-order/`，讓出 `get_order` 這個識別碼
- `docs/api/API Spec - bank_get_order.md` 更名為 `docs/api/API Spec - get_order.md`，標題與 permalink（`/api-specs/get-order/`）同步更新
- 新增 `docs/api/legacy/` 目錄慣例於 CLAUDE.md：已廢除 API 若其名稱要釋出給其他現行 API 使用，比照本次做法移入此目錄並調整 permalink
- 全站現行文件（`CLAUDE.md`、`docs/README.md`、`docs/樹配券2.0_PRD.md`、`docs/api/API Spec - create_order.md`、`docs/misc/2026-07-16-timeout-待確認事項.md`、根目錄 `README.md`／`index.md`／`api-specs.md`／`api_list.md`／`background.md`）同步將 `bank_get_order` 引用改為 `get_order`（發卡主機端），並於前台舊 `get_order` 相鄰處補上消歧義說明，避免兩者同名混淆
- **歷史紀錄不回溯修改**：`docs/changelogs/CHANGELOG.md` 既有條目、各 spec 文件既有 changelog 列、`docs/reviews/2026-07-06-spec-audit.md` 一律保留原用字 `bank_get_order`，維持歷史真實性

## 2026-08-06 — batch_finalize_orders：對照銀行提供 PDF（2026-07-21 版本）訂正，非同步架構改回 PDF 設計、IP 白名單擴大至所有 `/bank/...`

**背景**：取得銀行方提供的 2026-07-21 版 PDF 規格，逐項比對後發現本專案 2026-07-30 的改版（拿掉 S3 落地原始檔、background job chunk 處理、`finalize_requests`/`finalize_request_order_items` 表名、`success_count`/`error_count`/`total_count` 完成判定、Batch-level error、`coupon_event_logs` 稽核紀錄）與銀行端認知的架構不一致，且原本移除的 IP 白名單邊界檢查在 PDF 中仍存在。經確認後，非同步架構改回沿用 PDF 版本，僅保留 2026-07-30「同步階段即逐行建立 item」與合併 `FILE_PARSE_ERROR` 命名的設計

**改動**：
- **`docs/api/API Spec - batch_finalize_orders.md`**：
  - 權限需求恢復「來源 IP 白名單」檢查
  - 非同步處理架構改回 PDF 版本：S3 落地原始檔（`tree_coupon_{env}_s3/orders/finalize_requests/{request_id}.ndjson`）、background job 以 100 行為一 chunk 處理、`finalize_requests`／`finalize_request_order_items` 表名、`success_count`/`error_count`/`total_count` 完成判定、Batch-level error 段落、`coupon_event_logs` 稽核紀錄
  - 保留 2026-07-30 設計：檔案上傳完成後**同步**逐行解析並建立 item（不等 background job），無法解析者以合併後的單一 `FILE_PARSE_ERROR` 標記，不進入非同步佇列
  - `DUPLICATE_ORDER_ID`、`INVALID_ACTION` 維持於非同步階段判定（與 PDF 一致）
  - Response body 由「無」改回 `{}`
  - `request_id`／`order_id` 恢復「僅限英數字與底線」與「全系統唯一」限制
  - 422／413 錯誤分類恢復為 PDF 版本：`request_id`／`orders` 內容驗證維持 422，`FILE_SIZE_EXCEEDED` 改回 413（原 422）；移除 `BATCH_REQUEST_ID_REQUIRED`／`ORDERS_FILE_REQUIRED` 400 錯誤碼
- **`docs/api/API Spec - get_finalize_batch_status.md`**：Item Error Code 表補上 `DUPLICATE_ORDER_ID`（先前遺漏，本次一併訂正）
- **`CLAUDE.md`**：「前台 API 安全機制」更名為「API 安全機制」，移除「`/bank/...` 不在此列」的例外描述，IP 白名單檢查擴大適用於所有 `/bank/...` API（非僅 `batch_finalize_orders`）

**確認**：`DUPLICATE_ORDER_ID` 與 `INVALID_ACTION` 判定時機維持在非同步階段（與同步建立 item 的時機分開），2026-08-06 已與 PM 確認採此設計

## 2026-08-06 — bank_get_order：response 結構改為與 create_order 對齊

**背景**：`bank_get_order` 原本回傳逐張券明細 `coupons_used[]` 與 `points_used`，與 `create_order` 的彙總式 `coupon_summary`（`new_issued`／`existing` 分組）結構不同，兩支 API 對同一筆訂單描述用券結果卻用不同形狀，增加維護與對帳理解成本

**改動**：
- `docs/api/API Spec - bank_get_order.md` response 移除 `coupons_used[]`／`points_used`，改用 `coupon_summary`（與 `create_order` response 同結構：`new_issued`／`existing` 各含 `quantity`、`total_discount_amount`、`tree_points`、`cub_points`）
- 保留 `order_id`（回顯查詢參數）與 `finalized_at`（訂單終結時間；`create_order` 建單當下尚無此資訊，故該 API 不含此欄位）
- 對帳恆等式同步簡化為 `coupon_summary.new_issued.total_discount_amount + coupon_summary.existing.total_discount_amount == total_discount_amount`

## 2026-08-05（訂正） — get_member_orders：`coupon_discount_amount` 改為計算欄位，分組鍵收斂回 `campaign_id`+`campaign_name`

**背景**：更名為 `coupon_discount_amount` 後進一步 review，確認單張券折抵金額於 campaign 建立後即不可變更（不像 `campaign_name` 可能因改名而使同一 `campaign_id` 對應不同值），先前假設「同一 campaign 不同批次可能有不同折抵金額」的前提不成立

**改動**：
- 分組鍵由 `campaign_id`+`campaign_name`+`coupon_discount_amount` 收斂回 `campaign_id`+`campaign_name`
- `coupon_discount_amount` 不再視為需要快照的獨立欄位，改由聚合列計算而得：`(new_issued.total_discount_amount + existing.total_discount_amount) // (new_issued.quantity + existing.quantity)`（整數除法）
- `get_member_orders.md`／`create_order.md`（用券摘要快照段落）同步修正；`get_member_orders.md` Sample 第 3 筆訂單範例改回示範「同 `campaign_id` 因改名產生不同 `campaign_name`」情境

**影響**：已建立的 Asana ticket（`coupon_discount_amount` 派工）內容需一併更新為此版設計，尚未派工

## 2026-08-05 — get_member_orders：`campaign_discount_amount` 更名為 `coupon_discount_amount`

**背景**：2026-07-29 新增此欄位時暫用 `campaign_discount_amount` 命名；review 後認為該值是 coupon 建立時凍結的快照（與 campaign 表當下設定無關，即使 campaign 事後調整金額也不回溯變動），沿用 `campaign_` 前綴容易誤導為即時反查 campaign 表的當下值

**改動**：`docs/api/API Spec - get_member_orders.md` 的 `coupon_usage_summary[]` 欄位 `campaign_discount_amount` 更名為 `coupon_discount_amount`；分組鍵同步由 `campaign_id`+`campaign_name`+`campaign_discount_amount` 改為 `campaign_id`+`campaign_name`+`coupon_discount_amount`；Sample 與欄位說明同步更新

**待辦**：已建立 Asana ticket 追蹤 RD 端改動（尚未派工，見 ticket 內容）

## 2026-07-30 — batch_finalize_orders 與 get_finalize_batch_status：可查詢結果表設計，取消單行解析失敗時擋下整批的設計

**背景**：原設計於同步階段檢查 `orders` 檔案內容可解析性，若任何一行無法解析，整批失敗回傳 422 `FILE_PARSE_ERROR`；後續以獨立 result file 交付結果，使 batch request 的成敗結果無法在 DB 中查詢與分頁

**改動**：
- **batch_finalize_orders 同步驗證縮減**：不再檢查 `orders` 檔案內容是否可解析。改為無條件逐行建立 `finalize_batch_items`；不論該行是否可解析、`order_id` 是否存在、訂單狀態如何，皆建立對應 item：
  - 該行可正確解析（合法 JSON 且含 `order_id`、`action` 必要欄位）：寫入 `order_id`、`action`，初始狀態 `PENDING`，`raw_data` 保存原始內容，進入非同步佇列
  - 該行無法正確解析（非合法 JSON、缺必要欄位、欄位長度超過上限）：`order_id`、`action` 留空，`raw_data` 保存原始內容，直接標記狀態 `FAILED`、`error_code = FILE_PARSE_ERROR`，**不進入非同步佇列**，無額外 result file
- **Item-level 錯誤碼細分**：原本 `ORDER_NOT_FOUND` 涵蓋「查無訂單」與「訂單狀態為 error 不可終結」兩種情境，現拆分為：
  - `ORDER_NOT_FOUND`：查無此 `order_id`
  - `ORDER_NOT_FINALIZABLE`：訂單存在但 `order.status = pending`（清算尚未完成，非唯一可終結狀態）
  - `ORDER_FAILED`：訂單存在但 `order.status = error`（清算失敗，不可終結）
  - `ORDER_ALREADY_FINALIZED`：訂單已為終態（`completed` / `cancelled`），定義不變
- **get_finalize_batch_status 同步更新**：
  - 新增 `raw_data` 欄位於 `orders[]` item（原始行內容；僅解析失敗且 `id` 為 `null` 時有值，其餘為 `null`）
  - `id`、`action` 欄位於解析失敗時允許為 `null`
  - Item Error Code 表新增 `FILE_PARSE_ERROR`、`ORDER_NOT_FINALIZABLE`、`ORDER_FAILED`
  - 補註：`total_count` 包含所有 item（含解析失敗的行）；解析失敗的行建立當下即為 `FAILED` 狀態並計入 `failed_count`
- **結論**：DB 表 `finalize_batch_items` 為**唯一結果來源**，無獨立 result file，銀行端與神坊均可直接查詢 `get_finalize_batch_status` 獲得完整結果與 pagination 支援
- 已同步更新 `batch_finalize_orders.md`、`get_finalize_batch_status.md`

## 2026-07-29 — 全系統 API response 時間精度盤點：統一補齊毫秒精度

- 盤點所有現行 API spec（`docs/api/`，排除已廢除的 `get_order.md`/`finalize_order.md`/`update_member_settings.md`）的 response 時間欄位，統一補上「毫秒精度」說明與 Sample 的 `.000`（或既有 `.999` 日界值不變）
- 修正欄位涵蓋：`bank_get_order.md`（`finalized_at`/`created_at`）、`get_current_rotation.md`（`start_time`/`end_time`、品牌與 campaign 的 `created_at`/`updated_at`；`end_time` 確認為日界，維持 `23:59:59.999` 與 `expired_at` 精度規則一致）、`get_finalize_batch_status.md`（`submitted_at`/`completed_at`/`finalized_at`）、`get_member_orders.md`（`finalized_at`/`created_at`）、`get_member_settings.md`（`last_brand_selection_changed_at`）、`get_member_settings_change_logs.md`（`created_at`）
- **例外**：`get_member_orders.md`／`create_order.md` 的 `transaction_time` 為發卡主機提供之原樣值（passthrough，不參與清算），精度依發卡主機原始輸入，本系統不強制補齊毫秒，排除於本次盤點範圍
- `get_coupons.md`、`get_coupon_detail.md`、`create_order.md`（既有的 `created_at`/`expired_at`）先前已具備正確的毫秒精度，本次未變動

## 2026-07-29 — get_member_orders 新增 campaign_discount_amount，分組鍵擴充

- `coupon_usage_summary[]` 新增 `campaign_discount_amount`（該 campaign 定義之單張券折抵金額，coupon 建立時快照，語意與 `get_coupon_detail.discount_amount` 一致）
- `campaign_name` 範例值改為不含金額的泛用名稱（如「樹配券」），實際折抵金額由 `campaign_discount_amount` 另外提供，由前端自行組成顯示字串（如「樹配券 20」）
- 分組鍵由 `campaign_id`+`campaign_name` 擴充為 `campaign_id`+`campaign_name`+`campaign_discount_amount`：`campaign_discount_amount` 與 `campaign_name` 同為 coupon 建立時的快照值，若 campaign 事後調整折抵金額，同一 `campaign_id` 底下不同批次發行的券可能對應不同的 `campaign_discount_amount`，需一併納入分組鍵才不會被誤合併成一筆
- 已同步更新 `get_member_orders.md`（Sample、Response items、邏輯說明）、`create_order.md`（「`get_member_orders` 用券摘要快照」段落）

## 2026-07-27 — Coupon 狀態機新增 consuming 中間態（create_order 一致性修正）

- **背景**：`create_order` 既有券於流程一開始即被 FIFO 選定，但扣點需呼叫外部 treelife-api（無法納入 DB transaction rollback），新券也是扣點成功後才建立。若選定當下就直接標記 `consumed`，後續扣點或建券發生非預期錯誤時，會產生「訂單未完成、券卻已被視為用掉」的不一致
- **設計**：新增 `consuming` 為 coupon 狀態機的內部中間態：既有券於 FIFO 選定時、新券於扣點成功建立時，皆先標記 `consuming`；待新券段結果確定後，stage 2 結尾執行**最終 transaction**，將涉及的既有券＋新券一併由 `consuming` 轉為 `consumed`，同時 `order.status` 由 `pending` 轉為 `processing`/`error`，確保「券被視為用掉」與「訂單被視為成功」永遠綁定同一次 commit
- **前台可見性**：`consuming` 純屬內部狀態，`get_coupons`／`get_coupon_detail`／`get_coupon_wallet` 一律將其顯示/計入為 `consumed`，不對前端揭露
- **已知缺口（待補充，不在本次範圍）**：若流程於最終 transaction 前中斷，`consuming` 的券將卡在該狀態，回收/收斂機制待補充，與既有的 `order.status = pending` 滯留問題（同樣缺乏自動收斂機制）屬同一類失敗視窗，將一併處理
- 已同步更新 CLAUDE.md（Coupon／Order 狀態 enum）、PRD（§二 Coupon 規則與狀態機表、§三 清算邏輯、§四 訂單生命週期，並補上先前遺漏的 `discount_amount`→`total_discount_amount` 命名統一）、`create_order.md`（既有券段／新券段步驟、兩段 transaction 邊界、changelog 表頭修復）、`get_coupons.md`、`get_coupon_detail.md`、`get_coupon_wallet.md`

## 2026-07-24（訂正）— get_member_orders 改回巢狀設計，取代同日稍早的攤平陣列改動

- 前一則變更記錄（見下方同日條目）將 `get_member_orders` 的用券摘要改為攤平陣列並更名 `coupon_summary`，過早定案；討論後最終結論改回**巢狀設計**：
  - 欄位名維持 `coupon_usage_summary`（不更名為 `coupon_summary`），避免與 `create_order` 既有的物件型 `coupon_summary` 同名混淆
  - 分組鍵為 `campaign_id`+`campaign_name`（沿用同日稍早已定案的 campaign 改名修正），同一組合下的新舊券合併為一筆，透過 `coupon_usage.new_issued`/`coupon_usage.existing` 兩個子物件呈現，前端不需自行合併同 campaign 的多筆資料
  - `tree_points`/`cub_points` 攤平為 `new_issued`/`existing` 內的同層欄位（不額外包一層 `used_points`）
  - 保留「`existing` 應呈現該券原始發行時的歷史點數、非恆零」的修正
  - 命名統一（`total_discount_amount`）、`campaign_name` 快照化等其餘決議不受影響，維持不變
- 已同步更新 `create_order.md`（「`get_member_orders` 用券摘要快照」段落）、`get_member_orders.md`

## 2026-07-24 — create_order/get_member_orders 回應結構定案：命名統一、campaign_name 快照化、get_member_orders 改回攤平陣列

- **命名統一**：`discount_amount` 在代表「加總」語意時一律更名為 `total_discount_amount`（`create_order`、`bank_get_order`、`get_member_orders` 頂層與 `coupon_summary` 內同步），「單張券」的 `discount_amount`（如 `get_coupons`/`get_coupon_detail`/`bank_get_order.coupons_used[]`）維持不變
- **`campaign_name` 新增為 coupon 建立時的快照欄位**（PRD §二 Coupon 規則 1）：快照後不隨 campaign 事後改名回溯變動；`get_coupons.md`、`get_coupon_detail.md` 同步補註
- **`get_member_orders` 的 `coupon_usage_summary` 重新設計為攤平陣列**，更名為 `coupon_summary`（⚠️ 與 `create_order` 的 `coupon_summary` 同名但結構不同：前者為陣列、後者為物件，兩者粒度不同，僅欄位命名巧合相同）：
  - 分組鍵改為 `campaign_id`+`campaign_name`+`is_new_issued` 三者組合，取代上次（2026-07-23）的 `campaign_id` 巢狀合併設計；只有實際使用到的組合才輸出一筆，不強制輸出全零 row
  - `tree_points`/`cub_points` 攤平為同層欄位，取代巢狀 `used_points`；同時修正先前「`existing` 恆為 0」的錯誤——`is_new_issued=false` 應呈現該券原始發行時的歷史點數組成，與 `create_order.coupon_summary.existing` 語意一致
  - 新增範例說明 campaign 改名情境：同一 `campaign_id` 若歷經改名，不同批次發行的券可能對應不同的 `campaign_name`，各自成一筆、不合併
- 已同步更新 `create_order.md`（含「`get_member_orders` 用券摘要快照」段落）、`get_member_orders.md`、`bank_get_order.md`、`get_coupons.md`、`get_coupon_detail.md`、PRD（§二 Coupon 規則）

## 2026-07-23 — 新增客服/營運人工注銷 Coupon 機制（CLI 暫行）

- `coupons.status` 新增第 5 個終態 `voided`，僅可由 `available` 轉入（限未過期），不可逆；重複注銷、狀態不符一律拒絕並報錯
- 新增兩張表：`coupon_manual_actions`（稽核表，記錄操作者 `admin_user_id`、必填 reason、選填 ticket_reference）、`coupon_event_log`（比照 `member_event_logs` 精神新建的 coupon 層級事件表）
- 現階段無後台 CRUD API，由 RD 依規格以 CLI 執行（`coupon_id` + `member_id` 交叉確認 + 單一 DB transaction），僅支援單筆；`voided` 完全不對前台 `get_coupons`/`get_coupon_wallet` 顯示，僅 `get_coupon_detail` 直接查詢時誠實回傳
- 完整資料流規格見新文件 `docs/misc/2026-07-23-coupon-manual-void-mechanism.md`；已同步更新 CLAUDE.md（Coupon 狀態 enum）、PRD（§二 Coupon 規則、§三 狀態機）、`get_coupon_detail.md`（`status` 可回傳值）

## 2026-07-23 — get_member_orders：coupon_usage_summary 改為依 campaign_id 分組，新舊券合併呈現

- 分組鍵由 `campaign_name` + `is_new_issued` 改為 `campaign_id`（新增此欄位）；同一 campaign 若同時有新券與舊券使用，合併為一筆，透過巢狀 `coupon_usage.new_issued` / `coupon_usage.existing` 分別呈現各自的 `quantity`、`total_discount_amount`（原 `discount_amount` 更名）、`used_points`（點數消耗下放至各類別）
- 訂單層級 `point_used` 明訂為各 campaign `coupon_usage.new_issued.used_points` 的加總，屬衍生欄位，非獨立來源
- 已同步更新 `get_member_orders.md`（Sample、Response items、邏輯說明）、`create_order.md`（「`get_member_orders` 用券摘要快照」段落）；PRD 未描述此 API 的 response 欄位細節，無需修改

## 2026-07-23 — get_coupons status 查詢參數改回單選，enum 納入 unsettled

- `status` 查詢參數由可複選 `status[]` 改回單選 `status`，enum 改為 `unsettled`／`available`／`consumed`／`settled`／`expired` 五選一
- `unsettled` 為 API 查詢層級的別名，等同同時查詢 `available` + `consumed`；非 coupon 狀態機（`available`/`consumed`/`settled`/`expired`）的一員，不會出現在 response 的 `status` 欄位
- 已同步更新 `get_coupons.md`（Request Parameters、使用情境、邏輯說明）、PRD（Flow 6）

## 2026-07-23 — get_coupon_wallet 欄位更名：available_coupon_count → unsettled_coupon_count

- 欄位名稱與 `available` 狀態值容易混淆（該欄位實際聚合 `available` + `consumed` 兩種狀態，並非只計 `available`），更名為 `unsettled_coupon_count`，語意改為「尚未走完流程（尚未進入 `settled`/`expired` 終態）的券」
- 已同步更新 `get_coupon_wallet.md`（Response sample、Response items、邏輯說明）、PRD（§二 Coupon Wallet 規則、Flow 6）

## 2026-07-22 — get_coupon_wallet/get_coupons 效能討論最終定案

- `get_coupon_wallet`：移除 366 天時間限制，品牌清單改為顯示所有曾操作過的品牌（不限時間）；`available_coupon_count` 聚合口徑擴大為 `available` + `consumed`
- `get_coupons`：**不採用**先前 SA 建議的「三態收斂（`available`/`used`/`expired`，禁止自由組合）」方案，維持原始四態（`available`/`consumed`/`settled`/`expired`）與可複選 `status[]`；前端改為三個獨立列表呈現——待折抵（`available`+`consumed`）、已折抵（`settled`）、已過期（`expired`），因排序鍵不同的兩個狀態（`settled`/`expired`）現在分開查詢，不需要額外統一排序鍵即可解決原本的效能疑慮
- `get_coupons` 維持不限時間，取消原本 CR 規劃的「僅顯示近一年」免責文字，避免與 `get_coupon_wallet` 顯示所有品牌的邏輯互相矛盾
- 已同步更新 `get_coupon_wallet.md`、`get_coupons.md`、PRD（§二 Coupon Wallet 規則、Flow 6）、`docs/misc/2026-07-17-...效能討論.md`、`docs/misc/2026-07-20-...perf-adjustment-plan.md`

## 2026-07-22 — create_order 銀行↔神坊連線層 timeout 定案：改為非同步 bank_get_order 查詢

- 取代先前待與銀行/SA 確認的兩個前提問題（同 `order_id` 重送機制、bank_get_order 比對後的取消流程），改以「銀行端非同步透過 `bank_get_order` 查詢該筆訂單實際結果，據以更新銀行內部折抵資料」為主要做法，不採用同 `order_id` 重送
- 若查詢結果顯示該筆折抵不應存在（例如銀行端已判定該筆刷卡應取消），仍可透過既有 `batch_finalize_orders`（action=`cancel`）取消／回沖已入帳的折抵
- 已同步更新 PRD §12.3（六角色表格）、`docs/misc/2026-07-16-timeout-待確認事項.md`（第 1 項改為請銀行確認此設計的可行性，而非開放式問題）

## 2026-07-22 — deactivate_member 改為本地寫入成功即完成，與 activate_member 不再對稱

- 決議：`deactivate_member` 只要樹配券平台本身成功寫入本地狀態（`members.is_activated = FALSE` + `member_event_logs`）即回覆成功，不需等待點數系統（`member_unauthorize`）成功；點數系統呼叫改為 best-effort，失敗時觸發告警通知工程團隊另行補正，不影響本次 API 回應
- 移除 `TREELIFE_ERROR` 錯誤碼（不再是 `deactivate_member` 的失敗情境）
- **此調整僅適用 `deactivate_member`**；`activate_member` 維持原設計（點數系統成功才寫入本地），兩者風險方向不同（deactivate 就算點數系統端未同步，本地已擋下新交易，較安全；activate 若點數系統端授權失敗但本地已開通，之後 `create_order` 扣點可能失敗）
- 已同步更新 `deactivate_member.md`、PRD §12.5（拆分為 activate/deactivate 兩個獨立六角色表格）、`docs/misc/2026-07-16-timeout-待確認事項.md`

## 2026-07-21 — get_member_orders 效能討論定案：coupon_usage_summary 改為建單快照

- 取代先前討論的「拆成兩支 API」與「攤平成逐張明細交前端彙總」兩個選項，改為：`create_order` 建單完成當下就計算好 `coupon_usage_summary`（依 `campaign_name` + `is_new_issued` 分組）與 `point_used`，寫入該筆 order 記錄
- `get_member_orders` 直接讀取快照回傳，不再於查詢當下即時 JOIN／GROUP BY，同時解決「列表查詢即時聚合成本」與「單筆訂單用券量大時 response 過大」兩個顧慮；response 結構本身不變
- 已同步更新 `create_order.md`（新增「`get_member_orders` 用券摘要快照」段落）、`get_member_orders.md`、`docs/misc/2026-07-20-coupon-perf-adjustment-plan.md`

## 2026-07-21 — batch_finalize_orders 改回 multipart/form-data + ndjson，移除筆數上限

- 與銀行端溝通後確認：銀行端可在記憶體中逐行組出 JSON Lines（ndjson），不需落地實體檔案，因此同意將 Request 格式由 2026-06-24 定案的 JSON POST 改回 `multipart/form-data`——但這次資料內容改用 ndjson，而非 2026-06-16 曾採用、後於 2026-06-24 移除的 CSV 上傳設計
- 移除單批 1000 筆上限，改以**檔案大小 < 10MB** 作為批次基準，`request_id` 對應同一份檔案固定不變，不再需要 500–1000 筆手動切批
- API 同步驗證範圍限縮為三項：`request_id` 冪等驗證、file size 檢查、file 內容可解析性檢查（`FILE_SIZE_EXCEEDED`、`FILE_PARSE_ERROR`）；原本同步階段擋下整批的 `INVALID_ACTION`（`action` 值不合法）改列為非同步 item-level 錯誤，與 `ORDER_NOT_FOUND`、`ORDER_ALREADY_FINALIZED` 同層級處理
- 已同步更新 `batch_finalize_orders.md`、PRD §6.2
- Response 維持 `200 OK`（無 body）不變，語意上代表「已受理」，實際結果仍需透過 `get_finalize_batch_status` 查詢

## 2026-07-21 — coupon 狀態 enum 統一改為小寫（修正前次誤植）

- 前次（本日稍早）針對 `get_coupon_detail` 的釐清誤把方向定為「DB 小寫、API 層轉大寫回傳」；RD 進一步確認後改為：**API 直接回傳與 DB 一致的小寫值，不做大小寫轉換**
- 影響範圍：CLAUDE.md（權威 enum 定義）、`get_coupon_detail.md`、`get_coupons.md`、`get_coupon_wallet.md`、`deactivate_member.md`、`update_member_auto_redeem_settings.md`、PRD（§二 Coupon 規則／Point Balance 規則／Flow 2／Flow 6）
- 這次調整也順便修正了 PRD 內部原有的不一致：§三 Coupon 狀態機表格本來就是小寫，但 §二 用的是大寫，兩處對不上；統一為小寫後此矛盾一併消除
- 錯誤碼（如 `NO_AVAILABLE_COUPON_AND_POINT`、`TREELIFE_ERROR` 等）不在此次調整範圍內，維持既有 SCREAMING_SNAKE_CASE 慣例

## 2026-07-21 — get_coupon_detail 三點釐清（RD 提問）

- `max_redemptions_per_order` 補註：無快照，即時讀取 campaign 當下設定值，與 `redeem_points`/`tree_points`/`cub_points` 等快照欄位不同
- `status` 補註：DB 欄位為小寫 enum，API 層一律轉大寫回傳；同步補充到 CLAUDE.md 的 Coupon 狀態 enum 定義
- 補上已過期但 DB 狀態未回壓時的顯示邏輯：系統無主動掃描機制批次更新過期券狀態，`status` 顯示須即時比對 `expired_at` 與當下時間，已過期者一律顯示 `EXPIRED`，與 `create_order` 既有券段查詢邏輯（`status = available` 且未過期為兩個獨立條件）保持一致；此原則同步寫入 CLAUDE.md 供全系統其他 API 參照

## 2026-07-17 — activate_member/deactivate_member 補充失敗情境分類

- 討論定論：API 上分兩種情境——(1) 點數系統失敗（含 timeout）：樹配券整筆失敗、狀態不變，此操作具冪等性，可安全重試；(2) 點數系統成功、樹配券本地端寫入失敗：屬非預期錯誤，回 5xx 並觸發 Sentry alert，走人工介入排查
- 已同步更新 `activate_member.md`、`deactivate_member.md`、PRD §12.5、`docs/misc/2026-07-16-timeout-待確認事項.md`（供前端參考最新結論）

## 2026-07-17 — 補充 max_selectable_auto_brand_count 僅服務 auto 的說明

- RD 提問：DB 欄位是否可對齊 `max_selectable_auto_brand_count`、此值是否確定僅給 auto 使用
- 確認：此命名已於 2026-07-02 定案（原名 `max_selectable_brand_count`），DB 欄位對齊屬追上既有 spec，非新決策；業務規則上此欄位現階段確實僅服務 `auto` campaign，`manual` 品牌選擇機制目前無對應執行流程
- 於 `get_current_rotation.md` 邏輯說明與 PRD §4.4 補充：`manual` 品牌若未來需納入選擇上限，須重新設計（可能修改或新增 DB 欄位），非本欄位現有語意涵蓋範圍

## 2026-07-16 — PRD 新增第十二章「網路層 Timeout 因應原則」

- 盤點系統中所有同步跨系統呼叫（create_order↔treelife、create_order 銀行↔神坊、batch_finalize_orders ack、activate_member/deactivate_member↔treelife、update_member_selected_brands）可能因網路層因素 timeout 的情境
- 以「券、點、銀行、前端、營運、客服」六角色格式統一呈現因應做法：
  - create_order→treelife 扣點逾時：既有機制（cronjob 對帳），內容自 §5.3 搬移過來改寫，銀行與客服皆定案為不需得知中間狀態
  - batch_finalize_orders 等待 ack 逾時：定案為冪等重送，`BATCH_REQUEST_ALREADY_EXISTS` 視為受理確認
  - activate_member/deactivate_member→treelife 逾時：定案為直接重試（授權/解除操作本身冪等），不需對帳機制
  - update_member_selected_brands 逾時重送：建議前端先查證（重新呼叫 `get_member_settings`）再決定是否重送，避免誤判「每 N 天一次」額度已用
  - create_order 銀行↔神坊連線層 timeout：待與銀行/SA 確認技術能力後定案，PRD 先留待確認段落
- §5.3「點數端失敗」段落改為指向新章節的指路句

## 2026-07-16 — create_order response 新增 created_at

- 新增 `created_at`：order 於神坊資料庫中的建立時間（stage 1 建單當下），供發卡主機做對帳參考
- 與 request 帶入的 `transaction_time`（刷卡交易時間）為不同欄位，互不影響

## 2026-07-16 — 簡化扣點逾時處理：移除重複的同步階段查詢

- 發現同步階段與每日 cronjob 階段對「確認成功」的處理動作完全相同（皆為呼叫返點退點），沒有理由查兩次
- 簡化為：同步階段 timeout 後不查詢，直接標記「點數結果未定」交每日 04:00 cronjob 統一查詢與退點；未來優化方向（待點數系統支援拆分查詢）則改為同步階段就地查詢並續行發券，不再需要 cronjob
- 已同步修正 `create_order.md`、`CLAUDE.md`、PRD §5.3

## 2026-07-14 — 修正前次誤植：扣點逾時處理的「用點結果確認」機制其實仍有效

前次（本日稍早）改動誤將「用點結果確認」整段查詢機制視為不可用，實際限制範圍較窄：

- **實際限制**：確認扣點**成功／失敗／timeout** 的查詢本身仍可正常運作；限制僅在於「確認成功」時，點數系統**目前無法同時提供** `tree_points`/`cub_points` 細部拆分，缺此資料無法正確發券記帳
- **目前處理**：同步階段（15 秒內）查詢確認成功 → 因缺拆分資料，呼叫**返點**（`return_point`）退點，本次新券段視為失敗；確認失敗 → 走一般失敗路徑；仍未定 → 交每日 **04:00** cronjob 對帳（機制維持現行有效，非未來功能）
- **未來優化方向**：待點數系統支援同步回傳拆分後，確認成功分支改回續行發券並回寫 `tree_points`/`cub_points`，不再需要退點
- 已同步修正 `create_order.md`（含步驟 8 的交叉引用、失敗類型彙整表）、`CLAUDE.md`、PRD §5.3

## 2026-07-14 — 修正扣點逾時處理與實際能力不符（create_order／CLAUDE.md／PRD）

- 點數系統**目前**無法查詢扣點結果、也無法查詢 tree_points/cub_points 細部拆分，先前文件描述的「同步階段 timeout 後查詢確認、仍未定則交每日 cronjob 對帳」機制無法實作
- **目前實作**：timeout 後直接呼叫點數系統退點，將本次點數視為已扣除並全數退還會員（不論實際是否扣點成功），新券段本次視為失敗（不發新券）
- 原設計（用點結果確認＋cronjob 對帳）保留於文件中，改列為**未來優化方向**，待點數系統支援結果查詢後啟用

## 2026-07-14 — create_order response 欄位 summary 更名為 coupon_summary

- 語意不變，僅更名：`summary` → `coupon_summary`（含 `new_issued`/`existing` 兩組彙總結構）
- 同步更新 `create_order.md` 與 PRD §5.2/§5.4/Flow 7a 對應段落

## 2026-07-14 — get_coupons 補上 updated_at 欄位

- `SETTLED` bucket 的排序規則早已定義為依 `updated_at DESC`（finalize 時間），但 response schema 未實際回傳此欄位，說明與資料脫鉤
- 補上 `updated_at`（UTC+8 ISO 8601，毫秒精度）於 `coupons[]`，並將 sample 第二筆改為 `SETTLED` 狀態以對應說明

## 2026-07-14 — 收斂 last_brand_selection_changed_at 與 lazy cleanup 矛盾（AUD-036）

- 既有矛盾：`get_member_settings.md` 明訂「lazy cleanup 不影響 `last_brand_selection_changed_at`」，但 PRD Flow 4 與 Flow 5-1 兩處寫「lazy cleanup 換檔清空時需更新此欄位為舊 rotation 的 `end_time`」——此矛盾先前已被 `docs/reviews/2026-07-06-spec-audit.md`（AUD-036）標記為待釐清
- 決議定案：**lazy cleanup 不更新 `last_brand_selection_changed_at`**，此欄位僅於首次選牌、更換品牌時更新；PRD 兩處已同步修正，`get_member_settings.md` 維持原樣（本就正確）

## 2026-07-14 — get_member_orders coupon_usage_summary 新增新舊券區分

- 新增 `is_new_issued`（Boolean）：`true` 為本次訂單即時發行的新券、`false` 為本次使用的既有舊券，供前端做差異顯示
- 分組鍵同步調整為 `campaign_name` + `is_new_issued`：同一 campaign 若同時有新券與舊券被使用，分兩組回傳，不合併

## 2026-07-14 — 盤點修正：coupon id 未標示 ULID 之處

- `get_coupons.md`、`get_coupon_detail.md`：`id`（券識別碼）欄位說明補上 ULID 型別註記；sample 中 `CPN_001`/`CPN_002` 佔位字串改為 ULID 格式，避免誤導實際格式
- 已核對 `bank_get_order.md`（已正確標註 ULID）；已廢棄的 `get_order.md` 維持不動（歷史紀錄，不再是現行端點）
- `create_order.md`、`get_member_orders.md` 目前 response 皆不含 coupon 層級 `id` 欄位，不受影響

## 2026-07-14 — 修正兩個邏輯錯誤：get_coupon_wallet 範圍、get_coupon_detail 點數拆分

### get_coupon_wallet
- 範圍錯誤修正：品牌清單改為回傳過去一年內（查詢當下 T-366 天，含）有 coupon 發行紀錄的所有品牌，不再限於「當前 rotation 曾選過」的品牌
- 原範圍與 PRD 的 Coupon Wallet 定義（對 `coupons` 表的查詢投影，不綁定 rotation）互相矛盾，且會導致換檔後仍有可用舊券（FIFO 跨 rotation 可用）的品牌從券夾消失
- `brands: []` 條件同步改為「過去一年內無任何品牌換券紀錄」

### get_coupon_detail
- 新增 `tree_points`/`cub_points` 兩種點數明細（取自 `treelife_use_point_log`），`redeem_points` 保留為合計；原本只回傳合計數，不足以呈現「這張券當初動用了哪兩種點數各多少」

## 2026-07-13 — 修正 create_order summary.existing 點數欄位誤植

- 前次（本日稍早）將 `summary.existing.tree_points`/`cub_points` 定義為固定 `0`，理由是「舊券點數已於原始發行時扣除，非本次消耗」——這個理由沒錯，但不代表該顯示 `0`：`existing` 分組本身就已表明這不是本次新消耗，欄位應如實列出該些舊券**原始發行時**的歷史點數組成（取自 `treelife_use_point_log` 的 `used_tree_points`/`used_cub_points` 加總），而非強制歸零
- 已同步修正 `create_order.md`（Response items、對帳彙總說明、sample）與 PRD §5.2/§5.4 對應範例

## 2026-07-13 — PRD 復盤決議定案（品牌入選前置、CANCELLED 歸零、查詢期限、member_event_logs enum）

### create_order（決議 1、5）
- 新券段新增品牌入選前置條件：`member_selected_brands` 須存在 `member_id + brand_id + rotation_id`（當前 active rotation）完全符合之記錄才進入新券清算；未入選僅跳過新券段（舊券照常清算）；未入選且無可用舊券歸入既有錯誤碼 `NO_ACTIVE_CAMPAIGN`（不新增錯誤碼）
- 補註 `pending` 滯留訂單（stage 2 中斷）暫無自動收斂機制，處置方式由營運團隊另行討論

### batch_finalize_orders（決議 2）
- 明訂 `action = CANCELLED` 時訂單 `discount_amount` 歸零（與券狀態轉換同一 transaction），前台以 `discount_amount = 0` + `order_status = cancelled` 顯示「已退回券匣」

### get_member_settings_change_logs（決議 8）
- 「過去 1 年內」精確定義為查詢當下 **T-366 天**（含）；資料不清除，僅查詢範圍有上限

### member_event_logs（決議 6）
- `type` enum 定案為僅此 6 項：`activate_member`、`deactivate_member`、`change_selected_brands`、`system_clear_brands`、`disable_auto_redeem`、`enable_auto_redeem`（權威清單記於 CLAUDE.md）

### 舊表名清理（決議 3 盤點）
- `background.md`、`index.md`、`docs/README.md` 之 `member_brand_change_logs` / 舊 API 名殘留已更新
- `database-schema.md` 過時範圍遠超此表（`auth_status`、`rotation_campaigns`、訂單狀態舊 enum 等），經決議**廢棄並刪除**，schema 文件改由 RD 另行整理；README/docs 索引之對應連結同步移除

### 未排程（決議 7、9）
- 會員啟用歷史後台查詢 API 命名、`manual` campaign 兌換流程：留待未來規劃

## 2026-07-13 — PRD 全文同步至現行 spec（移入 docs/ 後之內容更新）

- §5/§6 全面改寫：兩段清算（既有券段必成／新券段 best effort）、依序發券、兩段 DB transaction、扣點 retry 與每日 cronjob 對帳、order.status 五態（`pending`/`processing`/`error`/`completed`/`cancelled`）
- 廢棄命名全數更新：`max_redemption_per_rotation` → `max_points_per_member`（rotation 屬性）、`finalize_order` → `batch_finalize_orders`（200 OK／`BATCH_REQUEST_ALREADY_EXISTS`）、`ORDER_ALREADY_EXIST` → `ORDER_ALREADY_EXISTS`、`cash_amount` → `order_amount`、`merchant_name` → `store_name`、`member_activation_logs`/`member_brand_change_logs` → `member_event_logs`
- create_order response 同步為 `discount_amount + summary`；Flow 6 券夾改為三層瀏覽並對齊 get_coupons 精簡欄位；Flow 1/§4.4/§9 補 `max_points_per_member`
- PRD §5.1 保留一則待決議標註：`member_selected_brands` 對 create_order 清算的作用未定義（原「用戶已選該品牌」觸發條件與現行 spec 不一致）

## 2026-07-13 — create_order response 對帳結構簡化：coupons_used[] → summary

- 移除逐張 `coupons_used[]` 明細與 `points_used`，改為 `summary`：`new_issued`／`existing` 兩組彙總，各含 `discount_amount`/`tree_points`/`cub_points`
- `existing`（既有券段）點數固定為 `0`：舊券的點數已於其原始發行訂單扣除，非本次消耗
- 對帳恆等式簡化為：`summary.new_issued.discount_amount + summary.existing.discount_amount == discount_amount`
- `bank_get_order` 目前仍保留原逐張 `coupons_used[]`/`points_used` 結構，尚未同步簡化，待確認是否比照調整

## 2026-07-13 — max_points_per_rotation 更名為 max_points_per_member ＋ get_current_rotation 補跟 quota 規則變更

### 命名校正（影響 CLAUDE.md／create_order.md／get_current_rotation.md）
- `max_points_per_rotation`（rotation 屬性、跨品牌合計點數上限）更名為 `max_points_per_member`，語意不變
- `get_current_rotation` 此前未跟上 2026-07-06/07-08 已定案的 quota 規則變更：campaigns 陣列移除已廢棄的 `max_redemption_per_rotation`（campaign 屬性、計張數），新增 rotation 層級的 `max_points_per_member` 欄位

## 2026-07-13 — order.status 實際欄位值校正（六態→五態）＋ get_member_orders 補齊列表畫面欄位

### order.status 命名校正（影響 create_order／bank_get_order／batch_finalize_orders／get_member_orders／CLAUDE.md）
- 實際 DB 欄位值為五態，非先前文件所載六態：`waiting_finalization` 更名為 `processing`；`failed` 更名為 `error`
- 原「`processing`＝清算中」之暫態定義自 enum 移除，該過程期間狀態維持 `pending` 直到清算結束（不落地為獨立的清算中狀態）
- `get_member_orders` 可見狀態相應改為 `processing` \| `completed` \| `cancelled`（剔除 `pending`、`error`）

### get_member_orders 新增前端列表畫面欄位
- 新增 `store_name`：`create_order` 自 2026-06-25 起已有此快照欄位（供前台訂單列表顯示門市名稱），此前漏未於 `get_member_orders` 回傳，此次補齊，原樣呈現不做品牌/門市對應轉換
- 新增 `coupon_usage_summary[]`：依 `campaign_name` 分組聚合的券使用摘要（`campaign_name`、`discount_amount`、`quantity`），非逐張 `coupons_used` 明細，不影響「前台不提供單筆訂單明細查詢」的既有原則
- 新增 `point_used`：本次訂單**新發券**部分消耗的 `tree_points`/`cub_points`；沿用既有券不產生新的點數消耗，故不重複列出
- 訂單取消（`order_status = cancelled`）時的顯示邏輯純依既有欄位判斷：`discount_amount = 0` 且 `order_status = cancelled`，前端據此顯示「已退回券匣」，不新增額外旗標欄位；`coupon_usage_summary[].discount_amount` 於取消訂單仍為原始計算值，僅前端顯示邏輯依 `order_status` 切換

## 2026-07-13 — 前台券 API 依前端頁面需求校準（get_coupons 精簡化、get_coupon_detail 有效期間定義）

### get_coupon_detail
- 明確定義 `created_at` 即為券「有效期間」之起始時間，與 `expired_at`（迄）合組完整起訖區間
- `created_at` 補齊毫秒精度，與 `expired_at` 一致

### get_coupons
- Response 精簡化：`coupons[]` 移除列表畫面不需要的 `brand`、`redeem_points`、`discount_rate`、`max_redemptions_per_order`、`created_at`；`campaign` 巢狀物件改為扁平 `campaign_name`
- 同一狀態 bucket 排序規則調整：`AVAILABLE`/`CONSUMED`/`EXPIRED` 改為 `expired_at DESC`、`id ASC`；`SETTLED` 改依 `updated_at DESC`（finalize 時間）、`id ASC`（原統一規則為 `expired_at ASC`、`created_at ASC`、`id ASC`）

## 2026-07-09 — create_order / bank_get_order 新增 coupons_used[] 對帳明細

### 發卡主機對帳明細
- `create_order` 與 `bank_get_order` response 新增 `coupons_used[]` 陣列，列出本次訂單所用的所有券（含舊券與新券），兩支 API 同結構
- 每張券含 `is_new_issued`（是否本次訂單即時發行）、`discount_amount`、`redeem_points`，以及**本次**消耗之 `tree_points`/`cub_points` 點數拆分
- 舊券（`is_new_issued = false`）本次不扣點，`tree_points`/`cub_points` 固定為 `0`（歷史成本記於 `redeem_points`）
- `cub_points`（小樹點信用卡）為銀行發行點數，是發卡主機對帳的主要依據；`tree_points`（小樹點生活）為神坊端點數，一併列出供完整核對
- 對帳恆等式：`Σ coupons_used[].tree_points == points_used.tree_points`、`Σ coupons_used[].cub_points == points_used.cub_points`、`Σ coupons_used[].discount_amount == discount_amount`
- `bank_get_order` 提供事後批次對帳重查（明細與 `create_order` 建單當下回傳者一致）；`failed` 訂單 `coupons_used[]` 為空陣列、`points_used` 皆為 0

## 2026-07-08 — create_order 兩段清算與 order 狀態機定案（SA reviewed）

### Order 狀態機（新）
- 新增 `order.status` enum：`pending` → `processing` → `waiting_finalization`／`failed` → `completed`／`cancelled`，取代舊二態 `PROCESSING`/`FAILED`
- `create_order` 清算改為兩段 DB transaction：stage 1（建單 + 既有券段清算），stage 2（新券段扣點發券後 update 併回同筆 order）
- 建單成敗回歸單一條件 `discount_amount > 0`（`waiting_finalization`），否則 `failed`
- 新券段失敗分兩類，皆不改變成敗判定：
  - 點數端失敗（treelife 扣點 fail/timeout）→ retry + 每日 cronjob 對帳（成功則退點、失敗不處理、仍 timeout 告警）
  - 我方失敗（扣點成功但發券寫入失敗）→ 孤兒點數，5xx 非預期錯誤、人工善後
- `batch_finalize_orders` 終結前置為 `order.status = waiting_finalization`；COMPLETED → `completed`、CANCELLED → `cancelled`

### Rotation / quota 規則
- `max_redemption_per_rotation`（campaign 屬性、計張數）→ `max_points_per_rotation`（**rotation 屬性**、跨品牌合計點數上限）
- `max_points_per_rotation` 與 `max_redemptions_per_order` 之值 `0` 一律代表無上限
- 跨品牌並發防超用機制移交 RD 技術規格，不在 API spec 範圍

### create_order 錯誤碼與檢查調整
- 移除 `MEMBER_EXCEED_PER_ORDER_QUOTA`（能進新券段即代表 per-order 未占滿，不存在此失敗情境）
- 移除前置 `BRAND_NOT_FOUND`：`brand_id` 不再前置存在性檢查，不存在/無效者於清算階段自然歸入 `NO_ACTIVE_CAMPAIGN`
- `AUTO_REDEEM_NOT_ENABLED_FOR_BRAND` → `AUTO_REDEEM_NOT_ENABLED`，釐清為**會員層級**（`members.auto_redeem_enabled`），品牌無獨立 auto disable
