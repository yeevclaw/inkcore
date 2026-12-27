# KeyKey Modern 怎麼做：評估報告 r3（依工程審查修訂）

- 製作日期：2026-12-27（日）
- 依據：`spec-v0.1.md`（KeyKey Modern 企劃書 v0.1，2026-12-27）；策略工作框架 7 步；手機交付規範；工程審查 `codex-review.md`；公開來源 `sources/`（r2 的 68 筆＋r3 新增 25 筆抓取（共 93 筆），另加 v2.0.1 官方安裝包檢查，索引見 `sources/README.md`）
- 對應手機版：`keykey-modern-eval.html`（**手機版摘要**：結論、流程編號、狀態與本檔一致，細節以本檔為準）
- 修訂前版本：`bak_r2/`（r2，修改前以 python3 shutil 複製並比對 SHA-256）；更早版本 `bak_r1/`
- 逐項修訂紀錄：`revision-log.md`

---

## 0. 證據範圍與標示方式

### 0.1 本輪做了什麼

- **r2 已做**：抓 GitHub 公開 API／raw 檔、Apple 公開頁面；靜態檢查 ChiaKey **v2.1.0-beta.4** 官方 macOS 安裝包。
- **r3 補做**（回應工程審查第 1 項）：
  - 下載 **v2.0.1（正式版）** 官方 pkg（113,447,552 bytes），SHA-256 `d8949dce3457025451be7dd58a05f896de63d74bb902cce65627edb425f470c0` 與官方 `SHA256SUMS.txt` 相符；只讀 xar 目錄與 Payload 檔名清單，**未執行包內任何程式**，檢查後已刪除下載檔。
  - 以**固定 SHA** 抓兩版原始碼：v2.0.1 tag → `66cf331630d8cc9b8711e40e8840047aeac95623`、v2.1.0-beta.4 tag → `edea0bbed0d14b897ebb5b2a5123e1eec5687756`（檔名 `sources/fixed-v2.0.1-*`、`sources/fixed-beta4-*`）。
  - 比對結果：r2 從 `main` 抓的 7 個關鍵檔（載入器、Xcode 專案、CMake、反查 C++、CONTRIBUTING、發佈腳本、macOS 工作流程）與 beta.4 固定 SHA 版**逐位元組相同**；所以 r2 的原始碼證據＝**beta.4**，不是 v2.0.1。
  - GitHub compare API：beta.4 比 v2.0.1 多 164 個 commit、落後 0（`chiakey-compare-v2.0.1_v2.1.0-beta.4.json`）。
- **仍未驗證**：所有需要 Mac 的事（簽章有效性、公證、釘選、安裝、實際打字、建置）。本環境是 Linux，沒有 Mac、沒有 Xcode。

### 0.2 版本證據範圍（全文以此表為準）

| 證據 | v2.0.1 正式版（2026-12-20，66cf331） | v2.1.0-beta.4 預覽版（2026-12-25，edea0bb） |
|---|---|---|
| pkg SHA-256 與官方清單相符 | 〔已核實〕`chiakey-2.0.1-pkg-inspect.txt` | 〔已核實〕`chiakey-2.1.0-beta.4-pkg-inspect.txt` |
| pkg 內附「Developer ID Installer: Yu Wei Chen (94ZM462LXS)」憑證鏈 | 〔已核實，靜態〕簽章是否有效待 Mac | 〔已核實，靜態〕簽章是否有效待 Mac |
| 公證、釘選 | 待 Mac | 待 Mac |
| Payload 無 `Modules/`、無 `YKReverseLookup.bundle`，但有反查設定頁 nib | 〔已核實〕204 筆；nib 在第 144、155、161 行 | 〔已核實〕203 筆；nib 在第 143、154、160 行 |
| 主程式「Copy Files (Modules)」`files` 為空 | 〔已核實〕`fixed-v2.0.1-project.pbxproj` 第 794–803 行 | 〔已核實〕`chiakey-project.pbxproj` 第 691–700 行 |
| 載入器靜態註冊 6 個套件，不含反查 | 〔已核實〕`fixed-v2.0.1-OpenVanillaLoader.mm` 第 400–407 行 | 〔已核實〕`chiakey-OpenVanillaLoader.mm` 第 407–414 行 |
| 另有使用者 `Modules` 路徑與 bundle 載入器（執行期模組數無 6 個上限） | 〔已核實〕第 565–566、576、590–592 行 | 〔已核實〕第 546–548 行起 |
| 舊簽章模組（SignedModules）載入機制 | 仍在（第 535–553 行） | 已移除（PR #191） |
| 共用核心只在 `WIN32` 編入反查 | 〔已核實〕`fixed-v2.0.1-CMakeLists.txt` 第 114–130 行 | 〔已核實〕第 114–131 行 |
| 反查 C++（`OVAFReverseLookup.cpp`） | 與 beta.4 逐位元組相同 | — |
| Dev 安裝腳本用獨立身分 `ChiaKeyDev` | 〔已核實〕`fixed-v2.0.1-dev-install-local.sh` 第 25–27、54–55 行 | 〔已核實〕`fixed-beta4-dev-install-local.sh` 第 24–26、53–54 行 |
| Dev 安裝後自動啟動（#195） | 無 | 有（第 255–260 行 `open -g`） |
| 聯想詞自訂詞優先（#176） | release notes 未列 | beta.2 起（release notes） |
| 備份／匯入修正（不完整備份不再清掉學習資料等） | release notes 未列 | beta.4 起（release notes） |

**結論**：「macOS 官方 pkg 沒附反查模組」的**靜態證據兩版都成立**；實際送字後是否出現提示，兩版都待 Mac 測試。

### 0.3 標示方式

| 標示 | 意思 |
|---|---|
| 〔已核實〕 | 在 `sources/` 內原始檔親眼看到；附檔名、行號，並註明是哪個版本 |
| 〔企劃書〕 | spec-v0.1.md 作者自述，本輪未能由公開資料核實 |
| 〔背景〕 | 撰寫者既有知識，本輪找不到公開出處，**待確認** |
| 〔估計〕 | 時間盒、樣本數等建議值，不是量測結果 |
| 待確認 | 必須在 Jeff 的 Mac 上實測，附方法 |

---

## 結論先行（第 7 步摘要，詳見第 7 節）

**一句話：ChiaKey 的 macOS 官方安裝包（v2.0.1 與 v2.1.0-beta.4 都查過）沒有附上「注音送字後提示倉頡字根」的模組；建議方向不變——不建 GitHub Fork、自用不付 Apple 年費——但做法改成三段：先在 Jeff 的 Mac 驗證官方版（①–④），再用固定 SHA 做原生 ARM64 的 Dev 基線建置並確認可與官方版並存（⑤），通過後才「優先修反查」並用企劃書案例驗收（⑥）。反查工時要等基線與原型做完才估，本版不給數字。**

與 r2 的差別：
1. r2 用 beta.4 的證據寫 v2.0.1；r3 已補 v2.0.1 的 pkg 與固定 SHA 原始碼，兩版分開標示。
2. r2 寫「只改一處、0.5–2 工作天」；r3 改為「優先修反查」：要先證明基線建置、模組載入、設定識別碼接通與 IMK 提示，還要補英文碼等企劃書要求，工時待原型後重估。
3. r2 說自建版會覆蓋官方版；上游 Dev 腳本其實用獨立身分 `ChiaKeyDev`，設計上可並存（實際並存仍待 Mac 驗收）。
4. 簽章、CI、安裝後確認、倉頡排序、詞庫搬遷、小麥注音的判定都已依工程審查意見修正（見 `revision-log.md`）。

---

## 第 1 步　界定問題

