# HowGo 好行
【2026臺北秋季程式設計節-城市通微服務大黑客松】第三名得獎團隊：報報王

> **不只是找到目的地，而是找到真正適合自己的路線。<br>
> 整合室內外通行圖資、室內建圖與跨樓層導航，降低移動及資訊取得的門檻。**

**目錄**

1. [專案簡介](#1-專案簡介--project-overview)
2. [系統架構](#2-系統架構--system-architecture)
3. [安裝與執行方式](#3-安裝與執行方式--installation--run)
4. [功能說明](#4-功能說明--features)
5. [致謝](#5-致謝--acknowledgments)
6. [AI Usage Declaration](#ai-usage-declaration)

## 1. 專案簡介 / Project Overview

### 專案目的與想解決的問題

**好行 HowGo** 是以通用與包容設計為目標的導航服務。對行動能力受限的使用者而言，最短的路線，不一定是能夠通行的路線；走到建築物門口，也不代表已經抵達真正的目的地。

我們關注的使用者包含輪椅使用者、高齡者、孕婦、暫時受傷的人、推嬰兒車或攜帶大型行李的旅客，以及面對語言障礙、資訊使用障礙的使用者。這些需求可能是長期、暫時或因情境而產生，每個人都可能需要更適合自己的導航資訊。

本專案聚焦兩個問題。

- **找到適合自身條件的路線**：整合人行道、騎樓、坡道、行人穿越道及設施資訊，提供最短距離、平衡與無障礙三種室外路線，讓使用者理解差異後選擇。
- **降低室內建圖與導航的導入門檻**：提供平面圖與 POI 建置、Wi-Fi／地磁建圖及定位驗證工具，讓導航服務能從室外入口延伸到館內目的地。

目前以 **臺北市立大學天母體育館 1F、2F** 為室內示範場域，串連「尋找附近無障礙停車格 → 室外導航至場館 → 進入室內地圖 → 跨樓層前往觀眾席」的完整流程。

| 目標使用者 | 主要需求 | 適合的路線條件 |
| --- | --- | --- |
| 輪椅使用者 | 避免階梯、陡坡與狹窄通道 | 無階梯、較平緩、通道較寬，跨樓層使用電梯 |
| 長者 | 減少體力負擔及跌倒風險 | 較平緩、減少繞行，跨樓層優先考慮電梯 |
| 孕婦 | 避免過度費力與長距離繞行 | 較平緩、路線較短，跨樓層優先考慮電梯 |
| 推行李箱或嬰兒車的使用者 | 減少搬運與不平整路面的影響 | 無階梯、平順通道；可自行評估是否接受短階梯換取較少繞行 |
| 暫時腳受傷者 | 降低上下樓梯與長距離步行負擔 | 無階梯、減少繞行，跨樓層優先考慮電梯 |
| 語言障礙使用者 | 理解搜尋、設施及導航操作 | 繁體中文／英文介面與清楚的導航提示 |
| 資訊使用弱勢使用者 | 理解搜尋、設施及導航操作 | 簡化版功能與使用者介面 |

### 核心功能摘要

- **🗺️ 三種室外路線比較**：同一組起終點可比較「最短距離／平衡／無障礙」三種路線的時間、距離與沿途條件。
- **📍 地點搜尋與逐步導航**：支援目前位置、地圖選點、地點與地址搜尋；導航時提示轉彎、穿越道、騎樓側別與沿途設施。
- **♿ 通行設施圖層**：斜坡道、人行道通行分級、行穿線、整平騎樓、無障礙電梯與廁所、友善店家、身障停車格等圖層。
- **🏟️ 室內跨樓層導航**：瀏覽館內設施並導航到指定目的地（例如「二樓藍區第一排」），無障礙路線跨樓層一律使用電梯。
- **🧭 Wi-Fi 與地磁混合定位**：在沒有 GPS 的室內，融合 Wi-Fi 指紋、地磁特徵、計步與氣壓計推估位置與樓層，不需額外架設定位硬體。
- **🛠️ 室內建圖與定位驗證工具**：管理端提供平面圖與 POI 建置、手機場勘建圖、定位效果驗證，讓其他公共場館也能複製導入。
- **🌐 友善模式與雙語介面**：高對比、大字體、簡化流程的友善模式，以及繁體中文／英文介面。

### 系統介面與實際操作展示

#### 系統介面

##### 一般模式

<table>
  <tr>
    <td align="center" width="33%">
      <img src="系統照片/一般模式/Screenshot_20261108-132841.png" width="260" alt="一般模式主地圖與地點資訊"><br>
      <sub>一般模式主地圖與地點資訊</sub>
    </td>
    <td align="center" width="33%">
      <img src="系統照片/一般模式/Screenshot_20261108-133012.png" width="260" alt="三種路線比較"><br>
      <sub>三種路線比較</sub>
    </td>
    <td align="center" width="33%">
      <img src="系統照片/一般模式/Screenshot_20261108-133259.png" width="260" alt="室外即時導航"><br>
      <sub>室外即時導航</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="系統照片/一般模式/Screenshot_20261108-133439.png" width="260" alt="室內目的地與無障礙路線設定"><br>
      <sub>室內目的地與無障礙路線設定</sub>
    </td>
    <td align="center" width="33%">
      <img src="系統照片/一般模式/Screenshot_20261108-133445.png" width="260" alt="室內逐步導航"><br>
      <sub>室內逐步導航</sub>
    </td>
    <td width="33%"></td>
  </tr>
</table>

##### 友善模式

<table>
  <tr>
    <td align="center" width="33%">
      <img src="系統照片/友善模式/Screenshot_20261108-133550.png" width="260" alt="友善模式目的地輸入"><br>
      <sub>友善模式目的地輸入</sub>
    </td>
    <td align="center" width="33%">
      <img src="系統照片/友善模式/Screenshot_20261108-133613.png" width="260" alt="大字體轉向提示"><br>
      <sub>大字體轉向提示</sub>
    </td>
    <td align="center" width="33%">
      <img src="系統照片/友善模式/Screenshot_20261108-133619.png" width="260" alt="高對比地圖導航"><br>
      <sub>高對比地圖導航</sub>
    </td>
  </tr>
</table>

##### 室內建圖管理

<table>
  <tr>
    <td align="center" width="33%">
      <img src="系統照片/室內建圖管理/Screenshot_20261108-133639.png" width="260" alt="樓層平面圖管理"><br>
      <sub>樓層平面圖管理</sub>
    </td>
    <td align="center" width="33%">
      <img src="系統照片/室內建圖管理/Screenshot_20261108-133642.png" width="260" alt="POI 建置與管理"><br>
      <sub>POI 建置與管理</sub>
    </td>
    <td align="center" width="33%">
      <img src="系統照片/室內建圖管理/Screenshot_20261108-133706.png" width="260" alt="Wi-Fi 與地磁建圖檢視"><br>
      <sub>Wi-Fi／地磁建圖檢視</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="系統照片/室內建圖管理/Screenshot_20261108-133711.png" width="260" alt="場勘掃描與路線建立"><br>
      <sub>場勘掃描與路線建立</sub>
    </td>
    <td width="33%"></td>
    <td width="33%"></td>
  </tr>
</table>

#### 實際導航操作影片

##### 系統操作展示

https://github.com/user-attachments/assets/b6ad907d-5bcc-4a04-aa7f-16ca539002c1

##### 現場展示

https://github.com/user-attachments/assets/0275e47d-fbb7-4ba7-a0f0-919ece28094b

## 2. 系統架構 / System Architecture

### 系統架構圖

```mermaid
flowchart TB
    subgraph TP["台北通 App"]
        WV["WebView"]
        Bridge["原生橋接 flutterObject<br/>定位・Wi-Fi 掃描<br/>IMU・氣壓計"]
    end

    subgraph FE["HowGo 主介面 · Nuxt"]
        Outdoor["室外地圖與導航<br/>搜尋・圖層・三種路線比較"]
        Indoor["室內導航（延後載入）<br/>Dijkstra 算路<br/>粒子濾波定位"]
    end

    subgraph AD["場館管理端 · Vite"]
        Admin["平面圖／POI 編輯<br/>場勘錄製・建圖<br/>定位驗證"]
    end

    subgraph BE["HowGo 後端 · FastAPI"]
        API["室外 API /v1<br/>地點・設施・路線評估"]
        IAPI["室內 API /v1/indoor<br/>場館資料・場勘上傳・建圖"]
        DB[("SQLite<br/>設施空間索引・地點搜尋")]
        Snap[("通行資料快照<br/>人行道・穿越道・坡度")]
        Venue[("室內場館資料<br/>GeoJSON・定位特徵地圖")]
        Tools["Python 建圖工具"]
    end

    subgraph EXT["外部服務"]
        ORS["openrouteservice<br/>步行／輪椅路網"]
        Tiles["OpenFreeMap 向量底圖<br/>OSM raster 備援"]
    end

    WV --> Outdoor
    Outdoor -- 抵達場館 --> Indoor
    Bridge -. 定位 .-> Outdoor
    Bridge -. 感測資料 .-> Indoor
    Bridge -. 場勘感測 .-> Admin

    Outdoor -- "/api" --> API
    Indoor -- "/api" --> IAPI
    Admin -- "/api" --> IAPI
    Outdoor --> Tiles

    API --> DB
    API --> Snap
    API -- HTTP --> ORS
    IAPI --> Venue
    IAPI -- 執行 --> Tools
    Tools --> Venue
```

- **前端**：使用者在台北通 App 的 WebView（或一般瀏覽器）開啟 HowGo 主介面。室內導航是主介面內延後載入的元件，進入場館時才下載；室內算路與定位都在手機端完成。
- **台北通原生橋接**：WebView 透過 `flutterObject` 向台北通 App 取得定位、Wi-Fi 掃描、加速度計／陀螺儀／磁力計與氣壓計資料，供室外定位、室內定位與場勘使用。在一般瀏覽器中則改用瀏覽器定位。
- **後端**：主介面與管理端都經同網域的 `/api` 代理呼叫 FastAPI。室外由 FastAPI 查詢設施與通行資料、呼叫 ORS 取得候選路線並評估排序；室內 API 提供場館資料、接收場勘紀錄，並在後端執行 Python 建圖工具。
- **外部服務**：ORS 是獨立的 Java 路由服務，以 OSM 建立一般步行與輪椅路網；底圖使用 OpenFreeMap 向量圖磚，初始化失敗時改用 OSM raster 圖磚。

### 資料準備流程

**室外：開放資料匯入**

```mermaid
flowchart LR
    Gov["市府開放資料快照<br/>輪行臺北・捷運・公廁<br/>騎樓・停車格"] --> Imp["資料清理與合併"] --> FDB[("設施 SQLite<br/>R*Tree 空間索引")]
    OSM["OSM 快照<br/>地點・地址"] --> Pl["建立搜尋索引"] --> PDB[("地點搜尋 SQLite<br/>FTS5")]
    OSM2["OSM 快照<br/>穿越道・坡度"] --> Snap[("通行資料快照")]
    PBF["OSM PBF<br/>（Geofabrik）"] --> Graph["ORS 建立<br/>步行／輪椅路網"]
```

**室內：場館建圖**

```mermaid
flowchart LR
    Plan["工程平面圖<br/>現場照片"] --> Author["樓層、牆面、POI<br/>與室內路網"]
    Author --> Survey["手機場勘錄製<br/>Wi-Fi・地磁・計步"]
    Survey --> Build["建圖腳本"]
    Build --> FP[("Wi-Fi 指紋<br/>地磁特徵地圖")]
    FP --> Eval["定位驗證與回放"]
```

室外資料在部署前一次性匯入，執行時只讀取本機資料庫與快照，不依賴即時呼叫市府 API。室內建圖則可由場館管理者透過管理端反覆進行：調整平面圖與 POI、補充場勘、重新建圖並驗證定位效果。

### 專案目錄

```text
townpass2026-HowGo/
├── frontend/                  # Nuxt 主介面（室外導航），並嵌入室內導航元件
├── backend/
│   ├── rollx/                 # FastAPI、資料匯入、地點搜尋、路線評估、室內 API
│   ├── data/source/           # 市府與 OSM 資料快照
│   └── tests/                 # 後端測試
├── indoor/
│   ├── indoor-nav/            # 室內導航與定位原始碼、場館管理端、測試
│   ├── mapdata/               # 場館圖資、場勘資料及建圖工具
│   └── ref/                   # 原始樓層平面圖與現場照片
└── .ors/                      # 本機 ORS、Java 與路網（未納入 Git）
```

### 使用到的主要技術堆疊（Tech Stack）

| 類別 | 技術／版本 | 說明 |
| --- | --- | --- |
| 主前端 | Nuxt 4、Vue 3、TypeScript | 以客戶端模式執行，提供地圖、搜尋、路線比較及導航介面 |
| 室外地圖 | MapLibre GL JS 5、OpenFreeMap、OSM | 向量底圖、GeoJSON 圖層與路線繪製 |
| 室內前端／管理端 | Vue 3、Vite、MapLibre GL JS 6 | 場館地圖、樓層操作、管理及場勘介面 |
| 後端 API | Python、FastAPI、Uvicorn、HTTPX | 本機資料服務、ORS 呼叫與候選評估 |
| 空間運算 | Shapely | 路線與人行道、坡段等圖資的幾何比對 |
| 資料儲存與搜尋 | SQLite、R*Tree、FTS5、雙字索引 | 設施視窗查詢、中文地點與地址搜尋 |
| 室外路由 | openrouteservice 9.10.0、Java 21 | 使用 OSM 建置一般步行與輪椅路網 |
| 室內算路 | TypeScript、Dijkstra | 依場館路網及通行限制規劃路線 |
| 室內定位 | 計步（PDR）、地磁、Wi-Fi 指紋、粒子濾波、氣壓計 | 融合裝置可用的感測資料，推估位置及樓層 |
| 資料處理 | NumPy、Pillow、GeoJSON、JSON／gzip | 場館建圖、資料清理與固定快照 |
| 套件與環境 | 主前端 pnpm 10、室內套件 npm、Python venv | 各套件依鎖檔及 requirements 安裝 |

## 3. 安裝與執行方式 / Installation & Run

### 本地端執行方式

以下以 macOS／Linux 為例。請準備 **Node.js 24 LTS、pnpm 10、Python 3.11 以上、Java 21**，並確認 Python 所使用的 SQLite 支援 FTS5 與 R*Tree。長時間運行的服務請各開一個終端機，每個步驟都從專案根目錄開始。

**1. 取得專案**

```sh
git clone https://github.com/taipei-doit/townpass2026-HowGo
cd townpass2026-HowGo
```

**2. 安裝室內元件與管理端依賴**

主介面會直接引用 `indoor/indoor-nav` 的原始碼，因此即使不使用管理端也需要安裝。

```sh
cd indoor/indoor-nav
npm ci
```

**3. 建立 Python 環境、匯入資料並啟動 API**

```sh
cd backend
python3 -m venv .venv
source .venv/bin/activate        # Windows：.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m rollx.import_facilities
python -m rollx.places
python -m uvicorn rollx.main:app --reload --port 8000
```

匯入指令使用 `backend/data/source/` 的資料快照，已建立過資料庫時可略過。地點搜尋若出現 `PLACES_UNAVAILABLE` 或索引版本不相容，請重新執行 `python -m rollx.places`。

**4. 準備並啟動 ORS**

`.ors/` 未納入 Git，需另行準備 ORS 9.10.0 JAR、Java 21，以及涵蓋服務範圍的 OSM PBF（可由 [Geofabrik](https://download.geofabrik.de/asia/taiwan.html) 下載）。建立 `.ors/ors-config.yml`，並將路徑對應到實際檔案。

```yaml
ors:
  engine:
    profile_default:
      graph_path: ./graphs
      build:
        source_file: ./taipei.osm.pbf
        elevation: false
    profiles:
      driving-car:
        enabled: false
      foot-walking:
        enabled: true
      wheelchair:
        enabled: true
```

```sh
cd .ors
java -Xmx2g -jar ors.jar --server.address=127.0.0.1 --server.port=8080
```

也可透過 `ORS_BASE_URL` 指向已啟用這兩種 profile 的 ORS。室內算路不依賴 ORS。完整設定請參考 [ORS 自架文件](https://giscience.github.io/openrouteservice/run-instance/)。

**5. 啟動 HowGo 主介面**

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

開啟 `http://localhost:3000`；加上 `?indoor=tianmu` 可直接進入天母體育館室內導航。

**6. 啟動場館管理端（需要建圖或驗證時）**

```sh
cd indoor/indoor-nav
npm run dev
```

開啟 `http://localhost:5174/admin.html`。

**7. 執行測試（選用）**

```sh
(cd backend && python -m pytest)            # 後端（需在 venv 中另行 pip install pytest）
(cd indoor/indoor-nav && npm test)          # 室內導航與定位
(cd frontend && pnpm typecheck)             # 主介面型別檢查
```

### 需要設定的環境參數（.env example）

主前端可在 `frontend/.env` 設定：

```dotenv
ROLLX_API_TARGET=http://127.0.0.1:8000
NUXT_PUBLIC_TILE_URL=https://tile.openstreetmap.org/{z}/{x}/{y}.png
```

後端與管理端不會自動讀取 `.env` 檔，請在啟動前於終端機設定環境變數：

```sh
export ORS_BASE_URL='http://127.0.0.1:8080/ors'      # 啟動 Uvicorn 前
export HOWGO_API_TARGET='http://127.0.0.1:8000'      # 啟動管理端 Vite 前
```

| 參數 | 使用位置 | 說明 |
| --- | --- | --- |
| `ROLLX_API_TARGET` | 主前端 | Nuxt 開發代理的 FastAPI 位址 |
| `NUXT_PUBLIC_TILE_URL` | 主前端 | 向量底圖初始化失敗時的 raster 備援圖磚 |
| `ORS_BASE_URL` | 後端 | ORS 根路徑，預設包含 `/ors` |
| `ORS_API_KEY` | 後端 | 視 ORS 服務需求設定 |
| `ROLLX_DB_PATH` | 後端 | 設施 SQLite 路徑 |
| `HOWGO_INDOOR_MAPDATA` | 後端 | 室內場館資料根目錄（預設 `indoor/mapdata`） |
| `HOWGO_INDOOR_PYTHON` | 後端 | 執行建圖工具使用的 Python |
| `HOWGO_API_TARGET` | 管理端 | Vite 開發代理的 FastAPI 位址 |

> **定位注意事項**：瀏覽器定位需要使用者授權及 HTTPS 安全來源，手機以區網 HTTP 測試時可能無法定位，請改用 HTTPS 或台北通 WebView。室內感測定位需要台北通原生橋接；iOS 無法掃描 Wi-Fi，改以地磁與計步定位。

## 4. 功能說明 / Features

| 功能編號 | 功能名稱 | 功能說明 | 使用資料／技術 |
| --- | --- | --- | --- |
| F01 | 地圖探索與圖層篩選 | 以地圖為主，依需求顯示設施及通行空間，點選查看資料 | MapLibre、OpenFreeMap、市府資料快照 |
| F02 | 起終點設定 | 支援目前位置、地圖選點、地點與地址搜尋 | 瀏覽器／台北通定位、SQLite FTS5 |
| F03 | 三種路線比較 | 比較最短距離、平衡與無障礙路線的時間、距離與沿途條件 | ORS、FastAPI、通行資料 |
| F04 | 室外導航 | 依位置進度提示直行、轉彎、穿越道、騎樓側別和設施 | ORS 幾何、指令整併、空間比對 |
| F05 | 路線與設施高亮 | 依選取路段區分路線、人行道及相關坡道等設施 | GeoJSON、MapLibre 圖層 |
| F06 | 身障停車格查詢 | 顯示身心障礙專用格位，可直接設為起點或終點 | 臺北市路邊停車格位資料 |
| F07 | 室內地點與跨樓層導航 | 瀏覽館內設施、前往二樓藍區等目的地，無障礙跨層使用電梯 | 團隊建置場館圖資、Dijkstra |
| F08 | 室內感測定位 | 融合計步、地磁、Wi-Fi 與氣壓資料，更新位置與樓層 | 粒子濾波、台北通感測橋接 |
| F09 | 場館管理及定位驗證 | 平面圖與 POI 建置、Wi-Fi／地磁建圖、定位效果驗證 | 管理端、FastAPI、Python 建圖工具 |
| F10 | 友善模式與雙語 | 高對比、大字體及簡化流程；介面支援繁體中文與英文 | Vue 語系機制、語言偏好保存 |

### 三種路線如何選擇

ORS 依 OSM 路網產生候選路線，**HowGo 後端再以市府通行資料篩選與評分**，選出各模式的路線。不同模式可能選中同一條路線。

| 模式 | 適合對象 | 篩選方式 |
| --- | --- | --- |
| 最短距離 | 一般步行者 | 使用一般步行路網，選擇預估時間最短的候選 |
| 平衡 | 推嬰兒車、拉行李、長者 | 排除過窄人行道與陡坡；最多接受一段 8 公尺以內的短階梯，並考量人行道覆蓋與繞路成本 |
| 無障礙 | 輪椅使用者 | 使用輪椅路網，避開所有階梯、坡度超過 4% 與寬度不足 0.9 公尺的路段 |

地圖上的人行道依來源寬度分為 🟢 **可行（≥ 1.5 公尺）**、🟡 **勉強可行（0.9～1.5 公尺）**、🔴 **不可行（< 0.9 公尺）**，缺少寬度資料則標示為待確認。分級依開放資料推估，未包含臨時障礙物等現場狀況。

<details>
<summary><b>路線候選來源與評分公式（點擊展開）</b></summary>

<br>

| 模式 | ORS 候選來源 | HowGo 的限制與選擇方式 |
| --- | --- | --- |
| 最短距離 `fastest` | `foot-walking`，比較 `fastest` 與補充的 `shortest` 候選 | 可經階梯及坡段，以 ORS 預估秒數排序 |
| 平衡 `balanced` | `foot-walking` 的 `recommended` 替代候選，再補 `shortest` | 排除過窄人行道、已知坡度達 8% 或 `steep` 坡段；最多接受一段總長不超過 8 公尺的階梯，缺少階梯資料的候選淘汰；通過後依繞路、人行道、階梯與坡段評分 |
| 無障礙 `accessible` | `wheelchair` 的 `recommended` 替代候選 | ORS 設定避開階梯、最大坡度 4%、最小寬度 0.9 公尺；後端另排除已知階梯、過窄人行道及路線比對到的已知坡段 |

候選評分如下，分數越低越優先，同分時比較 ORS 預估時間。

| 模式 | 評分公式 |
| --- | --- |
| 最短距離 | `ORS 預估秒數` |
| 平衡 | `d / d_min − 0.22 × G − 0.10 × F + 0.015 × S + 0.04 × I` |
| 無障礙 | `d − 0.55 × G − 0.20 × F` |

- `d`：候選距離（公尺）；`d_min`：該輪候選最短距離
- `G`、`F`：可行、勉強可行人行道的覆蓋比例（0～1）
- `S`：階梯總長（公尺）；`I`：比對到的已知坡段筆數

**找不到合格路線時**：平衡模式會先改為全面避開階梯；平衡與無障礙仍無合格結果時，後端會把被淘汰候選上的障礙轉成避讓區域，最多重算兩輪。個別模式失敗不影響其他模式。

**起終點吸附**：選點會先在 50 公尺內尋找路網接點，失敗時擴大到 120 公尺重試，偏移超過 50 公尺時會在介面上標示。時間與距離以路網接點之間計算。

</details>

### 使用資料集與來源

本服務整合市府開放資料、OSM 路網與搜尋資料，以及團隊自行建置的室內場館資料，涵蓋超過 10 種通行相關圖資。

| 資料集／來源 | 提供者 | 使用方式 |
| --- | --- | --- |
| [輪行臺北設施資料](https://data.taipei/dataset/detail?id=2b58f15a-dec6-4b9d-91be-4eaccfda5ae7) | 臺北市政府交通局 | 斜坡道、無障礙電梯、公園、出入口、友善店家、廁所、人行道、標線型人行道、行穿線、身障設施、停車與站點等圖層及坡度紀錄 |
| [臺北捷運車站出入口無障礙電梯、無障礙坡道 GPS 座標](https://data.taipei/dataset/detail?id=0a3bb422-9eb5-459b-a9d4-138456516183) | 臺北大眾捷運股份有限公司 | 補充捷運出入口電梯及坡道 |
| [臺北市公廁點位資訊](https://data.taipei/dataset/detail?id=ca205b54-a06f-4d84-894c-d6ab5079ce79) | 臺北市政府環保局 | 無障礙廁座數大於 0 的點位匯入無障礙廁所圖層 |
| [臺北市騎樓整平工程完成路段表](https://data.taipei/dataset/detail?id=09504c47-7349-4cab-9ce6-db30f32a392e) | 臺北市都發局建管處 | 整平騎樓圖層及導航時的側別指引 |
| [臺北市路邊停車格位](https://data.taipei/dataset/detail?id=5a911ea5-1694-4301-808e-e1780d971611) | 臺北市交通局停管處 | 篩選身心障礙專用格位（代碼 03、04、18），提供圖層及起終點設定 |
| [OpenStreetMap 臺灣資料／Geofabrik](https://download.geofabrik.de/asia/taiwan.html) | OSM 貢獻者；Geofabrik 提供下載 | ORS 路網、地點與地址搜尋、穿越道及坡度資料 |
| [天母體育館場館圖資](https://pe.utaipei.edu.tw/p/405-1020-29708,c4359.php) | 團隊依北市大公告工程平面圖與現場照片製作 | 室內樓層、牆面、POI、路網及定位特徵地圖，存放於 `indoor/mapdata/data/tianmu/` |
| [OpenFreeMap](https://openfreemap.org/) | OpenFreeMap 與相關開放圖資專案 | 線上向量底圖 |

<details>
<summary><b>輪行臺北涵蓋的設施類型（點擊展開）</b></summary>

<br>

1 斜坡道、3 路外停車場無障礙電梯、4 公園、7 捷運站出入口及公園無障礙出入口、8 友善店家、9 無障礙廁所、11 人行道、12 標線型人行道、13 行穿線、14 身障設施、15 路邊停車場、16 路邊停車格、18 公車站、20 捷運站。

無障礙廁所另以公廁資料補充；公車與捷運站點目前提供查詢，尚未納入大眾運輸算路。

</details>

## 5. 致謝 / Acknowledgments

感謝臺北市政府各局處提供的開放資料，以及 OpenStreetMap 貢獻者，讓通行環境與設施資訊得以整合。

本專案亦使用下列開放原始碼及開放圖資工具：

- [Nuxt](https://nuxt.com/)、[Vue](https://vuejs.org/)、[Vite](https://vite.dev/)、[TypeScript](https://www.typescriptlang.org/)：前端開發基礎。
- [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js)、[OpenFreeMap](https://openfreemap.org/)、[OpenMapTiles](https://openmaptiles.org/)：地圖呈現與底圖。
- [openrouteservice](https://github.com/GIScience/openrouteservice)：一般步行及輪椅路網計算。
- [FastAPI](https://fastapi.tiangolo.com/)、[Uvicorn](https://www.uvicorn.org/)、[HTTPX](https://www.python-httpx.org/)、[Shapely](https://shapely.readthedocs.io/)、[SQLite](https://www.sqlite.org/)：API、空間計算與資料儲存。
- [NumPy](https://numpy.org/)、[Pillow](https://python-pillow.github.io/)、[Vitest](https://vitest.dev/)：資料處理、室內建圖與測試。

OSM 資料依 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 使用，地圖保留 [OSM 署名](https://www.openstreetmap.org/copyright) 及底圖要求的署名；使用 OSM 公共 raster 圖磚時遵守其 [圖磚使用政策](https://operations.osmfoundation.org/policies/tiles/)。

<br>

# AI Usage Declaration

## 1. AI 模型

- ChatGPT：GPT-6.1 Astra / Sol
- Claude：Claude Opus 5.5

## 2. 使用範圍

### 程式碼產生

AI 協助產生與重構部分程式碼，包含主介面的地圖圖層與導航元件、後端路線候選評估與資料匯入流程、室內導航的路網算路與定位演算法（計步、地磁、Wi-Fi 指紋與粒子濾波），以及管理端的建圖與驗證工具。系統架構、路線篩選規則、門檻設定與場館圖資由團隊決定，AI 產生的程式碼皆經團隊審閱、修改並測試後才合併。

### 文字生成

AI 協助整理開發規格、技術說明、README、介面文案與英文語系文字。道路、地址及設施名稱以資料來源為準。

## 3. AI 產生內容如何被驗證或修改

- **程式檢查**：執行前端型別檢查與建置、室內導航單元測試及後端測試。
- **路線比對**：以相同起終點比較三種模式，檢查候選篩選、評分、地圖幾何與導航指令是否一致。
- **介面測試**：在不同螢幕寬度及中英文介面下操作搜尋、路線選擇、導航與室內功能。
- **場域驗證**：於天母體育館實地場勘與走測，比對室內設施位置並評估定位表現。
