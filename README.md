# dnhy-space

个人空间：日程管理 + Deadline 进度 + 随想 / 手记 / 文稿，按时间线展示。前台是 Next.js 站点，后台是 Vben Admin 5，接口由 ABP Framework（.NET 10）提供。

- 公开站点（时间线、详情、评论、点赞、Deadline 进度）：`Yume/`（Next.js 16 + Tailwind v4）
- 管理后台（写内容、管日程、管 Deadline、清理评论）：`admin/`（Vue 3 + Vite + Ant Design Vue）
- 接口服务（ABP + PostgreSQL + OpenIddict）：`backend/`

## 技术栈

| 模块 | 技术 |
| --- | --- |
| 后端 | ABP 10.7 / .NET 10 / EF Core 10 / PostgreSQL 17 / OpenIddict 7 |
| 前台 | Next.js 16（App Router、Turbopack）/ Tailwind CSS v4 / next-auth（GitHub）/ react-markdown |
| 后台 | Vben Admin 5.8 / Vue 3 / Vite 8 / Ant Design Vue / md-editor-v3 |
| 部署 | Docker Compose（postgres + migrator + api + web + admin） |

## 目录结构

```
backend/   ABP 分层解决方案（Domain / Application / EF Core / HttpApi.Host / DbMigrator）
Yume/      Next.js 公开站点
admin/     Vben Admin 5 管理后台（保留 apps/web-antd）
docs/      架构说明
```

## 本地开发

> 完整的环境要求、验证清单与故障排查见 [`STARTUP.md`](STARTUP.md)。

### 1. 数据库

```powershell
docker run -d --name dnhy-postgres -p 5433:5432 `
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=DnhySpace `
  -v dnhy_pgdata:/var/lib/postgresql/data postgres:17-alpine
```

### 2. 后端（http://localhost:44300）

```powershell
$env:DOTNET_ROOT="$env:USERPROFILE\.dotnet"
$env:PATH="$env:DOTNET_ROOT;$env:DOTNET_ROOT\tools;$env:PATH"

cd backend/src/DnhySpace.DbMigrator
dotnet run          # 建表 + 种子数据 + 管理员账号

cd ../DnhySpace.HttpApi.Host
dotnet run --launch-profile "DnhySpace.HttpApi.Host"
```

> 不要省略 `--launch-profile`：`launchSettings.json` 里第一个 profile 是 `IIS Express`（`https://localhost:44345`），
> 默认启动会导致后台 `/connect/token` 报 `ECONNREFUSED` / `502`。

Swagger：<http://localhost:44300/swagger>

### 3. 前台（http://localhost:3000）

```powershell
cd Yume
Copy-Item .env.example .env.local   # 若无
npm install
npm run dev
```

`Yume/.env.local` 关键项：

```
ABP_API_BASE_URL=http://localhost:44300
AUTH_URL=http://localhost:3000
AUTH_SECRET=<随机 32+ 字符>
VISITOR_JWT_SECRET=<与后端 VisitorToken:Secret 一致>
AUTH_GITHUB_ID=          # 留空则前台隐藏登录入口
AUTH_GITHUB_SECRET=
```

### 4. 后台（http://localhost:5666）

```powershell
cd admin
pnpm install
pnpm dev:antd
```

默认管理员：`admin` / `ChangeMe_123456`（由 DbMigrator 写入，可用 `App:AdminPassword` 或环境变量覆盖）。

## 认证模型

- **管理员**：ABP Identity + OpenIddict 密码模式。后台向 `/connect/token` 换取 `access_token` / `refresh_token`，请求携带 `Authorization: Bearer`。
- **访客**：前台用 GitHub 登录后，由 Next.js 用 `VISITOR_JWT_SECRET` 签发 5 分钟短令牌（HS256，claims：`github_id` / `github_login` / `name` / `picture` / `role`），后端以独立的 `Visitor` JwtBearer 方案校验；只能创建/删除自己的评论与点赞。
- 匿名访客仅可读取公开内容、评论列表与点赞数。