### 交辦原文
「想復刻過去慣用的輸入法（Yahoo! 奇摩輸入法 KeyKey）。」

### 改寫後的問題陳述
> **在 2027 年 1 月底前（期限為建議，待 Jeff 確認），用最少工程量，讓 Jeff 在自己的 Apple Silicon Mac、現行 macOS 上，每天用倉頡為主、注音為輔打字，且「注音送字後提示倉頡字根」可用、倉頡候選順序不影響手感——要改哪裡、以哪個版本為基線？需不需要 Fork 與付費簽章？**

| 要素 | 內容 |
|---|---|
| 決策者 | Jeff |
| 成功標準（可衡量） | ① 字根反查：依企劃書 §3.1 驗收——「明、好、森」＋多碼字＋Jeff 自選罕用字＋查無資料的字；提示含字根與英文鍵碼（例「明：日月 AB」）、多碼依表格順序、查無資料時顯示無資料、不搶焦點、不吃下一個按鍵、只在注音送字後提示、切回倉頡可續打；② 倉頡排序：Jeff 日常 20 組〔估計樣本數〕多碼／同碼字，直碼、萬用碼、翻頁、聯想的首選與順序可接受；③ 連續使用 7 天無卡住、無資料遺失〔企劃書 §6〕 |
| 會改變的決定 | 以 v2.0.1 或 beta.4 為基線？要不要改碼？自建版怎麼和官方版並存？要不要付 Apple Developer Program 年費？企劃書 P0 範圍要不要縮小？ |
| 限制 | 不關 SIP／Gatekeeper；輸入內容不外傳；不繞過舊詞庫加密〔企劃書 §1.2〕；開發環境為 Linux，無 Xcode〔企劃書 §8〕；本報告不處理任何登入、憑證或 repo 設定 |

### 值得先挑戰的企劃書前提

1. **「先 Fork 再測」**：仍建議先測。反查缺件已有兩版靜態證據，Phase 0 是「重現與確認」。
2. **「需要完整盤點原版全部功能」**：Jeff 的痛點是倉頡手感＋字根反查。全量考古可延後，但企劃書 §3.1 的反查驗收項目要保留。
3. **「要產出可公開發佈的安裝包」**：自用可走本機建置（上游 Dev 腳本做 ad-hoc 簽章）；系統是否接受要在 Mac 實測（第 6 節 H13）。公開發佈才需要付費會員、Developer ID 與公證。
4. **「需要 GitHub Fork」**：本機 `git clone` 固定 tag 就能改與建置；Fork 只在要用 GitHub Actions 建置、公開或回饋上游時才需要（涉及 GitHub 帳號，由 Jeff 本人處理）。
5. **「目標平台是 macOS 27 Golden Gate」**：ChiaKey CI 有 `xcode-27` runner 標籤〔已核實〕，但這只是標籤名稱；「Golden Gate」名稱與 Jeff 的 Mac 實際版本**待確認**（`sw_vers`）。

---

## 第 2 步　MECE 議題樹（3 層）

主問題：要讓 Jeff 在現代 Mac 上恢復 KeyKey 式倉頡＋字根反查體驗，最小可行路徑是什麼？

- **A. 技術可行性：現成程式能不能在 Jeff 的 Mac 上跑？**
  - A1 安裝與執行
    - A1a 官方安裝檔是否存在、是否附簽章 → 〔已核實，兩版〕有 pkg、附 Developer ID Installer 憑證（H1、H2）
    - A1b 不關 Gatekeeper 能否安裝、實際載入哪一版 → Mac 上 `pkgutil`、`spctl`、`stapler`；切離切回後查執行檔路徑與版本（H2、H15，待 Mac）
  - A2 自行建置
    - A2a 建置需要什麼 → 〔已核實〕上游以 Xcode 26.5 驗證；`Scripts/dev-install-local.sh` 會下載釘住的詞庫套件（用 `gh`）或用 `--lexicon-v2-from` 本機套件（H5、H15）
    - A2b 在哪台機器建置 → Jeff 的 Mac（`xcodebuild -version`，待確認）；Mac runner 只能證明可編譯（H16）
- **B. 功能落差：現成程式跟 Jeff 要的差多少？**
  - B1 字根反查（P0 核心）
    - B1a macOS 版是否附反查模組 → 〔已核實，兩版〕安裝包內無模組（H3）；Mac 上重現
    - B1b 補上後是否符合企劃書 §3.1 → 程式碼省略英文碼、跳過查無碼的字、未限制只在注音送字後（H3b）
    - B1c 上游是否已知 → 本次 issue 搜尋未找到（H6，附範圍與時間）
  - B2 倉頡手感
    - B2a 字表 → 〔已核實〕`cj-ext.cin` 與原版相同（只代表該檔）
    - B2b 執行期排序（直碼、萬用碼、翻頁、聯想、學習狀態） → Mac 實測；beta.2 起聯想詞改自訂詞優先（H4）
  - B3 個人資料
    - B3a 舊詞庫是否存在、是否需要 → Jeff 確認
    - B3b 搬遷路徑、驗收與回退 → 〔已核實〕官方匯入需舊版能執行並回應（H18）
- **C. 建置、簽章與維運成本**
  - C1 一次性：基線建置＋反查原型（工時待原型後估）；簽章分層（自用本機建置／dry-run 產物／公開發佈，第 6.3 節）
  - C2 持續：上游 12 月幾乎每天發版（H6）；自建版停在固定 tag；macOS 大版本升級後重測
- **D. 替代方案**
  - D1 Rime 鼠鬚管（H10）／D2 OpenVanilla（H11）／D3 小麥注音（H12）／D4 YahooKeyKey-arm64（H9）

**MECE 自查**：A＝能不能跑、B＝差多少、C＝補差距要付多少、D＝不走這條路的對照。A1 與 C1 都談簽章：A1 是「現成檔能不能裝」，C1 是「自己建置或發佈要付出什麼」。

---

## 第 3 步　初始假設與「必須為真」清單

**初始假設（r1）**：ChiaKey 現成版已滿足大部分需求，缺口最多是字根反查與倉頡排序其中一兩項。
**r3 修正**：反查缺口是「macOS 官方 pkg 沒附反查模組，載入器也沒靜態註冊」（兩版靜態證據）。但補上它不等於「改一處」：要接通建置、載入、設定識別碼與 IMK 提示，並補企劃書要求的格式。倉頡字表相同，但執行期排序與版本有關。

| # | 必須為真 | r3 狀態 | 推翻條件 |
|---|---|---|---|
| T1 | 有可安裝的 macOS 版本 | **支持**〔已核實，兩版 pkg 與校驗清單〕 | — |
| T2 | 不關 SIP／Gatekeeper 可安裝官方 pkg | **待 Mac**：兩版都附 Developer ID Installer 憑證；發佈流程非 dry run 時要求公證檢查（`chiakey-wf-release-macos.yml` 第 158–178 行）；實際有效性未驗 | `pkgutil`／`spctl` 拒絕 |
| T3 | 固定 SHA 可在 Jeff 的 Mac 原生 ARM64 建置，Dev 版可註冊、切換、回退 | **待 Mac**：上游有 Dev 腳本與獨立身分〔已核實〕 | 建置失敗、Dev 版無法列入輸入來源、或與官方版衝突 |
| T4 | 反查可在 macOS 接通並符合企劃書 §3.1 | **待原型**：反查 C++ 與設定頁都在（兩版相同），但英文碼、查無資料提示、只在注音送字後提示都要補 | 模組載入後仍無提示，或 IMK 提示搶焦點／吃按鍵 |
| T5 | 倉頡排序可接受 | **部分支持**：字表相同；執行期排序待 Mac，且隨版本變動（#176） | 20 組樣本中首選或順序有 Jeff 不接受的差異 |
| T6 | 自用不需付費會員 | **待 Mac**：上游 Dev 腳本做 ad-hoc 簽章〔已核實〕；系統是否接受未驗證 | 本機 ad-hoc 版在 SIP／Gatekeeper 原設定下無法加入或打字 |
| T7 | 舊詞庫非剛需，或可經官方路徑搬遷並可回退 | **部分支持**：官方匯入需舊版能執行並回應〔已核實 README〕 | 舊版跑不起來且 Jeff 必須保留舊學習 |

