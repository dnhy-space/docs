# dnhy-space 部署手册

前端部署在 Vercel，后端与数据库部署在阿里云轻量应用服务器（Docker Compose），代码通过 GitHub Actions 自动构建发布。

```
访客浏览器 ──HTTPS──> Vercel (Yume)  ──服务端 HTTP──> 服务器:8080 (ABP)
管理员浏览器（HTTPS）──> Vercel (admin) ──rewrite 代理──> 服务器:8080 (ABP)
                                                        └── Docker 内网 ──> PostgreSQL
```

## 1. 组成与地址

| 模块 | 仓库 | 部署位置 | 地址 |
| --- | --- | --- | --- |
| 后端 API | `dnhy-space/backend` | 服务器 Docker | `http://59.110.67.232:8080` |
| 数据库 | 同上（compose 中的 `postgres`） | 服务器 Docker | 仅容器网络 + `127.0.0.1:5433` |
| 公开站点 | `dnhy/Yume` | Vercel | `https://dnhy-yume.vercel.app` |
| 管理后台 | `dnhy-space/admin` | Vercel | `https://dnhy-admin.vercel.app` |

本地开发端口见 [STARTUP.md](./STARTUP.md)，架构说明见 [ARCHITECTURE.md](./ARCHITECTURE.md)。

## 2. 域名规划

| 域名 | 指向 | 说明 |
| --- | --- | --- |
| `dnhy.space` | Vercel 项目 `dnhy-yume` | 公开站点 |
| `www.dnhy.space` | Vercel 项目 `dnhy-admin` | 管理后台 |
| `api.dnhy.space`（可选，后续） | `59.110.67.232` + Caddy | 后端 HTTPS，需先完成 ICP 备案 |

Vercel 在境外，域名指向 Vercel 不需要备案；域名解析到**中国大陆服务器**的 80/443 则必须完成 ICP 备案，否则会被运营商拦截。

## 3. 服务器准备

### 3.1 规格与系统

- 阿里云轻量应用服务器，公网 IP `59.110.67.232`
- .NET 编译对内存敏感，建议 ≥2 vCPU / 4 GB，并务必配置 swap：

```bash
sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 3.2 防火墙

在控制台「防火墙」中添加（不是 ECS 安全组）：

| 协议 | 端口 | 用途 |
| --- | --- | --- |
| TCP | 22 | SSH |
| TCP | 80 | HTTP（后续反代/证书） |
| TCP | 443 | HTTPS |
| TCP | 8080 | ABP API |

**不要**开放 `5433`（PostgreSQL 已绑定 `127.0.0.1`）。后续接入 HTTPS 反代后可删除 `8080` 规则。

### 3.3 Docker

```bash
docker --version && docker compose version
```

### 3.4 自托管 Runner

组织策略禁止了 Deploy keys，因此仓库拉取鉴权交给 GitHub Actions 的 `GITHUB_TOKEN`，服务器上跑自托管 runner：

```bash
mkdir -p ~/actions-runner && cd ~/actions-runner
# 从 仓库 Settings → Actions → Runners → New self-hosted runner 获取下载地址与 token
./config.sh --url https://github.com/dnhy-space/backend --token <TOKEN>
sudo ./svc.sh install && sudo ./svc.sh start

# runner 用户必须能用 docker
sudo usermod -aG docker admin
sudo systemctl restart 'actions.runner.*'
```

验证：仓库 Settings → Actions → Runners 显示 **Idle**，`~/.runner` 中包含默认标签 `self-hosted`、`linux`、`x64`。

## 4. 服务器环境变量

`.env` 放在**仓库之外**，CI 检出代码不会覆盖它：`/opt/dnhy-space/.env`。

```ini
# PostgreSQL
POSTGRES_USER=postgres
POSTGRES_PASSWORD=<强密码>
POSTGRES_DB=DnhySpace
POSTGRES_PORT=5433
# 镜像地址（Docker Hub 不可达时改为镜像站或 ACR）
POSTGRES_IMAGE=postgres:17-alpine

