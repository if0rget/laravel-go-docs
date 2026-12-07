# URL 生成

- [简介](#introduction)
- [配置](#configuration)
- [路由的 URL](#urls-for-routes)
    - [路由参数](#route-parameters)
    - [域名参数](#domain-parameters)
    - [模型与自定义类型](#models-and-your-own-types)
- [路径的 URL](#urls-for-paths)
    - [包资源](#package-assets)
- [当前 URL](#the-current-url)
- [签名 URL](#signed-urls)
    - [验证签名路由请求](#validating-signed-route-requests)
    - [响应无效的签名路由](#responding-to-invalid-signed-routes)

<a name="introduction"></a>
## 简介

`urls` 包提供了一组函数，用于生成指向应用路由和路径的绝对 URL。例如，当你构建的 API 响应要链接到某篇文章的评论，或者给客户发送带退订链接的邮件时，`urls` 会用正确的协议和主机名构建出完整的 URL。

你还可以生成签名 URL，保护路由参数和查询参数不被篡改，或让它在一段时间后自动过期。

<a name="configuration"></a>
## 配置

`urls` 包中的每个函数都以 `context.Context` 作为第一个参数，它告诉 Laravel 这个 URL 是在哪里构建的。在 HTTP 请求期间传入 `r`，生成的 URL 会使用请求到达时的协议和主机名。在请求之外（例如在[队列任务](/go/docs/queues)或[控制台命令](/go/docs/console)中），传入 Laravel 交给任务或命令的 `ctx`，这时 Laravel 会改用 `APP_URL` 环境变量。请确保在生产环境中把 `APP_URL` 设置为应用的公开 URL，这样后台任务发出的链接才不会指向 `http://localhost`：

```ini
APP_URL=https://example.com
```

<a name="urls-for-routes"></a>
## 路由的 URL

把路由名称传给 `urls.Route`，即可生成指向应用任意[命名路由](/go/docs/routing#named-routes)的 URL。由于链接引用的是路由名称而不是重复写它的路径，以后你修改路由路径时，每个生成的 URL 都会自动更新。

例如，假设有一个以 `route.Get("/users/{user}", users.Show).Name("users.show")` 注册的路由，处理器可以这样生成用户 `1` 的 URL：

```go
package users

import (
	"go.laravel.com/urls"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	link, err := urls.Route(r, "users.show", "user", 1) // "http://example.com/users/1"
	if err != nil {
		return web.Fail(err)
	}

	return web.Created(map[string]string{"url": link})
}
```

当没有路由使用该名称，或缺少必需的参数时，`urls.Route` 会返回错误。把错误传给 `web.Fail`，Laravel 会响应 `500` 并[上报该错误](/go/docs/errors)。

在模板中，改为把路由名称和参数传给 `route`（`{{route "users.show" "user" .ID}}`）。想进一步了解如何在视图中生成链接，请查阅模板指南中关于 [URL](/go/docs/templates#urls) 的章节。如果你想在处理器中把用户重定向到某个路由，返回 [`web.RedirectRoute`](/go/docs/responses#redirecting-to-routes)，它接受相同的参数。

<a name="route-parameters"></a>
### 路由参数

路由参数跟在路由名称之后，以名称和值成对的形式传入。没有参数的路由只需要名称。任何名称与路由的 `{占位符}` 都不匹配的参数，会被追加到 URL 的查询字符串中：

```go
urls.Route(r, "home")                                   // "http://example.com"
urls.Route(r, "users.show", "user", 1)                  // "http://example.com/users/1"
urls.Route(r, "comments.show", "post", 1, "comment", 2) // "http://example.com/posts/1/comments/2"

// "http://example.com/users?page=2"
urls.Route(r, "users.index", "page", 2)

// "http://example.com/users/1?tab=posts"
urls.Route(r, "users.show", "user", 1, "tab", "posts")
```

有时要传哪些参数是在代码运行时才决定的，比如一个只有在用户输入了搜索条件时才保留该条件的链接。这种情况下，构建一个从参数名到参数值的 `urls.Params` map，并用它代替成对的参数传入：

```go
params := urls.Params{"page": 2}
if filters.Search != "" {
	params["search"] = filters.Search
}

link, err := urls.Route(r, "users.index", params)
```

要省略末尾的[可选参数](/go/docs/routing#optional-parameters)，不传它们或传入空字符串即可。由于对于请求中没有提供的参数，`r.PathValue` 返回 `""`，你可以把处理器收到的值直接转交给 `urls.Route`。以路径为 `/archive/{year?}/{month?}` 的路由为例：

```go
urls.Route(r, "archive")                            // "http://example.com/archive"
urls.Route(r, "archive", "year", 2026, "month", 10) // "http://example.com/archive/2026/10"

// 对于发往 /archive/2026 的请求："http://example.com/archive/2026"
urls.Route(r, "archive", "year", r.PathValue("year"), "month", r.PathValue("month"))
```

<a name="domain-parameters"></a>
### 域名参数

当路由定义在[域名分组](/go/docs/routing#domain-routing)内时，`urls.Route` 会根据该域名构建 URL 的主机名。你必须始终显式传入域名的参数，因为 Laravel 从不会从当前请求中获取它们。域名参数与路径参数一样成对传入。

例如，假设在 `{account}.example.com` 分组内有一个名为 `users.show`、路径为 `/users/{user}` 的路由：

```go
// "http://acme.example.com/users/42"
urls.Route(r, "users.show", "account", "acme", "user", 42)
```

<a name="models-and-your-own-types"></a>
### 模型与自定义类型

由于你经常要为[模型](/go/docs/models)生成链接，你可以把模型本身或指向它的指针作为路由参数传入。Laravel 会用模型的 ID、其 [`RouteKeyName` 方法](/go/docs/models#finding-a-model-from-a-route)返回的列，或路由占位符中指定的列（比如 `{post:slug}` 中的 `slug`）来填充参数。

例如，下面这个 API 处理器返回一篇文章以及其评论的 URL：

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/urls"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	// "http://example.com/posts/42/comments"
	comments, err := urls.Route(r, "posts.comments.index", "post", &post)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]any{
		"title":        post.Title,
		"comments_url": comments,
	})
}
```

字符串、整数和 UUID 都可以直接用作路由参数，因为 Laravel 会按 `fmt.Sprint` 的方式格式化每个值。如果你想传入自己的类型（比如分类枚举），给该类型加一个 `String` 方法，返回 URL 中应包含的文本：

```go
type Category int

const (
	Engineering Category = iota
	Design
	Product
)

func (c Category) String() string {
	return [...]string{"engineering", "design", "product"}[c]
}

// "http://example.com/articles/engineering"
link, err := urls.Route(r, "articles.category", "category", Engineering)
```

<a name="urls-for-paths"></a>
## 路径的 URL

有时你需要为一个没有命名路由的路径生成绝对 URL，比如 `public` 目录中的静态文件。把路径传给 `urls.To`，Laravel 会在前面加上应用的协议和主机名。如果你传入的是 `https://laravel.com` 这样的完整 URL，`urls.To` 会原样返回：

```go
import "go.laravel.com/urls"

link := urls.To(r, "/about") // "http://example.com/about"
```

<a name="package-assets"></a>
### 包资源

[包](/go/docs/packages#assets)可以提供自己的 CSS、JavaScript 和图片。要为其中某个文件生成 URL，调用 `view.VendorAsset`，并传入包的资源命名空间和文件路径。Laravel 会把文件的哈希追加到查询字符串中，这样每当文件变化时，浏览器都会自动获取新的副本：

```go
// "http://example.com/vendor/inspire/inspire.css?id=34b6aba934cd2bfe"
link := view.VendorAsset(r, "inspire", "inspire.css")
```

<a name="the-current-url"></a>
## 当前 URL

要在处理器中读取传入请求的 URL，调用 `r.FullURL`，或者从 `r.URL.Path` 读取路径。要读取用户访问的上一个页面，在 [Session](/go/docs/session) 上调用 `PreviousURL`；如果用户还没有访问过其他页面，它返回 `""`：

```go
func Show(r *web.Request) *web.Response {
	current := r.FullURL()                // "http://example.com/users?page=2"
	path := r.URL.Path                    // "/users"
	previous := r.Session().PreviousURL() // "http://example.com/dashboard"

	// ...
}
```

想进一步了解如何构建指向当前页面、并增删查询参数的链接，请查阅请求指南中关于[请求路径、主机名与方法](/go/docs/requests#request-path-host-and-method)的章节。

<a name="signed-urls"></a>
## 签名 URL

有些链接无需用户登录就能代表用户执行操作，比如新闻邮件中的退订链接。由于这个路由是公开可访问的，你需要验证没有人篡改过 URL 中的用户 ID 或其他参数。签名 URL 会在查询字符串中追加一个加密的 `signature` 哈希，这样 Laravel 就能检测出 URL 的任何部分是否被修改过。

要创建指向某个路由的签名 URL，调用 `urls.SignedRoute`，它接受与 `urls.Route` 相同的参数：

```go
import "go.laravel.com/urls"

// "http://example.com/unsubscribe/1?signature=…"
link, err := urls.SignedRoute(r, "unsubscribe", "user", 1)
```

如果链接应在一段时间后过期（比如临时的发票下载链接），使用 `urls.TemporarySignedRoute` 并传入链接的有效时长。如果链接应在某个具体时间点失效（例如在发票到期时过期的付款链接），使用 `urls.TemporarySignedRouteUntil` 并传入该时间：

```go
import "time"

download, err := urls.TemporarySignedRoute(r, "invoices.download", 30*time.Minute, "invoice", 42)

payment, err := urls.TemporarySignedRouteUntil(r, "invoices.pay", invoice.DueAt, "invoice", invoice.ID)
```

Laravel 使用应用的 `APP_KEY` 为 URL 签名，所以如果没有设置 `APP_KEY`，签名会失败。签名 URL 还保留了 `signature` 和 `expires` 这两个查询参数，所以不要把这些名称用于你自己的路由参数或查询参数。

<a name="validating-signed-route-requests"></a>
### 验证签名路由请求

要拒绝没有有效签名的请求，在 `routes/web.go` 中把 `ValidateSignature` [中间件](/go/docs/middleware#assigning-middleware-to-routes)分配给路由。当签名缺失、无效或已过期时，它会响应 `403`：

```go
import "go.laravel.com/middleware"

route.Get("/unsubscribe/{user}", newsletter.Unsubscribe).
	Name("unsubscribe").
	Middleware(middleware.ValidateSignature{})
```

如果你更想在处理器内手动验证签名，调用 `r.HasValidSignature`：

```go
func Unsubscribe(r *web.Request) *web.Response {
	if !r.HasValidSignature() {
		return web.Abort(http.StatusForbidden)
	}

	// 为用户退订...

	return web.Redirect("/")
}
```

> [!WARNING]
> 签名覆盖的是 URL，而不是请求体。请用 `r.PathValue` 从路由参数中、或用 `r.Query` 从查询字符串中读取已签名的值，绝不要从 `r.Validate` 或 `r.Bind` 中读取。

有些邮件服务商会自动给外发邮件中的链接追加 `utm_source` 之类的跟踪参数，这会使签名失效。要在单个路由上允许特定的查询参数，把它们列在 `ValidateSignature` 的 `Ignore` 字段中：

```go
route.Get("/unsubscribe/{user}", newsletter.Unsubscribe).
	Name("unsubscribe").
	Middleware(middleware.ValidateSignature{Ignore: []string{"utm_source", "utm_campaign"}})
```

要在整个应用的每个签名 URL 上都忽略跟踪参数，改为把它们列在 `APP_SIGNED_URL_IGNORE` 环境变量中。`r.HasValidSignature` 同样会忽略这些参数：

```ini
APP_SIGNED_URL_IGNORE=utm_source,utm_campaign,fbclid
```

由于被忽略的参数不在签名的覆盖范围内，任何人都可以修改它们，所以绝不要信任它们的值。

如果你的应用运行在终止 TLS 的负载均衡器之后，请[信任该负载均衡器](/go/docs/middleware#trusting-proxies)。否则每个请求看起来都是通过 `http` 到达的，为 `https` 签名的 URL 就无法通过签名检查。

<a name="responding-to-invalid-signed-routes"></a>
### 响应无效的签名路由

当有人打开已过期或被修改过的签名链接时，Laravel 会响应一个 `403` 错误页面，显示“This link has expired”或“Invalid signature”。`ValidateSignature` 中间件失败时返回的错误，对于已到期的临时链接包装的是 `urls.ErrExpired`，对于缺失或无效的签名包装的是 `urls.ErrInvalidSignature`，所以用 `errors.Is` 就能区分这两种情况。

要渲染自定义响应（例如在链接过期时提供重新发送链接的选项），在 `bootstrap` 包中编写一个 [`Render` 函数](/go/docs/errors#rendering-errors)，并在 `bootstrap/app.go` 的 `Errors` 选项中把它设置为 `Render`：

```go
package bootstrap

import (
	"errors"
	"net/http"

	"go.laravel.com/urls"
	"go.laravel.com/web"
)

func renderError(r *web.Request, err error) *web.Response {
	if errors.Is(err, urls.ErrExpired) {
		return web.Text("This link has expired. Please request a new one.").
			WithStatus(http.StatusForbidden)
	}

	return nil
}
```

返回 `nil` 表示把其他所有错误交给 Laravel 处理。
