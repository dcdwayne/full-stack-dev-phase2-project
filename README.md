# 台北一日遊 (Taipei Day Trip)

**台北一日遊** 是一個前後端分離的旅遊電商平台，提供台北市景點探索、行程預訂與線上金流結帳功能；此外，專案進一步整合了 **FastMCP (Model Context Protocol)** 伺服器，讓 AI 代理工具（如 Codex CLI）能透過自然語言對話，自主完成景點搜尋、會員身分驗證與行程下單流程。

🔗 **Live Demo** 👉 http://taipei-day-trip.dcdwayne.com:8000/

---

## ✨ 核心功能 (Key Features)

* **景點探索與搜尋**
  * 支援透過關鍵字（景點名稱模糊比對）與捷運站名精準篩選台北市景點。
  * 實作分頁動態載入（Infinite Scroll）與單一景點詳情頁（含多張圖片輪播）。
* **會員認證系統**
  * 採用 **JWT (JSON Web Token)** 實作無狀態會員登入驗證，密碼經由 `bcrypt` 雜湊加密儲存。
  * 支援專屬 `mcp_token` 機制，供外部 AI 工具進行安全授權。
* **行程預訂與金流結帳**
  * 支援選擇導覽日期、時段（上午 NT$2,000 / 下午 NT$2,500）並寫入購物車（`booking`）。
  * 串接 **TapPay 沙盒金流 API**，完成信用卡付款、訂單建立（`orders`）與交易紀錄寫入（`payments`）。
* **AI Agent 整合 (FastMCP + Codex CLI)**
  * 於 FastAPI 中掛載 `FastMCP` 伺服器，提供 `search_attractions` 與 `add_to_cart` 兩項 MCP Tools。
  * 透過 FastMCP `Context` 擷取 HTTP Header 中的 `Authorization: Bearer <token>`（相容大小寫標頭），驗證使用者身分後直接寫入資料庫並回傳付款連結。

---

## 🛠️ 技術棧 (Tech Stack)

| 類別 | 技術與工具 |
| :--- | :--- |
| **後端框架** | Python, FastAPI, Uvicorn |
| **前端開發** | HTML5, CSS3, Vanilla JavaScript (CSR) |
| **資料庫** | MySQL (`attraction`, `attraction_image`, `users`, `booking`, `orders`, `payments`) |
| **AI 協議整合** | FastMCP, Codex CLI |
| **認證與金流** | JWT, bcrypt, TapPay Sandbox API |
| **雲端與維運** | AWS EC2 (Ubuntu), Linux Swap, MySQL 記憶體調校 |

---

## 📂 專案結構 (Project Structure)

```text
taipei-day-trip/
├── app.py                      # FastAPI 主程式與 API 路由（掛載 FastMCP）
├── mcp_server.py               # FastMCP 伺服器與 Tools 實作 (search_attractions, add_to_cart)
├── data_pipeline.py            # 台北市景點 JSON 開放資料 ETL 匯入腳本
├── requirements.txt            # Python 套件相依清單
├── data/
│   └── taipei-attractions.json # 原始景點資料集
├── static/                     # 前端靜態資源 (CSS, JS, Images)
├── templates/                  # HTML 頁面模板
├── plugins/
│   └── taipei-day-trip/
│       └── skills/booking.md   # Codex AI 預訂引導腳本
└── .mcp.example.json           # MCP 連線設定範例檔
```

---

## 🚀 本地端安裝與執行 (Getting Started)

### 1. 複製專案並建立虛擬環境
```bash
git clone <your-repository-url>
cd taipei-day-trip

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. 設定環境變數 (`.env`)
請在專案根目錄建立 `.env` 檔案，並填入對應的資料庫與系統設定：
```ini
DB_HOST=127.0.0.1
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=taipei_day_trip
BASE_URL=http://127.0.0.1:8000
```

### 3. 匯入景點資料 (ETL)
確保 MySQL 服務已啟動並建立好資料庫後，執行資料管線腳本匯入景點資料：
```bash
python data_pipeline.py
```

### 4. 啟動 FastAPI 與 MCP 伺服器
建議綁定 `0.0.0.0` 以允許本地端或沙盒環境連線：
```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

---

## 🤖 AI Agent (MCP) 串接設定

若要透過 **Codex CLI** 進行對話式預訂，請在專案根目錄建立 `.mcp.json`（**請勿將包含真實 Token 的檔案推送到公開的 GitHub 儲存庫**）：

```json
{
  "mcpServers": {
    "taipei-day-trip": {
      "type": "http",
      "url": "http://0.0.0.0:8000/mcp/",
      "headers": {
        "Authorization": "Bearer <YOUR_MCP_TOKEN>"
      }
    }
  }
}
```
> **提示**：若連線至遠端 AWS EC2，請將 `url` 替換為 `http://<EC2_PUBLIC_IP>:8000/mcp/`，並確認該使用者的 `mcp_token` 已存在於遠端資料庫的 `users` 資料表中。

### 對話測試範例
啟動 `codex` 後，即可直接透過自然語言呼叫外掛：
1. `@taipei-day-trip 預定台北市一日遊行程`
2. 輸入關鍵字（例如：`北投`），AI 會呼叫 `search_attractions` 並以 Markdown 表格列出結果。
3. 輸入預訂資訊（例如：`我要預定 1 號景點，2026-09-20，上午`），AI 會攜帶 Bearer Token 呼叫 `add_to_cart` 寫入資料庫，並回傳專屬付款頁面連結。

---

## ☁️ AWS EC2 部署與效能調校

### 背景執行服務
```bash
source venv/bin/activate
nohup uvicorn app:app --host 0.0.0.0 --port 8000 > server.log 2>&1 &
```

### 低記憶體執行個體（OOM）優化紀錄
在 1GB RAM 的 EC2 微型主機上同時運行 MySQL 與 FastAPI 容易觸發系統 OOM Killer。本專案透過以下兩項調校確保服務穩定運行：

1. **配置 2GB Linux Swap 虛擬記憶體**
   ```bash
   sudo fallocate -l 2G /swapfile
   sudo chmod 600 /swapfile
   sudo mkswap /swapfile
   sudo swapon /swapfile
   echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
   ```
2. **MySQL 記憶體瘦身 (`/etc/mysql/mysql.conf.d/mysqld.cnf`)**
   ```ini
   [mysqld]
   performance_schema = 0
   innodb_buffer_pool_size = 64M
   max_connections = 50
   ```