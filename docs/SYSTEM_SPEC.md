# YOLO11 檢測系統現況規格（as-built）

這份文件記錄系統**目前實際怎麼運作**。內容全部取自程式碼與設定檔，不是設計目標。
哪些地方應該改、目標值該定多少，集中寫在 [§9 已知落差](#9-已知落差) 與 [§10 待決定事項](#10-待決定事項)。

| 項目 | 內容 |
|---|---|
| 基準日期 | 2026-12-04 |
| 基準版本 | inference **2.8.3**（main `0e0acf7`）· training **0.10.1**（main `522909e`） |
| 範圍 | 推論站（`yolo11_inference`）、訓練（`Yolo11_auto_train`），以及兩者之間的檔案合約 |
| 出處寫法 | `I/` 代表 yolo11_inference，`T/` 代表 Yolo11_auto_train，格式為 `檔案:行號`。行號會隨程式修改飄移，有疑義時以程式碼為準 |

**狀態**

| 狀態 | 意思 |
|---|---|
| 已實作 | 程式確實在執行 |
| 停用 | 程式有，但預設關閉 |
| 無作用 | 設定了卻沒有效果，或行為與預期不符 |
| 待決定 | 需要業務或產線訂目標 |

**編號前綴**：`SCP` 範圍、`INS` 檢測、`DEC` 判定、`DAT` 資料、`ENV` 環境、`OPS` 現場運作、`REL` 發版、`LIF` 訓練與部署、`GAP` 落差、`TBD` 待決定。

> 本 repo 是公開的，所以這份文件不寫產線產量、良率、人名、密碼與內部位址。需要這些數字時，請查站上資料庫 `Result/inspection_records.sqlite3`。

**維護規則**：
- 改了程式行為，就在同一個 PR 更新對應的規格列。
- §10 有了決定後，把目標值寫回 §2–§5 對應的規格列，再把該項從 §10 移除。

---

## 1. 系統範圍

系統由兩個專案組成，彼此不互相 import，只透過檔案與子程序溝通。路徑由工作區根目錄的 `workspace.yaml` 統一定義。

整個系統是一個循環：

```text
相機取像與判定 → Result 存檔 → 複核標註 → 交接訓練 → 重新訓練 → 部署關卡 → 寫入 models/ →（有生效中檢測發版時）啟用候選發版 → 相機取像與判定
```

部署只寫入 `models/`。產品有生效中的檢測發版時，產線讀的是發版固定的設定快照，要在推論端「工程控制台 → 模型補訓」第 5 步（上線）啟用候選發版後，才會改用新模型。

| 編號 | 規格 | 現況 | 狀態 | 出處 |
|---|---|---|---|---|
| SCP-01 | 推論站：Windows 產線電腦上的 PyQt5 程式，負責取像、判定、存檔、複核 | 工位目前從原始碼執行（`I/start.bat`）；打包的 exe 由推論 repo 的 main CI 建置並驗證，工位沒有使用 | 已實作 | `I/GUI.py` |
| SCP-02 | 訓練專案：整理資料、訓練、評估、匯出 ONNX，通過部署關卡後寫入推論站的 `models/` | 由工程人員執行 | 已實作 | `T/src/picture_tool/tasks/deploy.py` |
| SCP-03 | 路徑合約：訓練資料、推論模型、站點資料、檢測結果放在哪裡 | `Yolo11_auto_train/data`、`yolo11_inference/models`、`station_data/yolo11_inference`、`Result` | 已實作 | `workspace.yaml` |
| SCP-04 | 權限：軟體實際只有兩種身分，未輸入 PIN 的人與 PIN 持有者 | 手冊另外定義了操作員、班組長、工程三種角色，但班組長也用工程 PIN | 無作用 | `I/app/gui/panels/control_panel.py`；`I/docs/manuals/OPERATOR_MANUAL.md:14-18` |

### 產品與區域

| 產品／區域 | 後端 | 實際使用情形 |
|---|---|---|
| Cable1/A | YOLO | 使用中 |
| LED/A | YOLO | 只有零星紀錄；LED/B、C、D 已設定，但從未檢測過 |
| PCBA1/A、B | YOLO | 目前沒有在檢測 |
| PCBA1/B | anomalib | 只有測試紀錄；模型已於 10-20 用 anomalib 2.7 重新訓練，但用的是 YOLO split，戳記沒有 `input_transform`，2.0.1 起工位會拒絕載入 |

---

## 2. 各產品檢測規格

> **注意：Cable1/A 實際依據的不是 config.yaml，而是一個未驗證的發版。**
> 站上啟用中的檢測發版是 `inspection-v1.0.10`。它的啟用模式是 **RISK_ACCEPTED（接受風險）**，發版本身的狀態是 DRAFT。這個發版把 Cable1/A 固定在三樣東西上：v1.0.6 的設定快照、一份顏色基準、顏色修訂 color-v1.0.3。
> 所以現場行為以快照為準。例如重複框過濾在快照裡設為 `suppress`（刪除），但目前的 config.yaml 寫的是 `report_only`（只回報）。
> 工程頁的「編輯目前檢測參數」從 inference 2.5.0 起顯示這份快照的值（例如 `suppress`）；改規則參數會建立候選發版，驗收並上線後才生效；存檔開關與輸出資料夾仍是站點設定，存檔即生效。
> 2.7.0 起每筆新紀錄都會記下判定當時的發版編號（DAT-03）；更早的紀錄沒有這一欄。
> 出處：`station_data/.inspection_releases/active`；`I/core/detection_system.py:555-598`；`I/core/services/inspection_release_store.py:82-111`

| 產品／區域 | 模型權重 | conf／iou | 判定步驟 | 預期物件 |
|---|---|---|---|---|
| Cable1/A | `Cable1_A_v1.0.6_20260727.onnx` | 0.4／0.45 | 顏色 → 重複框過濾 → 數量（嚴格）→ 線序 | 由左到右：紅、綠、橙、黃、黑、黑 |
| LED/A–D | `LED_color_mixing_v1.0.0_20260210.onnx` | 0.3／0.45 | 顏色 → 數量（嚴格） | 各 9 顆同色：A 白、B 紅、C 綠、D 藍 |
| PCBA1/A | `best.onnx` | 0.9／0.45 | 數量（嚴格）；推論時另做位置檢查 | J5-1、J5-2、C22B、J6、J7 |
| PCBA1/B（YOLO） | `best.onnx` | 0.4／0.45 | 數量（嚴格）；推論時另做位置檢查 | J2-1、J2-2、C22A、J3、J4 |
| PCBA1/B（anomalib） | `model.ckpt`（EfficientAd） | 門檻 0.5 | 異常分數 > 0.5 判 NG | 無 |

所有模型都在 CPU 上執行，輸入縮放到 640×640。四個 LED 區域的權重檔名相同，但檔案內容各不相同。

### Cable1/A

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| INS-CBL-01 | 線序檢查：依框中心的 x 座標由左到右排序，6 條線的類別必須完全符合 | 紅、綠、橙、黃、黑、黑 | 已實作 | `I/models/Cable1/A/yolo/config.yaml:41-49`；`I/core/pipeline/steps.py:489-535` |
| INS-CBL-02 | 顏色檢查（stats）：最大色塊的占比必須達到該顏色的門檻 | 黑 0.20、黃 0.20、橙 0.25、紅 0.25、綠 0.30，其他顏色 0.35 | 已實作 | `I/core/stats_color_checker.py:26,50-63`；color-v1.0.3 |
| INS-CBL-03 | 量到的顏色與 YOLO 判的類別不同時，判顏色不符。即使是 YOLO 認錯、顏色本身量對了，仍判 NG | `COLOR_MISMATCH` | 已實作 | `I/core/color_checker.py:462-468` |
| INS-CBL-04 | 數量檢查（嚴格）：缺件和多件都判 NG | 以顏色校正後的類別計數 | 已實作 | `I/core/pipeline/steps.py:363-447` |
| INS-CBL-05 | 跨類別重複框過濾：同一條線被框成兩個不同類別時，只保留與顏色一致的那個框 | IoU ≥ 0.9、中心距離比 ≤ 0.1、面積相似度 ≥ 0.8；發版快照設為刪除 | 已實作 | `I/core/pipeline/steps.py:174-317` |
| INS-CBL-06 | 位置檢查 | 已校正完成（中心模式 180.9 px），但沒有啟用 | 停用 | `I/models/Cable1/A/yolo/config.yaml:60` |

### LED/A–D

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| INS-LED-01 | 顏色檢查（color_qc）：色彩直方圖的 L1 距離不得超過該顏色的門檻 | 藍 0.7、綠 0.4、紅 1、白 1，另有 S／V 百分位規則 | 已實作 | `I/core/color_qc_enhanced.py:310-386` |
| INS-LED-02 | 每個區域的候選顏色只有預期的那一種，所以只比對距離，不會判成其他顏色 | — | 無作用 | `I/models/LED/*/yolo/config.yaml` |
| INS-LED-03 | 數量檢查（嚴格）：缺件和多件都判 NG（2.8.1 起）。沒有線序檢查 | 每區 9 顆，取自設定，還沒和圖面核對（TBD-04） | 已實作 | `I/models/LED/*/yolo/config.yaml`（`pipeline`、`steps.count_check`） |

### PCBA1/A、PCBA1/B

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| INS-PCB-01 | PCBA1/A 位置檢查（區域模式）：元件必須落在預期區域的邊界內 | 邊界容差 6.78 px | 已實作 | `I/models/PCBA1/A/yolo/config.yaml:42-44,97` |
| INS-PCB-02 | PCBA1/A 缺槽補救檢查：補救結果會被後面的數量檢查覆蓋，到不了最終判定 | 已啟用但被覆蓋 | 無作用 | `I/core/pipeline/steps.py:422` |
| INS-PCB-03 | PCBA1/B 位置檢查（中心模式），並用中位數平移做板件對位 | 25 px | 已實作 | `I/models/PCBA1/B/yolo/config.yaml:31-33,86` |
| INS-PCB-04 | 位置檢查在兩種情況下讓板件 NG：任一元件判為 WRONG；或應有的零件缺可用的標準框（2.8.1 起），原因會寫出零件。標準框不齊的零件，同類全部標 UNKNOWN。UNEXPECTED、UNKNOWN、INVALID 這些標記本身不影響判定 | 每個零件要有一個能算出中心點的標準框，同類有 n 個就要 n 個；名稱要完全相同 | 已實作 | `I/core/position_validator.py`（`find_missing_standard_boxes`、`evaluate_status`）；`I/core/pipeline/steps.py`（`check_standard_boxes`） |
| INS-PCB-05 | PCBA1/B 異常偵測（anomalib）：異常分數嚴格大於門檻才判 NG | 門檻 0.5；目前是基準模型，沒有用異常樣本驗證過；repo 內的模型包用 YOLO split 訓練，2.0.1 起載入時會被拒絕（見 INS-PCB-06） | 停用 | `I/core/anomalib_lightning_inference.py:407`；`I/config.yaml:12` |
| INS-PCB-06 | anomalib 模型載入前先比對相容性戳記，不符就拒絕載入；YOLO 不受影響 | 比對 schema 2、anomalib 主次版本、checkpoint sha256；探針分數容差為 1e-4 + 1e-3 × \|預期值\|；2.0.1 起另比對 `input_transform` 與工位實際餵給模型的格式（letterbox 成 `imgsz`、黑邊、INTER_AREA、JPEG），缺少或不同就拒絕，ERROR 會寫出原因；2.0.2 起載入時不連網路取 backbone 的預訓練權重（離線工位原本載不起預訓練的 PatchCore／PaDiM），權重只來自 checkpoint | 已實作 | `I/core/anomalib_lightning_inference.py:106-151,231`；`I/core/anomalib_station_input.py:40,62` |
| INS-PCB-07 | 融合模式（YOLO 與 anomalib 同時跑）：任一方出錯就判錯誤，任一方 NG 就判 NG | 每一方最多等 1 秒 | 停用 | `I/core/fusion_inference.py:95-229` |

---

## 3. 判定規則

每次檢測都依下列順序執行。判定步驟只會把結果降為 NG，不會中斷後面的步驟，所以每個步驟一定會執行完。

1. **防呆**：系統忙碌或流程已在執行時，判 `ERROR`；操作員取消時，判 `CANCELED`。
2. **準備資源**：切換模型、做 ONNX 預檢、載入顏色模型。顏色模型載入失敗時判 `ERROR`（預設 fail-closed）。
3. **取像**：相機失敗時判 `ERROR`。
4. **推論**：YOLO 依原始類別算出缺件、位置與非預期物件。推論出錯時判 `INFERENCE_ERROR`，同步流程不存檔。
5. **判定步驟**：依設定的順序執行，例如顏色 → 重複框 → 數量 → 線序。
6. **彙整（finalize）**：任一訊號失敗就判 `DETECTION_FAIL`，否則判 `PASS`。彙整會重新計算一次，所以前面暫時標記的 NG 也可能被清除。
7. **存檔**：寫入影像、紀錄和資料庫。存檔失敗時，整筆改判 `ERROR`。

出處：`I/core/detection_system.py:1228-1413`；`I/core/pipeline/finalize.py:73-127`；`I/core/pipeline/steps.py:546-625`

### 判定結果

| 結果 | 什麼情況會出現 |
|---|---|
| `PASS` | 彙整時沒有任何失敗訊號 |
| `DETECTION_FAIL` | 任一判定訊號失敗，也就是產品 NG |
| `INFERENCE_ERROR` | 推論後端出錯或模型未載入；融合模式逾時、其中一方出錯或異常模型沒有載入；2.7.0 起，後端沒有回傳有效的判定、異常分數缺少或無效也算 |
| `ERROR` | 系統忙碌、設定／模型／顏色模型載入失敗、相機失敗、程式例外、存檔失敗 |
| `CANCELED` | 操作員取消 |

### NG 原因代碼

出處：`I/core/decision_engine.py:15-97`，BOARD_ALIGNMENT 另見 `I/core/position_validator.py:457`。

| 代碼 | 什麼情況會產生 | 狀態 |
|---|---|---|
| `MISSING` | 有缺件 | 已實作 |
| `UNEXPECTED_COMPONENT` | 出現預期清單以外的物件，或嚴格模式下數量過多 | 已實作 |
| `COLOR_MISMATCH` | 顏色檢查不通過 | 已實作 |
| `SEQUENCE_MISMATCH` | 線序不符（數量不同或順序不同） | 已實作 |
| `WRONG_COMPONENT` | 槽位放錯元件；只有啟用位置檢查的產品才會出現 | 已實作 |
| `POSITION_SHIFT` | 任一元件的位置判為 WRONG | 已實作 |
| `ANOMALY_DETECTED` | anomalib 判定異常；融合模式下，只有沒有其他原因時才記錄這個代碼 | 已實作 |
| `INFERENCE_ERROR` | 推論錯誤或系統錯誤；位置設定讀不到（2.7.0 起）或缺標準框（2.8.1 起）的 NG 也記這個代碼 | 已實作 |
| `BOARD_ALIGNMENT` | 板件對位品質不合格；以現有設定不可能觸發 | 無作用 |
| `LOW_CONFIDENCE` | 程式有定義，但從來不會產生 | 無作用 |

---

## 4. 輸出與資料

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| DAT-01 | 影像存放位置 | `Result/日期/產品/區域/結果/{original, preprocessed, annotated, cropped, metadata}/偵測器/` | 已實作 | `I/core/services/results/path_manager.py:57-121` |
| DAT-02 | 每筆檢測寫一份設定快照 JSON，內容包括判定、原因、偵測框、顏色、線序，以及完整的生效設定 | schema 2 | 已實作 | `I/core/services/results/handler.py:614-707` |
| DAT-03 | 每筆檢測寫入 SQLite 資料庫（WAL 模式）和 `results.xlsx`（17 欄）；2.7.0 起資料庫與紀錄檔 JSON 記下判定當時生效的檢測發版（`inspections.inspection_release`；沒有生效發版記 `UNRELEASED`，舊紀錄空白） | schema v3；資料表 inspections、ai_predictions、inspection_artifacts、review_events、maintenance_events、inspection_sync_outbox | 已實作 | `I/core/services/inspection_database.py:13,290-411` |
| DAT-04 | NG 證據裁切圖：只有缺件、放錯、位置偏移會產生，所以 Cable1 和 LED 永遠不會有 NG 裁切圖 | — | 已實作 | `I/core/services/results/crops.py:99-155` |
| DAT-05 | 存檔開關（存原圖、只存 NG、JPEG 品質等）：模型設定裡的值蓋過全域設定（2.5.0 起；之前只讀全域，GAP-07）。有生效發版時屬站點欄位，取自現場 `config.yaml` | 全域預設全部都存、JPEG 品質 95；LED A～D 設定只存 FAIL、JPEG 90 | 已實作（inference 2.5.0） | `I/core/model_config_fields.py`；`I/core/services/model_manager.py` |
| DAT-06 | 磁碟保留空間：每次存檔前檢查，空間不足時整筆判 `ERROR` | 1024 MB | 已實作 | `I/core/services/results/handler.py:709-732` |
| DAT-07 | 資料庫自動備份：每次存檔後檢查，最新一份備份超過間隔就再備份一次 | 每 24 小時；舊備份永遠不清理 | 已實作 | `I/core/services/inspection_maintenance.py:624-689` |
| DAT-08 | 影像保存期限：PASS 30 天、NG 前處理圖 90 天、NG 全部影像 180 天 | 自動清理預設關閉，從來沒有執行過 | 停用 | `I/core/services/inspection_maintenance.py:36-55`；`I/core/config.py:201` |
| DAT-09 | 日誌：每天一個檔案，按大小滾動，20 MB × 10 份；不會依天數刪除 | — | 已實作 | `I/core/logging_config.py:57-71` |
| DAT-10 | 同步到公司伺服器：HTTPS、Bearer token（只從環境變數取得）、冪等鍵；只傳紀錄，不傳影像 | 停用中，但待送佇列一直在累積全部歷史紀錄 | 停用 | `I/core/services/inspection_sync.py:109-156,236-285` |

---

## 5. 執行環境與現場運作

### 執行環境

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| ENV-01 | 作業系統 | 只支援 Windows x64 | 已實作 | `I/GUI.py:8` |
| ENV-02 | 啟動前硬性檢查套件版本，不符就不啟動 | Python 3.11、torch 2.13.0、torchvision 0.28.0、onnxruntime 1.23.2、PyQt5 5.15.11 | 已實作 | `I/tools/check_runtime_environment.py:13-27` |
| ENV-03 | 只用 CPU 推論；啟動時把 OpenMP 設成被動等待，避免它跟 ONNX Runtime 搶 CPU | `OMP_WAIT_POLICY=PASSIVE` | 已實作 | `I/GUI.py:16-20`；`I/main.py:20` |
| ENV-04 | Visual C++ 2015–2022 執行階段（ONNX Runtime 需要） | 啟動時不檢查，只在錯誤訊息裡提示 | 無作用 | `I/core/runtime_preflight.py:131-133` |
| ENV-05 | 建置 exe 後的驗證：做 ONNX Runtime 預檢，並在 exe 裡實際載入每個 anomalib 模型 | 相機 SDK 不在啟動或建置的檢查範圍內 | 已實作 | `I/verify_build.py:213,239` |
| ENV-06 | 系統檢查工具的硬體建議 | 可用磁碟 ≥ 1 GB，建議 4 個邏輯核心；沒有定義記憶體下限和節拍 | 待決定 | `I/tools/system_check/spec.py:143-176,285-352` |

### 相機與光源

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| OPS-01 | 相機：開啟第一台偵測到的海康 GigE 或 USB3 相機（獨占），連續取像，沒有硬體觸發 | 3072×2048、BayerRG8 | 已實作 | `I/camera/MVS_camera_control.py:117,298-353` |
| OPS-02 | 曝光：關閉自動曝光。每次檢測前套用該模型的曝光值，值有變才重設並等待穩定：等 0.1 秒、清除相機緩衝，再一律丟掉 3 張（2.1.3 起；之前清除成功就不丟，換曝光後的第一張仍是舊曝光） | Cable1/A 曝光 22397 µs、增益 23 | 已實作 | `I/core/detection_system.py:650-806` |
| OPS-03 | 程式沒有控制的相機參數 | 白平衡、Gamma、自動增益、黑階、幀率 | 待決定 | 非廠商程式中都找不到引用 |
| OPS-04 | 開線校正：相機就緒時**不會**自動校正。相機就緒、產品選定後跳出「開線校正」視窗；操作員確認治具上是黃金樣本後，才依亮度目標值調整 LED 與曝光。結果只在這次相機連線有效，換產品或相機重連就作廢。狀態為 NEEDS_TARGET、PENDING、RUNNING、FAILED 時擋下相機檢測（用存檔圖片檢測不擋）；工程 PIN 可「工程略過」，改用設定檔的曝光檢測。2.1.0 起站點沒有亮度目標值時也擋（NEEDS_TARGET，頂端顯示「開線：未設目標亮度」）：工程按「設定目標亮度（需 PIN）」開光源校正視窗，在黃金樣本上存下目標後，才進入一般開線校正；目標不取自當下畫面。2.1.0 之前這類站點不擋，直接用設定檔或全域預設的曝光。2.2.0 起，用新模型「用相機拍」拍照的新產品，照片是在目標亮度下拍的，部署後新模型頁把目標寫入它的設定檔，第一次開線不會停在 NEEDS_TARGET。2.2.1 起，自動調光每改一次曝光，先等待、清除相機緩衝、丟 3 張再量亮度（之前只等 0.2 秒、丟 1 張，12 次中 5 次量到舊曝光，曾停在範圍外）。2.2.2 起，沒有目標的產品打開光源校正時預設帶入 46 ± 1（之前是 128 ± 4） | Cable1/A 目標 46.0 ± 1.0；LED、PCBA1 沒有目標，2.1.0 後第一次用相機檢測要工程設定；新產品預設 46.0 ± 1.0 | 已實作 | `I/app/gui/line_start_state.py`；`I/app/gui/line_start_handler.py`；`I/core/services/auto_calibrator.py`；`I/core/services/camera_settle.py` |
| OPS-05 | 相機斷線：連續失敗 5 次就判定斷線 | 自動重連次數設為 0，也就是不會自動重連 | 停用 | `I/core/config.py:157-159` |
| OPS-06 | LED 光源控制：透過序列埠 | 115200 baud，每 30 秒送一次保持連線 | 已實作 | `I/core/services/light_controller.py` |

### 觸發與效能

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| OPS-07 | 手動檢測：按一次開始，取一張、判一張 | — | 已實作 | `I/app/gui/main_window.py:2041-2095` |
| OPS-08 | 自動觸發：偵測到產品放上來、靜止清晰後自動拍照判定（7 個狀態的狀態機） | Cable1/A：面積門檻 76944、出現 2 幀、穩定 3 幀、冷卻 250 ms，約 404 ms 觸發；只有 Cable1/A 有設定 | 已實作 | `I/core/auto_trigger.py`；`I/models/Cable1/A/auto_trigger.yaml` |
| OPS-09 | 推論逾時：只在融合模式生效，而且無法真正中斷推論；單獨跑 YOLO 或 anomalib 都沒有逾時 | 全域 1 秒 | 無作用 | `I/core/fusion_inference.py:95-117` |
| OPS-10 | 實測延遲：Cable1/A 驗收集 250 張，完整流程，2026-10-20 在新環境量測 | p50 107 ms、p95 133 ms | 已實作 | `I/CHANGELOG.md` |
| OPS-11 | 節拍或每件檢測時間的要求 | 沒有定義 | 待決定 | — |

### 權限（工程 PIN）

- PIN 用 PBKDF2-SHA256 雜湊後，存在 Windows 使用者設定裡。
- 連續錯 5 次鎖 30 秒。第一次使用時強制更改預設值。
- 離開工程頁面或按「鎖定」後就失效。**沒有閒置自動上鎖。**
- 手冊把 PIN 定位為「防止誤操作」，不是資安機制。

| 需要 PIN | 不需要 PIN |
|---|---|
| 相機連線與切換、選擇圖片 | 切換產品、區域、模型 |
| 模型與顏色版本、發版管理、驗收、編輯模型設定 | 啟用與開始自動觸發 |
| 模型補訓（複核、送訓、驗收、上線）、新模型、開啟訓練工具 | 查詢檢測紀錄、匯出 Excel |
| 顯示與輸出開關、校正自動觸發門檻 | 光源校正（會寫入曝光、增益、目標亮度）、每日黃金樣本檢查 |
| 更改 PIN、建立或取代黃金樣本基準 | 重新載入模型、重設班別統計 |
| 略過開線校正（工程略過） | 開線校正（操作員確認黃金樣本後校正光源） |
| 從開線校正視窗設定目標亮度（產品沒有目標時，2.1.0 起） | |

模型類型（YOLO／anomalib／融合）也能在頂列切換：2.1.1 起頂列分成「產品」與「模型」兩個選單，產品選單每個產品／區域只有一筆，模型選單列出所選產品的類型（YOLO 排第一；只有一種時顯示為灰色、不能點開）。在頂列換產品時模型一律回到 YOLO；自動模式鎖住兩個選單。2.1.0 曾把類型併進產品選單（`PCBA1 · B · YOLO`、`· Anomalib`、`· 混合` 各一筆），因產品清單會隨模型數增加而改掉。工程控制台「一般與安全」的模型選項保留並同步。目前只有 PCBA1/B 有不只一種模型（`I/app/gui/panels/top_bar.py`）。

工程控制台的分頁是：版本與上線、模型補訓、新模型、設備與系統、一般與安全。沒有「訓練工作台」分頁；完整的訓練工具由「模型補訓」頁「其他工具」裡的按鈕開啟（`open_operator_training.bat --open`）。2.8.0 起按鈕會顯示「開啟中…約 10 秒」與「訓練工具（已開啟）」，已開啟時再按會把視窗帶到最前面；開不起來時跳出視窗寫明原因。

出處：`I/app/gui/panels/control_panel.py:46-822,1105-1121`；`I/app/gui/main_window.py:453-515,608-659`；`I/app/gui/view_builder.py:272-314`；`I/app/gui/line_start_handler.py:272-294`

---

## 6. 發版、版本與回滾

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| REL-01 | 啟用模型版本：權重的 sha256 必須跟清單一致，而且必須有設定快照。站點在地欄位（曝光、增益、校正、存檔設定等 19 個）保留現場的值 | config.yaml 最後才寫入；啟用和回滾都需要 PIN | 已實作 | `I/core/services/model_version_registry.py:29-94,287-428` |
| REL-02 | 檢測發版：把模型、設定快照、顏色基準綁成一個不可變的版本。啟用時記錄操作者和原因，執行時逐一驗證 sha256 | 狀態 DRAFT／TESTED／BLOCKED；啟用模式 FULL／LIMITED_TRIAL／RISK_ACCEPTED | 已實作 | `I/core/services/inspection_release_store.py`；`I/core/services/inspection_release_models.py:40-126` |
| REL-03 | 發版政策：FULL 必須完全沒有警告。草稿、有錯誤、有漏檢、顏色漏檢率未知這些警告，不會擋下 LIMITED_TRIAL 和 RISK_ACCEPTED | Cable1/A 目前是 RISK_ACCEPTED，驗證紀錄為 fp 4、fn 0，顏色漏檢率未知 | 待決定 | `I/core/services/inspection_release_models.py:75-126` |
| REL-04 | 黃金樣本檢查：開班前由人工執行，比對顏色差異和重複性 | Cable1/A 上限：ΔE 10.32、重複性 2.75，保留餘裕 0.6；結果不會擋下生產 | 已實作 | `I/core/services/golden_sample.py:874-933`；`I/app/gui/main_window.py:1966-1984` |
| REL-05 | 正式上線檢查表要求：位置檢查必須啟用，並用實際治具量測 | Cable1/A 沒有啟用位置檢查，不符合這一項 | 無作用 | `I/docs/operations/PRODUCTION_GO_LIVE_CHECKLIST.md:40` |
| REL-06 | 發版與回滾 SOP 只寫了複製資料夾的做法，沒有提到檢測發版機制 | — | 無作用 | `I/docs/operations/RELEASE_ROLLBACK_SOP.md` |
| REL-07 | 工程頁改檢測參數：有生效發版時，畫面顯示發版快照加站點欄位（產線實際在跑的值）與發版 ID；存檔開關與輸出資料夾寫進現場 `config.yaml`，立即生效；其他規則參數以生效發版快照為底、只套用改過的欄位，另存新快照，建立只差 YOLO 設定的 DRAFT 發版，經驗收與上線才到產線，回退時參數一起回復；權重、顏色模型、顏色檢查器、輸入尺寸跟著發版，不能在這裡改。補訓候選的規則和產線不同時，候選說明與補訓頁標示差異，上線前用產線當下的規則重算並確認 | 新快照：`models/<P>/<A>/yolo/versions/params/<sha16>.config.yaml`，以內容命名、只寫一次，寫入前確認權重就是發版的模型 | 已實作（inference 2.5.0） | `I/core/services/parameter_release_candidate.py`；`I/core/services/model_parameter_service.py`；`I/core/services/rules_diff.py` |
| REL-08 | 驗收程式的預設選項測產線正在用的那一組：模型、設定快照、顏色基準都取自啟用中的發版，再套回站點在地欄位，和產線載入時相同（2.8.2 起）。發版關閉顏色檢查時不檢查顏色；發版讀不到就停止並說明原因；沒有發版的產品測模型資料夾 | 第二個選項「模型資料夾的設定」用來測已部署、還沒上線的模型。組合測試標出產線在用的模型與顏色 | 已實作 | `I/core/services/acceptance_matrix.py`（`resolve_line_combination`）；`I/core/services/model_acceptance.py`（`_with_station_fields`）；`I/app/acceptance/window.py` |

---

## 7. 訓練與部署關卡

### 資料與訓練

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| LIF-01 | 推論站交給訓練的交接檔：路徑必須指向 workspace.yaml 定義的位置，樣本與類別必須互相對得上。`job_kind` 為 `retrain`（補訓，預設）或 `new_model`（新模型，必須是 schema ≥ 6，資料在 `new_models/<job_id>/`）。schema 7 起，站上已有設定的 target 帶 `station_rules`（產線規則與指紋，見 LIF-18） | schema 7（訓練端接受 1–7） | 已實作 | `T/src/picture_tool/gui/operator_handoff.py:426-718` |
| LIF-02 | 資料切分：同一張原圖的增強版本不會分散到訓練、驗證、測試不同組；內容相同但標註不同時直接報錯。每組的原圖數用同一個分組規則（去掉 `_aug_N`）從 `training_provenance.json` 算出，評估結果與報告都寫原圖數，不只寫含增強的張數（training 0.7.0）。分不出兩張原圖是不是同一片板子 | 0.7／0.15／0.15 | 已實作 | `T/src/picture_tool/split/dataset_splitter.py:30-72,101-138` |
| LIF-03 | 分層切分（stratified）：需要的套件不在 lockfile 裡，所以實際上一律用固定種子隨機切分 | 設定為 true，但沒有效果 | 無作用 | `T/src/picture_tool/split/dataset_splitter.py:12-16` |
| LIF-04 | 操作員補訓的資料下限 | 每個類別 ≥ 5 個實例；圖片數：訓練 3、驗證 5、測試 10 | 已實作 | `T/src/picture_tool/gui/operator_handoff.py:42-45,1307-1335` |
| LIF-05 | 補訓參數：從現役模型接著訓練，凍結前 10 層，用 AdamW；只做不影響顏色的資料增強（不調色相、不翻轉） | epochs 20–300、imgsz 640、batch 8 | 已實作 | `T/src/picture_tool/train/finetune_recipe.py:20-106` |
| LIF-12 | 新模型參數（`job_kind: new_model`）：從通用預訓練權重重新訓練，不凍結任何層，學習率與優化器用 Ultralytics 預設；仍不調色相、飽和度、明度，不左右翻轉；類別以交接檔為準，不強制任何圖片進訓練組；評估通過後不自動部署，等工程同意（見 §7「新模型要工程同意才部署」） | `models/yolo11n.pt`；推論端送出前至少 20 張已標註圖片 | 已實作 | `T/src/picture_tool/train/finetune_recipe.py:68-98`；`T/src/picture_tool/gui/operator_handoff.py:1117-1176`；`I/core/services/new_model_job.py:47` |
| LIF-16 | YOLO 資料擴增讀標註時，框超出影像邊緣在容許值以內視為四捨五入（標註只寫到小數 6 位，貼邊的框會超出約 1e-6），裁回邊緣且只重算超出的那一軸；超出更多時停止，錯誤訊息寫明標註檔與行號。操作員補訓與自動訓練走同一步 | 容許 1e-3（640 px 下 0.64 px） | 已實作（training 0.6.2） | `T/src/picture_tool/augment/yolo_data_augmentor.py:43-101,379`；`T/tests/test_yolo_augmentation_edge_boxes.py` |
| LIF-18 | 補訓只換模型：推論端送出補訓（與現有產品的新模型）時，把產線實際在用的檢測規則（有生效發版時是發版快照加站點欄位，沒有時是 `config.yaml`）連同指紋寫進交接檔；訓練端類別一律取交接檔，部署以這份規則為底，只換 `weights`、`model_version`、`imgsz`、`current_product`、`current_area`、`position_config`，Gate 5 用同一份設定重播，評估用規則的 `conf_thres`。站上已有設定卻沒帶規則時拒絕（`station_rules_missing`），不退回訓練設定檔的規則。新產品同意部署後，推論端寫入 `position_config` 關閉。操作員工作把設定凍結成 `jobs/<id>/pipeline_config.yaml`，不熱重載 | 指紋：排序鍵的 JSON 之 sha256 | 已實作（inference 2.4.0、training 0.8.0） | `I/core/services/production_rules.py`；`T/src/picture_tool/station_rules.py`；`T/src/picture_tool/tasks/deploy.py`（`_compose_deploy_config`） |
| LIF-19 | 標註進補訓前核對框數：每個類別的框數要和該次檢測快照裡的 `expected_items` 相同。推論端匯出時，「確認 NG」與位置誤判的案件框數不同就改送補標，不直接訓練；應有框數寫進待標註清單的 `expected_class_counts_json`。訓練端在補標存檔後再核對一次，不同時開視窗由人選「回去修正」或「板子真的是這樣，照用」，照用的紀錄（樣本、標註雜湊、差異、時間）寫進工作資料夾的 `label_count_confirmations.jsonl`；標註再改過要重新確認。「確認 NG」的影像有人改過框時記在 `label_corrections.jsonl`，算成有修正，會啟動補訓。補標沒做完、LabelImg 打不開或當掉時，工作記為 `cancelled` 並可從補訓進度繼續。沒有 `expected_items` 的產品與舊工作不核對，畫面寫明張數。只比對數量，看不出兩個類別互換 | 每個類別的框數完全相同 | 已實作（inference 2.6.0、training 0.9.0） | `I/tools/label_counts.py`；`I/tools/export_review_dataset.py`（`needs_label_count_review`）；`T/src/picture_tool/pending_annotations.py`（`find_label_count_mismatches`）；`T/src/picture_tool/gui/label_count_dialog.py` |
| LIF-06 | 匯出 ONNX：固定 opset 19，跟站上所有現役模型一致；匯出後用 onnxruntime 做冒煙測試 | opset 只是設定值，沒有驗證匯出結果是否真的是 19 | 無作用 | `T/configs/default_pipeline.yaml:364-366`；`T/src/picture_tool/utils/onnx_exporter.py:168-173` |

### 部署關卡

下表比較兩種情況：
- **預設值**：`default_pipeline.yaml` 的設定。
- **操作員補訓**：從推論站送出補訓的流程。這個流程會強制開啟關卡，並套用較嚴格的門檻。

| 關卡 | 通過條件 | 預設值 | 操作員補訓 |
|---|---|---|---|
| 1 評估 | 精確率、召回率、mAP50、mAP50-95 都達到下限，且相對現役模型的退步不超過容許值 | 關閉；下限 0.50／0.50／0.50／0.25，退步 0.05 | 開啟；下限 0.80／0.90／0.80／0.50，退步 ≤ 0.02，與現役模型在同一個資料集上比較 |
| 2 位置 | OK 樣本誤拒率、NG 召回率、退步幅度都在限制內；校正資料不能與黃金樣本重疊 | OK 樣本 ≥ 1、誤拒率 0 | OK 樣本 ≥ 10、誤拒率 ≤ 0.005、退步 ≤ 0.01 |
| 3 檔案來源 | ONNX 必須是同一次訓練的 .pt 匯出的，兩個檔案的 sha256 都要相符 | 一律檢查 | 同左 |
| 4 數值一致 | 同一張隨機輸入，PT 與 ONNX（用 cv2.dnn 執行）的輸出差距在容差內 | 開啟；rtol、atol 都是 0.001 | 強制開啟 |
| 5 驗收集 | 用推論站的程式跑最新的驗收快照，漏檢、過殺、退步都不能超過上限 | 關閉；上限都是 0 | 開啟；漏檢與過殺上限等於快照當時的數值，退步上限 0 |
| 6 顏色前提 | 有啟用顏色檢查時，站上必須已經有顏色模型；訓練產生的顏色統計不會發佈到站上 | 一律檢查 | 同左 |

**關卡 5 用的顏色**（操作員工作；inference 2.8.3、training 0.10.1 起）：
- 顏色基準與逐色修訂取自產線啟用中的發版，和產線判定時相同。發版關閉顏色檢查時不檢查顏色。沒有發版的產品照舊用模型資料夾的顏色檔。
- 下列情況會停止部署並寫明原因：發版無法驗證；送出補訓後，產線改過要不要檢查顏色；通過關卡後、寫入站點前，產線換了發版。
- 用發版的顏色判定時，部署不更動站上的 `color_stats.json`。

出處：`I/app/acceptance/headless.py`（`_resolve_gate_color`）；`I/app/acceptance/color_revision_contract.py`（`_verify_line_release`）；`T/src/picture_tool/tasks/deploy.py`（`_run_model_acceptance_gate`）

**新產品例外**（`new_model` 工作）：站上沒有部署中模型時，關卡 1 只看絕對下限，不做退步比較；產品還沒有驗收資料時，關卡 5 改為選用（有驗收資料就照常強制）。站點已啟用位置檢測時，新模型在訓練前就被拒絕。站上沒有設定的新產品，第一次部署的偵測設定只做數量檢查，預期項目由標註推算。
出處：`T/src/picture_tool/gui/operator_handoff.py:1355-1371,1423-1442,1508-1569`

**評估結果檔**：關卡 1 的結果寫在 run 資料夾的 `evaluation_gate.json`。內容有：
- 判定的是哪一份權重（路徑與 sha256）；
- 切分、信心門檻與各項門檻值；
- 各類別的 precision／recall／mAP；
- 評估那一組的總張數 `evaluated_images` 與原圖數 `evaluated_originals`（training 0.7.0 起）。

部署（含補訓）只讀其中的 `passed`，不比對要部署的權重是不是評估的那一份；只有新模型的同意流程（見下）會核對 sha256。
出處：`T/src/picture_tool/eval/yolo_evaluator.py:146-153,239-250,260-345`；`T/src/picture_tool/tasks/deploy.py:886-899`

**新模型要工程同意才部署**（training 0.7.0／inference 2.3.0）：
1. **第一段：訓練與評估，不部署。** `new_model` 工作跑 `YOLO: train and evaluate`（增強、訓練、評估、報告）。關卡 1 通過時，訓練端把工作寫成 `awaiting_approval`，並在 `status.json` 記下候選：評估的權重與 sha256、run 資料夾、報告、評估結果。這時沒有程序在跑，也不持有站點鎖。關卡 1 沒過時照舊是失敗。
2. **工程決定。** 推論端新模型頁列出：可以部署、各指標與門檻、最弱的類別、權重的 sha256 前幾碼、判斷用了幾張原圖，並可開完整報告。
   - 「同意部署」需要 PIN，寫入 `control.json` 的 `approve_deploy`（指名 sha256），再啟動一次訓練程序。
   - 「不部署」寫入 `decline_deploy`，訓練端不再執行。
3. **第二段：只部署同意的那一份。** 訓練端把評估設定釘在候選權重上，只跑 `deploy`（`Pipeline.run(include_dependencies=False)`）。不收集相依任務，否則會重新訓練、部署另一份權重。關卡 3–6 在這一段照常檢查；關卡 1、2 的證據沿用評估當下的結果，同意時不重算。
4. **拒絕的情況。** 同意的 sha256 和候選不同，或權重檔在評估後被改過，就不部署，工作標成失敗並寫明原因。沒有同意請求時，工作不動、繼續等待。

補訓（`retrain`）不走這個流程，照舊「部署後在推論端驗收才上線」。
出處：`T/src/picture_tool/operator_approval.py`；`T/src/picture_tool/gui/main_window.py:788-789,862-958`；`T/src/picture_tool/gui/workflows.py:49-52`；`T/src/picture_tool/pipeline/core.py:109-126`；`I/app/gui/new_model_page.py:1025-1070`；`I/app/gui/deploy_approval_view.py`；`I/tools/operator_job_control.py:93-178`

全部關卡通過後，以交易方式寫入 `models/產品/區域/yolo/`。依序寫入：
1. 帶版本號的權重
2. 配對的訓練用 .pt
3. 清單
4. 設定快照
5. 最後才寫 config.yaml

任何一步失敗都會整批回復。舊版本不會被刪除。
出處：`T/src/picture_tool/tasks/deploy.py:470-577,1591-2317`

**補訓的執行順序**（training 0.7.1）：lint → 增強 → 切分 → 訓練 → 評估 → 位置驗證 → 冒煙推論（`batch_inference`，新權重跑測試圖） → 品質彙整（`qc_summary`）→ 報告 → 部署。`deploy` 一律最後，部署前任一步失敗都不部署、站點不動；部署在關卡之後、開始寫入之前檢查停止要求，收到就不寫（`DeploymentCancelledError`），開始寫入後不中斷。之前 `deploy` 排在冒煙推論、品質彙整與報告之前。
出處：`T/src/picture_tool/gui/workflows.py:24-48`（`TASK_DISPLAY_ORDER`）；`T/src/picture_tool/tasks/deploy.py:1911-1919`；`T/tests/test_workflow_task_order.py`

**部署不等於上線**：deploy 只寫入 `models/`。產品有生效中的檢測發版時，產線讀的是發版固定的設定快照；推論端「工程控制台 → 模型補訓」會自動建立只換 YOLO 模型的候選發版（草稿），要在第 5 步（上線）啟用後，產線才會改用新模型。
出處：`I/app/gui/retraining_flow_page.py:1-15`；`I/core/services/retrain_release_candidate.py`

### anomalib 與自動訓練

| 編號 | 規格 | 值 | 狀態 | 出處 |
|---|---|---|---|---|
| LIF-07 | anomalib 打包時寫入相容性戳記；無法安全載入的 checkpoint（所有 1.x 版本的檔案）不准打包 | artifact_schema 2；探針 sincos_v2 | 已實作 | `T/src/picture_tool/train/anomalib_compat.py` |
| LIF-08 | anomalib 部署取得與 YOLO 部署相同的 `.deploy.lock`，但沒有版本號、沒有驗收重播，加 `--force` 直接覆寫 | 鎖等待 30 秒 | 部分實作 | `T/src/picture_tool/train/anomalib_trainer.py:643-713,737-759` |
| LIF-09 | 報告標為不可部署（沒有異常樣本，或不是用工位格式訓練）時，`deploy` 與 `package` 都拒絕；沙盒實驗要明確加 `--allow-unvalidated`。推論端載入時不檢查這個標記 | `usable_for_deployment` | 已實作（訓練端） | `T/src/picture_tool/train/anomalib_trainer.py:521-553,719-734,843` |
| LIF-13 | anomalib 訓練前把影像轉成工位實際餵給模型的格式（存放在 `station_input/`，原始資料夾不動），轉換方式寫進訓練 metadata、報告與戳記的 `input_transform`；資料夾偵測不再退回 YOLO split | 640×640 letterbox（補黑邊）＋ JPEG | 已實作 | `T/src/picture_tool/train/anomalib_station_input.py:67`；`T/src/picture_tool/train/anomalib_trainer.py:356-388` |
| LIF-14 | 預訓練 backbone 權重隨訓練 repo 附上（Git LFS），用 `--pre-trained` 訓練 PatchCore／PaDiM 前先填入 Hugging Face 快取，離線也能訓練；檔案缺少、只是 LFS 指標或 SHA-256 不符時停止並說明處理方式，不會改用隨機 backbone。PatchCore 預設 layer2+layer3 | `timm/resnet18.a1_in1k`，revision `491b427b`，Apache-2.0 | 已實作（training 0.6.0） | `T/src/picture_tool/train/pretrained_weights.py`；`T/pre_trained/huggingface/` |
| LIF-15 | anomalib 訓練可重現：建立 datamodule 與模型前，用設定的 `seed` 固定 Python、numpy、torch 的亂數（PatchCore 記憶庫的隨機起點、隨機投影、未預訓練 backbone 的初始值），同一批影像訓練兩次得到同一個模型；`seed: null` 時發出警告。換一批影像訓練，門檻位置仍會移動，所以部署前仍要驗收重播（LIF-08） | `seed` 預設 42 | 已實作（training 0.6.1） | `T/src/picture_tool/train/anomalib_trainer.py:299,329-352`；`T/tests/test_anomalib_real_stack.py:139` |
| LIF-10 | 自動訓練：repo 出貨的設定必須是停用；站上可以在本機自行啟用 | 出貨設定為 `enabled: false` | 停用 | `T/configs/autonomous_training.yaml:14`；`T/tests/test_autotrain_config.py:88-98` |
| LIF-11 | 自動訓練的升版條件：mAP50 不退步、整體指標退步 ≤ 0.02、漏檢不增加，而且必須通過黃金樣本集 | 結果只會是「升版候選」或「拒絕」，永遠不會自動部署；也沒有把升版候選帶過部署驗收重播的入口，2026-12-17 決定維持只出報告、不在站上排程（目前沒有人放資料進 inbox） | 已實作 | `T/src/picture_tool/autotrain/promotion.py:55-254`；`T/src/picture_tool/autotrain/trainer.py:61` |
| LIF-17 | 自動訓練的 cycle 切好資料集版本後失敗或卡住（`BLOCKED`）時不自動重試（失敗的候選是終態，每次重試都會多複製一份資料集版本）；之後每次執行都列為 `unresolved` 並以離開碼 1 結束，直到修好原因後用 `run_autotrain.bat --retry-failed` 開新的 cycle，或有新的標註進來 | — | 已實作（training 0.6.2） | `T/src/picture_tool/autotrain/runner.py:134-142,220-233,376-409`；`T/tests/test_autotrain_runner.py:366-452` |

---

## 8. 跨專案合約

完整的欄位定義寫在 `Yolo11_auto_train/docs/ARCHITECTURE.md` §1，這裡只列出合約清單。

| 合約 | 方向 | 內容 |
|---|---|---|
| `workspace.yaml` | 兩邊讀取 | 訓練資料、推論模型、站點資料、檢測結果四個路徑 |
| 交接 JSON | 推論 → 訓練 | schema 7，綁定上述四個路徑、樣本清單、類別順序雜湊；`job_kind` 為 `retrain` 或 `new_model`；站上已有設定的 target 帶 `station_rules = {source, sha256, config}`（LIF-18）。指紋演算法兩邊相同，兩邊測試用同一組固定值 |
| 工作狀態檔 | 推論只在建立工作與啟動訓練行程時寫入（初始狀態、啟動失敗、只累積回饋）；之後只有訓練端寫入：訓練行程接手後是唯一寫入者，接手前就停下時由訓練視窗或啟動器把工作標為失敗（training 0.6.4） | `status.json`，每 5 秒更新心跳，45 秒沒更新視為逾時；部署完成時另記 `deployed_version`、`deployed_weight_sha256`（只在站點清單的 `training_job_id` 是這筆工作時），推論端據此判斷這筆工作的模型是否已上線。新模型評估通過時，訓練端寫 `awaiting_approval` 與 `candidate`（`weights`、`weights_sha256`、`run_dir`、`report`、`evaluation`，含 `evaluated_images`／`evaluated_originals`）。推論端顯示的「不部署」（`declined`）不寫進 `status.json`，是由 `awaiting_approval` 加上 `control.json` 的 `decline_deploy` 推出來的（training 0.7.0／inference 2.3.0）。工作的最終狀態由站點的部署清單決定（training 0.7.1，`T/src/picture_tool/operator_job.py:533` 的 `decide_operator_outcome`）：清單記錄了這筆工作、而且不是這次開始前就在的，才記 `deployed`；跑完卻沒有這樣的紀錄記 `failed`（「部署沒有留下屬於本工作的紀錄」）；開始寫入後才收到的停止記 `deployed` 並註明 |
| 取消與部署決定 | 推論 → 訓練 | 同目錄的 `control.json`，只由推論寫入（`I/tools/operator_job_control.py`），以 `request_id` 識別同一個請求；推論不改 `status.json`。`action` 有三種：`cancel`（訓練端心跳時讀取）；`approve_deploy`，附 `approved_weight_sha256`，只在新模型 `awaiting_approval` 時，訓練端在第二段開頭讀取；`decline_deploy`，只由推論端讀取 |
| 訓練啟動器 | 推論 → 訓練 | `open_operator_training.bat <handoff> --background`（背景執行補訓或新模型工作）、`--open`（開啟訓練工具；training 0.10.0 起，視窗出現後在標準輸出印 `WINDOW_READY <視窗代碼>`，推論端 2.8.0 用它判斷是否已開，60 秒沒收到就讓按鈕恢復）、`--label <request.json>`（新模型頁開 LabelImg，結束碼回傳給推論端）；`I/app/gui/training_launcher.py`、`I/app/gui/training_workbench.py` |
| 站點 YOLO 目錄 | 訓練 → 推論 | `config.yaml`、`deployment_manifest.yaml`（schema 2）、`weights/`、`versions/` |
| 站點 anomalib 目錄 | 訓練 → 推論 | `config.yaml`，內含相容性戳記（schema 2；training 0.5.0 起另含 `input_transform`） |
| 站點在地欄位 | 兩邊共同遵守 | 19 個欄位（曝光、增益、校正、存檔設定、顏色調校等），部署與回滾時保留現場的值。其中 4 個顏色欄位在「現場沒有這個欄位」時，兩邊的處理方式不同 |
| 鎖 | 兩邊共同遵守 | `.deploy.lock` 讓部署與啟用版本互斥；另有顏色修訂的發佈鎖 |
| 驗收執行 | 訓練呼叫推論的程式 | `python -m app.acceptance.headless`，也就是部署關卡 5。操作員工作另帶 `--inspection-releases-root`（站點資料的 `.inspection_releases`），報告的 `line_release` 記下判定用的發版。寫入站點前再以 `python -m app.acceptance.color_revision_contract` 複查顏色修訂與發版沒有換過 |
| 顏色一致性測試資料 | 兩邊各存一份 | 兩份必須位元組完全相同，由 workspace CI 比對 |
| CI 必要檢查清單 | workspace 讀取兩邊的 CI 結果 | job 名稱必須完全相符；子專案改 CI 名稱時，要同步修改 `.github/submodule-required-checks.json` |

---

## 9. 已知落差

這一節列出實作與預期不符、或設定了卻沒有效果的地方。

| 等級 | 判斷標準 |
|---|---|
| **高** | 直接影響判定結果或資料正確性 |
| **中** | 影響維運或可追溯性 |
| **低** | 文件問題或死碼 |

| 編號 | 等級 | 落差 | 出處 |
|---|---|---|---|
| GAP-01 | 已解決 | ~~檢測紀錄、資料庫、Excel 都沒有記錄發版編號，事後查不出某筆結果是用哪個發版判的~~ inference 2.7.0 起每筆新紀錄都有，見下方「已解決（2026-12-29，inference 2.7.0、2.8.0；training 0.10.0）」。Cable1/A 仍執行「接受風險」模式的草稿發版（見 REL-03） | `I/core/detection_system.py`（`_stamp_inspection_release`）；`I/core/services/inspection_repository.py` |
| GAP-02 | 已解決 | ~~顏色模型或 anomalib 權重遺失時，系統只發警告，關掉該項檢查後繼續判定（fail-open）~~ 2.0.0 起改為 ERROR，見下方「已解決（2026-12-03）」 | `I/core/config_validation.py:98-124` |
| GAP-03 | 已解決 | ~~LED 沒有數量檢查，多一顆同色 LED 會判 PASS~~ inference 2.8.1 起判 NG，見下方「已解決（2026-12-30，inference 2.8.1）」 | `I/models/LED/*/yolo/config.yaml` |
| GAP-04 | 已解決 | ~~操作員用 LabelImg 補的標註，可能因為檔名前綴不同，無法升級成訓練資料：LabelImg 存的是帶前綴的檔名，晉升只讀不帶前綴的標註檔，sidecar 對帳只掃標註工作資料夾~~ training 0.9.0 起每個工作有自己的 `annotation_labels/`，見下方「已解決（2026-12-29，inference 2.6.0；training 0.9.0）」 | `T/src/picture_tool/pending_annotations.py`（`configure_pending_job_workspace`、`reconcile_pending_label_sidecars`） |
| GAP-05 | **高** | 可攜補訓包會把交接檔改寫成 schema 4，導致部署關卡 5（驗收集）不會執行，也沒有把結果送回產線的路徑 | `T/src/picture_tool/portable_training_package.py:341` |
| GAP-06 | 已解決 | ~~關卡 5 用模型資料夾裡的 `color_stats.json` 判顏色，不是產線發版的顏色基準，所以在工位補訓 Cable1/A 一定會被擋下~~ inference 2.8.3 與 training 0.10.1 起改用產線發版的顏色，見下方「已解決（2026-12-30，inference 2.8.3；training 0.10.1）」。驗收影像是 07-29 曝光錯誤期間拍的，環境定版後仍要重拍（TBD-05） | `I/app/acceptance/headless.py`（`_resolve_gate_color`）；`T/src/picture_tool/tasks/deploy.py`（`_run_model_acceptance_gate`） |
| GAP-07 | 已解決 | ~~模型設定裡的存檔開關、逾時、`fail_on_unexpected` 都不會生效。例如 LED 設定的「只存 NG」沒有作用~~ 2.5.0 起 9 個欄位會合併，`timeout` 列為不支援（見 GAP-08），見下方「已解決（2026-12-24，inference 2.5.0）」 | `I/core/model_config_fields.py`；`I/core/services/model_manager.py` |
| GAP-08 | 中 | 推論逾時只對融合模式有效，而且無法真正中斷推論；單獨跑 YOLO 沒有逾時 | `I/core/fusion_inference.py:95-117` |
| GAP-09 | 中 | 影像保存期限的自動清理從來沒有執行過，資料庫備份也從不清理，磁碟用量只會一直增加 | `I/core/services/inspection_maintenance.py` |
| GAP-10 | 中 | 公司同步停用中，但待送佇列持續累積。一旦啟用，會一次送出全部歷史紀錄，包含自由輸入的失敗說明文字 | `I/core/services/inspection_repository.py:370-394` |
| GAP-11 | 中 | PCBA1/A 缺槽補救檢查的結果被數量檢查覆蓋，到不了最終判定 | `I/core/pipeline/steps.py:422` |
| GAP-12 | 中（部分解決） | 評估關卡的結果檔現在記下判定的權重路徑與 sha256（training 0.7.0），新模型的同意部署會核對它（見 §7）。補訓的部署仍只看「是否通過」，不比對要部署的權重是不是評估的那一份 | `T/src/picture_tool/eval/yolo_evaluator.py:146-153`；`T/src/picture_tool/tasks/deploy.py:882-895` |
| GAP-13 | 中 | 黑色的顏色門檻：訓練端是 0.45，推論端是 0.20。兩邊的一致性測試沒有涵蓋這個差異 | `T/…/color_verifier.py:241-249`；`I/core/stats_color_checker.py:51-58` |
| GAP-14 | 中 | 光源校正（會改寫曝光和目標亮度）和自動觸發都不需要 PIN；PIN 也沒有閒置自動上鎖。2.1.0 起，產品沒有目標亮度時從開線校正視窗設定目標要 PIN，但選單的「燈光控制 → 光源校正」仍然不用 | `I/app/gui/calibration_handler.py:26-80` |
| GAP-15 | 中 | 相機自動重連是關閉的；黃金樣本檢查不影響生產，只是建議 | `I/core/config.py:157-159` |
| GAP-16 | 中 | anomalib 載入時只比對 anomalib 版本，不比對 torch、lightning 版本和影像尺寸；門檻值在兩個地方各讀一次 | `I/core/anomalib_lightning_inference.py:121-126` |
| GAP-17 | 低 | 幾個不會生效的設定或代碼：`BOARD_ALIGNMENT` 在現有設定下不可能觸發；`LOW_CONFIDENCE` 從來不會產生；自動觸發的 `enabled` 欄位和全域設定層沒有作用；檔案選單的「開啟／儲存設定」沒有作用 | `I/core/decision_engine.py`；`I/app/gui/main_window.py:2246-2260` |
| GAP-18 | 低 | 文件與程式不一致：發版 SOP 缺少發版機制；系統檢查工具引用的行號已過時；Python 版本檢查的說明文字還寫 3.10 | `I/docs/operations/RELEASE_ROLLBACK_SOP.md`；`I/tools/system_check/spec.py` |
| GAP-19 | 已解決 | ~~anomalib 的訓練輸入與工位輸入可能不一致，推論端不會發現：工位把畫面 letterbox 成 640×640、存成 JPEG 才交給 anomalib，但載入模型時不比對戳記的 `input_transform`。repo 內的 PCBA1/B 模型包是 10-20 用 YOLO split 訓練的，戳記沒有 `input_transform`，對每張相機原圖都打接近 1.0 分（全部 NG）。PCBA1/B 的 anomalib 目前停用，所以還沒影響產線~~ 2.0.1 起載入時比對，見下方「已解決（2026-12-03）」 | `I/core/anomalib_station_input.py:62`；`I/core/anomalib_lightning_inference.py:231` |
| GAP-20 | 已解決 | 見下方「已解決（2026-12-23，inference 2.4.0；training 0.8.0）」。原文：用「新模型」建的產品，站點設定沒有 `position_config`；模型補訓預設 `yolo_only` 要求位置檢測「明確關閉」，所以這類產品直接補訓會在訓練前被拒 | `T/src/picture_tool/gui/operator_handoff.py:1968-1972` |
| GAP-21 | 已解決 | 見下方「已解決（2026-12-23，inference 2.4.0；training 0.8.0）」。原文（12-23 更正：訓練端其實會選 `configs/<產品>_pipeline.yaml`，但只有 PCBA1 有，而且它的類別也是 Cable1 的；部署也會用設定檔的規則重建預期數量、線序、顏色檢查）：補訓的類別一律與訓練設定 `configs/default_pipeline.yaml` 的 `class_names`（Cable1 的五個顏色）比對，顏色輸出設定也沿用它；訓練端不依產品切換設定。Cable1 以外的產品（LED、PCBA1、新模型建的產品）都無法補訓 | `T/src/picture_tool/gui/operator_handoff.py:1127-1137`；`T/configs/default_pipeline.yaml:258-263,347` |

### 已解決（2026-12-30，inference 2.8.3；training 0.10.1）

- **補訓的部署關卡改用產線的顏色判定**（GAP-06；架構審查問題 3 的關卡 5 部分）：
  - 問題：關卡 5 讀模型資料夾的 `color_stats.json`，產線用的是啟用中發版的顏色基準，Cable1/A 的發版基準比較新。連產線現用的 1.0.6 也過不了（250 張誤殺 51、退步 43），所以不管新模型好壞，補訓都會被擋下。
  - 修正：關卡 5 改用啟用中發版的顏色（見 §7「關卡 5 用的顏色」）。現在 1.0.6 通過（誤殺 2、漏檢 0、退步 0），較舊的 1.0.5 仍被擋下（誤殺 12、退步 10）。上限沒有改。關卡沒寫報告就停止時，工作會顯示真正的原因。
  - 兩邊要一起更新：只更新推論端時，關卡的行為和以前相同；只更新訓練端時，關卡會停止，不會部署。交接檔格式不變（schema 7）。
  - 限制：上限仍取自 2026-08-13 的快照（誤殺 10 張），誤殺 3～10 張而沒有退步的模型會通過。顏色預檢仍讀模型資料夾。最後一次複查到寫入之間的幾秒內若啟用別的發版，不會被發現；有發版的產品補訓後只會成為 DRAFT，不會直接上線。
- 驗證：見兩邊 CHANGELOG 與 RevisionNote（完整套件：推論 3042/10＋281、訓練 2025/3；在沙盒用既有模型代替補訓結果，實際執行部署；部署後建立的候選發版，250 張的判定與 1,503 條線的分數都和關卡相同；沒有發版的產品，測到的檔案和 2.8.2 相同）。沒有在工位上實際補訓過。推論 #136、#137，訓練 #72、#73；功能合併時的 main CI：推論 run 52720115336（`20d2674`），含已驗證的 Windows 執行檔；訓練 run 52720154752（`6841fde`）。

### 已解決（2026-12-30，inference 2.8.2）

- **驗收程式改測產線正在用的那一組**（架構審查問題 3 的驗收部分；REL-08）：
  - 問題：預設選項叫「目前正式設定」，讀的卻是模型資料夾。Cable1/A 的資料夾裡是較舊的顏色基準，250 張驗收影像會誤殺 51 張，產線只有 2 張。發版關閉顏色檢查時，驗收仍強制檢查；曝光、顏色取樣範圍等站點在地欄位也沒有套用。
  - 修正：預設選項改從啟用中的發版取模型、設定和顏色，選單寫出發版編號。組合測試標出產線在用的那一組，產線換了發版時先更新清單；發版或顏色方案損壞時寫出原因，其他組合仍可使用。從已部署、還沒上線的模型建立發版時，固定該模型自己的設定快照（以前固定 `config.yaml`，之後校正存檔會讓發版無法載入）。
  - 限制：DRAFT 發版的快速驗收，遇到關閉顏色檢查的發版仍會檢查顏色。沒有發版的產品，從組合測試建立的第一個發版仍固定 `config.yaml`。驗收結果不記錄當時用的站點顏色欄位。關卡 5 沒有改，仍用模型資料夾的基準（GAP-06；2.8.3 已處理）；顏色預檢也沒有改，同樣讀模型資料夾的顏色基準。
  - 用舊預設存下的 Cable1/A 結果不代表產線，要重新推論。
- 驗證：見 CHANGELOG 與 RevisionNote（完整套件 3022/10＋281；250 張的判定與 1,503 條線的分數和產線的載入路徑相同；測試逐欄比對兩邊載入的設定）。沒有在工位上跑過。推論 #134、#135；功能合併時的 main CI：run 52697451287（`b13ce57`），含已驗證的 Windows 執行檔。

### 已解決（2026-12-30，inference 2.8.1）

- **LED 多一顆判 NG**（GAP-03）：
  - 問題：LED A～D 的設定沒有寫判定步驟，預設步驟沒有數量檢查。工程參數頁的「數量檢查嚴格模式」對 LED 也沒有作用。
  - 修正：四份設定寫明顏色檢查與嚴格的數量檢查。測試要求版控裡的每份 YOLO 產品設定都有嚴格的數量檢查。
  - LED 啟用前要做：確認每區實物是 9 顆，並用好品試跑。手邊沒有 LED 的整張影像，只用模擬的框驗證過；模型若把同一顆框成兩個，好品會判 NG。
- **啟用位置檢查但標準框不齊時判 NG**（INS-PCB-04）：
  - 問題：缺標準框的零件從來沒有比對位置，整片卻判 PASS。同類零件的框不夠，或有編號的框沒有座標時也一樣。使用中的產品碰不到；PCBA1/A、PCBA1/B 的標準框都齊全。
  - 修正：判 NG 並寫出缺哪些零件。中文畫面的「下一步」請操作員通知工程人員，位置設定讀不到時也一樣。`production_readiness_check` 用同一個規則。
  - 限制：同一片還有缺件、多件等異常時，畫面只列那些異常；紀錄頁不顯示標準框的原因，原因寫在紀錄檔 JSON 裡。INVALID 座標仍不影響判定。
- 驗證：見 CHANGELOG 與 RevisionNote（完整套件 2993/10＋281；298 張 Cable1/A 重播和 2.8.0 相同；PCBA1/A 用真實模型在沙盒實測）。沒有在工位上跑過。推論 #132、#133；功能合併時的 main CI：run 52664152409（`3927089`），含已驗證的 Windows 執行檔。

### 已解決（2026-12-29，inference 2.7.0、2.8.0；training 0.10.0）

- **每筆紀錄寫明檢測發版；維運指令不再指錯資料庫；檢查沒做成不判 PASS**（GAP-01；inference 2.7.0）：
  - 問題：發版只存在記憶體裡，紀錄查不到。手冊要工程師加的 `--result-root Result` 會指到 `yolo11_inference/Result`，還原和重建會在那裡建一個新資料庫並回報成功。後端沒有回傳判定、異常分數無效、融合少了異常模型、位置設定讀不到時，結果會是 PASS 或當成不用檢查（使用中的產品碰不到）。
  - 修正：在模型判定當下記錄發版，寫進紀錄檔 JSON、資料庫、紀錄頁與 Excel；舊紀錄顯示「未記錄」，不回填。`maintain_inspection_data`、`restore_inspection_database`、`rebuild_inspection_database` 指到沒有資料庫的資料夾，或舊手冊寫的位置時，以代碼 2 停下來並顯示正確位置。前三種改為 `INFERENCE_ERROR`；位置設定讀不到時判 NG 並寫明原因。
  - 相容：schema 維持 3，2.6.0 仍能開啟並寫入。新欄位加上去時不會自動備份，**更新工位前要手動備份資料庫**。
  - 範圍外：自動觸發與圖片檔檢測在推論失敗時仍不寫紀錄；啟用位置檢測但缺標準框時仍會 PASS（2.8.1 已處理）；融合會丟掉裝錯件與板件對位的結果；公司同步的內容沒有加發版。
- **「訓練工具」按鈕顯示正在開、已開啟或開不起來**（inference 2.8.0；training 0.10.0）：
  - 問題：按下後 9～13 秒沒有反應，操作的人會重複按，開出好幾個；開不起來只寫進 log。
  - 修正：訓練工具視窗出現後回報 `WINDOW_READY`，按鈕照實際狀態顯示。兩邊要一起更新；配舊版訓練端時，按鈕要等 60 秒才恢復。
- 驗證：見兩邊 CHANGELOG 與 RevisionNote（完整套件：推論 2925/8＋281、訓練 2013/3；295 張重播和 2.6.0 相同；用工位資料庫的複本與真的訓練工具在沙盒實測）。沒有在工位上跑過。推論 #128～#131，訓練 #70、#71；功能合併時的 main CI：推論 run 52471013555（2.7.0）與 52480740469（2.8.0，`21882f6`），都含已驗證的 Windows 執行檔；訓練 run 52479011798。

### 已解決（2026-12-29，inference 2.6.0；training 0.9.0）

- **少框或類別標錯的標註，不再默默進補訓；LabelImg 補的標註會進訓練**（GAP-04；LIF-19）：
  - 問題：「確認 NG」只代表板子不良，卻拿模型當時的框直接訓練；標註工具存過檔就算完成，不會說少了哪個零件。現役 Cable1/A 模型 v1.0.6 的訓練資料裡有 3 張這樣的標註（12-28 已更正標註，模型沒有重新訓練）。另外，影像檔名在 2026-08-17 加上動作前綴後，LabelImg 看不到草稿，存好的標註也不會加入訓練（GAP-04，12-28 沙盒真跑時證實）；沒標完就關閉 LabelImg，工作會停在 `waiting_annotation`，只能取消。
  - 修正：兩端都核對框數（LIF-19）；每個工作有自己的 `annotation_labels/`；沒標完會說明原因並暫停，可以繼續。複核畫面改為 PASS、確認 NG、要修正、略過四個按鈕，「要修正」一定要選原因（之前預設「誤判／過殺」）。複核畫面照檢測的顏色判定走，檢測已拿掉的重複框不再讓整片板子算成顏色沒過；檢測判定本身不變。
  - 範圍外：兩個類別互換但數量正確時看不出來；用「要修正」送出的案件重新送出時要重標（舊標註有備份）；顏色真的沒過時，被拿掉的重複框仍一起送去顏色校正。
  - 驗證：見兩邊 CHANGELOG 與 RevisionNote（完整套件：推論 2858/8＋273、訓練 2010/3；120 張重播，草稿有錯的 41 張全部擋下，其餘 79 張的標註不變；沙盒真跑到驗收關卡；兩次獨立審查）。沒有在工位上跑過，最終版也還沒有真人操作過。推論 #126、#127，訓練 #68、#69；功能合併時的 main CI：推論 run 52433740510（含已驗證的 Windows 執行檔）、訓練 run 52433740371。

### 已解決（2026-12-24，inference 2.5.0）

- **工程頁改的檢測參數真的生效**（GAP-07；架構審查問題 4、Important 2；REL-07）：
  - 問題：10 個模型設定欄位執行期沒有合併（LED 的「只存 NG」沒作用）；產品有生效發版時，對話框改的是現場 `config.yaml`，產線卻跑發版快照（Cable1/A 畫面顯示 `report_only`，產線跑 `suppress`），畫面還寫「下一次檢測將使用新值」；就緒檢查也讀現場檔；補訓帶著送出當時的規則，可能靜默改回產線規則。
  - 修正：欄位歸類集中在 `core/model_config_fields.py`，執行期多合併 9 個欄位，`timeout` 列為不支援；有發版時改規則參數會建立只差 YOLO 設定的 DRAFT 發版，存檔開關與輸出資料夾存檔即生效；對話框顯示產線的值、發版 ID 與顏色元件，鎖住權重、顏色模型、顏色檢查器與輸入尺寸；就緒檢查加 `--station-data`，會讀發版；補訓候選的規則和產線不同時會標示，上線前用產線當下的規則重算並確認。
  - 行為改變：LED A～D（凍結）開始照設定只存 FAIL；Cable1/A、PCBA1/A/B 不變。
  - 範圍外：融合模式 timeout（GAP-08 不變）；版本與上線頁的上線確認沒有加規則差異提示；Golden 基準在 conf／IoU 改變後是否要求重建，未觀察；補訓差異只用既有版本模擬，第一次真補訓要確認差異為空或可解釋。
  - 驗證：見推論 CHANGELOG 與 RevisionNote（完整套件 2780/7＋272；沙盒重播 DemoPCB/A、Cable1/A；DRAFT 快速驗收 30 張 → TESTED；模擬補訓列出規則差異；獨立最終審查的 1 個 Critical、2 個 Important 已修）。推論 #116、#117；main CI：推論 run 51521368422（#116 合併，含已驗證的 Windows 執行檔）。

### 已解決（2026-12-23，inference 2.4.0；training 0.8.0）

- **補訓只換模型；其他產品可以補訓**（GAP-20、GAP-21、架構審查問題 2 的操作員部分；LIF-18）：
  - 問題：補訓用訓練設定檔（Cable1 的類別與規則）比對類別、重建檢測規則，Cable1 以外的產品都被擋；Cable1 本身補訓會拿掉站上另加的重複過濾，而且產線跑的是發版快照（`suppress`），不是 `config.yaml`（`report_only`）；新模型建的產品沒有 `position_config`，補訓被拒；熱重載可能在工作中途換掉操作員設定。
  - 修正：推論端把產線規則連同指紋寫進交接檔（schema 7）；訓練端類別取交接檔，部署以規則為底只換模型欄位，顏色判斷也用這份；站上有設定卻沒規則就拒絕；新產品同意部署後寫入位置關閉；操作員工作凍結設定、不熱重載。
  - 範圍外：PCBA1（位置檢測開啟）的補訓流程不變；LED 凍結；不能增加類別。
  - 驗證：見兩邊 CHANGELOG 與 RevisionNote（單元測試、兩邊完整套件、沙盒 S1 新產品建模後補訓、S2 Cable1/A 補訓）。推論 #113、#114，訓練 #64、#65；main CI：推論 run 51279348664（含已驗證的 Windows 執行檔）、訓練 run 51279359265。

### 已解決（2026-12-22，training 0.7.1）

- **補訓先部署、後做 QC**（training #59、#60，inference #106 只改文件，見 §7「補訓的執行順序」與 §8 工作狀態檔）：
  - 問題：部署排在冒煙推論、品質彙整與報告之前（沙盒 12-17、12-21 的 `Resolved task order`）。冒煙推論擋不住部署；部署後的步驟失敗時工作記失敗，但站點已換模型；部署中停止記已停止；跑完卻沒有部署紀錄也記已部署。12-22 架構審查問題 1。
  - 修正：部署排最後、寫入前檢查停止、最終狀態依站點部署清單；推論端看到的進度依實際順序遞增。
  - 驗證：沙盒用真的啟動器跑 DemoPCB/A：順序最後是冒煙推論、品質彙整、報告、部署；冒煙推論失敗時部署沒有執行，站點 manifest 與 config.yaml 的雜湊不變；兩次補訓被部署關卡拒絕，記失敗並寫明原因；同意部署的新模型記已部署並帶版本。補訓本身的部署成功沒在沙盒走到（候選被關卡拒絕）。
  - 仍未處理：熱重載會在工作中途換掉操作員設定（架構審查問題 2）；GAP-20、GAP-21。（後來已解決，見上方「已解決（2026-12-23，inference 2.4.0；training 0.8.0）」）

### 已解決（2026-12-22，inference 2.3.0；training 0.7.0）

- **新模型評估通過就自己部署**（training #56、inference #104，見 §7「新模型要工程同意才部署」）
  - 問題：關卡一通過，站上的模型就換掉了，沒有工程人員看過結果。補訓本來就有「部署後驗收才上線」，新產品沒有這一步。
  - 修正：評估通過後停在 `awaiting_approval`，工程看過結果按「同意部署」，才只部署評估過的那份權重。
  - 驗證：
    - 沙盒（真的 Ultralytics 與 MLflow，照推論端方式啟動真的啟動器）：同意後 21 秒部署完成，部署的 sha256 與同意的相同。
    - 工程 2026-12-21 在工位試用：先不部署，再同意，同樣 21 秒、sha256 相符。
    - 同意的權重不同、權重被改過、沒有同意請求這三種拒絕情況，只有單元測試。
  - 仍未處理：還沒在真的工位用真產品跑過；補訓那一半見 GAP-12。
- **評估張數把增強圖算成獨立證據**（training #56、inference #104，見 LIF-02）
  - 問題：TrialPCB 的報告寫 `test=99`，實際是 10 張照片各帶約 9 張增強圖。增強圖跟原圖在同一組，不是獨立證據，「可部署」的判斷看起來比實際更有根據。
  - 修正：評估結果、報告與同意摘要都寫出評估用了幾張原圖，並說明原圖拍自幾片板子系統無法確認。
  - 驗證：
    - 沙盒 M2Check 回報 102 張／10 張原圖，與從 provenance 獨立重算相同。
    - 2026-12-21 查核兩次沙盒訓練：訓練、驗證、測試三組的原圖互不重疊。
  - 仍未處理：同一片板子的兩張照片分到不同組時系統偵測不到。2026-12-21 決定不做影像相似度比對，也不記板號，由報告說明、拍照提示（下一條）與工位驗收補足。
- **拍照與挑圖沒有說要用不同的板子**（inference #104）
  - 問題：用相機拍只有一行灰字「一片板子拍一張」，沒說板子不夠時怎麼辦、為什麼要這樣；從電腦挑圖完全沒有提示。
  - 修正：
    - 用相機拍：提示改成拍照按鈕上方的藍框，寫明最好每張換一片板子；板子不夠時，同一片要拿起來重新放再拍；同一片拍太多張，報告的分數會比上線後實際的好。
    - 新模型第 2 步：加一行同樣意思的提示。
    - 只改文字，不擋拍、不計數。
  - 驗證：工程 2026-12-22 在工位試用。

### 已解決（2026-12-21，inference 2.2.2；training 0.6.4）

- **沒有目標亮度的產品，光源校正預設帶入 128 ± 4**（inference #102，見 OPS-04）：開線校正的「設定目標亮度（需 PIN）」對這類產品（LED、PCBA1、沒用相機拍照的新產品）開的就是光源校正視窗，照預設按「自動校正」會把第一個目標定在過曝的亮度（本站唯一驗證過的目標是 Cable1/A 的 46 ± 1）。現在帶入 46 ± 1（和「用相機拍」的新產品預設同一個值），並以橘色提示說明來源與存檔方式；已經有目標的產品不變。工程 2026-12-21 在工位試用。

- **訓練端在接手前就停下時，工作永遠停在「等待處理」**（training #53，見 §8 工作狀態檔）：推論建立工作時把 `status.json` 寫成 `queued`，在訓練視窗讀進交接檔之前沒有人再寫它；`queued` 的工作沒有記錄訓練行程，推論端的行程存活檢查也無從觸發。交接檔沒通過檢查時，錯誤只寫進看不到的視窗 log，背景程序以 0 結束；啟動器的環境檢查失敗或接手前當掉，工作上完全沒有痕跡。補訓和新模型都會發生。現在三種情況都把工作改成「失敗」並寫明原因（`T/src/picture_tool/operator_job.py` 的 `fail_unloadable_job`，只認 `.operator_handoff/jobs/<id>/` 底下記錄同一個工作的狀態檔，只取代 `queued`／`failed`／`cancelled`／`waiting_feedback`）；啟動器改判「結束碼不是 0」（原本 `if errorlevel 1` 把原生當掉的負數結束碼當成成功）。沙盒照推論端的方式啟動真的啟動器：epochs 10 的交接檔修正前結束碼 0、停在 `queued`，修正後結束碼 1、`failed`，推論端工作清單顯示「失敗」與原因；正常交接檔照常部署。工程手冊第 9 節列出三種訊息與處置（inference #101）。仍未處理：找不到 Python 或載入不了 `picture_tool` 時無法標記；修正前就卡在排隊中的工作要重新送出或重試。
- **跑測試會佔住工位相機**（inference #100，只改測試）：`TestDetectionSystemIntegration` 的 24 個測試先以「啟動相機」建立 `DetectionSystem` 再換成假相機，在工位上每個都會走真的海康 SDK，相機沒人用時會獨占打開它。現在這組測試不啟動相機，`I/tests/conftest.py` 對所有測試強制 `YOLO11_CAMERA_MOCK=1`，真的 SDK 若已先載入就拒絕執行。記錄每個測試呼叫的 SDK：修正前 24 個測試呼叫 `MV_CC_EnumDevices`，修正後 0 個。跑測試不必再先關掉檢測程式。

### 已解決（2026-12-18，inference 2.2.1）

- **開線校正的自動調光用上一步的畫面判斷這一步，偶爾停在範圍外**（inference #97，見 OPS-04）：自動調光（光源校正的「自動校正」也是同一段）每改一次曝光只等 0.2 秒、丟 1 張，沒有清相機緩衝；相機連續取像，改曝光時正在曝光的畫面之後才送到，12 次切換中有 5 次量到舊曝光。在同一片板子上從 51170 µs 調到 Cable1/A 的目標 46 ± 1，修正前跑 5 次：要 4-10 步，停在 18861 到 20741 µs 之間，其中一次宣稱 45.7 就停下，相機實際卻是 43.4。現在和檢測一樣：等待、清緩衝、丟 3 張（共用 `I/core/services/camera_settle.py`）；修正後跑 5 次，每次 4 步，停在 20386 到 20503 µs，宣稱與實際差 0.2 以內。仍未處理：非 GUI 測試會載入相機 SDK，跑測試時佔住工位相機；光源校正視窗的預設目標亮度是 128（Cable1/A 是 46）。

### 已解決（2026-12-18，inference 2.2.0）

- **新產品的照片只能從電腦挑，而且拍照和檢測的亮度對不上**（inference #95，見 OPS-04）：新模型頁只能選電腦上的圖片，工位從沒跑過的產品要先用別的方式拍照。照相機當下的設定拍也不對：相機停在上一個產品的曝光，而開線校正會把每個產品的曝光調到它的目標亮度，新產品卻要到第一次開線（照片已拍完）才有目標。用全站預設 51170 µs 時 Cable1 板亮度 110、到頂 17%，Cable1/A 的目標是 46。現在新模型第 2 步可以「用相機拍」：先定目標亮度（預設 46 ± 1；產品自己的或草稿先前的目標不可改），用開線校正同一套控制器把曝光調到目標，調好才開快門；照片不檢測、不計入統計，原檔留在 `station_data/captures/`。新產品部署後，目標、誤差、曝光與增益寫入它的設定檔（只寫沒有目標的設定檔）。工位相機實測：4 步調到 21018 µs、亮度 46.4，照片到頂 2.16%（同產線 PASS 原圖）；開線校正自己的調光在同一片板子上停在 20679 µs（差 1.6%）。工程 2026-12-18 在工位試用，自動調整成功。仍未處理：開線校正的等待（0.2 秒、丟 1 張）仍會量到舊曝光；非 GUI 測試會載入相機 SDK，跑測試時佔住工位相機。

### 已解決（2026-12-18，inference 2.1.3）

- **相機設定改變後的第一次檢測，用的是仍在舊設定下曝光的畫面**（inference #93，見 OPS-02）：套用新的曝光或增益後，工位等 0.1 秒並清除 SDK 緩衝，並以為清除成功就夠了；但相機是連續取像，設定改變時正在曝光的畫面會在清除之後才送到。在工位相機上走真實程式路徑量測（51170 ↔ 21453 µs，12 次切換）：下一張是舊曝光 12/12，再下一張 11/12，第三張 0/12。切換到相機設定不同的產品、中間沒有做開線校正時就會發生。現在清除後一律再丟 3 張，第一張為新曝光 12/12，該次檢測多約 0.2 秒。2026-12-18 做「只拍照」功能時發現。仍未處理：開線校正的自動調光改曝光後只等 0.2 秒、丟 1 張就量亮度，同樣量測下 12 次切換中有 5 次量到的仍是舊曝光（`I/core/services/calibration_session.py:204-209`）。

### 已解決（2026-12-17，training 0.6.3）

- **站上 YOLO 訓練的結果存到評估找不到的地方，補訓可能把現役模型當成新模型重新部署**（training #49）：2026-10-19 鎖定的 ultralytics 8.3.253 會把多層的相對專案路徑放到 `runs/detect/` 底下，所以 `runs/<產品>/<區域>` 的訓練寫到 `runs/detect/runs/<產品>/<區域>/train`，評估、部署、重試卻到 `runs/<產品>/<區域>/train*` 找最新的權重。新產品因此在評估失敗；唯讀重現顯示 Cable1/A 補訓會選到 `runs/Cable1/A/train10`（2026-07-27，現役 v1.0.6）並部署。10-19 之後站上沒有補訓過。修正後交給 ultralytics 的專案路徑一律是絕對路徑。2026-12-17 在沙盒以「新模型」流程導入新產品 DemoPCB/A 時發現，修正後同一流程部署 v1.0.0，工位重播 2 張實拍 PASS、2 張合成缺件 DETECTION_FAIL。仍未處理：評估與部署仍以修改時間找權重；交接檔驗證失敗時工作會停在排隊中、程序靜默結束；站上沒有替新產品收集照片的「只拍照」功能。

### 已解決（2026-12-17，training 0.6.2）

- **框貼著影像邊緣時，YOLO 資料擴增整步失敗**（training #46，見 LIF-16）：標註只寫到小數 6 位，貼邊的框換算後超出影像約 5e-7，albumentations 一律拒絕，訓練跟著停止。操作員補訓走同一步；本機 10,824 個真實標註檔裡只有 golden v1 的 3 個框會踩到，而 golden 不做資料擴增，所以還沒發生過。2026-12-16 在自動訓練沙盒用公開資料集實際觸發。
- **自動訓練的 cycle 失敗後不再出聲**（training #46，見 LIF-17）：cycle 切好資料集版本後失敗，那批標註已在版本裡、不再算新資料，之後每次執行都說「沒有要訓練的」並以 0 結束，標註從此沒有被評估。驗證：公開資料沙盒中正確的一批得到升版候選、標錯的一批被拒；Cable1/A 複本以出貨設定 1305 秒跑完，只被 golden 擋下（新模型重學的是現役模型自己的資料，本來就不預期升版）。

### 已解決（2026-12-07，training 0.6.1）

- **anomalib 每次訓練出不同的模型**（training #41，見 LIF-15）：設定的 `seed` 只用在資料切分，PatchCore 挑記憶庫的隨機起點與隨機投影都沒有固定。用同一批 Cable1/A 影像訓練兩次，經工位路徑重播，分數整體差約 0.14（最多 0.25），門檻 0.5 時 149 張有 13 張判定翻轉；AUROC 相同，也就是排序不變，但門檻落點每次不同。修正後再訓練兩次：99 個模型張量相同，149 張分數相同。固定種子後的離線評估（12-01 影像依拍攝批次留出）：沒參與訓練的 30 張正常品誤判 1 張，3 片線序對調板都抓到。開線校正後只有一天的影像，所以 Cable1/A 的 anomalib 仍不能上線。

### 已解決（2026-12-03，inference 2.0.0／2.0.1／training 0.5.0）

- **GAP-02 缺模型時失效開啟**：已啟用的顏色檢查或 anomalib，檔案不存在或沒有設定路徑時，模型設定驗證會拋出錯誤，該次檢測以 ERROR 結束並指出檔名（與缺少 YOLO 權重相同）。以前只發警告、關掉該項檢查照樣判定：把顏色模型移走後重播已存的 Cable1/A 板子，2 片顏色 NG 的板子變成 PASS；修正後 5 片都是 ERROR，以真實設定重播則判定不變。出處：`I/core/config_validation.py:98-124`（inference #72）。
- **LIF-09 不可部署的 anomalib 結果照樣能部署**：訓練端的 `deploy` 與 `package` 現在依報告的 `usable_for_deployment` 拒絕（training #30）。推論端不檢查這個標記，但 2.0.1 起會拒絕沒有記錄工位輸入的模型（GAP-19）。
- **anomalib 訓練輸入與工位不一致（訓練端）**：見 LIF-13。Cable1/A 以工位路徑重播：用相機原圖訓練的 Padim 每張都打 1.0 分（AUROC 0.49）；用工位格式訓練的 PatchCore layer2+layer3 AUROC 0.984（沙盒，未部署；依影像切分，偏樂觀，2026-12-28 依板子切分重驗，對沒看過的良品板平均 0.75）。
- **GAP-19 工位不比對 anomalib 的訓練輸入**（inference 2.0.1，#76）：載入模型時比對戳記的 `input_transform` 與 `infer()` 實際餵給模型的格式，缺少或任何欄位不同就拒絕，切換模型與推論兩條路徑都會檢查，ERROR 會寫出不同的欄位與處理方式。以沙盒重播：戳記有記錄的 Cable1/A Padim 130 張分數與改動前完全相同；沒有記錄的 PatchCore 與 repo 內的 PCBA1/B 都以 ERROR 結束。建置驗證的 `--check-anomalib` 只列出這類模型、不會失敗；CI 的執行檔因為取出的是 Git LFS 指標，對 PCBA1/B 只檢查匯入。

### 已解決（2026-12-01）

- **YOLO 訓練靜默中止**：2026-10-19 升級 ML 套件（mlflow 3.17）後，到 2026-12-01 修正前，每個 YOLO 訓練工作（含操作員補訓）一進入訓練就靜默結束：mlflow 3.x 預設拒絕 `./mlruns` 檔案式追蹤，例外沒被工作執行緒攔下，背景程序以代碼 0 結束，狀態停在「訓練中」。所以 10-20 基準版標為「已實作」的 LIF 列，這段期間實際上沒有在訓練。修正：`T/src/picture_tool/tracking/experiment_tracker.py`（`MLFLOW_ALLOW_FILE_STORE`）、`T/src/picture_tool/gui/task_thread.py`（最外層攔下所有例外並把工作標為失敗）。
- **LabelImg 無法啟動**：鎖定的訓練環境沒有 lxml，LabelImg 一啟動就失敗；現在 lxml 改為選用（`T/src/picture_tool/libs/labelImg/libs/pascal_voc_io.py`）。
- **部署 ≠ 上線**：產品有生效中檢測發版時，部署到 `models/` 的新模型不會被產線使用。現在推論端會自動建立只換 YOLO 的候選發版（草稿），在「模型補訓」第 5 步啟用後才上線；`status.json` 記錄 `deployed_version`、`deployed_weight_sha256`，讓推論端判斷這筆工作的模型是否已上線（見 §7、§8）。

---

## 10. 待決定事項

這一節不是程式問題，而是系統**應該**達到什麼目標的決定。沒有這些目標，就無法判斷 §9 的落差和目前的過殺率能不能接受。建議由產線主管或品保主導決定，工程提供數據。

| 編號 | 需要決定的事 | 目前狀況 |
|---|---|---|
| TBD-01 | 各產品允收的漏檢率 | 關卡 5 以驗收快照當時的漏檢數作為上限；Cable1/A 驗收集目前漏檢 0 |
| TBD-02 | 各產品允收的過殺率 | 目前沒有上限。實際過殺率與 NG 比例請查站上資料庫（見文件開頭說明） |
| TBD-03 | 每件檢測時間或節拍上限 | 目前沒有定義。實測 p95 133 ms，自動觸發約 404 ms |
| TBD-04 | 每個產品要檢出哪些缺陷，並確認判定規則 | 目前只寫在模型設定裡，例如 Cable1/A 檢查線序、LED 檢查顏色和每區 9 顆的數量；需要跟產品圖面或 BOM 對照確認 |
| TBD-05 | Cable1/A 什麼時候正式驗證發版，並用正確曝光重拍驗收集 | 目前以「接受風險」模式執行。用產線的發版重跑現有的 250 張：漏檢 0、誤殺 2（2026-12-30 沙盒）；影像是 07-29 曝光錯誤期間拍的，環境定版後仍要重拍。關卡 5 的誤殺上限（10 張）取自 2026-08-13 的驗收快照，重拍後要一起重做 |
| TBD-06 | PCBA1 還要不要上線；anomalib 的部署條件 | PCBA1 目前沒有在檢測；repo 內的 PCBA1/B anomalib 模型不可用（2.0.1 起工位會拒絕載入），要用工位格式重新訓練，且需要異常樣本驗證門檻。預設模型 Padim/layer1 分不出 Cable1/A 的板子；PatchCore 的預訓練權重已隨 repo 附上（LIF-14）。Cable1/A 沙盒實驗（不在產線）：只用 07-29 影像訓練時，11-30 之後的正常畫面幾乎全被判異常；加入 12-01 的畫面並固定種子後（LIF-15），11-17 的正常畫面約 0.40、11-30 為 0.00，都低於門檻 0.5（12-03 記下的 11-17 落在 0.53～0.57，是一次未固定種子的訓練）。12-01 的影像依拍攝批次留出時，沒參與訓練的 30 張正常品誤判 1 張。2026-12-28 依板子切分重驗，線序接錯對沒看過的良品板 AUROC 平均只有 0.75（先前的 0.98 是依影像切分）。要用 12-01 開線校正後連續幾天、更多片板子的影像，並依板子切分，才能評估能否上線 |
| TBD-07 | 資料保存期限與磁碟政策 | 保存期限的程式已經寫好，但沒有啟用；備份從不清理 |
| TBD-08 | 要不要啟用公司伺服器同步、要傳哪些欄位 | 程式已完成但停用；待送佇列包含全部歷史紀錄 |
| TBD-09 | 權限劃分：哪些操作要 PIN、要不要閒置自動上鎖、角色要不要分開 | 只有一組共用 PIN；光源校正不需要 PIN |
| TBD-10 | 光學條件標準化與斷線處理：白平衡、色卡、相機自動重連 | 程式不控制白平衡等參數；站上沒有色卡；自動重連是關閉的 |
