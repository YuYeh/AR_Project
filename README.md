# WebAR Interactive Showcase — Danboard Story & AR Shooting Game

![WebAR](https://img.shields.io/badge/WebAR-AR.js%20v1.5.1-0ea5e9?style=flat-square)
![Three.js](https://img.shields.io/badge/3D%20Engine-Three.js%20%2F%20WebGL-6366f1?style=flat-square)
![JavaScript](https://img.shields.io/badge/Language-Vanilla%20JS%20(ES6)-f59e0b?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-64748b?style=flat-square)

> **大學專題作品集｜免安裝 App 的網頁擴增實境（WebAR）互動應用**  
> 基於 **AR.js（JSARToolKit5）** 與 **Three.js（WebGL）** 開發，結合 3D 程式建模、物理拋物線碰撞、AI 尋路轉向、雙圖卡空間座標轉換與六角網格系統。

---

## 核心作品

### 1. Danboard Story

結合實體繪本圖卡與 WebAR 的 3D 互動投籃應用，掃描圖卡即可在真實桌面上生成具即時陰影的阿楞角色與籃球場，支援**靜態故事場景**與**觸控蓄力投籃互動**兩種體驗。

| 互動投籃（Play Basketball 2.0） | 定格投籃與陰影（By Marker Basketball） |
| :---: | :---: |
| <img src="assets/previews/danboard-play.jpg" width="420" alt="Danboard Story Play Basketball AR Preview" /> | <img src="assets/previews/danboard-pose.jpg" width="420" alt="Danboard Story Pose AR Preview" /> |

| 項目 | 說明 |
| :--- | :--- |
| **主要版本** | [`DanboardStory(final).html`](apps/danboard/DanboardStory%28final%29.html)（雙圖卡整合）· [`danboardStoryPlayBasketball_2.0.html`](apps/danboard/danboardStoryPlayBasketball_2.0.html)（互動投籃）· [`danboardStoryByMarkerBasketball.html`](apps/danboard/danboardStoryByMarkerBasketball.html)（定格場景） |
| **圖卡與素材** | `basketball.patt` / `markerPlay.patt` · [DanboardPlay.pdf](docs/marker-print/pattern-file/DanboardPlay.pdf) · [DanboardStory.pdf](docs/marker-print/pattern-file/DanboardStory.pdf) · [Demo GIF](assets/gifs/5.gif) |

**技術重點**：
- **程式化 3D 關節建模**：以 Three.js 幾何體與貼圖組裝具父子關節階層的阿楞角色，走路與投籃時四肢與裙擺連動擺動，並透過透明 `ShadowMaterial` 平面呈現即時陰影。
- **拋物線物理與 3D 碰撞**：依目標距離與高度差解析求解初速 $v_0 = \sqrt{\frac{g d^2}{2 \cos^2\theta \,(d\tan\theta - \Delta y)}}$，實作籃球與籃板平面、圓環籃框（Torus）及地面的反彈物理。
- **HUD 蓄力介面與 AI 尋路**：以獨立正交相機（`sceneHUD`）繪製觸控按鈕與蓄力條，並於投籃後透過 Steering Behavior 讓角色自動移動至下一隨機點並面向籃框。
- **圖卡邊框調校**：於 [`threex-armarkercontrols-ratio08.js`](lib/ar/threex/threex-armarkercontrols-ratio08.js) 調整 `setPattRatio(0.8)` 縮小黑框寬度，兼顧繪本視覺與辨識穩定度。

<details>
<summary>展開 Danboard Story 圖卡預覽</summary>

| 互動投籃 (`markerPlay`) | 定格場景 (`basketball`) |
| :---: | :---: |
| <img src="docs/marker-print/pattern-image/markerPlay.png" width="220" alt="markerPlay marker" /> | <img src="docs/marker-print/pattern-image/basketball-marker.png" width="220" alt="basketball marker" /> |

</details>

---

### 2. AR Shooting Game

設計概念為**雙人跨裝置連線同步的桌面 AR 對戰遊戲**：兩名玩家各自使用手機連線並同時掃描桌面上的紅藍兩張實體圖卡，可自由擺放兩座六角基地的距離與角度，透過觸控拖曳瞄準輪流發射砲彈進行攻防。

<p align="center">
  <img src="assets/previews/shooting-game.jpg" width="660" alt="AR Shooting Game Dual-Marker Preview" />
</p>

| 項目 | 說明 |
| :--- | :--- |
| **主要檔案** | [`apps/shooting-game/ShootingGame.html`](apps/shooting-game/ShootingGame.html) |
| **圖卡與素材** | `patt.hiro`（紅方）+ `patt.kanji`（藍方）· [10x10(hiro_kanjii).pdf](docs/marker-print/pattern-file/10x10%28hiro_kanjii%29.pdf) · [7x7(hiro_kanjii).pdf](docs/marker-print/pattern-file/7x7%28hiro_kanjii%29.pdf) |

**技術重點**：
- **雙圖卡空間座標轉換**：透過 `worldToLocal()` / `localToWorld()` 即時計算兩基地相對距離與方向向量，支援遊玩時動態移動圖卡位置。
- **六角網格座標系統**：實作 Axial（`q, r`）與 Cube（`x + y + z = 0`）座標轉換與四捨五入反查（`Hex.r2toHex()`），在半徑 $N=4$（共 61 格）的基地上計算中心與六鄰格濺射扣血、下沉變色與擴散特效。
- **HUD 扇形瞄準與雙人回合同步**：於正交介面層提供觸控拖曳瞄準與落點預覽，並透過 Socket.IO（`id_set` / `new_id` / `update_status`）分配玩家陣營與同步雙方回合狀態。

<details>
<summary>展開 Hiro 圖卡預覽（雙圖卡完整版見上方 PDF）</summary>

<img src="docs/marker-print/pattern-image/pattern-hiro.png" width="220" alt="Hiro marker" />

</details>

---

## 前期技術實驗

[`experiments/`](experiments/) 保留了開發過程中的技術驗證頁面：

| 類別 | 檔案 | 說明 |
| :--- | :--- | :--- |
| **雙圖卡距離校正** | [`DistanceTest.html`](experiments/DistanceTest.html) | 實測 Hiro 與 Kanji 雙圖卡的 AR 空間距離換算基準 |
| **防抖與邊框測試** | [`carRotating.html`](experiments/carRotating.html)、[`carRotatingByMarker-one-2.html`](experiments/carRotatingByMarker-one-2.html) | 測試 `ArSmoothedControls` 平滑插值與黑框比例 0.8 |
| **圖卡對比度與 3D 字體** | [`nametag-testBySunColor.html`](experiments/nametag-testBySunColor.html)、[`nametag-testBySunGrayscale.html`](experiments/nametag-testBySunGrayscale.html) | 比較彩色／灰階圖卡辨識效果與 `FontLoader` 3D 文字 |
| **布料物理與模型測試** | [`basketballNet.html`](experiments/basketballNet.html)、[`webgl_animation_cloth.html`](experiments/webgl_animation_cloth.html)、[`toaster.html`](experiments/toaster.html) | 質點彈簧籃網物理模擬與 3D 模型貼圖測試 |

---

## 專案目錄結構

```text
AR_Project/
├── index.html                          # 作品集首頁入口
├── apps/
│   ├── danboard/                       # Danboard Story 系列
│   └── shooting-game/                  # AR Shooting Game
├── experiments/                        # 前期技術實驗頁面
├── lib/                                # AR.js、Three.js 與自製 3D 元件
├── assets/                             # 相機參數、.patt 圖卡、字型、貼圖與預覽圖
└── docs/                               # 圖卡列印檔與 QR Code
```

## 授權聲明

本專案自製程式碼與包含之 `lib/ar/`（AR.js / JSARToolKit5 / THREEx）皆採 **MIT License**，詳見 [`LICENSE.txt`](LICENSE.txt)。
