# 本地启动指南

本文档为 `dnhy-space` 的本地开发启动说明，所有命令与端口均经实际验证。

## 1. 组成与端口

| 模块 | 目录 | 技术栈 | 本地地址 |
| --- | --- | --- | --- |
| 数据库 | Docker 容器 `dnhy-postgres` | PostgreSQL 17 | `localhost:5433` |
| 接口服务 | `backend/` | ABP 10 / .NET 10 | <http://localhost:44300>（Swagger `/swagger`） |
| 公开站点 | `Yume/` | Next.js 16 / Tailwind v4 | <http://localhost:3000> |
| 管理后台 | `admin/` | Vben Admin 5 / Vite | <http://localhost:5666> |

后台与前台共用同一套 ABP 接口：

- 后台开发环境请求 `/api-proxy/**`，由 Vite 代理去掉前缀转发到 `http://localhost:44300`。
- 前台 Server Component 通过 `.env.local` 的 `ABP_API_BASE_URL` 服务端直连 ABP。

## 2. 环境要求

| 工具 | 版本要求 | 本项目已验证版本 |
| --- | --- | --- |
| .NET SDK | 10.0+ | 10.0.403 |
| Node.js | 前台 20+；后台要求 `^22.18.0 \|\| ^24.12.0` | v23.9.0（仅警告，可运行） |
| npm | 10+ | 10.9.2 |
| pnpm | 后台要求 `>=11` | 10.7.1（`pnpm dev:antd` 可用；如遇 install 报错可用 `corepack enable` 升级） |
| Docker Desktop | 28+ | 28.4.0（含 Compose v2.39.4） |

## 3. 首次启动（初始化）

只需在首次克隆、或后端新增 EF 迁移后执行一次。

### 3.1 启动 Docker 并创建数据库

Docker Desktop 需要先运行；若 `docker ps` 报
`open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified`，
请先启动 Docker Desktop（`com.docker.service` 无法用非管理员权限手动启动，直接拉起桌面端即可）：

```powershell
Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"
# 等待就绪
docker info --format "{{.ServerVersion}}"
```

首次创建容器：

```powershell
docker run -d --name dnhy-postgres -p 5433:5432 `
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=DnhySpace `
  -v dnhy_pgdata:/var/lib/postgresql/data postgres:17-alpine
```

之后只需启动已有容器（数据保留在 `dnhy_pgdata` 卷中）：

```powershell
docker start dnhy-postgres
docker exec dnhy-postgres pg_isready -U postgres -d DnhySpace
```

### 3.2 恢复依赖

```powershell
# 前台
cd Yume
Copy-Item .env.example .env.local -ErrorAction SilentlyContinue   # 已有 .env.local 则跳过
npm install

# 后台
cd ..\admin
pnpm install
```

`Yume/.env.local` 关键项（`VISITOR_JWT_SECRET` 必须与后端 `VisitorToken:Secret` 一致）：

```ini
ABP_API_BASE_URL=http://localhost:44300
NEXT_PUBLIC_SITE_NAME=dnhy-space
AUTH_URL=http://localhost:3000
AUTH_SECRET=<随机 32+ 字符>
VISITOR_JWT_SECRET=<与后端一致的 32+ 字符>
AUTH_GITHUB_ID=          # 留空则前台隐藏登录入口
AUTH_GITHUB_SECRET=
```

### 3.3 建表 + 种子数据

```powershell
cd backend\src\DnhySpace.DbMigrator
dotnet run
```

看到 `Successfully completed host database migrations.` 即完成。该步骤幂等，可重复执行。
它会创建全部表（含 `AppDeadlines`）并写入管理员账号 `admin` / `ChangeMe_123456`。

## 4. 日常启动

开 **4 个终端**，按顺序执行：

### 终端 1 — 数据库

```powershell
docker start dnhy-postgres
```

### 终端 2 — 后端接口（http://localhost:44300）

```powershell
cd backend\src\DnhySpace.HttpApi.Host
dotnet build
dotnet run --launch-profile "DnhySpace.HttpApi.Host"
```

> ⚠️ **必须显式指定 `--launch-profile "DnhySpace.HttpApi.Host"`。**
> 若不指定（例如直接用 VS Code 的 `IIS Express` 配置启动），会监听 `https://localhost:44345`，
> 后台登录将报 `ECONNREFUSED` / `502 Bad Gateway`。

### 终端 3 — 前台站点（http://localhost:3000）

```powershell
cd Yume
npm run dev
```

### 终端 4 — 管理后台（http://localhost:5666）

```powershell
cd admin
pnpm dev:antd
```

首次启动 Vite 需要约 30–40 秒预热，出现
`VITE v8.3.5 ready` 与 `Local: http://localhost:5666/` 即就绪。

## 5. 验证清单

```powershell
# 数据库
docker exec dnhy-postgres pg_isready -U postgres -d DnhySpace

# 后端
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:44300/api/abp/application-configuration
curl.exe -s http://localhost:44300/api/posts/public

# 前台（应返回 200，且页面含时间线/到期日内容）
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:3000/
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:3000/deadlines

# 后台静态页 + 代理链路
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:5666/
curl.exe -s -o NUL -w "%{http_code}`n" http://localhost:5666/api-proxy/api/posts/public
```

后台登录（OpenIddict 密码模式）验证：

```powershell
$body = @{
  grant_type = 'password'
  client_id  = 'DnhySpace_Admin'
  username   = 'admin'
  password   = 'ChangeMe_123456'
  scope      = 'DnhySpace offline_access'
}
$r = Invoke-WebRequest http://localhost:5666/api-proxy/connect/token -Method Post -Body $body -UseBasicParsing
$r.StatusCode          # 期望 200
($r.Content | ConvertFrom-Json).token_type   # 期望 Bearer
```

## 6. 可选：一键启动脚本

如需脚本化，可在仓库根目录新建 `scripts/dev-up.ps1`，内容如下，然后在仓库根目录执行它：

```powershell
$root = "z:\Project\dnhy-space"