**推翻後回跳**：T3 被推翻 → 停損，回 Phase 1 改走 R1'（請上游）或 R0；T4 被推翻 → 回第 3 步，比較 R3 Rime；T5 被推翻 → 先定位是設定／資料層還是候選合併／排序演算法（第 6 節 H4）；T7 被推翻 → 搬遷標待確認，只依既有備份評估。

---

## 第 4 步　排序：先驗證哪幾件事

流程編號（本檔與手機版共用）：① 記錄環境與備份 → ② 裝官方版、驗簽章與載入版本 → ③ 倉頡順序初篩 → ④ 反查缺口重現 → Phase 1 決策 → ⑤ 固定 SHA 的 ARM64 Dev 基線建置與並存驗收 → ⑥ 優先修反查＋企劃書案例驗收 → ⑦ 詞庫搬遷（條件式）→ ⑧ 自用 7 天。

| 分支 | 影響 | 分析難易 | 歸類 |
|---|---|---|---|
| ② 安裝前簽章／公證檢查、安裝後確認載入版本 | 高（前置） | 易 | **先做**，③④ 的前置 |
| ③ 倉頡排序初篩 | 高 | 易（30 分鐘〔估計〕） | **先做** |
| ④ 反查缺口重現 | 高 | 易（10 分鐘〔估計〕） | **先做**（避免白改） |
| ① Mac 環境（`sw_vers`、`uname -m`、`xcodebuild -version`）與舊詞庫唯讀備份 | 高（⑤ 前置） | 易 | 快速收穫 |
| ⑤ ARM64 Dev 基線建置與並存 | 高（⑥ 前置） | 中 | Phase 1 決定改碼後才做 |
| D1 Rime 對照 | 中（退路） | 中 | 只在 ③ 或 ⑥ 失敗時做 |
| 12 個舊模組逐一核對、200 組案例、p95 門檻 | 低 | 難 | **延後**（Jeff 選擇縮小範圍時） |
| 三方源碼語義 diff | 低 | 難（arm64 無原始碼〔已核實〕） | **放掉** |

**停止條件**：②③④ 有結論就停止分析，進 Phase 1；更多比對不會改變「要不要改、以哪版為基線」。

---

## 第 5 步　框架選擇與工作計畫

**框架**：借用「倡議組合」的一句話：*什麼結果讓改碼啟動？什麼結果讓它結束？*——④ 重現反查缺口、③ 倉頡可接受 → 啟動 ⑤；⑤ 基線建置或並存失敗、或 ⑥ 原型在停損時間盒內不過驗收 → 結束改碼，轉 R1'／R0／R3。

| 階段 | 步驟 | 工作 | 對應 | 負責 | 時間 |
|---|---|---|---|---|---|
| **Phase 0 實測基準** | ① | `sw_vers`、`uname -m`、`xcodebuild -version`（記 OS build、架構、工具鏈）；唯讀備份舊 KeyKey 詞庫（不搬遷） | T3、T7 | Jeff | 約 2 小時〔估計，含 ①–④〕 |
| | ② | 下載 Phase 1 前預設的基線版本 pkg（預設 v2.0.1，見決策 2）；安裝前 `shasum -a 256` 對官方清單、`pkgutil --check-signature`、`spctl -a -vv -t install`、`xcrun stapler validate`；任何一項失敗就**停止安裝**並回報。安裝後加入輸入來源，**切離再切回**，用「6.4 安裝後確認」查執行檔位置、版本與輸入來源；仍顯示舊版或未出現 → 登出再登入 → 再核對 | T1、T2 | Jeff | |
| | ③ | 倉頡 20 組初篩：直碼、`X*X` 萬用碼、翻頁、聯想，記錄版本、表格與設定；本次只看乾淨狀態（新安裝），已學習狀態在 ⑧ 補 | T5 | Jeff（AI 協作先產出測試清單） | |
| | ④ | 偏好設定反查選「倉頡」，注音打「明」送出，記錄有無提示；`ls ~/Library/Input\ Methods/ChiaKey.app/Contents/Resources/` 看有無 `Modules` | T4 | Jeff | |
| **Phase 1 決策** | — | 依 ②③④ 結果與第 7 節決策 1–5 選路線；需改碼則 `git clone` 到 Mac，checkout 決策 2 的固定 SHA，不建 GitHub Fork | — | Jeff 拍板 | 30 分鐘〔估計〕 |
| **Phase 2a 基線** | ⑤ | 不改任何程式碼，先用上游 `Scripts/dev-install-local.sh --dry-run` 看步驟，再實際建置 `ChiaKeyDev.app`；確認原生 ARM64（`lipo -archs <執行檔>` 應含 arm64）、詞庫依賴能取得（`gh` 下載或 `--lexicon-v2-from`，見 H15）；驗收 6.5 的並存與回退清單 | T3、T6 | Jeff 的 Mac（AI 協作準備指令） | 待實測，不估 |
| **Phase 2b 反查** | ⑥ | 先寫可重現失敗的手動測試（企劃書案例），再選一種接法（6.2）做最小原型：證明模組有載入（Console／載入紀錄）、反查表與設定識別碼接通、IMK 送字後提示有效；再補英文碼、多碼順序、查無資料提示、只在注音送字後提示；最後跑全部驗收案例 | T4 | AI 協作寫碼＋Jeff 的 Mac 建置實測 | **待原型後重估**；建議設停損時間盒（決策 1） |
| **Phase 3 自用** | ⑦ | （條件式，Jeff 需要舊詞庫時）依 6.6 搬遷驗收與回退 | T7 | Jeff | 待實測 |
| | ⑧ | 自用 7 天：日常帳號（已學習狀態）重跑 ③ 的 20 組；記錄卡住、資料遺失；升級或回退各演練一次 | T5、T6 | Jeff | 7 天 |
| （另案）公開發佈 | — | 只有決策 3 選 C 才做：見 6.3 的發佈順序 | — | Jeff（帳號與付費由 Jeff 本人處理） | — |

---

## 第 6 步　分析與驗證

### 6.1 假設判定表（r3）

