# dify-bot-suite

一組以 Docker 容器執行的小型服務，用來把「打卡」與「LINE 訊息」這類流程接到 Dify Workflow。

本文件依據 `main` 分支 commit `7e3c239565fcc525631009faee4cc47aa7f29f94` 的程式碼撰寫。凡是寫「檔名:行號」的敘述，都可以在該 commit 的檔案中對照。標示「未驗證」的項目，表示撰寫時沒有實際執行過。

> 使用前請先閱讀第 8 節「安全注意事項」與第 9 節「已知限制」。其中 `dify-selenium-eip` 會寫入隨機的打卡時間，這點請在部署前確認符合你所在組織的出勤規定。

---

## 1. 這個 repo 是什麼

repo 內有三個彼此獨立的子專案，各自有 `Dockerfile` 與 `docker-compose.yml`，可以分開建置、分開啟動。

| 子專案 | 功能 | 技術 | 對外埠 | 對外 HTTP 端點 |
|---|---|---|---|---|
| `dify-selenium-hr` | 收到帳號密碼後，用 headless Chromium（Selenium）登入 104 HR 網站並點擊打卡按鈕（`dify-selenium-hr/scripts/app.py:20`、`:24-121`） | Python 3.9、Flask、Selenium | 8081 | `POST /run-selenium` |
| `dify-selenium-eip` | 收到帳號密碼後，用 headless Chromium（Selenium）登入 EIP（UOF）網站，在「ClockIn」表單填入時間並送出（`dify-selenium-eip/scripts/app.py:53-119`） | Python 3.9、Flask、Selenium | 8082 | `POST /run-selenium` |
| `line-bot-dify` | 接收 LINE Messaging API 的 webhook，先回覆「請稍等…」，再呼叫 Dify Workflow，把結果以 push message 傳回給使用者（`line-bot-dify/app.py:30-67`） | Python 3.11、Flask、line-bot-sdk、gunicorn | 5000 | `POST /webhook/linebot`、`GET /healthz` |

### 三者與 Dify 的關係

| 關係 | 程式中的依據 |
|---|---|
| `line-bot-dify` 主動呼叫 Dify：對 `DIFY_WORKFLOW_URL` 送出 POST，Bearer 金鑰取自 `DIFY_API_KEY` | `line-bot-dify/dify_client.py:9-23` |
| `dify-selenium-hr`、`dify-selenium-eip` 是被呼叫端，只提供 HTTP 端點 | 兩者 `scripts/app.py` 內沒有任何呼叫 Dify 的程式碼 |
| 「Dify 是否、如何呼叫 `dify-selenium-*`」 | 程式中未定義。repo 內沒有 Dify 的 DSL（匯出的 workflow 檔）或設定檔。第 7 節只寫程式碼能佐證的部分 |
| 三個子專案之間有無互相呼叫 | 無。彼此沒有任何程式碼引用 |

repo 內不含 Dify 本身；Dify 需要你另外準備（雲端版或自行架設）。

---

## 2. 目錄結構（19 個檔案）

| # | 路徑 | 行數 | 說明 |
|---|---|---|---|
| 1 | `.gitignore` | 426 | 忽略規則（內含 `.env`、`logs/`、`__pycache__/`、`*.pyc`） |
| 2 | `LICENSE` | 21 | MIT License |
| 3 | `README.md` | 本文件 | 根目錄說明 |
| 4 | `dify-selenium-eip/Dockerfile` | 13 | 以 `python:3.9-slim` 為基底，安裝 chromium、chromium-driver、flask、selenium、pillow；對外 8082 |
| 5 | `dify-selenium-eip/docker-compose.yml` | 12 | 服務名 `selenium-flask`、容器名 `dify-selenium-eip`、`shm_size: 2gb`、`8082:8082`、掛載 `./scripts` |
| 6 | `dify-selenium-eip/requirements.txt` | 4 | `flask`、`selenium`、`pillow`（皆未指定版本）。Dockerfile 並未使用此檔，而是直接 `pip install` 同樣三個套件（`Dockerfile:6-8`） |
| 7 | `dify-selenium-eip/scripts/app.py` | 124 | EIP 打卡服務主程式 |
| 8 | `dify-selenium-hr/Dockerfile` | 13 | 與 EIP 相同的安裝方式；對外 8081 |
| 9 | `dify-selenium-hr/docker-compose.yml` | 12 | 服務名 `selenium-flask`、容器名 `dify-selenium-hr`、`shm_size: 2gb`、`8081:8081`、掛載 `./scripts` |
| 10 | `dify-selenium-hr/requirements.txt` | 4 | `flask`、`selenium`、`pillow`（皆未指定版本）。Dockerfile 同樣未使用此檔 |
| 11 | `dify-selenium-hr/scripts/app.py` | 139 | 104 HR 打卡服務主程式 |
| 12 | `dify-selenium-hr/scripts/app.py.bk` | 120 | 備份檔，內容是較舊的 EIP 打卡函式（`eip_checkin`），不是 HR 程式。Dockerfile 與 compose 都沒有引用它（容器的啟動指令是 `app.py`，`Dockerfile:12`），但因 `COPY scripts` 與 volume 掛載，它會出現在容器內 |
| 13 | `line-bot-dify/.env.example` | 4 | 環境變數範本（內容全為佔位符或範例位址） |
| 14 | `line-bot-dify/Dockerfile` | 7 | 以 `python:3.11-slim` 為基底，用 `requirements.txt` 安裝套件，以 gunicorn（2 個 worker）啟動，監聽 5000 |
| 15 | `line-bot-dify/README.md` | 129 | 該子專案自己的說明 |
| 16 | `line-bot-dify/app.py` | 74 | LINE webhook 服務主程式 |
| 17 | `line-bot-dify/dify_client.py` | 35 | 呼叫 Dify Workflow 的模組 |
| 18 | `line-bot-dify/docker-compose.yml` | 11 | 服務名 `linebot`、容器名 `line-bot-dify`、`env_file: .env`、`5000:5000`、掛載 `./logs` |
| 19 | `line-bot-dify/requirements.txt` | 4 | `flask`、`line-bot-sdk`、`requests`、`gunicorn`（皆未指定版本） |

