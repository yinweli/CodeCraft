# Changelog

## Unreleased

- 新增原則：不從假設情境推演第二層、第三層需求；不影響目前決策或實作的問題不主動展開。
- 新增註解引用文件的規則：寫檔名與標題文字，不寫章節編號、批次或任務編號，也不引用工作完成後會刪除的文件。
- bool 判斷規則擴及 Dart、TypeScript，並補上例外：非單純 bool 的值可用 `== true`；build constraint、non-null assertion、反轉賦值可用 `!`。
- `itor` 擴及 Python comprehension、generator expression 與 lambda；數字索引用 `i`、`j`、`k`，計數器用 `<thing>Count`，測試表用單數 `testcase`。
- Go 檔名保留 `_test`、`_<GOOS>`、`_<GOARCH>` 後綴。
- 超過 800 行的檔案，新的獨立功能改放新檔。
- 修 Bug 先寫會失敗的重現測試。
- 驗證優先使用專案的任務入口、執行變更涉及的每個模組的檢查，並對修改的檔案執行格式化工具；分析模式不執行會改檔的 lint 或格式化任務。

## v0.2.0 — 2026-11-13

- 將 `references/go.md`、`references/csharp.md` 併回 `SKILL.md`，避免多一次讀檔與漏讀規則。
- 為單數命名、`itor`、bool 判斷、closing comment、Go 具名回傳值補上範例與判斷標準。
- closing comment 改為所有控制流程區塊一律加上（函式、方法、型別、closure 結尾除外）。
- 明確定義規範只套用於本次撰寫或修改的程式行。
- 專案 linter 與個人規範衝突時，以 linter 為準並在回報中說明。
- 精簡與 Claude Code／Codex 內建行為重複的原則與流程說明。
- README 移除 ZIP 安裝說明，新增回覆語言設定建議。

## v0.1.0 — 2026-11-13

- 建立通用程式實作與驗證 Skill：`code-craft`。
- 收錄最小修改、KISS／YAGNI、命名、註解與相關驗證原則。
- 將 Go、C# 的個人編碼規範拆成按需讀取的參考文件。
- 加入工作樹保護、暫存產物管理與 Git 操作授權界線。
- 提供繁體中文 README 與安裝說明。
