# GitHub Pages 與自動排程上線教學（免寫指令、純瀏覽器操作）

只要跟著以下 **5 個步驟**，大約 3 分鐘就能把您的「台海局勢分析平台」免費發布成公開網站，並讓後端每 30 分鐘自動抓取最新新聞與國防部統計。

---

## 步驟一：建立一個公開的 GitHub 專案（Repository）

1. 前往 [GitHub 官網](https://github.com/) 並登入帳號（若沒有帳號可免費註冊）。
2. 點擊右上角的 **`+`** 圖示，選擇 **New repository**。
3. 填寫專案設定：
   * **Repository name**：輸入英文專案名稱，例如 `taiwan-strait-monitor`。
   * **權限選擇**：務必選取 **Public（公開）**（公開專案才能免費無限使用 GitHub Actions 與 GitHub Pages）。
   * 勾選 **Add a README file**（這樣系統會自動建立好預設的 `main` 分支，後續操作最方便）。
4. 點擊底部的綠色按鈕 **Create repository**。

---

## 步驟二：放入網站檔案 `index.html`

1. 進入剛建立好的專案頁面，點擊右上方的 **Add file** → **Create new file**（或者如果您已下載檔案，可選 **Upload files** 直接拖曳上傳）。
2. 在檔名欄位（Name your file）輸入：`index.html`
3. 將右側編輯器中 `index.html` 的完整程式碼複製並貼上到內容區。
4. 點擊右上角綠色按鈕 **Commit changes...**，在跳出的視窗再按一次 **Commit changes** 完成儲存。

---

## 步驟三：建立自動排程檔 `.github/workflows/update-intel.yml`

> **小技巧**：在 GitHub 網頁版中，只要在檔名輸入斜線 `/`，系統就會自動幫您建立資料夾！

1. 回到專案首頁，再次點擊 **Add file** → **Create new file**。
2. 在檔名欄位**完整輸入以下路徑**（包含最前面的小數點）：
   `.github/workflows/update-intel.yml`
   *（當您輸入完斜線 `/` 時，會看到畫面上自動長出 `.github` 和 `workflows` 資料夾）*
3. 將右側編輯器中 `.github/workflows/update-intel.yml` 的完整內容複製並貼上。
4. 點擊右上角 **Commit changes...** → **Commit changes** 儲存。

---

## 步驟四：手動測試一次自動抓取（產生 `data.json`）

排程設定好之後，預設會每 30 分鐘自動跑一次，但我們可以先手動執行一次確認運作正常：

1. 點擊專案上方頁籤的 **Actions**。
2. 在左側清單點擊 **自動更新台海情報與國防部統計**。
3. 點擊右側的 **Run workflow** 按鈕 → 再點一次綠色的 **Run workflow**。
4. 等待約 **10～20 秒**，重新整理頁面看到出現 **綠色打勾（✅）**，回到專案首頁就會發現多出一個自動產生的 `data.json` 檔案，代表自動抓取已成功運作！

---

## 步驟五：開啟 GitHub Pages 取得公開網址

1. 點擊專案上方頁籤的 **Settings**（設定）。
2. 在左側選單找到並點擊 **Pages**。
3. 在 **Build and deployment** 區塊中：
   * **Source** 維持 `Deploy from a branch`。
   * **Branch** 下拉選單將 `None` 改選為 **`main`**，旁邊資料夾維持 **`/ (root)`**。
   * 點擊 **Save** 儲存。
4. 等待約 **1～2 分鐘**後重新整理這個頁面，頂部就會出現您的專屬公開網址：
   `https://您的GitHub帳號.github.io/taiwan-strait-monitor/`

---

## 常見問題排解

* **Q：Actions 執行失敗（出現紅色 ❌）怎麼辦？**
  * 請到專案的 **Settings** → 左側 **Actions** → **General**，拉到最下方找到 **Workflow permissions**，確認已勾選 **Read and write permissions** 並按 Save，然後重新執行一次步驟四即可。
* **Q：之後想修改網站內容怎麼辦？**
  * 直接在 GitHub 專案裡點開 `index.html`，按右上角的鉛筆圖示（Edit）就能直接修改並存檔，網站會在 1 分鐘內自動更新。
* **Q：會不會突然被收費？**
  * 不會。只要您的專案維持 **Public（公開）**，GitHub Pages 與 GitHub Actions 皆為免費使用，不需要綁定信用卡。