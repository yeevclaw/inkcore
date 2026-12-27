# 複審結論｜需修訂項目清單

**ChiaKey v2.1.0-beta.4 的官方 macOS 安裝包缺少獨立反查模組，靜態證據成立。** 報告把這個結論延伸到尚未檢查的 v2.0.1，並把「模組缺件」直接估成「只改一處就符合驗收」，這兩點需要修正。建議保留 **先在 Jeff 的 Mac 驗證官方版，再決定是否本機修改、自用免年費、暫不建 GitHub Fork** 的方向。工時、並存方式及反查實作路線要等固定版本的 Mac 基線確認後再定。

## 關鍵發現｜部分成立

| 主張 | 判定 | 證據與界線 |
|---|---|---|
| 官方 macOS pkg 未附反查模組 | **成立，限 v2.1.0-beta.4 的封裝** | 逐筆掃描 Payload 的 203 筆清單項目，沒有 `Modules/` 或 `YKReverseLookup.bundle`。第 143、154、160 行是三個語系的 `TakaoReverseLookup.nib`。清單可確認獨立模組缺件，實際送字後是否出現提示仍待 Mac 測試。 Payload 清單（sources/chiakey-2.1.0-beta.4-pkg-payload-files.txt:143） |
| Mac 載入器只註冊六個模組 | **六個靜態套件成立** | 第 407–414 行的六個靜態套件沒有反查。第 546–548、558、573–578 行另接上使用者模組路徑和 bundle 載入器，因此執行期模組總數沒有六個的上限。 OpenVanillaLoader.mm（sources/chiakey-OpenVanillaLoader.mm:407） |
| 共用核心只在 Windows 編入反查 | **成立，限所存 `chiakey_core` CMake target** | `if(WIN32)` 加入兩個反查 `.cpp`。Mac 的 Xcode 專案另有 `YKReverseLookup` target，將它列為主程式建置相依，但 `Copy Files (Modules)` 的 `files` 為空。這能解釋為何可有建置目標卻沒進主程式封裝。 CMakeLists.txt（sources/chiakey-core-CMakeLists.txt:114） Xcode 專案 Copy Files（sources/chiakey-project.pbxproj:691） Xcode target 與相依（sources/chiakey-project.pbxproj:3559） |
| 設定頁及既有 C++ 足以提供企劃書要求的提示 | **部分成立** | Objective-C 設定頁提供三個識別碼，更新全域 `ActivatedAroundFilters`。C++ 用 `keysForValue` 查碼、轉成字根名稱並呼叫 `showToolTip`，目前省略英文鍵碼、跳過找不到碼的字，也沒有在此函式限制只處理注音送字。實際 IMK 顯示時機、焦點和下一鍵仍待驗證。 TakaoReverseLookup.m（sources/chiakey-TakaoReverseLookup.m:77） OVAFReverseLookup.cpp（sources/chiakey-OVAFReverseLookup.cpp:43） |

## 版本、SHA 與授權核對

- **ChiaKey** 存證中的最新預覽版為 `v2.1.0-beta.4`，2026-12-25 14:12:03 UTC 發佈，tag 指向 `edea0bbed0d14b897ebb5b2a5123e1eec5687756`。最新正式版為 `v2.0.1`，2026-12-20 10:34:56 UTC 發佈，tag 指向 `66cf331630d8cc9b8711e40e8840047aeac95623`。兩者均非草稿，均列有 macOS pkg 與 `SHA256SUMS.txt`。12 筆 12 月含 pkg 的 release 可重算。 ChiaKey releases（sources/chiakey-releases.json:1） ChiaKey tags（sources/chiakey-tags.json:1）
- **beta.4 pkg** 檢查紀錄與官方清單的 SHA-256 字串相符，為 `5e4eda2988f3c503739ece5237582f97812a0dd966b007a4fe5e16ece990eb41`。xar 檢查紀錄列有 Developer ID Installer 憑證與簽章欄位。原始 pkg 已刪除，本次核對的是存證字串，pkg 簽章有效性、公證及釘選均待 Mac 驗證。 pkg 檢查紀錄（sources/chiakey-2.1.0-beta.4-pkg-inspect.txt:1） 官方校驗清單（sources/chiakey-v2.1.0-beta.4-SHA256SUMS.txt:1）
- **其他版本與授權** `YahooKeyKey-arm64` 的 `v0.1.9` 發佈日期為 2026-12-16，存證分支最新提交為 `fb5760e523971c2aafe7fcc10bf22166672cb51c`。release 和分支提交可各自核對，tag 是否指向該完整 SHA 待確認。OpenVanilla `1.8.7`、小麥注音 `3.1.1`、鼠鬚管正式版 `1.1.2` 與存證一致。ChiaKey 和 YahooArchive/KeyKey 的 BSD-3-Clause 主張有授權檔支持。將來如散布，仍須按各項元件與資料的條款保留聲明。 arm64 releases（sources/arm64-releases.json:1） arm64 commits（sources/arm64-commits.json:1） ChiaKey LICENSE（sources/chiakey-LICENSE:1） KeyKey LICENSE（sources/keykey-LICENSE.txt:1）

