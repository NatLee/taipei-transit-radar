# Taipei Transit Radar · 大台北即時轉乘雷達

![Taipei Transit Radar：暗色霓虹地圖上的捷運路線和一段公車轉捷運的路線](docs/images/cover.png)

> 2016 年[資拓宏宇（IISI）黑客松](docs/2016-hackathon.md)第三隊的作品「最即時的大眾運輸比較系統」，2026 年用 React、Tailwind 和政府開放資料整個重寫。
> 感謝當年的隊友：[@impaulapple](https://github.com/impaulapple) 寫了原始 repo 135 個 commit 中的 125 個，昱成設計了 logo 和簡報。

[![CI](https://github.com/NatLee/taipei-transit-radar/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/taipei-transit-radar/actions/workflows/ci.yml)
[![Deploy](https://github.com/NatLee/taipei-transit-radar/actions/workflows/deploy.yml/badge.svg)](https://github.com/NatLee/taipei-transit-radar/actions/workflows/deploy.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
![React 19 + Tailwind 4](https://img.shields.io/badge/React_19-Tailwind_4-0b1a2b?logo=react)

在大台北要從 A 到 B，該走路、搭公車、坐捷運，還是騎 YouBike？這個網頁在地圖上選好起點和終點，就會同時算出五種走法：步行、公車、捷運、捷運加公車、YouBike。每種走法都列出要搭哪幾線、等多久、幾點到、多遠、多少錢、消耗多少熱量，可以依「最省時／最省錢／走最短」排序。公車用即時到站資料估等車時間，YouBike 用即時車位挑借還車站。整個網站是靜態網頁，放在 GitHub Pages 上，不用註冊、不用金鑰，查詢可以直接用網址分享。

**線上版**：<https://natlee.github.io/taipei-transit-radar/>

## 畫面

![桌面版：師大到內湖科學園區，推薦先搭復興幹線再轉文湖線](docs/images/screenshot-desktop.jpg)

## 能做什麼

- **五種走法一起比**：步行、公車、捷運、捷運加公車、YouBike，每一段走幾公尺、坐幾站、等多久都列出來。
- **三種排序**：最省時、最省錢、走最短，第一名標「推薦」。
- **看得到即時狀況**：公車用到站資料估等車時間，YouBike 用即時車位挑借還車站。
- **附近有什麼**：選定的地點附近有哪些捷運站、公車站和 YouBike 站。
- **網址就能分享**，例如 [台北車站到台北 101](https://natlee.github.io/taipei-transit-radar/?from=BL12&to=25.03360,121.56480~%E5%8F%B0%E5%8C%97101)。手機也能用。

## 快速開始

直接打開[線上版](https://natlee.github.io/taipei-transit-radar/)就能查。要在本機跑或自己部署，見[開發](docs/development.md)。

## 文件

| 文件 | 內容 |
|---|---|
| [功能與畫面](docs/features.md) | 每個功能的細節、手機版畫面 |
| [資料與計算方式](docs/data.md) | 資料來源和授權、時間和票價怎麼算 |
| [開發](docs/development.md) | 本機開發、部署、專案結構 |
| [2016 年的黑客松版本](docs/2016-hackathon.md) | 當年的作品和簡報 |

## 授權

程式碼採用 [Apache License 2.0](LICENSE)。資料授權見[資料從哪裡來](docs/data.md#資料從哪裡來)。

---

## English summary

Taipei Transit Radar is a map-first transfer finder for Greater Taipei. Pick an origin and a destination and it compares walking, bus, MRT, MRT + bus and YouBike side by side: legs, waiting time, arrival time, distance, fare and calories, sorted by fastest, cheapest or shortest. Bus waits use live arrival data and YouBike uses live dock status. It is a static React + Tailwind + MapLibre site on GitHub Pages that needs no API keys: the MRT network comes from OpenStreetMap and data.taipei (built offline and committed), the bus network from the Taipei e-bus feed (built at deploy time), and live feeds are read directly by the browser. It started as team 3's entry to the 2016 IISI (資拓宏宇) hackathon and was rewritten in 2026; thanks to teammates [@impaulapple](https://github.com/impaulapple), who wrote most of the original code, and 昱成 (Yucheng), who designed the logo and the slides. Code is Apache-2.0; `public/data/metro.json` contains OpenStreetMap data under the ODbL.