# 端口与对外地址
API_PORT=8080
TZ=Asia/Shanghai
API_PUBLIC_URL=http://59.110.67.232:8080
ADMIN_PUBLIC_URL=https://dnhy-admin.vercel.app
WEB_PUBLIC_URL=https://dnhy-yume.vercel.app

# 初始管理员（仅首次迁移时创建）
ADMIN_EMAIL=admin@dnhy-space.local
ADMIN_PASSWORD=<强密码>

# 后端密钥
STRING_ENCRYPTION_PASSPHRASE=<openssl rand -hex 32>
VISITOR_JWT_SECRET=<openssl rand -hex 32，必须与 Vercel 端一致>

# 前端（Vercel 上也要配同名变量）
NEXT_PUBLIC_SITE_NAME=dnhy-space
AUTH_SECRET=<openssl rand -hex 32>
AUTH_GITHUB_ID=
AUTH_GITHUB_SECRET=
```

```bash
sudo chmod 600 /opt/dnhy-space/.env
sudo chown admin:admin /opt/dnhy-space/.env   # runner 以 admin 身份读取
```

## 5. 后端部署

编排文件：[backend/docker-compose.yml](../backend/docker-compose.yml)，包含三个服务：

| 服务 | 作用 |
| --- | --- |
| `postgres` | PostgreSQL 17，端口绑定 `127.0.0.1`，数据卷 `dnhy_pgdata` |
| `migrator` | 一次性任务：建表、写入种子数据与管理员账号，成功后退出 |
| `api` | ABP HTTP API，镜像挂载 `dnhy_blobs` 保存上传文件 |

`api` 通过 `depends_on.migrator: service_completed_successfully` 等待迁移结束，新增 EF 迁移不需要手工执行 `dotnet run`。

### 5.1 首次手动部署

```bash
cd /home/admin/actions-runner/_work/backend/backend    # 或任意已检出的副本
docker compose --env-file /opt/dnhy-space/.env up -d --build api
```

### 5.2 自动化（push 即发布）

[backend/.github/workflows/deploy-api.yml](../backend/.github/workflows/deploy-api.yml)：

1. `Check docker access` — runner 无 docker 权限时立即失败并提示修复命令
2. `Checkout` — 自建 `git clone --depth 1`，最多重试 6 次并强制 HTTP/1.1（服务器到 github.com 链路不稳定）
3. `Ensure postgres image` — 本地缺失时依次尝试 `docker.m.daocloud.io`、`docker.1ms.run` 等镜像站，成功后打本地标签
4. `Check env file` — `/opt/dnhy-space/.env` 缺失时直接报错
5. `Rebuild and restart api` — **串行**构建 `api`、`migrator`（并行会拖垮小规格实例），再 `up -d`
6. `Health check` — 轮询 `/api/posts/public`，连续 3 次 500 立即失败并输出容器日志

## 6. 前端部署（Vercel）

Vercel 团队：`dnhys-projects`；两个项目分别来自两个仓库。CLI 已本地登录（`vercel whoami` → `dnhy`）。

### 6.1 admin（`dnhy-space/admin`）

项目设置：

| 项 | 值 |
| --- | --- |
| Root Directory | 仓库根 |
| Install Command | `pnpm install` |
| Build Command | `pnpm build:antd` |
| Output Directory | `apps/web-antd/dist` |
| Node.js Version | 24.x（`engines.node` 要求 `^22.18.0 \|\| ^24.12.0`） |

以上由 [admin/vercel.json](../admin/vercel.json) 固定。

**为什么必须走 rewrite**：admin 是纯浏览器 SPA，页面在 HTTPS 下直接调用 `http://IP:8080` 会被浏览器按混合内容拦截。用 Vercel 做同源反代后，浏览器只访问 admin 自己的域名：

