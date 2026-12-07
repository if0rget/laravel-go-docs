# 服务

- [简介](#introduction)
- [构建你的服务](#building-your-services)
    - [依赖其他服务](#depending-on-other-services)
    - [接口与具体类型](#interfaces-and-concrete-types)
    - [可复用的 HTTP 客户端](#reusable-http-clients)
- [使用服务](#using-services)
    - [在处理器和中间件中](#in-handlers-and-middleware)
    - [在任务、命令和领域包中](#in-jobs-commands-and-domain-packages)
- [随着应用增长组织服务](#organizing-services-as-your-application-grows)
    - [哪些东西应该放在 `Services` 上](#what-belongs-on-services)
    - [避免循环导入](#avoiding-import-cycles)
- [共享状态与并发](#shared-state-and-concurrency)
- [使用服务进行测试](#testing-with-services)

<a name="introduction"></a>
## 简介

大多数应用都依赖一些在启动时构建一次、然后在众多处理器和任务（job）之间共享的依赖，例如支付服务商的客户端、搜索客户端或地理编码器。每次请求都构建一个客户端会浪费连接并重复查找环境变量，而把每个依赖沿着路由文件、任务结构体和辅助函数一层层传下去，又会让每个函数签名变得杂乱。

应用可以用 `services/services.go` 中的 `services` 包来解决这个问题。它定义了一个保存应用共享依赖的 `Services` 结构体、一个在启动时根据环境一次性构造这些依赖的 `New` 函数，以及一个可以从任意请求或[上下文](/go/docs/context)中把它们读取出来的 `From` 函数：

```go
// services/services.go
package services

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/config"
)

type Services struct{}

func New(env *config.Env, app *laravel.App) Services {
	return Services{}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

在 `bootstrap/app.go` 中，`Services: laravel.BuildServices(services.New)` 把你的构造函数注册到应用上。Laravel 会在构建完它自己的子系统（例如数据库、缓存、队列和链路追踪）之后调用一次 `services.New`，并把得到的 `*Services` 附加到应用上。由于你的服务存在于应用之上，而不是包级别的全局变量中，每个测试都会构建自己独立的 `Services`，并且可以替换其中的字段而不影响其他并行运行的测试。

Laravel 内置的子系统（数据库、缓存、mailer、存储磁盘和队列）已经通过它们各自的包附加到了上下文上，例如 `db.Table` 和 `mail.To`。你只需要把应用自己的客户端、SDK 和自定义设置添加到 `services.Services` 中。

<a name="building-your-services"></a>
## 构建你的服务

当你的应用需要与 Stripe 这样的外部服务通信时，请把客户端写在它自己的包中（例如 `billing`），并在 `services/services.go` 中装配它的一个实例。例如，下面这个 `billing` 包把你的支付服务商封装在了一个 `Client` 类型之后：

```go
// billing/client.go
package billing

import (
	"context"
	"errors"
	"net/url"
	"strconv"

	"go.laravel.com/httpclient"
)

type Client struct {
	key      string
	currency string
}

func NewClient(key, currency string) *Client {
	return &Client{key: key, currency: currency}
}

func (c *Client) Charge(ctx context.Context, cents int64) error {
	if c.key == "" {
		return errors.New("billing: STRIPE_KEY is not set")
	}

	_, err := httpclient.Token(c.key).
		Form(url.Values{
			"amount":   {strconv.FormatInt(cents, 10)},
			"currency": {c.currency},
		}).
		EnsureSuccessful().
		Post(ctx, "https://api.stripe.com/v1/payment_intents")

	return err
}
```

接下来，在 `Services` 上添加一个 `Billing` 字段，并在 `services.New` 中构造这个客户端。Laravel 传入的是它用来读取自身设置的同一个 `*config.Env`，因此你的变量在本地来自 `.env`，在生产环境中则来自进程的环境：

```go
// services/services.go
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

如果某个环境变量的值无效，例如 `env.Int` 期望一个数字却得到了文本，Laravel 会在启动时停止并列出该问题。要进一步了解如何从 `env` 读取带类型的变量，请查阅配置指南中关于[你自己的设置](/go/docs/configuration#your-own-settings)的章节。

> [!NOTE]
> 请在 `services.New` 中为 `STRIPE_KEY` 这样的机密信息提供一个空的备用值，并在客户端真正被调用而又没有密钥时返回错误。Laravel 会为每条控制台命令构建你的服务，所以如果在 `services.New` 期间失败，像 `laravel key:generate` 这样的命令就无法在一个刚克隆下来、还没有 `.env` 文件的项目中运行。

<a name="depending-on-other-services"></a>
### 依赖其他服务

当一个服务需要另一个服务时，请在 `services.New` 中先构造被依赖的那个，再把它传入第二个服务的构造函数。例如，如果你的 `billing.Client` 在扣款之前需要一个 `tax.Calculator` 来计算销售税，就先构建 `taxCalculator`，再把它交给 `billing.NewClient`：

```go
// services/services.go
func New(env *config.Env, app *laravel.App) Services {
	taxCalculator := tax.NewCalculator(env.String("TAX_API_KEY", ""))

	billingClient := billing.NewClient(
		env.String("STRIPE_KEY", ""),
		env.String("BILLING_CURRENCY", "usd"),
		taxCalculator,
	)

	return Services{
		Tax:     taxCalculator,
		Billing: billingClient,
	}
}
```

显式地传递依赖能让依赖关系图集中在一处清晰可见，并让 Go 编译器在应用运行之前就捕获到缺失的参数。

<a name="interfaces-and-concrete-types"></a>
### 接口与具体类型

一开始请在 `Services` 上使用具体的指针类型，例如 `*billing.Client`。当你有不止一种实现，或者想在测试中放入一个轻量级的内存 fake 实现而不必启动 HTTP 测试服务器时，再改用接口类型的字段。

例如，一个 `geo` 包可以在 Mapbox 实现的旁边定义一个小巧的 `Geocoder` 接口：

```go
// geo/geocoder.go
package geo

import "context"

type Coordinates struct {
	Latitude  float64
	Longitude float64
}

type Geocoder interface {
	Locate(ctx context.Context, address string) (Coordinates, error)
}
```

在 `services/services.go` 中，把字段的类型声明为 `geo.Geocoder` 接口，同时在 `New` 中装配生产环境的实现：

```go
// services/services.go
type Services struct {
	Billing  *billing.Client
	Geocoder geo.Geocoder
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Billing: billing.NewClient(
			env.String("STRIPE_KEY", ""),
			env.String("BILLING_CURRENCY", "usd"),
		),
		Geocoder: geo.NewMapbox(env.String("MAPBOX_TOKEN", "")),
	}
}
```

<a name="reusable-http-clients"></a>
### 可复用的 HTTP 客户端

当某个集成只需要一个配置好的基础 URL、bearer 令牌和超时时间时，你不需要为它编写专门的封装包。直接在 `Services` 上保存一个可复用的 `*httpclient.Client` 模板即可：

```go
// services/services.go
type Services struct {
	GitHub *httpclient.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		GitHub: httpclient.BaseURL("https://api.github.com").
			Token(env.String("GITHUB_TOKEN", "")).
			AcceptJSON().
			EnsureSuccessful(),
	}
}
```

从 `httpclient.BaseURL` 开始构建模板，会让请求经由你传给 `Get` 或 `Post` 的上下文中的应用发出，因此在测试中 `httpclienttest` 仍然能够拦截它们。要了解更多信息，请查阅 HTTP 客户端指南中关于[基础 URL 与可复用客户端](/go/docs/http-client#base-urls-and-reusable-clients)的章节。

<a name="using-services"></a>
## 使用服务

<a name="in-handlers-and-middleware"></a>
### 在处理器和中间件中

在任意处理器或[中间件](/go/docs/middleware)中，把请求 `r` 传给 `services.From` 即可读取应用的服务：

```go
// handlers/invoices/invoices.go
package invoices

import (
	"go.laravel.com/web"

	"app/services"
)

func Store(r *web.Request) *web.Response {
	if err := services.From(r).Billing.Charge(r, 2000); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

<a name="in-jobs-commands-and-domain-packages"></a>
### 在任务、命令和领域包中

在处理器之外，函数接收的是 `ctx context.Context` 而不是 `*web.Request`。把这个 `ctx` 传给 `services.From(ctx)`，这样代码无论是在队列任务、事件监听器、控制台命令、调度任务还是处理器中都能工作。例如，下面这个队列任务使用同一个 `Billing` 客户端为一张发票扣款：

```go
// jobs/charge_invoice.go
package jobs

import (
	"context"

	"app/services"
)

type ChargeInvoice struct {
	AmountCents int64
}

func (j ChargeInvoice) Handle(ctx context.Context) error {
	return services.From(ctx).Billing.Charge(ctx, j.AmountCents)
}
```

已安装的 Laravel 包会单独注册它们自己的服务，并暴露它们自己的 `From` 辅助函数，例如 `inspire.From(r)`。要进一步了解如何编写带有自身服务的包，请查阅包开发指南中关于[服务](/go/docs/packages#services)的章节。

<a name="organizing-services-as-your-application-grows"></a>
## 随着应用增长组织服务

在小型应用中，把一个很小的设置结构体或一个简短的辅助文件放在 `services` 目录里完全没有问题。随着应用的增长，请让 `services` 包保持精简，使 `services/services.go` 专注于 `Services` 结构体、`New` 和 `From`，并把每个真正的集成或领域模块放在它自己的根级包中：

```text
bootstrap/
    app.go              # 注册 Services: laravel.BuildServices(services.New)
services/
    services.go         # 存放 Services、New 和 From
billing/
    client.go           # Stripe 客户端及类型
    middleware.go       # billing.Subscribed 中间件
search/
    client.go           # 搜索索引客户端
geo/
    geocoder.go         # Geocoder 接口
    mapbox.go           # Mapbox 实现
orders/
    place.go            # 领域函数，例如 orders.Place(ctx, ...)
handlers/
    orders/             # 调用 orders.Place(r, ...) 的 HTTP 处理器
jobs/
    charge_invoice.go   # 调用 services.From(ctx) 或 orders 的队列任务
```

`services/` 中的每个文件都属于同一个 Go 包（`package services`）。把十个集成放在同一个目录里，会迫使你为每个类型和辅助函数加上前缀（`StripeClient`、`StripeError`、`SearchClient`、`SearchError`），以免它们的名称冲突。把每个集成放在自己的包中，名称就能保持简洁（`billing.Client`、`search.Client`、`geo.Geocoder`），并且每个包可以把相关的代码放在一起，比如把 `billing.Subscribed` 中间件放在 `billing.Client` 旁边。

<a name="what-belongs-on-services"></a>
### 哪些东西应该放在 `Services` 上

当某个值需要启动时的配置、外部 SDK 或连接池、可复用的 `httpclient.Client`，或者需要共享的进程内状态（例如带缓冲的指标写入器）时，就在 `services.Services` 上添加一个字段。

无状态的领域逻辑不需要结构体，也不需要 `Services` 上的字段。与其创建一个没有字段的 `OrderService` 结构体并在 `services.New` 中注册它，不如在 `orders` 这样的领域包中编写普通函数，让它们接受 `ctx context.Context` 作为第一个参数。这些函数可以直接查询数据库、分发事件以及调用 `services.From(ctx)`：

```go
// orders/place.go
package orders

import (
	"context"

	"go.laravel.com/model"

	"app/models"
	"app/services"
)

func Place(ctx context.Context, userID int64, totalCents int64) (models.Order, error) {
	if err := services.From(ctx).Billing.Charge(ctx, totalCents); err != nil {
		return models.Order{}, err
	}

	order := models.Order{
		UserID:     userID,
		TotalCents: totalCents,
	}
	if err := model.Create(ctx, &order); err != nil {
		return models.Order{}, err
	}

	return order, nil
}
```

作用域仅限于单次请求的值，例如已登录的用户或当前租户，同样不应该放在 `Services` 上。请用 `r.User`（或从 `ctx` 用 `auth.User`）读取用户，或者按照[添加你自己的值](/go/docs/context#adding-values-of-your-own)中的说明，把请求范围内的值附加到请求的上下文上。

<a name="avoiding-import-cycles"></a>
### 避免循环导入

Go 禁止包之间的循环导入，所以应用的各个包遵循单向的依赖流：

```text
bootstrap -> handlers, jobs, commands -> orders -> services -> billing, search, geo
```

- `bootstrap` 导入你的路由、处理器、任务、命令和 `services`。
- `handlers`、`jobs`、`commands`、`listeners` 以及 `orders` 这样的领域包导入 `services`，以便调用 `services.From(ctx)`。
- `services` 导入 `billing`、`search` 和 `geo` 这样的集成包，以便 `services.New` 能够构造它们。

由于 `services` 导入了 `billing`，`billing` 包就不能再导入 `services`。如果 `billing` 需要另一个服务，请在 `billing.NewClient` 中把它作为参数接收，并从 `services.New` 中传入，如[依赖其他服务](#depending-on-other-services)所示。让集成包保持独立于 `services`，也使它们可以很方便地在单元测试中直接测试。

<a name="shared-state-and-concurrency"></a>
## 共享状态与并发

每个 HTTP 请求、队列任务、监听器和控制台命令都共享 `services.New` 构建出的同一个 `*services.Services` 实例。因此，你保存在 `Services` 上的每个服务都必须能够安全地被多个 goroutine 同时调用。

绝不要把与单次请求相关的值（例如已登录的用户或请求的语言区域）保存在服务结构体的字段中。请把请求特有的值作为方法参数传入，或者从 `ctx` 参数中读取。如果某个服务持有可变的内存状态，例如缓存 map 或指标缓冲区，请用 `sync.Mutex` 或原子值来保护该状态，并使用 `go test -race ./...` 运行测试套件，以便尽早发现数据竞争。

<a name="testing-with-services"></a>
## 使用服务进行测试

每个调用 `tests.New(t)` 的测试都会构建自己的应用，其中带有一个根据测试环境（`.env.testing` 或 `.env`，加上 `tests/tests.go` 中的覆盖项以及单个测试的 `laraveltest.Env`）全新创建的 `*services.Services` 实例。由于测试之间不共享服务，你有三种干净的方式可以在功能测试中控制外部依赖：

1. **提供测试环境变量。** 当某个测试需要 `services.New` 读取特定的设置时，把 `laraveltest.Env` 传给 `tests.New`，例如 `laraveltest.Env(map[string]string{"BILLING_CURRENCY": "eur"})`。
2. **替换 `services.From(client.Context())` 上的字段。** 在发送请求之前，把一个模拟实现或一个指向 `httptest.Server` 的客户端直接赋值到测试应用的 `Services` 结构体上，例如 `services.From(client.Context()).Geocoder = &fakeGeocoder{}`。测试结束时不需要恢复任何东西。
3. **用 `httpclienttest` 模拟 HTTP 请求。** 如果某个服务通过 Laravel 的 `httpclient` 包发送请求，可以用 `httpclienttest.New(t, client)` 模拟对外发出的 HTTP 调用，而完全不必替换该服务。

要查看在测试中替换服务和模拟 HTTP 响应的完整示例，请查阅测试指南中关于[替换依赖](/go/docs/testing#replacing-dependencies)的章节，以及 HTTP 客户端指南中关于[测试](/go/docs/http-client#testing)的章节。
