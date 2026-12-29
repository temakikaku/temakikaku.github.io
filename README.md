# 課程王國

國家地圖：https://temakikaku.github.io/ 　每座城市是一門課程，各有自己的網址，例如 `/illustrator/`、`/office/`。

- `_layouts/app.html`：整個網站的畫面；`app.js`：功能；`country.js`：地圖。
- 各城市資料夾的 `index.html` 只寫分享連結時顯示的標題和介紹。老師在地圖上新建的城市不用加檔案，會由 `404.html` 開啟。
- Firebase 安全規則放在 [illustrator-class](https://github.com/temakikaku/illustrator-class)，推送到 main 會自動發布。
