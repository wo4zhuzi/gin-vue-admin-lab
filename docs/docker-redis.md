# 使用 Docker 安装 Redis

使用 Docker Compose 启动 Redis 7.2，为本机运行的 Gin-Vue-Admin 提供可选缓存服务。配置密码认证、AOF 持久化和健康检查，端口仅映射到 `127.0.0.1:6379`。

GVA 当前默认 `system.use-redis: false`，只学习基础功能时可以先不安装；需要 Redis 时按本篇安装并显式启用。

## 1. 准备环境和密码

先安装并启动 Docker Desktop（macOS / Windows），或安装 Docker Engine 与 Compose 插件（Linux）。确认以下命令可用：

```bash
docker version
docker compose version
openssl version
```

运行文件保存在当前用户的数据目录中，不放入 Git 仓库。以下命令只在首次安装时执行，会生成新的密码文件；已有实例请保留原 `.env`。

```bash
mkdir -p "$HOME/.local/share/gin-vue-admin-lab/redis"
cd "$HOME/.local/share/gin-vue-admin-lab/redis"

(
  umask 077
  printf 'REDIS_PASSWORD=%s\n' "$(openssl rand -hex 24)" > .env
)
```

需要填写密码时，在本机打开 `.env` 查看 `REDIS_PASSWORD`。

## 2. 创建并启动服务

在上述目录创建 `compose.yaml`，内容如下：

```yaml
name: gva-lab-redis

services:
  redis:
    image: redis:7.2
    restart: unless-stopped
    environment:
      REDISCLI_AUTH: ${REDIS_PASSWORD:?请在 .env 中设置 REDIS_PASSWORD}
    ports:
      - "127.0.0.1:6379:6379"
    volumes:
      - redis-data:/data
    command:
      - redis-server
      - --appendonly
      - "yes"
      - --appendfsync
      - everysec
      - --requirepass
      - ${REDIS_PASSWORD:?请在 .env 中设置 REDIS_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "test \"$$(redis-cli ping)\" = PONG"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 10s

volumes:
  redis-data:
    name: gva-lab-redis-data
```

校验配置并启动：

```bash
docker compose config --quiet
docker compose up -d --wait --wait-timeout 120
docker compose ps
```

预期服务显示为 `healthy`。`REDISCLI_AUTH` 供容器内的 `redis-cli` 自动认证，服务端密码由 `--requirepass` 设置。`redis:7.2` 跟踪 7.2 系列补丁；需要严格复现镜像时，记录实际镜像 digest。

## 3. 验证连接与持久化配置

```bash
docker compose exec redis redis-cli ping
docker compose exec redis redis-cli CONFIG GET appendonly
docker compose exec redis redis-cli CONFIG GET appendfsync
```

预期分别返回 `PONG`、`appendonly` 为 `yes`、`appendfsync` 为 `everysec`。AOF 文件保存在 `/data` 对应的数据卷中；每秒刷盘通常最多可能丢失约一秒的最近写入，持久化不等于备份。

## 4. 在 GVA 中启用 Redis

编辑源码仓库的 `/Users/david/Documents/code/gopath/gin-vue-admin/server/config.yaml`。下方展示要修改的配置项，请合并到原有 `system`、`redis` 节点，保留其他配置，不要创建重复节点或整份覆盖文件：

```yaml
system:
  use-redis: true
  use-multipoint: false

redis:
  useCluster: false
  addr: 127.0.0.1:6379
  username: ""
  password: "替换为 .env 中的 REDIS_PASSWORD"
  db: 0
```

本篇使用默认 Redis 用户，`username` 留空。单机模式使用 `addr` 与 `db`，无需配置 `clusterAddrs`。这里先保持多点登录限制关闭；后续启用 `use-multipoint` 时，还需同步检查 `redis-list`，当前实现会额外初始化其中的连接。

修改后重启后端，使 Redis 客户端重新初始化：

```bash
cd /Users/david/Documents/code/gopath/gin-vue-admin/server
go run . -c config.yaml
```

已有后端进程先在原终端按 `Ctrl+C` 停止。启动日志应包含 `redis connect ping response` 和 `PONG`，随后可以登录 GVA 验证实际操作。当前实现连接 Redis 失败会终止后端启动。

## 5. 日常管理与排查

后续打开终端时，先回到配置目录：

```bash
cd "$HOME/.local/share/gin-vue-admin-lab/redis"
```

| 操作 | 命令 |
| --- | --- |
| 启动已有服务 | `docker compose up -d --wait --wait-timeout 120` |
| 查看状态 | `docker compose ps` |
| 查看最近日志 | `docker compose logs --tail=100 redis` |
| 进入交互客户端 | `docker compose exec redis redis-cli` |
| 停止服务 | `docker compose stop` |
| 恢复运行 | `docker compose start` |
| 移除容器和网络，保留数据卷 | `docker compose down` |

- **端口占用**：将映射改为 `127.0.0.1:16379:6379`，执行 `docker compose up -d`，并将 GVA 的 `redis.addr` 改为 `127.0.0.1:16379` 后重启后端。
- **认证失败**：检查 GVA 中的密码是否与 `.env` 一致。修改 `.env` 后需要执行 `docker compose up -d` 重建容器，并同步更新 GVA 配置及重启后端。
- **连接被拒绝**：先检查 `docker compose ps` 与端口映射，再确认后端运行位置。后端在容器内时，应使用同一 Docker 网络中的 Redis 服务名及容器端口 `6379`。
- **保留数据**：Redis 数据存放在 `gva-lab-redis-data` 卷中，`down` 不会删除该卷；不要使用 `down -v` 清理已有数据。
- **临时停用 Redis**：将 GVA 的 `system.use-redis` 改回 `false` 并重启后端，再停止 Redis 服务。

本篇为本地实践配置；密码保存在本机配置文件及容器配置中，生产部署需要独立配置凭据管理、网络、内存上限和淘汰策略。本文已对照 GVA 的 Redis 配置及初始化实现整理，尚未实际拉取镜像或运行服务。
