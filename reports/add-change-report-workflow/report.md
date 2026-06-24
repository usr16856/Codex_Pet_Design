# codex/add-change-report-workflow 變更報告

## 摘要

- 新增 repository-level agent 指引，明確定義 Codex pet design repo 的工作範圍、報告流程與設計工作注意事項。
- 新增 `workflow/change-report.md`，建立產出變更報告時的輸出位置、取證要求、標準結構與 pet design 專用注意事項。
- 更新 `README.md`，把變更報告流程與 `reports/` 目錄納入 repo 導覽。
- 新增 `reports/.gitkeep`，保留報告輸出目錄結構。

## Commit

| Commit | 說明 |
| --- | --- |
| `f10e30b` | Add change report workflow |

## 變更一：新增變更報告工作流

### 需求

將目前未提交的變更整理到新分支並提交，同時依 repo 規範產出完成工作的變更報告。

### 實作

新增 `AGENTS.md`，讓後續代理工作能遵守 repo 結構、角色資產保護原則、Traditional Chinese 回覆偏好，以及變更報告與 pet production workflow 的路由規則。

新增 `workflow/change-report.md`，定義報告應輸出到 `reports/<task-slug>/report.md`，並要求在寫報告前收集真實 git、檔案與驗證證據。文件也提供標準 Markdown 結構、commit 與 changed-files 表格格式，以及 pet release / QA matrix 的延伸段落。

更新 `README.md`，在 Current Character 導覽加入 `workflow/change-report.md`，並在 Repo Structure 區塊加入 `reports/` 說明。新增 `reports/.gitkeep` 以保留報告目錄。

### 驗證結果

| 指令 | 結果 |
| --- | --- |
| `git branch --show-current` | `codex/add-change-report-workflow` |
| `git status --short` | 第一個提交後無輸出，工作樹乾淨 |
| `git show --stat --oneline --decorate HEAD` | `f10e30b` 包含 4 個檔案、167 行新增 |
| `git show --name-only --format=short HEAD` | 變更檔案為 `AGENTS.md`、`README.md`、`reports/.gitkeep`、`workflow/change-report.md` |

視覺 QA、spritesheet validation、package metadata 檢查：未執行，因本次變更只涉及 repo 文件與工作流，未修改 `character/`、`runs/` 或 `packaged/` 下的角色資產與 package 輸出。

## 變更檔案

| 檔案 | 說明 |
| --- | --- |
| `AGENTS.md` | 新增代理工作範圍、變更報告規範與設計工作注意事項。 |
| `README.md` | 補上變更報告 workflow 連結與 `reports/` 目錄說明。 |
| `reports/.gitkeep` | 保留未來變更報告的輸出目錄。 |
| `workflow/change-report.md` | 新增變更報告產出流程、取證要求、標準格式與 pet design 專用章節。 |

## 風險與注意事項

- 本次未修改角色 bible、accepted run、spritesheet、preview、QA JSON 或 installable package，因此不涉及角色 identity drift、silhouette、palette、透明背景、atlas row order 或 package compatibility 風險。
- 報告中的驗證僅涵蓋 git 與文件層級證據；視覺與 package QA 標示為未執行，原因為本次變更不需要該類檢查。