# 1. Docker
if (-not (docker info --format "{{.ServerVersion}}" 2>$null)) {
  Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"
  do { Start-Sleep 5 } while (-not (docker info --format "{{.ServerVersion}}" 2>$null))
}
docker start dnhy-postgres | Out-Null

# 2. 后端 / 前台 / 后台，各开一个窗口
Start-Process powershell "-NoExit", "-Command", "cd '$root\backend\src\DnhySpace.HttpApi.Host'; dotnet run --launch-profile 'DnhySpace.HttpApi.Host'"
Start-Process powershell "-NoExit", "-Command", "cd '$root\Yume'; npm run dev"
Start-Process powershell "-NoExit", "-Command", "cd '$root\admin'; pnpm dev:antd"
```

## 7. 故障排查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `docker` 报 `open //./pipe/dockerDesktopLinuxEngine` | Docker Desktop 未启动 | 启动 Docker Desktop，等待 `docker info` 有输出 |
| 后台登录报 `AggregateError [ECONNREFUSED]` 或 `/connect/token` 返回 `502` | 后端未监听 44300（多半用了 IIS Express 配置，监听 44345） | 用 `--launch-profile "DnhySpace.HttpApi.Host"` 重启后端；并确认 `Get-NetTCPConnection -State Listen -LocalPort 44300` 有结果 |
| `dotnet build` 报 `MSB3027` / `MSB3021`：文件被 `IIS Express Worker Process` 锁定 | 残留的 IIS Express 进程占着 `bin\Debug` 的 DLL | `Get-Process iisexpress \| Stop-Process -Force` 后重新 build |
| 端口 5432 被占用、`psql` 连接被拒（密码认证失败） | 本机安装了 PostgreSQL Windows 服务，与本项目无关 | 项目使用 5433 的容器，忽略本机 5432 服务即可 |
| `dotnet run` 报连接数据库失败，日志出现 `An error occurred using the connection to database '' on server ''` | 数据库容器未启动或端口不对 | `docker start dnhy-postgres`；确认 `backend/src/DnhySpace.DbMigrator/appsettings.json` 与 HttpApi.Host 的 `ConnectionStrings:Default` 为 `Port=5433` |
| 前台访客评论/点赞 401 | `VISITOR_JWT_SECRET` 前后端不一致 | 使 `Yume/.env.local` 与后端 `appsettings.json` 的 `VisitorToken:Secret` 保持一致后重启两侧 |
| 后台启动提示 `Unsupported engine: wanted ... current v23.x` | Node 版本不在 Vben 声明范围内 | 仅为警告；若构建异常，切到 Node 22.18+/24.12+ |
| 前台页面能开但无数据 | 后端未启动或 `ABP_API_BASE_URL` 错误 | 校验 `Yume/.env.local`，并访问 `http://localhost:44300/api/posts/public` |
| 前台 dev server 自行退出，日志出现 `Your version of Next.js is affected by a known security vulnerability` | Next.js `experimental.agentUpgrade` 升级提醒会中断 `next dev`（16.4 起引入） | 已升级到 `next@16.5.0` 消除该问题；若将来再次出现，可在 `Yume/next.config.ts` 中设置 `experimental.agentUpgrade: false` 临时屏蔽，或升级 Next.js |
| 端口被占用 | 上一次的进程未退出 | `Get-NetTCPConnection -State Listen -LocalPort 3000,44300,5666` 查出 `OwningProcess` 后 `Stop-Process -Id <PID>` |

## 8. 生产/容器化启动（Docker Compose）

```powershell
cd docs
Copy-Item .env.example .env      # 修改密码、密钥、对外域名
docker compose up -d --build
```

| 服务 | 地址 |
| --- | --- |
| 前台 | <http://localhost:3000> |
| 后台 | <http://localhost:8081> |
| 接口 | <http://localhost:8080> |

- `migrator` 为一次性容器，迁移完成后退出；`api` 通过 `service_completed_successfully` 等待它。
- 数据卷：数据库 `dnhy_pgdata`，上传文件 `dnhy_blobs`。
- 后台容器内 nginx 将 `/api-proxy/**` 反代到 `api:8080`，与接口同源，无需额外 CORS。

上线前务必替换 `ADMIN_PASSWORD`、`AUTH_SECRET`、`VISITOR_JWT_SECRET`、`StringEncryption:DefaultPassPhrase`，
并把 `*_PUBLIC_URL` 改成真实域名。详见 [README.md](./README.md#上线前检查)。

## 9. 常用命令

```powershell
# 后端：新增迁移
cd backend
dotnet ef migrations add <Name> -p src/DnhySpace.EntityFrameworkCore -s src/DnhySpace.HttpApi.Host
# 应用迁移
cd src/DnhySpace.DbMigrator; dotnet run

# 前端检查
cd Yume;  npm run lint
cd admin; pnpm lint
```

## 10. 已知事项

- **Next.js 版本**：前台已升级至 `next@16.5.0`（配套 `eslint-config-next@16.5.0`），
  此前 `16.4.2` 存在的安全漏洞提醒会导致 `next dev` 中断，升级后不再出现。
  升级同时带来的 `eslint-plugin-react-hooks@7` 新规则 `react-hooks/set-state-in-effect`
  已通过改造 `src/components/theme-toggle.tsx`（改用 `useSyncExternalStore`）适配，`npm run lint` 通过。
- `Yume/AGENTS.md` 顶部/底部的 `nextjs-agent-*` 注释块由 `next dev` 自动写入，属正常现象。

