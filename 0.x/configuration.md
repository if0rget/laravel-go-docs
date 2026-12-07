# 配置

- [简介](#introduction)
- [环境配置](#environment-configuration)
    - [判断当前环境](#determining-the-current-environment)
    - [内置设置](#the-built-in-settings)
- [修改 Laravel 的配置](#changing-laravels-configuration)
    - [读取环境变量](#reading-environment-variables)
    - [访问配置值](#accessing-configuration-values)
- [你自己的设置](#your-own-settings)
- [调试模式](#debug-mode)
- [基础路径](#the-base-path)
- [测试中的配置](#configuration-in-tests)

<a name="introduction"></a>
## 简介

你的应用需要一些在你的机器和服务器之间有所不同的设置，例如数据库凭据、邮件服务器，以及所调用服务的密钥。Laravel 会从环境变量中读取其中的大部分设置，所以你很少需要编写配置代码。

当某项设置仅靠一个变量无法表达时（比如第二个数据库连接），你可以在自己的 `Configure` 函数中修改它。Laravel 以带类型的 `config.Config` 结构体的形式把设置交给你的代码，因此拼错的设置名会导致编译失败，而不是悄悄读到一个空值。

<a name="environment-configuration"></a>
## 环境配置

根据应用运行的位置使用不同的设置往往很有帮助。例如，你可能在自己的机器上使用内存缓存，而在生产环境中使用 Redis。

Laravel 会从应用根目录下的 `.env` 文件中读取环境变量。新应用包含一个 `.env.example` 文件，其中列出了最常用的变量，安装程序会替你把它复制为 `.env`。如果你与团队协作，请让 `.env.example` 保持最新并填入占位值，这样每个人都能看到应用需要哪些变量。

由服务器或进程管理器设置的变量优先于 `.env`，所以在生产环境中你也可以改在那里设置它们。应用启动时，Laravel 还会把 `.env` 文件中的变量复制到进程的环境中，因此调用 `os.Getenv` 的库（比如支付服务商的 SDK）也能读到它们。

> [!WARNING]
> `.env` 文件中保存着加密密钥和数据库密码等机密信息，所以不要把它提交到版本控制中。

包含空格的值需要用双引号括起来。值可以通过 `${NAME}` 引用另一个变量。如果值中包含 `$`（比如密码），请把它放在单引号中，使其保持原样：

```ini
APP_NAME="My Application"
MAIL_FROM_NAME="${APP_NAME} Support"
DATABASE_URL='postgres://app:s3cr$t@127.0.0.1/app'
```

<a name="determining-the-current-environment"></a>
### 判断当前环境

`APP_ENV` 变量指明了应用所运行的环境。在你的机器上把它设置为 `local`，在服务器上设置为 `production`。未设置 `APP_ENV` 时，应用会以 `production` 环境运行。

Laravel 在生产环境中会更加谨慎。例如：

- 可能破坏数据的命令（比如 [`migrate`](/go/docs/migrations#running-migrations-in-production)）在运行之前会要求你确认。
- Laravel [只响应](/go/docs/middleware#trusting-hosts)发往 `APP_URL` 中的主机及其子域名的请求。

你还可以让[调度任务](/go/docs/scheduling#additional-constraints)只在特定的环境中运行。你的测试始终运行在 `testing` 环境中。

在代码中任何拥有上下文的地方（比如处理器），你都可以检查当前环境。`config` 包为 `local`、`testing`、`staging` 和 `production` 提供了常量：

```go
env := config.From(r).App.Env

if env == config.Local {
	// 当前环境是 local...
}

if env == config.Local || env == config.Staging {
	// 当前环境是 local 或 staging...
}
```

<a name="the-built-in-settings"></a>
### 内置设置

框架的每个部分在 `config.Config` 中都有一个对应的配置段，其中每个字段都读取一个环境变量。以下是大多数应用会修改的设置：

| 字段 | 变量 | 默认值 | 作用 |
| --- | --- | --- | --- |
| `App.Name` | `APP_NAME` | `Laravel` | 应用的名称。 |
| `App.Env` | `APP_ENV` | `production` | 应用所运行的[环境](#determining-the-current-environment)。 |
| `App.Debug` | `APP_DEBUG` | `false` | 错误页面是否显示[详细信息](#debug-mode)。 |
| `App.URL` | `APP_URL` | `http://localhost` | 应用对外提供服务的 URL。 |
| `App.Key` | `APP_KEY` | 无 | [加密密钥](/go/docs/encryption#configuration)。 |
| `Server.Host` | `SERVER_HOST` | `127.0.0.1` | 服务器监听的地址。 |
| `Server.Port` | `SERVER_PORT` | `8000` | 服务器监听的端口。 |
| `Database.URL` | `DATABASE_URL` | 无 | 要连接的[数据库](/go/docs/database#configuration)。 |
| `Database.WriteURL` | `DB_WRITE_URL` | `DATABASE_URL` | 当连接配置了[只读副本](/go/docs/database#read-and-write-connections)时，写操作和事务所使用的数据库。 |
| `Database.ReadHosts` | `DB_READ_HOSTS` | 无 | [只读副本](/go/docs/database#read-and-write-connections)，以逗号分隔的主机或完整 URL。 |
| `Database.Sticky` | `DB_STICKY` | `config.StickyAfterWrites` | 写操作之后的读操作是否[在本次请求的剩余时间内](/go/docs/database#read-and-write-connections)使用主库。把 `DB_STICKY` 设置为 `false` 会将其设为 `config.NeverSticky`。 |
| `Session.Driver` | `SESSION_DRIVER` | `cookie` | [Session](/go/docs/session#configuration) 数据的存放位置。 |
| `Session.Lifetime` | `SESSION_LIFETIME` | `120` 分钟 | 空闲的 Session 能保持多久。 |
| `Cache.Store` | `CACHE_STORE` | `memory` | [缓存](/go/docs/cache#configuration)存放其值的位置。 |
| `Cache.Connection` | `DB_CACHE_CONNECTION` | 默认数据库 | [`database` 缓存存储](/go/docs/cache#the-database-store)使用的连接，取 [`cfg.Database.Connections`](/go/docs/database#using-more-than-one-database) 中的一个。 |
| `Cache.LockConnection` | `DB_CACHE_LOCK_CONNECTION` | `Cache.Connection` | `database` 缓存存储的[锁](/go/docs/cache#atomic-locks)所使用的连接。 |
| `Filesystems.Default` | `FILESYSTEM_DISK` | `local` | 默认的[存储磁盘](/go/docs/filesystem#configuration)。 |
| `Log.Level` | `LOG_LEVEL` | `info` | Laravel 写入的最低[日志级别](/go/docs/logging#log-levels)。 |
| `Log.Channels` | `LOG_CHANNEL` | `stderr` | Laravel 写入[日志行](/go/docs/logging#channels)的位置：`stderr`、`stdout`、`daily`，或由它们组成的逗号分隔列表。 |
| `Mail.Mailer` | `MAIL_MAILER` | `log` | 用于发送邮件的 [mailer](/go/docs/mail#mailers)。 |
| `Queue.Default` | `QUEUE_CONNECTION` | 设置了 `DATABASE_URL` 时为 `database`，否则为 `sync` | Laravel 推送[任务（job）](/go/docs/queues#connections-and-queues)时使用的连接。 |
| `Redis.Connections["default"]` | `REDIS_URL` | `redis://127.0.0.1:6379` | 你的代码、Session 和队列所使用的 [Redis 连接](/go/docs/redis#configuration)。 |
| `Inertia.SSR` | `INERTIA_SSR` | `false` | Inertia 页面是否先[在服务端渲染](/go/docs/inertia#server-side-rendering)。 |

`config` 包的文档列出了每个字段及其读取的变量，各项功能的指南也介绍了它们各自的设置。

<a name="changing-laravels-configuration"></a>
## 修改 Laravel 的配置

环境变量可以覆盖大多数设置，但有些设置需要通过代码完成，比如第二个数据库连接或你自己的存储磁盘。对于这些情况，请在 `bootstrap/app.go` 中为你的选项提供一个 `Configure` 函数。Laravel 会用它根据环境构建好的配置来调用这个函数，而函数只需修改它需要的字段。

例如，要为报表数据库添加第二个数据库连接，把该连接添加到 `cfg.Database.Connections` 即可：

```go
// bootstrap/app.go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
)

func Options() laravel.Options {
	return laravel.Options{
		Configure: configure,
		// ...
	}
}

func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Connections = map[string]config.Connection{
		"reporting": {URL: env.String("REPORTING_DATABASE_URL", "")},
	}
}
```

在 `configure` 运行时，`cfg` 中已经包含了来自 `DATABASE_URL` 的默认连接，以及环境所设置的其他所有设置。[数据库指南](/go/docs/database#using-more-than-one-database)详细介绍了连接。

Laravel 在测试中也会运行 `configure`，作用于[测试配置](#configuration-in-tests)之上，因此你的测试拥有与应用相同的连接和磁盘。

<a name="reading-environment-variables"></a>
### 读取环境变量

`configure` 函数通过它的 `env` 参数读取变量。当变量未设置或为空（`REPORTING_DATABASE_URL=`）时，`String`、`Int` 和 `Bool` 方法会返回你提供的备用值。`List` 会把逗号分隔的值拆分为字符串切片：

```go
lifetime := env.Int("SESSION_LIFETIME", 120)
domain := env.String("SESSION_DOMAIN", "")
key := env.Require("STRIPE_KEY")
roles := env.List("ADMIN_ROLES") // ADMIN_ROLES=admin,editor 得到 ["admin", "editor"]
```

对于应用缺少它就无法启动的变量，请使用 `Require`；如果该变量未设置，Laravel 会在启动时把它与其他无效的变量一并报告出来。

对于拥有自身类型的设置（例如一段时长），`env.Value` 接受一个用于解析变量文本的函数：

```go
timeout := env.Value("REPORTING_TIMEOUT", 10*time.Second, time.ParseDuration)
```

当某个变量的值不合理时（比如 `APP_DEBUG=maybe`），应用会拒绝启动并列出所有问题，包括你自己的代码所读取的变量中的问题：

```text
config: APP_DEBUG is set to "maybe", which isn't true or false
config: SERVER_PORT is set to "http", which isn't a port from 1 to 65535
```

<a name="accessing-configuration-values"></a>
### 访问配置值

你可以在应用的任何地方（处理器、中间件、任务或命令）读取配置，只需用代码收到的[上下文](/go/docs/context)调用 `config.From`。框架的每个部分都有自己的配置段（`App`、`Session`、`Mail` 等），每项设置都是其上的一个字段。在处理器中，传入请求即可：

```go
package welcome

import (
	"go.laravel.com/config"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	return web.Text("Welcome to " + config.From(r).App.Name)
}
```

你为自己的应用添加的设置（比如 Stripe 密钥）则存放在应用的服务上，详见[你自己的设置](#your-own-settings)。

用于注册[路由](/go/docs/routing)和[自定义中间件](/go/docs/middleware#customizing-the-defaults)的函数是例外。它们在 Laravel 构建应用期间运行，此时还没有任何请求到达，所以没有上下文可以传给 `config.From`。取而代之的是，它们会通过第二个参数接收配置。此时配置已经完整，因此路由函数可以用它来决定注册哪些内容，例如一个只想在你的机器上启用的路由：

```go
// routes/web.go
func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/", welcome.Show)

	if cfg.App.Env == config.Local {
		route.Get("/mail-preview", mailpreview.Show)
	}
}
```

所有请求共享同一个 `config.Config`，所以在应用构建完成之后，请把它当作只读的。如果某个处理器修改了其中的字段，也会改变其他所有请求的这项设置。

<a name="your-own-settings"></a>
## 你自己的设置

当你的应用调用 Stripe 这样的第三方服务时，它需要该服务的密钥，或许还需要一些自己的设置，例如等待响应的时长。请从 Laravel 所读取的同一个环境中读取这些设置，这样在你的机器上它们来自 `.env`，而在服务器上则来自进程的环境。

Laravel 会把这个环境传给 `services.New`，也就是 `services/services.go` 中用于构建应用[服务](/go/docs/services)的函数。请在构建使用某项设置的服务时读取该设置。对于少数几个没有专用客户端的设置，你可以直接在 `services/services.go` 中定义一个小结构体，在 `Services` 上添加一个字段，并根据环境为它赋值：

```go
// services/services.go
package services

import (
	"context"
	"time"

	laravel "go.laravel.com"
	"go.laravel.com/config"
)

type Services struct {
	Stripe Stripe
}

type Stripe struct {
	// Key 是 Stripe 的私密密钥。
	Key string
	// Timeout 是放弃之前等待 Stripe 的时长。
	Timeout time.Duration
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Stripe: Stripe{
			Key:     env.String("STRIPE_KEY", ""),
			Timeout: time.Duration(env.Int("STRIPE_TIMEOUT", 10)) * time.Second,
		},
	}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

新应用中已经带有 `From` 函数，它会从上下文中返回你的服务。`env` 参数拥有与 `configure` 的 `env` 相同的[方法](#reading-environment-variables)。如果某个变量的值无法被它们读取，例如 `STRIPE_TIMEOUT=soon`，应用会拒绝启动并列出该问题。一旦某个集成发展成了独立完整的客户端，就把它移到自己的包中，并在 `services.New` 中进行装配，详见服务指南中关于[随着应用增长组织服务](/go/docs/services#organizing-services-as-your-application-grows)的章节。

`Timeout` 字段演示了如何读取一段时长。环境变量保存的是纯文本，所以 `time.Second` 表明 `STRIPE_TIMEOUT=30` 代表 30 秒。未设置该变量时，超时时间为 10 秒。该字段始终保存一个 `time.Duration`，你可以直接把它传给 [HTTP 客户端](/go/docs/http-client)，就像下面的处理器那样。

要在处理器中使用你的设置，把请求传给 `services.From`：

```go
package payments

import (
	"net/url"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"

	"app/services"
)

func Store(r *web.Request) *web.Response {
	stripe := services.From(r).Stripe

	_, err := httpclient.Token(stripe.Key).
		Timeout(stripe.Timeout).
		Form(url.Values{"amount": {"2000"}, "currency": {"usd"}}).
		Post(r, "https://api.stripe.com/v1/payment_intents")
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

在其他地方，比如[任务（job）](/go/docs/queues#services-in-jobs)或命令中，传入代码收到的 `ctx`：

```go
key := services.From(ctx).Stripe.Key
```

> [!NOTE]
> 请为 `STRIPE_KEY` 这样的机密信息提供一个空的备用值，并让使用它的代码在其为空时返回一个指明该变量名的错误。不要让 `services.New` 在缺少机密信息时失败：Laravel 会为每条命令构建你的服务，因此在一个刚克隆下来、还没有 `.env` 文件的项目中，`key:generate` 会在创建出 `.env` 之前就失败。

<a name="debug-mode"></a>
## 调试模式

`APP_DEBUG` 控制着出错时用户能看到多少信息。开启调试模式后，服务器错误的[错误页面](/go/docs/errors#debug-mode)会显示错误的信息和类型，以及 panic 的堆栈。关闭调试模式后，页面只会显示“Server Error”。调试模式还能让视图的修改无需重启即可生效。应用的 `.env.example` 为本地开发开启了调试模式。

> [!WARNING]
> 在生产环境中务必把 `APP_DEBUG` 设置为 `false`。调试页面可能会向用户暴露应用的敏感细节。

<a name="the-base-path"></a>
## 基础路径

你的应用把文件存放在 `public` 和 `storage` 目录中。要构建指向其中某个文件的路径，可以使用 `App` 配置段的 `StoragePath` 和 `PublicPath` 方法，它们会把参数拼接到对应的目录之后：

```go
app := config.From(ctx).App

invoice := app.StoragePath("app", "invoices", "1234.pdf")
logo := app.PublicPath("images", "logo.svg")
```

Laravel 会在应用的基础路径下查找这些目录，你传给 [`web.File` 和 `web.Download`](/go/docs/responses#files) 的相对路径也是相对于它解析的。在开发期间，无论你从哪个目录运行 `laravel` 或 `go test`，基础路径都是 `go.mod` 文件所在的目录。部署后的二进制文件旁边没有 `go.mod` 文件，所以它的基础路径是你启动它时所在的目录。

如果进程管理器是从别的位置启动你的二进制文件的，请把 `APP_BASE_PATH` 设置为包含 `public` 和 `storage` 的目录：

```ini
APP_BASE_PATH=/var/www/app
```

你可以在服务器的环境中或 `.env` 文件中设置 `APP_BASE_PATH`。Laravel 仍然会从 `go.mod` 所在的目录（或者你启动已部署二进制文件时所在的目录）读取 `.env`，而不是从基础路径读取。

<a name="configuration-in-tests"></a>
## 测试中的配置

每个测试都有一份自己的配置，所以在一个测试中修改设置绝不会影响另一个测试。测试会读取你的 `.env` 文件（如果存在 `.env.testing` 则读取它），并应用 `tests/tests.go` 中的覆盖项。[测试指南](/go/docs/testing#configuring-your-tests)列出了新应用初始包含的覆盖项。

要为单个测试修改某个变量，把 `laraveltest.Env` 传给 `tests.New`。它同时适用于 Laravel 的设置和你[自己的设置](#your-own-settings)。例如，下面这个测试会检查欢迎页面是否显示了应用的名称：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/laraveltest"

	"app/tests"
)

func TestTheWelcomePageShowsTheApplicationName(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"APP_NAME": "Bookings",
	}))

	client.Get("/").AssertOK().AssertProp("name", "Bookings")
}
```

`laraveltest.Env` 只会修改你指定的变量。其他所有设置都保持它们在 `.env` 和 `tests/tests.go` 中的值。
