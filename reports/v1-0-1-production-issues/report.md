# Neon Veyra v1.0.1 製作問題整理

## 摘要

Neon Veyra `v1.0.1` 是已接受的 patch 版本，主要處理耳機後方後髮 / 後腦杓比例，以及最終 9 row pet atlas。

這次製作真正需要保留下來的不是被拒絕的候選歷史，而是可重用的結論：

- 已接受的 `v1.0.1` base variants：`references/base-variants/neon-veyra/`
- 最終 package atlas：`packaged/neon-veyra/spritesheet.webp`
- row-specific QA 規則：`character/neon-veyra.md`、`workflow/pet-production.md`、`workflow/row-qa-checklist.md`
- 最終 QA 證據：`runs/v1.0.1/`

暫時 preview、被拒絕的候選、decoded strips、extracted frames、prompt folders、temporary repair folders 都不保留。

## 保留證據

| 用途 | 檔案 |
| --- | --- |
| accepted run summary | `runs/v1.0.1/README.md` |
| accepted base | `runs/v1.0.1/accepted-base.png` |
| canonical base variants | `references/base-variants/neon-veyra/` |
| final atlas | `runs/v1.0.1/final/spritesheet.webp` |
| packaged atlas | `packaged/neon-veyra/spritesheet.webp` |
| deterministic validation | `runs/v1.0.1/final/validation.json` |
| packaged validation | `runs/v1.0.1/final/packaged-validation.json` |
| contact sheet | `runs/v1.0.1/qa/contact-sheet.png` |
| black-background checks | `runs/v1.0.1/qa/contact-sheet-black-background.png` |
| motion previews | `runs/v1.0.1/qa/previews/*.gif` |
| focused final repair audit | `runs/v1.0.1/qa/focused-repair-audit.png` |
| machine summary | `runs/v1.0.1/qa/run-summary.json` |

## 未來要沿用的問題規則

| 區域 | 本次發現 | 後續規則 |
| --- | --- | --- |
| Base 後髮 | 戴耳機版本容易讓耳後 / 後腦杓頭髮看起來過厚。 | 用 `references/base-variants/neon-veyra/neon_veyra.png` 作為 full-character identity reference，並用 hair / headphones component references 分開判斷髮量與耳機位置。不要為了修這塊去縮放或 warp 整個頭。 |
| 耳機 | 把耳機加回去時，可能把舊版偏大的後髮輪廓一起帶回來。 | 測試 accessory change 時從已接受的 no-headphones B2 頭型出發，耳機位置與後髮體積要分開判斷。 |
| 耳機 seam | 頭髮與耳機邊界容易留下破色或殘留。 | 只修 seam 區域，並用黑底驗證；不要重畫已接受的頭部或身體。 |
| Row0 idle | 露肩最初被解讀成外套挖洞，而不是外套 / 袖子滑落。 | row0 露肩必須讀成 dropped jacket / sleeve。領口與 hood 不可壓在肩上。 |
| Row0 idle | 局部修肩膀可能破壞袖子與身體連接，或讓臉 / 身體比例跑掉。 | 可參考已接受的服裝結構，但不要保存低品質抽圖作為 reference。接受前要看 row0 frame 00 大圖。 |
| Review row | 特定 frames 容易讀成多手，尤其 01、02、04、05。 | 拒絕 extra-hand reads、extra fingers、papers、UI、magnifiers、punctuation、新 props。 |
| Running-left | 外套顏色可能偏離 accepted gray-violet palette。 | package 前要和 `running-right` 與 accepted base 對照。 |
| Failed row | 蹲下或倒下姿勢容易讓頭看起來比其他 row 大。 | 每次 failed-row repair 後都要和 idle / waiting 比頭身比例。 |
| Waiting row | 頭髮邊緣容易有黃 / 綠 chroma fringe。 | waiting 必須做 black-background fringe review。 |
| Running row | row7 frame 00 可能讀成第三隻手，或在手已經靠臉時仍出現手肘火焰。 | 移除 detached elbow effects，只保留 hand-attached flame。 |
| Edge cleanup | deterministic validation 可能通過，但視覺上仍有邊緣雜訊。 | final user preview 前要做黑底 audit 與 targeted edge cleanup。 |
| Stable-slot extraction | 部分 row 使用 stable-slot extraction，會留下 review warning。 | `qa/review.json` 保留 warning，並用 GIF playback 視覺確認。 |

## Canonical References

| Reference | 用途 |
| --- | --- |
| `references/base-variants/neon-veyra/neon_veyra.png` | 目前 full-character Neon Veyra identity reference。 |
| `references/base-variants/neon-veyra/equip_hair_lavender_high_ponytail.png` | 高馬尾髮型 reference。 |
| `references/base-variants/neon-veyra/equip_hair_lavender_layered_bob_long_bangs.png` | 瀏海與分層髮型 reference。 |
| `references/base-variants/neon-veyra/equip_accessory_over_ear_headphones_black_red.png` | 單獨耳機 accessory reference；不可從它推論頭型或髮量。 |
| `references/base-variants/neon-veyra/equip_facewear_techwear_face_mask_black_purple.png` | 面罩 reference。 |
| `references/base-variants/neon-veyra/equip_outer_techwear_cropped_hooded_jacket_lavender.png` | 紫灰短版連帽外套 reference。 |
| `references/base-variants/neon-veyra/black_purple_techwear_sleeveless_crop_top.png` | 內搭上衣 reference。 |
| `references/base-variants/neon-veyra/black_purple_techwear_jogger_pants.png` | 褲裝 reference。 |
| `references/base-variants/neon-veyra/equip_footwear_techwear_high_top_sneakers_black_purple.png` | 鞋子 reference。 |
| `references/base-variants/neon-veyra/equip_handwear_techwear_fingerless_gloves_black_teal_purple.png` | 手套 reference。 |
| `references/base-variants/neon-veyra/black_purple_tactical_utility_belt.png` | 腰帶 reference。 |

## 驗證結果

| 檢查 | 結果 |
| --- | --- |
| Final atlas size | `1536x1872` |
| Cell size | `192x208` |
| Format | `WEBP`, `RGBA` |
| Transparent RGB residue | `0` |
| Validation errors | None |
| User validation | 2026-06-25 通過 |
| Package hash | `805991F91F4F95EA6931C2F58493F8DF8FF033944428172921E8769EB0B724B7` |

## 清理決策

製作過程中有許多調查是有幫助的，但它們的暫存圖、候選名稱與已刪路徑不需要進入長期版本控管。此報告只保留可重用決策與最終證據。

後續工作不應把已移除的 preview 路徑或候選名稱視為 canonical。請從 promoted base references、character bible、row QA checklist，以及最終保留的 QA artifacts 開始。
