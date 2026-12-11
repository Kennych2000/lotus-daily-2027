# 法華經每日小語 2027

每日一張日曆卡片：正面為《法華經》短句、陽曆日期、星期、農曆與節氣；點擊翻面顯示白話釋義、自我覺察小語與水墨插畫。

- 線上網址：https://kennych2000.github.io/lotus-daily-2027/
- `index.html`：網頁本體
- `data.json`：365 則經文（2027/1/1–12/31），經文取自 CBETA T09n0262

## Android APP

- `android-app/`：以 Capacitor 包裝網站成離線 Android APP（經文、字型、水墨繪圖都內建）。
- 推送到 `main` 時，GitHub Actions 會自動建置 APK，並放到 Releases 的「android-latest」：
  https://github.com/Kennych2000/lotus-daily-2027/releases/tag/android-latest
- 網站改版（`index.html`、`data.json`）後，APP 也會跟著重建；在手機上下載新版直接覆蓋安裝即可。