## 需修訂項目

| 項次、嚴重度 | 位置 | 問題與證據 | 建議改法 |
|---|---|---|---|
| 1｜**實質錯誤** | MD 130–132、146–147、213–214；HTML 162–165、180–183、192、204 | 用 beta.4 的 pkg 支持 v2.0.1 的「Developer ID 已核實、無反查」；原始碼與工作流程從 `main` 抓取。所存 ChiaKey 樹 SHA 恰與 beta.4 tag 相符，仍未逐檔把 raw 內容對到 v2.0.1。v2.0.1 的 macOS release notes **只列出** #157，該項標題描述 Windows 更新驗證，也無法由此推得 macOS 二進位沒有其他差異。 抓取紀錄（sources/_fetch-log.tsv:8） release 資料（sources/chiakey-releases.json:1） | 全文標明版本及證據範圍。要用正式版做基線，就先取得正式版同版 pkg、校驗清單與固定 SHA 的來源，再重做封裝、簽章及行為確認。beta.4 可先作為現有證據的重現對象。 |
| 2｜**重大缺口** | MD 98、126、132、148、200–205；HTML 72–75、189–195 | 靜態方案須把 C++ 來源及相依、編譯定義與初始化接進 Mac target。bundle 方案須驗證實際搜尋路徑，空的 Copy Files 階段和使用者路徑的證據不足以保證複製後即載入。企劃書還要求根名＋英文碼、多碼順序、無資料提示、焦點及下一鍵。 載入器（sources/chiakey-OpenVanillaLoader.mm:546） 反查處理（sources/chiakey-OVAFReverseLookup.cpp:74） [企劃書 §3.1](spec-v0.1.md)（spec-v0.1.md:81） | Phase 2 先做固定 SHA 的原生 ARM64 基線建置，再證明模組載入、反查表及設定識別碼接通、IMK 送字後提示有效。以企劃書案例驗收英文碼、多碼、罕用字、查無資料、注音／倉頡切換和焦點。把「只改一處」改為「優先修反查」，工期待原型後重估。 |
| 3｜**實質錯誤** | MD 135、187、239；HTML 105–106、216 | 報告引用的同一份 `CONTRIBUTING` 在第 65 行概述 `ChiaKey.app`，第 72 行明寫先設定 Dev 身分、再原子替換 `ChiaKeyDev.app`。由此直接判定腳本會覆蓋正式版不成立。同一安裝路徑會覆寫檔案，同一輸入來源識別則可能造成註冊衝突。 CONTRIBUTING（sources/chiakey-CONTRIBUTING.md:65） Xcode bundle IDs（sources/chiakey-project.pbxproj:4269） | 讀所選 SHA 的腳本與 plist，優先驗證上游 Dev 身分。核對安裝路徑、主程式和輔助程式 ID、IMK 連線名稱、輸入模式識別碼、偏好設定、詞庫路徑與更新、移除目標。以兩版同時列出、切換、升級與移除後均保留正確資料為驗收。 |
| 4｜**重大缺口** | MD 52、130、133、146、158–164；HTML 169、195、215–217、277 | 把 Apple 的免費 Xcode 裝置測試當成 ad-hoc 安裝 IMK 的主要依據，並把「強制打開」寫成普遍可用。官方流程本身分開使用 Developer ID Application、Developer ID Installer、公證及 Gatekeeper 檢查。#191 移除的是 ChiaKey 自己的舊外掛驗簽，Hardened Runtime 的程式庫驗證另受成品簽章及權利設定影響。 發佈腳本（sources/chiakey-build-release-package.sh:391） 公證及釘選（sources/chiakey-build-release-package.sh:519） PR #191（sources/chiakey-pr-191.json:1） | 自用用本機 ad-hoc `.app` 實測，驗收是在 SIP、Gatekeeper 原設定下可加入、切換和打字。下載的未公證品能否個別放行取決於實際系統判定與管理政策。公開發佈則寫清楚 App 與巢狀元件簽章、pkg 簽章、`notarytool`、釘選與成品驗證的順序。另以成品權利設定及載入紀錄判斷外部 bundle 是否可用。 |
| 5｜**重大缺口** | MD 54、130、150、161–162；HTML 165、178、279–280 | 沒有 Jeff 的 Mac 仍可能由可用的 macOS runner 建出 pkg，但上游實際 runner 配額、備援可用性、簽章與公證條件均待確認。`xcode-27` 是 runner 標籤。備援只在主 runner 未回報 acquired 時啟動，編譯失敗不會切換。Linux 可做靜態與適用的核心測試，無法跑此 Xcode／IMK 流程。 主工作流程（sources/chiakey-wf-release.yml:246） macOS 工作流程（sources/chiakey-wf-release-macos.yml:69） 發佈閘門（sources/chiakey-wf-release-macos.yml:158） | 明列「Mac runner 可建置」「無簽章條件的 dry-run 產物」「供一般使用者安裝的正式 pkg」「Jeff 的互動驗收」各自的門檻。以 `sw_vers`、`uname -m`、`xcodebuild -version` 記錄實機 OS build、架構及工具鏈。macOS 27 相容性與 Golden Gate 名稱維持待確認。 |
| 6｜**重大缺口** | MD 67、130–133、160、184；HTML 178–181、192、216 | 報告已有登出重登提示，仍缺少確認目前載入哪一版的步驟。上游另記載 dev helper 的固定詞庫相依、首次透過 `gh` 取用、本機套件選項。beta.4 release notes 又列有 #195 的 dev 安裝啟動修正，正式版 helper 行為需獨立查證。 CONTRIBUTING（sources/chiakey-CONTRIBUTING.md:58） beta.4 release notes（sources/chiakey-releases.json:1） | 把首次安裝、同身分升級、Dev 並存和回退納入驗收。切離再切回，查執行檔位置、版本與輸入來源。系統仍顯示舊版或未出現時，登出重登後再核對。建置前確認固定版本的依賴能取得，必要時走文件提供的本機詞庫套件路徑。 |
| 7｜**重大缺口** | MD 27、149、179、205；HTML 75、164、182、267 | 兩份樹中的 `cj-ext.cin` blob 同為 `5eb006320eece84cf794f27e0f390a47310c894d`。這只支持該檔相同。beta.2 已明列聯想詞改成自訂詞優先，排序風險超過動態字頻設定。arm64 #14 只能提供測試案例。 ChiaKey 樹（sources/chiakey-tree.json:1） 原版樹（sources/keykey-tree.json:1） beta.2 release notes（sources/chiakey-releases.json:1） arm64 #14（sources/arm64-issue-14.json:1） | 20 組可做初篩。固定倉頡版本、表格、設定與詞庫，分別記錄直碼、萬用碼、翻頁與聯想，區分乾淨和已學習狀態。若差異來自設定或資料，先從該層處理。若差異在候選合併或排序演算法，另立相容工作項目，工時待定位。 |
| 8｜**重大缺口** | MD 101、130、163、262；HTML 170、179、281 | 舊版必須能執行並回應匯出，Rosetta 2 只是 Apple Silicon 上的文件前提。報告有備份提示，缺少搬遷驗收和回退。beta.4 修過不完整備份清掉學習資料及資料庫忙碌時誤報成功等情況，使用 v2.0.1 時尤其應查版本差異。 ChiaKey README（sources/chiakey-README.MD:46） beta.4 release notes（sources/chiakey-releases.json:1） | 先保全舊資料，讓仍可執行的原程式走官方匯出。以隔離資料路徑試匯，驗證自訂詞、學習記錄、自訂訊息與 CIN、重複項和失敗回復。舊程式無法執行或回應時標搬遷待確認，依備份或既有合法匯出檔評估。 |
| 9｜**實質錯誤** | MD 151、156–157、178；HTML 77、166、232、269、275 | README 無相關描述不足以推翻小麥注音的反查能力，MD 自己也把 `?` 是否提供倉頡碼列待確認。Issue 查詢只支持「本次搜尋沒找到」。把 `.cin` 匯入與自動更新存在視為 F08、F12 已滿足，漏掉相容表、升級保留、安全驗證及回退。 小麥注音 release 資料（sources/mcbopomofo-releases.json:1） ChiaKey CIN 文件（sources/chiakey-README.MD:111） [企劃書 F08／F12](spec-v0.1.md)（spec-v0.1.md:73） | 小麥注音標「待確認有無符合送字後提示的功能」，Issue 結論附搜尋範圍與抓取時間。F08、F12 依 Jeff 核准的自用範圍決定延期，保留驗收狀態。 |
| 10｜**建議** | MD 5、111–112、130、133、157；HTML 176–185、216、275 | 手機版是有共同結論的摘要，但 MD 宣稱內容一致。HTML 將倉頡、反查標 ②③，MD 第 4 步將反查、倉頡標 ①②。HTML 把登出重登直接列入 Phase 0，MD 在 H15 才交代。HTML 也省去小麥注音 `?` 的待確認。 [MD Phase 0](eval-report.md)（eval-report.md:107） HTML Phase 0（keykey-modern-eval.html:176） | 將「內容一致」改為「手機版摘要」。統一兩版流程編號、失敗分支、版本證據、驗證狀態和必要的安裝條件。 |