| # | 假設／待核實事項 | 判定 | 證據與出處（含版本） | 未確認部分怎麼在 Jeff 的 Mac 實測 |
|---|---|---|---|---|
| H1 | ChiaKey 最新 release 為 v2.1.0-beta.4、正式版為 v2.0.1 | **支持**〔已核實〕 | beta.4：prerelease，2026-12-25T14:12:03Z，tag→edea0bb；v2.0.1：正式版，2026-12-20T10:34:56Z，tag→66cf331。v2.0.1 的 macOS release notes「完整變更」只列 #157（標題描述 Windows 更新驗證）——**這不代表 macOS 二進位沒有其他差異**；beta.1～beta.4 新增全半形、標點樣式、擴充 B 區字、部件組字、選字鍵依鍵盤配置、移除舊簽章模組機制（#191）、Dev 安裝啟動修正（#195）、備份匯入修正等。`sources/chiakey-releases.json`、`chiakey-tags.json`、`chiakey-compare-v2.0.1_v2.1.0-beta.4.json` | — |
| H2 | 官方安裝檔有簽章＋公證 | **憑證已附（兩版，靜態）；有效性與公證待 Mac** | 兩版 pkg 的 SHA-256 皆與官方清單相符；xar 目錄皆含「Developer ID Installer: Yu Wei Chen (94ZM462LXS)」憑證鏈（`chiakey-2.0.1-pkg-inspect.txt`、`chiakey-2.1.0-beta.4-pkg-inspect.txt`）。發佈流程非 dry run 時要求 `spctl` 回報 "Notarized Developer ID"（`chiakey-wf-release-macos.yml` 第 158–178 行，v2.0.1 與 beta.4 同檔）。這只證明流程設計，不證明每次都通過（Actions log 需登入，未看）。 | `pkgutil --check-signature <pkg>`；`spctl -a -vv -t install <pkg>` 應見 "Notarized Developer ID"；`xcrun stapler validate <pkg>` |
| H3 | macOS 版注音送字後會提示倉頡字根 | <span style="color:#c62828">**推翻（兩版靜態證據）**</span>；實際行為待 Mac | 見 0.2：兩版 Payload 都無 `Modules/` 與 `YKReverseLookup.bundle`、都有反查設定頁 nib；Copy Files (Modules) 為空；載入器靜態套件不含反查；CMake 只在 `WIN32` 編入反查。Windows 版反查有測試（`chiakey-Docs-WindowsParity.md` 第 40 行，beta.4 版文件）。 | ④：反查選「倉頡」、注音打「明」送出——預期**無提示**；`ls ~/Library/Input\ Methods/ChiaKey.app/Contents/Resources/Modules` 預期不存在 |
| H3b | 補上模組後即符合企劃書 §3.1 | **否，需補功能**（靜態，兩版相同） | `OVAFReverseLookup.cpp`（兩版逐位元組相同）第 43–126 行：以 `keysForValue` 查碼、轉成字根名稱、呼叫 `showToolTip`，格式「明: 日月」；**未附英文鍵碼**；查不到碼的字直接略過（第 76、114 行的 `continue`），**不顯示無資料**；此函式**沒有限制只在注音送字後**才處理。多碼順序取決於 `keysForValue` 回傳順序，待確認。提示時機、焦點、下一鍵待 IMK 實測。 | ⑥ 驗收：明／好／森、多碼字、罕用字、查無資料、注音↔倉頡切換、焦點、下一鍵 |
| H4 | 倉頡排序與原版一致 | **部分支持；排序風險高於 r2 的判斷** | 兩份樹中 `cj-ext.cin` 的 blob 同為 `5eb006320eece84cf794f27e0f390a47310c894d`——**只代表這個檔相同**。beta.2 release notes 明列「聯想詞會先列出自訂詞彙」（#176），所以聯想順序在 beta.2 之後與原版不同的機率更高；v2.0.1 的 release notes 未列此項。arm64 版 issue #14（萬用碼與聯想順序不同）是另一個專案，只能提供測試案例。 | ③ 初篩＋⑧ 已學習狀態重測：固定版本、表格、設定、詞庫；分別記錄直碼、萬用碼、翻頁、聯想；差異若在設定或資料層先從該層處理；若在候選合併或排序演算法，另立相容工作項目，工時待定位 |
| H5 | ChiaKey CI 如何建置 macOS | **支持**〔已核實〕；實際 Xcode 版本待確認 | `release.yml` 第 246–276 行：主 runner `macos-26`；`xcode-27` 只在 `macos-26` **未回報 acquired** 時接手，「在 runner 上失敗的建置就是最終結果」，編譯失敗不會切換。`release-macos.yml` 第 69–76 行只 `xcode-select` 後印 `xcodebuild -version`，未鎖版本；第 94–104、137–140 行：沒有簽章 secrets 時建 unsigned（ad-hoc）pkg；`release.yml` 第 95–112 行：正式發佈缺 secrets 會中止。CONTRIBUTING 第 7、23 行：2026-06-22 以 Xcode 26.5 驗證。 | Mac 上 `xcodebuild -version`；Actions log 需登入，本報告不處理 |
| H6 | ChiaKey 近期活躍、相關 issue | **支持**〔已核實〕；issue 結論限本次搜尋 | repo 建立 2026-06-23、最後 push 2026-12-25；12 月 1 日之後發了 12 個 macOS 版本。**搜尋範圍**：GitHub search API `repo:chiakich/ChiaKey 反查`（26 筆）、`repo:chiakich/ChiaKey 倉頡`（6 筆），抓取時間 2026-12-27T03:32:45Z／03:32:47Z；**只代表本次搜尋沒找到**「macOS 反查失效」回報，不代表上游不知道。#152「尋找字在哪」仍 open。 | — |
| H7 | ChiaKey 授權允許修改自用 | **支持**〔已核實〕 | BSD-3-Clause（`chiakey-LICENSE`）；README 寫明 Yahoo! 名稱不得未經書面同意用於背書衍生產品。將來若散布，須按各元件與資料條款保留聲明 | — |
| H8 | KeyKey 為 BSD-3-Clause，含反查模組 | **支持**〔已核實〕 | YahooArchive/KeyKey：archived、BSD-3-Clause；1.1.2528 含 `OVAFReverseLookup`，Mac 版反查原本以額外模組安裝檔 `Installer-OSX-ExtraModules/YKReverseLookup.pmproj` 提供 | — |
| H9 | arm64 版只有發佈檔、已知倉頡排序不同、未公證 | **支持**〔已核實〕 | release v0.1.9 發佈於 2026-12-16；存證分支最新提交為 `fb5760e523971c2aafe7fcc10bf22166672cb51c`；**tag 是否指向該 SHA 待確認**。README 寫 ad-hoc 未公證；issue #14 仍 open | — |
| H10 | Rime 鼠鬚管有倉頡＋反查 | **支持，但方向不同** | 鼠鬚管 GPL-3.0、正式版 1.1.2（2026-01-14）、macOS 13.0+；倉頡五代 schema 反查用拼音（`luna_pinyin`），前綴 `` ` ``。這是「送字前打拼音查碼」，**尚未證明**能做到注音送字後提示 | 裝鼠鬚管試 `` ` ``＋拼音；注音反查需自訂 schema，可行性待確認 |
| H11 | OpenVanilla 有倉頡＋注音反查字根 | **倉頡支持；注音由小麥注音提供；反查待確認** | 1.8.7（2026-10-19）；README：內建倉頡等，注音請裝小麥注音。repo 有 `lookup-cj.cin`、`lookup-bpmf.cin`，README 未描述反查 | 裝 OpenVanilla 看偏好設定有無反查選項 |
| H12 | 小麥注音有符合需求的倉頡提示 | **待確認**（r2 的「推翻」撤回） | 3.1.1（2026-09-02）；README 未提倉頡——**README 沒寫不足以推翻**。3.1 release notes：「增加在選字窗內按 `?` 後，從全字庫尋找字形等資訊的功能」（`mcbopomofo-releases.json`），是否含倉頡碼、是否為送字後提示，皆待確認 | 裝小麥注音，選字窗按 `?` 看顯示內容；再判斷是否符合「送字後提示」 |
| H13 | 自用不需付費會員 | **待 Mac 實測**（依據改為上游腳本，Apple 比較表只作旁證） | 主要依據：上游 Dev 腳本以 `codesign --force --deep --sign -`（ad-hoc）簽章後裝入 `~/Library/Input Methods`（`fixed-v2.0.1-dev-install-local.sh` 第 432–441 行）。Apple 比較表的「免費帳號可用 Xcode 做裝置測試」是 Xcode 開發流程，**不是 IMK 安裝的直接依據**。年費 US$99；公證與 Developer ID 需付費會員（`apple-support-compare-memberships.html`） | ⑤ 驗收：SIP、Gatekeeper 維持原設定，Dev 版能加入「系統設定 → 鍵盤 → 文字輸入」、切換、打字 |
| H14 | 下載的未公證輸入法可手動放行 | **不一定**（r2 的「支持」撤回） | Apple 支援頁說明未驗證 App 可在「隱私權與安全性」按「強制打開」（`apple-support-gatekeeper.html`），但那是一般 App 的流程；**下載的未公證輸入法能否個別放行，取決於實際系統判定與管理政策**。本機自建檔是否帶隔離屬性〔背景，待確認〕 | 只在裝 arm64 版、CI 產物或他人建置檔時才會遇到；本方案不依賴它 |
| H15 | 安裝位置、升級與確認載入版本 | **支持**〔已核實上游文件〕；確認步驟待 Mac | ChiaKey README 第 35–36 行：pkg 裝到 `~/Library/Input Methods`，顯示舊版或找不到時登出再登入。CONTRIBUTING 第 67–70 行：Dev 版第一次用 `gh` 下載釘住的詞庫套件並快取，`--lexicon-v2-from` 可改用本機套件（須符合釘住的 manifest 雜湊）；第 76–78 行：之後只需跑 helper、切離切回，舊快取可登出再登入。v2.0.1 的 Dev 腳本**沒有** #195 的安裝後自動啟動，beta.4 才有。`gh` 是否需登入待確認——本報告不處理登入 | 6.4 安裝後確認清單 |
| H16 | 沒有 Jeff 的 Mac 能做到什麼 | **分層** | 可用的 macOS runner 可能建出 pkg（含無簽章 dry-run 產物），但上游實際 runner 配額、備援可用性、簽章與公證條件均待確認；Linux 只能做靜態檢查，核心 C++ 測試能否在 Linux 跑待確認；Xcode／IMK 建置與互動驗收只能在 Mac | 見 6.3 |
| H17 | 測試機為「macOS 27 Golden Gate」 | **未確認** | `xcode-27` 只是 CI runner 標籤；arm64 版寫「相容 macOS 15/26/27」；「Golden Gate」無公開出處 | `sw_vers`（記 ProductVersion 與 BuildVersion） |
| H18 | 舊 KeyKey 詞庫可合法匯出搬遷 | **部分支持**〔已核實〕；搬遷驗收待做 | ChiaKey README 第 46–52 行：偏好設定「詞彙管理」→「匯入 Yahoo! 奇摩輸入法資料…」，由舊版自己匯出（不破解加密）；舊版必須能執行並回應，M 系列需 Rosetta 2（Rosetta 2 只是前提，不保證能跑）；匯入不覆蓋現有自訂訊息或表格，重複自訂詞略過。beta.4 才修正「不完整備份清掉學習資料」「資料庫忙碌時誤報成功」等問題；v2.0.1 未列 | 6.6 搬遷驗收與回退 |
| H19 | 不改主程式，只把自建反查模組放進使用者 `Modules` 資料夾就能用 | **未確認** | 兩版載入器都掃使用者 `Modules` 路徑（v2.0.1 第 565–566 行、beta.4 第 547–548 行）。正式版以 `codesign --options runtime` 簽章（`fixed-v2.0.1-build-release-package.sh` 第 400–405 行），發佈腳本只替 PhraseEditor 加 entitlements；Hardened Runtime 的程式庫驗證會不會擋下其他簽章的 bundle〔背景，待確認〕 | ⑥ 可順手試：`codesign -d --entitlements - <ChiaKey.app>` 看權利設定；放入模組後看 Console 載入紀錄 |

