# 暖島資源圖鑑（Warm Island Resource Atlas）

好資源，暖島都為您整理好了。本倉庫是圖鑑的**部署倉庫**：內容由 FR 建置管線產生（`index.html` 為單檔建置產出），由 Vercel 自動部署至 https://atlas.warmisland.studio/ 。

- 資料來源與建置：專案 `free-resource-ledger/v1/`（template + data/catalog.json），掃描更新經發布流程後推送至此。
- `vercel.json`：安全標頭（CSP 僅允許本站與 Tally 回報表單）。
- 請勿直接手改 `index.html`，會被下一次建置覆蓋。
