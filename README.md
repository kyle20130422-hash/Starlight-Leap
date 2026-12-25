# Starlight Leap｜星光跳躍

**Starlight Leap** 是一款以瀏覽器為唯一發行目標的 2D 平台動作與探索遊戲，採用銀河惡魔城式區域探索、武器成長、Boss 戰與支線任務。

## 直接遊玩

GitHub Pages 網址：

**https://kyle20130422-hash.github.io/Starlight-Leap/**

遊戲入口為根目錄的 `index.html`。

## 瀏覽器與離線遊玩

- 推薦使用最新版 Chrome、Edge 或 Safari。
- 第一次開啟網站時需要網路連線；Service Worker 完成快取後，可在支援的瀏覽器中離線重新開啟。
- 支援瀏覽器時，可在標題畫面選擇「安裝到裝置」，或使用瀏覽器提供的安裝／加入主畫面功能。
- 遊戲提供全螢幕模式，手機建議橫向遊玩。
- 不需要安裝外部程式庫，也沒有外部遊戲素材下載依賴。

## 操作

預設操作可在遊戲內「設定」修改。

| 操作 | 預設按鍵 |
|---|---|
| 移動 | A / D 或方向鍵 |
| 跳躍 | Space / W |
| 普通攻擊 | J / X |
| 武器武技 | V |
| 星弧斬 | C |
| 衝刺 | K / L |
| 切換武器 | Q |
| 互動 | E |
| 世界地圖 | M |
| 暫停 | P / Esc |

支援標準 Gamepad 配置；也可在設定中自訂鍵盤與滑鼠按鍵。

## 存檔

- 進度與設定存在目前瀏覽器的本機儲存空間。
- 本機儲存依網站來源與瀏覽器設定檔區分。
- 可在遊戲設定的「存檔管理」匯出 JSON 備份，或匯入先前的備份。
- 清除瀏覽器資料或更換瀏覽器／裝置前，請先匯出存檔。

## 專案結構

- `index.html`：完整遊戲本體，包含 CSS、JavaScript、Canvas 與內嵌角色素材。
- `manifest.webmanifest`：瀏覽器應用程式資訊。
- `sw.js`：GitHub Pages 離線快取。
- `icon-192.png`、`icon-512.png`：瀏覽器安裝圖示。
- `icon.svg`：可縮放的向量圖示。
- `README.md`：專案說明。
- `CHANGELOG.md`：版本紀錄。

本專案只維護瀏覽器版，不再製作 Windows／EXE 發行包。

## GitHub Pages

Pages 使用 `main` 分支的 `/(root)` 目錄部署。修改根目錄檔案並推送後，GitHub Pages 會更新網站。Service Worker 使用版本化快取名稱，更新時會替換舊版遊戲快取。

## 目前版本

**v2.2 — Traversal Currents & Windroot Secrets**

- Added a Windstep-powered updraft in the Forest region; it lifts the player toward an optional upper route.
- Added the Windroot Seal wall, which can only be broken after learning Windstep; opening it reveals a platform and a one-time 65-crystal cache.
- Extended the Tide Breath swimming volume into the deeper channel and added a rightward/upward current that helps reach the upper Star Vein route.
- Kept the existing local save key; the new wall uses the existing persistent broken-object and chest records.

- Added four ability seals across the ruins, forest, fortress, and tide regions.
- Each seal requires Starblade, Windstep, or Tide Breath and opens an optional, traversable platform route.
- Added four one-time Star Vein rewards worth 40–60 crystals each; open seals and claimed rewards persist across visits.
- Extended the skill information tooltip with exploration ability and branch unlock progress.

- Added a hidden Star Vein Trial chamber in the Forest region, unlocked by the Starblade ability.
- Added a dedicated guardian boss encounter with saved checkpoint, crystal, and boss progress.
- Added the permanent Star Sight ability as the first-clear reward, revealing three hidden Star Vein caches across the world.
- Fixed the v1.9 water-zone drawing syntax issue found by automated validation.

- Added moving lift platforms in the fortress and tide regions.
- Added a persistent ancient switch that opens a sealed route in the ruins.
- Added a submerged exploration zone with buoyancy-based swimming and the permanent Tide Breath ability.
- Kept the existing v1.6 local save key; new progress fields are initialized safely for existing saves.

版本歷史請參閱 [CHANGELOG.md](CHANGELOG.md)。
