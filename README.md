# MORPH — Material Type Studio

異材質字體創作工具。黑色介面、六種異材質、可自訂英文文字與排版、下載 PNG。

## GitHub Pages 部署（免費）

1. 在 GitHub 建立新的 Public repository，例如 `morph`。
2. 解壓縮網站 ZIP。進入 repository 的 Add file → Upload files，將解壓縮後的所有內容上傳至 repository 根目錄；不要只上傳 ZIP 檔。保持 assets/ 目錄及內容完整，確保 index.html 位於根目錄，包含隱藏檔 .nojekyll（可在 GitHub 用 Add file → Create new file 補上）。
3. Commit changes 到 main 分支。
4. 進入 Settings → Pages。Build and deployment 的 Source 選 Deploy from a branch，選 main 及 /(root)，按 Save。
5. 等部署完成，從 Settings → Pages 的 Visit site 打開網站。若 repo 取名 morph，網址通常為 https://你的GitHub帳號.github.io/morph/ 。

官方說明：https://docs.github.com/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

### 或使用 Git 指令（Mac Terminal）

在 GitHub 先建立空白的 Public repository（不要預先建立 README），再於 Terminal 進入解壓後的網站資料夾：

```sh
git init -b main
git add .
git commit -m "Publish MORPH"
git remote add origin https://github.com/YOUR-USERNAME/morph.git
git push -u origin main
```

將 YOUR-USERNAME 替換為您的 GitHub 帳號；依 GitHub 的正常登入流程完成授權。再依前面的步驟啟用 Pages。

## 網站技術

- 純 HTML、CSS、JavaScript、PNG 素材；直接靜態部署，無須 npm、build 或 API keys。
- 6 組預生成 AI 立體字母素材（A–Z），在瀏覽器以 Canvas 重新排版合成和輸出 PNG。
- 當前不是每輸入一段文字就重新呼叫影像 AI，也不支援自訂材質及完整 Unicode 字型。
- 網站及素材可由使用者瀏覽器直接載入，無須 ChatGPT 帳號或 ChatGPT 服務。
- 採用公開 repo 部署時，程式與圖片素材會公開可讀。