---

## 3. 前置需求

| 項目 | 需求 | 依據 |
|---|---|---|
| Docker Engine | 需要。repo 沒有指定最低版本（程式中未定義） | 各 `Dockerfile` |
| Docker Compose | 需要 `docker compose` 指令（Compose v2 外掛）。repo 沒有指定最低版本 | 各 `docker-compose.yml` |
| 作業系統 | 容器內為 Debian 系 Linux 映像；主機作業系統 repo 未限定 | `FROM python:*-slim` |
| 基底映像 | `dify-selenium-*`：`python:3.9-slim`；`line-bot-dify`：`python:3.11-slim` | `dify-selenium-hr/Dockerfile:1`、`dify-selenium-eip/Dockerfile:1`、`line-bot-dify/Dockerfile:1` |
| Chromium 與 chromedriver | 由映像建置時以 `apt-get install -y chromium chromium-driver` 安裝，版本取決於 Debian 套件庫（未指定版本） | `dify-selenium-hr/Dockerfile:6` |
| Python 套件版本 | 全部未指定版本，建置時會安裝當下最新版 | 各 `requirements.txt`、`dify-selenium-*/Dockerfile:7` |
| 建置時的網路 | 需連到 Debian 套件庫、PyPI 與容器映像倉庫 | 各 `Dockerfile` |
| `dify-selenium-hr` 執行時要連到的網址 | `https://palsys.hrmax.104.com.tw/` | `dify-selenium-hr/scripts/app.py:20` |
| `dify-selenium-eip` 執行時要連到的網址 | `https://eip.palsys.com.tw/UOF/Login.aspx?...&formId=ClockIn`（完整網址見該檔） | `dify-selenium-eip/scripts/app.py:65` |
| `line-bot-dify` 執行時要連到的網址 | `DIFY_WORKFLOW_URL` 指定的 Dify 位址；以及 LINE 的 API 伺服器（由 line-bot-sdk 呼叫，網址由套件決定，本 repo 未寫） | `line-bot-dify/dify_client.py:10`、`line-bot-dify/app.py:45` |
| LINE 能打到你的 webhook | 需要一個 LINE 伺服器連得到的網址，指向主機的 5000 埠。`line-bot-dify/README.md:45` 的範例是 `https://<你的網域或 ngrok URL>/webhook/linebot` | `line-bot-dify/README.md:40-46` |
| 你自己的帳號與金鑰 | LINE Channel access token 與 Channel secret、Dify API 金鑰、HR／EIP 的帳號密碼 | 見第 5、6 節 |

撰寫時 Docker 沒有裝在撰寫用的電腦上，所以**沒有實際 build image 或啟動容器**，第 4 節的容器操作步驟全部標為「未驗證」。

---

## 4. 啟動、確認與停止

三個子專案請各自進入自己的資料夾操作。三者使用不同的埠（8081、8082、5000），可以同時啟動。

### 4.1 dify-selenium-hr（埠 8081）

啟動（未驗證）：

```bash
cd dify-selenium-hr
docker compose up -d --build
```

確認啟動成功（未驗證）。這個服務沒有 `/healthz`（`dify-selenium-hr/scripts/app.py` 只有 `/run-selenium` 一個路由，`:124`）。請用「缺少欄位」的請求確認，這個請求會在登入之前就回傳 400，不會連到 HR 網站：

```bash
docker compose ps
docker logs dify-selenium-hr
curl -i -X POST http://localhost:8081/run-selenium -H "Content-Type: application/json" -d "{}"
```

預期看到 HTTP 400，body 為 `{"message":"\u7f3a\u5c11 username \u6216 password","status":"error"}`（中文被 Flask 跳脫成 `\uXXXX`，解碼後是「缺少 username 或 password」）。（以 Flask test client 在 Windows 本機驗證過回應格式，見第 5 節；容器內未驗證。）

HR 服務自己的 log 寫在容器內 `/app/hr_checkin.log`（`dify-selenium-hr/scripts/app.py:14-18`），查看指令如下（未驗證）：

```bash
docker exec dify-selenium-hr cat /app/hr_checkin.log
```

停止（未驗證）：

```bash
docker compose down
```

### 4.2 dify-selenium-eip（埠 8082）

啟動（未驗證）：

```bash
cd dify-selenium-eip
docker compose up -d --build
```

確認啟動成功（未驗證）。同樣沒有 `/healthz`，用缺少欄位的請求確認：

