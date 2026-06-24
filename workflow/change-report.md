# Codex Pet Design Change Report Workflow

Use this workflow when the user asks to "產出變更報告", "生成變更報告", "create a change report", or otherwise requests a report for completed work in this repository.

## Output

- Write the report to `reports/<task-slug>/report.md`.
- Use an existing report directory if the user names one or the current branch clearly matches one.
- Otherwise derive `<task-slug>` from the current branch name:
  - Remove common prefixes such as `codex/`, `feature/`, `fix/`, `bugfix/`, and `hotfix/`.
  - Use lowercase hyphen-case when creating a new directory.
  - Keep an existing mixed-case task id if the user explicitly provides it.
  - If the branch is `main` and no task name is provided, derive the slug from the user request.
- Do not overwrite an existing `report.md` without reading it first and preserving useful prior content.

## Required Context

Collect enough evidence before writing:

- Current branch and working tree state:
  - `git branch --show-current`
  - `git status --short`
- Commit history for the current task:
  - Prefer commits on the current branch that are not in the base branch.
  - If the base branch is unclear, inspect recent commits with `git log --oneline --decorate -n 20`.
- File changes:
  - Use `git diff --stat` and `git diff -- <file>` for uncommitted changes.
  - Use `git show --stat` or `git show --name-only` for relevant commits.
  - Read changed Markdown, JSON, prompt, workflow, and package files when needed to understand intent.
- Visual and package evidence when relevant:
  - Include image generation runs, contact sheets, GIF previews, black-background checks, deterministic validation JSON, package metadata checks, or user approval that actually happened.
  - If verification was done by the user, state that clearly.
  - If verification was not run, state `未執行` and explain why.

Do not invent commits, test results, manual verification, visual QA, product behavior, package compatibility, or user approval.

## Report Language And Tone

- Write in Traditional Chinese.
- Use concise engineering prose.
- Prefer concrete behavior, requested change, implementation, visual/QA evidence, and verification over broad narrative.
- Preserve exact file paths, character names, version numbers, prompt names, JSON keys, commands, and validation snippets.
- Use Markdown tables for commits and changed files.

## Standard Structure

Use this structure unless the task clearly needs a smaller or larger shape:

```markdown
# <branch-or-task-name> 變更報告

## 摘要

<2-5 bullets or short paragraphs describing the completed design, workflow, prompt, QA, or package changes.>

## Commit

| Commit | 說明 |
| --- | --- |
| `<short-sha>` | <commit summary> |

## 變更一：<change title>

### 需求

<Describe the requested behavior, design adjustment, workflow change, or asset/package update.>

### 實作

<Explain the implementation at a useful review level.>

### 驗證結果

<Commands, visual QA, generated artifacts, user confirmation, or "未執行" with reason.>

## 變更檔案

| 檔案 | 說明 |
| --- | --- |
| `<path>` | <why it changed> |

## 風險與注意事項

- <Risk, limitation, follow-up, or compatibility note.>
```

For a single small change, `## 變更內容` may replace the per-change sections. For multiple unrelated changes, use `## 變更一`, `## 變更二`, and so on.

## Content Guidelines

- The summary should describe what changed and why it matters.
- The commit table should include all relevant commits when known. If there are no commits yet, use `尚未提交` and summarize the working tree changes.
- The change sections should connect the request to implementation and verification.
- The changed-files table should include only files directly related to the task.
- The risk section should call out pet-design risks such as identity drift, silhouette changes, palette changes, transparent-background issues, atlas dimensions, row order, package compatibility, prompt ambiguity, and unverified visual QA when relevant.
- Mention unrelated issues only if they affect verification or future work; do not expand the report into unrelated cleanup notes.

## Pet Design Conventions

- Identify the affected character, version, run, prompt, workflow, or package.
- For character design changes, state whether the change is `PATCH`, `MINOR`, or `MAJOR` according to `character/versions.md` when relevant.
- For accepted run changes, cite affected artifacts under `runs/<version>/`, such as contact sheets, previews, QA JSON, or accepted base images.
- For packaged pet changes, cite affected files under `packaged/<pet-name>/`, especially `pet.json` and `spritesheet.webp`.
- For prompt changes, state which generation or repair workflow the prompt supports.
- For workflow-only changes, state that no visual/package QA was required if that is true.

## Optional Pet Release Sections

When the report covers a new pet version, atlas repair, or package release, add these sections after `## 摘要` or before the first per-change section when relevant:

```markdown
## Pet Release Context

| 欄位 | 內容 |
| --- | --- |
| Character |  |
| Version |  |
| Change level | PATCH / MINOR / MAJOR / 不適用 |
| Run directory |  |
| Package directory |  |
| User approval | Yes / No / Not applicable |

## Pet QA Matrix

| 項目 | 結果 | 備註 |
| --- | --- | --- |
| Atlas dimensions |  |  |
| Cell size |  |  |
| Transparent background |  |  |
| Row order |  |  |
| Contact sheet review |  |  |
| GIF previews |  |  |
| Black-background fringe check |  |  |
| Package metadata |  |  |
| User approval |  |  |
```

For matrix results, prefer concrete values such as `通過`, `未執行`, `不適用`, `待補資訊`, or `有風險`. Do not mark an item as passed unless the report records the actual command, deterministic check, visual review, user confirmation, or other evidence.
