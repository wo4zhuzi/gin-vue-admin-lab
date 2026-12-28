# 使用 Docker 安装 MySQL

使用 Docker Compose 启动 MySQL 8.4，为本机运行的 Gin-Vue-Admin 提供数据库。采用独立业务账号、命名数据卷和健康检查，端口仅映射到 `127.0.0.1:3306`。

## 1. 准备环境和密码

先安装并启动 Docker Desktop（macOS / Windows），或安装 Docker Engine 与 Compose 插件（Linux）。确认以下命令可用：

```bash
docker version
docker compose version
openssl version
```

运行文件保存在当前用户的数据目录中，不放入 Git 仓库。以下命令只在首次安装时执行，会生成新的密码文件；已有实例请保留原 `.env`。

```bash
mkdir -p "$HOME/.local/share/gin-vue-admin-lab/mysql"
cd "$HOME/.local/share/gin-vue-admin-lab/mysql"

(
  umask 077
  printf 'MYSQL_ROOT_PASSWORD=%s\nMYSQL_PASSWORD=%s\n' \
    "$(openssl rand -hex 24)" "$(openssl rand -hex 24)" > .env
)
```

`.env` 中的 `MYSQL_ROOT_PASSWORD` 用于数据库管理，`MYSQL_PASSWORD` 用于业务账号 `gva`。需要填写密码时，在本机打开该文件查看。

## 2. 创建并启动服务

在上述目录创建 `compose.yaml`，内容如下：

```yaml
name: gva-lab-mysql

services:
  mysql:
    image: mysql:8.4
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?请在 .env 中设置 MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: gva
      MYSQL_USER: gva
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:?请在 .env 中设置 MYSQL_PASSWORD}
      TZ: Asia/Shanghai
    ports:
      - "127.0.0.1:3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --default-storage-engine=InnoDB
    healthcheck:
      test:
        - CMD-SHELL
        - MYSQL_PWD="$${MYSQL_PASSWORD}" mysql --protocol=TCP -h 127.0.0.1 -u gva -D gva --execute='SELECT 1' --silent
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 60s

volumes:
  mysql-data:
    name: gva-lab-mysql-data
```

校验配置并启动：

```bash
docker compose config --quiet
docker compose up -d --wait --wait-timeout 180
docker compose ps
```

预期服务显示为 `healthy`。首次启动会创建 `gva` 数据库及拥有该库权限的 `gva` 账号，不会创建 GVA 的业务表。`mysql:8.4` 跟踪 8.4 系列补丁；需要严格复现镜像时，记录实际镜像 digest。

## 3. 验证数据库

进入数据库，按提示输入 `.env` 中的 `MYSQL_PASSWORD`，不是 root 密码：

```bash
docker compose exec mysql mysql -u gva -p gva
```

执行以下 SQL：

```sql
SELECT VERSION();
SELECT DATABASE();
SHOW VARIABLES LIKE 'default_storage_engine';
SHOW VARIABLES LIKE 'character_set_server';
SHOW TABLES;
```

数据库应为 `gva`，默认引擎为 `InnoDB`，字符集为 `utf8mb4`。首次安装且尚未执行 GVA 初始化时，表列表为空属于正常情况。输入 `exit` 退出。

## 4. 接入 GVA

按 [README](../README.md) 启动后端和前端，打开 <http://127.0.0.1:8080/#/init>，填写：

| 字段 | 值 |
| --- | --- |
| 管理员密码 | 自行设置，作为 GVA 的 `admin` 登录密码 |
| 数据库类型 | `mysql` |
| host | `127.0.0.1` |
| port | `3306` |
| userName | `gva` |
| password | `.env` 中的 `MYSQL_PASSWORD` |
| dbName | `gva` |

GVA 初始化器会执行 `CREATE DATABASE IF NOT EXISTS gva`，随后建表并写入初始数据；镜像创建的 `gva` 账号具备该库权限，可用于这一流程。首次初始化前保留 `server/config.yaml` 中空的数据库连接配置，由初始化页面回写。GVA 管理员密码与数据库密码分别管理。

## 5. 日常管理与排查

后续打开终端时，先回到配置目录：

```bash
cd "$HOME/.local/share/gin-vue-admin-lab/mysql"
```

| 操作 | 命令 |
| --- | --- |
| 启动已有服务 | `docker compose up -d --wait --wait-timeout 180` |
| 查看状态 | `docker compose ps` |
| 查看最近日志 | `docker compose logs --tail=100 mysql` |
| 停止服务 | `docker compose stop` |
| 恢复运行 | `docker compose start` |
| 移除容器和网络，保留数据库卷 | `docker compose down` |

- **端口占用**：将映射改为 `127.0.0.1:13306:3306`，执行 `docker compose up -d`，GVA 初始化页面的端口同步使用 `13306`。
- **修改 `.env` 后密码没有变化**：镜像的初始化变量只在数据目录为空时生效。已有数据卷的密码需使用数据库账号管理命令修改，并同步更新 `.env` 和 GVA 配置。
- **数据持久化**：数据库保存在 `gva-lab-mysql-data` 卷中，`down` 不会删除该卷；不要使用 `down -v` 清理已有数据库。持久化不等于备份。
- **后端也运行在容器内**：以上连接地址适用于本机运行的后端。容器间访问应接入同一 Docker 网络，使用数据库服务名及容器端口 `3306`。

本篇为本地实践配置；生产部署需要独立配置网络、凭据管理、备份和资源限制。本文已对照 GVA 的 MySQL 初始化实现整理，尚未实际拉取镜像或运行数据库。
