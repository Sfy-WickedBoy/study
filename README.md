# zero to tech

一个从零搭到线上的全栈练习：个人主页 + 文字实验室。

前端 Next.js 静态导出，后端 FastAPI，SQLite 存历史，Nginx 托管静态文件并把 `/api/` 反代给后端，跑在一台云服务器上。

## 它是什么

两个页面。

**个人主页** `/` —— 介绍、作品入口、座右铭。文案默认写在前端 `data/site.js` 里，页面打开后再去 `/api/profile` 取一份覆盖，所以改后端数据不用重新构建前端。

**文字实验室** `/text-lab` —— 贴一段中文，返回三样东西：情感分数（0–1）、情感判断（偏积极 / 中性 / 偏消极）、带声调的拼音。结果顺手存进数据库，点右上角"历史记录"能看到这个浏览器之前分析过的句子。

"这个浏览器"是字面意思：历史按 cookie 里的 `session_id` 隔离，换一个无痕窗口就看不到上一份。

## 技术栈

| 层 | 选型 | 说明 |
|---|---|---|
| 前端 | Next.js 15（App Router）+ React 19 | 路由靠文件夹结构；`output: 'export'` 产出纯静态文件 |
| 动效 | anime.js 4 | 卡片错开飞入、分数打散后归位 |
| 样式 | 手写 CSS，8 个文件 | 变量 / 布局 / 卡片 / 响应式分开，没用 UI 框架 |
| 后端 | FastAPI + Pydantic | 三个接口，请求体校验交给 Pydantic |
| 文本处理 | SnowNLP + pypinyin | 情感分和拼音都在本地算，不调外部 API |
| 存储 | SQLite（标准库 `sqlite3`） | 单文件，零运维 |
| 部署 | Nginx + systemd | 静态文件给 Nginx，`/api/` 反代到 `127.0.0.1:8000` |

## 目录结构

```
app/                  Next.js 路由，文件夹即路径
  page.jsx            /
  text-lab/page.jsx   /text-lab
components/           页面与卡片组件（HomeView / TextLabView / InputCard / ResultCard / HistoryModal）
css/                  8 个样式文件，按职责拆开
data/site.js          文案与默认数据，和组件解耦
backend/
  main.py             FastAPI 应用，三个接口 + CORS + cookie 会话
  storage.py          SQLite 建表与读写
  handmade.py         不依赖框架的 http.server 版本，用来对照理解
  history.db          数据库文件（不入库）
```

`handmade.py` 是个对照物：同样的 `/api/profile`，用标准库 `http.server` 手写一遍，再换成 FastAPI，能看清框架到底替我们做了什么。

## 本地跑起来

需要 Python 3.10+ 和 Node.js 18+。

**1. 后端**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # 填入允许的前端地址
fastapi dev main.py                # http://127.0.0.1:8000，改代码自动重载
```

`.env` 里只有一个变量：

```
ALLOWED_ORIGINS=http://localhost:3000
```

**2. 前端**

另开一个终端，在项目根目录：

```bash
npm install
cp .env.example .env.local         # 已有则跳过
npm run dev                        # http://localhost:3000
```

`.env.local` 里也只有一行：

```
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

**3. 验证**

打开 http://localhost:3000/text-lab，贴一句话点"开始分析"。想直接看接口：

```bash
curl -X POST localhost:8000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"text":"今天天气不错"}'
```

## 接口

| 方法 | 路径 | 作用 | 备注 |
|---|---|---|---|
| GET | `/api/profile` | 首页文案 | 无参数 |
| POST | `/api/analyze` | 分析文本 | 请求体 `{"text": "..."}`，写入历史后返回结果 |
| GET | `/api/history?limit=10` | 当前会话的历史 | 按 `created_at` 倒序，默认 10 条 |

`/api/analyze` 和 `/api/history` 会读 cookie 里的 `session_id`，没有就新发一个（HttpOnly、SameSite=Lax、30 天）。返回体里不带这个 id，它只走 cookie。

## 数据表

一张表：

```sql
CREATE TABLE history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT,      -- 属于哪个浏览器会话
    text TEXT,            -- 原文
    score REAL,           -- 情感分 0–1
    label TEXT,           -- 偏积极 / 中性 / 偏消极
    pinyin TEXT,          -- 带声调拼音
    created_at TEXT       -- UTC ISO 时间
);
CREATE INDEX idx_history_session_created ON history(session_id, created_at);
```

索引是 `(session_id, created_at)`，因为唯一的查询就是"这个会话最近的 N 条"。