```bash
docker compose ps
docker logs dify-selenium-eip
curl -i -X POST http://localhost:8082/run-selenium -H "Content-Type: application/json" -d "{}"
```

預期看到 HTTP 400，body 為 `{"message":"\u7f3a\u5c11 username \u6216 password","status":"error"}`（解碼後是「缺少 username 或 password」）。

停止（未驗證）：

```bash
docker compose down
```

### 4.3 line-bot-dify（埠 5000）

啟動前先建立 `.env`。`docker-compose.yml:6` 指定 `env_file: .env`，檔案不存在時 Compose 無法啟動這個服務（未驗證）。`.env` 已列在 `.gitignore`，不會被提交。

```bash
cd line-bot-dify
cp .env.example .env
```

用文字編輯器把 `.env` 內的四個值換成你自己的（變數說明見第 6 節），然後啟動（未驗證）：

```bash
docker compose up -d --build
```

確認啟動成功（未驗證）：

```bash
docker compose ps
curl -i http://localhost:5000/healthz
```

預期看到 HTTP 200，內容為 `ok`（`line-bot-dify/app.py:69-71`；以本機 Flask test client 驗證過，見第 5 節）。

停止（未驗證）：

```bash
docker compose down
```

重啟（未驗證）：

```bash
docker compose up -d
```

---

## 5. HTTP 端點參考

以下回應格式以程式碼為準。「已驗證」指在撰寫用電腦上以 Python 3.12、Flask 3.1.3、Werkzeug 3.1.9、Windows，用 Flask test client 呼叫（不經過 Docker、不啟動 Chromium、不連任何外部網站、只送假資料）得到的結果。Flask 在各 `requirements.txt` 未指定版本，不同版本對非 JSON 請求的回應可能不同。

表中中文訊息為解碼後內容，實際 body 為 `\uXXXX` 跳脫形式（例如 `{"message":"\u7f3a\u5c11 username \u6216 password","status":"error"}`，key 順序為 `message` 在前、`status` 在後：Flask 的 JSON 輸出依 key 排序，由 Rigel 以 Flask 3.1.3 test client 實測，並未用 curl 對容器實測；因此下列各回應範例的 key 都按排序後的順序列出，HR 錯誤回應的順序為 `html`、`message`、`png`、`status`）。

### 5.1 `dify-selenium-hr`：`POST /run-selenium`（埠 8081）

| 項目 | 內容 |
|---|---|
| 位址 | `http://<主機>:8081/run-selenium` |
| 方法 | 只接受 `POST`（`app.py:124`）。`GET` 回 405（已驗證） |
| 請求格式 | JSON body，`Content-Type: application/json` |

請求欄位：

| 欄位 | 型別 | 必填 | 預設值 | 說明 |
|---|---|---|---|---|
| `username` | string | 是 | 無 | HR 登入帳號。空字串與 `null` 都視為缺少（`app.py:130`） |
| `password` | string | 是 | 無 | HR 登入密碼。空字串與 `null` 都視為缺少 |

回應格式：

| 情況 | HTTP 狀態 | 回應內容 | 依據 |
|---|---|---|---|
| 缺少 `username` 或 `password` | 400 | `{"message":"缺少 username 或 password","status":"error"}`（實際 body 為 `\uXXXX` 跳脫形式，見本節開頭） | `app.py:130-131`；已驗證 |
| 打卡流程成功 | 200 | `{"message":"打卡成功：<頁面上讀到的文字>","status":"success"}` | `app.py:93-96`；未驗證（需連線 HR） |
| 打卡流程發生例外（例如登入失敗、找不到按鈕、逾時） | **200** | `{"html":"/app/hr_error_<時間戳>.html","message":"<例外訊息>","png":"/app/hr_error_<時間戳>.png","status":"error"}` | `app.py:116-121`；未驗證 |
| `Content-Type` 不是 JSON，或沒有 body | 415，HTML 錯誤頁 | Flask 預設錯誤頁，不是 JSON | 已驗證 |
| body 不是合法 JSON | 400，HTML 錯誤頁 | Flask 預設錯誤頁，不是 JSON | 已驗證 |
| body 是合法 JSON 但不是物件（例如 `[1]`） | 500，HTML 錯誤頁 | 程式對 list 呼叫 `.get()` 而出錯 | 已驗證 |

注意：打卡流程失敗時，HTTP 狀態仍是 200，呼叫端必須檢查 JSON 內的 `status` 欄位，不能只看狀態碼。

curl 範例（帳號密碼為佔位符；**請勿**把真實帳密貼進指令歷史或文件）：

```bash
curl -X POST http://localhost:8081/run-selenium -H "Content-Type: application/json" -d '{"username":"<你的帳號>","password":"<你的密碼>"}'
```

這個指令會真的登入 HR 並點擊打卡按鈕，請只在你確實要打卡時使用。

### 5.2 `dify-selenium-eip`：`POST /run-selenium`（埠 8082）

| 項目 | 內容 |
|---|---|
| 位址 | `http://<主機>:8082/run-selenium` |
| 方法 | 只接受 `POST`（`app.py:53`）。`GET` 回 405（已驗證） |
| 請求格式 | JSON body，`Content-Type: application/json` |

請求欄位：

| 欄位 | 型別 | 必填 | 預設值 | 說明 |
|---|---|---|---|---|
| `username` | string | 是 | 無 | EIP 登入帳號。空字串與 `null` 都視為缺少（`app.py:60-61`） |
| `password` | string | 是 | 無 | EIP 登入密碼 |