## 主要接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/posts/public` | 公开时间线（分页、可按类型或所属集合筛选；归档内容不返回） |
| GET | `/api/posts/public/{id}` | 公开详情（私密或已归档内容返回 404） |
| GET | `/api/posts/public/version` | 内容版本号（前台轮询自动刷新） |
| GET | `/api/post-collections/public?Kind=1` | 公开专栏/分类列表（含内容数与最近内容，用于悬停菜单） |
| GET | `/api/post-collections/public/{id}` | 集合详情（含时间轴内容，用于专栏时间轴页） |
| GET/POST/PUT/DELETE | `/api/post-collections` | 管理员专栏/分类管理 |
| GET/POST/PUT/DELETE | `/api/posts` | 管理员内容管理（可按 `IsArchived` 筛选） |
| POST | `/api/posts/{id}/archive`、`/unarchive` | 归档 / 取消归档（归档后仅后台可见） |
| GET | `/api/comments?PostId=` | 评论列表 |
| POST | `/api/comments` | 访客发表评论 |
| DELETE | `/api/comments/{id}/mine` | 访客删除自己的评论 |
| POST | `/api/likes/toggle` | 访客点赞/取消 |
| GET | `/api/likes/status/{postId}` | 点赞状态 |
| GET/POST/PUT/DELETE | `/api/schedules` | 管理员日程（含完成状态切换） |
| GET | `/api/deadlines/public` | 公开 Deadline 列表（含进度与状态） |
| GET | `/api/deadlines/public/version` | Deadline 版本号（前台轮询自动刷新） |
| GET/POST/PUT/DELETE | `/api/deadlines` | 管理员 Deadline 管理 |
| GET | `/api/dashboard/summary` | 后台统计 |
| POST | `/api/files/upload` | 图片上传（ABP BlobStoring FileSystem） |
| GET | `/api/files/{blobName}` | 图片读取（前台 `/api/files/*` 代理） |

## Docker 部署

> 生产环境（Vercel 前端 + 云服务器后端）的完整流程见 [DEPLOYMENT.md](./DEPLOYMENT.md)。

在仓库根目录执行（compose 文件位于 `docs/`，构建上下文指向仓库根目录）：

```bash
cp docs/.env.example .env
# 按需修改 .env：密码、密钥、对外地址（API_PUBLIC_URL / WEB_PUBLIC_URL / ADMIN_PUBLIC_URL）
docker compose -f docs/docker-compose.yml --env-file .env up -d --build api
```

- 前台：<http://localhost:3000>（可加 `web` 服务一起启动）
- 后台：<http://localhost:8081>（可加 `admin` 服务一起启动）
- 接口：<http://localhost:8080>
- PostgreSQL 默认只绑定 `127.0.0.1`，仅容器网络内可达，不暴露公网。
- `migrator` 是一次性容器，完成迁移后退出；`api` 通过 `service_completed_successfully` 等待它。
- 图片数据在 `dnhy_blobs` 卷，数据库在 `dnhy_pgdata` 卷。
- 后台容器内 nginx 把 `/api-proxy/**` 反代到 `api:8080`，因此后台与接口同源，无需额外 CORS。
- 若在前面再加一层 HTTPS 反向代理，把 `*_PUBLIC_URL` 改成 `https://...`，并保留 `AuthServer__DisableTransportSecurityRequirement=true`（容器内仍是 HTTP）。

### 暂用 IP 部署（前端 Vercel + 后端/数据库在本机）

1. 云服务器安全组只放行 `22`、`80`、`443`、`8080`（API 端口），不要放行 `5433`。
2. `.env` 中设置：
   - `API_PUBLIC_URL=http://<服务器IP>:8080`
   - `WEB_PUBLIC_URL=https://<项目>.vercel.app`
   - `ADMIN_PUBLIC_URL=http://<服务器IP>:8081`（部署后台时）
3. 只启动后端与数据库：`docker compose -f docs/docker-compose.yml --env-file .env up -d --build api`
4. Vercel 的 `ABP_API_BASE_URL` 填 `http://<服务器IP>:8080`；前端服务端与 API 走 HTTP 是允许的，浏览器只访问 Vercel 同源接口。
5. 验证：`curl http://<服务器IP>:8080/api/posts/public` 能返回 JSON。
6. HTTP 明文会把访客令牌暴露给链路中间人；拿到域名或使用 `sslip.io` 之类的免费解析后，建议立即换成 HTTPS。

## 上线前检查

1. 修改 `ADMIN_PASSWORD`、`AUTH_SECRET`、`VISITOR_JWT_SECRET`、`StringEncryption:DefaultPassPhrase`。
2. 在 GitHub 创建 OAuth App，回调地址填 `{WEB_PUBLIC_URL}/api/auth/callback/github`。
3. 把 `App:CorsOrigins`（compose 中由 `WEB_PUBLIC_URL` / `ADMIN_PUBLIC_URL` 生成）改成真实域名。
4. 迁移完成后可用管理员账号登录后台修改密码。

## 架构说明

更详细的模块划分与数据模型见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)。
