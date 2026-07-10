玄澤堂 LINE 報名網站｜上傳說明

檔案：
1. index.html  信眾手機報名頁
2. admin.html  宮方管理後台
3. README.txt  本說明

已設定：
- Google Apps Script API：
  https://script.google.com/macros/s/AKfycbwoX-Vv7TIwBrjBdk9OGU8cHOktkk_BCsz4UhxbRmY6gno3_BT1NaaYabAEBONYREc/exec
- 中國信託
- 銀行代碼 822
- 戶名 玄澤堂
- 收款帳號 277535169401

GitHub Pages 上傳：
1. 建立新的 Repository，例如 xuanzetang-baoming
2. 上傳 index.html 與 admin.html
3. Settings → Pages
4. Source 選 Deploy from a branch
5. Branch 選 main / root
6. Save，等待網址產生

網址：
- 報名頁：https://你的帳號.github.io/xuanzetang-baoming/
- 後台：https://你的帳號.github.io/xuanzetang-baoming/admin.html

重要：
目前前端已連到你提供的 Apps Script URL。
若 Apps Script 後端尚未支援 createRegistration 與 listRegistrations，
報名送出或後台載入會失敗。需要搭配相容的 Code.gs。
