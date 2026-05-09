# AGENTS.md

供 Codex 和其他 AI agent 在本目录工作时参考。

## 项目背景

这个目录是一个 LobeChat/LobeHub 自托管实例的 Docker Compose 部署目录，不是 LobeChat 应用源码仓库。

当前部署栈包含：

- `lobehub/lobehub`：LobeChat 主 Web 应用。
- `paradedb/paradedb:latest-pg17`：PostgreSQL 数据库。
- `redis:7-alpine`：缓存和运行时状态服务。
- `rustfs/rustfs:latest`：S3 兼容对象存储。
- `searxng/searxng`：供 LobeChat 内部调用的联网搜索服务。
- `network-service`：统一承载对外发布端口的共享网络容器。
- `containrrr/watchtower`：自动更新容器，目前只允许更新 LobeChat 主应用。
- `cloudflare/cloudflared`：Cloudflare Tunnel 客户端，用于从公网访问 LobeChat。

默认情况下，不应把 LobeChat、PostgreSQL、Redis、RustFS、SearXNG 暴露到主机。公网访问应通过 Cloudflare Tunnel 进入 Docker 内部网络，除非用户明确要求开放主机端口。

## 重要文件

- `docker-compose.yml`：核心部署编排文件。大部分基础设施变更都应在这里完成。
- `.env`：运行时配置和密钥文件。必须按敏感文件处理。
- `README.md`：面向使用者的部署说明。配置行为发生变化时需要同步更新。
- `bucket.config.json`：RustFS 中 `lobe` bucket 的访问策略。
- `searxng-settings.yml`：SearXNG 配置文件。
- `data/`：PostgreSQL 数据目录。不要手动编辑。

## 安全规则

- 不要在最终回复、日志摘要或文档中展示 `.env` 里的密钥值。
- 需要排查配置时可以读取 `.env`，但回复中只讨论变量名和非敏感的运行配置。
- 不要删除、重写、初始化或直接编辑 `data/` 目录。
- 不要运行 `docker compose down -v`、删除 volume、重置数据库等破坏性命令，除非用户明确要求并理解会丢失数据。
- 不要随意把 LobeChat、PostgreSQL、Redis、RustFS、SearXNG 的端口暴露到主机。
- 不要把 Watchtower 自动更新范围扩大到数据库、缓存、对象存储或搜索服务，除非用户明确要求。
- 不要在回复中展示 `CLOUDFLARE_TUNNEL_TOKEN`，它属于敏感凭据。
- 服务之间通信优先使用 Docker 内部 DNS 名称：
  - PostgreSQL：`postgresql:5432`
  - Redis：`redis:6379`
  - RustFS S3 API：`network-service:9000`
  - SearXNG：`searxng:8080`

## 配置约定

- `APP_URL` 表示用户浏览器访问 LobeChat 的公开地址。
- 当 RustFS 不暴露到主机时，`S3_ENDPOINT` 应指向内部 RustFS 地址：

  ```env
  S3_ENDPOINT=http://network-service:9000
  ```

- `.env` 中只保留一个生效的 `APP_URL`。
- 如果临时需要从主机访问 RustFS Console 或 S3 API，可以在 `docker-compose.yml` 中显式添加 `ports` 映射，并同步更新 `README.md` 说明原因和影响。
- 默认安全姿态应保持最小暴露面：不发布主机端口，LobeChat 公网访问走 Cloudflare Tunnel。
- `.env` 应保存部署者填写的原始配置和密钥；服务的 `environment` 只保留必要的派生配置或容器专属配置。
- 避免把 `.env` 注入到不需要这些变量的服务中；例如 SearXNG 不应加载 LobeChat 的应用密钥。
- 避免在 `.env` 和服务 `environment` 中重复定义同一个变量，除非明确需要用服务级配置覆盖。
- Watchtower 使用 `--label-enable` 模式；只有带 `com.centurylinklabs.watchtower.enable=true` 标签的服务会被自动更新。
- 当前只有 `lobe` 服务应带 Watchtower 自动更新标签。
- Cloudflare Tunnel 的 public hostname service URL 应指向 `http://network-service:3210`。
- `cloudflared` 使用 `.env` 中的 `CLOUDFLARE_TUNNEL_TOKEN` 启动；如果该值为空，容器会无法正常建立 tunnel。

## 验证方式

修改 Docker Compose 或环境变量连接关系后，运行：

```bash
docker compose config --quiet
```

如需进一步查看运行状态，可使用以下命令。回复用户时不要泄露日志中的密钥：

```bash
docker compose ps
docker compose logs --tail=100 lobe
docker compose logs --tail=100 rustfs
```

如果修改了环境变量，需要通过下面的命令让容器重新读取配置：

```bash
docker compose up -d
```

不要在用户未要求的情况下自动重启服务，因为这可能影响正在运行的部署。

## 文档维护要求

进行配置变更时：

- 如果端口、存储、启动步骤、维护方式或用户可见行为发生变化，需要同步更新 `README.md`。
- 说明应聚焦部署目录本身，不要把这里当成应用源码项目描述。
- 最终回复中说明是否已运行 `docker compose config --quiet`。
- 如果改动需要重启容器才能生效，需要明确提醒用户。

## Agent 工作流程

1. 修改部署配置前，先查看 `docker-compose.yml`、`.env` 和 `README.md`。
2. 在执行任何文件改动、服务重启、镜像更新或破坏性操作前，先生成简洁明确的 plan，说明准备修改哪些文件、为什么修改、预期影响和验证方式。
3. 等待用户确认 plan 后再执行；如果用户没有明确确认，不要擅自修改文件或运行会改变系统状态的命令。
4. 按最佳实践实施变更：优先使用最小必要改动、保持安全默认值、避免无关重构、同步更新文档、保护密钥和运行时数据。
5. 不触碰运行时数据目录。
6. 修改后校验 compose 配置。
7. 最终回复中总结改动文件、验证结果和后续操作。