### 6.2 反查兩種接法：各要補什麼（回應工程審查第 2 項）

| 接法 | 要做的事（依固定 SHA 的原始碼） | 待確認 |
|---|---|---|
| (a) 靜態註冊 | 把 `OVAFReverseLookup.cpp`、`OVAFReverseLookupPackage.cpp` 及標頭加進 macOS IMK target；補上 CMake 在 Windows 用的編譯定義（例 `OVAFREVERSELOOKUP_IDENTIFIER_PREFIX="ReverseLookup"`，`fixed-v2.0.1-CMakeLists.txt` 第 126–130 行）；在載入器 `OVL_ADD_TIMED_STATIC_PACKAGE` 註冊並初始化；確認產生的模組識別碼與設定頁三個識別碼（`TakaoReverseLookup.m` 第 33–36 行）一致 | 相依的其他 C++ 來源與資料表初始化 |
| (b) 載入 bundle | 把已有的 `YKReverseLookup` target 產物加進主程式「Copy Files (Modules)」（`dstSubfolderSpec = 7`、`dstPath = Modules`，v2.0.1 第 794–803 行） | **載入器實際搜尋哪些路徑**：程式只明確加入使用者 `Modules`；其他路徑來自呼叫端傳入的 `loadPaths`（v2.0.1 第 511–528 行）與 `OVLOADER_SUPPRESS_LOADPATHS` 編譯定義——空的 Copy Files 階段不足以保證複製後就會被載入；以 Console 載入紀錄驗收 |

兩種接法都還要補：英文鍵碼、查無資料提示、只在注音送字後提示（可設定、可關閉）。**所以 r2 的「只改一處」撤回，改為「優先修反查」**。

### 6.3 建置與簽章門檻分層（回應工程審查第 4、5 項）

| 層級 | 能證明什麼 | 需要什麼 | 需付費會員？ | 驗收 |
|---|---|---|---|---|
| L0 Linux（本環境） | 靜態檢查、讀碼、檔案比對 | — | 否 | 已做；核心 C++ 測試能否在 Linux 跑待確認 |
| L1 Mac runner 可建置 | 固定 SHA 能編譯 | 可用的 macOS runner（要跑 workflow 需 Fork 或上游權限，涉及 GitHub 帳號，Jeff 本人處理）；上游 runner 配額與備援可用性待確認 | 否 | 建置成功紀錄；**不等於可安裝** |
| L2 無簽章的 dry-run 產物 | 打包流程可跑 | 上游 workflow 在沒有簽章 secrets 時建 unsigned（ad-hoc）pkg（`release-macos.yml` 第 94–104、137–140 行） | 否 | 只作建置證據；下載到 Jeff 的 Mac 會遇到 H14 的不確定 |
| L3 Jeff 的 Mac 本機自建自用 | 本方案主路線 | Xcode、固定 SHA、上游 `dev-install-local.sh`（ad-hoc 簽章、Dev 身分） | 否〔待 Mac 實測〕 | SIP、Gatekeeper 原設定下可加入、切換、打字（H13） |
| L4 供一般使用者安裝的正式 pkg | 公開發佈 | 順序（`fixed-v2.0.1-build-release-package.sh`）：① 巢狀 App 由內而外以 Developer ID Application 簽章（第 409–437 行）② 主程式 `--options runtime --timestamp` 簽章（第 404–405 行）③ `codesign --verify --deep --strict`（第 440 行）④ `productbuild --sign` Developer ID Installer（第 504–517 行）⑤ `notarytool submit --wait`（第 521–523 行）⑥ `stapler staple`（第 526 行）⑦ 發佈閘門 `pkgutil`／`spctl` 驗證（`release-macos.yml` 第 158–178 行） | 是（US$99／年） | `spctl` 回報 "Notarized Developer ID" |
| L5 Jeff 的互動驗收 | 手感、反查、焦點、7 天 | 只能在 Jeff 的 Mac | — | 成功標準 ①②③ |

macOS 27 相容性與「Golden Gate」名稱維持待確認；以 `sw_vers`、`uname -m`、`xcodebuild -version` 記錄實機 OS build、架構與工具鏈。