```json
"rewrites": [
  { "source": "/api-proxy/:path*",    "destination": "http://59.110.67.232:8080/:path*" },
  { "source": "/api/app/file/:path*", "destination": "http://59.110.67.232:8080/api/app/file/:path*" },
  { "source": "/:path*",              "destination": "/index.html" }
]
```

- `/api-proxy/**`：`VITE_GLOB_API_URL=/api-proxy`，同源调用，**不需要后端 CORS**
- `/api/app/file/**`：上传接口返回的相对路径，文章配图依赖它
- 其余路径回落到 `index.html`，history 路由刷新不 404

后端上 HTTPS 后，把两处 `http://59.110.67.232:8080` 换成 `https://api.dnhy.space`。

已知构建问题：pnpm 会为 `vue-router@5.2.0` 生成两个物理副本（peer 变体），导致 `useRouter()` 在 `@vben/layouts` 中取到 `undefined`，报 `Cannot read properties of undefined (reading 'beforeEach')`。已在 [apps/web-antd/vite.config.ts](../admin/apps/web-antd/vite.config.ts) 用 `resolve.dedupe: ['vue', 'vue-router']` 修复。

### 6.2 Yume（`dnhy/Yume`）

框架自动识别为 Next.js，Root Directory 为仓库根，Node.js Version 选 22.x。

Production 环境变量（`.env*` 被 gitignore，只能在 Vercel 配置）：

```text
ABP_API_BASE_URL=http://59.110.67.232:8080
AUTH_URL=https://dnhy.space
AUTH_SECRET=<与服务器一致>
VISITOR_JWT_SECRET=<与服务器完全一致>
NEXT_PUBLIC_SITE_NAME=dnhy-space
AUTH_GITHUB_ID=<可选>
AUTH_GITHUB_SECRET=<可选>
```

`ABP_API_BASE_URL` 由 Vercel 服务端调用，填公网地址即可；浏览器从不直接访问后端。`VISITOR_JWT_SECRET` 与后端不一致会导致访客评论/点赞 401。

GitHub OAuth App 回调需登记：

```text
https://dnhy.space/api/auth/callback/github
https://<项目>.vercel.app/api/auth/callback/github
```

### 6.3 手动发布

```bash
cd <仓库>
vercel deploy --prod --yes
```

国内网络访问 `api.vercel.com` 偶发超时，命令可重试；若最终报 `Could not confirm the status`，用 `vercel inspect <deployment-id>` 确认状态，通常已是 `Ready`。

## 7. 管理员账号

由 `migrator` 首次运行时按 `.env` 写入：

- 用户名：`admin`（固定，`ADMIN_EMAIL` 只写入邮箱字段）
- 密码：`ADMIN_PASSWORD`
- 角色：`Admin`

修改 `.env` 里的 `ADMIN_PASSWORD` 不会更新已有账号密码。修改密码：

```bash
TOKEN=$(curl -s -X POST http://59.110.67.232:8080/connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "client_id=DnhySpace_Admin" \
  --data-urlencode "grant_type=password" \
  --data-urlencode "username=admin" \
  --data-urlencode "password=<当前密码>" \
  --data-urlencode "scope=DnhySpace offline_access" | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')

curl -i -X POST http://59.110.67.232:8080/api/account/change-password \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"currentPassword":"<当前密码>","newPassword":"<新密码>"}'
```

## 8. 验收清单

```bash
# 后端
curl -s -o /dev/null -w '%{http_code}\n' http://59.110.67.232:8080/api/posts/public

# 后台代理链路（关键：200 表示 Vercel 反代与后端都正常）
curl -s -o /dev/null -w '%{http_code}\n' https://dnhy-admin.vercel.app/api-proxy/api/posts/public

# 前台与前后端链路
curl -s https://dnhy-yume.vercel.app/api/posts/version
```

容器状态：

