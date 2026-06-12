# 銀河系 — 我們的家 | The Milky Way

一個單一 HTML 檔案的互動式 3D 銀河系導覽網站，使用 Three.js（WebGL）打造。
以電影般的視覺帶你認識銀河系的結構、拜訪著名深空天體，最後沿著 2.6 萬光年的路飛回地球。

An interactive, cinematic 3D tour of the Milky Way in a single HTML file, built with Three.js.

## ✨ 功能 Features

- **結構導覽 Structure** — 俯視傾斜至側視的教學運鏡，銀暈、核球、銀盤、旋臂等 15 個結構標籤與中英對照資訊卡，附銀河系定位圖
- **天體景點 Sights** — 獵戶座大星雲、昴宿星團、天狼星、參宿四等 7 個著名天體
- **帶我回家 Take Me Home** — 50 秒電影式自動飛行：銀河 → 獵戶臂 → 太陽系 → 藍色彈珠地球
- **尺度標示** — 以光年呈現的發光卡尺（直徑約 10 萬光年）
- 真實銀河結構（兩主臂＋兩小臂＋中央棒＋獵戶支臂，依 Spitzer / Reid et al. 2019 模型簡化）
- NASA Blue Marble 真實地球貼圖、程序化太陽（米粒組織＋周邊減光）
- 中／英介面切換、RWD 響應式、手機觸控支援

## 🚀 使用 Usage

直接開啟 `index.html` 即可（Three.js 與地球貼圖由 CDN 載入）。

Just open `index.html` in a browser.

## 🛠 技術 Tech

- Three.js r160（ES Modules via CDN）
- UnrealBloom 後處理、程序化星系生成（6 萬+ 恆星粒子）
- 銀河／太陽系分層座標系，避免浮點精度問題
- 零建置工具、零相依套件——單一檔案

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