### 6.4 安裝後確認載入版本（回應工程審查第 6 項；② ⑤ ⑧ 共用）

1. 系統設定 → 鍵盤 → 文字輸入：確認列出的輸入來源名稱（官方版「千秋輸入法」；Dev 版名稱以腳本設定的顯示名稱為準）。
2. 切到別的輸入法再切回 ChiaKey，打一個字讓程序啟動。
3. 查執行檔位置：`ps -axo pid,command | grep -i '[C]hiaKey'`，確認路徑是 `ChiaKey.app` 還是 `ChiaKeyDev.app`。
4. 查版本：`/usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' -c 'Print :CFBundleVersion' ~/Library/Input\ Methods/<App>.app/Contents/Info.plist`。
5. 仍顯示舊版或沒出現 → 登出再登入 → 重做 1–4。
6. 驗收情境：首次安裝、同身分升級、Dev 版並存、回退到前一版，各做一次。

### 6.5 Dev 版並存驗收（回應工程審查第 3 項）

**已核實（兩版 Dev 腳本相同設計）**：`dev-install-local.sh` 把 App 改名為 `ChiaKeyDev.app`，bundle ID 設為 `com.chiakey.inputmethod.ChiaKeyDev`、IMK 連線名稱設為 `ChiaKeyDev_1_Connection`、輸入模式 `TISInputSourceID` 改成 `…ChiaKeyDev.Hant`，巢狀輔助程式也改 bundle ID（v2.0.1 第 25–27、136–185 行）；腳本說明寫明「用自己的 bundle id 與連線名稱，可與正式版並存，不會產生重複的輸入來源」（第 54–55 行）。官方版為 `com.chiakey.inputmethod.ChiaKey`、連線名稱 `com.chiakey.inputmethod.ChiaKey_Connection`（`fixed-v2.0.1-Takao-Info.plist`）。r2 說「上游腳本裝的是 `ChiaKey.app`、會覆蓋官方版」是誤讀 CONTRIBUTING 第 65 行概述，**撤回**。

**仍待確認**（Mac 上逐項驗收）：

| 項目 | 風險 | 怎麼查 |
|---|---|---|
| 使用者資料夾 | 載入器的使用者資料路徑以 loader 名稱決定（v2.0.1 第 527–529 行），Dev 與官方版是否共用 `~/Library/Application Support/ChiaKey` 待確認——若共用，兩版會讀寫同一份詞庫與學習資料 | 兩版並存時看 `~/Library/Application Support/` 下的資料夾；先備份 |
| 偏好設定 | 主程式偏好網域是否分開待確認（腳本只說明巢狀輔助程式改 ID 後不共用 NSUserDefaults） | `defaults domains | tr ',' '\n' | grep -i chiakey` |
| 更新 | 官方自動更新只針對官方身分或也會動 Dev 版，待確認 | 並存期間觀察；必要時在 Dev 版關閉更新 |
| 移除 | 上游 `uninstall.sh` 只移除 `ChiaKey.app` 與舊名稱 App，**不動 Dev 版快取**；加 `--purge` 才刪 `~/Library/Application Support/ChiaKey`（第 4–20、125–150 行） | 移除前先備份資料夾；Dev 版需手動移除 `~/Library/Input Methods/ChiaKeyDev.app` |
| 驗收 | 兩版同時列出、可切換；升級與移除後資料正確 | 6.4 步驟＋比對備份 |

### 6.6 詞庫搬遷驗收與回退（回應工程審查第 8 項；⑦，條件式）

1. **先保全**：把舊 KeyKey 資料（路徑待 Jeff 的 Mac 確認）與 ChiaKey 現有 `~/Library/Application Support/ChiaKey` 各做唯讀備份。
2. **舊程式要能執行並回應**：Rosetta 2 只是前提；按匯入沒回應時，依 README 先切到舊輸入法打一個字喚醒。舊程式無法執行或回應 → 標「搬遷待確認」，只依備份或既有合法匯出檔評估。
3. **隔離試匯**：先在另一個 macOS 測試使用者帳號匯入（不碰日常帳號的資料）。
4. **驗收項目**：自訂詞、學習記錄、自訂訊息、`.cin` 表格各抽樣；重複自訂詞是否正確略過；故意中斷一次，確認失敗時不破壞既有資料。
5. **版本差異**：beta.4 才修正「不完整備份清掉學習資料」「資料庫忙碌時誤報成功」；若以 v2.0.1 搬遷，更要先備份並在測試帳號驗證。
6. **回退**：匯入失敗或結果不對 → 結束 ChiaKey 程序，用第 1 步備份覆蓋回 `~/Library/Application Support/ChiaKey`，再用 6.4 確認。

### 6.7 企劃書 v0.1 健檢

**寫得好（保留）**
1. 「保留原版手感優先於新增功能」與明確的「第一版不做」清單（§1.2）。
2. 誠實區分「原始碼存在」與「實際可用」（§3.1）——兩版 pkg 都證實這個警覺是對的。
3. 字根反查驗收具體（§3.1）：根名＋英文碼、多碼順序、查無資料、焦點、下一鍵——r3 全數納入 ⑥ 驗收。
4. 獨立 bundle ID、舊資料唯讀備份、不繞過加密、不外傳輸入內容（§4）。上游 Dev 腳本已提供獨立身分。
5. 固定 SHA、不追 main、Beta 須過基準（§2）——r2 自己就因從 `main` 抓碼而混淆版本，這條紀律很重要。
6. 企劃書寫的 ChiaKey 版本與 SHA（v2.1.0-beta.4 → edea0bb，2026-12-25）**經核實正確**；arm64 的 v0.1.9 發佈日與分支 SHA 各自可核對，tag 對應待確認。

**可縮小或延後（需 Jeff 拍板，決策 5）**
1. M1 原版功能考古與 12 個模組核對：缺口已定位，可延後。
2. F08（自訂 CIN 表格）、F12（自動更新與安全發佈）：ChiaKey 有 `.cin` 匯入與自動更新〔已核實 README〕，但**不等於已滿足 P0**——相容表、升級保留、安全驗證與回退都未驗收。若 Jeff 核准自用範圍，可延期，狀態保留「未驗收」。
3. 200 組倉頡案例、p95 門檻、多應用程式矩陣：自用可先用 20 組＋7 天試用。
4. Repo 治理文件（AGENTS.md、四份 Docs）：本機修改不需要。
5. M6 公證發佈：自用不需要。

**漏掉的關鍵瓶頸**
1. <span style="color:#c62828">**建置與測試在哪台機器？**</span>每次編譯、簽章、安裝、登出都要 Jeff 的 Mac；Xcode 是否已裝未確認。
2. **版本基線**：正式版與預覽版差 164 個 commit，反查以外的行為（聯想順序、匯入修正、Dev 安裝）都不同；企劃書只列 beta.4。
3. **補反查不只是打包**：要接通建置、載入、設定識別碼與 IMK 提示，還要補英文碼與查無資料提示。
4. **Dev 建置的外部依賴**：詞庫套件用 `gh` 下載（是否需登入待確認），否則需本機套件。
5. **上游更新節奏快**：自建版停在固定 tag，之後要自己決定何時跟上；回饋上游屬對外動作，需 Jeff 決定。

---

## 第 7 步　綜合與結論先行（SCQA＋金字塔）

**S 情境**：Jeff 長年用 KeyKey 的倉頡＋注音，現在用 Apple Silicon Mac。已有三個上游：原版原始碼（已封存）、只有發佈檔的 arm64 移植、持續開發中的 ChiaKey（正式版 v2.0.1、預覽版 v2.1.0-beta.4）。企劃書 v0.1 建議 Fork ChiaKey，走 M0–M6、約 2–3 週。

