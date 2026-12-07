# 部署

- [简介](#introduction)
- [为生产环境构建](#building-for-production)
- [服务器上需要放置的内容](#what-goes-on-the-server)
- [环境配置](#environment-configuration)
- [运行服务器](#running-the-server)
    - [优雅停止](#stopping-gracefully)
    - [位于负载均衡器之后](#behind-a-load-balancer)
    - [健康检查](#health-checks)
    - [限制连接数](#limiting-connections)
- [运行迁移](#running-migrations)
- [队列 worker 与调度器](#queue-workers-and-the-scheduler)
- [部署到 Laravel Cloud](#deploying-to-laravel-cloud)

<a name="introduction"></a>
## 简介

当你准备好让应用面向真实用户时，你需要为生产环境构建它，为它提供一套生产环境配置，并让它的服务器、队列 worker 和调度器保持运行。本指南会逐一讲解每个步骤。如果你根本不想管理服务器，可以直接跳到 [Laravel Cloud](#deploying-to-laravel-cloud)，它是发布和扩展 Laravel Go 应用最快的方式。

<a name="building-for-production"></a>
## 为生产环境构建

你的应用会被编译为单个二进制文件，其中内置了你的迁移、填充器（seeder）和[视图](/go/docs/views)。请先构建前端资源，再构建二进制文件：

```shell
npm run build
go build -o app .
```

`go build` 会把二进制文件写到应用目录下的 `app`。如果服务器运行的操作系统或处理器与你的机器不同，例如你在 Mac 上开发而服务器是 x86 上的 Linux，请在构建时设置 `GOOS` 和 `GOARCH`：

```shell
GOOS=linux GOARCH=amd64 go build -o app .
```

如果你使用了 Inertia 的[服务端渲染](/go/docs/inertia#server-side-rendering)，请改用 `npm run build:ssr` 进行构建，并在生产环境中设置 `INERTIA_SSR=true`。

<a name="what-goes-on-the-server"></a>
## 服务器上需要放置的内容

二进制文件中包含了你的 Go 代码和视图，但应用在运行时仍然会读取几个目录。请把它们放在服务器上二进制文件的旁边：

- `public/`，其中存放着 `npm run build` 写入 `public/build/` 的资源
- `storage/`，应用会向其中写入内容，例如上传的文件和日志文件
- `bootstrap/ssr/`，如果你使用了服务端渲染

请从应用目录（也就是包含 `public/` 和 `storage/` 的那个目录）启动二进制文件。如果你的进程管理器是从别的位置启动它的，请把 [`APP_BASE_PATH`](/go/docs/configuration#the-base-path) 设置为应用目录。

> [!NOTE]
> 本地的 `storage/` 目录只属于某一台服务器，而且许多托管平台会在每次部署时清空它。在生产环境中，请改为把上传的文件保存在 [Laravel Cloud 对象存储](/go/docs/filesystem#laravel-cloud-object-storage)或[兼容 S3 的磁盘](/go/docs/filesystem#s3-compatible-disks)上。

<a name="environment-configuration"></a>
## 环境配置

生产环境需要它自己的设置，可以放在应用目录下的 `.env` 文件中，也可以放在托管平台的环境变量中。当两者设置了同一个变量时，Laravel 会使用托管平台的值。至少需要设置以下这些：

```ini
APP_ENV=production
APP_DEBUG=false
APP_KEY=base64:...
APP_URL=https://example.com
DATABASE_URL=postgres://app:secret@db.internal/example
```

生产环境应使用与你的机器不同的密钥。在 [Laravel Cloud](#deploying-to-laravel-cloud) 上，Cloud 会为每个环境生成独立的密钥。在你自己的服务器上，可以用 `./app key:generate --show` 生成一个。随着应用的增长，[配置指南](/go/docs/configuration)会告诉你如何添加自己的设置，并在代码中的任何位置读取它们。

> [!WARNING]
> 在生产环境中务必把 `APP_DEBUG` 设置为 `false`。开启调试模式后，服务器错误页面会向任何访问者显示错误信息以及 panic 的堆栈。

<a name="running-the-server"></a>
## 运行服务器

不带参数运行二进制文件即可启动服务，运行你的应用：

```shell
./app
```

服务器默认监听 `127.0.0.1:8000`，只有你自己的机器能够访问。在容器中，或者任何服务器必须接受来自其他机器的连接的场合，请改为监听所有网络接口：

```ini
SERVER_HOST=0.0.0.0
SERVER_PORT=8000
```

请在进程管理器（例如 systemd 或你的容器平台）之下运行服务器，这样它会随机器启动，并在停止后自动重启。要部署新版本，替换二进制文件并重启进程即可。

<a name="stopping-gracefully"></a>
### 优雅停止

当进程管理器用 `SIGTERM` 停止旧的服务器时（或者当你按下 Ctrl+C 时），Laravel 会停止接受新的连接，并给正在处理的请求留出完成的时间。服务器最多等待 20 秒。要修改这个上限，请把 `SERVER_SHUTDOWN_TIMEOUT` 设置为一个秒数，它应当略小于进程管理器在强制终止进程之前等待的时间，这样服务器会先自行退出：

```ini
SERVER_SHUTDOWN_TIMEOUT=30
```

如果到达上限时某个请求仍在运行，Laravel 会取消该请求的上下文，并以 `503` 作为响应。

服务器在停止期间会立即关闭你的[事件流](/go/docs/responses#event-streams)，以便浏览器重新连接到新的服务器。你的 [tick](/go/docs/tasks#ticks) 不会再开始新的运行，而任何标记了 `RunOnShutdown` 的 tick 会在正在处理的请求和[后台工作](/go/docs/context#background-work)完成之后最后运行一次。

<a name="behind-a-load-balancer"></a>
### 位于负载均衡器之后

大多数生产服务器都位于负责处理 HTTPS 的负载均衡器之后。请在 `bootstrap/app.go` 中告诉 Laravel 信任该负载均衡器，这样 `r.IP()` 才会返回访问者的地址，应用生成的 URL 也才会以 `https://` 开头：

```go
// bootstrap/app.go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Proxies = []string{"10.0.0.0/8"}
},
```

不确定该在这个列表里填什么?中间件指南的[信任代理](/go/docs/middleware#trusting-proxies)章节解释了应该列出哪些地址，以及什么时候改用 `"*"` 信任发起调用的代理就足够了。

<a name="health-checks"></a>
### 健康检查

负载均衡器和可用性监控服务通常需要一种方式来判断你的应用是否正在运行。你的应用在 `/up` 上作出响应，应用启动完成后它会返回 `200`。请把负载均衡器的健康检查指向这个 URL。如果 `/up` 与你的某个路由冲突，或者你的负载均衡器要求使用其他路径，[路由指南](/go/docs/routing#the-health-route)会告诉你如何修改它。

<a name="limiting-connections"></a>
### 限制连接数

默认情况下，Laravel 最多接受 8,192 个并发 TCP 连接（包括空闲的 keep-alive 连接和打开的[事件流](/go/docs/responses#event-streams)），这样突发的流量高峰或大量慢速客户端就无法耗尽服务器的内存。一旦服务器达到这个上限，新的连接会等待，直到某个已打开的连接关闭。

这个默认值适用于大多数应用，不过你也可以通过 `SERVER_MAX_CONNECTIONS` 环境变量来调整它：

```ini
SERVER_MAX_CONNECTIONS=2048
```

在内存受限的服务器上（例如 512 MB 的容器）可以调低这个上限；如果你的应用会同时保持数千个长连接，则可以调高它。你也可以设置 `SERVER_MAX_CONNECTIONS=0` 来禁用该限制。

<a name="running-migrations"></a>
## 运行迁移

请把运行[迁移](/go/docs/migrations)作为每次部署的一部分，并在新版本开始处理请求之前执行。在生产环境中，`migrate` 在运行之前会要求你确认，所以在部署脚本中请传入 `--force`：

```shell
./app migrate --force
```

如果你部署到多台服务器，请只在其中一台服务器或一个部署步骤中运行 `migrate`。Laravel 在迁移期间会持有一个数据库锁，所以即使两台服务器同时运行迁移，每个迁移也只会执行一次。在 [Laravel Cloud](#deploying-to-laravel-cloud) 上，把 `./app migrate --force` 放进你的部署命令中，无论你有多少个实例，Cloud 都只会在每次部署时运行它们一次。

<a name="queue-workers-and-the-scheduler"></a>
## 队列 worker 与调度器

如果你的应用会分发[队列任务（job）](/go/docs/queues)，请在进程管理器之下、与服务器并排运行至少一个队列 worker：

```shell
./app queue:work
```

worker 运行的是构建它时所用的代码，所以每次部署时都要像重启服务器一样重启你的 worker。替换二进制文件之后运行 `./app queue:restart`。每个 worker 会完成它正在运行的任务然后退出，进程管理器则会用新的二进制文件重新启动每个 worker。要了解更多信息，请查阅队列指南中关于[在生产环境中运行 worker](/go/docs/queues#running-workers-in-production) 的章节。

如果你的应用有[调度任务](/go/docs/scheduling)，请添加一条每分钟运行一次调度器的 cron 条目：

```cron
* * * * * cd /path/to/app && ./app schedule:run >> /dev/null 2>&1
```

如果你的调度中有[亚分钟级任务](/go/docs/scheduling#sub-minute-tasks)，请在替换二进制文件之后运行 `./app schedule:interrupt`，这样正在重复执行这些任务的 `schedule:run` 就会停止，而不是继续运行你的旧版本构建直到这一分钟结束。

<a name="deploying-to-laravel-cloud"></a>
## 部署到 Laravel Cloud

[Laravel Cloud](https://laravel.com/cloud) 是由 Laravel 背后的团队打造的全托管平台，也是发布和扩展 Laravel Go 应用的最佳方式。只需推送到 Git,Cloud 就会构建你的应用、运行你的迁移，并以零停机的方式发布新版本。

Cloud 会替你处理生产环境中最难做好的那些部分：

- 随流量变化的[自动伸缩](https://laravel.com/cloud/docs/compute#autoscaling)，以及应用空闲时的[缩容至零](https://laravel.com/cloud/docs/compute#scale-to-zero)，让你只为实际用量付费
- 为每个拉取请求提供的[预览环境](https://laravel.com/cloud/docs/preview-environments)
- 托管的 [MySQL](https://laravel.com/cloud/docs/resources/databases/laravel-mysql) 和 [Postgres](https://laravel.com/cloud/docs/resources/databases/postgres) 数据库，以及 [Valkey](https://laravel.com/cloud/docs/resources/caches/valkey) 缓存
- [托管队列](https://laravel.com/cloud/docs/queues)，其 worker 数量会随等待中的任务数量伸缩
- 内置的[调度器](https://laravel.com/cloud/docs/scheduled-tasks)，负责运行你的调度任务，即使应用已缩容至零也会按时唤醒它
- 用于存放应用文件的[对象存储](https://laravel.com/cloud/docs/resources/object-storage)
- 托管的 [WebSocket 服务器](https://laravel.com/cloud/docs/resources/websockets)
- HTTPS、全球[边缘网络](https://laravel.com/cloud/docs/network)、[日志](https://laravel.com/cloud/docs/logs)和[指标](https://laravel.com/cloud/docs/metrics/overview)，全部无需配置

你不需要为 Cloud 专门配置 Laravel。当应用在 Cloud 上启动时，它会监听 Cloud 分配给它的地址和端口，所以你无需设置 `SERVER_HOST` 或 `SERVER_PORT`，并且它会[信任 Cloud 的代理](/go/docs/middleware#trusting-proxies)。Cloud 还会为每个环境生成独立的 `APP_KEY`。创建 Cloud 环境时，请把前端构建和 Go 构建添加到它的构建命令中，把迁移添加到它的部署命令中：

```shell
# 构建命令
npm ci && npm run build
go build -o app .

# 部署命令
./app migrate --force
```

Cloud 会运行你的二进制文件来为应用提供服务。对于队列任务，设置 `QUEUE_CONNECTION=cloud` 即可使用 Cloud 的[托管队列](/go/docs/queues#laravel-cloud)。对于[广播](/go/docs/broadcasting)，请使用 Cloud 托管的 Reverb，而不是在生产环境中运行本地的 [`reverb:start`](/go/docs/websockets) 服务器。

应用日志、调度命令的输出以及上报的服务器错误会自动流式传输到 Cloud 的 [Logs](https://laravel.com/cloud/docs/logs) 页面。

Cloud 也会运行你的[调度任务](/go/docs/scheduling)，无需管理任何 cron 条目。按照 Cloud 的[调度任务指南](https://laravel.com/cloud/docs/scheduled-tasks)所示，在环境的 App 集群上启用 **Scheduler** 开关，Cloud 就会每分钟运行一次 `schedule:run`。当你的环境运行着多个实例时，请用 [`OnOneRunner`](/go/docs/scheduling#running-on-one-runner) 标记那些只应运行一次的任务，并把 `CACHE_STORE` 设置为所有实例共享的存储，例如 `database`。

要部署你的第一个应用，请[开始使用 Laravel Cloud](https://laravel.com/cloud)。
