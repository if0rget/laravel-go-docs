# 限流

- [简介](#introduction)
    - [缓存配置](#cache-configuration)
- [为路由限流](#throttling-routes)
    - [请求如何计数](#how-requests-are-counted)
    - [多重限制](#several-limits)
    - [所有客户端共用一个限制](#one-limit-for-every-client)
    - [为每个请求选择限制](#choosing-a-limit-for-each-request)
    - [响应](#responses)
- [为你自己的代码限流](#limiting-your-own-code)
    - [只统计部分尝试](#counting-only-some-attempts)
    - [在请求之外](#outside-a-request)
- [测试](#testing)

<a name="introduction"></a>
## 简介

限流让你可以限制某个操作在给定时间窗口内发生的次数。例如，你可以允许每个用户每分钟发送 60 条消息。一旦用户超出该限制，Laravel 就会以 `429 Too Many Requests` 响应拒绝其后续请求。

限流还有助于保护你的应用免受暴力破解登录的攻击，防止高流量的 API 客户端拖慢其他用户的访问，并让后台任务（job）不超出其所调用的第三方 API 的配额。

<a name="cache-configuration"></a>
### 缓存配置

Laravel 在应用的默认[缓存存储](/go/docs/cache)中记录限流的尝试次数。`memory`、`database` 和 `redis` 存储都支持限流。由于 `memory` 存储只存在于单个进程内，并且会在进程重启时重置，所以只应在本地开发和测试中使用它。在生产环境中，请使用 `database` 或 `redis` 存储，这样限流计数在部署后依然保留，并且由所有应用服务器共享。`discard` 存储完全不保留计数，因此使用 `discard` 存储时，Laravel 不会限制任何请求。

<a name="throttling-routes"></a>
## 为路由限流

要限制客户端调用某个路由的频率，请在路由文件中为其附加 `middleware` 包提供的限流中间件。例如，下面这个路由允许每个客户端每分钟最多发送 60 条消息：

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/middleware"
	"go.laravel.com/routing"

	"app/handlers/messages"
)

func API(route *routing.Router, cfg *config.Config) {
	route.Post("/messages", messages.Store).
		Middleware(middleware.ThrottlePerMinute(60))
}
```

除了 `middleware.ThrottlePerMinute`，你还可以使用 `middleware.ThrottlePerSecond`、`middleware.ThrottlePerHour`、`middleware.ThrottlePerDay`，或者使用 `middleware.ThrottlePer` 指定自定义的时间跨度（`middleware.ThrottlePer(100, 5*time.Minute)`）。它们都返回一个 `middleware.Throttle` 值，你可以通过链式方法进一步调整它。

限制并不会在窗口结束时一次性全部重置。Laravel 使用的是[令牌桶](https://en.wikipedia.org/wiki/Token_bucket)算法：客户端可以在一次突发中用完全部额度，之后随着时间推移逐步恢复尝试次数。在每分钟 60 个请求的限制下，如果客户端在几秒内发送了 60 个请求，那么大约一秒后它可以再发出下一个请求，此后每秒可以再多发一个。

由于 `Throttle` 就是普通的[中间件](/go/docs/middleware)，你也可以把它附加到路由组和中间件组上。要为 API 中的每个路由限流，请在 `bootstrap/app.go` 中把限流中间件追加到 `api` 中间件组：

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.API.Append(middleware.ThrottlePerMinute(60))
},
```

限制相同的路由会共享每个客户端的计数。例如，一个客户端向上面的 `/messages` 发送了 60 个请求后，它在其他所有同样限制为每分钟 60 次的路由上的额度也一并用完了。要让某个路由拥有独立的计数，请链式调用 `WithBucket` 并传入一个桶名称：

```go
route.Post("/uploads", uploads.Store).
	Middleware(middleware.ThrottlePerMinute(60).WithBucket("uploads"))
```

如果一个路由位于多个路由组内，而每个组都有各自的限流中间件，那么每个限流中间件都会对该请求计数。要让某个路由不受组的限流中间件约束（比如供监控服务轮询的健康检查），请在该路由上调用 [`Without`](/go/docs/middleware#excluding-middleware)：

```go
route.Get("/status", status.Show).Without(middleware.Throttle{})
```

<a name="how-requests-are-counted"></a>
### 请求如何计数

限流中间件为每个客户端分别计数。对于已登录的用户，Laravel 按用户 ID 计数，因此该用户在不同设备和 IP 地址上的所有请求共用一个限制。对于访客，Laravel 按 IP 地址计数，该地址由你的[受信任代理](/go/docs/middleware#trusting-proxies)报告。

Laravel 从 Session 中查找已登录的用户，或者通过[请求守卫](/go/docs/authentication#stateless-authentication)查找，例如读取 API 令牌的 `apitokens.User` 守卫。由于请求守卫是在 `auth.Via` 内部让用户登录的，所以要把限流中间件放在 `auth.Via` 之后，这样限流中间件才能识别出用户，而不是退回到使用其 IP 地址：

```go
import "go.laravel.com/auth"

route.Middleware(auth.Via(apitokens.User), middleware.ThrottlePerMinute(60)).
	Get("/me", users.Me)
```

<a name="several-limits"></a>
### 多重限制

有时单个窗口并不够用。例如，一个导出路由可能允许每分钟突发 10 次导出，同时把总用量限制在每天 100 次。链式调用 `WithLimits` 并传入额外的 `rate.Limit` 值即可。只有当请求处于每一个限制之内时，它才会到达处理器：

```go
route.Prefix("/exports").
	Middleware(middleware.ThrottlePerMinute(10).WithLimits(rate.PerDay(100))).
	Group(func(route *routing.Router) {
		// ...
	})
```

<a name="one-limit-for-every-client"></a>
### 所有客户端共用一个限制

有些限制保护的是整个应用而不是单个用户，例如对全部流量每分钟的注册总数设置上限。链式调用 `Globally` 可以让所有客户端共用一个计数，同时用 `WithBucket` 给该限流中间件指定一个桶名称，以免它的计数与其他全局限流中间件冲突：

```go
route.Post("/signups", signups.Store).
	Middleware(middleware.ThrottlePerMinute(1000).WithBucket("signups").Globally())
```

<a name="choosing-a-limit-for-each-request"></a>
### 为每个请求选择限制

当合适的限制取决于调用方时（例如付费套餐拥有更高的 API 配额），可以编写一个[中间件](/go/docs/middleware#defining-middleware)，为每个请求构建一个 `Throttle` 并调用它的 `Handle` 方法。

例如，假设每个 `models.User` 都属于一个 `models.Team`，而团队的套餐设定了 `APIRequestsPerMinute`。下面这个中间件链式调用 `WithKey`，让已登录用户所在团队的所有成员共用一个计数，并给访客一个更低的、按 IP 地址计数的限制：

```go
package teams

import (
	"fmt"

	"go.laravel.com/auth"
	"go.laravel.com/middleware"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

// ThrottleAPI 把每个团队的 API 请求限制在其套餐的额度之内。
type ThrottleAPI struct{}

func (ThrottleAPI) Handle(r *web.Request, next web.Next) *web.Response {
	if !auth.Check(r) {
		return middleware.ThrottlePerMinute(10).Handle(r, next)
	}

	user := r.User[models.User]()

	team, err := model.Find[models.Team](r, user.TeamID)
	if err != nil {
		return web.Fail(err)
	}

	return middleware.ThrottlePerMinute(team.APIRequestsPerMinute).
		WithKey(fmt.Sprintf("team:%d", team.ID)).
		Handle(r, next)
}
```

`WithBucket` 命名的是被计数的功能或路由组，`WithKey` 则决定计数跟踪的是谁的请求，用来取代已登录用户或 IP 地址，而 `Globally` 让所有客户端共用一个计数。你可以组合使用 `WithBucket` 和 `WithKey`，为同一个键下的每个功能分别计数。当团队套餐的限制发生变化时，桶还能让团队的已用量延续下来，因为带有桶的限流中间件在命名其计数时不包含限制值。

然后在 `routes/web.go` 中把 `teams.ThrottleAPI` 附加到你的路由或路由组上：

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/projects"
	"app/teams"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Prefix("/api").
		Middleware(teams.ThrottleAPI{}).
		Group(func(route *routing.Router) {
			route.Get("/projects", projects.Index)
			route.Post("/projects", projects.Store)
		})
}
```

<a name="responses"></a>
### 响应

Laravel 会为受限流路由的每个响应添加两个响应头，分别给出该路由的限制和客户端剩余的尝试次数：

```text
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 42
```

超出限制的请求永远不会到达你的处理器。Laravel 会直接返回 `429 Too Many Requests` 响应，并附带 `Retry-After` 响应头，给出客户端在重试之前应当等待的秒数。

由于 `429` 响应来自一个 `*rate.TooManyAttemptsError` [错误](/go/docs/errors)，所以对于期望 JSON 的请求，Laravel 会渲染 JSON，否则渲染错误页面。要渲染你自己的响应，例如一个显示剩余等待时间的 Inertia 页面，请在 `bootstrap/app.go` 中 `Errors` 选项的 `Render` 函数里检查该错误。Laravel 仍然会把限流响应头添加到你的响应上：

```go
import (
	"errors"
	"math"

	"go.laravel.com/inertia"
	"go.laravel.com/rate"
	"go.laravel.com/web"
)

Errors: web.Errors{
	Render: func(r *web.Request, err error) *web.Response {
		tooMany, ok := errors.AsType[*rate.TooManyAttemptsError](err)
		if !ok || r.ExpectsJSON() {
			return nil
		}

		seconds := max(int(math.Ceil(tooMany.RetryAfter.Seconds())), 1)

		return inertia.Render("Errors/TooManyAttempts", inertia.Props{"seconds": seconds}).
			WithStatus(429)
	},
},
```

<a name="limiting-your-own-code"></a>
## 为你自己的代码限流

并非每个限流都适合加在整个路由上。你可能想在一个更宽泛的处理器内部限制用户每分钟只能发送 5 条消息，或者在后台任务中限制对第三方 API 的调用。对于这些情况，可以直接调用 `rate` 包中的函数。每个函数的第一个参数都是上下文（在处理器中就是请求），然后是一个键字符串，用来命名你要限制的对象，例如 `messages:` 后跟用户 ID。

`rate.Attempt` 记录一次尝试，并检查它是否在限制之内。尝试被允许时，它返回剩余的 `rate.Quota`；被限流时，它返回一个 `*rate.TooManyAttemptsError`。在处理器中，把该错误传给 `web.Fail`，被限流的调用就会得到与 `Throttle` 发送的相同的 `429` 响应。下面这个处理器所在的路由要求用户已登录，它允许每个用户每分钟发送 5 条消息：

```go
package messages

import (
	"fmt"

	"go.laravel.com/rate"
	"go.laravel.com/web"

	"app/models"
)

func Store(r *web.Request) *web.Response {
	user := r.User[models.User]()

	if _, err := rate.Attempt(r, fmt.Sprintf("messages:%d", user.ID), rate.PerMinute(5)); err != nil {
		return web.Fail(err)
	}

	// 发送消息...

	return web.Back()
}
```

要对同一个操作施加多个窗口（类似路由中间件上的 `WithLimits`），请在第一个限制之后传入额外的限制。只有当尝试处于每一个限制之内时才会被允许。请给每个限制设置不同的时间跨度，因为一个键会为每个时间跨度各保留一个计数：

```go
_, err := rate.Attempt(r, fmt.Sprintf("messages:%d", user.ID), rate.PerMinute(5), rate.PerDay(100))
```

<a name="counting-only-some-attempts"></a>
### 只统计部分尝试

有时只有失败的尝试才应该计入限制。例如在登录表单上，你希望限制反复输错密码的行为，而不把成功的登录计算在内。调用 `rate.Check` 可以在不计入尝试的情况下检查剩余额度，只在尝试失败时调用 `rate.Hit`，并在成功时调用 `rate.Clear` 重置计数。

下面这个登录处理器针对每个邮箱地址与 IP 地址的组合，允许每分钟 5 次失败尝试，并在用户登录后清除计数：

```go
package sessions

import (
	"errors"
	"strings"

	"go.laravel.com/auth"
	"go.laravel.com/rate"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type Login struct {
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *Login) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	limit := rate.PerMinute(5)

	key := "login:" + strings.ToLower(form.Email) + "|" + r.IP()

	if _, err := rate.Check(r, key, limit); err != nil {
		if tooMany, ok := errors.AsType[*rate.TooManyAttemptsError](err); ok {
			return web.Fail(tooMany.On(
				"email",
				"Too many login attempts. Please try again in :seconds seconds.",
			))
		}

		return web.Fail(err)
	}

	if err := auth.Attempt(r, form.Email, form.Password, false); err != nil {
		if _, failed := errors.AsType[*web.InputError](err); failed {
			if hitErr := rate.Hit(r, key, limit); hitErr != nil {
				return web.Fail(hitErr)
			}
		}

		return web.Fail(err)
	}

	if err := rate.Clear(r, key); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntended("/dashboard")
}
```

在表单场景下，`429` 页面会取代登录页面，用户已经输入的内容也会丢失。因此该处理器调用了错误的 `On` 方法，把它转换成 `email` 字段上的验证错误。Laravel 会带着用户的输入把用户送回表单并显示该消息，其中 `:seconds` 会被替换为需要等待的时间，向上取整到整秒。

<a name="outside-a-request"></a>
### 在请求之外

在[队列任务](/go/docs/queues)内部，从 `Handle` 返回 `*rate.TooManyAttemptsError` 会把任务放回队列，直到限流允许它运行为止，而不是让任务失败。例如，无论有多少个 worker 运行它，下面这个任务都不会超出邮件服务商每秒 14 封的发送限制：

```go
package jobs

import (
	"context"
	"time"

	"go.laravel.com/queue"
	"go.laravel.com/rate"
)

type SendNewsletter struct {
	UserID int64
}

func (SendNewsletter) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour}
}

func (j SendNewsletter) Handle(ctx context.Context) error {
	if _, err := rate.Attempt(ctx, "newsletter", rate.PerSecond(14)); err != nil {
		return err
	}

	// 发送新闻简报...

	return nil
}
```

由于被限流的任务在运行之前可能会被多次释放回队列，所以应当给任务设置 `RetryFor`，而不是固定的尝试次数。如果下一次可用的尝试时间超出了任务的 `RetryFor`，worker 会立即以 `*rate.TooManyAttemptsError` 让任务失败，而不是让它继续等待。如果想在允许释放的同时也限制真正的失败次数，请按照[限制错误次数](/go/docs/queues#limiting-errors)中的说明设置 `MaxErrors`。

如果你希望任务触发限流时执行自定义行为（例如丢弃这封新闻简报），请用 `errors.AsType` 检查该错误，而不是把它返回。返回 `nil` 会让任务在不发送任何内容的情况下结束：

```go
_, err := rate.Attempt(ctx, "newsletter", rate.PerSecond(14))
if _, ok := errors.AsType[*rate.TooManyAttemptsError](err); ok {
	return nil
}
if err != nil {
	return err
}

// 发送新闻简报...
```

<a name="testing"></a>
## 测试

每个测试都会构建自己的应用，并使用一个空的 `memory` 缓存，因此限流计数不会在测试之间互相泄漏。要验证限制会随时间推移而恢复，请[进行时间旅行](/go/docs/testing#time-travel)，而不是休眠等待：

```go
package feature_test

import (
	"testing"
	"time"

	"app/tests"
)

func TestMessagesAreThrottled(t *testing.T) {
	client := tests.New(t)

	for range 60 {
		client.PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()
	}

	client.PostJSON("/api/messages", map[string]any{"body": "Hello"}).
		AssertTooManyRequests().
		AssertHeader("X-RateLimit-Remaining", "0")

	client.Travel(2 * time.Minute)

	client.PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()
}
```

测试请求默认来自 `192.0.2.1`。使用 `WithIP` 可以模拟多个访客客户端，使用 `ActingAs` 可以测试按用户计数的限制：

```go
client.WithIP("203.0.113.7").PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()

client.ActingAs(&user).PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()
```
