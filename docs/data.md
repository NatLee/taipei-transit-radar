[回到 README](../README.md)

# 資料與計算方式

## 資料從哪裡來

```mermaid
flowchart LR
  subgraph build["建置時（本機或 GitHub Actions）"]
    OSM["OpenStreetMap<br/>捷運站序與軌道"] --> M["npm run data:metro<br/>路網變動時手動跑"]
    FARE["data.taipei<br/>票價、轉乘時間、班距"] --> M
    M --> MJ[("metro.json<br/>提交進 repo")]
    EBUS["臺北市公車動態<br/>路線與站牌"] --> B["npm run data:bus<br/>每次部署＋每週"]
    B --> BJ[("bus.json")]
  end
  subgraph browser["瀏覽器"]
    MJ --> NET["轉乘路網"]
    BJ --> NET
    ETA["公車即時到站"] --> PLAN["路徑規劃"]
    YB["YouBike 即時車位"] --> PLAN
    NET --> PLAN
    PLAN --> UI["比較卡片、泡泡圖、地圖"]
    TILES["OpenFreeMap 圖磚"] --> UI
  end
```

| 資料 | 來源 | 什麼時候抓 | 授權 |
|---|---|---|---|
| 捷運站序、軌道形狀 | OpenStreetMap（Overpass API） | 路網變動時手動 | ODbL，© OpenStreetMap contributors |
| 捷運票價和站間距離 | data.taipei 臺北捷運系統票價 | 同上 | 政府資料開放授權條款－第 1 版 |
| 捷運轉乘步行時間、班距 | data.taipei | 同上 | 政府資料開放授權條款－第 1 版 |
| 公車路線、站牌、班距、分段 | 臺北市公車動態資訊 | 每次部署，每週一自動重建 | 政府資料開放授權條款－第 1 版 |
| 公車即時到站 | 臺北市公車動態資訊 | 瀏覽器每 45 秒 | 政府資料開放授權條款－第 1 版 |
| YouBike 2.0 即時車位（臺北市） | 臺北市政府交通局 | 瀏覽器每分鐘 | 政府資料開放授權條款－第 1 版 |
| 底圖 | OpenFreeMap 向量圖磚（暗色樣式重新上色） | 瀏覽器 | OpenFreeMap © OpenMapTiles，資料 © OpenStreetMap contributors |

`public/data/metro.json` 包含 OpenStreetMap 的資料，依 ODbL 以相同授權提供；其餘程式碼是 Apache-2.0。

**為什麼不用 TDX？** 交通部的 TDX（運輸資料流通服務，2016 年 PTX 的後繼平台）現在不帶金鑰會直接拒絕，訪客模式每個 IP 一天只有約 20 次。靜態網站不能放金鑰，所以這版只用不需要金鑰、而且允許瀏覽器直接讀取的來源。臺北市公車和 YouBike 的即時資料剛好都開放跨網域讀取。

## 時間和票價怎麼算

- **捷運**：站間距離來自官方票價表，以平均 33 km/h（含停站）換算乘車時間。等車時間是官方班距的一半；環狀線和兩條支線沒有班距資料，先用 10 分鐘估計，畫面會標「估計」。進站和轉乘時間用官方的轉乘步行時間，沒有資料的站用 3 分鐘。
- **公車**：站與站的直線距離乘以 1.2，以 15 km/h 換算。如果即時資料說公車會在你走到站牌後才到，就用即時時間；否則用班距的一半。末班車已過、今日未營運、交管不停靠的路線會自動排除。
- **步行**：直線距離乘以 1.3，以每分鐘 75 公尺計。
- **票價**：捷運用官方票價表，同一趟捷運內轉乘只算一次。公車一段 15 元，多段票會依緩衝區判斷；緩衝區名稱對不上站名時，顯示票價區間。YouBike 依臺北市費率：前 30 分鐘免費，之後每 30 分鐘 10 元。都是單程全票，不含轉乘優惠和 TPASS 月票。
- **熱量**：依運動強度（MET）乘以體重和時間，跟 2016 年一樣以 60 公斤計。

所有數字都寫在 [`src/config.ts`](../src/config.ts)，並附上來源。
