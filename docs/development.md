[回到 README](../README.md)

# 開發

## 本機開發

需要 Node.js 22.12 以上。

```bash
npm ci
npm run data:bus     # 下載臺北市公車路網，產生 public/data/bus.json（約 0.8 MB，不提交）
npm run dev          # http://localhost:5173
```

沒有跑 `data:bus` 也能開，只是會少了公車選項。其他指令：

```bash
npm test             # Vitest：資料轉換、票價、班距、路徑規劃、分享網址
npm run lint         # ESLint
npm run typecheck    # TypeScript
npm run build        # 輸出到 dist/
npm run data:metro   # 捷運路網有變動（新站、新線）時重新產生 public/data/metro.json
```

`data:metro` 會打 OpenStreetMap 的公開 Overpass API，請不要頻繁執行。產生後先看 diff，`src/lib/metroData.test.ts` 會檢查路線、票價和轉乘站。

## 部署

推到 `main` 時，[`deploy.yml`](../.github/workflows/deploy.yml) 會產生公車資料、建置網站並發佈到 GitHub Pages。網站路徑從 repo 名稱推導，改名不用改設定。每週一凌晨會自動重建一次，讓公車路線保持最新；GitHub 會停用 60 天沒有活動的 repo 的排程，這時手動按一次 *Run workflow* 就好。

Repo 設定裡的 Pages 來源要選「GitHub Actions」。

## 專案結構

```text
src/
  App.tsx              面板、狀態、網址同步
  components/          地圖（MapLibre）、搜尋框、比較卡片、泡泡圖、附近資訊
  lib/                 路網、路徑規劃、票價、班距、即時資料、搜尋、分享網址
  data/                資料格式，以及把開放資料轉成 metro.json / bus.json 的轉換程式
scripts/               data:metro、data:bus 兩支建置腳本和捷運路線設定
public/data/           metro.json（提交）、bus.json（部署時產生）
docs/                  2016 年黑客松簡報內容、截圖、封面
```

## 2016 年的版本

當年用 jQuery、HTML5 UP 模板、Google Maps 和 D3.js 做成，用 Google Directions 比較步行、公車、捷運三種走法。簡報內容、當年的手機畫面，以及每個舊功能在新版的對應，都在 [`docs/2016-hackathon.md`](2016-hackathon.md)。

感謝 2016 年第三隊的全體隊友。[@impaulapple](https://github.com/impaulapple) 寫了當年大部分的程式，昱成負責 logo 與簡報設計，[@NatLee](https://github.com/NatLee) 在 2026 年重寫。
