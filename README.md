# PlateGuard

PlateGuard 是一套社區車輛車牌辨識與通行管理系統。系統提供警衛端圖片上傳辨識介面，以及管理者後台，透過 YOLO、EasyOCR 與 PostgreSQL 車輛資料庫判斷車輛是否可通行。

## 系統畫面

### 警衛端

![警衛端](docs/images/guard-dashboard.png)

### 車牌辨識結果

![辨識結果](docs/images/recognition-result.png)

### 後台管理

![後台管理](docs/images/admin-dashboard.png)

## 操作 Demo

![操作 Demo](docs/images/plateguard-demo.gif)

## 專案簡介

警衛可上傳車輛照片，由系統偵測並辨識車牌，再查詢 `vehicles` 資料表，顯示車主、車輛類型、名單狀態與通行結果。管理者可在後台管理白名單與黑名單車輛資料。

## 系統功能

### 警衛端

- 上傳車輛照片進行辨識。
- 使用 YOLO 偵測車牌位置。
- 使用 EasyOCR 辨識車牌文字。
- 查詢 PostgreSQL `vehicles` 車輛資料庫。
- 顯示車牌、車主、車輛類型、狀態與通行結果。
- 白名單車輛顯示 `ALLOWED`（允許放行）。
- 黑名單車輛顯示 `DENIED`（禁止放行）。
- 未登記車輛顯示 `UNKNOWN`（未登記車輛）。

### 管理後台

- 瀏覽車輛列表。
- 新增、修改及刪除車輛資料。
- 依車牌或車主搜尋。
- 管理 `whitelist` 與 `blacklist` 車輛狀態。

## 系統流程

```text
上傳圖片
  → YOLO 車牌偵測
  → EasyOCR 車牌文字辨識
  → PostgreSQL 車輛資料查詢
  → whitelist / blacklist / unknown 判斷
  → ALLOWED / DENIED / UNKNOWN
```

## 使用技術

| 類別 | 技術 |
| --- | --- |
| 前端 | HTML、CSS、JavaScript |
| 後端 | Python、Flask |
| AI / 影像辨識 | YOLO、EasyOCR、OpenCV |
| 資料庫 | PostgreSQL、psycopg2 |
| 臨時預覽 | Cloudflare Quick Tunnel、publish-vibecoding-preview |

## 專案結構

```text
PlateGuard/
├── backend/
│   ├── app.py                       # Flask 警衛端、辨識 API 與 /admin 後台
│   ├── test_yolo.py                 # YOLO、EasyOCR 與車輛資料庫查詢邏輯
│   ├── evaluate_dataset.py          # 測試資料集評估程式
│   ├── generate_test_dataset.py     # 合成測試車牌資料集產生程式
│   ├── seed_test_vehicles.py        # 測試車輛資料建立程式
│   ├── templates/                   # 警衛端與後台 HTML 範本
│   ├── static/                      # CSS、上傳與辨識結果靜態檔案
│   └── test_dataset/                # 50 張測試圖片、評估結果與摘要
├── publish-vibecoding-preview/      # 臨時預覽服務與 Tunnel 管理工具
├── docs/                            # 專案文件
├── .venv/                           # Python virtual environment
└── README.md
```

`backend/test_dataset/` 內含 `evaluation_results.csv` 與 `evaluation_summary.txt`，用於保存測試結果。

## 執行環境

本專案使用 Python virtual environment：`.venv`。

```powershell
cd C:\Users\user\Documents\GitHub\PlateGuard
.\.venv\Scripts\python.exe backend\app.py
```

- 警衛端：<http://127.0.0.1:5000>
- 管理後台：<http://127.0.0.1:5000/admin>

## 50 張測試結果

目前測試結果如下：

| 項目 | 結果 |
| --- | ---: |
| 測試圖片 | 50 |
| YOLO 成功偵測 | 45 |
| 車牌辨識正確 | 45 |
| 車牌辨識準確率 | 90% |
| 通行判斷準確率 | 90% |

剩餘 5 張失敗案例主要為 YOLO 未偵測到車牌，並非宣稱 100% 準確率。

## Cloudflare 臨時公開預覽

本專案可透過 Cloudflare Quick Tunnel 進行課堂臨時公開測試，讓手機 4G/5G 等外部網路可開啟 PlateGuard。啟動後由 `preview_manager` 取得最新公開網址。

- Quick Tunnel 並非正式 production deployment。
- Tunnel 關閉後網址會失效。
- 重新啟動後通常會取得不同網址。
- 不將暫時的 `trycloudflare.com` 網址寫死於本 README。

## 安全注意事項

- 不對外公開 PostgreSQL Port `5432`。
- 不公開 pgAdmin。
- 不將資料庫密碼提交到 GitHub。
- 建議以 `.env` 管理敏感設定。
- Cloudflare Quick Tunnel 僅供臨時預覽用途。

## 測試方式

### 警衛角色

1. 上傳白名單車牌圖片，確認顯示允許放行。
2. 上傳黑名單車牌圖片，確認顯示禁止放行。
3. 上傳未登記車牌圖片，確認顯示未登記車輛。

### 管理者角色

1. 開啟 `/admin` 並搜尋車牌或車主。
2. 新增測試車輛。
3. 修改測試車輛資料。
4. 在 `whitelist` 與 `blacklist` 間切換。
5. 刪除測試車輛。
6. 回到警衛端重新辨識，確認資料庫更新已生效。

請僅刪除自行建立的測試資料，避免刪除正式車輛資料。

## 已知限制

- 辨識結果仍受影像亮度、角度、清晰度與車牌大小影響。
- Cloudflare Quick Tunnel 為臨時網址。
- 目前系統供課堂展示與測試使用。

## 未來改進

- 使用更強的 YOLO 車牌模型。
- 新增辨識紀錄。
- 加入後台登入與權限控制。
- 改用正式 WSGI 部署。
- 設定正式固定網域。
