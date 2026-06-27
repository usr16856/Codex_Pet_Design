# codex/neon-veyra-v1-0-3-regeneration 變更報告

## 摘要

- 新增 Neon Veyra `v1.0.2` run artifact 作為歷史版本證據，保留 state bases、decoded strips、final atlas、QA boards、GIF previews 與 validation JSON。
- 產出並封裝 Neon Veyra `v1.0.3`：從 `runs/v1.0.2/state-bases/original/` 複製出的 original bases 重新生成 decoded rows，不使用 `runs/v1.0.2/decoded/*.png` 作為姿勢來源。
- v1.0.3 使用純 `#FFFF00` decoded chroma key、貼身薄荷白綠外描邊，並保留 `waiting` / `running` 的貼身紫色系投影介面。
- `failed` row 依使用者回饋重做為黑紅耳機故障、角色被電到的狀態。
- 已更新 `packaged/neon-veyra` 與本機 `C:\Users\god94\.codex\pets\neon-veyra`，並在 character bible / version history 記錄 v1.0.3 鎖定規則。

## Commit

| Commit | 說明 |
| --- | --- |
| `33a342a` | Add Neon Veyra v1.0.2 run artifacts |
| `da9b3c3` | Package Neon Veyra v1.0.3 regenerated atlas |
| `638272e` | Document Neon Veyra v1.0.3 locks |

## Pet Release Context