## 部署到服务器

前提：服务器上已装好 Python 3.10+、Node.js 18+ 和 Nginx。

**1. 拉取代码**

```bash
cd ~/zero-to-tech
git pull
```

**2. 前端：装依赖、写配置、构建**

```bash
npm install
cp .env.example .env.production   # NEXT_PUBLIC_API_BASE_URL 留空：前端走同源 /api，由 Nginx 转发
npm run build                     # 产物进 out/，由 Nginx 提供服务
```

**3. 后端：建环境、装依赖、写配置**

```bash
cd backend
python3 -m venv --prompt=zero-to-tech .venv   # 首次部署才需要
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # ALLOWED_ORIGINS 填 http://服务器IP
```

**4. 后端：委托给 systemd**（首次部署才需要）

新建 `/etc/systemd/system/zero-backend.service`：

```ini
[Unit]
Description=zero-to-tech backend

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/zero-to-tech/backend
ExecStart=/home/ubuntu/zero-to-tech/backend/.venv/bin/fastapi run --host 127.0.0.1
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start zero-backend     # 启动
sudo systemctl enable zero-backend    # 开机自启
sudo systemctl status zero-backend    # 看到 active (running) 就对了
```

**5. Nginx：静态文件 ＋ `/api/` 反向代理**（首次部署才需要）

编辑 `/etc/nginx/sites-enabled/default`：

```nginx
server {
    listen 80 default_server;
    server_name _;

    root /home/ubuntu/zero-to-tech/out;
    index index.html;

    location / {
        try_files $uri $uri.html $uri/ =404;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8000;     # 末尾不要加斜杠

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

**6. 安全组 / 防火墙**

只放行 **22（SSH）** 和 **80（HTTP）**。**8000 不要放行**——后端只监听 `127.0.0.1`，由 Nginx 转发进去。

**7. 验证**

```bash
curl localhost/api/profile        # 服务器本机，注意不带端口
```

浏览器访问 `http://服务器IP`，做一次分析、看一眼历史记录。换个无痕窗口再试，两边的历史应该互相看不到。

## 日常发布

```bash
cd ~/zero-to-tech
git pull

npm run build                          # 前端改了才需要
sudo systemctl restart zero-backend    # 后端改了才需要
```

## 常用运维命令

```bash
sudo systemctl status zero-backend     # 看状态
sudo systemctl restart zero-backend    # 重启
sudo systemctl stop zero-backend       # 停掉
journalctl -u zero-backend -f          # 实时看日志（Ctrl+C 退出）
journalctl -u zero-backend -n 50       # 看最后 50 行

sudo nginx -t                          # 改完 Nginx 配置先验语法
sudo systemctl reload nginx            # 再让它重读
```

## 几个取舍

**为什么静态导出，而不是 `next start`。** 静态产物交给 Nginx，服务器上就只剩一个 Python 服务要管，少一个 Node 进程和一份内存。代价是没有 SSR 和增量渲染，首页文案得靠前端 `fetch` 补，首屏会先用 `site.js` 的默认值顶一下。

**为什么用 HttpOnly Cookie 存会话，而不是 localStorage。** `localStorage` 里的东西 JS 随时能读，一次 XSS 就被拿走；HttpOnly 的 cookie 脚本读不到。代价是跨域请求必须带 `credentials: "include"`，后端 CORS 也不能写 `*`，只能列具体来源——所以有了 `ALLOWED_ORIGINS`。

**为什么历史记录点开才请求。** 进页面就拉，等于每次访问都多发一个请求，而多数人不会看历史。代价是第一次点开有短暂空白，用"还没有记录"兜住。

**为什么情感分析用 SnowNLP 而不是调大模型。** 本地算，零成本、离线、毫秒级返回，适合这种随手一贴的场景。代价见下面第一条。

## 待改进

1. **情感判断偏粗。** SnowNLP 是通用语料训的模型，对反讽、网络用语、专业领域词都不准，分数只能当粗筛，不能当结论。
2. **并发写会锁。** 每个请求 `sqlite3.connect` 新建连接，没开 WAL，同时写入多时会出现 `database is locked`。改法是启动时 `PRAGMA journal_mode=WAL`，或者换连接池。
3. **会话隔离不防伪造。** 它只保证"看不到别人的历史"，不保证"历史是你的"——拿到 `session_id` 就能读对应记录。要做真的多用户，得上登录和鉴权。
4. **没有限流。** `POST /api/analyze` 可以被刷，SnowNLP 单次几十毫秒，刷起来会占满 worker。
