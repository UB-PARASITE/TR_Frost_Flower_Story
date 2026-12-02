# 劇情素材缺漏複查報告

複查日期：2026-11-18  
分支：`main`

## 最新複查結果

已修正 Repository 中所有圖片檔案名稱尾端重複的 `.png.png`，並重新檢查 Episode 1、Episode 2 劇情引用及 `customimage.txt` 的路徑映射。

| 檢查項目 | 修正前 | 修正後 |
|---|---:|---:|
| `.png.png` 結尾檔案 | 29 | **0** |
| 缺少劇情圖片引用 | 21 | **0** |
| 缺少 BGM | 0 | **0** |
| 缺少 SFX | 0 | **0** |
| `customimage.txt` 無實體檔案的映射 | 29 | **0** |

**Episode 1 和 Episode 2 的劇情素材引用均已找到對應實體檔案。**

## 本次改名內容

共改名 **29 個圖片檔案**，不重新編碼或重新上傳圖片內容，只調整 Git 路徑名稱：

- 5 張劇情插圖：`cut_026` 至 `cut_030`
- 16 張 Episode 2 使用的角色立繪
- 8 張目前未被 Episode 1／2 使用的暗色角色立繪

改名規則：`filename.png.png` → `filename.png`。

## 驗證方式

本次使用 GitHub `main` 分支完整遞迴檔案樹（444 個檔案，API 回傳未截斷），並重新解析：

- `script_frostflower1.txt`：6 Chapters、672 個節點
- `script_frostflower2.txt`：3 Chapters、370 個節點
- `customimage.txt`：340 筆圖片名稱映射

所有劇情中的背景、插圖、角色立繪、BGM 和 SFX 引用均已逐一核對；同時確認所有 `customimage.txt` 映射路徑均能在 Repository 找到對應檔案。

## 結論

**目前 Episode 1 和 Episode 2 在檔案路徑層面已沒有缺少的圖片或音訊素材。**

本次只更改了 29 個圖片檔名及本報告，沒有修改劇情 TXT、`customimage.txt` 的內容或播放器程式碼。此驗證確認的是檔案存在與路徑對應，尚未逐張檢視圖片內容或實際播放測試。

## 本次盤點版本識別

- `script_frostflower1.txt` SHA：`395d7cd5f6a815ca80ef6a3e018128e263ba58e6`
- `script_frostflower2.txt` SHA：`653a60fa2731830b354e7a498bb49a9d7bb8e7ff`
- `customimage.txt` SHA：`d0c4a586666c9ed8e9b0f17a80ef98744a311596`
- 本次改名 Commit：`76a36e8e7767fc6fbed06a2f09b86378fb79a86c`


---

# Episode 3 / Special 音效與 BGM 缺漏盤點

盤點日期：2026-12-02  
分支：main  
檢查範圍：Episode 3/、Special/

## 盤點摘要

本次檢查 Episode 3 與 Special 劇情中的音訊引用，並與 Repository 現有音訊檔案比對。

| 檢查項目 | 結果 |
|---|---:|
| 缺少的不同音訊檔案 | **30** |
| 缺少的 BGM | **10** |
| 缺少的 SFX | **20** |
| Episode 3 缺少音訊 | 20（10 BGM、10 SFX） |
| Special 專屬缺少音訊 | 10 SFX |
| Episode 3 與 Special 共用的缺失 SFX | 2 |

> 共用缺失檔案為 wishstone_despair.wav、wishstone_ice.wav。Special 實際引用 12 個缺失音效，其中 2 個與 Episode 3 共用；整個範圍內去重後為 30 個缺失檔案。

## Episode 3

劇情檔：Episode 3/script_frostflower3.txt

### 缺少的 BGM（10 個）

