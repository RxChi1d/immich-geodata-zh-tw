# 更新日誌

此檔案記錄專案的所有重要變更。

格式基於 [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)，
專案遵循 [語義版本控制](https://semver.org/spec/v2.0.0.html)。

安裝說明與使用方式請參閱 [README](README.md)。

---

## [未發佈版本]

---

## [3.3.2] - 2026-12-22

本版本為資料庫例行性更新，並修正自動 PR 無法觸發 CI 檢查的問題。

### Changed
- **更新馬來西亞（MY）LocationIQ 查詢快取**：納入 `data/locationiq/MY.csv` 例行補查的 45 筆新座標資料。

### Fixed
- **修正自動 PR 未觸發檢查的工作流問題**：`auto-update.yaml` 改用 `AUTO_PR_TOKEN`（Fine-grained PAT）建立 PR，避免被 GitHub 防迴圈機制擋下而卡在必要檢查未啟動。

---

## [3.3.1] - 2026-10-09

本版本修正 Immich v3.3.0 的相容性問題。

### Deprecated
- **`i18n-iso-countries`**：僅供 Immich v3.3.0 以前使用。release 暫時保留，待不再支援舊版時移除。

### Fixed
- **相容 Immich v3.3.0**：整合式部署的 `update_data.sh` 不再因找不到 `i18n-iso-countries` 而啟動失敗。Immich v3.3.0 起改由 `geodata/countryInfo.txt` 讀取國名，release 因此新增已換成繁體中文國名的 `countryInfo.txt`，腳本也會依實際存在的檔案決定安裝內容。遇到啟動失敗的使用者重新啟動容器即可；Immich v3.3.0 以前的行為不變。

---

## [3.3.0] - 2026-09-18

本版本改用地點類別（而非人口門檻）判斷 GeoNames 收錄範圍，新增發布前剪枝大幅縮小資料庫，並調整馬來西亞、印尼的城市顯示層級；同時更新臺灣、印尼、南韓圖資，並修正多項自行建置與 nightly 建置的穩定性問題。

**升級提醒**：
- 本版本調整了全球地名收錄規則，並更新臺灣、印尼、南韓的行政區資料。請在更新後於 Immich 執行「重新擷取照片中繼資料」，以套用最新資料。

### Added
- **自動修正標錯的行政區**：使用 LocationIQ 查詢的地區，若 GeoNames 記載的一級行政區與 Natural Earth、LocationIQ 兩個來源一致指向另一個行政區，會自動更正，兩者不一致時保留原值；馬來西亞修正 95 個地點。自行建置會同步產生 `{國碼}_admin1_fixes.csv` 記錄本次判定。**建議重新提取中繼資料**。
- **自行建置可指定 LocationIQ 欄位設定路徑**：新增 `--locationiq-address-fields` 參數，修正在非專案目錄執行下載執行檔時找不到設定的問題。使用官方發布資料者不受影響。

### Changed
- **地名收錄改用地點類別判斷**：不再以登記人口達 100 人為門檻（許多真實聚落的人口欄位是空白或 0），改依聚落與行政區點類別收錄；廢棄、已毀與歷史地點不再收錄。馬來西亞收錄地名由 791 個增為 19,903 個，人煙稀少地區不再只顯示國名而沒有行政區。**建議重新提取中繼資料**。
- **發布前剪除多餘地名點**：新增剪枝步驟，刪除「刪了也不會改變任何查詢結果」的重複點位。全球地名減少 33.5%，密集地區的地點查詢延遲降低約三分之二，顯示的地名與行政區完全不變。**不需要重新提取中繼資料**。做法見[地名點剪枝](docs/zh-tw/point-pruning.md)。
- **馬來西亞城市名改為縣級**：固定顯示縣（daerah）名，取代原本混雜村、鎮、市轄區的英文地名；19,903 個地點中 96.5% 已有對應中文縣名。**建議重新提取中繼資料**。
- **印尼城市名改為郡級**：改顯示郡（kecamatan）取代原本過粗的縣市層級，可顯示的地點名稱由 514 個增為 6,908 個，並彙整國教院譯名表、維基資料與 OpenStreetMap 補上 286 個中文郡名。**建議重新提取中繼資料**。判準見[City 層級的選擇條件](docs/zh-tw/city-level-criteria.md)。
- **臺灣圖資更新**：村里界資料更新至國土測繪中心 2026-06-24 版，新增數個村里並修正邊界。
- **印尼圖資更新**：行政區邊界更新至地理空間資訊局 2026-06-12 版。**建議重新提取中繼資料**。
- **南韓行政區改制**：資料更新至 2026-07-01 生效的最新行政區劃，全羅南道與光州廣域市合併為「全南光州市」，仁川中區、東區、西區改制為濟物浦區、永宗區、西海區與黔丹區。**建議重新提取中繼資料**。
- **南韓地名改用韓國官方漢字**：與日本地名的處理方式一致，改以韓國官方漢字表記為準（如「淸州市」「尙州市」），共 147 筆用字調整。
- **文件重整**：README 聚焦安裝流程，其餘說明移至 `docs/`，並新增文件索引、貢獻指南與安全性回報方式，補充 macOS 加速器的重啟與分離式部署設定。
- **資料來源聲明**：`NOTICE.md` 補齊 Natural Earth、Wikidata、中文維基百科、韓文維基百科與 i18n-iso-countries 的授權聲明。
- **自行建置目錄結構調整**：LocationIQ 查詢結果、官方圖資中繼檔與外部 vendored 資料分別移至 `data/locationiq/`、`data/handler/`、`data/vendor/`，依產生方式分類。使用官方發布資料者不受影響。
- **自行建置記憶體用量降低**：讀取 Natural Earth 行政區邊界改為直接解析所需欄位，記憶體峰值由 384 MB 降為 73 MB。

### Removed
- **自行建置移除 `--min-population` 參數**：收錄條件不再與人口有關，該參數已無作用。使用官方發布資料者不受影響。

### Fixed
- **Nightly 版本恢復穩定更新**：修正兩個造成每週自動建置中斷或跳過發布的問題——查詢速率未依服務的每分鐘上限節流、以及發布條件誤判為中繼資料未變動。現在額度用完時會保留已查結果並照常發布。
- **單一查不到的座標中斷整次建置**：逆地理查詢對查無此地的座標，原本視為錯誤中止整次建置且不保存進度，現在改為跳過並於下次重試。僅影響自行建置且指定 LocationIQ 國家的情況。
- **同座標地名整組消失**：多筆地名共用完全相同座標時，原本的保留條件可能同時落空使整組被丟棄；現在固定保留編號最小的一筆，50 個原本消失的地名因此復原。
- **自行建置的 LocationIQ 譯名品質**：查詢結果原本會覆蓋既有中文城市名（例如「蕉賴」變成「吉隆坡」），中文字元也會被存成亂碼；現在只在缺中文名時才採用查詢結果，並修正編碼問題。
- **南韓地名錯誤**：修正冠岳區、松坡區、驪州市、全南光州市咸平郡等 4 處長期存在的錯誤地名，共影響 69 筆。
- **安裝文件與提示修正**：更正手動部署下載目錄、指定版本網址與 `docker-compose.yml` 服務名稱等錯誤說明；安裝位置有誤時一併提示可用 `IMMICH_BUILD_DATA` 指定 geodata 目錄。
- **自行建置不再強制要求 LocationIQ API key**：所有地區改用官方圖資後，只有指定需要 LocationIQ 的國家才會要求金鑰。
- **自行建置的翻譯階段不再讀取無用資料**：修正誤將各國官方圖資中繼檔當成 LocationIQ 查詢結果載入的問題，減少約 25 萬列無用資料的讀取。

### Security
- **相依套件更新**：`quinn-proto` 更新至 0.11.17，解除 QUIC 封包重組可造成記憶體耗盡的警示。本專案未啟用 HTTP/3，未受影響。

---

## [3.2.0] - 2026-08-18

本版本讓部署腳本可在官方容器以外的環境安裝資料，並修正安裝流程中數個會靜默失敗或破壞現狀的問題。

### Added
- **非容器部署支援**：`update_data.sh` 可在 macOS 原生 worker、LXC 與裸機等非容器環境安裝資料。安裝位置改為自動偵測，需要時可用 `IMMICH_SERVER_ROOT` 指定 Immich server 根目錄，geodata 位置則沿用 Immich 自身的 `IMMICH_BUILD_DATA`。
- **安裝結果驗證**：安裝後確認資料確實寫入 Immich 會載入的位置，包含實際決定國名顯示的 `en.json`，不一致時直接報錯，不再出現「安裝成功但資料沒生效」的情況。
- **新增參數**：`--print-paths` 可在安裝前確認解析出的目標路徑；`--archive` 可直接以本機既有的 `release.tar.gz` 安裝，適用於離線環境。

### Changed
- **安裝路徑改以目錄結構判斷**：不再讀取 Immich 版本推斷路徑，因此 Immich 變更目錄結構時不需要再修改腳本，安裝流程也不再依賴 Node.js。
- **文件說明**：README 與 README.en 補充本專案同時支援 Immich v2 與 v3，並新增非容器部署的說明章節。
- **Release 頁面精簡**：發佈頁面不再附帶未壓縮 CLI binary、ldd 診斷清單與 build manifest 等工程性檔案；預編譯 CLI 仍以 tar.gz 與對應 sha256 校驗檔提供。

### Fixed
- **安裝失敗不再留下半套資料**：安裝過程中任何一步失敗，都會還原為安裝前的狀態並以錯誤結束，不再出現地理資料已更新但語系資料未更新、或下載中斷卻回報成功的情況。此前在 macOS 等非 root 環境會因調整檔案擁有者失敗而中斷於此狀態。
- **地理資料下載穩定性**：放寬大型資料檔的下載逾時，避免上游伺服器速率下降時，200 MB 以上的資料檔因逾時過短而下載失敗。

### Security
- **語系檔覆寫可能寫穿符號連結**：`langs` 下的檔案若為符號連結，原本的覆寫方式會寫入連結指向的檔案；以 root 執行安裝時，這讓可寫入該目錄的使用者得以影響其他位置的檔案。改為逐檔寫入隨機命名的暫存檔後 rename。

---

## [3.1.0] - 2026-06-06

本版本整合國教院官方譯名全面提升全球地名的翻譯品質，並新增印尼繁體中文在地化。

**升級提醒**：
- 本版本更新全球各地區與印尼的地名資料。若您已部署本專案，請在更新後於 Immich 執行「重新擷取照片中繼資料」，以套用最新資料。

### Added
- **國教院官方譯名整合**：全球地名翻譯新增國家教育研究院《外國地名譯名》資料來源，以信心分級補洞並升級為官方臺灣譯名，提升全球非特化地區的中文覆蓋率與譯名品質。
- **印尼繁體中文在地化**：新增印尼行政區支援，採用 BIG（印尼地理空間資訊局）官方村界圖資，省與縣市名稱提供繁體中文翻譯，並以村級資料提升定位精準度。

---

## [3.0.0] - 2026-06-05

本版本為重大更新：新增泰國繁體中文在地化，並將資料處理引擎全面遷移至 Rust。

**升級提醒**：
- 若媒體庫含有泰國地區照片，請在更新後於 Immich 執行「重新擷取照片中繼資料」，以套用最新的泰國資料。
- 若有自動化腳本下載 Rust binary 資產，請注意資產檔名已變更（見 Changed）。

### Added
- **泰國繁體中文在地化**：泰國行政區改採官方 COD-AB 邊界資料搭配 Wikidata 繁體中文翻譯，一級行政區（府）全數翻譯、二級行政區（縣）覆蓋率約 94%，取代先前以 LocationIQ 產生的簡體與未翻譯名稱。

### Changed
- **資料處理引擎全面遷移至 Rust**：正式發布流程改由 Rust pipeline 產生，提升處理效能與發布可重現性。
- **南韓地理資料更新**：同步 admdongkor 最新行政區界資料。
- **Release 資產檔名變更**：Rust binary 由 `immich-geodata-migration` 更名為 `immich-geodata`，Release 下載資產檔名同步更新為 `immich-geodata-x86_64-unknown-linux-gnu`。

### Removed
- **Python 資料處理工具鏈**：Python 實作正式退場，所有資料處理與發布流程改由 Rust CLI 提供。

### Fixed
- **地名翻譯正確性強化**：所有 Wikidata 翻譯逐級驗證行政隸屬關係（二級對一級、一級對國家），杜絕同名地名錯配（例如泰國難府不再被無關的同拼寫條目干擾）；跨行政區同名單位不會再取得錯誤翻譯，無法確認時保守顯示官方名稱。
- **資料更新流程穩定性**：Wikidata 查詢加入自適應速率控制與每端點節流，避免大量請求被拒導致更新緩慢或中斷；發布流程新增地理資料完整性檢查，防止任一國家資料靜默缺漏。

---

## [2.2.4] - 2026-05-25

### Changed
- **地理資料維護更新**：更新臺灣、日本、南韓與泰國反向地理編碼資料，讓 release 套件與最新可用來源資料保持同步。
- **地理資料處理架構**：整理國別 Handler 結構、註冊流程、共用 admin/geospatial 工具與 Polars 資料處理流程，維持既有輸出行為並提升後續維護性。
- **南韓資料處理**：拆分南韓翻譯與特殊規則資料，讓地名轉換邏輯更清楚、可測且易於調整。
- **測試覆蓋**：新增 geodata handler registry、admin1 mapping、南韓處理器與 geoname ID 掃描相關測試，保護架構整理後的既有行為。

### Fixed
- **Nightly workflow refspec 衝突**：將內部 nightly 建構分支改為 `nightly-build`，避免與公開 `nightly` tag 衝突，並維持既有 nightly release 行為不變。
- **Wikidata 翻譯穩定性**：保留語言回退順序，並改善進度與快取命中顯示。
- **Admin1 mapping cache**：避免同一程序中重新產生 CSV 後仍讀到舊 mapping。
- **資料正規化與檔案處理**：強化空值 sentinel、檔案讀取錯誤訊息，以及 malformed `geoname_id` 的處理。

## [2.2.3] - 2026-03-06

### Changed
- **泰國地理資料更新**：更新泰國反向地理編碼資料，讓 release 套件持續同步最新來源資料。
- **Release Notes 規範**：補充發布說明撰寫規範，統一分類、emoji 與比較連結格式。

### Fixed
- **自動更新變更偵測**：統一 release 與 auto-update workflow 的變更判斷方式，減少重複邏輯並避免不必要的發布流程。
- **Nightly 發布策略**：改用單一 `nightly` tag 與 pre-release，避免自動更新累積大量動態 tag。

## [2.2.2] - 2026-02-13

### Changed
- **泰國地理資料更新**：更新 2026-01-29 與 2026-02-13 的泰國反向地理編碼資料。

### Fixed
- **Nightly tag 與分支命名衝突**：調整動態 nightly tag 產生方式，避免與分支名稱衝突並確保自動更新流程穩定執行。

## [2.2.1] - 2026-01-29

### Changed
- **泰國地理資料更新**：匯入 2025-12-05 的泰國反向地理編碼資料。
- **Release 流程審核**：release 與 auto-update 變更改由 Pull Request 進入主分支，讓資料更新與發布流程更可追蹤。
- **Nightly 同步流程**：新增 main 到 nightly 的同步流程，確保穩定版本修正能自動帶入 nightly 建構。
- **資料來源聲明**：補充南韓資料來源 `admdongkor` 的授權與歸屬資訊。

### Fixed
- **Nightly 分支同步**：調整 release 分支命名與同步方式，避免 nightly 分支、tag 與自動同步流程互相衝突。
- **Release 套件內容**：移除 release 打包階段對 `update_data.sh` 的額外處理，讓壓縮檔內容與 repository 版本一致。

## [2.2.0] - 2025-11-22

### Added
- **Wikidata 翻譯工具**：通用地名翻譯引擎，支援 P131 驗證、P31 過濾、多語言回退與 OpenCC，並使用 Context-Aware Cache（`TranslationCacheStore`）將翻譯結果、搜尋結果依 `TranslationItem.id` 獨立儲存，確保同名不同父層的行政區在搜尋、驗證、快取各階段完全隔離。
- **翻譯可追溯性**：翻譯結果包含實際使用語言、QID、父層驗證狀態與時間戳記，提升除錯與品質分析能力。
- **南韓地理資料處理器**：從 admdongkor 專案提取官方行政區邊界並自動翻譯為繁體中文。廣域市統一加「市」字（首爾市、釜山市），濟州道區分濟州市，世宗市採用業界通用譯名（大平洞、賽倫洞等）。自動拆分「市＋區/郡」，支援特殊行政結構。
- **資料來源授權聲明**：新增 NOTICE.md 完整聲明第三方資料授權，符合 GeoNames (CC-BY 4.0) 與 OpenStreetMap (ODbL 1.0) 等授權要求。

### Changed
- **Release 套件一致性**：release 壓縮檔與 README/README.en 現在都改為指向 release 內的 `update_data.sh`，避免使用者拉取 main 分支腳本造成版本不一致。
- **LocationIQ QPS 預設值**：從 1 調整為 2，提升資料處理效率。
- **GeoData 欄位順序**：統一 GEODATA_SCHEMA、各國 Handler 與 LocationIQ 流程，並將欄位實際順序調整為 `latitude, longitude, country, admin_1, admin_2, admin_3, admin_4`，同時更新 meta_data CSV 與文件，確保所有 ETL 階段與翻譯腳本依此排列讀寫。
- **Admin 欄位缺值處理**：meta_data CSV 在產生時保留 Null，不再強制輸出空白字串，並於讀取階段透過共用的 `fill_admin_columns()` 將 `admin_1-4` 的缺值統一補為空字串，避免 Polars 將空欄解析成 `None` 造成翻譯流程異常。
- **Extract 儲存邏輯**：重構為共用方法，消除重複程式碼。
- **Extract CSV 排序策略**：擴充至全欄位排序（latitude, longitude, country, admin_1-4），優化版本追蹤效果，同一行政區資料聚集在一起，提升可讀性。
- **資料預覽多樣化**：Extract 完成後採用階層式去重策略，優先確保不同省/道/市（admin_1），資料不足時才顯示同一省內的不同市/區，最大化地理區域代表性。

---

## [2.1.0] - 2025-10-18

### Changed
- **日本政令市區名**：政令市記錄的 admin_3 欄位填入區名，保留來源資料的完整行政層級資訊
- **Admin2 資料處理簡化**：移除 admin2Codes.txt 翻譯流程，僅保留下載與複製，因該檔案在 Immich 的反向地理編碼中不會被使用
- **國家代碼過濾邏輯統一**：在 main.py 集中處理所有 --country-code 參數的過濾，移除分散在各模組的重複邏輯，提升程式碼可維護性

---

## [2.0.0] - 2025-10-11

### Added
- **Handler Registry**：`register_handler` 與 `get_handler` 讓 `extract` 與 `enhance` 指令依國碼載入專用處理器，減少手動切換設定。
- **GeoData Handler 架構**：建立共用基底類別與鉤子機制，整合原本分散的流程並提供一致的擴充介面。
- **Enhance 工作流程整合**：`update_geodata()` 同步更新 admin1 與 cities500，集中管理 geoname ID 範圍與處理日誌。
- **Geoname ID 管理**：以動態計算方式分配 geoname ID，確保新資料集不與既有編號衝突。
- **行政區處理指南**：新增臺灣與日本行政區處理文件的中英文版本，說明資料來源、層級對應與轉換策略。
- **Japan GeoData 處理器**：引入 `JapanGeoDataHandler` 與 `meta_data/jp_geodata.csv`，使用官方行政區資料提供日本地區全自動 ETL。

### Changed
- **Schema 與常數來源**：將資料表 schema 與常數集中於 `core/schemas.py` 與 `core/constants.py`，降低重複定義與匯入依賴。
- **國別處理器整合**：既有國家處理器改為透過新基底類別運行，擴充流程與錯誤訊息更一致。
- **CLI 行為**：`enhance` 指令自動略過已由 Handler 支援的國家並整合原有 modify 流程，降低重複執行風險。
- **經緯度精度**：`GeoDataHandler` 統一輸出經緯度為 8 位小數，確保重複匯出時差異最小化。
- **執行環境設定**：移除多餘的 `SHAPE_RESTORE_SHX` 參數，簡化預設值與除錯流程。
- **專案文件結構**：重寫 README 與 README.en 導覽章節，並建立 `docs/zh-tw/` 與英文對應路徑以統一文件架構。
- **工具模組架構**：將 `core/utils.py` 重構為模組化套件，拆分為 `logging`、`filesystem`、`alternate_names`、`geoname_ids` 四個子模組，改善程式碼組織與可維護性，並移除所有 `sys.path` 操作改用標準相對匯入。

### Fixed
- **輸出路徑處理**：建立輸出資料夾後再寫入，避免因路徑不存在而失敗。

## [1.2.2] - 2025-09-19

### Changed
- **Geodata Refresh**: 自動資料管線匯入 2025-09-12 的反向地理編碼資料集，確保 Nightly 建構持續同步最新地理資訊。
- **Deployment Guidance**: README 說明更新為使用 `exec start.sh`，避免 Immich 1.142.0+ 在整合式部署時因路徑誤判而發生重啟循環。

## [1.2.1] - 2025-09-08

### Changed
- **發佈流程**：推送以 v 為前綴的標籤自動觸發 Release，並在建置前依 PEP 440 驗證版本格式。
- **NLSC 圖資更新**：村(里)界資料更新至 `1140825`，同步調整 `meta_data/taiwan_geodata.csv` 之中心點座標（WGS84）

## [1.2.0] - 2025-09-04

### Added
- **Immich 版本自動偵測**：部署腳本支援自動識別不同版本的 Immich 容器結構，確保新舊版本相容性
- **可靠的版本比較機制**：部署腳本提升版本號判斷的準確性，避免因版本比較錯誤導致的路徑選擇問題
- **CLI 參數支援**：Taiwan geodata 處理工具新增命令列參數 (`--shapefile`, `--output`)

### Changed
- **依賴管理系統**：遷移至 uv 現代化套件管理，提升安裝效能並簡化專案維護
- **CI/CD 管線**：GitHub Actions 升級至 Python 3.13 並採用 uv 快速安裝流程
- **安裝方式**：本地開發安裝改為 `uv sync`，執行命令更新為 `uv run python main.py`
- **容器路徑更新**：調整 i18n-iso-countries 路徑以支援 Immich 1.136.0+，並新增版本相容性說明
- **NLSC 圖資更新**：更新至版本 1140620，提升臺灣地理資料準確性
- **依賴結構調整**：將 geopandas 提升為運行時依賴，並移除未使用的 scipy 開發依賴；升級核心套件至最新穩定版本

### Fixed
- **Immich 版本判斷邏輯**：修正容器路徑變更的版本分界點從 1.139.4 改為 1.136.0，確保版本判斷的準確性
- **版本發布邏輯**：Release workflow 自動識別預發布版本，確保只有穩定版本被標記為 Latest
- **指令範例調整**：統一文檔中的國家代碼參數為 `JP KR TH`，符合 CI/CD 流程

### Removed
- **舊式依賴管理**：移除 requirements.txt，統一使用 pyproject.toml 管理套件依賴
- **文檔結構優化**：移除過時的版本遷移警告
- **過時地理資料**：移除基於 LocationIQ 的臺灣地理資料檔案，統一使用 NLSC 官方資料

## [1.1.4] - 2025-08-11

### Added
- **AI 協作文件**：完整的 CLAUDE.md 檔案，包含專案指引、編碼規範與 AI 協作說明，改善開發工作流程
- **強化開發指引**：完整的編碼慣例、提交標準與語言使用規則，提升程式碼品質

### Changed
- **專案依賴套件**：更新核心依賴 (polars 1.32.2、regex 2025.7.34、requests 2.32.4)，提升效能與安全性
- **開發環境**：更新開發依賴套件 (geopandas 1.1.1、ruff 0.12.8、scipy 1.16.1)，改善程式碼品質與分析工具
- **專案維護**：改善 .gitignore 設定，排除暫存檔案與開發產物
- **資料更新**：更新反向地理編碼資料

## [1.1.3] - 2025-07-19

### Changed
- **強化資料追蹤**：改善中繼資料 CSV 檔案追蹤功能，提供更好的資料管理與監控

### Fixed
- 解決自動化資料處理工作流程中 CSV 檔案處理問題

## [1.1.2] - 2025-06-10

### Added
- **英文文件**：為國際使用者與貢獻者提供完整英文 README
- **雙語支援**：提供繁體中文與英文雙語完整文件

### Changed
- **文件結構**：改善安裝與使用說明的組織架構與清晰度
- **使用者體驗**：提升非中文使用者的可及性

## [1.1.1] - 2025-05-30

### Fixed
- **發佈自動化**：解決夜間建構系統中日期排序問題
- **CI/CD 流水線**：改善自動化發佈重建流程的可靠性

## [1.1.0] - 2025-04-12

### Added
- **NLSC 整合**：使用國土測繪中心 (NLSC) Shapefile 資料進行官方臺灣地理資料處理
- **強化臺灣準確度**：提供臺灣地區權威邊界與行政資料

### Changed
- **文件更新**：同步依賴套件版本並改善專案文件
- **地理資料品質**：大幅提升臺灣地理資訊準確度

## [1.0.0] - 2025-04-09

### Added
- **核心臺灣在地化**：完整的臺灣地區反向地理編碼最佳化
- **中文翻譯**：國內外地點的繁體中文名稱
- **行政區劃最佳化**：修正臺灣直轄市與縣市顯示問題
- **自動化更新**：簡化發佈系統與自動化資料更新
- **Docker 整合**：容器化部署與整合/手動部署選項

### Changed
- **發佈系統**：重構並簡化發佈自動化流程
- **腳本強化**：改善更新腳本的標籤驗證與錯誤處理

## [release-2025-04-05] - 2025-04-05

### Added
- **泰國支援**：泰國 (TH) 地區地理資料處理
- **國際擴展**：將在地化功能擴展至臺灣以外地區

## [release-2025-02-06] - 2025-02-06

### Changed
- **翻譯改善**：強化翻譯處理與準確度

## [release-2025-02-05] - 2025-02-05

### Added
- **韓國中繼資料**：支援韓國地區地理資料處理

### Fixed
- **翻譯處理**：解決翻譯腳本問題並改善可靠性

---

特定變更的詳細資訊請參閱 [提交歷史](https://github.com/RxChi1d/immich-geodata-zh-tw/commits/main) 或 [發佈頁面](https://github.com/RxChi1d/immich-geodata-zh-tw/releases)。

[未發佈版本]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v3.3.2...HEAD
[3.3.2]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v3.3.1...v3.3.2
[3.3.1]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v2.2.4...v3.0.0
[2.2.4]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v2.2.3...v2.2.4
[2.2.3]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v2.2.2...v2.2.3
[2.2.2]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v1.2.2...v2.0.0
[1.2.2]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v1.1.4...v1.2.0
[1.1.4]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/RxChi1d/immich-geodata-zh-tw/compare/cb70535...v1.0.0
[release-2025-04-05]: https://github.com/RxChi1d/immich-geodata-zh-tw/releases/tag/release-2025-04-05
[release-2025-02-06]: https://github.com/RxChi1d/immich-geodata-zh-tw/releases/tag/release-2025-02-06
[release-2025-02-05]: https://github.com/RxChi1d/immich-geodata-zh-tw/releases/tag/release-2025-02-05
