# 多模態教材

synthetic-slide.png 是本專案自製的教學測試投影片，明確寫有 SYNTHETIC，沒有講者真實投影片或個人照片。內容為先保存原始素材、AI 可選、外部知識不等於個人判斷。

photo-only.md 是沒有 rawContent、沒有 AI 整理的 Note v2 示範，引用原始圖片的 Git blob SHA 與 SHA256。不會自動出現在個人 Library；測試時請在 Capture 選擇 synthetic-slide.png 保存，讓系統產生自己的 noteId／assetId。

這份圖片可以驗證：不填文字也能保存、稍後才整理、圖片內容歸為外部知識且不捏造個人判斷。範例 metadata 的 assets 路徑是格式示意，並非已經上傳到你的正式資料區。

## 現場上傳用：recap.png

[recap.png](recap.png) 是講者自製的 workshop 重點整理投影片，對應 DevFest 簡報的「一圈四步」總覽（記錄、AI 協作、迭代、複利），沒有個人照片。圖片為 2560×1440，約 223 KiB。

現場沒東西可拍時，可以先下載這張圖片，再在 Capture 按「圖片」（圖片／截圖圖示）選取並上傳，按「留下這一刻」保存；整理可以晚點再做。

`synthetic-slide.png` 與 `photo-only.md` 保留給教學測試及原始圖片完整性驗證；Recap 是另外新增的學員素材，沒有取代測試圖或更改其 SHA 引用。
