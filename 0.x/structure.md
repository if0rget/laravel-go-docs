# 目录结构

- [简介](#introduction)
- [根目录](#the-root-directory)
    - [`resources` 目录](#the-resources-directory)
    - [`storage` 目录](#the-storage-directory)
    - [`tests` 目录](#the-tests-directory)
- [应用的包](#your-applications-packages)
    - [配置你的应用](#configuring-your-application)
    - [路由、处理器与中间件](#routes-handlers-and-middleware)
    - [模型](#models)
    - [服务与设置](#services-and-settings)
    - [控制台命令与调度](#console-commands-and-the-schedule)
    - [事件与监听器](#events-and-listeners)
    - [任务（job）](#jobs)
    - [添加你自己的包](#adding-your-own-packages)

<a name="introduction"></a>
## 简介

新的 Laravel 应用已经为你的路由、处理器、模型和页面组件安排好了位置，因此你、你的队友以及与你一起编写代码的代理都知道到哪里去找各个部分。

在开发过程中，会出现一些被 Git 忽略的路径：`go build` 生成的 `app` 二进制文件、`node_modules/`、Vite 构建到 `public/build/` 中的资源、`bootstrap/ssr/` 中的 SSR 包，以及你的 `.env` 文件。

<a name="the-root-directory"></a>
## 根目录

| 路径 | 内容 |
| --- | --- |
| `go.mod`、`go.sum` | 模块的名称和依赖，其中包括 Laravel。 |
| `main.go` | 程序的入口，负责引导并运行你的应用。 |
| `.env` | 你的[环境配置](/go/docs/configuration#environment-configuration)，包括数据库 URL 和加密密钥。 |
| `package.json` | 前端依赖和 npm 脚本（比如 `npm run dev`）。 |
| `vite.config.ts` | Vite 的配置，包括插件、前端入口，以及 `npm run check` 所应用的格式化和 lint 规则。 |
| `database/migrations/` | 应用的[数据库迁移](/go/docs/migrations)。 |
| `database/schema/` | 你的 [schema 转储](/go/docs/migrations#squashing-migrations)，在压缩迁移时由 `schema:dump` 生成。 |
| `database/seeders/` | 应用的[数据库填充器（seeder）](/go/docs/seeding)，用于填充初始数据或测试数据。 |
| `database/factories/` | 你的[模型工厂](/go/docs/factories)，用于生成测试数据和填充数据。 |
| `bootstrap/`、`routes/`、`handlers/`、`models/` 等 | 应用的 [Go 包](#your-applications-packages)。 |
| `resources/` | 你的[前端源码](#the-resources-directory)，包括页面组件、视图和样式。 |
| `public/` | 对外公开提供的静态资源，例如 `favicon.ico` 以及位于 `public/build/` 中编译好的 Vite 包。 |
| `storage/` | [应用生成的文件](#the-storage-directory)，比如上传的文件和日志。 |
| `bootstrap/ssr/` | 由 `npm run build:ssr` 构建的[服务端渲染](/go/docs/inertia#server-side-rendering)包。 |
| `tests/` | 你的[测试](#the-tests-directory)。 |

`go.mod` 把你的模块命名为 `app`，所以你的包之间通过以 `app` 开头的路径相互导入（例如 `app/models`）。你新增的目录，比如 `billing`，就会成为 `app/billing` 包。

<a name="the-resources-directory"></a>
### `resources` 目录

`resources` 目录存放前端的源码（Vite 会把它构建到 `public/build/` 中）以及你的视图：

| 路径 | 内容 |
| --- | --- |
| `resources/js/app.tsx` | 前端的入口，负责启动 Inertia。 |
| `resources/js/pages/` | 你的 [Inertia](/go/docs/inertia) 页面组件。处理器通过名称来渲染组件，所以 `inertia.Render("Welcome", ...)` 渲染的是 `Welcome.tsx`。`Error.tsx` 用于渲染应用的[错误页面](/go/docs/inertia#error-pages)。 |
| `resources/views/app.html` | [根视图](/go/docs/inertia#the-root-view)，也就是每个页面都在其中渲染的 HTML 文档。你的其他[视图](/go/docs/views)同样位于 `resources/views` 中。 |
| `resources/css/app.css` | 你的样式，其中导入了 Tailwind。 |
| `resources/images/` | 页面所导入的图片。Vite 会把它们与其他资源一起打包。 |
| `resources/resources.go` | `Views` 变量，它把 `resources/views` 嵌入到你的二进制文件中，因此你只需部署单个文件。 |

<a name="the-storage-directory"></a>
### `storage` 目录

`storage` 目录存放应用写入的文件，Git 会忽略其中的内容。`storage/app/` 用于存放应用需要保留的文件，比如上传的文件。`public` [磁盘](/go/docs/filesystem)把文件存储在 `storage/app/public` 中，Laravel 会在 `/storage` 下[对外提供这些文件](/go/docs/filesystem#the-public-disk)，因此用户可以通过 `/storage/avatars/1.png` 下载存储在 `avatars/1.png` 的头像。`local` 磁盘则把私有文件保存在 `storage/app/private` 中。

在生产环境中，你通常会改为把上传的文件存放在对象存储中，这样每台服务器看到的都是相同的文件，并且这些文件在重新部署后依然存在。[Laravel Cloud 对象存储](/go/docs/filesystem#laravel-cloud-object-storage)开箱即用，无需安装任何东西；你也可以在 `.env` 文件中填写 `AWS_*` 变量，使用任意[兼容 S3 的磁盘](/go/docs/filesystem#s3-compatible-disks)。

`storage/logs/` 存放 `daily` [日志通道](/go/docs/logging#channels)的文件。新应用会把日志写到标准错误输出，同时把警告和错误写入这里按天生成的文件中。

<a name="the-tests-directory"></a>
### `tests` 目录

`tests` 目录存放你的[测试](/go/docs/testing)。它们位于 `tests/feature` 中，属于 `feature_test` 包，因此会像其他包一样通过路径导入应用的包（`app/models` 和 `app/tests`）。应用初始带有两个测试：`welcome_test.go` 测试欢迎页面，`api_test.go` 测试 `/api/version` 路由。使用 `go test ./...` 运行它们。它们需要一个 PostgreSQL 数据库，详见[刷新数据库](/go/docs/testing#refreshing-the-database)。

<a name="your-applications-packages"></a>
## 应用的包

你的大部分代码都位于应用根目录下的 Go 包中。每个包只存放一类代码：`routes` 存放路由文件，`models` 存放模型，依此类推。

<a name="configuring-your-application"></a>
### 配置你的应用

`bootstrap/app.go` 负责配置你的应用。它的 `Options` 函数指定了你的路由文件、视图、[数据库驱动](/go/docs/database#drivers)和服务，并为你的 Web 路由添加了 [Session 认证](/go/docs/authentication)和 [Inertia 中间件](/go/docs/inertia#the-inertia-middleware)。它还汇总了其他包所维护的列表，比如 `migrations.All` 和 `commands.All`。每当你要[修改默认中间件](/go/docs/middleware#customizing-the-defaults)或[自定义错误处理](/go/docs/errors#customizing-the-error-handler)时，都会回到这个文件。

`main.go` 通过 `laravel.Run(bootstrap.Options())` 运行这份配置。不带参数时，它会启动服务来运行你的应用；带上命令名时（比如 `laravel migrate`），它会运行对应的[控制台命令](/go/docs/console)。

`tests/tests.go` 从同一个 `Options` 函数出发，因此你的测试运行的就是你要发布的应用。它的 `New` 函数通过 `laraveltest.Env` 应用测试环境的覆盖项，并添加了 `laraveltest.RefreshDatabase`，后者会为每个测试提供独立的数据库。你的测试会调用 `tests.New(t)`，所以请把仅用于测试的覆盖项和选项添加到那里，详见[配置你的测试](/go/docs/testing#configuring-your-tests)。

<a name="routes-handlers-and-middleware"></a>
### 路由、处理器与中间件

`routes` 目录存放你的路由文件。大多数路由都应放在 `web.go` 中，其中的路由运行时带有 Session、加密 Cookie、[CSRF 保护](/go/docs/csrf)和 Inertia。`api.go` 中的路由是无状态的，Laravel 会为它们的 URI 加上 `/api` 前缀，因此 `api.go` 中的 `/version` 路由会在 `/api/version` 上响应。`channels.go` 决定谁可以订阅你的私有和 presence [广播频道](/go/docs/broadcasting)。要了解更多信息，请查阅路由指南中关于[默认路由文件](/go/docs/routing#the-default-route-files)的章节。

路由指向[处理器](/go/docs/handlers)，也就是 `handlers` 中把请求转换为响应的函数。请为每个资源提供一个独立的包，例如用 `handlers/posts` 存放列出、显示和保存文章的路由所对应的处理器，这样你的路由文件读起来就是 `posts.Index` 和 `posts.Store`。应用初始带有 `welcome` 包，其中的 `Show` 处理器负责渲染欢迎页面。

你的应用没有专门存放[中间件](/go/docs/middleware)的包。请把每个中间件放在它所属功能的包中（例如 `app/billing` 中的 `billing.Subscribed`）。如果你自己创建一个名为 `middleware` 的包，它会与 Laravel 的 `middleware` 包重名，于是每个同时使用两者的文件都需要导入别名。`bootstrap/app.go` 中的 `share` 函数会与每个页面[共享数据](/go/docs/inertia#shared-data)，包括应用的名称和闪存的状态消息。

<a name="models"></a>
### 模型

`models` 目录存放你的[模型](/go/docs/models)。模型是一个结构体，用于读写你的某一张数据库表。应用初始在 `models/user.go` 中带有一个对应 `users` 表的 `User` 模型，[认证](/go/docs/authentication)功能用它来让用户登录。

<a name="services-and-settings"></a>
### 服务与设置

大多数设置都来自 `.env` 文件，所以新应用没有配置文件。当你需要修改环境变量无法表达的内容时（例如添加一个存储磁盘），可以在 `bootstrap/app.go` 中为你的选项添加一个 `Configure` 函数，详见[修改 Laravel 的配置](/go/docs/configuration#changing-laravels-configuration)。

你的处理器和任务（job）常常会共享某个根据[你自己的设置](/go/docs/configuration#your-own-settings)一次性构建出来的服务，比如支付服务商的客户端。`services/services.go` 用来存放它们：`Services` 结构体、构建它的 `New` 函数，以及从上下文中返回它的 `From` 函数。这个结构体起初是空的。例如，要添加一个计费客户端，为它添加一个字段并在 `New` 中为该字段赋值：

```go
package services

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/config"

	"app/billing"
)

type Services struct {
	Billing *billing.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Billing: billing.NewClient(
			env.String("STRIPE_KEY", ""),
			env.String("BILLING_CURRENCY", "usd"),
		),
	}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

这里的 `app/billing` 代表一个你自己的包。Laravel 在构建应用时只调用一次 `New`，而[处理器](/go/docs/handlers#handlers-with-dependencies)可以通过 `services.From(r).Billing` 获取这个客户端。请让 `services/services.go` 专注于装配你的依赖，并把每个集成放在它自己的包中，而不是把所有实现都放进 `services/`。要进一步了解如何组织服务、避免循环导入，以及如何用普通函数承载无状态的领域逻辑，请查阅[服务指南](/go/docs/services)。

`services` 之所以是一个独立的包，是因为 `bootstrap` 导入了你的处理器和任务。如果某个任务为了获取服务而导入 `bootstrap`，Go 会因循环导入而拒绝编译。

> [!WARNING]
> 所有请求共享 `New` 构建出的服务，所以每个服务都必须能够安全地被多个 goroutine 同时使用。请把与单次请求相关的值（比如已登录的用户）作为参数传给服务的方法，而不是把它们保存在服务的字段中。

<a name="console-commands-and-the-schedule"></a>
### 控制台命令与调度

`commands` 目录存放你的[控制台命令](/go/docs/console#writing-commands)。`commands.go` 在 `All` 中列出它们，`schedule.go` 存放你的[调度](/go/docs/scheduling)，其中初始带有一个每小时运行一次 `inspire` 的示例。

应用初始在 `inspire.go` 中带有一个示例命令 `inspire`，当你运行 `laravel inspire` 时它会打印一句励志名言。它的作用是向你展示命令的基本形态，所以在你写出自己的命令之后就可以删除它。同时也请把 `commands.go` 的 `All` 中的 `&Inspire{}` 以及它在 `schedule.go` 中的条目一并移除。

<a name="events-and-listeners"></a>
### 事件与监听器

`events` 目录存放你的[事件](/go/docs/events)。事件是一个结构体，用于描述应用做过的某件事，比如 `OrderPlaced`。`listeners` 目录存放响应这些事件的函数，`listeners.go` 在 `All` 中列出它们。例如，`SendOrderConfirmation` 监听器可能会给每位客户发送一封收据邮件。应用初始在 `events/example.go` 中带有一个 `ExampleEvent`，在 `listeners/example.go` 中带有一个 `HandleExample` 监听器，在你写出自己的事件和监听器之后就可以删除它们。

<a name="jobs"></a>
### 任务（job）

`jobs` 目录存放你的[队列任务](/go/docs/queues#creating-jobs)，`jobs.go` 在 `All` 中为每种任务类型列出一个值。这个列表起初是空的，`laravel make:job` 会把它生成的每个任务添加到 `jobs.All` 中。

<a name="adding-your-own-packages"></a>
### 添加你自己的包

随着应用的增长，你会写出一些应用中尚无对应包的代码。请为每一类代码提供独立的包。以下是常见的几个：

| 包 | 内容 |
| --- | --- |
| `features/` | 你的[功能开关](/go/docs/feature-flags#defining-features)。 |
| `mails/` | 你的 [mailable](/go/docs/mail#writing-mailables)。 |
| `notifications/` | 你的[通知](/go/docs/notifications#writing-notifications)。 |
| `policies/` | 你的[授权策略（policy）](/go/docs/authorization#writing-policies)。 |

请根据包所提供的功能来命名，例如带有 `billing.Charge` 函数的 `billing`，而不是根据它所存放的代码种类来命名（比如 `util`）。请把它们放在根目录下，而不是放在 `internal` 目录中，因为不会有其他模块导入你的应用。

Laravel 不会扫描你的目录，所以它只运行 `bootstrap.Options` 中列出的代码。mailable 或策略不需要列出，因为是你自己的代码在调用它们。而任务、监听器、命令或功能开关则需要列出，即便它们位于自己独立的包中。下面这个 `FulfillOrder` 任务位于你的 `store` 包中，所以 `jobs.All` 从那里列出它：

```go
// jobs/jobs.go
package jobs

import "app/store"

var All = []any{
	store.FulfillOrder{},
}
```

> [!WARNING]
> 如果你忘记列出某个任务，分发它时会返回一个错误，提示你把它加上。但如果你忘记列出某个监听器，Laravel 就永远不会调用它，而且不会有任何警告。
