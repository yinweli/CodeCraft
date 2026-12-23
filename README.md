# CodeCraft

**CodeCraft** 是面向 Claude Code 與 Codex 的通用「程式實作與驗證」Skill，以**最小變更、遵循既有設計、實際驗證**為原則，適用於功能開發、Bug 修正與使用者明確要求的重構。

## 核心能力

- 遵循 KISS、YAGNI，不為假設中的未來需求過度設計，也不從假設情境推演第二層、第三層需求。
- 優先沿用現有程式架構、API、套件與術語，不順便重構無關程式。
- 收錄個人編碼偏好（單數命名、`itor`、bool 判斷寫法、Go 檔名與回傳值等），並附範例與例外。
- 註解引用文件時寫檔名與標題文字，不寫章節編號與批次編號，避免文件改版後引用失效。
- 修 Bug 先寫會失敗的重現測試；執行格式化工具，以及本次變更涉及的各模組的測試、lint、build，明確回報真正執行的檢查結果。
- 保護既有工作樹與其他任務的暫存資料；未授權不進行 Git 歷史或遠端變更。

## Repository 結構

```text
CodeCraft/
├── README.md
├── CHANGELOG.md
└── skills/
    └── code-craft/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

所有規則集中在單一 `SKILL.md`（約 1,700 tokens）。語言規則目前篇幅很小，拆成獨立檔案省下的 Token 有限，反而多一次讀檔，也可能被模型漏讀；日後某語言規則明顯變長時，再拆到 `references/`。`agents/openai.yaml` 提供 Codex 介面使用的顯示名稱、簡短說明與預設提示。

## 安裝

將 `skills/code-craft/` **整個資料夾**複製到所使用工具的 Skill 目錄：

| 工具 | 個人 Skill 目錄 | 專案 Skill 目錄 |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |

安裝完成後，目錄應是 `~/.claude/skills/code-craft/SKILL.md` 或 `~/.agents/skills/code-craft/SKILL.md`。路徑與載入方式請以使用中的工具版本為準。

### 回覆語言建議

Skill 只有在觸發後才會生效，因此「以繁體中文回覆」在未觸發 Skill 的對話中不會套用。若希望每次對話都使用繁體中文，建議另外寫進 `~/.claude/CLAUDE.md`（Claude Code）或 `AGENTS.md`（Codex）。

## 使用範例

- 「依現有設計實作 Go 的登入功能，完成後執行相關測試。」
- 「修正這個 C# 錯誤，僅修改必要程式，回報驗證結果。」
- 「在不變更既有 API 的前提下重構這段程式。」

## 與其他 Skill 的分工

- **GameCraft：** 提供遊戲設計原則，用來提出與審查玩法、系統設計。
- **SpecKeeper：** 建立與維護設計規格，管理定案狀態、權威來源與待決事項。
- **DocCraft：** 撰寫與改寫給人或 AI 代理讀的文件。
- **CodeCraft：** 依確認的規格實作程式，並執行相關驗證。
- **GameVerify：** 以情境試算與對照測試驗證遊戲規則與實作，回報反例與規則缺口。
- **RepoFlow：** 負責 Git 工作樹、Commit、分支、PR 與合併程序。

每個 Skill 都可以獨立安裝，不強制依賴其他 Skill。專案有更明確的規範時，以專案規範為準。

## 維護

- 版本紀錄見 [CHANGELOG.md](CHANGELOG.md)；尚未經 Claude Code 或 Codex 實際功能測試。
- 每個 PR 直接在 CHANGELOG 寫入新版號，不使用 Unreleased。
- 發布新版本前，建議測試：單數命名與 `itor` 是否確實套用、lint 衝突處理、最小修改、驗證失敗處理、分析模式不改檔、Git 操作授權。
- 未預先加入 `LICENSE`；公開授權方式由 Repository 擁有人決定。
