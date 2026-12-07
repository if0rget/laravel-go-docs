# 处理器

- [简介](#introduction)
- [编写处理器](#writing-handlers)
    - [基本处理器](#basic-handlers)
    - [处理器与路由](#handlers-and-routes)
- [读取请求](#reading-the-request)
- [带依赖的处理器](#handlers-with-dependencies)
- [标准处理器](#standard-handlers)

<a name="introduction"></a>
## 简介

你不必把所有请求处理逻辑都以函数字面量的形式写在路由文件里，而是可以把它们组织成处理器。处理器是一个接收请求并返回响应的函数，相关的处理器放在同一个包中。例如，`posts` 包可以存放列出、展示和创建博客文章的处理器。你的应用把这些包放在 `handlers` 目录下。

<a name="writing-handlers"></a>
## 编写处理器

<a name="basic-handlers"></a>
### 基本处理器

处理器从[请求](/go/docs/requests)中读取它需要的内容，并返回一个[响应](/go/docs/responses)。例如，下面是位于 `handlers/posts/posts.go` 的 `posts` 包。其中 `Index` 处理器列出所有文章，`Show` 展示单篇文章，`Store` 根据提交的表单创建文章：

```go
package posts

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type NewPost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *NewPost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Body, rule.Required),
	)
}

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().Latest("created_at").Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Index", inertia.Props{"posts": posts})
}

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post})
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[NewPost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{Title: form.Title, Body: form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", "post", &post)
}
```

每个处理器只从请求中读取它需要的内容：

- `Show` 查找[路由路径所指定的文章](/go/docs/models#finding-a-model-from-a-route)（例如 `/posts/42` 对应 ID 为 42 的文章）。如果没有文章拥有该 ID，`model.FromRoute` 会返回一个错误，`web.Fail` 则以 `404` 页面作为响应。
- `Store` 把表单输入[验证](/go/docs/validation)后填入一个 `NewPost`。如果输入无效，`web.Fail` 会带着错误信息把用户送回表单。否则，`Store` 创建文章并重定向到新文章的页面。

当处理器收到一个错误（例如数据库查询失败）时，它返回 `web.Fail(err)`。Laravel 会把该错误[渲染](/go/docs/errors)为响应（比如一个错误页面），并在它属于服务器错误时上报。如果处理器需要以自己指定的状态码作答，例如对无权查看某篇文章的用户返回 `403`，就返回 `web.Abort(http.StatusForbidden)`。想了解更多，请查阅错误处理指南中关于 [HTTP 错误](/go/docs/errors#http-errors)的章节。

<a name="handlers-and-routes"></a>
### 处理器与路由

写好处理器之后，在 `routes/web.go` 这样的路由文件中把一条路由指向它。当请求匹配该路由的路径时，Laravel 会读取请求体并调用处理器：

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/posts"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/posts", posts.Index).Name("posts.index")
	route.Get("/posts/{post}", posts.Show).Name("posts.show")
	route.Post("/posts", posts.Store).Name("posts.store")
}
```

有了路由名称，应用的其他部分就可以链接到该路由，而不必重复书写它的路径。例如，`urls.Route(r, "posts.show", "post", &post)` 返回这篇文章的 URL（`http://example.com/posts/42`）。想了解更多，请查阅路由指南中关于[命名路由](/go/docs/routing#named-routes)的章节。

有些处理器只应对特定用户运行，比如创建文章的处理器应当只有登录后才能访问。要在处理器运行之前检查请求，可以给处理器的路由附加一个[中间件](/go/docs/middleware#assigning-middleware-to-routes)。例如，`auth.Authenticate` 会把访客重定向到你的登录页面：

```go
import "go.laravel.com/auth"

route.Post("/posts", posts.Store).Name("posts.store").Middleware(auth.Authenticate{})
```

许多包都包含同一组处理器：`Index`、`Create`、`Store`、`Show`、`Edit`、`Update` 和 `Destroy`，分别用于列出、创建、展示、修改和删除某个模型。你不必为它们逐一注册路由，而是可以用 `route.Resource` 一次性全部注册。想了解更多，请查阅路由指南中关于[资源路由](/go/docs/routing#resource-routes)的章节。

<a name="reading-the-request"></a>
## 读取请求

每个处理器都有相同的签名 `func(r *web.Request) *web.Response`，并从 `r` 中读取它需要的内容。请求内嵌了 Go 的 `*http.Request`，所以 `r.Header`、`r.URL` 和 `r.PathValue` 就是你早已熟悉的标准成员。请求同时也是一个[上下文](/go/docs/context)，因此请把 `r` 传给任何需要等待的操作，比如数据库查询。这样，查询会在[请求结束时](/go/docs/context#when-a-request-ends)停止，例如访客关闭页面的时候。

以下是处理器最常用的调用：

| 调用 | 返回内容 |
| --- | --- |
| `model.FromRoute[models.Post](r, "post")` | [路由参数](/go/docs/models#finding-a-model-from-a-route)所指定的模型，或一个会以 `404` 作为响应的错误。 |
| `r.User[models.User]()` | [已登录用户](/go/docs/authentication#retrieving-the-logged-in-user)，访客则为 nil。 |
| `r.Validate[NewPost]()` | 请求体输入，经[验证](/go/docs/validation)后填入你的结构体。 |
| `r.Query[PostFilters]()` | 请求的[查询字符串](/go/docs/requests#query-string-input)，解析后填入你的结构体。 |
| `r.PathValue("post")` | 字符串形式的[路由参数](/go/docs/routing#route-parameters)。 |
| `r.Session()` | 请求的 [Session](/go/docs/session)，适用于 `web` 组中的路由。 |
| `services.From(r)` | 你的应用的[服务](#handlers-with-dependencies)。 |

Laravel 会在处理器运行之前读取请求体，所以格式错误或体积过大的请求体会在你的代码看到它之前就失败。之后，处理器可以按任意顺序、任意次数地读取用户、路由对应的模型以及输入。例如，下面这个处理器所在的路由受 `auth.Authenticate` 保护，它根据验证过的表单更新已登录用户的个人资料，然后把用户送回来源页面：

```go
package profile

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type EditProfile struct {
	Name string `json:"name"`
}

func (f *EditProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
	)
}

func Update(r *web.Request) *web.Response {
	user := r.User[models.User]()

	form, err := r.Validate[EditProfile]()
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Update(r, user, db.Values{"name": form.Name}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

由于请求内嵌了 `*http.Request`，你也可以调用它的标准方法，比如 `r.FormValue`。不过，请优先使用 `r.Validate` 和上面的输入方法，而不是 `r.FormValue` 或自行解码 `r.Body`。标准方法返回的是空值，或一个必须由处理器自己转换为响应的错误，因此输入无效的用户永远看不到哪里出了问题。使用 `r.Validate` 时，表单会在重定向之后拿回它的错误信息，JSON 客户端则会以 JSON 形式收到这些错误。

<a name="handlers-with-dependencies"></a>
## 带依赖的处理器

许多处理器需要一些存活时间比单个请求更长的东西，比如支付服务商的客户端或搜索索引。这些就是你的应用的[服务](/go/docs/services)。Laravel 在应用启动时根据[你的设置](/go/docs/configuration#your-own-settings)构建它们，处理器则通过 `services.From(r)` 获取它们。例如，下面这个处理器从你的计费服务中列出用户的发票：

```go
package invoices

import (
	"go.laravel.com/web"

	"app/services"
)

func Index(r *web.Request) *web.Response {
	invoices, err := services.From(r).Billing.Invoices(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(invoices)
}
```

中间件同样会在它收到的请求上调用 `services.From(r)`。处理器之下的函数接收一个 `ctx context.Context` 并调用 `services.From(ctx)`，因此它们在任务（job）或命令中也能工作。包的服务则来自该包本身（例如 `inspire.From(r)`）。想了解更多，请查阅包开发指南中关于[服务](/go/docs/packages#services)的章节。

在测试中，你可以把某个服务替换为假实现，比如一个永远不会真正扣款的计费客户端。测试所构建的每个应用都有自己的服务，所以事后无需再换回来。想了解具体做法，请查阅测试指南中关于[替换依赖](/go/docs/testing#replacing-dependencies)的章节。

只属于单个请求的值（比如已登录用户）不是服务，而是由请求的上下文携带。如果你想让某个中间件添加一个你自己的值，例如子域名所指定的团队，请查阅上下文指南中关于[添加你自己的值](/go/docs/context#adding-values-of-your-own)的章节。

<a name="standard-handlers"></a>
## 标准处理器

Go 生态中有大量代码是为 `net/http` 编写的，许多库会给你一个 `http.Handler`，比如 Prometheus 的指标端点或反向代理。要在你的应用中提供这样的处理器，请用 `route.Handle` 挂载它。之后，该处理器会响应其路径上的所有请求方法：

```go
import (
	"github.com/prometheus/client_golang/prometheus/promhttp"

	"go.laravel.com/config"
	"go.laravel.com/routing"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Handle("/metrics", promhttp.Handler())
}
```

该路由仍然会运行它的中间件，所以你可以把标准处理器放在 `auth.Authenticate` 之后。Laravel 不会读取请求体，因此标准处理器可以自行读取。

要为单个请求方法挂载标准处理器，请像使用 `http.ServeMux` 那样，在模式开头写上方法。例如，支付服务商的库可能会给你一个处理其 `POST` 请求的 `webhook` 处理器：

```go
route.Handle("POST /webhooks/stripe", webhook)
```

对于标准处理器，请使用 `route.Handle` 而不是 `route.Post`，因为 `route.Post` 路由会在处理器运行之前读取表单的请求体。如果你还想使用标准中间件，请查阅中间件指南中关于[标准中间件](/go/docs/middleware#standard-middleware)的章节。

你的应用本身就是一个 `http.Handler`。因此，你可以用自己的 `http.Server` 来提供 `laravel.New` 返回的值，或者把你的应用挂载到一个更大的程序中。
