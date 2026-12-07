# 中间件

- [简介](#introduction)
- [定义中间件](#defining-middleware)
    - [中间件与响应](#middleware-and-responses)
- [注册中间件](#registering-middleware)
    - [全局中间件](#global-middleware)
    - [为路由分配中间件](#assigning-middleware-to-routes)
    - [中间件组](#middleware-groups)
    - [排除中间件](#excluding-middleware)
    - [执行顺序](#ordering)
- [带设置的中间件](#middleware-with-settings)
- [Laravel 的默认中间件](#laravels-default-middleware)
    - [自定义默认中间件](#customizing-the-defaults)
    - [信任代理](#trusting-proxies)
    - [信任主机](#trusting-hosts)
    - [安全响应头](#security-headers)
- [限流](#rate-limiting)
- [缓存响应头](#cache-headers)
- [标准中间件](#standard-middleware)

<a name="introduction"></a>
## 简介

中间件让你可以检查并过滤进入应用的 HTTP 请求。例如，Laravel 自带一个检查用户是否已登录的中间件。如果用户未登录，该中间件会把他们重定向到应用的登录页面；如果已登录，中间件就让请求继续前往你的处理器。

除了认证之外，你还可以编写自己的中间件来完成各种任务。例如，一个中间件可以检查用户是否拥有付费订阅，另一个可以给每个响应添加一个响应头。Laravel 自带了若干中间件，其中包括启动 Session 以及保护表单免受跨站请求伪造攻击的中间件。你自己的中间件通常放在它所属功能的包中，比如把订阅检查放在 `billing` 包里。

Laravel 还会限制每个请求的请求体大小以及每个请求可以耗费的时间。这些限制是在路由上设置的，而不是通过中间件。想了解更多，请查阅路由指南中关于[请求限制](/go/docs/routing#request-limits)和[超时](/go/docs/routing#timeouts)的章节。

<a name="defining-middleware"></a>
## 定义中间件

中间件是一个带有 `Handle` 方法的类型。`Handle` 接收请求和 `next`（一个把请求传递给应用其余部分的函数），并返回响应。由于每个中间件都位于其功能所在的包中，使用它的路由读起来十分清晰：`billing.Subscribed{}`。例如，下面这个中间件把没有订阅的用户送到定价页面：

```go
package billing

import (
	"go.laravel.com/web"

	"app/models"
	"app/store"
)

// Subscribed 把没有有效订阅的用户送到定价页面。
type Subscribed struct{}

func (Subscribed) Handle(r *web.Request, next web.Next) *web.Response {
	user := r.User[models.User]()

	subscribed, err := store.HasSubscription(r, user.ID)
	if err != nil {
		return web.Fail(err)
	}
	if !subscribed {
		return web.Redirect("/pricing")
	}

	return next(r)
}
```

如果用户没有订阅，中间件会以重定向作答，并且不会调用 `next`，因此处理器不会运行。如果查询失败，`web.Fail(err)` 会把错误转换为[错误响应](/go/docs/errors)，与在处理器中的行为一致。否则，`next(r)` 把请求向应用更深处传递，中间件再返回传回来的响应。

和处理器一样，中间件从 `r` 中读取它需要的内容：请求头和输入、通过 `r.PathValue` 读取路由参数、通过 `r.User` 读取已登录用户，以及通过 `services.From(r)` 获取应用的[服务](/go/docs/services)。请注意，`Subscribed` 会读取已登录用户，所以它必须运行在受 `auth.Authenticate` 保护的路由上。要把一个值交给处理器（比如子域名所指定的账户），请把该值放进请求的上下文中。想了解具体做法，请查阅上下文指南中关于[添加你自己的值](/go/docs/context#adding-values-of-your-own)的章节。

> [!NOTE]
> 这个示例只读取了用户。读取请求体输入（例如使用 `r.Bind`）会读取请求体，而全局中间件运行时 Laravel 还没有读取该路由的请求限制。想了解如何安全地读取和转换输入，请查阅请求指南中关于[中间件中的输入](/go/docs/requests#input-in-middleware)的章节。

有些中间件非常短，为它单独定义一个类型反而显得累赘。你可以把这样的中间件写成一个函数，再用 `web.MiddlewareFunc` 转换它。例如，下面这个中间件要求搜索引擎不要索引预览页面：

```go
func noIndex(r *web.Request, next web.Next) *web.Response {
	return next(r).WithHeader("X-Robots-Tag", "noindex")
}

route.Get("/preview", preview.Show).Middleware(web.MiddlewareFunc(noIndex))
```

<a name="middleware-and-responses"></a>
### 中间件与响应

有些中间件在处理器之后完成它的工作，比如给每个响应添加一个响应头。`next` 之前的代码在处理器之前运行，`next` 之后的代码则在响应准备好之后运行。例如，下面这个中间件测量请求耗时，并给响应添加一个 `Server-Timing` 响应头：

```go
package metrics

import (
	"fmt"
	"time"

	"go.laravel.com/web"
)

// Timing 在 Server-Timing 响应头中报告应用的耗时。
type Timing struct{}

func (Timing) Handle(r *web.Request, next web.Next) *web.Response {
	start := time.Now()

	res := next(r)
	res.Header.Set("Server-Timing", fmt.Sprintf("app;dur=%d", time.Since(start).Milliseconds()))

	return res
}
```

`next` 总会返回一个响应，即使处理器失败了也是如此。到那时，Laravel 已经把处理器的错误转换成了错误页面，所以你的中间件会在 `res.Status` 中看到 `404` 或 `500` 这样的状态码，它添加的响应头也会出现在错误页面上。

要在响应发送之后做些事情（例如删除一个临时文件），请用 `r.OnFinish` 注册一个函数。想了解更多，请查阅上下文指南中关于[在响应之后执行工作](/go/docs/context#running-work-after-the-response)的章节。

<a name="registering-middleware"></a>
## 注册中间件

<a name="global-middleware"></a>
### 全局中间件

要让一个中间件在应用收到的每个 HTTP 请求上运行（比如上面的 `metrics.Timing` 中间件），请把它追加到全局中间件中。使用 `bootstrap/app.go` 中的 `Middleware` 选项，它的函数会接收 Laravel 的默认中间件：

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"

	"app/metrics"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...

		Middleware: func(m *laravel.Middleware, cfg *config.Config) {
			m.Global.Append(metrics.Timing{})
		},
	}
}
```

`Append` 把中间件添加到全局中间件的末尾，即最靠近处理器的位置；`Prepend` 则把它添加到开头。该函数的第二个参数是应用的[配置](/go/docs/configuration)，所以你可以只在某些环境中添加某个中间件。例如，下面的代码只在调试模式开启时添加计时响应头：

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	if cfg.App.Debug {
		m.Global.Append(metrics.Timing{})
	}
},
```

<a name="assigning-middleware-to-routes"></a>
### 为路由分配中间件

大多数中间件只属于部分路由，而不是全部。要给单条路由分配中间件，请在路由文件中该路由的定义之后链式调用 `Middleware`：

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/profile"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/profile", profile.Show).Middleware(auth.Authenticate{})
}
```

要给多条路由分配同一个中间件，请在路由器上调用 `Middleware`。它返回一个[路由组](/go/docs/routing#route-groups)，其中的路由都会运行该中间件：

```go
account := route.Middleware(auth.Authenticate{})

account.Get("/profile", profile.Show)
account.Get("/invoices", invoices.Index)
```

要一次分配多个中间件，把它们全部传给 `Middleware` 即可。Laravel 按你列出的顺序运行它们，所以在这个示例中，`auth.Authenticate` 先确保用户已登录，然后 `auth.RequireVerifiedEmail` 再检查他们的邮箱地址：

```go
route.Get("/billing", subscriptions.Edit).Middleware(auth.Authenticate{}, auth.RequireVerifiedEmail{})
```

<a name="middleware-groups"></a>
### 中间件组

当多条路由共用同一组中间件时（比如报表页面需要一位已登录、已验证邮箱的订阅用户），你可以把这些中间件打包进一个你自己的函数里。这样的组无需注册。从函数中返回中间件列表，再把它传给 `Middleware`：

```go
func subscribers() []web.Middleware {
	return []web.Middleware{auth.Authenticate{}, auth.RequireVerifiedEmail{}, billing.Subscribed{}}
}

route.Prefix("/reports").Middleware(subscribers()...).Group(func(route *routing.Router) {
	// ...
})
```

Laravel 自身也有两个中间件组，每个[路由文件](/go/docs/routing#the-default-route-files)各对应一个。`routes/web.go` 中的路由在 `web` 组内运行，`routes/api.go` 中的路由在 `api` 组内运行。要给其中任一组添加中间件，请在 `bootstrap/app.go` 的 `Middleware` 选项中追加它。在下面的示例中，每个网页都会带上计时响应头，每个 API 请求都必须携带 API 密钥，并由你自己的 `apikeys.Required` 中间件来检查：

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(metrics.Timing{})
	m.API.Append(apikeys.Required{})
},
```

<a name="excluding-middleware"></a>
### 排除中间件

有时某条路由不应运行其所在组的某个中间件。例如，订阅已过期的用户仍然需要访问计费页面来续订。在该路由上链式调用 `Without`：

```go
account := route.Middleware(auth.Authenticate{}, billing.Subscribed{})

account.Get("/invoices", invoices.Index)
account.Get("/billing", subscriptions.Edit).Without(billing.Subscribed{})
```

`Without` 也可以移除 `web` 和 `api` 组中的中间件。例如，Stripe 无法在其 webhook 请求中携带 CSRF 令牌，所以你的 webhook 路由需要跳过 `web` 组的 [CSRF 保护](/go/docs/csrf#excluding-uris-from-protection)。如果多条路由需要相同的例外（比如你所有的 webhook），请改为在路由器上调用 `Without`。在它返回的路由器上注册的每条路由都会跳过该中间件：

```go
import "go.laravel.com/middleware"

hooks := route.Prefix("/webhooks").Without(middleware.ValidateCSRFToken{})

hooks.Post("/stripe", webhooks.Stripe)
hooks.Post("/github", webhooks.GitHub)
```

`Without` 按类型匹配中间件，所以 `Without(billing.Plan{})` 会排除 [`billing.Plan`](#middleware-with-settings)，无论它的 `Name` 是什么。要排除一个以函数形式编写的中间件，请再次转换同一个函数：`Without(web.MiddlewareFunc(noIndex))`。

`Without` 无法排除全局中间件，因为全局中间件在 Laravel 匹配路由之前就已运行。要改动全局中间件，请[替换或移除](#customizing-the-defaults)它。

<a name="ordering"></a>
### 执行顺序

当请求到达某条路由时，它的中间件按以下顺序运行：

1. 全局中间件，它们在每个请求上运行。
2. `web` 或 `api` 中间件组，取决于路由是定义在 `routes/web.go` 还是 `routes/api.go` 中。[裸路由](/go/docs/routing#the-default-route-files)会跳过这一步。
3. 你分配给包含该路由的[路由组](/go/docs/routing#route-groups)的中间件。当路由组嵌套时，外层组的中间件先于内层组的中间件运行。
4. 直接附加在路由定义上的中间件，比如 `route.Get(...).Middleware(auth.Authenticate{})`。

在每一步内部，中间件按你添加它们的顺序运行。在返回途中，它们以相反的顺序看到响应。

全局中间件在 Laravel 匹配路由之前运行，所以对于没有匹配到任何路由的请求，它们同样会运行。它们也先于 `web` 组启动 Session 运行，因此无法读取[当前路由](/go/docs/routing#accessing-the-current-route)、Session 或已登录用户。需要其中任何一项的中间件应当放在你的路由上，或者放在 `web` 组中。路由上的中间件总是在 `StartSession` 和 `auth.Session` 之后运行。如果你要向 `web` 组追加中间件，请把它追加在 `bootstrap/app.go` 中添加 `auth.Session` 的那一行之后。

要检查路由上的顺序，可以连同中间件一起列出路由。每条路由的中间件会显示在其处理器下方，按运行顺序排列，但不包含全局中间件：

```shell
laravel route:list --middleware
```

<a name="middleware-with-settings"></a>
## 带设置的中间件

有些中间件需要从使用它的路由获得一个值，比如用户必须拥有哪种套餐才能查看某个页面。请把这些设置保存在中间件的字段中。例如，下面这个中间件会以 `403` 作答，除非已登录用户的套餐正是其 `Name` 字段中指定的那个：

```go
package billing

import (
	"net/http"

	"go.laravel.com/web"

	"app/models"
	"app/store"
)

// Plan 禁止套餐不是 Name 的用户访问。
type Plan struct {
	Name string
}

func (m Plan) Handle(r *web.Request, next web.Next) *web.Response {
	user := r.User[models.User]()

	plan, err := store.PlanOf(r, user.ID)
	if err != nil {
		return web.Fail(err)
	}
	if plan != m.Name {
		return web.Abort(http.StatusForbidden)
	}

	return next(r)
}
```

要在路由上使用 `Plan`，请把它的 `Name` 设置为该路由所要求的套餐，例如 `billing.Plan{Name: "team"}`。`Plan` 会读取已登录用户，所以要把它列在 `auth.Authenticate` 之后。在这个示例中，团队套餐的用户可以查看团队成员，但只有企业套餐的用户才能查看审计日志：

```go
import "go.laravel.com/auth"

team := route.Middleware(auth.Authenticate{})

team.Get("/team/members", members.Index).Middleware(billing.Plan{Name: "team"})
team.Get("/team/audit-log", auditlog.Index).Middleware(billing.Plan{Name: "enterprise"})
```

<a name="laravels-default-middleware"></a>
## Laravel 的默认中间件

新建的 Laravel 应用已经注册好了若干中间件。其中一些在每个请求上运行，比如去除表单输入首尾空白的中间件，以及应答对 API 的跨域请求的中间件。另一些只对 `web` 组中的路由运行，负责启动 Session、加密 Cookie，并保护表单免受跨站请求伪造攻击。你不需要自己设置其中任何一个，但了解每个中间件的作用会有所帮助。它们按下表列出的顺序运行，每一个都是 `middleware` 包中的一个类型：

| 中间件 | 位置 | 作用 |
| --- | --- | --- |
| 受信任代理 | 先于其他所有中间件 | 移除 `X-Forwarded-*` 请求头，除非请求来自[受信任的代理](#trusting-proxies)。 |
| `SecurityHeaders` | 全局 | 给每个响应添加[安全响应头](#security-headers)。 |
| `TrustHosts` | 全局 | 拒绝发往[应用不提供服务的主机](#trusting-hosts)的请求。 |
| `HandleCORS` | 全局 | 应答对 API 的[跨域请求](/go/docs/routing#cors)。 |
| `SpoofMethods` | 全局 | 让 [HTML 表单](/go/docs/routing#form-method-spoofing)可以发送 `PUT`、`PATCH` 和 `DELETE` 请求。 |
| `TrimStrings` | 全局 | 去除字符串输入首尾的空白，密码除外。 |
| `ConvertEmptyStrings` | 全局 | 把空字符串输入转换为 `nil`，这样留空的字段会被视为缺失。 |
| `EncryptCookies` | `web` | 加密你设置的 [Cookie](/go/docs/cookies)，并在它们传回时解密。 |
| `StartSession` | `web` | 在请求之前加载 [Session](/go/docs/session)，并在请求之后保存它。 |
| `ValidateCSRFToken` | `web` | 拒绝会改变状态的跨站请求，详见 [CSRF 保护](/go/docs/csrf)。 |

`api` 组是空的。新应用还会在 `bootstrap/app.go` 中向 `web` 组追加两个中间件：[`auth.Session`](/go/docs/authentication#the-session-middleware) 负责找出已登录用户，[`inertia.Middleware`](/go/docs/inertia#the-inertia-middleware) 负责渲染你的 Inertia 页面。

<a name="customizing-the-defaults"></a>
### 自定义默认中间件

有时某个默认中间件需要不同的设置，或者根本不需要。例如，你可能希望除 webhook 之外处处启用 CSRF 保护、让用户的个人简介不被去除空白，或者让空字符串保持为字符串。`m.Replace` 会在原中间件所在的位置换上一个带有其他设置的中间件，`m.Remove` 则把某个中间件拿掉。两者都会在全局中间件以及 `web` 和 `api` 组中查找，所以你不需要指明是哪个组。如果该中间件出现在其中不止一处，每一处都会被替换或移除：

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.ValidateCSRFToken{Except: []string{"webhooks/*"}})
	m.Replace(middleware.TrimStrings{Except: []string{"profile.bio"}})

	m.Remove(middleware.ConvertEmptyStrings{})
},
```

`TrimStrings` 和 `ConvertEmptyStrings` 通过 `Except` 接收需要保持原样的字段。嵌套字段用点号命名，所以 `profile.bio` 表示 `profile` 内部的 `bio` 字段。

你的 `Middleware` 函数在每个[包](/go/docs/packages#middleware)添加完它的中间件之后运行，所以你也可以对包的中间件使用 `m.Replace` 和 `m.Remove`。

<a name="trusting-proxies"></a>
### 信任代理

当你的应用运行在一个终止 TLS 的负载均衡器之后时，负载均衡器会用 `X-Forwarded-*` 请求头描述原始请求：访客的 IP 地址，以及他们是否使用了 HTTPS。任何客户端都可以发送这些请求头，所以除非请求来自你信任的代理，否则 Laravel 会忽略它们。没有受信任的代理时，`r.IP()` 返回的是负载均衡器的地址，应用生成的 URL 也会以 `http://` 开头。

请在 `bootstrap/app.go` 的 `Middleware` 选项中列出负载均衡器的 IP 地址或网段：

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Proxies = []string{"10.0.0.0/8"}
},
```

如果你不知道负载均衡器的地址（例如位于地址会变化的云负载均衡器之后），可以用 `"*"` 信任任何直接调用你的应用的代理。此时，访客的 IP 地址是 `X-Forwarded-For` 中最后一个不属于该代理自身的地址。Laravel 会忽略它之前的地址，因为那些地址可能是访客自己发送的。

在 [Laravel Cloud](https://laravel.com/cloud) 上，你不需要做任何配置。除非你自己列出了代理，否则 Laravel 会像 `"*"` 那样信任在那里调用你的应用的代理。

> [!WARNING]
> 如果请求会经过不止一个代理，比如负载均衡器前面还有一层 CDN，`"*"` 报告的将是 CDN 的地址。请改为列出每一个代理的网段，这样 Laravel 就能跳过所有代理并找到访客。

<a name="trusting-hosts"></a>
### 信任主机

Laravel 根据请求的主机来构建绝对 URL（比如密码重置链接），因此伪造的 `Host` 请求头可能让这些链接指向别的站点。在生产环境中，Laravel 只应答发往 `APP_URL` 中的主机及其子域名的请求，其他主机会得到 `400 Bad Request`。在 `local` 和 `testing` 环境中，Laravel 不检查主机，所以你可以在任意地址上进行开发。

如果你的应用还为其他主机提供服务，请用一个列出这些主机的 `TrustHosts` 替换默认的那个。这份列表会取代默认值，所以也要把 `APP_URL` 的主机包含进去。`*.example.com` 表示 `example.com` 的所有子域名，但不包括 `example.com` 本身：

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.TrustHosts{
		Hosts: []string{"example.com", "*.example.com", "example.org"},
	})
},
```

<a name="security-headers"></a>
### 安全响应头

Laravel 会给每个响应（包括错误页面和 `public` 目录中的文件）添加两个安全响应头，以保护你的访客免受点击劫持和内容嗅探的侵害：

| 响应头 | 作用 |
| --- | --- |
| `X-Frame-Options: SAMEORIGIN` | 阻止其他站点在 `<iframe>` 中显示你的页面，而你自己的页面仍然可以这样做。 |
| `X-Content-Type-Options: nosniff` | 告诉浏览器使用你发送的 `Content-Type`，而不是根据内容去猜测响应的类型。 |

如果响应已经设置了其中某个响应头，Laravel 会保留你的值。如果你的负载均衡器或 CDN 已经添加了这些响应头，可以用 `m.Remove(middleware.SecurityHeaders{})` 移除该中间件。

有时某个页面需要出现在其他站点上，比如供客户嵌入的小组件。`SecurityHeaders` 是全局中间件，所以路由无法用 `Without` 跳过它。作为替代，请在 `bootstrap/app.go` 中把 `SecurityHeaders` 移到 `web` 组里；如果你希望 API 的响应也保留这些响应头，还要把它移到 `api` 组里：

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Remove(middleware.SecurityHeaders{})

	m.Web.Prepend(middleware.SecurityHeaders{})
	m.API.Prepend(middleware.SecurityHeaders{})
},
```

然后在 `routes/web.go` 中把 `SecurityHeaders` 从小组件的路由上排除：

```go
route.Get("/widget", widget.Show).Without(middleware.SecurityHeaders{})
```

请注意，一旦 `SecurityHeaders` 改在 `web` 和 `api` 组中运行，`public` 中的文件以及未匹配任何路由的路径所返回的 `404` 页面就不再带有这些响应头。

<a name="rate-limiting"></a>
## 限流

有些路由很容易被滥用，比如会给你发送邮件的联系表单，或者执行高开销操作的 API 端点。为了保护它们，你可以给路由添加一个 `Throttle` 中间件，限制每个客户端可以发出的请求数量。一旦客户端超出限制，Laravel 就会以 `429 Too Many Requests` 作为响应，直到经过足够长的时间。例如，下面这条路由每分钟最多接受每个客户端的 60 条消息：

```go
import "go.laravel.com/middleware"

route.Post("/messages", messages.Store).Middleware(middleware.ThrottlePerMinute(60))
```

想了解更多，包括如何对每个用户分别限流，以及如何在一条路由上设置多个限制，请查阅[限流文档](/go/docs/rate-limiting)。

<a name="cache-headers"></a>
## 缓存响应头

有些响应对每位访客来说都是一样的，比如定价页面展示的套餐列表。要让浏览器和 CDN 缓存某条路由的响应，请给该路由或路由组添加 `CacheHeaders`。`CacheHeaders` 会在 `GET` 和 `HEAD` 请求的成功响应上设置 `Cache-Control` 响应头，所以错误页面永远不会被缓存。例如，`routes/api.go` 中的这条路由允许任何缓存把套餐列表保留一小时：

```go
import (
	"time"

	"go.laravel.com/middleware"
)

route.Get("/plans", plans.Index).Middleware(middleware.CacheHeaders{
	Public: true,
	MaxAge: time.Hour,
	ETag:   true,
})
```

`Public` 允许 CDN 这样的共享缓存存储响应，`Private` 则只允许访客的浏览器存储它。`MaxAge` 是响应保持新鲜的时长。其他字段（`NoStore`、`SharedMaxAge` 等）用于设置 `Cache-Control` 的其余指令。

启用 `ETag` 后，已经拥有响应当前版本的浏览器会收到一个空的 `304 Not Modified`，而不是响应体。你的处理器仍然会运行，所以 ETag 节省的是带宽，而不是构建响应的工作量。

> [!WARNING]
> `web` 组会在其响应上设置 Cookie（比如 Session Cookie），而共享缓存不应保留设置了 Cookie 的响应。请只在 `web` 组之外的路由（比如你的 API 路由）上使用 `Public`，并且绝不要用在会展示已登录用户任何信息的响应上。

<a name="standard-middleware"></a>
## 标准中间件

Go 的许多中间件是为 `net/http` 编写的，形式是一个接收 `http.Handler` 并返回另一个 `http.Handler` 的函数。要把这样的函数用作 Laravel 中间件，请用 `web.WrapMiddleware` 包装它。之后，凡是本页用到中间件的地方，你都可以使用这个包装后的中间件。例如，下面的代码使用 `unrolled/secure` 包给每个响应添加 `Referrer-Policy` 和 `Permissions-Policy` 响应头：

```go
import (
	"github.com/unrolled/secure"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/web"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	headers := secure.New(secure.Options{
		ReferrerPolicy:    "strict-origin-when-cross-origin",
		PermissionsPolicy: "camera=(), microphone=(), geolocation=()",
	})

	m.Global.Append(web.WrapMiddleware(headers.Handler))
},
```

Laravel 根据你所包装的函数来区分不同的包装中间件。要[排除](#excluding-middleware)或[移除](#customizing-the-defaults)一个包装中间件，请再次包装同一个函数：`Without(web.WrapMiddleware(headers.Handler))`。

> [!NOTE]
> 包装中间件可以修改处理器在内存中构建的响应的响应体，也可以修改文件响应或流式响应的响应头。

如果你想改为从路由提供一个标准的 `http.Handler`，请查阅处理器指南中关于[标准处理器](/go/docs/handlers#standard-handlers)的章节。
