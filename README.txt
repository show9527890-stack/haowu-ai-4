好物の屋 AI 4.0｜iPhone PWA 第一版

內容：
- 商品選品管理與簡易收益潛力評分
- 一般商品網址、已產生分潤網址保存
- 每日影片排程管理（可快速建立 50 個任務）
- 影片狀態：待製作、製作中、待人工審核、已發布
- JSON 備份與還原
- iPhone 繁體中文介面

重要限制：
1. 本版資料存在目前瀏覽器的 localStorage；清除網站資料可能會刪除內容，請定期匯出 JSON。
2. 尚未串接蝦皮官方 API，不能直接替使用者自動產生分潤連結。請先用蝦皮分潤帳戶產生連結，再貼回 App。
3. 尚未具備真正 AI MP4 生成或 TikTok/Threads 自動發布功能；排程是任務管理，不代表背景自動執行。
4. 請勿將蝦皮帳號密碼或 API 金鑰放入前端。

部署到 HTTPS：
A. 登入 GitHub，建立 Public repository，例如 haowu-ai-4。
B. 將 index.html、manifest.json、sw.js 上傳至 repository 根目錄。
C. Repository -> Settings -> Pages -> Deploy from a branch -> main / root -> Save。
D. 等待 GitHub Pages 部署完成，網址通常為：
   https://你的GitHub帳號.github.io/haowu-ai-4/
E. iPhone Safari 開啟網址 -> 分享 -> 加入主畫面。

蝦皮官方分潤連結教學：
https://help.shopee.tw/portal/10/article/123919-如何獲取分批分潤連結
