WarThunder-Flight-Assistant
# 簡介

一套專為《戰爭雷霆》（War Thunder）空戰玩家打造的輕量級開源輔助與賽後分析工具組，透過一般網路攝影機即可實現 6DoF AI 頭部追蹤，並結合官方本機遙測介面提供航空級透明 HUD、戰術小地圖、黑盒子自動錄影與賽後 Tacview 風格能量復盤。

## 預覽

> - **透明無邊框航空 HUD**：`![HUD Preview](docs/hud_preview.png)`
> - **黑盒子與離線復盤分析器**：`![Replay Preview](docs/replay_preview.png)`

---

## 核心模組與功能 | Features

1. **AI 頭部追蹤器 (`wt_head_tracker.py`)**
   - 僅需一般 Webcam，透過 Google MediaPipe 臉部網格模型即時解算頭部姿態並透過 UDP (`127.0.0.1:4242`) 串流至 OpenTrack。
   - 啟動時自動偵測並喚起本機 OpenTrack。
2. **60+ FPS 透明雙版本航空 HUD (`flight_hud.py`)**
   - 無邊框全透明滑鼠穿透設計，航空螢光綠高對比描邊，支援俯仰梯（Pitch Ladder）與滾動高度/空速尺規。
   - 辨識機型時代並切換數據：**二戰螺旋槳版**（槳距、進氣壓力、油水溫過熱警告）vs **現代噴射機版**（後燃器狀態、角速度、剩餘燃油時間）。
   - 60fps有簡單使用插偵，讀取port8111速度本身沒辦法跑到60fps，但看著爽也很重要。
3. **獨立戰術小地圖 (`tactical_map.py`)**
   - 支援自由縮放、航向預測向量線與自動戰區網格報位（Grid Callout）。
4. **戰局黑盒子自動錄影器 (`wt_blackbox.py`)**
   - 採用 Windows Graphics Capture (WGC) GPU 背景擷取，自動偵測起飛與陣亡/墜毀，保存過去 3 分鐘的 1080p 30fps畫面與同步遙測數據（`.mp4` + `.json`）。
   - 畫質偵率再調高會把你各位的硬碟幹碎。
5. **離線復盤分析器 (`wt_replay_viewer.py`)**
   - 載入黑盒子錄影進行賽後復盤，即時繪製比能（Specific Energy \(E_s\)）變化曲線、過載（G-Load）與周邊威脅距離分析。

---

## 安全與合規聲明 | Anti-Cheat Compliance

**本工具 100% 遵守 Gaijin Entertainment 使用者條款與 BattlEye / EAC 反作弊規範：**
- **零記憶體讀取 / 零注入**：完全不讀取、不修改遊戲記憶體（Memory），不注入任何 DLL 至遊戲進程。
- **純官方公開介面**：所有飛行與地圖數據均來自《戰爭雷霆》內建的官方本機網頁遙測埠（`http://localhost:8111/`）。
- **純影像與標準輸入**：頭部追蹤僅透過標準 `freetrack / UDP` 協定與 OpenTrack 通訊；錄影僅使用 Windows 標準視窗擷取 API。

---

## 快速開始 | Quick Start

### 方式一：一般玩家（免安裝 Python，直接下載執行檔）
1. 前往本專案右側的 **[Releases](../../releases)** 頁面，下載最新版的 `WT_Flight_Suite_v1.0.zip` 並解壓縮。
2. 若要使用頭部追蹤功能，請先安裝開源軟體 **[OpenTrack](https://github.com)**，並依下方說明完成一次設定。
3. 啟動《戰爭雷霆》，依需求雙擊執行對應的 `.exe` 工具即可。

### 方式二：開發者（從 Python 原始碼執行）
```bash
# 1. 下載專案
git clone https://github.com
cd WarThunder-Flight-Assistant

# 2. 建立虛擬環境並安裝依賴套件
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

# 3. 執行單一模組（以黑盒子為例）
python wt_blackbox.py
```

---

## OpenTrack 設定教學（僅首次需要）

1. 開啟 **OpenTrack**，將三個主要下拉選單設定如下：
   - **Input（輸入）**：選擇 `UDP over network`（點擊右側小槌子圖示，確認 Port 為 `4242`）
   - **Output（輸出）**：選擇 `freetrack 2.0 Enhanced`
   - **Filter（濾波）**：建議選擇 `Accela`
2. 點擊 **Options（選項）** → **Shortcuts（快捷鍵）**，設定一組 **Center（視角歸零）** 熱鍵（例如 `C`）。
3. 點擊 **Start**（之後啟動 `WT_Head_Tracker.exe` 時會自動開啟 OpenTrack）。

---

## 快捷鍵與操作說明 | Controls

- **黑盒子膠囊介面 (`wt_blackbox.py`)**：
  - `左鍵按住拖曳`:自由移動懸浮狀態條位置
  - `支援手動存檔`:立即將過去 3 分鐘緩衝保存為復盤檔（存放於 `WT_Replays/`）
  - `點擊X`:安全關閉錄影器
  - `死亡自動存檔`:死亡時自動將過去3分鐘緩衝影像保存
- **復盤分析器 (`wt_replay_viewer.py`)**：
  - `Space`：播放 / 暫停 | `← / →`：逐幀微調 | `ESC`：離開

---

## 授權條款與免責聲明 | License & Disclaimer

本專案原始碼採用MIT License開源釋出。
本專案為玩家社群開發之獨立開源輔助工具，與 Gaijin Entertainment 無任何官方關聯。所有功能均基於官方公開之本機網頁遙測埠與標準螢幕擷取介面，嚴格遵守遊戲公平性規範。

## 參考文獻與開源技術致謝 | References & Acknowledgments

本專案之架構設計與實作參考並感謝以下開源專案與官方技術文件：

1. **War Thunder Localhost Web Map & Telemetry API**
   - 《戰爭雷霆》官方內建之本機即時遙測與戰術地圖 HTTP 介面（`http://localhost:8111/`），提供飛行物理狀態（`/state`）、座艙儀表（`/indicators`）與戰術地圖物件（`/map_obj.json`）。
2. **Google MediaPipe Face Landmarker**
   - 採用 [Google MediaPipe](https://developers.google.com/edge/mediapipe/solutions) 臉部網格與 3D 姿態轉換矩陣（Facial Transformation Matrix）技術進行即時 6DoF 頭部追蹤解算（Apache License 2.0）。
3. **OpenTrack Head Tracking Software**
   - 透過標準 UDP 網路協定（Port 4242）與開源頭部追蹤軟體 [OpenTrack](https://github.com/opentrack/opentrack) 對接，並經由 `freetrack 2.0 Enhanced` 協定輸入至遊戲（GPLv3 License）。
4. **Windows Graphics Capture (WGC) & OpenCV**
   - 採用 Windows 10/11 原生視窗擷取 API 與 [OpenCV](https://opencv.org) 實現低延遲背景畫面錄製與離線復盤視覺化分析（Apache License 2.0）。

---