**C 衝突**：ChiaKey 兩個版本的 macOS 官方 pkg 都**沒附字根反查模組**——Jeff 最在乎的功能在現成版缺件；但反查程式碼與設定頁都在，上游還有可與正式版並存的 Dev 安裝腳本。企劃書的全量 M0–M6 大於實際缺口，但「補反查」也不是一處小改。

**Q 疑問**：最小要做什麼、按什麼順序，才能讓 Jeff 恢復倉頡＋字根反查，又不白做工？

**A 答案**：**先在 Jeff 的 Mac 驗證官方版（①–④）；決定改碼後，以固定 SHA 做原生 ARM64 的 Dev 基線建置並驗證並存與回退（⑤）；通過後優先修反查，用企劃書 §3.1 案例驗收（⑥）；自用走本機建置、ad-hoc 簽章，不建 GitHub Fork、不付 Apple 年費。反查工時待原型後重估。**

### 4 個核心理由（依決策順序：缺什麼 → 其他夠不夠 → 怎麼補 → 退路）

1. **缺口已定位，兩版都一樣：macOS 官方 pkg 沒附反查模組。** v2.0.1 與 beta.4 的安裝包都有反查設定頁、沒有反查模組；載入器也沒靜態註冊，Windows 版則有（H3、0.2）。程式碼都在，但要接通並補格式，所以先建基線再修（6.2）。
2. **倉頡字表相同，但排序要實測。** `cj-ext.cin` 與原版相同只代表這個檔；beta.2 起聯想詞改自訂詞優先，萬用碼、翻頁、學習狀態都要測（H4）。
3. **自用有路、不必付費，但要在 Mac 證明。** 上游 Dev 腳本會建置、ad-hoc 簽章、以獨立身分安裝，設計上可與官方版並存（H13、6.5）；系統是否接受、資料是否共用，⑤ 驗收。
4. **退路都還不能取代。** Rime 的倉頡反查是打拼音查碼（H10）；OpenVanilla 的反查與小麥注音的 `?` 查字是否符合需求都待確認（H11、H12）；arm64 版無原始碼、未公證、倉頡順序有未解 issue（H9）。

### 路線比較表（r3）

| 路線 | 做法 | 工程量 | 簽章 | 主要風險 | 何時選 |
|---|---|---|---|---|---|
| R0 直接用 ChiaKey 官方版 | 裝 v2.0.1（或 beta.4） | Phase 0 約 2 小時〔估計〕 | 兩版附 Developer ID Installer 憑證（靜態）；有效性與公證待 Mac | **沒有字根反查**（兩版，H3） | Jeff 願意暫時不用反查，或 ④ 意外有提示 |
| **R1 本機基線＋優先修反查（推薦）** | 固定 SHA（決策 2）→ ⑤ Dev 基線建置與並存 → ⑥ 反查原型與驗收 | **待基線與原型後重估**；建議設停損時間盒 | 本機 ad-hoc 自用，免費（待 Mac 驗收，H13） | 基線建置或並存失敗；IMK 提示搶焦點／吃按鍵；Dev 與官方版可能共用資料夾；自建版停在固定版本 | ②③④ 完成，反查缺口重現、倉頡可接受 |
| R1' 請上游在 macOS 啟用 | 到 ChiaKey 開 issue 或送修改 | Jeff 端幾乎為 0 | 官方簽章＋公證 | 時程不在 Jeff 手上；屬對外動作 | 不急、願意等；或 ⑤ 失敗時；可與 R1 並行 |
| R2 企劃書全量（M0–M6） | Fork、功能考古、全 P0、公證發佈 | 10.5–24 工作天＋M6（企劃書各階段加總）〔企劃書〕 | Developer ID＋公證，US$99／年 | 範圍大；仍需同樣的基線與反查工作 | 確定要公開發佈給他人，或 Jeff 堅持完整 P0 |
| R3 改用 Rime 鼠鬚管 | 倉頡五代＋拼音反查（注音需自訂） | 半天到 1 天設定〔估計〕 | 官方發佈檔，簽章狀態待確認 | 手感不同；尚未證明能做到注音送字後提示 | ③ 不可接受且無法在設定層解決，或 ⑥ 失敗 |
| R4 YahooKeyKey-arm64 | 直接安裝 | 半天〔估計〕 | ad-hoc、未公證〔已核實〕；能否放行不一定（H14） | 無原始碼、倉頡順序 issue 未解 | 不建議，只作行為對照 |

### 決策路徑（對應手機版 SVG 總覽圖，編號相同）

① 記錄環境與備份 → ② 裝官方版、驗簽章與載入版本（失敗 → 停止安裝、回報）→ ③ 倉頡順序初篩（不可接受 → 先定位層級；演算法問題 → 另立項目或比較 R3）→ ④ 反查缺口重現（意外有提示 → R0，再驗格式）→ **Phase 1 決策** → ⑤ Dev 基線建置與並存（失敗 → 停損，R1'／R0）→ ⑥ 優先修反查＋驗收（停損時間盒內不過 → 回 Phase 1，比較 R3）→ ⑦ 詞庫搬遷（條件式）→ ⑧ 自用 7 天；要公開發佈才付年費＋公證（另案）。

### 需要 Jeff 拍板的決策

**決策 1：字根反查要怎麼補？**
- A. 本機優先修反查：先做 ⑤ 基線，再做 ⑥ 原型；設停損時間盒（建議原型 2 個工作天〔估計〕，超過就停下來重估）（**推薦**）
- B. 先不改碼，到 ChiaKey 開 issue 請上游在 macOS 啟用，等官方版（對外發文需 Jeff 本人同意）
- C. A＋B 並行：先自用，再把修改回饋上游（對外動作需 Jeff 本人同意）
- D. 暫不需要反查，直接用官方版（R0）

**決策 2：以哪個版本為基線？**
- A. v2.0.1 正式版：非預覽版、r3 已補齊靜態證據；缺 beta.4 的匯入修正與 Dev 安裝自動啟動，搬遷時要多一層保護（**推薦**，符合企劃書「Beta 須過基準」）
- B. v2.1.0-beta.4 預覽版：含匯入修正、Dev 安裝啟動修正；但為預覽版，聯想詞改自訂詞優先（#176）
- C. 先用 beta.4 重現 r2 既有證據，再切到下一個正式版（時程看上游）

**決策 3：交付對象是誰？**
- A. 只給 Jeff 自用：本機建置、ad-hoc 簽章、不付 Apple 年費（**推薦**）
- B. 先自用，穩定 1 個月後再評估公開發佈
- C. 一開始就公開發佈：加入 Developer Program（US$99／年）＋Developer ID＋公證（照 6.3 的 L4 順序）

**決策 4：自建版怎麼和官方版共處？**
- A. 沿用上游 Dev 身分（`ChiaKeyDev`）與官方版並存，⑤ 驗收資料夾、偏好、更新、移除（**推薦**，改動最少且符合企劃書 §4）
- B. 自訂另一組 bundle ID 與名稱（例如 KeyKey Modern）：要改 App、輔助程式、IMK 連線名稱、輸入模式識別碼等多處，驗收項目同 A
- C. 移除官方版，只留自建版（先用 6.5 備份資料）

**決策 5：企劃書 P0 範圍要不要縮小？**
- A. 縮小為自用 P0：反查（§3.1 全部驗收項）＋倉頡排序＋7 天穩定；F07 詞庫搬遷改條件式；F08、F12 延期並保留「未驗收」狀態（**推薦**）
- B. 縮小同 A，但詞庫搬遷列為必做
- C. 維持原企劃完整 P0 與 M0–M6（走 R2）