回應格式：

| 情況 | HTTP 狀態 | 回應內容 | 依據 |
|---|---|---|---|
| 缺少 `username` 或 `password` | 400 | `{"message":"缺少 username 或 password","status":"error"}`（實際 body 為 `\uXXXX` 跳脫形式，見本節開頭） | `app.py:60-61`；已驗證 |
| 流程跑完 | 200 | `{"message":"✅ 已成功打卡！(08:NN AM)","status":"success"}`，其中 `NN` 為 40 到 55 的隨機整數（中文與符號同樣會是 `\uXXXX` 跳脫形式） | `app.py:102-104`；未驗證（需連線 EIP） |
| 流程發生例外 | 200 | `{"message":"❌ 打卡失敗: <例外訊息>","status":"error"}`（中文與符號同樣會是 `\uXXXX` 跳脫形式） | `app.py:113-114`；未驗證 |
| `Content-Type` 不是 JSON、body 不是合法 JSON，或 JSON 不是物件 | **200** | `{"message":"❌ 打卡失敗: <例外訊息>","status":"error"}`（中文與符號同樣會是 `\uXXXX` 跳脫形式）。因為 `get_json()` 在 `try` 區塊內（`app.py:57`），錯誤被一律包成 200 | 已驗證 |

注意：

- 錯誤時 HTTP 狀態仍是 200，呼叫端必須檢查 `status` 欄位。
- 「找不到『確定』按鈕」只會在容器 stdout 印一行警告（`app.py:99-100`），回應仍是 `success`。因此 `success` 不代表表單已確實送出（確認方式請看 EIP 系統本身）。
- 填入表單的時間是程式產生的隨機值 `08:40`～`08:55`（`app.py:49-50`、`:77-84`），不是目前的實際時間。

curl 範例：

```bash
curl -X POST http://localhost:8082/run-selenium -H "Content-Type: application/json" -d '{"username":"<你的帳號>","password":"<你的密碼>"}'
```

這個指令會真的登入 EIP 並送出表單。

### 5.3 `line-bot-dify`：`POST /webhook/linebot` 與 `GET /healthz`（埠 5000）

`GET /healthz`：

| 項目 | 內容 |
|---|---|
| 請求欄位 | 無 |
| 成功回應 | HTTP 200，內容 `ok`，Content-Type 為 `text/html; charset=utf-8`（Flask 對字串回傳的預設；`app.py:69-71`；已驗證） |

```bash
curl -i http://localhost:5000/healthz
```

`POST /webhook/linebot`：這個端點是給 LINE 平台呼叫的，不是給一般用戶端用的。

| 項目 | 內容 |
|---|---|
| 方法 | 只接受 `POST`（`app.py:30`）。`GET` 回 405（已驗證） |
| 請求標頭 | `X-Line-Signature`（必要；缺少或錯誤時簽章驗證失敗，`app.py:33`、`:53-55`） |
| 請求 body | LINE 傳來的 webhook JSON，例如 `{"destination":"...","events":[...]}` |

處理邏輯（`app.py:35-51`）：

| 步驟 | 行為 |
|---|---|
| 1 | 以 `LINE_CHANNEL_SECRET` 驗證簽章，失敗則回應 400 |
| 2 | 逐一檢查 `events`；只處理 `type` 為 `message` 且訊息類型為 `text` 的事件，其他事件一律忽略 |
| 3 | 對每則文字訊息，立刻用 reply token 回覆「請稍等，我正在處理您的請求...」 |
| 4 | 另開一個背景執行緒：呼叫 Dify，再用 push message 把結果傳給該使用者 |

回應：

| 情況 | HTTP 狀態 | 回應內容 | 依據 |
|---|---|---|---|
| 處理完成（包含 `events` 為空） | 200 | 內容 `OK`，Content-Type `text/html; charset=utf-8` | `app.py:59`；以假的 channel secret 計算簽章、送出空 `events` 驗證過 |
| 簽章缺少或錯誤 | 400 | 內容 `Invalid signature`，Content-Type `text/html; charset=utf-8` | `app.py:53-55`；已驗證 |
| 其他例外 | 500 | 內容 `Server error`，Content-Type `text/html; charset=utf-8`（依 Flask 字串回傳的預設推定） | `app.py:56-58`；未驗證 |

沒有驗證的項目：實際收到文字訊息、回覆與 push、Dify 回應解析。這些需要真實的 LINE 與 Dify，沒有執行過（未驗證）。

---

## 6. line-bot-dify 設定

### 6.1 環境變數

`docker-compose.yml:6` 透過 `.env` 把變數傳入容器。範本在 `line-bot-dify/.env.example`。

| 變數 | 必填 | 預設值 | 用途 | 依據 |
|---|---|---|---|---|
| `LINE_CHANNEL_ACCESS_TOKEN` | 是 | 無 | LINE Messaging API 的 Channel access token，用於 reply 與 push | `app.py:12`、`:14` |
| `LINE_CHANNEL_SECRET` | 是 | 無 | LINE 的 Channel secret，用於驗證 webhook 簽章 | `app.py:13`、`:15` |
| `DIFY_API_KEY` | 是 | 無 | Dify Workflow API 金鑰，以 `Authorization: Bearer <金鑰>` 傳送 | `dify_client.py:9`、`:13` |
| `DIFY_WORKFLOW_URL` | 是 | 無 | Dify「執行 Workflow」端點的完整網址。`.env.example:4` 的範例值是一個私有網段的 IP，請換成你自己的位址 | `dify_client.py:10`、`:23` |

