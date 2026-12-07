# 包开发

- [简介](#introduction)
- [创建包](#creating-a-package)
- [Register 方法](#the-register-method)
    - [包可以添加什么](#what-a-package-can-add)
- [安装包](#installing-a-package)
    - [添加模块](#adding-the-module)
    - [列出包](#listing-the-package)
- [配置](#configuration)
- [服务](#services)
- [路由](#routes)
- [中间件](#middleware)
- [视图](#views)
- [静态资源](#assets)
    - [使用 Vite 构建静态资源](#building-assets-with-vite)
- [迁移](#migrations)
    - [填充器（seeder）](#seeders)
- [命令与调度任务](#commands)
- [功能开关](#feature-flags)
- [错误](#errors)
- [日志](#logging)
- [启动时检查](#checks-at-startup)
- [测试包](#testing-packages)

<a name="introduction"></a>
## 简介

包是用可复用的功能扩展 Laravel 的主要方式，小到支付服务商的客户端，大到带有自己的路由、视图和数据库表的完整后台管理面板。

通用的 Go 模块（比如支付服务商的 SDK）可以在任何 Go 程序中使用，照常用 `go get` 添加即可。Laravel 包则更进一步。Laravel 包是一个普通的 Go 模块，其中有一个实现了 `laravel.Package` 的类型；通过该类型的 [`Register` 方法](#the-register-method)，包可以向每个安装它的应用添加设置、服务、路由、视图、静态资源和迁移。

为了演示每个部分，我们将构建 `github.com/example/inspire`，这个包提供励志名言，并带有自己的设置、服务、路由、中间件、视图和样式表。

<a name="creating-a-package"></a>
## 创建包

为你的包创建一个模块，然后把 Laravel 添加进去：

```shell
go mod init github.com/example/inspire
go get go.laravel.com
```

<a name="the-register-method"></a>
## Register 方法

任何带有接收 `*laravel.Registrar` 的 `Register` 方法的类型都是一个包。这个方法是包向应用添加一切内容的入口。名言包把它的名言保存在 `Quotes` 类型中，其 `New` 函数返回供应用安装的值：

```go
// inspire 包在 Laravel 应用中提供励志名言。
package inspire

import (
	"math/rand/v2"

	laravel "go.laravel.com"
)

// Quotes 是励志名言。通过 laravel.Options.Packages 安装它。
type Quotes struct {
	all []string
}

// New 返回这个包。
func New() *Quotes {
	return &Quotes{}
}

// Register 把这个包安装到应用中。
func (q *Quotes) Register(app *laravel.Registrar) error {
	// 读取设置，然后添加路由、中间件、视图、命令等等...

	return nil
}

// Random 返回其中一条名言。
func (q *Quotes) Random() string {
	return q.all[rand.IntN(len(q.all))]
}
```

Laravel 会在应用启动期间、开始处理请求或运行命令之前，调用每个已安装包的 `Register` 方法。你的包在 `Register` 的开头读取它的[设置](#configuration)，这样就可以根据设置决定要添加什么。返回错误会阻止应用启动，这让你的包可以在部署时就[发现错误的设置](#checks-at-startup)。

<a name="what-a-package-can-add"></a>
### 包可以添加什么

在 `Register` 内部，`*laravel.Registrar` 为应用在 `bootstrap/app.go` 中设置的每个选项都提供了对应的方法：

| 方法 | 添加的内容 | `laravel.Options` 中的对应项 |
| --- | --- | --- |
| `Env()`、`Config()` | 不添加任何内容。它们分别返回用于读取[你的设置](#configuration)的环境，以及应用的最终配置。 | `Env`、`Config` |
| `Services` | 包的[服务](#services)，包的任务（job）和应用的处理器通过上下文找到它们 | `Services` |
| `Web`、`API`、`Bare` | web 或 API 分组中的[路由](#routes)，或不带前缀和分组中间件的裸路由 | `Routes.Web`、`Routes.API`、`Routes.Bare` |
| `Channels` | 谁可以订阅包的[广播频道](#routes) | `Routes.Channels` |
| `Middleware` | 全局、web 和 API [中间件](#middleware) | `Middleware` |
| `Views`、`ViewFuncs` | [视图](#views)命名空间，以及每个视图都可以调用的[函数](/go/docs/templates#functions-of-your-own) | `Views`、`ViewFuncs` |
| `Assets` | 在 `/vendor/<namespace>/` 下提供的嵌入式[静态资源](#assets) | 无 |
| `Migrations`、`Seeders` | `migrate` 运行的[迁移](#migrations)，以及 `db:seed` 运行的[填充器（seeder）](#seeders) | `Migrations`、`Seeders` |
| `Commands` | [控制台命令](#commands) | `Commands` |
| `Jobs`、`Workflows`、`Schedule` | [队列任务和调度任务](#commands)，以及持久化的[工作流](/go/docs/workflows) | `Jobs`、`Workflows`、`Schedule` |
| `Listeners` | [事件监听器](/go/docs/events#listeners-from-packages) | `Listeners` |
| `Ticks` | 在每个服务器进程内重复执行的 [tick](/go/docs/tasks#ticks) | `Ticks` |
| `Features` | [功能开关](#feature-flags) | `Features` |
| `Errors` | 自定义的[错误](#errors)报告与渲染 | `Errors` |
| `LogHandler` | 能看到每条记录的[日志处理器](#logging) | `LogHandler` |
| `CacheStore`、`SessionStore`、`FeatureStore`、`WorkflowStore` | 应用按名称选用的自定义存储（比如[缓存存储](/go/docs/cache#cache-stores-of-your-own)或 [Session 存储](/go/docs/session#session-stores-of-your-own)） | `CacheStores`、`SessionStores`、`FeatureStore`、`WorkflowStore` |
| `Mailer`、`QueueConnection`、`NotificationChannels`、`SlackActions` | [mailer](/go/docs/mail#writing-a-transport)、[队列连接](/go/docs/queues#writing-a-driver)、[通知渠道](/go/docs/notifications#package-channels)或 [Slack 动作](/go/docs/slack#writing-actions) | `Mailers`、`QueueConnections`、`NotificationChannels`、`SlackActions` |
| `SearchEngine` | 由 `SEARCH_ENGINE` 选用的[搜索引擎](/go/docs/search#custom-engines) | `SearchEngines` |

当你的包添加存储时，请给它起一个自己的名称，比如 `vault`。之后，应用就可以用与 Laravel 内置存储相同的设置来选用它（例如 `CACHE_STORE=vault`）。

<a name="installing-a-package"></a>
## 安装包

把 Laravel 包安装到应用中需要两个明确的步骤：把模块添加到应用中，以及在 `bootstrap/app.go` 中列出这个包。显式地列出包可以让应用的启动过程保持透明，并让你在一个地方看到应用加载的所有包。

<a name="adding-the-module"></a>
### 添加模块

在应用的根目录下，用 `go get` 添加这个包：

```shell
go get github.com/example/inspire
```

Go 会解析出最新版本，并把该模块添加到 `go.mod` 的 `require` 块中：

```text
require github.com/example/inspire v0.1.0
```

当你在开发应用的同时开发包时，可以在应用目录中用 `go work init . ../inspire` 创建一个工作区，让 Go 指向你本地检出的代码。

<a name="listing-the-package"></a>
### 列出包

添加模块之后，它的类型就可以被导入了，但此时它还没有向你的应用添加任何内容。要激活包的设置、服务、路由、视图、中间件和迁移，请把这个包添加到 `bootstrap/app.go` 的 `Packages` 中：

```go
package bootstrap

import (
	"github.com/example/inspire"
	laravel "go.laravel.com"
)

func Options() laravel.Options {
	return laravel.Options{
		Packages: []laravel.Package{inspire.New()},
		// ...
	}
}
```

Laravel 按照你列出的顺序注册包，因此排在后面的包会把它的中间件追加到前面的包之后。应用自身的选项（`Middleware`、`Commands`、`Errors` 等）始终在所有包之后应用，因此你的应用可以修改或移除包添加的任何内容。你的测试也是基于同一个 `bootstrap.Options` 构建应用的，因此它们同样会安装这个包。

<a name="configuration"></a>
## 配置

大多数包都会暴露一些由各个应用自行决定的设置，比如 API 密钥或某个功能是否开启。给你的包定义一个 `Config` 类型，并在 `Register` 的开头用 `app.Env()` 填充它。`app.Env()` 就是 Laravel 读取自身设置时所用的环境，因此你的包的设置在开发者的机器上来自 `.env`，在服务器上则来自进程的环境：

```go
// Config 是这个包的设置。
type Config struct {
	// Header 会为每个 web 响应添加 X-Inspiration 响应头。
	// 由 INSPIRE_HEADER 设置，未设置时默认开启。
	Header bool
	// Quotes 会被添加到内置名言之后。由 INSPIRE_QUOTES 设置，
	// 以 | 分隔。
	Quotes []string
}

func (q *Quotes) Register(app *laravel.Registrar) error {
	env := app.Env()
	cfg := Config{
		Header: env.Bool("INSPIRE_HEADER", true),
		Quotes: strings.FieldsFunc(env.String("INSPIRE_QUOTES", ""), func(c rune) bool {
			return c == '|'
		}),
	}
	q.all = slices.Concat(builtIn, cfg.Quotes)

	// ...

	return nil
}
```

这里的 `builtIn` 是包自带的名言列表。如果某个变量的值无法解析，比如 `INSPIRE_HEADER=maybe`，应用会拒绝启动，并且它的错误会把你的包的这项设置与 Laravel 自身的无效设置一并列出。

有时应用需要在代码中而不是在环境中设置某个值，例如添加一条它自己的名言。为了支持这种用法，可以让 `New` 接收一些函数，在你的包从环境中读取设置之后修改这些设置：

```go
// Quotes 是励志名言。通过 laravel.Options.Packages 安装它。
type Quotes struct {
	configure []func(cfg *Config)
	all       []string
}

// New 返回这个包。每个 configure 函数都会修改
// 包从环境中读取到的设置。
func New(configure ...func(cfg *Config)) *Quotes {
	return &Quotes{configure: configure}
}
```

在 `Register` 中，在读取环境之后、使用设置之前，依次调用这些函数：

```go
for _, change := range q.configure {
	change(&cfg)
}
q.all = slices.Concat(builtIn, cfg.Quotes)
```

之后，安装了你的包的应用就可以在 `bootstrap/app.go` 中把它的修改传给 `inspire.New`，而其他所有设置都保持你的包从环境中读取到的值：

```go
Packages: []laravel.Package{
	inspire.New(func(cfg *inspire.Config) {
		cfg.Quotes = append(cfg.Quotes, "Ship it. - Taylor")
	}),
},
```

<a name="services"></a>
## 服务

`New` 返回的 `*Quotes` 值同时也是你的包的服务，因为它保存着名言。包的路由可以在 `Register` 中直接使用这个值，但包的[任务（job）](#commands)不行，因为 worker 是根据入队的数据来构建每个任务的。请用 `app.Services` 注册这个值，并给你的包提供一个 `From` 函数，用于从上下文中返回该值：

```go
func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Services(q)

	// ...

	return nil
}

// From 返回 ctx 所属应用安装的 Quotes。
func From(ctx context.Context) *Quotes {
	return laravel.ServicesOf[*Quotes](ctx)
}
```

`laravel.ServicesOf` 会在上下文携带的应用中按类型查找服务，因此请注册一个属于你的包的类型。如果两个包注册了相同类型的服务，应用会拒绝启动。之后，你的任务可以通过它们收到的 `ctx` 获取名言，应用的处理器则可以通过请求获取：

```go
quote := inspire.From(r).Random()
```

如果应用没有在 `bootstrap.Options` 中列出你的包，`From` 会 panic，因为这个错误出在应用的配置上，而不是某一个请求上。

<a name="routes"></a>
## 路由

用 `app.Web` 向 web 分组添加路由，或用 `app.API` 向 `/api` 下的 API 分组添加路由。对于不应带有 `/api` 前缀、也不应运行 web 分组的 Session 和 CSRF 中间件的端点（比如支付服务商的 webhook），请使用 `app.Bare`。每个方法都接收一个与应用路由文件中的函数形式相同的函数，该函数会收到路由器和应用的配置，而这些路由会运行它们所在分组的中间件：

```go
func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Web(func(route *routing.Router, cfg *config.Config) {
		route.Get("/inspire", q.Show).Name("inspire")
		route.Get("/inspire/page", q.Page).Name("inspire.page")
	})

	return nil
}

// Show 用一条随机名言响应 GET /inspire。
func (q *Quotes) Show(r *web.Request) *web.Response {
	return web.Text(q.Random())
}
```

请让路由名称以你的包名开头，比如 `inspire.page`，这样它们就不会与应用自己的路由名称冲突。应用通过名称链接到包的路由，例如 `urls.Route(r, "inspire.page")`。

如果你的包在私有频道或 presence 频道上进行[广播](/go/docs/broadcasting)（例如一个把每张发票的状态推送给其所有者的计费包），请用 `app.Channels` 为这些频道授权。它接收的函数与应用的 `Routes.Channels` 所接收的是同一种。Laravel 会先匹配你的模式，再匹配应用的模式，因此请让每个模式都以你的包名开头：

```go
app.Channels(func(channel *routing.Channels) {
	channel.PrivateRequest("billing.invoices.{invoice}", b.AuthorizeInvoice)
})
```

<a name="middleware"></a>
## 中间件

你的包可以用 `app.Middleware` 添加全局、web 或 API [中间件](/go/docs/middleware)，它收到的 `*laravel.Middleware` 与应用的 `Middleware` 选项收到的相同。由于你的包在 `Register` 的开头读取设置，你可以只在 `Header` 开启时才挂载 `AddInspiration`，而不必在每个请求上检查这项设置：

```go
if cfg.Header {
	app.Middleware(func(m *laravel.Middleware) {
		m.Web.Append(AddInspiration{Quotes: q})
	})
}
```

这里的 `AddInspiration` 是包的中间件，它会在每个响应的响应头中添加一条名言。应用会在所有包之后运行自己的 `Middleware` 选项，因此应用也可以在 `bootstrap/app.go` 中用 `m.Remove(inspire.AddInspiration{})` 移除包的中间件。

<a name="views"></a>
## 视图

由于部署后的 Laravel 应用往往是单个二进制文件，旁边并没有你的包的源文件，因此请用 `//go:embed` 嵌入包的[视图](/go/docs/views)，并用 `app.Views` 把它们注册到一个命名空间下：

```go
//go:embed views
var views embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(views, "views")
	if err != nil {
		return err
	}
	app.Views("inspire", files)

	return nil
}
```

包的视图是 `html/template` 文件，它们可以调用所有的 [Laravel 辅助函数](/go/docs/templates#laravels-helpers)，包括 `csrfField`、`route` 和 `vendorAsset`：

```html
<!-- views/quote.html -->

<link rel="stylesheet" href="{{vendorAsset "inspire" "inspire.css"}}">
<blockquote>{{.}}</blockquote>
<a href="{{route "inspire.page"}}">Another</a>
```

通过命名空间和名称来渲染带命名空间的视图，比如 `inspire::quote`：

```go
// Page 用一个带有名言的页面响应 GET /inspire/page。
func (q *Quotes) Page(r *web.Request) *web.Response {
	return web.View("inspire::quote", q.Random())
}
```

应用可以通过在 `resources/views/vendor/inspire/quote.html` 放置文件来覆盖包的任何视图。开发者可以运行 `laravel vendor:publish inspire quote`，从你的视图的一份副本开始修改。请为每个视图收到的数据编写文档，这样应用中的副本才能持续正常工作。

<a name="assets"></a>
## 静态资源

用 `//go:embed` 嵌入样式表、脚本和图片，并用 `app.Assets` 注册它们。Laravel 会在 `/vendor/<namespace>/<path>` 下提供这些文件：

```go
//go:embed public
var public embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(public, "public")
	if err != nil {
		return err
	}
	app.Assets("inspire", files)

	return nil
}
```

在视图中用 [`vendorAsset`](/go/docs/urls#package-assets) 函数引用包的静态资源：

```html
<link rel="stylesheet" href="{{vendorAsset "inspire" "inspire.css"}}">
```

在 Go 代码中（比如处理器里），请改为调用 `view.VendorAsset(r, "inspire", "inspire.css")`。Laravel 会把文件内容的哈希追加到 URL 上（`/vendor/inspire/inspire.css?id=34b6aba934cd2bfe`），用于清除缓存。应用可以通过在 `public/vendor/inspire/` 中放置替换文件来覆盖任何静态资源。

<a name="building-assets-with-vite"></a>
### 使用 Vite 构建静态资源

如果你的包使用 Vite 编译 JavaScript 或 CSS（例如后台仪表盘的脚本），请在发布之前构建好静态资源，提交构建产物目录，并用 `//go:embed` 嵌入它，这样安装你的包的应用就不需要 Node 或 Vite。

对于单个入口，下面这份 Vite 8 配置输出的文件名在每次构建之间保持不变（`dist/app.js` 和 `dist/style.css`）：

```js
import { defineConfig } from 'vite';

export default defineConfig({
	base: '/vendor/dashboard/',
	publicDir: false,
	build: {
		outDir: 'dist',
		cssCodeSplit: false,
		rolldownOptions: {
			input: 'resources/js/app.js',
			output: {
				entryFileNames: 'app.js',
				assetFileNames: '[name][extname]',
				codeSplitting: false,
			},
		},
	},
});
```

在 JavaScript 入口中导入你的 CSS（`import '../css/app.css'`），并把 `base` 设置为 `/vendor/<namespace>/`，这样相对的字体和图片 URL 才能正确解析。注册构建目录，并在视图中链接这些静态资源：

```go
//go:embed dist
var dist embed.FS

func (d *Dashboard) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(dist, "dist")
	if err != nil {
		return err
	}
	app.Assets("dashboard", files)

	return nil
}
```

```html
<link rel="stylesheet" href="{{vendorAsset "dashboard" "style.css"}}">
<script type="module" src="{{vendorAsset "dashboard" "app.js"}}"></script>
```

应用是从你的模块仓库下载模块的，因此它只会收到你提交的文件。尽管构建产物通常应该放进 `.gitignore`，也请提交 `dist`，并在为每个版本打标签之前重新构建它：

```shell
npx vite build
git add dist
git commit -m "Build assets"
git tag v0.2.0
```

<a name="migrations"></a>
## 迁移

需要存储数据库表的包（比如计费包的发票表）可以附带[迁移](/go/docs/migrations)。请把它们放在模块内的 `migrations` 包中。像应用的 `database/migrations` 包那样，把它们列在一个 `All` 变量中，并用 `app.Migrations` 注册：

```go
app.Migrations(migrations.All...)
```

在应用中运行 `migrate` 时，会按名称顺序一起执行包和应用的迁移，`laraveltest.RefreshDatabase` 也会把它们构建到测试数据库中。请像 `make:migration` 那样，让每个迁移的名称以创建它的时间开头（例如 `2026_11_11_090000_create_invoices_table`），这样它就会在它所依赖的表之后运行。

<a name="seeders"></a>
### 填充器（seeder）

如果你的表需要先有一些数据行应用才能工作，比如计费包提供的套餐，请附带一个写入这些数据的[填充器（seeder）](/go/docs/seeding)，并用 `app.Seeders` 注册它：

```go
app.Seeders(laravel.Seeder{Name: "billing:plans", Run: seedPlans})
```

`db:seed` 会先运行你的填充器，再运行应用自己的填充器，因此应用的填充器可以使用你的填充器写入的数据行。请像 `billing:plans` 那样，让每个填充器的名称以你的包名开头。应用可以通过添加同名的填充器来替换你的某个填充器。

<a name="commands"></a>
## 命令与调度任务

包可以注册自己的[控制台命令](/go/docs/console#writing-commands)，这样应用一安装这个包就能获得新的命令。命令的 `Run` 方法会收到一个携带着应用的 `ctx`，因此命令读取到的配置和数据库与你的路由相同。对于命令需要从包中获取的其他东西，比如名言，请给命令加一个字段：

```go
// ListQuotes 列出所有励志名言。
type ListQuotes struct {
	quotes *Quotes
}

func (*ListQuotes) Name() string        { return "inspire:list" }
func (*ListQuotes) Description() string { return "List every inspiring quote" }

func (l *ListQuotes) Run(ctx context.Context, c *console.Console) error {
	for _, quote := range l.quotes.all {
		c.Line(quote)
	}

	return nil
}
```

要注册这个命令，请在 `Register` 中调用 `app.Commands`，并把包自身的值放进该字段：

```go
app.Commands(&ListQuotes{quotes: q})
```

请像 `inspire:list` 那样，让命令名称以你的包名开头，这样 `laravel list` 会把它们显示在一起。如果应用定义了同名的命令，应用的命令会替换包的命令。

如果你的包需要执行周期性的工作（例如每天早上把每日名言用邮件发送给订阅者），请把这项工作写成一个[队列任务](/go/docs/queues#creating-jobs)，并用 `app.Schedule` 调度它，它接收的函数与应用的[调度](/go/docs/scheduling#scheduling-from-packages)所接收的是同一种。同时还要用 `app.Jobs` 注册一个该任务类型的值，这样应用的 worker 才知道如何运行它。如果漏掉了这个类型，分发该任务时会返回错误：

```go
// SendDailyQuote 把每日名言用邮件发送给订阅者。
type SendDailyQuote struct{}

func (SendDailyQuote) Handle(ctx context.Context) error {
	quote := From(ctx).Random()

	// 用邮件发送这条名言...
	_ = quote

	return nil
}

func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Services(q)
	app.Jobs(SendDailyQuote{})
	app.Schedule(func(ctx context.Context, s *schedule.Schedule) {
		s.Job(SendDailyQuote{}).DailyAt("08:00")
	})

	return nil
}
```

只要应用运行它的调度器，包的调度任务就会自动运行，并且 Laravel 会先定义它们，再定义应用自己的调度任务。

<a name="feature-flags"></a>
## 功能开关

要逐步发布包的某项改动，比如一个新的名言选取器，请为它定义一个[功能开关](/go/docs/feature-flags)，并用 `app.Features` 注册：

```go
var NewPicker = feature.Define(
	"inspire.new_picker",
	func(ctx context.Context, _ feature.Global) (bool, error) {
		return false, nil
	},
)

func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Features(NewPicker)

	return nil
}
```

你的处理器用 `feature.Active(r, NewPicker)` 检查这个开关，与应用的处理器做法相同。请让每个开关的名称以你的包名开头，因为两个同名的开关会阻止应用启动。

<a name="errors"></a>
## 错误

包的有些错误是用户的问题而不是 bug，比如客户的银行拒绝了银行卡，这类错误应该以 `402` 而不是 `500` 的形式返回给浏览器。请给错误类型加一个 `StatusCode` 方法，这样应用就不必自己逐个映射这些错误：

```go
// CardDeclined 表示客户的银行拒绝了这笔支付。
type CardDeclined struct{}

func (CardDeclined) Error() string { return "The card was declined." }

func (CardDeclined) StatusCode() int { return http.StatusPaymentRequired }
```

要进行额外的错误处理，请在 `Register` 中把一个 `web.Errors` 传给 `app.Errors`。它的字段与应用的 [`Errors` 选项](/go/docs/errors#customizing-the-error-handler)相同。例如，计费包可以不再报告预期之内的拒付，不让银行卡号进入[旧输入](/go/docs/validation#errors-and-old-input)，并用说明原因的 JSON 响应银行卡被拒的 API 客户端：

```go
func (b *Billing) Register(app *laravel.Registrar) error {
	app.Errors(web.Errors{
		Ignore:    func(err error) bool { return errors.Is(err, CardDeclined{}) },
		DontFlash: []string{"card.number", "card.cvc"},
		Render: func(r *web.Request, err error) *web.Response {
			if !errors.Is(err, CardDeclined{}) || !r.ExpectsJSON() {
				return nil
			}

			body := map[string]string{
				"error":   "card_declined",
				"message": err.Error(),
			}

			return web.JSON(body).WithStatus(http.StatusPaymentRequired)
		},
	})

	return nil
}
```

应用会在所有包的 `Errors` 选项之后应用自己的 `Errors` 选项，因此对于同一个错误，应用的 `Render` 会先运行，并优先于包的 `Render`。当应用的 `Render` 返回 `nil` 时，Laravel 会依次尝试每个包的 `Render`。

<a name="logging"></a>
## 日志

包可以通过 `app.LogHandler` 把应用的日志发送到它自己的某个地方，比如错误追踪服务。它接收一个函数，该函数会收到应用的 `slog` handler，并返回一个最先看到每条记录的处理器。请把每条记录也传递给应用的处理器，这样应用的日志通道仍然能收到它。`slog.NewMultiHandler` 会把每条记录同时发送给两者：

```go
func (t *Tracker) Register(app *laravel.Registrar) error {
	if t.key == "" {
		return nil
	}

	app.LogHandler(func(next slog.Handler) slog.Handler {
		return slog.NewMultiHandler(next, t.Handler(slog.LevelError))
	})

	return nil
}
```

这里的 `t.Handler` 代表包自己的 `slog.Handler`，它会把达到或高于给定级别的记录发送给追踪服务。你的处理器收到每条记录时，还会一并收到记录日志时所用的上下文，因此 `web.RequestID(ctx)` 会返回记录这条日志的请求的 ID。要了解 Laravel 会记录哪些日志（包括每个请求的一行日志），请查阅[日志指南](/go/docs/logging)。

<a name="checks-at-startup"></a>
## 启动时检查

从 `Register` 返回错误会阻止应用启动，从而在部署时而不是在第一个请求到来时就发现配置错误。例如，带有换行符的名言无法放在响应头中发送，因此当响应头功能开启时，名言包会在 `Register` 的末尾检查每一条名言：

```go
if !cfg.Header {
	return nil
}

i := slices.IndexFunc(q.all, func(quote string) bool {
	return strings.ContainsFunc(quote, unicode.IsControl)
})
if i >= 0 {
	return fmt.Errorf(
		"the quote %q can't be sent in a header: turn off INSPIRE_HEADER, or remove the quote",
		q.all[i],
	)
}

return nil
```

启动错误中会指明你的包的类型，因此开发者可以立刻找出出问题的包。

Laravel 可能会在同一个值上多次调用 `Register`，例如测试在构建应用之前先查找应用的迁移时。请像 `q.all = slices.Concat(...)` 那样，在 `Register` 中对包的设置和列表进行赋值，而不是在上一次调用留下的内容之后追加，以保证每次调用都以完全相同的方式完成包的设置。

<a name="testing-packages"></a>
## 测试包

把包的测试放在与代码同目录的 `_test.go` 文件中（例如 `inspire_test.go`），并使用 `inspire_test` 包。由于 Go 会单独编译 `_test` 包，你的测试会像应用那样，通过包导出的 API 来使用你的包。

与应用不同，包没有 `bootstrap/app.go` 或 `tests/tests.go`。请提取一个辅助函数，比如 `newApp`，它把安装了你的包的 `laravel.Options` 传给 `laraveltest.New`，并接收可变数量的 `laraveltest.Option` 值，以便单个测试可以覆盖设置：

```go
package inspire_test

import (
	"testing"

	laravel "go.laravel.com"
	"go.laravel.com/laraveltest"

	"github.com/example/inspire"
)

func newApp(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	t.Helper()

	return laraveltest.New(t, laravel.Options{
		Packages: []laravel.Package{inspire.New()},
	}, with...)
}

func TestTheRouteAnswersWithAQuote(t *testing.T) {
	client := newApp(t)

	client.Get("/inspire").AssertOK().AssertHeaderPresent("X-Inspiration")
	client.Get("/vendor/inspire/inspire.css").AssertOK()
}
```

要提取的是辅助函数，而不是一个共享的应用实例。每次调用 `newApp` 都会构建一个全新的应用，拥有自己的 Session、缓存、fake、时钟和配置，因此测试之间不会相互影响，并且可以用 `t.Parallel()` 并行运行。调用 `t.Helper()` 会让 Go 把初始化失败报告在调用方测试的那一行，而不是 `newApp` 内部。

当测试套件扩展到多个文件时，请把 `newApp` 移到 `package inspire_test` 中类似 `helpers_test.go` 的文件里，这样包中的每个 `*_test.go` 文件都可以调用它。如果你的模块有多个 Go 包，并且它们都需要同一个测试应用，请把这个辅助函数放在 `internal/testapp` 包中。

当包中的每个测试都需要共同的初始化时，比如数据库驱动和用于包迁移的 [`laraveltest.RefreshDatabase`](/go/docs/testing#refreshing-the-database)、默认的环境变量，或者一个用于验证包中间件的宿主路由，请把这些初始化添加到 `newApp` 内部。把共享的 `laraveltest.Option` 值放在 `with...` 之前，这样单个测试传入的选项就会覆盖默认值：

```go
// helpers_test.go
package inspire_test

import (
	"testing"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/db"
	"go.laravel.com/db/sqlite"
	"go.laravel.com/laraveltest"
	"go.laravel.com/routing"
	"go.laravel.com/web"

	"github.com/example/inspire"
)

func newApp(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	t.Helper()

	with = append([]laraveltest.Option{
		laraveltest.Env(map[string]string{"DATABASE_URL": "sqlite::memory:"}),
		laraveltest.RefreshDatabase,
	}, with...)

	return laraveltest.New(t, laravel.Options{
		Drivers:  []db.Driver{sqlite.Driver},
		Packages: []laravel.Package{inspire.New()},
		Routes: laravel.Routes{
			Web: func(route *routing.Router, _ *config.Config) {
				route.Get("/host", func(r *web.Request) *web.Response {
					return web.Text("ok")
				})
			},
		},
	}, with...)
}
```

当包的仓库中没有 `.env` 文件时，包的设置会保持它们的回退值。当某个测试需要修改一项设置时，请把 `laraveltest.Env` 传给 `newApp`：

```go
func TestTurningOffTheHeaderSkipsTheMiddleware(t *testing.T) {
	client := newApp(t, laraveltest.Env(map[string]string{"INSPIRE_HEADER": "off"}))

	client.Get("/inspire").AssertOK().AssertHeaderMissing("X-Inspiration")
}
```

如果某个测试需要直接调整 `laravel.Options`，例如检查使用方应用能否移除你的包的中间件，请把一个 `laraveltest.OptionFunc` 传给 `newApp`：

```go
func TestAnApplicationCanRemoveTheMiddleware(t *testing.T) {
	client := newApp(t, laraveltest.OptionFunc(func(_ testing.TB, options *laravel.Options) {
		options.Middleware = func(m *laravel.Middleware, _ *config.Config) {
			m.Remove(inspire.AddInspiration{})
		}
	}))

	client.Get("/inspire").AssertOK().AssertHeaderMissing("X-Inspiration")
}
```

由于应用无法启动时 `laraveltest.New` 会使测试失败，要测试[启动时检查](#checks-at-startup)，请自己调用 `laravel.New`，并断言它返回了错误：

```go
func TestAQuoteWithALineBreakStopsTheApplication(t *testing.T) {
	_, err := laravel.New(laravel.Options{
		Config: laraveltest.Config(),
		Env:    config.NewEnv(nil),
		Packages: []laravel.Package{
			inspire.New(func(cfg *inspire.Config) {
				cfg.Quotes = append(cfg.Quotes, "Line one\nLine two")
			}),
		},
	})

	if err == nil || !strings.Contains(err.Error(), "can't be sent in a header") {
		t.Fatalf("got %v, want an error about the header", err)
	}
}
```

用 `go test ./...` 运行包的测试。要了解测试客户端提供的更多请求、断言和模拟功能，请查阅[测试指南](/go/docs/testing)。
