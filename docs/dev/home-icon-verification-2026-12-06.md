# 主畫面圖示驗證（2026-12-06）

## 官方限制

- [Google HtmlOutput](https://developers.google.com/apps-script/reference/html/html-output)：setFaviconUrl 只增加 favicon link，HTML 檔內直接寫的 favicon link 與 meta 不會被用作外層設定。addMetaTag 只允許 apple-mobile-web-app-capable、google-site-verification、mobile-web-app-capable、viewport，未提供 apple-touch-icon 或 manifest 介面。
- [Apple Web Clip 圖示設定](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariWebContent/ConfiguringWebApplications/ConfiguringWebApplications.html)：以網站根目錄 apple-touch-icon.png 或外層頁面 apple-touch-icon link 指定圖示。
- [WebKit Safari 17.2](https://webkit.org/blog/14787/webkit-features-in-safari-17-2/)：Safari 也會依 Manifest／apple-touch-icon 選擇主畫面圖示；favicon 的存在不能當成成功證據。

## 實測狀態

已在獨立 Test Apps Script 試用官方 API，保留原有 Test 本人驗證與到期規則。正式 Apps Script 部署未修改。

| 環境 | 實際結果 |
|---|---|
| Android 16 / Chrome 133 / Pixel_9a 原生模擬器，read-only 模式 | 成功：Create shortcut、系統 Add to home screen 與最後主畫面都顯示彈簧 PNG；主畫面另有 Chrome 小徽章。這是網站捷徑，不宣稱 PWA 安裝。 |
| iOS 26.5 / iPhone 17 Pro 原生模擬器 / Safari | 分享預覽雖顯示彈簧，但 Add to Home Screen（預設 Open as Web App 開啟）仍顯示灰底 M。操作工具最後一步失聯，等待本人按 Add 後補核對實際主畫面。 |

此處均為原生模擬器系統截圖，不是桌機裝置模式，也不是實體手機驗收。沒有將不同版本結果推論為所有 iOS／Android 版本。

## 已完成的驗證

- 公開圖示網址匿名 HTTP 200、Content-Type image/png，512×512 檔案可下載。
- Test 外層回應真有 favicon link、公開 PNG URL 與 apple-mobile-web-app-capable，不只是在 iframe 內加標籤。
- `npm run check`：56 項通過，包含 owner-only 不被圖示功能繞過、支援的 HtmlService 方法與 meta、APP_ICON_URL 覆寫及 PNG 尺寸。
- 512×512、180×180 PNG 與 SVG 沿用 web/index.html 既有彈簧路徑；底色米白、線條深綠，無文字。沒有使用 AI 重繪品牌標誌。

## 本輪界線

只使用 HtmlOutput 支援的 API；沒有另做中繼網站、安裝描述檔、注入外層 DOM、合成圖示或用 iframe 標籤假裝控制 Safari 主畫面。favicon／分享預覽成功不能代表 iOS 主畫面成功。