| 項目 | 內容 |
| --- | --- |
| Character | Neon Veyra |
| Version | `v1.0.3` |
| Change level | `PATCH` |
| Branch | `codex/neon-veyra-v1-0-3-regeneration` |
| Run directory | `runs/v1.0.3/` |
| Package directory | `packaged/neon-veyra/` |
| Local install | `C:\Users\god94\.codex\pets\neon-veyra\` |
| User approval | 尚未有最終定版後的使用者視覺 approval；本報告只記錄已完成的實作與 QA。 |

## Pet QA Matrix

| 檢查 | 結果 | 證據 |
| --- | --- | --- |
| Atlas dimensions | 通過，`1536x1872` | `runs/v1.0.3/final/validation.json` |
| Cell size | 通過，`192x208` | hatch-pet compose / validate pipeline |
| Format / alpha | 通過，`WEBP`, `RGBA` | `runs/v1.0.3/final/validation.json` |
| Transparent RGB residue | 通過，`0` | `runs/v1.0.3/final/validation.json` |
| Frame inspection | 通過，無 errors / warnings | `runs/v1.0.3/qa/review.json` |
| Row order / frame counts | 通過，9 rows 對應 Codex pet contract | `runs/v1.0.3/pet_request.json`, `runs/v1.0.3/qa/gif-preview-audit.json` |
| Contact sheet | 已產出並檢視 | `runs/v1.0.3/qa/contact-sheet.png` |
| Black-background fringe check | 已產出並檢視，無可見黃邊 / 殘影 | `runs/v1.0.3/qa/contact-sheet-black-background.png` |
| Markings / hair audit | 已產出並檢視，眼下紋路、腹部紋路、髮型鎖定可追蹤 | `runs/v1.0.3/qa/markings-hair-focus-audit.png` |
| Row-height audit | 通過，final selected extraction row height normalized against idle | `runs/v1.0.3/qa/row-height-audit.json` |
| GIF previews | 已產出，frame counts 正確且連續格非靜態拷貝 | `runs/v1.0.3/qa/previews/`, `runs/v1.0.3/qa/gif-preview-audit.json` |
| Packaged atlas validation | 通過，無 errors / warnings | `runs/v1.0.3/final/packaged-validation.json` |
| Local pet validation | 通過，無 errors / warnings | `runs/v1.0.3/final/local-pet-validation.json` |

## 變更一：保留 v1.0.2 歷史 run

### 需求

v1.0.2 是上一輪以九張 user-provided state bases 製作的版本。雖然後續因背景和角色元件顏色接近而放棄 decoded 作為 v1.0.3 姿勢來源，但仍需保留版本歷史與 QA evidence。

### 實作

- 新增 `runs/v1.0.2/README.md`、`pet_request.json`、`state-bases/original/`、`decoded/`、`final/` 與 `qa/`。
- 保留 v1.0.2 final spritesheet、packaged validation、contact sheet、黑底 audit、markings/hair audit、row-height audit、GIF previews。
- 清理重複 artifact：`runs/v1.0.2/qa/full-size-black-frame-audit.png` 與 `contact-sheet-black-background.png` SHA 相同，已移除重複檔並更新引用。

### 驗證

- `runs/v1.0.2/final/validation.json`
- `runs/v1.0.2/final/packaged-validation.json`
- `runs/v1.0.2/qa/review.json`

## 變更二：產出 v1.0.3 decoded / atlas / package

### 需求

使用 `runs/v1.0.2/state-bases/original/*.png` 作為唯一 state/action source，放棄 `runs/v1.0.2/decoded/*.png` 作為姿勢參考，並修正背景 keying 問題。

### 實作

- 建立 `runs/v1.0.3/`，複製 original state bases 作為 source evidence。
- 重新生成 9 個 decoded rows，frame counts 為 `idle 6`, `running-right 8`, `running-left 8`, `waving 4`, `jumping 5`, `failed 8`, `waiting 6`, `running 6`, `review 6`。
- decoded 背景改用純 `#FFFF00`，並在 extraction 前將背景標準化；未保留額外 raw decoded 副本以避免重複大檔。
- 使用 hatch-pet deterministic pipeline 產出 `runs/v1.0.3/final/spritesheet.webp`。
- 更新 `packaged/neon-veyra/pet.json` 與 `packaged/neon-veyra/spritesheet.webp`。
- 同步本機 Codex pet：`C:\Users\god94\.codex\pets\neon-veyra\pet.json` 與 `spritesheet.webp`。

### 驗證

實際執行並通過：

```powershell
python C:\Users\god94\.codex\skills\hatch-pet\scripts\extract_strip_frames.py --decoded-dir runs\v1.0.3\decoded --output-dir runs\v1.0.3\frames --states all --chroma-key '#FFFF00' --key-threshold 70 --method auto
python C:\Users\god94\.codex\skills\hatch-pet\scripts\inspect_frames.py --frames-root runs\v1.0.3\frames --json-out runs\v1.0.3\qa\review.json --require-components --chroma-adjacent-threshold 70 --chroma-adjacent-pixel-threshold 900
python C:\Users\god94\.codex\skills\hatch-pet\scripts\compose_atlas.py --frames-root runs\v1.0.3\frames --output runs\v1.0.3\final\spritesheet.png --webp-output runs\v1.0.3\final\spritesheet.webp
python C:\Users\god94\.codex\skills\hatch-pet\scripts\validate_atlas.py runs\v1.0.3\final\spritesheet.webp --json-out runs\v1.0.3\final\validation.json
python C:\Users\god94\.codex\skills\hatch-pet\scripts\make_contact_sheet.py runs\v1.0.3\final\spritesheet.webp --output runs\v1.0.3\qa\contact-sheet.png
python C:\Users\god94\.codex\skills\hatch-pet\scripts\render_animation_previews.py --frames-root runs\v1.0.3\frames --output-dir runs\v1.0.3\qa\previews
```

Package validation also passed for:

- `packaged/neon-veyra/spritesheet.webp`
- `C:\Users\god94\.codex\pets\neon-veyra\spritesheet.webp`

## 變更三：更新 character bible / versions

### 需求

將 v1.0.3 的製作規則與失敗案例寫回角色紀錄，避免未來修補時再次使用 v1.0.2 decoded 或錯誤背景 key。

### 實作

- `character/versions.md` 新增 v1.0.2 與 v1.0.3 條目。
- `character/neon-veyra.md` 新增 v1.0.2 QA locks 與 v1.0.3 regeneration locks。
- 明確記錄：
  - v1.0.2 decoded 只能視為失敗背景案例，不可作為 v1.0.3 pose source。
  - v1.0.3 decoded 使用 `#FFFF00`。
  - 薄荷白綠外描邊必須貼身，不可變成 glow / halo / background box。
  - `failed` 必須讀成耳機故障電到角色。
  - `waiting` 與 non-directional `running` 的投影介面是貼身前景細節。

### 驗證

- `git status --short` 在報告產出前為乾淨。
- `git log --oneline main..HEAD` 顯示 3 個內容 commit。
- changed Markdown / JSON 已讀取檢查，相關 JSON 皆可被 Python `json.loads` 解析。

## 變更檔案

| 路徑 | 說明 |
| --- | --- |
| `runs/v1.0.2/` | v1.0.2 source bases、decoded、final atlas、QA evidence 與 previews |
| `runs/v1.0.3/` | v1.0.3 source bases、normalized decoded、final atlas、QA evidence 與 previews |
| `packaged/neon-veyra/pet.json` | 更新 package description 到 v1.0.3 |
| `packaged/neon-veyra/spritesheet.webp` | 更新 installable Neon Veyra spritesheet |
| `character/versions.md` | 新增 v1.0.2 / v1.0.3 版本紀錄 |
| `character/neon-veyra.md` | 新增 v1.0.2 QA locks 與 v1.0.3 regeneration locks |
| `reports/neon-veyra-v1-0-3-regeneration/report.md` | 本變更報告 |

## 風險與後續

- 尚未有使用者對 v1.0.3 contact sheet / GIF previews 的最終視覺 approval；目前狀態是已完成 deterministic QA 與人工檢視。
- v1.0.3 使用 `auto` extraction 作為定版，因為它無 warnings 且 row scale 更一致；`stable-slots` 曾做對照但已移除暫存 artifact。
- `runs/v1.0.3/state-bases/original/` 是從 v1.0.2 original bases 複製而來，會增加 repo 內影像體積，但符合本次計畫的 source evidence 要求。