| 檔案 | 引用位置 |
|---|---|
| training_ice_town.ogg | Ch1 · Node 1 |
| squid_game.ogg | Ch1 · Node 194 |
| survival_mouse_gangster_runaway.ogg | Ch1 · Node 221 |
| wishstone_SecretGarden.ogg | Ch2 · Nodes 40、72 |
| wishstone_smilingbabyALT1.ogg | Ch2 · Node 85；Ch4 · Node 63；Ch5 · Node 111 |
| lobby/bgm_2026 FrostFlower Isle_02.ogg | Ch3 · Node 162 |
| assault_raid_ice_seraphis.ogg | Ch3 · Node 188 |
| relay_racing_oxygen_training.ogg | Ch3 · Node 231 |
| park/bgm_2025 Tales Atelier1.ogg | Ch5 · Node 47 |
| wishstone_relaxintosleepALT1.ogg | Ch5 · Node 97 |

### 缺少的 SFX（10 個）

| 檔案 | 引用位置 |
|---|---|
| wishstone_sluggish.wav | Ch1 · Node 25 |
| wishstone_walk1.wav | Ch1 · Nodes 75、90；Ch2 · Node 115；Ch3 · Nodes 44、61、71、98、158、283 |
| wishstone_despair.wav | Ch1 · Nodes 120、134；另見 Special |
| wishstone_crowded.wav | Ch1 · Nodes 171、176、178、202；Ch3 · Node 2；Ch5 · Node 48 |
| wishstone_whistle.wav | Ch1 · Nodes 221、226 |
| wishstone_effect5.wav | Ch2 · Node 96；Ch5 · Node 27 |
| wishstone_sword2.wav | Ch3 · Nodes 194、209、222、255 |
| wishstone_ice.wav | Ch3 · Node 233；另見 Special |
| wishstone_seal.wav | Ch4 · Nodes 19、27、33、38、46、50 |
| wishstone_fishing1.wav | Ch5 · Node 17 |

## Special

劇情檔：Special/script_frostflower3_serapis.txt

### 缺少的 SFX

| 檔案 | 引用位置 | 備註 |
|---|---|---|
| wishstone_timpani.wav | Ch1 · Node 5 | Special 專屬 |
| wishstone_glitch.wav | Ch2 · Nodes 1、5 | Special 專屬 |
| wishstone_ppit.wav | Ch2 · Node 7 | Special 專屬 |
| wishstone_collapse.wav | Ch2 · Node 17 | Special 專屬 |
| wishstone_icemagic.wav | Ch2 · Node 24 | Special 專屬 |
| wishstone_gymwalk.wav | Ch2 · Nodes 36、42 | Special 專屬 |
| wishstone_Burning.wav | Ch2 · Nodes 44、47、68 | Special 專屬 |
| wishstone_Heartbeat.wav | Ch2 · Nodes 52、59 | Special 專屬 |
| wishstone_strange.wav | Ch2 · Node 65 | Special 專屬 |
| wishstone_typing.wav | Ch2 · Nodes 92、94 | Special 專屬 |
| wishstone_despair.wav | Ch1 · Nodes 66、95、97 | 與 Episode 3 共用 |
| wishstone_ice.wav | Ch1 · Node 86；Ch2 · Node 21 | 與 Episode 3 共用 |

Special 本次未發現缺少的 BGM。

## 大小寫差異（不列為缺檔）

另有 15 種音訊引用的檔名大小寫與 Repository 實際檔名不同，但可對應到現有檔案。例如：

| 劇情引用 | Repository 實際檔案 |
|---|---|
| wishstone_Chill.ogg | wishstone_chill.ogg |
| wishstone_MysteryCat.ogg | wishstone_mysterycat.ogg |
| wishstone_Magic.wav | wishstone_magic.wav |
| wishstone_Sword.wav | wishstone_sword.wav |

播放器的 normalizeAssetPathCase() 會將路徑正規化為小寫，因此上述差異不計入缺檔數量。

## 結論與後續處理

- Episode 3 尚缺 10 個 BGM、10 個 SFX。
- Special 尚缺 10 個專屬 SFX，另有 2 個與 Episode 3 共用的缺失 SFX。
- 優先確認上述 30 個檔案是否已從遊戲素材抽取、但尚未上傳至 Repository。
- 若原始素材中不存在，再判斷是否需要修正劇情引用或保留靜音處理。

本次為檔案存在性與路徑比對；尚未逐一播放音訊確認內容。此盤點僅記錄缺漏，沒有修改劇情 TXT、音訊檔案或播放器程式碼。
