# 安装

- [认识 Laravel](#meet-laravel)
- [创建应用](#creating-an-application)
    - [安装 Laravel CLI](#installing-the-laravel-cli)
    - [创建你的应用](#creating-your-application)
    - [数据库与迁移](#databases-and-migrations)
    - [运行应用](#running-the-application)
- [在生产环境中运行](#running-in-production)
    - [健康检查](#health-checks)
- [部署到 Laravel Cloud](#deploying-to-laravel-cloud)
- [下一步](#next-steps)

<a name="meet-laravel"></a>
## 认识 Laravel

> [!WARNING]
> Laravel for Go 目前处于 beta（测试版）阶段。1.0 之前的版本可能会对 API 和配置做出破坏性变更。

Laravel for Go 是一个全栈 Web 应用框架。它内置了每个 Web 应用都需要的路由、中间件、Session、数据库工具、队列和测试辅助工具，让你可以把时间花在应用本身的业务上。

Laravel 直接构建在 Go 标准库的 `net/http` 包之上。你的应用就是一个 `http.Handler`，每个请求都内嵌了标准的 `*http.Request`，你还可以使用 Go 生态中其他的标准[处理器](/go/docs/handlers#standard-handlers)和[中间件](/go/docs/middleware#standard-middleware)。在 `net/http` 之上，Laravel 提供了构建大型应用所需的全栈功能，从认证、验证到队列、邮件、通知和广播，一应俱全。

<a name="creating-an-application"></a>
## 创建应用

在创建第一个 Laravel 应用之前，请先在你的机器上安装 Go、Node.js 和 Git。

Laravel 需要 Go 1.27 或更高版本。如果你还没有安装 Go，可以从 [Go 官网](https://go.dev/dl/)下载适用于你操作系统的安装程序。如果已经安装了 Go，运行 `go version` 查看当前版本。

应用的前端使用 Node.js 构建。请从 [Node.js 官网](https://nodejs.org/en/download)下载 LTS 版本，官网为 macOS 和 Windows 提供了图形化安装程序。大多数机器已经自带 Git。如果你的机器没有，可以从 [Git 官网](https://git-scm.com/downloads)下载。

<a name="installing-the-laravel-cli"></a>
### 安装 Laravel CLI

Laravel CLI 用于创建新应用并运行应用的命令。在 macOS 和 Linux 上，使用以下命令安装：

```shell
curl -fsSL https://laravel.com/install.sh | sh
```

在 Windows 上，请改为在 PowerShell 中运行以下命令：

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

安装程序会把 `laravel` 命令放到 `~/.laravel/bin` 中，并将该目录加入你的 `PATH`，所以使用前请先打开一个新的终端。当 CLI 发布新版本时，`laravel new` 会提示你，并询问是否为你更新。

#### 解决 PATH 冲突

[Laravel Herd](https://herd.laravel.com) 和较旧的基于 Composer 的 Laravel 安装器也提供了 `laravel` 命令。如果你安装了其中任何一个，请打开一个新的终端，检查 shell 最先找到的是哪个二进制文件：

```shell
laravel --version
```

输出应当以 `Laravel CLI` 开头。如果输出的是其他安装器的版本，说明在你的 `PATH` 中有别的目录排在 `~/.laravel/bin` 之前。在 macOS 和 Linux 上运行 `which -a laravel`，或在 Windows 的 PowerShell 中运行 `Get-Command laravel -All`，可以查看 `PATH` 中所有的 `laravel` 二进制文件。

在 macOS 和 Linux 上，要让新的 Laravel CLI 排在最前面，请把安装程序添加到 shell 配置文件（例如 `~/.zshrc` 或 `~/.bashrc`）中的那行 `PATH` 移到所有 Herd 或 Composer 的 `PATH` 条目之后。如果你是通过 Composer 安装的旧版安装器，并且不再需要它，也可以用 `composer global remove laravel/installer` 将其移除。在 Windows 上，请在用户的 `Path` 环境变量中把 `%USERPROFILE%\.laravel\bin` 移到 Herd 或 Composer 的目录之上。然后打开一个新的终端，再次运行 `laravel --version` 进行确认。

<a name="creating-your-application"></a>
### 创建你的应用

现在使用 `laravel new` 创建你的应用。当它询问你想使用哪种语言时，选择 Go。如果你想跳过这个问题（例如在脚本中），可以传入 `--go`：

```shell
laravel new example-app
cd example-app
```

CLI 会把一个新应用下载到 `example-app` 目录，创建它的 `.env` 文件，安装前端依赖并完成编译，这样你的第一条命令就能立即启动。新应用已经预先配置好了 [Inertia](/go/docs/inertia)、React、TypeScript、Tailwind 和 [Vite Plus](https://viteplus.dev/)。

CLI 还会生成应用的加密密钥，并把它设置为 `.env` 中的 `APP_KEY`。这个密钥用于加密你的 Cookie 和 Session，所以请妥善保密。如果之后需要更换它，请参考[密钥轮换指南](/go/docs/encryption#rotating-your-encryption-key)。

`.env` 文件保存的是在你的机器和服务器之间会有所不同的设置，例如数据库 URL 和 API 密钥。由于其中保存着你的机密信息，请不要把它提交到版本控制中。要进一步了解 `.env` 以及 Laravel 从中读取的设置，请查阅[配置指南](/go/docs/configuration)。

> [!NOTE]
> 无论你的项目叫什么名字，应用的 Go 模块始终命名为 `app`，因此导入你自己的包时都以 `app/` 开头，例如 `app/models`。

<a name="databases-and-migrations"></a>
### 数据库与迁移

你的应用会把用户、队列任务（job）以及其他数据存储在数据库中，所以在启动应用之前请先准备好数据库。新应用默认使用 PostgreSQL，我们建议你在开发时使用与生产环境计划使用的相同数据库，这样你的查询、迁移和测试的行为才会保持一致。默认情况下，`.env` 文件会连接到一个名为 `laravel` 的本地 PostgreSQL 数据库：

```ini
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

> [!NOTE]
> 如果你本地还没有安装 PostgreSQL,[DBngin](https://dbngin.com/)（macOS 和 Windows）和 [Postgres.app](https://postgresapp.com/)（macOS）可以让你点几下鼠标就启动一个本地 PostgreSQL 服务器。

如果你的 PostgreSQL 服务器使用了其他的用户、密码或端口，请相应地修改这个 URL。要进一步了解此设置，请查阅数据库指南中关于[配置](/go/docs/database#configuration)的章节。然后在应用目录下运行[迁移](/go/docs/migrations)，创建 `users`、`sessions` 以及队列相关的表：

```shell
laravel migrate
```

如果数据库尚不存在，`migrate` 会询问是否为你创建。

你也可以改用 SQLite、MySQL 或 MariaDB。在 `bootstrap/app.go` 中，把 `Drivers` 列表里的 `postgres.Driver` 替换为 `sqlite.Driver` 或 `mysql.Driver`，并导入该驱动对应的包 `go.laravel.com/db/sqlite` 或 `go.laravel.com/db/mysql`，以取代 `db/postgres`。新应用的 `go.sum` 只列出了 PostgreSQL 驱动的依赖，所以需要运行 `go mod tidy` 来添加新驱动的依赖：

```shell
go mod tidy
```

然后让 `.env` 指向你的数据库：

```ini
DATABASE_URL=sqlite:storage/database.sqlite
```

Laravel 会在应用首次连接时创建 SQLite 文件。应用的迁移可以在所有受支持的数据库上运行。

<a name="running-the-application"></a>
### 运行应用

接下来，使用 `laravel dev` 启动应用，它会同时启动你的应用、一个[队列 worker](/go/docs/queues#running-the-worker) 和 Vite Plus：

```shell
laravel dev
```

应用启动后，在浏览器中访问 `http://127.0.0.1:8000` 即可看到欢迎页面。当你修改 `.go` 文件或 `.env` 文件时，应用会重新构建并重启，待服务器恢复后，浏览器中的页面会自动刷新。

Vite 运行期间，你对前端的修改会通过热重载呈现在浏览器中；当你编辑 `resources/views/` 中的[视图](/go/docs/views#reloading-and-deploying-views)时，页面会自动刷新。

你的应用自带一些控制台命令，例如用于[列出路由](/go/docs/routing#listing-your-routes)的 `route:list`。你可以在应用目录或其下的任意目录中通过 `laravel` 来运行它们。CLI 会先编译你的应用，并且只在构建失败时才显示编译器的输出：

```shell
laravel route:list
```

要查看应用的所有命令，请运行 `laravel list`。

要检查前端的代码格式、lint 规则和类型，请运行 `npm run check`。要应用它能够自动完成的修复，请运行 `npm run check:fix`。

<a name="running-in-production"></a>
## 在生产环境中运行

当你想看看应用在生产环境中的运行情况时，先停止 `laravel dev`，构建前端资源，再把应用构建为单个二进制文件。然后运行这个二进制文件：

```shell
npm run build
go build -o app .
./app
```

如果你使用了 Inertia 的[服务端渲染](/go/docs/inertia#server-side-rendering)，请设置 `INERTIA_SSR=true`，并改用 `npm run build:ssr` 进行构建。然后在运行应用的同时运行 `node bootstrap/ssr/app.js`。

当你准备好把应用放到服务器上时，[部署指南](/go/docs/deployment)会一步步带你完成生产环境下的构建、配置和运行。

> [!WARNING]
> 在部署之前，请确认 `APP_ENV` 为 `production` 且 `APP_DEBUG` 为 `false`。开启调试模式后，服务器错误页面会显示错误信息以及 panic 的堆栈跟踪，任何人都能看到。

<a name="health-checks"></a>
### 健康检查

负载均衡器和可用性监控服务通常需要一种方式来判断你的应用是否正在运行。你的应用通过 `/up` 响应这些健康检查，应用启动完成后它会返回 `200`。该路由的路径在 `bootstrap/app.go` 中设置，你可以在那里修改它：

```go
Routes: laravel.Routes{
	Web:      routes.Web,
	API:      routes.API,
	Channels: routes.Channels,
	Health:   "/up",
},
```

把你的负载均衡器或监控服务指向这个 URL 即可。要进一步了解健康检查路由的响应方式，请查阅路由指南中关于[健康检查路由](/go/docs/routing#the-health-route)的章节。

<a name="deploying-to-laravel-cloud"></a>
## 部署到 Laravel Cloud

当你准备好让 Laravel Go 应用面向真实用户时，[Laravel Cloud](https://laravel.com/cloud) 是运行它的最佳选择。Laravel Cloud 是由 Laravel 背后的团队打造的全托管部署平台。每次你推送到 Git 时，它都会部署你的应用，并且包含：

- 随流量变化的[自动伸缩](https://laravel.com/cloud/docs/compute#autoscaling)，以及应用空闲时的[缩容至零](https://laravel.com/cloud/docs/compute#scale-to-zero)，让你只为实际用量付费
- 为每个拉取请求提供的[预览环境](https://laravel.com/cloud/docs/preview-environments)
- 托管的 [MySQL](https://laravel.com/cloud/docs/resources/databases/laravel-mysql) 和 [Postgres](https://laravel.com/cloud/docs/resources/databases/postgres) 数据库，以及 [Valkey](https://laravel.com/cloud/docs/resources/caches/valkey) 缓存
- [托管队列](https://laravel.com/cloud/docs/queues)，其 worker 数量会随等待中的任务数量伸缩
- 用于存放应用文件的[对象存储](https://laravel.com/cloud/docs/resources/object-storage)
- 托管的 [WebSocket 服务器](https://laravel.com/cloud/docs/resources/websockets)

要部署你的应用，请[开始使用 Laravel Cloud](https://laravel.com/cloud)。

<a name="next-steps"></a>
## 下一步

现在你的应用已经运行起来了，你可能想知道接下来该学些什么。可以从以下指南入手，了解一个 Laravel 应用是如何组织起来的：

- [开发](/go/docs/development)
- [配置](/go/docs/configuration)
- [目录结构](/go/docs/structure)
- [请求生命周期](/go/docs/lifecycle)
- [上下文](/go/docs/context)

熟悉了基础知识之后，你就可以开始动手构建了。下面这些指南会带你了解大多数应用最先用到的部分，从定义路由、验证输入，到存储数据和测试你的成果：

- [路由](/go/docs/routing)
- [验证](/go/docs/validation)
- [数据库](/go/docs/database)
- [模型](/go/docs/models)
- [Inertia](/go/docs/inertia)
- [测试](/go/docs/testing)
