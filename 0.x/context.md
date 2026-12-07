# 上下文

- [简介](#introduction)
    - [各个上下文的来源](#where-each-context-comes-from)
- [向上下文添加内容](#adding-to-the-context)
    - [隐藏值](#hidden-values)
    - [添加你自己的值](#adding-values-of-your-own)
- [使用 Once 进行记忆化](#memoizing-with-once)
    - [带键的值](#keyed-values)
- [请求结束时](#when-a-request-ends)
- [在响应之后运行工作](#running-work-after-the-response)
- [后台工作](#background-work)

<a name="introduction"></a>
## 简介

应用处理的每个请求和控制台命令都运行在各自的上下文中，它是一个标准的 Go `context.Context`，其中保存着你的应用以及属于该请求或命令的值。在处理器中，请求 `r` 就是这个上下文。

在应用的深处，某个函数常常需要一个配置值、某个路由的 URL 或某个服务。与其把应用一路传给每个可能需要它的函数，不如让函数把 `ctx context.Context` 作为第一个参数。Laravel 的函数（包括 `config.From`、`urls.Route` 和 `services.From`）会从这个上下文中读取它们需要的内容。

例如，`models/user.go` 中 `User` 模型上的一个方法可以构建出用户的个人资料 URL，而无需把应用作为参数：

```go
package models

import (
	"context"

	"go.laravel.com/urls"
)

func (u *User) ProfileURL(ctx context.Context) (string, error) {
	return urls.Route(ctx, "users.show", "user", u.ID)
}
```

处理器调用 `user.ProfileURL(r)`，而在请求之外运行的代码则传入它收到的 `ctx`。由于 `r` 与 `r.Context()` 返回的是同一个上下文，你也可以把 `r` 传给任何其他接受上下文的 Go 库，比如 HTTP 客户端。

<a name="where-each-context-comes-from"></a>
### 各个上下文的来源

无论 Laravel 在哪里运行你的代码，它都会交给代码一个携带着应用的上下文。处理器和[中间件](/go/docs/middleware)收到的是请求 `r`。[队列任务（job）](/go/docs/queues)、[监听器](/go/docs/events)、[命令](/go/docs/console)和[调度任务](/go/docs/scheduling)各自收到一个自己的 `ctx`，你的[测试](/go/docs/testing#calling-your-code-directly)也一样，通过 `client.Context()` 获得。任务、命令或调度任务没有已登录的用户，所以请通过[模型字段](/go/docs/queues#models-in-jobs)把任务所代表的用户交给它。

请把你自己的函数的参数声明为 `context.Context`，而不是 `*web.Request`。接受 `*web.Request` 的函数只能在请求期间运行，而接受上下文的函数还可以在任务、命令或测试中运行。请求的其他一切都留在请求本身之上，例如它的输入、Session 和路由，所以请在处理器中读取你需要的值，再把它们作为参数传下去。

如果你传入了一个没有携带应用的上下文（比如 `context.Background()` 或 `t.Context()`），Laravel 的函数会 panic，并给出一条消息，指明是哪个函数以及应该改传哪个上下文：

```text
urls.Route needs the application's context, but ctx doesn't carry it: pass the request, the ctx that your job, listener, or command received, or client.Context() in a test, not context.Background() or t.Context()
```

对于持有应用但运行在上述所有场合之外的代码，比如你自己的 `main` 函数，`app.Context(ctx)` 会返回一个携带着应用的上下文。

<a name="adding-to-the-context"></a>
## 向上下文添加内容

阅读日志时，你常常想知道某一行来自哪个租户或用户。`log` 包可以把这类值添加到上下文中，此后你用该上下文记录的每一行日志都会带上它们，这样你就能找出某个租户的请求所记录的每一行。[中间件](/go/docs/middleware)是添加这些值的好地方：

```go
package tenants

import (
	"strings"

	"go.laravel.com/log"
	"go.laravel.com/web"
)

func Identify(r *web.Request, next web.Next) *web.Response {
	// acme.example.com 对应 acme 租户...
	tenant, _, _ := strings.Cut(r.Host, ".")

	return next(r.WithContext(log.With(r, "tenant", tenant)))
}
```

与 `context.WithValue` 一样，`log.With` 返回一个新的上下文，而不是修改你传入的那个，所以 `Identify` 中间件用 `r.WithContext` 把请求继续传下去。再次添加同一个键会替换它的值。请使用 `slog` 的某个上下文函数（例如 `slog.InfoContext`）来记录日志，这样该行日志就会带上这些日志值，以及 Laravel 替你添加的[请求 ID](/go/docs/logging#request-ids)：

```go
slog.InfoContext(ctx, "Order placed.", "order", order.ID)
```

在请求中稍后运行的任何代码都可以用 `log.Value` 把值读回来，它会告知上下文是否带有该键。你可以用 `log.Without` 移除某个键，它同样返回一个新的上下文：

```go
if tenant, ok := log.Value(ctx, "tenant"); ok {
	slog.InfoContext(ctx, "Tenant found.", "slug", tenant.String())
}
```

[队列任务](/go/docs/queues)启动时会带有分发它的那个上下文的日志值，因此任务的日志行会带有与请求相同的租户。当请求上报服务器错误时，报告中也会带有这些日志值，你的[上报钩子](/go/docs/errors#reporting-errors)可以用 `log.Attrs(r)` 读取它们，例如用来在错误追踪系统中为该错误打标签。要了解日志值在日志文件中的样子，请查阅日志指南中关于[添加上下文](/go/docs/logging#adding-context)的章节。

<a name="hidden-values"></a>
### 隐藏值

有时队列任务需要一个不应出现在日志中的值，比如正在以其他用户身份操作的管理员的 ID。用 `log.WithHidden` 添加它，这样该上下文分发的任务会带上它，而它的日志行不会显示它。用 `log.Hidden` 把值读回来，它会以你指定的类型返回该值；用 `log.WithoutHidden` 则可以移除它：

```go
ctx = log.WithHidden(ctx, "impersonator", admin.ID)

impersonator, ok := log.Hidden[int64](ctx, "impersonator")
```

任务是以 JSON 的形式接收隐藏值的，所以请指定一个该值的 JSON 能够解码成的类型（例如，ID 使用 `int64`）。

<a name="adding-values-of-your-own"></a>
### 添加你自己的值

对于只有同一请求中的代码才需要的值，例如子域名所指明的团队，请改用 `context.WithValue` 把它添加到上下文中。请让上下文的键只对一个包私有，并为该包提供一个读取这个值的函数，这样其他包就无法覆盖这个值或把它读成错误的类型。例如，下面这个 `teams` 包在它的 `Resolve` 中间件中加载团队，并通过 `FromContext` 返回它：

```go
package teams

import (
	"context"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

type contextKey struct{}

func Resolve(r *web.Request, next web.Next) *web.Response {
	team, err := model.Query[models.Team]().
		WhereEq("slug", r.PathValue("team")).
		First(r)
	if err != nil {
		return web.Fail(err)
	}

	ctx := context.WithValue(r.Context(), contextKey{}, team)

	return next(r.WithContext(ctx))
}

func FromContext(ctx context.Context) (models.Team, bool) {
	team, ok := ctx.Value(contextKey{}).(models.Team)

	return team, ok
}
```

位于 `Resolve` 中间件之后的处理器可以调用 `teams.FromContext(r)`，处理器把上下文传给的任何函数也可以这样做。请只把描述整个请求的值（比如团队）放进上下文。当只有一个函数需要某个值时，请把这个值作为参数传入，因为函数的签名无法体现出函数从上下文中读取了什么。

<a name="memoizing-with-once"></a>
## 使用 Once 进行记忆化

有时请求的多个部分需要同一个值，比如处理器和某个共享的 Inertia prop 都要显示的用户数量。与其查询两次，不如用 `laravel.Once` 把加载这个值的函数包装起来。该函数在每个请求中只运行一次，同一请求中后续的调用会得到第一次调用的结果。请把包装后的函数声明为包变量（例如放在 `models/user.go` 中，紧挨着你的 `User` 模型）：

```go
package models

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/model"
)

var UserCount = laravel.Once(func(ctx context.Context) (int, error) {
	return model.Query[User]().Count(ctx)
})
```

处理器调用 `models.UserCount(r)`。即使多个 goroutine 同时请求，这个函数也只运行一次。结果只在当前请求中被记住，所以下一个请求会再次运行该函数，而每次任务尝试、每条命令以及调度任务的每次运行都会各自记住自己的结果。`Once` 会像记住其他结果一样记住错误，所以失败的查询在下一个请求之前不会再次运行。发生 panic 的调用，或者因上下文结束而失败的调用，不会被记住。

每个调用方得到的都是同一个结果，所以当函数返回指针、切片或 map 时，所有调用方共享它所指向的内容。不要在某个调用方中修改这个值，或者在修改之前先复制一份。

<a name="keyed-values"></a>
### 带键的值

当函数接受一个参数时（比如用户的 ID），请使用 `laravel.OnceFor`，它会为每个参数分别记住一个结果。在一个请求中调用两次 `models.FindUser(r, 1)` 只会查询一次数据库，而 `models.FindUser(r, 2)` 会运行它自己的查询并记住它自己的结果：

```go
var FindUser = laravel.OnceFor(func(ctx context.Context, id int64) (User, error) {
	return model.Find[User](ctx, id)
})
```

参数必须是 Go 能用 `==` 比较的值，比如 `int64` 类型的 ID 或 `string`。例如，应当传入 `user.ID` 而不是整个 `User`。

<a name="when-a-request-ends"></a>
## 请求结束时

请求的上下文还携带着另一样东西：是否还有人需要这个请求的工作成果。当访问者离开时（例如关闭了页面）、当路由的[超时](/go/docs/routing#timeouts)到期时、当服务器正在[关闭](/go/docs/lifecycle#shutting-down)而请求到截止时间仍在运行时，以及 Laravel 发送完响应之后，Laravel 都会取消这个上下文。对于超时或关闭的情况，Laravel 会以 `503` 响应访问者。

Go 无法从外部停止一个正在运行的函数，所以取消上下文并不会终止你的处理器。它终止的是那些监视着上下文的工作。收到了 `r` 的查询会在片刻之内返回错误，你的处理器因该错误而失败，而 Laravel 在响应时不会上报它，因为处理器并没有做错什么。因此，只要处理器把 `r` 传给每一次查询和 HTTP 调用，就不需要其他代码来处理超时和关闭。

只做计算、不等待任何查询或调用的循环永远察觉不到取消。如果这个循环运行时间很长，请在每一轮中自行检查上下文：

```go
for _, row := range rows {
	if err := r.Err(); err != nil {
		return web.Fail(err)
	}

	total += score(row)
}
```

<a name="running-work-after-the-response"></a>
## 在响应之后运行工作

有些清理工作不应该让访问者等待，例如删除某次下载所发送的临时文件。用 `r.OnFinish` 注册这项清理工作，Laravel 会在响应发送完毕后运行它，无论请求成功还是失败：

```go
package reports

import (
	"os"

	"go.laravel.com/web"
)

func Download(r *web.Request) *web.Response {
	path, err := build(r, r.PathValue("report"))
	if err != nil {
		return web.Fail(err)
	}

	r.OnFinish(func() { os.Remove(path) })

	return web.Download(path, "report.pdf")
}
```

这里的 `build` 代表一个你自己的函数，它负责写出报告并返回其路径。当你的 `OnFinish` 函数运行时，请求的上下文已经结束，并且在它们返回之前连接会一直被占用，所以请只把 `OnFinish` 用于像这样的快速清理，而把任何较慢的操作作为[后台工作](#background-work)来运行。

<a name="background-work"></a>
## 后台工作

用 `go` 启动的 goroutine 只会得到你传给它的上下文。如果你传入 `r`，那么响应一发送出去，这个 goroutine 的查询就会失败，因为那时请求的上下文已经结束；而且 goroutine 中的 panic 会终止你的整个应用。要运行不需要拖住响应的工作，比如通知某个 webhook 订单已发货，请改用 `r.Background` 启动它，处理器无需等待它就会返回：

```go
package orders

import (
	"context"

	"go.laravel.com/web"

	"app/store"
	"app/webhooks"
)

func Ship(r *web.Request) *web.Response {
	order, err := store.ShipOrder(r, r.PathValue("order"))
	if err != nil {
		return web.Fail(err)
	}

	r.Background(func(ctx context.Context) error {
		return webhooks.OrderShipped(ctx, order.ID)
	})

	return web.Back()
}
```

这里的 `app/store` 和 `app/webhooks` 代表你自己的代码。这项工作的 `ctx` 携带着应用和你已经[添加](#adding-to-the-context)的值，并且共享请求的 `Once` 结果，但它不会在响应发送时结束，所以请把这个 `ctx` 而不是 `r` 传给这项工作。如果你在[事务](/go/docs/database#transactions)中启动这项工作，它会在事务提交之后才开始，而回滚则会丢弃它。请在启动工作之前先从请求中读取它所需要的内容，就像这里的处理器先加载了 `order` 一样，因为处理器一返回，Laravel 就会关闭请求体并删除请求上传的文件。

当这项工作返回错误或发生 panic 时，Laravel 会[上报](/go/docs/errors#reporting-errors)它，就像上报处理器的错误一样。当服务器[关闭](/go/docs/lifecycle#shutting-down)时，它会等待后台工作完成，最长等待 `SERVER_SHUTDOWN_TIMEOUT`。在你的测试中，请求只有在它所启动的后台工作完成之后才会返回，因此你的断言能够看到这项工作所做的事情。

拥有 `ctx` 而不是请求的代码（[命令](/go/docs/console#background-work)、任务或调度任务）使用 `laravel.Background` 启动后台工作。命令会在进程退出之前等待它所启动的后台工作完成：

```go
laravel.Background(ctx, func(ctx context.Context) error {
	return webhooks.PostPublished(ctx, post.ID)
})
```

如果你稍后在同一个处理器中需要这项工作的结果，或者想同时运行多个操作，请查阅[并发与任务指南](/go/docs/tasks)。

> [!WARNING]
> 后台工作不是[队列](/go/docs/queues)。没有任何机制会重试它，而且一次崩溃或一次耗时超过关闭超时的部署都会让它丢失。对于必须完成的工作，例如扣款或发送收据，请改为分发一个队列任务。
