# 《Vibe Coding 時代的 DevOps 挑戰》隨書程式碼

> **Locust × Loki × Grafana，從負載測試到系統監控的完整實戰**
> 陳柏翰 著／博碩文化

這裡放的是書中每一章的**可執行範例**：被壓測的靶場服務、Locust 腳本、LGTM 監控堆疊的 `docker-compose.yml`、三大框架的監控中介層，以及儀表板與告警的佈建檔。

書談的是 AI 讓程式碼變得廉價之後、「功能完成」與「生產就緒」之間那道鴻溝：用 **Locust** 這把長矛主動攻擊自己的系統、逼出弱點，再用 **Grafana Loki** 這面盾牌讓系統開口說話。這個倉庫，就是那把矛與那面盾的實體。

## 怎麼用

**一章一個目錄，每個目錄都能獨立跑起來。** 你不需要從第 3 章照順序做到第 12 章，也不需要先跑完前一章才能開始這一章——想練 LogQL 就直接進 `程式碼/第09章/`，它自備一整套 Loki + Alloy + Grafana 與日誌來源。

**每個目錄都有自己的 `README.md`**，寫明該章的檔案角色、事前準備與完整的重現步驟。根目錄這一份只負責指路，實際動手請翻該章的 README。

**第 1、2 章沒有程式碼**：那兩章談的是觀念與環境準備（Claude Code、Poetry、Docker 的安裝），照書操作即可。實作從第 3 章開始。

## 事前準備

| 需要 | 版本 | 用在哪 |
| --- | --- | --- |
| Python | 3.10 以上 | 全部章節 |
| Docker Desktop（或 Docker Engine + Compose） | 近期版本 | 第 5、7、8、9、10、11、12 章 |

套件安裝各章 README 都有列出該章需要的最小集合。書中使用 Poetry 管理環境（第 2 章有教），但你要用 `venv` + `pip` 也完全沒問題——各章 README 的安裝指令都以 `pip` 撰寫。

## 章節索引

| 章 | 目錄 | 內容 |
| --- | --- | --- |
| 3 | [`第03章/`](程式碼/第03章/) | Hello Locust：第一座 FastAPI 靶場與第一支壓測腳本 |
| 4 | [`第04章/`](程式碼/第04章/) | 擬真模擬：思考時間、權重分配、生命週期掛鉤 |
| 5 | [`第05章/`](程式碼/第05章/) | 進階攻防：參數化破快取、Cookie/Session 與 Bearer Token、分散式壓測 |
| 6 | [`第06章/`](程式碼/第06章/) | 秒殺搶購：從超賣的競爭條件，到兩種原子化扣減的修法 |
| 7 | [`第07章/`](程式碼/第07章/) | 高負載讀取：以 10 萬筆真實 PostgreSQL 資料重現 N+1 與深層分頁 |
| 8 | [`第08章/`](程式碼/第08章/) | LGTM 監控堆疊：一份 Compose 拉起 Loki + Alloy + Grafana |
| 9 | [`第09章/`](程式碼/第09章/) | LogQL 練習場：自備日誌來源的完整查詢環境 |
| 10 | [`第10章/`](程式碼/第10章/) | 三大框架監控中介層：FastAPI / Django / Flask，加上 Context ID 全鏈路追蹤 |
| 11 | [`第11章/`](程式碼/第11章/) | 黃金儀表板與自動化告警：RED ＋ 飽和度四面板，以及會自己開火的告警規則 |
| 12 | [`第12章/`](程式碼/第12章/) | 品質門、觀測數據反哺 AI，以及讓 AI 透過 MCP 讀懂 Grafana |

## 兩個閱讀慣例

**檔案樹裡的標記。** 各章 README 的檔案樹會標注每個檔案的身分：`【你新增】` 是你要親手建立（或直接從這裡取用）的檔案，`【工具寫入】` 是程式執行後自動產生的產物，不必也不該手動編輯。