## 路線判定

**R1 適合作為有條件的自用試作。** 先在同一台 Mac 用固定版本確認官方包可裝、倉頡可接受、反查缺口可重現，接著證明上游 Dev 版能原生建置、註冊與回退，再接反查。若這條路通過，維護本機修改、暫不 Fork、暫不付年費都合理。若 Jeff 仍要原企劃的完整 P0、詞庫搬遷及發佈交付，應保留其驗收要求，先由 Jeff 決定是否縮小範圍。Rime 的存證只支持拼音觸發的倉頡反查，可列替代體驗，尚未證明符合注音送字後提示。

## 完成標準逐條回報

| 條號 | 狀態 | 證據 |
|---|---|---|
| 1 | 通過 | 已讀 [企劃書](spec-v0.1.md)、[評估底稿](eval-report.md)、手機版（keykey-modern-eval.html） 與 存證索引及相關原始證據（sources/README.md）。 |
| 2 | 通過 | 已判定關鍵發現「部分成立」，列出 Payload、載入器、CMake、Xcode、Objective-C 設定頁與 C++ 的證據行號。 |
| 3 | 通過 | 修訂清單逐項列出位置、問題、證據、改法與嚴重度，含 HTML 對照。 |
| 4 | 通過 | 已評估 R1、本機簽章、正式簽章公證、GitHub Actions、Linux 工具鏈與 macOS 實機門檻。 |
| 5 | 通過 | 交付判定為「需修訂項目清單」。 |

**產出檔案** codex-review.md 由系統將本回答寫入。複審期間未修改檔案，未操作 GitHub 發佈、登入、憑證或設定。

**實際跑過的驗證** `rg`、`nl`、`sed` 用於行號與內容對照。`wc -l` 回報抓取紀錄 68 行。`python3 -B` 解析 release、tag、repo 和 Git 樹 JSON，重算 12 筆 12 月含 pkg 的 ChiaKey release，比對兩份倉頡 blob SHA，掃描 Payload 的 203 筆項目，並核對存證的 pkg SHA-256 字串。`uname -s` 回報 `Linux`，`command -v xcodebuild` 無輸出。

**未驗證** v2.0.1 pkg 封裝與簽章、beta.4 實體 pkg 的重新雜湊與簽章有效性、兩版公證與釘選、CI 實際 runner 和 Xcode 版本、Jeff 的 Mac OS build、ARM64 建置、ad-hoc 實裝、IMK 反查與升級快取、兩版並存、候選排序與舊詞庫搬遷。
