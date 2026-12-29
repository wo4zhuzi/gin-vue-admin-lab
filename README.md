# gin-vue-admin-lab

以 Gin-Vue-Admin v3 官方文档为学习主线，基于源码仓库的 `main` 分支记录使用方法、特性和实践过程。

参考资料：[官方文档](https://www.gin-vue-admin.com/guide/start-quickly/initialization.html)、[更新日志](https://www.gin-vue-admin.com/changelog.html)、[源码仓库](https://github.com/flipped-aurora/gin-vue-admin)。

## 配套文档

- [使用 Docker 安装 MySQL](docs/docker-mysql.md)：启动 MySQL、持久化数据，并接入 GVA 初始化页面。
- [使用 Docker 安装 Redis](docs/docker-redis.md)：启动 Redis、配置密码和持久化，并在 GVA 中启用。

## 实践环境

- 源码目录：`/Users/david/Documents/code/gopath/gin-vue-admin`
- 实践分支：`main`。
- 本次核对提交：`882042d0de697161a87a277a31346b9ee304ba21`（2026-12-15）；后续更新源码时，同步记录实践所用提交。
- 当前仓库仅保存实践记录，本 README 中的项目命令在源码仓库对应目录执行；配套 Docker 文档会单独说明工作目录。
- Go：当前 `server/go.mod` 声明 `go 1.26.10`，需使用 Go 1.26.10 或兼容的更新版本。
- Node.js：推荐使用 Node.js 24 LTS。当前前端使用 Vite 8，不要直接沿用上游 README 中的 Node.js 18 环境说明。
- 包管理器：支持 npm，官方在线文档推荐 pnpm，当前 `web/package.json` 指定 `pnpm@10.34.8`。本文提供 npm 基础用法和 pnpm 可选用法，选择一种使用即可。
- 数据库：使用 MySQL 时，先按 [Docker 安装文档](docs/docker-mysql.md)启动数据库，使用 InnoDB 引擎；只体验功能也可以在初始化页面选择 SQLite。
- Redis、MongoDB：默认均未启用，基础启动无需安装；需要 Redis 时参考 [Docker 安装文档](docs/docker-redis.md)。

版本标识说明：当前 `main` 的 `web/package.json` 和 Swagger 注释仍标记为 `2.9.2`。本文按 v3 官方文档组织学习内容，具体功能、配置和操作步骤以实践提交的源码及验证结果为准。

检查本机环境：

```bash
go version
node --version
npm --version
```

查看当前源码分支与提交：

```bash
cd /Users/david/Documents/code/gopath/gin-vue-admin
git branch --show-current
git rev-parse HEAD
```

## 1. 首次安装依赖

后端依赖：

```bash
cd /Users/david/Documents/code/gopath/gin-vue-admin/server
go mod download
```

如果 Go 依赖下载较慢，可以仅对本次命令指定代理：

```bash
GOPROXY=https://goproxy.cn,direct go mod download
```

上游 README 使用 `go generate` 安装后端依赖；该命令还会通过 `go env -w` 持久修改 Go 环境配置，并执行 `go mod tidy`。这里只下载现有依赖，推荐使用 `go mod download`。

前端依赖（使用 npm）：

```bash
cd /Users/david/Documents/code/gopath/gin-vue-admin/web
npm install
```

通过 nvm 安装 Node.js 时通常已经附带 npm，可以直接执行以上命令，无需额外安装包管理器。依赖安装通常只在首次使用、切换版本或依赖变更后执行，无需每次启动都执行。从原标签切换到 `main` 后，应重新安装依赖。

### 可选：使用 pnpm 安装依赖和启动

官方在线文档推荐 pnpm，依赖安装通常更快，多个项目还能复用依赖以节省磁盘空间；实际速度取决于网络和缓存。它与 npm 执行同一个前端启动脚本，不代表页面运行速度会更快。

如果想使用 pnpm，在当前 nvm 选定的 Node.js 环境下，先通过 npm 全局安装一次：

```bash
npm install -g pnpm@10.34.8
pnpm --version
```

然后安装前端依赖并启动：

```bash
cd /Users/david/Documents/code/gopath/gin-vue-admin/web
pnpm install
pnpm run serve
```

以后使用 pnpm 时，日常启动只需执行 `pnpm run serve`。nvm 不同 Node.js 版本的全局安装通常相互独立，切换版本后若找不到 pnpm，在该版本下重新安装即可。

同一项目统一使用选定的包管理器及其锁文件：npm 使用 `package-lock.json`，pnpm 使用 `pnpm-lock.yaml`，两者不会互相读取锁文件。已有依赖时切换包管理器，先停止前端并清理 `web/node_modules`，再用选定的工具安装；团队协作时以仓库约定为准。

## 2. 启动后端

在终端一执行并保持运行：

```bash
cd /Users/david/Documents/code/gopath/gin-vue-admin/server
go run . -c config.yaml
```

显式指定 `config.yaml`，确保使用预期配置。请在 `server/` 下运行，项目还会使用相对路径读取资源。

- 默认地址：<http://127.0.0.1:8888>
- 健康检查：<http://127.0.0.1:8888/health>
- Swagger：<http://127.0.0.1:8888/swagger/index.html>
- 停止服务：在对应终端按 `Ctrl+C`。

在另一个终端验证后端是否启动：

```bash
curl -fsS http://127.0.0.1:8888/health
```

预期返回 `"ok"`。健康检查仅代表 HTTP 服务可访问，不代表数据库已初始化。

## 3. 启动前端

使用 npm 时，在终端二执行并保持运行：

```bash
cd /Users/david/Documents/code/gopath/gin-vue-admin/web
npm run serve
```

若前面已选择 pnpm，将上述启动命令换成 `pnpm run serve`。

- 默认地址：<http://127.0.0.1:8080>，实际以终端输出为准。
- `dev` 与 `serve` 执行相同的开发启动脚本，日常使用所选包管理器的 `run serve` 即可。
- 启动脚本会打开官方文档，Vite 也会自动打开前端页面，属于现有脚本行为。
- 停止服务：在对应终端按 `Ctrl+C`。

开发环境配置位于 `web/.env.development`：前端默认使用 `8080`，将 `/api` 请求代理到 `http://127.0.0.1:8888`，并移除 `/api` 前缀。如果修改后端端口，需要同步修改其中的 `VITE_SERVER_PORT`，然后重启前端。

## 4. 首次初始化数据库

依赖安装不等于数据库初始化。首次运行时，先启动后端和前端，再执行以下步骤：

1. 打开 <http://127.0.0.1:8080/#/init>。
2. 确认初始化须知，设置管理员密码。
3. 选择数据库类型，填写连接信息。使用 MySQL 时填写实际的主机、端口、用户名、密码和数据库名，例如数据库名 `gva`；初始化账号需要有建库、建表和写入数据的权限。
4. 提交初始化，等待系统创建数据库、表和初始数据，并回写 `server/config.yaml`。
5. 完成后进入登录页，使用 `admin` 和初始化时设置的管理员密码登录。

首次使用页面初始化前，保留源码中空的数据库连接配置，通过初始化页面填写。已有可用数据库配置时，无需重复初始化；数据库连接失败时应检查服务、地址和凭据。

只体验功能且不准备独立数据库时，可以选择 SQLite，填写数据库名和可写的数据库目录，无需启动 MySQL 服务。

## 5. 日常启动速查

数据库已初始化、依赖已安装后，确保所选数据库服务可用，在两个终端分别执行：

| 操作 | 执行目录 | 命令 |
| --- | --- | --- |
| 启动后端 | `/Users/david/Documents/code/gopath/gin-vue-admin/server` | `go run . -c config.yaml` |
| 启动前端（npm） | `/Users/david/Documents/code/gopath/gin-vue-admin/web` | `npm run serve` |
| 启动前端（pnpm，二选一） | `/Users/david/Documents/code/gopath/gin-vue-admin/web` | `pnpm run serve` |

然后访问 <http://127.0.0.1:8080>。

以上步骤参考 v3 官方文档，并对照上述 `main` 提交的 `server/main.go`、`server/core/viper.go`、数据库初始化实现、`web/package.json`、`web/.env.development` 和 `web/vite.config.js` 整理，尚未执行该提交的依赖安装或启动联调。
