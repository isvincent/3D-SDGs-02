# SDGs 永續發展城市｜微縮世界 3D 互動探索站

一個以瀏覽器即開即用的 3D 互動學習網站，透過可旋轉、可縮放的微縮城市模型，帶領使用者探索聯合國 17 項永續發展目標（Sustainable Development Goals, SDGs）。支援手機／平板／桌機的響應式介面（RWD），並可安裝為漸進式網頁應用程式（PWA），離線也能開啟。

🔗 **線上展示**：部署到 GitHub Pages 後可於 `https://<你的帳號>.github.io/<repo 名稱>/` 瀏覽。

---

## 專案特色

- **3D 互動場景**：使用 Three.js 打造的微縮城市，支援拖曳旋轉、滾輪／雙指縮放。
- **17 項 SDGs 導覽**：點選對應目標卡片，鏡頭自動飛行至場景中的對應地標並顯示說明。
- **情境模擬**：時間（晨／午／昏／夜）與天氣切換，搭配 GSAP 微動畫與 Tone.js 程式化音效。
- **語音朗讀**：可開啟文字轉語音（TTS），輔助閱讀與無障礙使用。
- **RWD 響應式設計**：介面在手機、平板、桌機皆自動調整版面，並處理瀏海／安全區域（safe-area）。
- **PWA 支援**：可「加入主畫面」安裝為獨立 App，並具備離線快取能力。

## 技術棧

| 用途 | 套件 |
| --- | --- |
| 3D 渲染 | [Three.js](https://threejs.org/) r128 + OrbitControls |
| 動畫 | [GSAP](https://gsap.com/) |
| 音效 | [Tone.js](https://tonejs.github.io/) |
| 樣式 | [Tailwind CSS](https://tailwindcss.com/)（CDN） |
| 字型 | Google Fonts：Noto Sans TC |

> 以上皆透過 CDN 引入，**不需要** `npm install` 或建置流程，下載後即可直接以瀏覽器開啟或部署成靜態網站。

## 檔案架構

```
3D web/
├── index.html                  # 網站首頁（主程式，3D 場景與全部互動邏輯）
├── manifest.json                # PWA 設定檔（App 名稱、圖示、主題色）
├── sw.js                        # Service Worker（離線快取）
├── README.md                    # 本說明文件
└── icons/                       # PWA 圖示
    ├── favicon.ico
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-maskable-512.png
    └── apple-touch-icon.png
```

## 本機預覽

本專案為純靜態網站，但 Service Worker 需要透過 HTTP(S) 伺服器執行（直接用 `file://` 開啟時 PWA 功能會失效，3D 場景本身仍可正常顯示）。建議使用任一簡易伺服器：

```powershell
# 方法一：使用 Python 內建伺服器
python -m http.server 8080

# 方法二：使用 Node 的 serve 套件
npx serve .
```

接著在瀏覽器開啟 `http://localhost:8080`。

## 部署到 GitHub Pages

1. 在 GitHub 建立新的 repository（例如 `sdgs-3d-city`）。
2. 將本資料夾內所有檔案上傳（push）到該 repository 的 `main` 分支：

   ```powershell
   git init
   git add .
   git commit -m "Add SDGs 3D interactive site with RWD and PWA support"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/<repo 名稱>.git
   git push -u origin main
   ```

3. 到 repository 的 **Settings → Pages**，Source 選擇 `Deploy from a branch`，分支選擇 `main` 與根目錄 `/ (root)`，儲存。
4. 幾分鐘後即可透過 `https://<你的帳號>.github.io/<repo 名稱>/` 存取網站（`index.html` 會自動作為首頁）。

## PWA 安裝方式

- **Android（Chrome）**：開啟網站 → 瀏覽器選單 →「安裝應用程式」或「加到主畫面」。
- **iOS（Safari）**：開啟網站 → 分享按鈕 →「加入主畫面」。
- **桌機（Chrome / Edge）**：網址列右側會出現安裝圖示，點擊即可安裝為獨立視窗應用程式。

## 瀏覽器支援

建議使用最新版 Chrome、Edge、Safari 或 Firefox，需支援 WebGL 與 ES6。

## 授權

本專案內容可自由用於教育與教學用途。
