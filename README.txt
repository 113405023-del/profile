王雨歆｜個人介紹網站
====================

這是一份可直接上傳部署的響應式個人網站，已依照目前已知的學習與經歷整理內容。

檔案結構
- index.html：網站頁面與內容
- styles.css：色彩、字體、版面、桌機與手機排版
- script.js：手機版導覽選單、頁尾年份
- assets/：放個人照片與作品圖片

上線前請完成
1. 個人照片：目前沒有可用的個人照片檔，因此使用示意區塊。把照片放進 assets/，例如 assets/profile.jpg。
   在 index.html 搜尋 photo-placeholder，將該 div 替換為：
   <img class="profile-photo" src="assets/profile.jpg" alt="王雨歆個人照片">
   並在 styles.css 加入：
   .profile-photo { width:100%; height:455px; object-fit:cover; display:block; }
   手機版可視需要把高度改為 370px。
2. 聯絡方式：把 113405023@g.nccu.edu.tw 和 @your_instagram 換成你願意公開的聯絡資訊；不想公開社群或信箱，也可以刪除對應段落。
3. 作品補充：目前列出新聞採訪與製作、芒果 TV 暑期實習、校園主持與舞台經驗、數位分析學習、聲音與自媒體創作。建議補上作品封面、影片連結、專題成果，以及你在團隊中的實際分工。
4. 個人資料確認：學校、課程與經歷請依你希望公開的最新版本自行確認。

預覽
直接以瀏覽器開啟 index.html 即可。Google Fonts 需要網路連線；離線時會使用系統字體。

上傳網站
將整個資料夾（不要只上傳 index.html）上傳到 GitHub Pages、Netlify、Cloudflare Pages 或一般網站主機。請維持三個主要檔案在同一層，並保留 assets 資料夾。
