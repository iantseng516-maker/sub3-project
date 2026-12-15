# SUB 3 PROJECT
## GitHub Pages 部署
1. 登入 https://github.com/new ，建立公開 repository，名稱 sub3-project。
2. 解壓 ZIP，將內部所有檔案上傳到 repository 根目錄（index.html 必須在根目錄），Commit changes。
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。
4. 等候部署成功，開啟 Pages 顯示的網址，通常為 https://你的帳號.github.io/sub3-project/ 。
5. iPhone Safari：分享 → 加入主畫面。Android Chrome：選單 → 安裝應用程式。
6. 首次需連網，等頁面完整載入後再測試飛航模式。資料存在裝置瀏覽器，清除網站資料可能遺失，請定期匯出 JSON。
## 本機測試
在 Mac 終端機 cd 到解壓資料夾，執行 python3 -m http.server 8000，再開啟 http://localhost:8000 。停止用 Ctrl+C。
## 訓練設定
沿用前版52週理想跑量，初始12km為暫定值，賽日2027-12-19未確認。依恢復狀態限制下一週負荷；階段解鎖需自行確認。未達標不可追進度。無 Garmin、帳號、雲端同步。疼痛或異常疲勞時暫停跑步；胸痛、暈眩或異常喘促應停止運動並就醫。
## 更新
替換原始碼並提交；修改 sw.js 的 CACHE 版本以更新離線快取。公開 repository 不要上傳私人 JSON 備份。
