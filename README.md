# 硯心 Inkcore

硯心 Inkcore 是面向 macOS Apple Silicon／未來移除 Rosetta 的 macOS 版本（macOS 27 的正式名稱尚未確認）的現代化倉頡／注音輸入法專案，目標是延續 Yahoo! KeyKey（奇摩輸入法）的經典輸入手感，以及「注音打完反查倉頡字根」等核心體驗。

> 本專案為開源輸入法的延續與相容性改造，非 Yahoo 官方產品，與 Yahoo 無任何官方關係。

## 目前階段

- 已完成：專案企劃與技術可行性評估。
- 下一步：進入 macOS 實機驗證與基準版建置。

本倉庫目前只有文件，尚未提供程式碼、安裝檔或正式版本。

## 文件索引

| 文件 | 說明 |
|---|---|
| [docs/spec-v0.1.md](docs/spec-v0.1.md) | 專案企劃書 v0.1：目標、上游選型、功能基準與優先順序、技術方案、里程碑、測試與驗收 |
| [docs/eval-report.md](docs/eval-report.md) | 技術可行性與路線評估報告：證據範圍、假設判定、建置與簽章門檻、路線比較與待決事項 |
| [docs/codex-review.md](docs/codex-review.md) | 工程審查紀要：對評估報告的複審結論與需修訂項目 |

文件中提到的 `sources/`、`revision-log.md`、手機版 HTML 等為評估過程的工作檔，未收錄於本倉庫。

## 參考上游專案

- [YahooArchive/KeyKey](https://github.com/YahooArchive/KeyKey)：Yahoo! KeyKey 原版原始碼（BSD-3-Clause），作為原版功能與行為的比較基準。
- [chiakich/ChiaKey](https://github.com/chiakich/ChiaKey)（BSD-3-Clause）：含現代化 IMK、C++ 核心與 Xcode 專案的開源輸入法，評估中建議的改造基底。

衍生使用須保留上游適用的著作權與授權聲明；Yahoo! 名稱不得未經書面同意用於背書衍生產品。
