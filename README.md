# 電燈配線模擬盤（PWA + Firebase 雲端權限版）部署指南

這份專案包含完整的互動式電燈配線模擬盤、帳號登入、管理員權限分級（公開範例 vs. 個人私人電路）與 PWA（電腦／手機一鍵安裝成 App）設定檔。

## 步驟一：建立免費 Firebase 專案
1. 前往 [Firebase Console](https://console.firebase.google.com/) 建立新專案（免費 Spark 方案即可，免綁信用卡）。
2. 在左側選單開啟 **Build → Authentication**，點選「開始使用」，啟用 **Email/Password（電子郵件／密碼）**（也可一併啟用 **Google** 登入）。
3. 在左側選單開啟 **Build → Firestore Database**，點選「建立資料庫」，選擇離台灣最近的區域（如 `asia-east1` 台灣）。
4. 切換到 Firestore 的 **Rules（規則）** 分頁，將本資料夾中的 `firestore.rules` 內容貼上去，把裡面的 `'your-admin-email@gmail.com'` 改成**你自己的管理員 Email** 後按 **發佈（Publish）**。

## 步驟二：填入 Firebase 設定到 `index.html`
1. 在 Firebase 專案設定（齒輪圖示 → 專案設定 → 您的應用程式）新增一個 **網頁應用程式（</>）**，複製 `firebaseConfig`。
2. 打開 `index.html`，找到第 0 區設定：
   - 將 `ADMIN_EMAIL` 改成你自己的管理員 Email（與 `firestore.rules` 一致）。
   - 將 `FIREBASE_CONFIG` 的 6 個欄位貼上。

## 步驟三：免費上線（GitHub Pages 或 Vercel）
- **Vercel（最簡單）**：把整個資料夾拖曳到 [Vercel](https://vercel.com/) 或連到 GitHub Repo，30 秒就會給你一個永久 `https://...` 網址。
- **GitHub Pages**：建立一個公開 Repository，上傳這 6 個檔案，到 `Settings → Pages` 啟用 `main` 分支即可。

## 步驟四：電腦與手機直接下載成 App（PWA）
- **Windows / macOS（Chrome 或 Edge）**：打開網址後，點右上角的「**安裝 App**」按鈕或網址列右側的安裝圖示，就會直接出現在桌面與開始選單。
- **Android（Chrome）**：打開網址後點「安裝 App」或右上角選單 →「安裝應用程式」。
- **iPhone / iPad（Safari）**：打開網址後點底部「分享」按鈕 →「加入主畫面」。

## 權限運作說明
- **未登入訪客**：可自由接線測試，並查看「內建基礎範例」與「公開範例電路（管理員發布）」。
- **一般註冊使用者**：登入後可儲存、管理「我的私人電路」，且資料庫安全規則保證其他帳號完全無法看到或修改。
- **管理員帳號（`ADMIN_EMAIL`）**：登入後介面會顯示 `👑 管理員`，儲存時可選擇發布到「公開範例電路（所有人可見）」或刪除現有公開範例。