### 30 秒版本
「查過公開資料了：千秋輸入法（ChiaKey）的 Mac 正式版和預覽版安裝檔，都沒有附『打完注音提示倉頡字根』的模組；倉頡字表跟原版一樣，但候選順序要實測。建議先在你的 Mac 花約兩小時裝官方版確認，再用上游的開發版腳本在你的 Mac 上建一份可與官方版並存的版本，確認能跑之後才開始補反查。工時要等試做完才估。不用 Fork、不用付蘋果年費。需要你決定：怎麼補反查、用哪個版本、只自用還是要公開、自建版怎麼和官方版共處、企劃書範圍要不要縮小。」

---

## 8. 待確認清單（含 Mac 實測方法）

| # | 項目 | 步驟 | 怎麼確認 |
|---|---|---|---|
| 1 | Jeff 的 Mac 型號、OS build、架構、Xcode | ① | `sw_vers`、`uname -m`、`xcodebuild -version`（上游驗證版本 Xcode 26.5） |
| 2 | 官方 pkg 簽章有效性、公證與釘選（所選版本） | ② | `pkgutil --check-signature`、`spctl -a -vv -t install`（預期 "Notarized Developer ID"）、`xcrun stapler validate` |
| 3 | 安裝後實際載入哪一版 | ②⑤⑧ | 6.4 |
| 4 | 倉頡執行期排序（乾淨／已學習；直碼、萬用碼、翻頁、聯想） | ③⑧ | 20 組樣本，固定版本、表格、設定、詞庫 |
| 5 | 官方版反查確實無提示 | ④ | 反查選「倉頡」→ 注音打「明」送出；`ls ~/Library/Input\ Methods/ChiaKey.app/Contents/Resources/Modules` |
| 6 | 固定 SHA 原生 ARM64 建置、詞庫依賴 | ⑤ | `dev-install-local.sh --dry-run` → 實際建置；`lipo -archs`；`gh` 或 `--lexicon-v2-from` |
| 7 | 本機 ad-hoc 版在 SIP／Gatekeeper 原設定下可用 | ⑤ | 加入輸入來源、切換、打字 |
| 8 | Dev 與官方版並存（資料夾、偏好、更新、移除） | ⑤ | 6.5 |
| 9 | bundle 接法的實際搜尋路徑 | ⑥ | 查呼叫端 `loadPaths`；Console 載入紀錄 |
| 10 | 反查是否符合 §3.1（英文碼、多碼、查無資料、焦點、下一鍵、只在注音送字後） | ⑥ | 企劃書案例逐項 |
| 11 | 使用者 `Modules` 放自建模組是否可行（H19） | ⑥ | `codesign -d --entitlements -`、Console |
| 12 | 舊詞庫是否存在、舊版能否執行並回應、搬遷結果 | ⑦ | 6.6 |
| 13 | CI 實際 Xcode 版本、runner 配額、公證是否每次通過 | — | GitHub Actions log（需登入，本報告不處理） |
| 14 | arm64 v0.1.9 的 tag 是否指向 `fb5760e…` | — | `git ls-remote --tags https://github.com/ABuJiuHaoBB/YahooKeyKey-arm64` |
| 15 | 小麥注音 `?` 查字是否含倉頡碼、是否為送字後提示 | — | 裝小麥注音實測 |
| 16 | OpenVanilla 的 `lookup-*.cin` 是否對應可用反查功能 | — | 裝 OpenVanilla 看偏好設定 |
| 17 | Rime 注音反查自訂可行性（僅 R3 時） | — | 試 `` ` ``＋拼音；再評估自訂 schema |

## 9. 來源連結清單（狀態：已開啟並存證，詳見 `sources/README.md`）

| 來源 | 連結 | 用途 | 證據檔 |
|---|---|---|---|
| ChiaKey repo／Releases／compare | https://github.com/chiakich/ChiaKey 、https://github.com/chiakich/ChiaKey/releases 、https://github.com/chiakich/ChiaKey/compare/v2.0.1...v2.1.0-beta.4 | H1、H6、H7 | `chiakey-repo.json`、`chiakey-releases.json`、`chiakey-tags.json`、`chiakey-compare-v2.0.1_v2.1.0-beta.4.json` |
| ChiaKey 官方 pkg v2.0.1 | https://github.com/chiakich/ChiaKey/releases/download/v2.0.1/ChiaKey-2.0.1.pkg | H2、H3 | `chiakey-2.0.1-pkg-*`、`chiakey-v2.0.1-SHA256SUMS.txt` |
| ChiaKey 官方 pkg v2.1.0-beta.4 | https://github.com/chiakich/ChiaKey/releases/download/v2.1.0-beta.4/ChiaKey-2.1.0-beta.4.pkg | H2、H3 | `chiakey-2.1.0-beta.4-pkg-*`、`chiakey-v2.1.0-beta.4-SHA256SUMS.txt` |
| ChiaKey 固定 SHA 原始碼（v2.0.1） | https://github.com/chiakich/ChiaKey/tree/66cf331630d8cc9b8711e40e8840047aeac95623 | 0.2、H3b、H13、H19、6.2–6.5 | `fixed-v2.0.1-*` |
| ChiaKey 固定 SHA 原始碼（beta.4；與 r2 從 main 抓的檔相同） | https://github.com/chiakich/ChiaKey/tree/edea0bbed0d14b897ebb5b2a5123e1eec5687756 | 0.2 | `fixed-beta4-*`、`chiakey-project.pbxproj`、`chiakey-OpenVanillaLoader.mm`、`chiakey-OVAFReverseLookup.cpp`、`chiakey-TakaoReverseLookup.m`、`chiakey-core-CMakeLists.txt` |
| ChiaKey workflows | https://github.com/chiakich/ChiaKey/tree/main/.github/workflows | H2、H5、6.3 | `chiakey-wf-release*.yml`、`fixed-*-release-macos.yml` |
| ChiaKey 文件 | README、CONTRIBUTING、Docs/WindowsParity.md | H5、H15、H18 | `chiakey-README.MD`、`chiakey-CONTRIBUTING.md`、`fixed-*-CONTRIBUTING.md`、`chiakey-Docs-*.md` |
| ChiaKey Issues／PR | https://github.com/chiakich/ChiaKey/issues 、PR #178、#191 | H6、H19 | `chiakey-issues.json`、`chiakey-search-*.json`、`chiakey-pr-*.json`、`chiakey-issue-152*.json` |
| YahooArchive/KeyKey | https://github.com/YahooArchive/KeyKey | H4、H8 | `keykey-repo.json`、`keykey-tree.json`、`keykey-LICENSE.txt` |
| YahooKeyKey-arm64 | https://github.com/ABuJiuHaoBB/YahooKeyKey-arm64 | H9 | `arm64-*.json`、`arm64-README.md` |
| Rime 鼠鬚管／倉頡 schema | https://github.com/rime/squirrel 、https://github.com/rime/rime-cangjie | H10 | `squirrel-*`、`rime-cangjie*` |
| OpenVanilla | https://github.com/openvanilla/openvanilla | H11 | `openvanilla-*` |
| 小麥注音 | https://github.com/openvanilla/McBopomofo | H12 | `mcbopomofo-*` |
| Apple Developer Program／會員比較 | https://developer.apple.com/programs/ 、https://developer.apple.com/support/compare-memberships/ | H13 | `apple-programs*.html`、`apple-support-compare-memberships.html` |
| Apple 公證文件 | https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution | H13、H14 | `apple-notarizing.json` |
| Apple InputMethodKit | https://developer.apple.com/documentation/inputmethodkit | 背景 | `apple-inputmethodkit.json` |
| Apple 支援：安全打開 App | https://support.apple.com/zh-tw/102445 | H14 | `apple-support-gatekeeper.html` |