沒有設定時的行為：

| 變數 | 行為 | 依據 |
|---|---|---|
| `DIFY_API_KEY`、`DIFY_WORKFLOW_URL` 缺少 | 不會在啟動時報錯；到呼叫 Dify 時才出錯，使用者會收到「抱歉，服務暫時不可用。」 | `dify_client.py:33-35`；已驗證（本機，Rigel：兩個變數「沒設定」與「設成空字串」都回此訊息；Quill 引用） |
| `LINE_CHANNEL_ACCESS_TOKEN` 或 `LINE_CHANNEL_SECRET` 缺少 | 服務無法啟動：`app.py:14`、`:15` 在載入階段建立 `LineBotApi`、`WebhookHandler` 就失敗。已驗證：以 line-bot-sdk 3.28.0 在本機（Windows）實測，`LineBotApi(None)` 丟出 `TypeError`、`WebhookHandler(None)` 丟出 `AttributeError`（Rigel 實測，Quill 引用）。容器內 gunicorn 的實際呈現（worker 啟動失敗的訊息與重啟行為）未驗證 | `app.py:12-15` |

另外，程式內固定的值（無法用環境變數改）：

| 項目 | 值 | 依據 |
|---|---|---|
| 傳給 Dify 的輸入變數名稱 | `check`（內容是使用者傳來的文字） | `dify_client.py:17` |
| 傳給 Dify 的 `user` | `line-user`（所有 LINE 使用者共用同一個值） | `dify_client.py:18` |
| 呼叫 Dify 逾時 | 30 秒 | `dify_client.py:23` |
| 讀取 Dify 回傳的欄位 | 依序找 `data.outputs` 內的 `Response_result`、`result`、`text`，取第一個存在的 | `dify_client.py:27-30` |
| 找不到上述欄位時回覆 | 「抱歉，我暫時無法回答您的問題。」 | `dify_client.py:31` |
| log 位置 | 容器內 `/app/logs/flask_webhook.log`，單檔 5 MB、保留 3 份，同時輸出到 stdout；compose 掛載到主機的 `./logs` | `app.py:18-27`、`docker-compose.yml:9-10` |

### 6.2 LINE Developers 後台設定

LINE 官方文件（2026-12-03 查閱）：

- 接收訊息與 webhook：<https://developers.line.biz/en/docs/messaging-api/receiving-messages/>
- 驗證 webhook URL：<https://developers.line.biz/en/docs/messaging-api/verify-webhook-url/>

| 步驟 | 做法 | 依據 |
|---|---|---|
| 1 | 在 LINE Developers Console 開啟你的 Messaging API channel，進入 **Messaging API** 分頁 | 官方文件的重新傳送說明有寫到 Messaging API 分頁與 **Use webhook** |
| 2 | 將 Webhook URL 設為 `https://<你的網域或 ngrok URL>/webhook/linebot` | 路徑來自 `line-bot-dify/app.py:30`；範例來自 `line-bot-dify/README.md:45` |
| 3 | 開啟 **Use webhook** | 官方文件：重新傳送說明寫到 Messaging API 分頁的 **Use webhook** 開關 |
| 4 | 按 **Verify** | 官方文件：Verify 會送出不含事件的 POST，body 形如 `{"destination": "...", "events": []}`，伺服器應回 200。本服務對此請求（簽章正確、`events` 為空）會回 200，已用假的 channel secret 本機驗證 |
| 5 | 以 LINE App 傳一則文字訊息給 Bot，預期先收到「請稍等，我正在處理您的請求...」，之後收到 Dify 的回覆 | `line-bot-dify/README.md:99-113`；未驗證 |

官方文件中，**Webhook URL 必須是 HTTPS** 的明文本稿沒有在上述兩頁取得確認，所以不在此斷言；本 repo 的範例使用 HTTPS。LINE 後台畫面的實際欄位名稱與按鈕位置以官方文件與你看到的畫面為準。

`line-bot-dify/README.md` 也有一份簡短說明，可作為對照；本節已涵蓋其內容。

---

## 7. 在 Dify 呼叫這些端點

### 7.1 程式碼能佐證的部分

`dify-selenium-hr` 與 `dify-selenium-eip` 對 Dify 而言就是一個一般的 HTTP 服務。從程式碼可以確定的呼叫條件：

| 項目 | `dify-selenium-hr` | `dify-selenium-eip` |
|---|---|---|
| URL | `http://<主機>:8081/run-selenium` | `http://<主機>:8082/run-selenium` |
| 方法 | POST | POST |
| 標頭 | `Content-Type: application/json` | `Content-Type: application/json` |
| Body | `{"username":"<帳號>","password":"<密碼>"}` | `{"username":"<帳號>","password":"<密碼>"}` |
| 認證 | 無（見第 8 節） | 無 |
| 判斷結果 | 看回應 JSON 的 `status`（`success` 或 `error`），不要只看 HTTP 狀態碼 | 看回應 JSON 的 `status` |
| 執行時間 | 5 個各自最長 30 秒的元素等待（`app.py:48`、`:53`、`:61`、`:69`、`:79`），加固定等待 5 秒與 2 秒（`:75`、`:84`）；整體耗時未實測，呼叫端逾時請自行設得足夠長 | 固定等待 5 秒（`app.py:71`），元素等待 5 項：15 秒（`:67`）與 10 秒（`:74`、`:75`、`:80`、`:88`，共 4 項），每個 iframe 最多 2 秒（`:37`）；整體耗時未實測 |