**書中的數字，是本機實測的真實結果。** 所有 Locust 戰報、延遲數據與 Grafana 截圖都來自實際執行，不是編出來的。也因為靶場刻意埋了隨機延遲與失敗率，你在自己機器上重現時，數字會與書中略有出入——這是正常的，重點在於**趨勢與量級**是否一致，而不是小數點後幾位。

## 遇到問題

各章 README 末尾多半附有常見卡關點。若你確定是這裡的程式碼有誤（而非環境差異），歡迎開 [Issue](../../issues) 回報，請一併附上你的作業系統、Python 版本與完整錯誤訊息。

## 授權

`程式碼/` 目錄下的原創範例程式碼以 **MIT** 授權釋出，詳見 [LICENSE](LICENSE)。**書籍正文文字與插圖的著作權另行保留，不在本授權範圍內。**

### 開源工具致謝

本書範例大量使用以下開源工具。書中僅「使用」這些工具（透過其公開 API、CLI 與官方映像檔），未散布其原始碼；相關授權標示於此供讀者參考。書中若引用官方設定檔或文件段落，會於該處另行標註出處。

| 工具 | 用途 | 授權 |
| --- | --- | --- |
| [Locust](https://github.com/locustio/locust) | 壓力測試 | MIT |
| [FastAPI](https://github.com/fastapi/fastapi) | 示範靶場 Web 框架 | MIT |
| [Grafana](https://github.com/grafana/grafana) | 監控視覺化 | AGPL-3.0 |
| [Loki](https://github.com/grafana/loki) | 日誌聚合 | AGPL-3.0 |
| [Tempo](https://github.com/grafana/tempo) | 分散式追蹤 | AGPL-3.0 |
| [Mimir](https://github.com/grafana/mimir) | 指標儲存 | AGPL-3.0 |
| [Prometheus](https://github.com/prometheus/prometheus) | 指標蒐集 | Apache-2.0 |
| [Grafana Alloy](https://github.com/grafana/alloy) | 日誌收集器（取代已 EOL 的 Promtail） | Apache-2.0 |
| [Starlette](https://github.com/encode/starlette) | FastAPI 的 ASGI 底盤、中介層基底 | BSD-3-Clause |
| [uvicorn](https://github.com/encode/uvicorn) | ASGI 伺服器 | BSD-3-Clause |
| [httpx](https://github.com/encode/httpx) | 非同步 HTTP 用戶端（跨服務轉發） | BSD-3-Clause |
| [Django](https://github.com/django/django) | 示範靶場 Web 框架 | BSD-3-Clause |
| [Flask](https://github.com/pallets/flask) | 示範靶場 Web 框架 | BSD-3-Clause |
| [Werkzeug](https://github.com/pallets/werkzeug) | Flask 的 WSGI 底層工具箱 | BSD-3-Clause |
| [Jinja](https://github.com/pallets/jinja) | Flask 的模板引擎 | BSD-3-Clause |
| [asgiref](https://github.com/django/asgiref) | ASGI／WSGI 轉接工具 | BSD-3-Clause |
| [Pydantic](https://github.com/pydantic/pydantic) | FastAPI 的資料驗證引擎 | MIT |
| [PostgreSQL](https://www.postgresql.org/) | 第 7 章靶場的資料庫（`postgres:16` 官方映像） | PostgreSQL License |
| [asyncpg](https://github.com/MagicStack/asyncpg) | 連接 PostgreSQL 的非同步驅動 | Apache-2.0 |
| [Faker](https://github.com/joke2k/faker) | 壓測用的擬真假資料生成（5.1） | MIT |
| [Poetry](https://github.com/python-poetry/poetry) | Python 專案與相依管理（全書的軍需官） | MIT |
| [mcp-grafana](https://github.com/grafana/mcp-grafana) | 讓 AI 透過 MCP 讀取 Grafana（終章 12.3） | Apache-2.0 |
