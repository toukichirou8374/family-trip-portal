# 家族旅行入口

家族旅行的行程卡、報到、QR 點名、聯絡事項與 LINE 貼文。每個人都能開自己的旅行當主辦人，也能受邀參加別人的旅行。沒有邀請連結就看不到內容。

- 畫面放在 GitHub Pages，共用資料放在 Firebase Realtime Database。
- 權限規則在 `database.rules.json`。修改後要到 Firebase 主控台重新發布。
- 網頁裡的 Firebase 設定是公開識別碼，不是密碼，資料由權限規則保護。
- 請勿把行程、住址、主辦人連結或個人資料寫進這個公開專案。