`<主機>` 必須是 Dify 的 HTTP 請求可以連到的位址。若 Dify 本身也跑在 Docker 內，`localhost` 指的是 Dify 容器自己，不是這些服務所在的主機；實際該填什麼取決於你的網路設定，repo 中未定義。

### 7.2 line-bot-dify 呼叫 Dify 的方式

`line-bot-dify` 對 Dify 的呼叫（程式碼）：

| 項目 | 內容 | 依據 |
|---|---|---|
| 方法與網址 | `POST <DIFY_WORKFLOW_URL>` | `dify_client.py:23` |
| 標頭 | `Authorization: Bearer <DIFY_API_KEY>`、`Content-Type: application/json` | `dify_client.py:12-15` |
| Body | `{"inputs":{"check":"<使用者文字>"},"user":"line-user"}`。沒有傳 `response_mode` | `dify_client.py:16-19` |

因此被呼叫的 Dify Workflow 需要：

| 需求 | 說明 |
|---|---|
| 一個名為 `check` 的輸入變數 | 否則 `inputs` 與 Workflow 定義不一致。是否因此報錯，未驗證 |
| 輸出變數名稱為 `Response_result`、`result` 或 `text` 之一 | 程式依此順序找（`dify_client.py:28`）；Dify 回應中取值位置是 `data.outputs`（`dify_client.py:27`） |

Dify 官方文件（2026-12-03 查閱）「Run Workflow」：<https://docs.dify.ai/en/api-reference/workflow-runs/run-workflow.md>

- `inputs` 為必填物件，內容是 Workflow 輸入變數的鍵值。
- `user` 為必填字串，是由應用程式自行定義的終端使用者識別。
- `response_mode` 可為 `streaming` 或 `blocking`，省略時預設為 `blocking`。
- 認證標頭為 `Authorization: Bearer {API_KEY}`，缺少或無效的金鑰會回 HTTP 401。
- API 金鑰在應用程式內建立。Dify Cloud 的 base URL 為 `https://api.dify.ai/v1`，自行架設則使用你自己執行個體的 API base URL。

Dify 的操作畫面（在哪裡新增 HTTP 請求節點、在哪裡建立 API 金鑰、輸出變數怎麼命名）：本文件沒有查閱對應的官方頁面，也沒有實際操作，因此不描述畫面步驟。請以 Dify 官方文件為準：<https://docs.dify.ai/>。

---

## 8. 安全注意事項

這是公開 repo，以下只描述程式的實際行為與使用時應留意的事項。

