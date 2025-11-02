# ETF投資分配試算 — GitHub Pages 快速部署版

已內含：
- `index.html`：單檔網頁版（離線可用）
- `404.html`：SPA 重新整理/子路徑備援（與 index 相同內容）
- `.nojekyll`：避免 Pages 的 Jekyll 處理干擾

## 快速上線
1. 在 GitHub 建立新 Repository（名稱自訂，建議 public）。
2. 上傳此 zip 內所有檔案到該 repo 的根目錄（`main` 分支）。
3. 進入 **Settings → Pages**：
   - **Source**：選 `Deploy from a branch`
   - **Branch**：選 `main` 與 `/ (root)`，然後 **Save**
4. 等待 30～60 秒後，會出現你的公開網址：  
   `https://<你的帳號>.github.io/<你的repo>/`

## 自訂網域（選用）
- 在 repo 建立 `CNAME` 檔（內容僅一行你的網域，例如 `etf.example.com`）。
- 到 DNS 新增 CNAME：`etf.example.com` → `<你的帳號>.github.io.`
- 回到 **Settings → Pages** 設定 Custom domain，並啟用 **Enforce HTTPS**。

## 本地使用
- 直接雙擊 `index.html` 離線使用。