```bash
docker ps --format '{{.Names}}\t{{.Status}}\t{{.Ports}}'
docker compose -f docker-compose.yml --env-file /opt/dnhy-space/.env ps
```

## 9. 故障排查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `no such file or directory ... docs/docker-compose.yml` | 仓库根就是后端目录 | 使用仓库根的 `docker-compose.yml` |
| `permission denied ... /var/run/docker.sock` | runner 用户不在 docker 组 | `usermod -aG docker <user>` 后重启 runner 服务 |
| `fatal: ... GnuTLS recv error (-110)` | 服务器到 GitHub 链路抖动 | 工作流已内置 6 次重试与 HTTP/1.1；仍失败则考虑代理 |
| `postgres:17-alpine: not found` / `connection refused` | Docker Hub 不可达 | 用镜像站拉取后 `docker tag`，或设置 `POSTGRES_IMAGE` 指向 ACR |
| `failed to resolve docker/dockerfile:1` | Dockerfile 首行 `# syntax=` 需要访问 Docker Hub | 已移除该指令 |
| 接口全部 500，日志 `wwwroot/libs does not exist` | ABP 静态资源检查 | 已在 `DnhySpaceHttpApiHostModule` 设 `AbpMvcLibsOptions.CheckLibs=false` |
| 构建 15 分钟以上、job 被取消 | 小规格实例并行编译 + 内存不足 | 已串行构建、NuGet 分层缓存、提高超时；必要时迁到托管 runner |
| Actions 一直 queued | runner 离线或被上一任务卡住 | 检查 `svc.sh status`、清理残留进程后重启 |
| admin 控制台 `reading 'beforeEach'` | vue-router 双副本 | `resolve.dedupe`（已修复） |
| Yume 访客评论/点赞 401 | `VISITOR_JWT_SECRET` 前后端不一致 | 两边改成同一值后重新部署 |
| 直接访问 `/api/account/my-profile` 被 302 到打不开的 `/Account/Login` | 未携带 Bearer 令牌；旧逻辑把 401 重定向到 MVC 登录页/错误页 | 已改为 `/api/**` 未认证直接返回 401/403，不再重定向；请携带令牌访问 |
| 页面能开但登录失败 | `ADMIN_PUBLIC_URL` / `WEB_PUBLIC_URL` 与真实域名不符 | 更新 `.env` 后 `up -d --force-recreate api migrator` |

## 10. 日常运维

```bash
# 更新后端（CI 自动）
git push            # 触发 deploy-api

# 手工更新
cd /home/admin/actions-runner/_work/backend/backend
docker compose --env-file /opt/dnhy-space/.env up -d --build api

# 查看日志
docker compose --env-file /opt/dnhy-space/.env logs -f --tail=200 api

# 数据库备份
docker exec dnhy-postgres pg_dump -U postgres DnhySpace > backup-$(date +%F).sql

# 回滚后端
git revert <commit> && git push
```

图片文件在卷 `dnhy_blobs`，数据库在卷 `dnhy_pgdata`；重建容器不影响数据。不要执行 `docker image prune -a`，会删掉已缓存的 `postgres` 镜像。

## 11. 待完成

- [ ] 在 Vercel 两个项目中绑定 `dnhy.space`（Yume）与 `www.dnhy.space`（admin），按提示配置 DNS
- [ ] 绑定域名后更新 `AUTH_URL`、`WEB_PUBLIC_URL`、`ADMIN_PUBLIC_URL`，并重新部署前端与 `api`/`migrator`
- [ ] 为两个仓库安装 Vercel GitHub App 并连接 Git，实现 push 自动部署（当前为 CLI 部署）
- [ ] 若需要 `api.dnhy.space` 的 HTTPS：先完成 ICP 备案，再用 Caddy/Nginx 反代 `127.0.0.1:8080`，并关闭公网 8080
- [ ] 修改管理员初始密码（已在多处传输过）