| 項目 | 實際情況 | 依據 | 使用注意 |
|---|---|---|---|
| `/run-selenium` 有無驗證 | 沒有。兩個打卡服務都沒有金鑰、token、IP 限制或任何驗證機制，任何連得到該埠的人都能呼叫 | `dify-selenium-hr/scripts/app.py:124-134`、`dify-selenium-eip/scripts/app.py:53-104` | 不要把 8081、8082 暴露到不受信任的網路；建議只放在內部網路或用防火牆、反向代理限制來源 |
| 帳號密碼怎麼傳 | 以請求 body 的 JSON 欄位明文傳入，程式本身不提供 TLS（Flask 以 HTTP 提供服務） | `dify-selenium-hr/scripts/app.py:124-134`、`dify-selenium-eip/scripts/app.py:53-104` | 傳輸通道自行用內網、VPN 或前置反向代理加上 HTTPS |
| 服務綁定位址 | 程式碼綁 `0.0.0.0`：HR 8081、EIP 8082、line-bot 5000（以 gunicorn 啟動時 `-b 0.0.0.0:5000`） | `dify-selenium-hr/scripts/app.py:138`、`dify-selenium-eip/scripts/app.py:123`、`line-bot-dify/Dockerfile:7` | 容器內綁 `0.0.0.0` 是容器的常見做法 |
| 主機對外埠 | 三份 compose 的 `ports` 都寫成 `"埠:埠"`，沒有指定主機 IP。Docker 在未指定 IP 時預設發佈在主機的所有網路介面（官方說明：<https://docs.docker.com/engine/network/port-publishing/>，本稿未重新查閱該頁，也未實際啟動容器確認） | 各 `docker-compose.yml` | 若只要本機使用，可自行把 `ports` 改成 `"127.0.0.1:8081:8081"` 這類寫法（未驗證） |
| 帳密有沒有寫進 log | HR：`logging` 只記錄「Navigating to HR login page...」、成功訊息與例外訊息（`app.py:44`、`:90`、`:99`），沒有記錄 `username`、`password` 變數。EIP：只用 `print` 輸出進度與時間（`app.py:63`、`:78`），沒有輸出帳密。EIP 失敗時 `traceback.print_exc()`（`dify-selenium-eip/scripts/app.py:107`）會把完整堆疊輸出到容器 log。例外訊息 `str(e)` 的內容由 Selenium 與 Chromium 產生，是否可能含輸入值，**未驗證** | `dify-selenium-hr/scripts/app.py:44`、`:90`、`:99`；`dify-selenium-eip/scripts/app.py:63`、`:78`、`:107` | 請定期檢查 log 內容 |
| 使用者訊息寫進 log | `line-bot-dify` 會把送給 Dify 的 payload（含使用者傳來的完整文字）寫入 log，也會寫到 stdout 與 `./logs` | `line-bot-dify/dify_client.py:22` | 若使用者可能傳送敏感內容，log 會留下；`./logs` 要控管存取權限 |
| 錯誤時留下的檔案 | HR：失敗時把頁面 HTML 與截圖寫到容器內 `/app/hr_error_<時間戳>.html` 與 `.png`（`app.py:100-112`）。EIP：失敗時把截圖寫到 `/app/scripts/error.png`，因為 `./scripts` 是 bind mount，會出現在主機的 `dify-selenium-eip/scripts/error.png`（`app.py:15`、`:109-110`、`docker-compose.yml:9-10`） | `dify-selenium-hr/scripts/app.py:100-112`；`dify-selenium-eip/scripts/app.py:15`、`:109-110` | 這些檔案可能包含登入後頁面的個人資料；`error.png` 位於程式碼資料夾內，提交或分享該資料夾前請先確認 |
| 失敗回應洩漏內部路徑 | HR 的錯誤回應會把容器內檔案路徑（`html`、`png`）與完整例外訊息回傳給呼叫端 | `dify-selenium-hr/scripts/app.py:116-121` | 呼叫端（Dify）的執行紀錄也會保留這些內容 |
| 機敏設定 | `.env` 已列在 `.gitignore`；`.env.example` 只有佔位符與一個內部網段的範例位址 | `.gitignore`、`line-bot-dify/.env.example` | 不要把真實 `.env` 提交到 repo；若金鑰曾外洩請到 LINE 與 Dify 後台重發 |
| 內部網址 | 程式碼寫死特定公司網域的 HR 與 EIP 網址（`dify-selenium-hr/scripts/app.py:20`、`dify-selenium-eip/scripts/app.py:65`） | `dify-selenium-hr/scripts/app.py:20`；`dify-selenium-eip/scripts/app.py:65` | 其他組織使用需自行修改程式碼 |
| Webhook 簽章 | `line-bot-dify` 以 LINE 簽章驗證來源，驗證失敗回 400 | `line-bot-dify/app.py:36`、`:53-55` | 簽章驗證通過後，任何 LINE 使用者傳文字都會觸發 Dify 呼叫，程式沒有使用者白名單 |
| 開發伺服器 | HR 與 EIP 以 `python3 app.py`（Flask 內建伺服器）執行；Flask 官方文件指出內建伺服器不適合正式環境：<https://flask.palletsprojects.com/en/stable/deploying/> | `dify-selenium-*/Dockerfile:12` | 正式環境請改用 WSGI 伺服器（`line-bot-dify` 已使用 gunicorn） |
| 容器權限 | HR、EIP 的 Chromium 使用 `--no-sandbox`（容器內常見做法）；映像沒有設定非 root 使用者 | `dify-selenium-hr/scripts/app.py:32`、`dify-selenium-eip/scripts/app.py:22`；各 `Dockerfile` | 請搭配網路隔離使用 |

---

## 9. 已知限制與未驗證事項

### 9.1 已知限制

| 編號 | 限制 | 依據 |
|---|---|---|
| L1 | 兩個打卡服務在流程失敗時仍回 HTTP 200，只能靠 `status` 欄位判斷 | `dify-selenium-hr/scripts/app.py:134`、`dify-selenium-eip/scripts/app.py:114` |
| L2 | EIP 服務填入的是隨機時間（`08:40`～`08:55`），不是當下的實際時間。部署前請確認這符合你所在組織的出勤與稽核規定 | `dify-selenium-eip/scripts/app.py:49-50`、`:77-84` |
| L3 | EIP 找不到「確定」按鈕時仍回報 `success` | `dify-selenium-eip/scripts/app.py:99-104` |
| L4 | HR 與 EIP 的登入頁欄位、按鈕以 CSS 選擇器與元素 ID 寫死（例如 `.btn`、`.btn-primary`、`txtAccount`），目標網站改版後會失效 | `dify-selenium-hr/scripts/app.py:48-80`、`dify-selenium-eip/scripts/app.py:67-91` |
| L5 | HR 與 EIP 用 Flask 內建伺服器，`app.run()` 預設多執行緒（Flask 官方 API 文件：「Threaded mode is enabled by default」，<https://flask.palletsprojects.com/en/stable/api/#flask.Flask.run>；Rigel 於 2026-12-03 查閱 Flask 官方文件（#flask.Flask.run，1.0 版變更紀錄：Threaded mode is enabled by default））。同時多個請求會各自啟動一個 Chromium，沒有數量限制。EIP 所有請求共用固定的 `/tmp/selenium-user-data`（`dify-selenium-eip/scripts/app.py:16`、`:27`），每次結束時在 `:119` 刪除，同時多個請求可能互相干擾（推論，未實測） | `dify-selenium-hr/scripts/app.py:138`、`dify-selenium-eip/scripts/app.py:123` |
| L6 | 所有 Python 套件與 Chromium 都沒有鎖定版本，重新建置可能得到不同版本 | 各 `requirements.txt`、各 `Dockerfile` |
| L7 | `requirements.txt` 在 `dify-selenium-*` 並未被 Dockerfile 使用，且 `pillow` 在程式碼中沒有被引用（搜尋 `PIL`、`pillow` 在 `scripts/` 無結果） | `dify-selenium-*/Dockerfile:6-8` |
| L8 | HR 的 log 與錯誤檔案在容器內 `/app/` 下，compose 只掛載 `./scripts`，容器重建後這些檔案會消失（需要保留時請自行加掛 volume） | `dify-selenium-hr/scripts/app.py:14-18`、`:26-27`、`docker-compose.yml:9-10` |
| L9 | `line-bot-dify` 傳給 Dify 的 `user` 固定為 `line-user`，所有 LINE 使用者共用，Dify 端無法以此區分使用者 | `line-bot-dify/dify_client.py:18` |
| L10 | `line-bot-dify` 每則文字訊息都會開一個背景執行緒呼叫 Dify，沒有並行數量或頻率限制 | `line-bot-dify/app.py:51` |
| L11 | `dify-selenium-hr/scripts/app.py.bk` 是無用的舊備份，內容與 HR 無關 | 第 2 節 |

