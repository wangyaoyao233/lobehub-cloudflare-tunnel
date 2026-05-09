# LobeHub 自托管部署

这个目录是一个基于 Docker Compose 的 LobeChat/LobeHub 自托管部署环境，不是应用源码仓库。它通过多个容器组合出一个可运行的 AI 聊天服务，并把数据库、对象存储、缓存和联网搜索服务都放在同一个 compose 项目中管理。

## 项目用途

该部署用于运行 `lobehub/lobehub` 容器，也就是 LobeChat 服务。LobeChat 是一个面向大模型使用场景的聊天应用，支持通过环境变量配置模型服务、认证、数据库、文件存储、搜索等能力。

本目录当前已经包含 PostgreSQL 数据目录，因此更像是一个已经运行过或正在运行的本地/服务器部署目录。

## 目录结构

```text
.
├── .env                    # 部署环境变量，包含端口、密钥、数据库密码、S3 配置等敏感信息
├── bucket.config.json       # RustFS/MinIO 兼容对象存储的 bucket 匿名读策略
├── data/                   # PostgreSQL 数据目录，请不要随意删除
├── docker-compose.yml       # 核心服务编排文件
└── searxng-settings.yml     # SearXNG 搜索服务配置
```

## 服务组成

`docker-compose.yml` 中定义了以下服务：

| 服务 | 容器名 | 作用 |
| --- | --- | --- |
| `lobe` | `lobehub` | LobeChat 主应用 |
| `postgresql` | `lobe-postgres` | PostgreSQL 17 数据库，镜像为 `paradedb/paradedb:latest-pg17` |
| `redis` | `lobe-redis` | Redis 缓存，供 LobeChat 使用 |
| `rustfs` | `lobe-rustfs` | S3 兼容对象存储，用于文件和图片等对象数据 |
| `rustfs-init` | `lobe-rustfs-init` | 初始化 `lobe` bucket 并写入访问策略 |
| `searxng` | `lobe-searxng` | 元搜索服务，供 LobeChat 的联网搜索能力调用 |
| `network-service` | `lobe-network` | 统一承载对外端口的网络容器 |
| `watchtower` | `lobe-watchtower` | 自动检查并更新带授权标签的容器，目前仅更新 LobeChat 主应用 |
| `cloudflared` | `lobe-cloudflared` | Cloudflare Tunnel 客户端，用于从公网访问 LobeChat |

## 系统架构

当前部署的访问链路和服务依赖关系如下：

```text
公网用户
  |
  | HTTPS
  v
Cloudflare
  |
  | Cloudflare Tunnel
  v
lobe-cloudflared
  |
  | Docker 内网: http://network-service:3210
  v
lobe-network / network-service
  |
  | 与 lobehub 共用网络命名空间
  v
lobehub / LobeChat
  |
  |-- PostgreSQL: postgresql:5432
  |     用于保存用户、会话、配置等数据库数据
  |
  |-- Redis: redis:6379
  |     用于缓存和运行时状态
  |
  |-- RustFS S3 API: network-service:9000
  |     用于对象存储，bucket 由 rustfs-init 初始化
  |
  `-- SearXNG: searxng:8080
        用于联网搜索

lobe-watchtower
  |
  `-- 通过 Docker socket 检查镜像更新
      仅自动更新带授权标签的 lobehub 主应用
```

网络暴露策略：

- 公网访问通过 Cloudflare Tunnel 进入 `lobe-cloudflared`。
- Docker 内部访问 LobeChat 使用 `http://network-service:3210`。
- 默认不把 LobeChat、PostgreSQL、Redis、RustFS、SearXNG 暴露到主机。
- 如需本机直连调试，可以临时为 `network-service` 添加 `${LOBE_PORT}:3210` 端口映射。

## 端口与网络

默认不把服务端口暴露到主机。以下服务只在 Docker Compose 内部网络中访问：

- LobeChat：`network-service:3210`
- PostgreSQL：`postgresql:5432`
- Redis：`redis:6379`
- RustFS S3 API：`network-service:9000`
- SearXNG：`searxng:8080`

LobeChat 使用的 SearXNG 地址是：

```text
http://searxng:8080
```

如果需要从主机访问数据库、Redis 或 RustFS Console，可以临时在 `docker-compose.yml` 中为对应服务添加 `ports` 映射。生产或长期自托管场景下，建议保持这些依赖服务仅内网访问。

Cloudflare Tunnel 也运行在同一个 Docker 网络中。Cloudflare Zero Trust 中对应 public hostname 的 service URL 应配置为：

```text
http://network-service:3210
```

这里使用 `network-service:3210`，是因为 `lobe` 服务配置了：

```yaml
network_mode: 'service:network-service'
```

这表示 LobeChat 主应用和 `network-service` 共用同一个网络命名空间。LobeChat 在容器内监听的 `3210` 端口，会出现在 `network-service` 这个服务的网络环境里。因此，同一个 Compose 网络中的 `cloudflared` 应通过 `http://network-service:3210` 访问 LobeChat。

不要在 Tunnel service URL 中使用：

- `http://localhost:3210`：在 `cloudflared` 容器内，`localhost` 指向 `cloudflared` 自己。
- `http://lobehub:3210`：`lobe` 服务使用了 `network_mode: service:network-service`，没有独立的 Compose 网络身份用于被其他服务直接访问。
- `http://host.docker.internal:3210`：这会绕回宿主机端口映射，依赖主机暴露端口，不如 Docker 内网访问稳定。

## 初次使用流程

初次下载或克隆本项目后，按下面流程准备并启动服务。

1. 进入项目目录：

   ```bash
   cd lobehub
   ```

