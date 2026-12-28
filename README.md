# 工作平台 3D 圖（GitHub PWA 版）

工作平台 3D 圖生成器的純靜態 PWA 版，與 Muse 版 App（Space `gong-zuo-ping-tai-3d-tu`）功能與 UI/UX 一致。
**不含任何個人資料與 secret**；設定只存在使用者裝置本機（localStorage），不會上傳到 GitHub 或任何伺服器，repo 只放程式碼。

## 功能

- 平台形式 6 種（落地／延伸／走道／懸空／環繞設備／活動）× 平面形狀（含手繪全螢幕繪圖板）× 支撐形式 × 爬梯形式（直爬梯／斜爬梯／走梯／螺旋梯／無梯），四項相容性判斷，不合理選項停用並顯示原因
- 尺寸手動輸入即時生成 3D 預覽；支柱照外形與邊樑節點、每角有柱、約 2M 均分，斜撐 Z 形三面（梯子面不放）
- 多開口／多樓梯，每個開口個別選梯子形式；開口防護預設自閉安全門，可選安全鏈條
- 直爬梯長超過 2 米自動加護籠（鐵板條 D 形箍圈＋直立帶）
- 材料清單估價單格式（材料區＋工資區、各小計與總計），單價參考工程估價單資料庫，數量隨設定即時更新
- 電腦版方向鍵／WASD 控制人物走動，按 E 開關安全裝置並上下梯，門與樓梯有碰撞
- PWA：可加入主畫面，service worker 離線快取

## 部署（GitHub Pages）

1. 把本目錄內容推到公開 repo `1999PENG/work-platform-3d-pwa` 的 `main` 分支根目錄。
2. GitHub repo → Settings → Pages → Source 選 `Deploy from a branch`，Branch 選 `main` / `(root)`。
3. 部署網址為 `https://1999peng.github.io/work-platform-3d-pwa/`，手機瀏覽器開啟後可「加入主畫面」安裝為 PWA。

純靜態站、無建置步驟；`.nojekyll` 已附，避免 Jekyll 處理。

## 資料儲存

- 設定存裝置本機 localStorage，重新整理或關掉再開還在；清除瀏覽器網站資料會刪掉設定。
- Muse 版與 GitHub 版資料不自動互通。

## 與 Muse 版同步更新規則

LEO 要求：**之後每次修改，Muse 版與 GitHub PWA 版同時更新，功能與 UI/UX 完全一致。**

- 每一次更新都要實際點開每一頁、主要按鈕與核心流程操作驗證（形式切換、手繪繪圖板、材料清單、人物操作），才算完成；不能只做語法檢查。真機手勢無法模擬的部分要明說。
- 更新 GitHub 版後，把 `sw.js` 的 `CACHE` 版本號加一，讓使用者拿到新版快取。

## 檔案

- `index.html`：App 本體（單檔，含 three.js）
- `manifest.webmanifest`、`sw.js`：PWA 設定與離線快取
- `icons/icon.svg`：SVG 圖示
- `.nojekyll`：GitHub Pages 設定