### 9.2 程式問題（已發現，本文件不修）

| 編號 | 問題 | 依據 | 影響 |
|---|---|---|---|
| B1 | HR：若 `webdriver.Chrome(...)` 本身失敗，變數 `driver` 尚未建立，但錯誤處理區塊仍呼叫 `driver.quit()`，會再丟出例外，使 Flask 回 500（HTML 錯誤頁）而不是 JSON | `dify-selenium-hr/scripts/app.py:38-42`、`:114` | 已驗證（Rigel 在 Windows、Selenium 4.54.0 令 driver 建立失敗：回 500 HTML，log 為 `UnboundLocalError`；Quill 引用）。容器內未驗證 |
| B2 | HR：body 是 JSON 但不是物件時回 500；缺少 `Content-Type: application/json` 時回 415（HTML，非 JSON） | `dify-selenium-hr/scripts/app.py:126-127` | 已驗證 |
| B3 | EIP：不合法的請求格式（非 JSON、壞 JSON、非物件）被包成 HTTP 200 的 `error` 回應 | `dify-selenium-eip/scripts/app.py:57` | 已驗證 |
| B4 | `line-bot-dify/docker-compose.yml` 使用 `version: "3.9"` 欄位。Compose 官方文件說明頂層 `version` 已淘汰（obsolete），僅為向後相容而接受，使用時會顯示警告：<https://docs.docker.com/reference/compose-file/version-and-name/>（Rigel 於 2026-12-03 查閱 Compose 官方頁面，原文為：defined by the Compose Specification for backward compatibility；only informative and you'll receive a warning message that it is obsolete if used） | `line-bot-dify/docker-compose.yml:1` | 容器內實際警告字樣未驗證 |

### 9.3 本文件沒有驗證的事項

| 編號 | 項目 |
|---|---|
| U1 | 三個映像的 `docker build`、容器啟動、`docker compose` 指令（撰寫用電腦沒有 Docker） |
| U2 | 容器內 Chromium 與 chromedriver 實際可否啟動 |
| U3 | 對 HR、EIP 網站的實際登入與打卡（刻意不做，不使用任何真實帳號） |
| U4 | 與 LINE 平台的實際整合：reply、push、使用者實際收到的訊息 |
| U5 | 與 Dify 的實際整合：Workflow 回傳格式、輸出變數、逾時行為 |
| U6 | Docker 預設是否在所有網路介面發佈埠（僅引用官方說明，未實測） |
| U7 | LINE webhook 是否必須使用 HTTPS（本稿查閱的兩個官方頁面沒有取得明文） |
| U8 | 在其他版本的 Flask、Python 下 HTTP 錯誤回應是否相同（只驗證過 Flask 3.1.3、Python 3.12） |
| U9 | `.env` 缺少時 `docker compose up` 的實際行為 |
| U10 | HR、EIP 各流程的實際耗時 |
| U11 | 同時多個請求下 HR、EIP 的實際行為（L5 的資源競爭為推論） |

### 9.4 本文件驗證所用環境

| 項目 | 內容 |
|---|---|
| 作法 | 在獨立的 Python 虛擬環境以 Flask test client 呼叫端點，只送假資料（空物件、只有 `username`、非 JSON 等），沒有啟動 Chromium，沒有連到 HR、EIP、LINE、Dify |
| Python | 3.12.10（Windows） |
| 套件 | Flask 3.1.3、Werkzeug 3.1.9、Selenium 4.54.0、line-bot-sdk 3.28.0、requests 2.34.2、gunicorn 27.0.1 |
| 與正式容器的差異 | 正式容器是 Python 3.9 或 3.11 的 Debian 映像，套件版本由建置當下決定，兩者可能不同 |

---

## 10. 授權

本 repo 使用 **MIT License**，著作權標示為 `Copyright (c) 2025 georgechiu`，全文見根目錄 `LICENSE`。

MIT License 只涵蓋本 repo 的程式碼。HR、EIP、LINE、Dify 等第三方服務各有自己的使用條款，使用這些服務的自動化行為是否被允許，需依各服務與你所屬組織的規定自行確認，本 repo 與本文件不做保證。
