# TWIMM 檔案裡的 OpenStreetMap 資料

這個資料夾是「Taiwan in my mind（TWIMM）」遊戲檔案裡包含的、從 [OpenStreetMap](https://www.openstreetmap.org/) 取得並轉換過的地圖資料。

現在的遊戲地圖，道路是手繪路線，沒有使用 `taiwan_main_roads.json`；`taipei_xinyi_block.json` 用來參考台北 101 周邊的大樓高度。

- 資料來源：© [OpenStreetMap](https://www.openstreetmap.org/copyright) 貢獻者
- 授權：[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- 這個授權**只適用於這個資料夾裡的資料檔**，不包含遊戲本身的程式、模型、文字、音樂和圖片。
- 你可以使用、修改、再散布這些資料，但要標示來源，而且改過的資料庫也要用 ODbL 公開。

> **English:** Derivative databases of OpenStreetMap included in the game TWIMM. © OpenStreetMap contributors, licensed under ODbL 1.0. The licence covers the data files in this folder only, not the game itself.

## taiwan_main_roads.json
全台灣的國道、快速道路、省道、縣道和匝道。做過的處理：上下行合併成一條中線、簡化、換成 1:5 的公尺座標。

| 欄位 | 內容 |
|---|---|
| `names` | 路名表 |
| `ics` | 交流道：`[名稱, x, z]` |
| `roads` | 每條路：`[等級, 路名索引, 是否雙向, dx, dz, dx, dz, …]`。座標是逐點相減，第一組是起點 |
| `flags` | `[路的編號, 起點, 終點, 1 隧道／2 高架]` |

等級：0 國道、1 四線道、2 雙線道、3 匝道。

座標換回經緯度：
- 經度 = 120.95 + x / 20386.312
- 緯度 = 23.7 − z / 22114.8

## taipei_xinyi_block.json
台北市南京東路～信義路、敦化南路～基隆路一帶的道路、建築和地面。

| 欄位 | 內容 |
|---|---|
| `box` | 範圍：西、南、東、北（經緯度） |
| `roads` | `[路名, 種類, [經, 緯, 經, 緯, …]]` |
| `blds` | `[經, 緯, 高度（公尺）, 邊長（公尺）]`。建築只保留中心位置和大小 |
| `grounds` | `[種類, [經, 緯, …]]`。種類：g 草地公園、p 球場、c 工地、w 水 |

座標換回經緯度：經度 = 121.5478 + 經 / 1000000，緯度 = 25.0322 + 緯 / 1000000。