2. 基于示例文件创建本地环境变量文件：

   ```bash
   cp .env.example .env
   ```

3. 编辑 `.env`，至少确认并填写以下配置：

   - `APP_URL`：你的 LobeChat 公网访问地址，例如 `https://chat.example.com`。
   - `KEY_VAULTS_SECRET`、`AUTH_SECRET`、`JWKS_KEY`：认证和密钥相关配置，生产环境必须使用真实生成的强随机值。
   - `POSTGRES_PASSWORD`：PostgreSQL 密码。
   - `RUSTFS_ACCESS_KEY`、`RUSTFS_SECRET_KEY`：RustFS 对象存储访问凭据。
   - `S3_ENDPOINT`：保持为 `http://network-service:9000`，除非你明确要把 RustFS 暴露到主机或外部网络。
   - `CLOUDFLARE_TUNNEL_TOKEN`：Cloudflare Tunnel token。

4. 在 Cloudflare Zero Trust 中配置 Tunnel 的 public hostname：

   ```text
   Service URL: http://network-service:3210
   ```

   该地址是 Docker Compose 内部网络地址，不是宿主机地址。

5. 启动全部服务：

   ```bash
   docker compose up -d
   ```

6. 查看服务状态：

   ```bash
   docker compose ps
   ```

7. 查看关键日志：

   ```bash
   docker compose logs --tail=100 lobe
   docker compose logs --tail=100 cloudflared
   ```

8. 访问服务：

   - 公网访问：使用 `APP_URL` 对应的 Cloudflare 域名。
   - 本机直连访问默认不可用；如需本地调试，可以临时在 `network-service` 上添加 `${LOBE_PORT}:3210` 端口映射。

初次启动时，`rustfs-init` 会等待 RustFS 健康后创建 `lobe` bucket，并应用 `bucket.config.json` 中的访问策略。`.env` 和 `data/` 不应提交到 Git；`.env` 保存敏感配置，`data/` 保存 PostgreSQL 数据。

## 启动与停止

启动全部服务：

```bash
docker compose up -d
```

查看服务状态：

```bash
docker compose ps
```

查看日志：

```bash
docker compose logs -f
```

停止服务：

```bash
docker compose down
```

如果需要连同命名卷一起删除，请先确认数据已经备份，再执行带 `-v` 的命令。当前目录的 `data/` 是 PostgreSQL 数据目录，误删会导致数据库数据丢失。

## 关键配置

`.env` 中至少包含这些配置项：

- `LOBE_PORT`：本机调试端口占位；当前 compose 默认不把 LobeChat 暴露到主机。
- `RUSTFS_PORT`：当前未在 compose 中对外暴露；如需从主机访问 RustFS S3 API，可恢复对应端口映射。
- `APP_URL`：应用访问地址。
- `CLOUDFLARE_TUNNEL_TOKEN`：Cloudflare Tunnel token，用于启动 `cloudflared` 容器。
- `KEY_VAULTS_SECRET`、`AUTH_SECRET`、`JWKS_KEY`：应用密钥和认证相关配置。
- `LOBE_DB_NAME`、`POSTGRES_PASSWORD`：数据库名称和密码。
- `RUSTFS_ACCESS_KEY`、`RUSTFS_SECRET_KEY`、`RUSTFS_LOBE_BUCKET`、`S3_ENDPOINT`：S3 兼容对象存储配置。

注意：`.env` 包含敏感信息，不应提交到公开仓库或分享给无关人员。

配置来源约定：

- `.env` 保存需要由部署者填写的原始配置和密钥，例如公网域名、数据库密码、应用密钥、RustFS 凭据和 Cloudflare Tunnel token。
- `lobe` 服务的 `environment` 只保留由当前 Docker 拓扑派生出来的内部连接配置，例如 `DATABASE_URL`、`REDIS_URL`、`SEARXNG_URL` 和 S3 兼容配置。
- `searxng` 不加载 `.env`，避免把 LobeChat 的密钥注入到不需要这些变量的容器中。
- 如果同一个变量同时出现在 `.env` 和服务的 `environment` 中，Compose 会以服务 `environment` 中的值为准，因此应避免无意义重复。

## 存储说明

- PostgreSQL 数据挂载到本目录的 `./data`。
- Redis 数据存放在 Docker 命名卷 `redis_data`。
- RustFS 对象数据存放在 Docker 命名卷 `rustfs-data`。
- `bucket.config.json` 允许匿名读取 `lobe` bucket 中的对象，适合公开访问上传资源的场景；如果不希望对象公开，需要调整该策略。

## 维护建议

- 定期备份 `data/`、`redis_data` 和 `rustfs-data`。
- 升级镜像前先备份数据库和对象存储数据。
- Watchtower 使用 `--label-enable` 模式，只会自动更新带有 `com.centurylinklabs.watchtower.enable=true` 标签的容器；当前只有 `lobe` 服务带有该标签。
- Watchtower 每 86400 秒检查一次镜像更新，并在更新后清理旧镜像。
- PostgreSQL、Redis、RustFS、SearXNG 等基础服务不会被 Watchtower 自动更新，建议手动维护。
- `cloudflared` 使用 `.env` 中的 `CLOUDFLARE_TUNNEL_TOKEN` 启动；该 token 属于敏感信息，不应公开。
- 当前默认只通过 Cloudflare Tunnel 对外访问 LobeChat，不发布 `${LOBE_PORT}:3210` 主机端口。
- 不建议直接修改 `data/` 目录内的 PostgreSQL 文件。
- 如果修改 `.env` 中的端口、密钥、数据库或 S3 配置，通常需要重启相关容器。
