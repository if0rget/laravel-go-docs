# 路由

- [基础路由](#basic-routing)
    - [默认路由文件](#the-default-route-files)
    - [可用的路由器方法](#available-router-methods)
    - [重定向路由](#redirect-routes)
    - [视图路由与 Inertia 路由](#view-and-inertia-routes)
    - [列出你的路由](#listing-your-routes)
- [路由参数](#route-parameters)
    - [可选参数](#optional-parameters)
    - [限制参数值](#restricting-parameter-values)
    - [路由参数中的模型](#models-in-route-parameters)
- [命名路由](#named-routes)
- [路由组](#route-groups)
    - [前缀](#prefixes)
    - [中间件](#middleware)
    - [路由名称前缀](#route-name-prefixes)
    - [域名路由](#domain-routing)
    - [Head 元数据](#head-metadata)
- [资源路由](#resource-routes)
    - [嵌套资源](#nested-resources)
    - [单例资源](#singleton-resources)
    - [为部分动作添加中间件](#resource-middleware)
- [回退路由](#fallback-routes)
- [表单方法伪造](#form-method-spoofing)
- [访问当前路由](#accessing-the-current-route)
- [请求限制](#request-limits)
- [超时](#timeouts)
- [CORS](#cors)
- [健康检查路由](#the-health-route)

<a name="basic-routing"></a>
## 基础路由

当有人访问应用中的某个页面或提交表单时，Laravel 会查看请求的方法和路径（例如 `GET /greeting`），并找到与之匹配的路由。路由告诉 Laravel 应该由哪个函数来响应这个请求。最基础的路由把一个路径与一个返回响应的函数字面量配对：

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"
	"go.laravel.com/web"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/greeting", func(r *web.Request) *web.Response {
		return web.Text("Hello World")
	})
}
```

函数字面量用来快速写一个页面很方便，但随着应用的增长，一个充满函数字面量的路由文件会变得难以阅读，因为每个页面的逻辑都挤在同一个地方。所以大多数路由会改为指向一个[处理器](/go/docs/handlers)：位于 `handlers/` 下某个包中的具名函数。这样路由文件仍然是一份简短的路径列表，而每个处理器只保存一个页面的代码。处理器接收[请求](/go/docs/requests)（其中保存着路由的[参数](#route-parameters)），并返回一个[响应](/go/docs/responses)：

```go
import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/users"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/users", users.Index)
	route.Get("/users/{user}", users.Show)
	route.Post("/users", users.Store)
}
```

<a name="the-default-route-files"></a>
### 默认路由文件

你的路由位于 `routes` 包的两个函数中：`Web` 和 `API`。应用在 `bootstrap/app.go` 中把这两个函数传给 Laravel：

```go
package bootstrap

import (
	laravel "go.laravel.com"

	"app/routes"
)

func Options() laravel.Options {
	return laravel.Options{
		Routes: laravel.Routes{
			Web:    routes.Web,
			API:    routes.API,
			Health: "/up",
		},
	}
}
```

对于大多数应用，你会从在 `routes/web.go` 中定义路由开始。这些是浏览器访问的页面，它们运行在 `web` [中间件组](/go/docs/middleware#middleware-groups)之内，该中间件组为它们提供了加密 Cookie、[Session](/go/docs/session) 和 [CSRF 保护](/go/docs/csrf)。

如果其他应用、脚本或服务会调用你的应用的 API，请在 `routes/api.go` 中定义这些路由。这些路由是无状态的，它们运行在 `api` 中间件组之内，该中间件组默认是空的。Laravel 会在 `routes/api.go` 中每个路径的开头加上 `/api`，因此在该文件中定义的 `/users` 路由会在 `/api/users` 上响应。这些路由的[错误](/go/docs/errors)始终是 JSON。如果你的应用没有 API，在选项中省略 `API` 即可。

你可以把 API 放在其他前缀之下，比如带有版本号的前缀。在 `bootstrap/app.go` 中，在路由函数旁边设置 `APIPrefix`：

```go
Routes: laravel.Routes{
	Web:       routes.Web,
	API:       routes.API,
	APIPrefix: "/api/v1",
},
```

默认情况下，[CORS](#cors) 只允许其他源调用 `/api` 下的路径。如果你的前缀从别的位置开始（比如 `/v1`），请把它的路径也添加到 CORS 中间件的 `Paths` 中。

有时你需要一些不属于这两个文件的路由，例如支付服务商的 webhook。webhook 并非来自浏览器，所以它们不需要 Session 或 CSRF 检查，而且服务商期望它们位于你所选择的路径上（例如 `/webhooks/stripe`），而不是在 `/api` 之下。请在一个单独的函数中注册这些路由，并把它作为 `Bare` 传给 Laravel。其中的路由没有 Session、没有 CSRF 检查，也没有前缀，所以由你自己来选择它们的中间件：

```go
// bootstrap/app.go
Routes: laravel.Routes{
	Web:    routes.Web,
	API:    routes.API,
	Bare:   routes.Webhooks,
	Health: "/up",
},
```

```go
// routes/webhooks.go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/webhooks"
	"app/stripe"
)

func Webhooks(route *routing.Router, cfg *config.Config) {
	route.Middleware(stripe.VerifySignature{}).Post("/webhooks/stripe", webhooks.Stripe)
}
```

每个路由函数都会收到应用的[配置](/go/docs/configuration)，因此你可以只在某些环境中注册某些路由。例如，一个用于预览邮件的页面在你编写邮件时很有用，但它不应该存在于生产环境中：

```go
// routes/web.go
func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/", welcome.Show)

	if cfg.App.Env == config.Local {
		route.Get("/previews/welcome-email", previews.WelcomeEmail)
	}
}
```

<a name="available-router-methods"></a>
### 可用的路由器方法

路由器为每种 HTTP 方法都提供了一个对应的方法：

```go
route.Get(uri, handler)
route.Post(uri, handler)
route.Put(uri, handler)
route.Patch(uri, handler)
route.Delete(uri, handler)
route.Options(uri, handler)
```

`Get` 路由同时也会响应 `HEAD` 请求。要响应多种方法，请使用 `Match`。要响应所有方法，请使用 `Any`：

```go
import "net/http"

route.Match([]string{http.MethodGet, http.MethodPost}, "/search", search.Show)

route.Any("/webhooks/stripe", webhooks.Stripe)
```

有些库提供给你的是一个标准的 `http.Handler`（比如指标端点），而不是 Laravel 处理器。要了解如何用 `route.Handle` 挂载它，请查阅处理器指南中关于[标准处理器](/go/docs/handlers#standard-handlers)的章节。

<a name="redirect-routes"></a>
### 重定向路由

只是重定向到另一个 URI 的路由不需要处理器。使用 `Redirect` 进行 `302` 重定向，或使用 `PermanentRedirect` 进行 `301` 重定向：

```go
route.Redirect("/here", "/there")

route.PermanentRedirect("/here", "/there")
```

当你重命名网站的某个部分时，重定向尤其好用。假设你博客的文章从 `/posts` 搬到了 `/articles`。访问者和搜索引擎手里仍然是旧链接，所以要把它们重定向到新链接。目标地址可以使用与旧 URI 相同的参数：

```go
route.PermanentRedirect("/posts/{post}", "/articles/{post}")

route.PermanentRedirect("/blog/{slug...}", "https://blog.example.com/{slug...}")
```

第二个重定向使用了[通配符参数](#wildcard-parameters) `{slug...}`，它会捕获路径的剩余部分，连同其中的斜杠。因此 `/blog/2026/hello-world` 会重定向到 `https://blog.example.com/2026/hello-world`，当你把网站的一整个版块迁移到另一个域名时，这非常方便。

<a name="view-and-inertia-routes"></a>
### 视图路由与 Inertia 路由

有些页面背后没有任何逻辑，例如内容完全存在于模板中的“关于”页面或定价页面。仅仅用来渲染页面的处理器会是一个空无一物的函数，所以路由可以自己渲染[视图](/go/docs/views)或 [Inertia 页面组件](/go/docs/inertia)。使用 `View` 并传入视图的名称及其数据，或使用 `Inertia` 并传入页面组件的名称：

```go
route.View("/about", "about", nil)

route.Inertia("/pricing", "Pricing")
```

视图会收到你传入的数据（这里是 `nil`），以及[与每个视图共享](/go/docs/views#sharing-data-with-all-views)的数据。页面组件则只会收到你的[共享 props](/go/docs/inertia#shared-data)。当页面需要来自数据库或请求的数据时，请编写一个处理器。

<a name="listing-your-routes"></a>
### 列出你的路由

`route:list` [控制台命令](/go/docs/console)可以让你总览应用定义的所有路由。它会列出每个路由的方法、URI、处理器和[名称](#named-routes)：

```shell
laravel route:list
```

你还可以为该命令添加一些选项。`--middleware`（或 `-v`）会显示每个路由的中间件，`--json` 会以 JSON 格式打印列表，供脚本和其他工具使用。如果只想查看部分路由，可以用 `--path=admin` 按 URI 过滤、用 `--name=users` 按名称过滤、用 `--handler=photos` 按处理器过滤，或用 `--method=POST` 按方法过滤。

<a name="route-parameters"></a>
## 路由参数

要捕获路径中的某一段（比如用户的 ID），请用花括号定义一个路由参数。每个参数占据一整段，所以 `/users/user-{id}` 不是有效的路径：

```go
route.Get("/users/{user}", users.Show)
route.Get("/posts/{post}/comments/{comment}", comments.Show)
```

处理器通过 `r.PathValue` 按名称读取每个参数，它以字符串形式返回该段的内容。当你需要数字形式的参数时，请改为调用 `r.PathInt`，它返回一个 `int64`。如果该段不是整数（例如 `/users/taylor`），`PathInt` 会返回一个错误，把这个错误传给 `web.Fail` 就会以 `404` 响应：

```go
package comments

import (
	"fmt"

	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	post, err := r.PathInt("post")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(fmt.Sprintf("Comment %s on post %d", r.PathValue("comment"), post))
}
```

<a name="wildcard-parameters"></a>
通配符参数的写法是在名称后面加上 `...`，它会捕获路径的剩余部分，包括其中的斜杠。通配符必须是路径的最后一段。例如，对 `/files/reports/2026/summary.pdf` 的请求会到达下面这个路由，此时 `r.PathValue("path")` 返回 `reports/2026/summary.pdf`：

```go
route.Get("/files/{path...}", files.Show)
```

当多个路由都匹配某个路径时，Laravel 会选择最具体的那个路由，而不是你最先注册的那个。固定的段（`create`）比参数（`{user}`）更具体，参数又比通配符（`{path...}`）更具体。因此，即使你先注册了 `/users/{user}`，`/users/create` 也会到达 `/users/create` 路由。如果两个路由谁也不比谁更具体（例如 `/teams/{team}/new` 和 `/teams/all/{view}`，它们都匹配 `/teams/all/new`），应用会拒绝启动，Laravel 会指出注册这两个路由的文件和行号。

> [!WARNING]
> 通配符中可能包含 `..`，它可以跳出当前目录。如果你要打开通配符所指定的文件，请使用 `os.OpenInRoot` 打开，它会拒绝位于其目录之外的路径。

<a name="optional-parameters"></a>
### 可选参数

在参数名称后加上 `?` 可以让它所在的段变为可选。可选参数必须位于路径的末尾：

```go
route.Get("/archive/{year?}/{month?}", archive.Show)
```

这个路由匹配 `/archive`、`/archive/2026` 和 `/archive/2026/10`。当请求省略了某个参数时，`PathValue` 返回 `""`，因此由你的处理器来决定缺失的参数意味着什么：

```go
func Show(r *web.Request) *web.Response {
	year := r.PathValue("year")
	if year == "" {
		return web.Text("All archives")
	}

	return web.Text("Archive for " + year + ", month " + r.PathValue("month"))
}
```

<a name="restricting-parameter-values"></a>
### 限制参数值

参数会匹配它所在段中的任意文本，但许多路由只对某些值才有意义。例如，用户的 ID 是一个数字，所以 `/users/taylor` 应该是 `404`，而不是到达你的处理器。在路由上链式调用 `Where`，传入参数的名称和 `routing` 包中的一个约束：

```go
import "go.laravel.com/routing"

route.Get("/users/{user}", users.Show).Where("user", routing.Number)
```

参数不符合约束的请求会在路由的中间件和处理器运行之前就得到 `404`。请求中省略的可选参数不会被检查。以下是 `routing` 包提供的约束：

| 约束 | 接受的内容 |
| --- | --- |
| `routing.Number` | 数字（`42`）|
| `routing.Alpha` | 字母（`taylor`）|
| `routing.AlphaNumeric` | 字母和数字（`abc123`）|
| `routing.UUID` | UUID(`9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d`) |
| `routing.ULID` | ULID(`01ARZ3NDEKTSV4RRFFQ69G5FAV`) |
| `routing.In(values...)` | 仅限你列出的值 |
| `routing.Matches(pattern)` | 与正则表达式整体匹配的文本 |

例如，一家商店可能只出售电影、歌曲和画作，而它的文章的 slug 可能由小写字母、数字和连字符组成：

```go
route.Get("/categories/{category}", categories.Show).
	Where("category", routing.In("movies", "songs", "paintings"))

route.Get("/posts/{slug}", posts.Show).Where("slug", routing.Matches(`[a-z0-9-]+`))
```

有了这些路由，`/categories/songs` 会到达商店的歌曲页面，而 `/categories/podcasts` 则是 `404`。约束是一个 `func(string) bool`，所以你也可以传入自己的函数。

如果许多路由共享同一个参数（例如每个后台管理路由中的 `id`），请改为在路由器上调用 `Where`。你在它返回的路由器上注册的路由都会限制该参数，而不含该参数的路由不受影响。对于同一个参数，路由自身的 `Where` 会取代路由器的 `Where`：

```go
admin := route.Prefix("/admin").Where("id", routing.Number)

admin.Get("/users/{id}", adminusers.Show)
admin.Get("/teams/{id}", adminteams.Show)
```

`Where` 同样可以限制[域名](#domain-routing)参数，比如 `{account}.example.com` 中的 `{account}`。

<a name="models-in-route-parameters"></a>
### 路由参数中的模型

当参数保存的是某个[模型](/go/docs/models)的 ID 时（比如 `/posts/{post}` 中文章的 ID），可以在处理器中调用 `model.FromRoute` 来查找该模型。如果没有文章拥有这个 ID，或者该值根本不是一个 ID，`FromRoute` 会返回一个以 `404` 响应的错误：

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

要按其他列（比如 slug）查找文章，请在冒号后面写上列名，例如 `/blog/{post:slug}`，这样 `model.FromRoute` 就会按该列查找文章。`FromRoute` 在[中间件](/go/docs/middleware)中同样可用，因为它只需要请求。在 `/users/{user}/posts/{post}` 这样的嵌套路由中，请通过用户来查找文章，这样某个用户的文章就绝不会出现在另一个用户的 URL 之下。要了解更多信息，请查阅模型指南中关于[从路由中查找模型](/go/docs/models#finding-a-model-from-a-route)的章节。

<a name="named-routes"></a>
## 命名路由

名称可以让应用的其他部分链接到某个路由，而无需重复它的路径。要为路由命名，在它的定义上链式调用 `Name`：

```go
route.Get("/users/{user}", users.Show).Name("users.show")
```

在处理器或中间件中，把名称和路由的参数传给 `urls.Route` 即可生成该路由的 URL，传给 `web.RedirectRoute` 则可以重定向到它：

```go
import (
	"go.laravel.com/urls"
	"go.laravel.com/web"
)

link, err := urls.Route(r, "users.show", "user", 7) // http://localhost/users/7

return web.RedirectRoute("users.show", "user", 7)
```

你可以传入模型来代替它的 ID。Laravel 会用模型的路由键填充该参数，路由键默认是模型的 ID，除非模型通过 [`RouteKeyName`](/go/docs/models#finding-a-model-from-a-route) 设置了其他列；或者用路由所指定的列来填充，例如 `/blog/{post:slug}` 中的 slug：

```go
link, err := urls.Route(r, "posts.show", "post", &post) // http://localhost/posts/42

return web.RedirectRoute("blog.show", "post", &post) // http://localhost/blog/hello-world
```

对于带有多个参数的路由，依次传入每个名称和值即可。这里同样可以使用模型：

```go
// http://localhost/posts/42/comments/7
link, err := urls.Route(r, "comments.show", "post", &post, "comment", &comment)
```

由于你的链接指定的是路由的名称而不是它的路径，之后你可以修改路由的路径，而无需改动任何链接到它的代码。

如果你需要在[视图](/go/docs/templates#urls)中链接到某个路由，把路由的名称传给 `route`，后面以名称和值的形式跟上它的参数：

```html
<a href="{{route "posts.show" "post" .Post.ID}}">{{.Post.Title}}</a>
```

要进一步了解 URL 的生成，包括添加查询字符串和创建签名 URL，请查阅 [URL 生成指南](/go/docs/urls)。

<a name="route-groups"></a>
## 路由组

路由常常共享同一个前缀、中间件或域名。例如，后台管理区域中的每个路由可能都以 `/admin` 开头，并且需要用户已登录。与其在每个路由上重复这些设置，不如向路由器索取另一个带有这些设置的路由器。`Prefix`、`Name`、`Middleware` 和 `Domain` 各自返回一个新的路由器，它会把路由注册到同一个应用中，因此你可以把一组路由保存在一个变量里。这里的 [`auth.Authenticate`](/go/docs/authentication#protecting-routes) 会把尚未登录的访问者引导到登录页面：

```go
import "go.laravel.com/auth"

admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/users", adminusers.Index)
```

原来的路由器不会改变，所以之后你在 `route` 上注册的路由既没有这个前缀，也没有这个中间件。

如果你希望路由组中的路由缩进排列在它们的设置之下，可以调用 `Group` 并传入一个接收新路由器的函数。下面这个示例注册的路由与上一个示例相同：

```go
route.Prefix("/admin").Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/", dashboard.Show)
	route.Get("/users", adminusers.Index)
})
```

你也可以把一个路由组放在另一个路由组里面。内层组的前缀会加在外层组的前缀之后，而内层组的路由会运行两个组的中间件。

<a name="prefixes"></a>
### 前缀

`Prefix` 方法会在组内每个路由的开头加上一段路径。例如，你可能希望每个后台管理路由都以 `/admin` 开头：

```go
admin := route.Prefix("/admin")

admin.Get("/users", adminusers.Index) // 在 /admin/users 上响应。
```

<a name="middleware"></a>
### 中间件

要在组内的每个路由上运行[中间件](/go/docs/middleware)，请调用 `Middleware`。你可以把它与其他设置（比如前缀）组合使用。Laravel 会按照你列出的顺序运行这些中间件：

```go
admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/reports", reports.Index)
```

你也可以把中间件分配给单个路由。在路由组内，路由会在组的中间件之后运行它自己的中间件。在这里，每个后台管理页面都要求用户已登录，而账单页面还要求邮箱地址已通过验证：

```go
admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/billing", billing.Show).Middleware(auth.RequireVerifiedEmail{})
```

有时组内的某个路由不应该运行该组的某个中间件。在那个路由上调用 `Without` 即可。下面这个状态页面位于 `/admin` 之下，但任何人都可以查看：

```go
admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/status", status.Show).Without(auth.Authenticate{})
```

`Without` 同样适用于 `web` 和 `api` 组中的中间件（例如 CSRF 保护）；当你通过 `route.Without(middleware.ValidateCSRFToken{})` 在路由器上调用它时，它还可以作用于整个路由组。要了解更多信息，请查阅中间件指南中关于[排除中间件](/go/docs/middleware#excluding-middleware)的章节。

<a name="route-name-prefixes"></a>
### 路由名称前缀

后台管理区域常常有一些与公开路由对应的路由（比如两边各有一个用户列表），它们的名称会发生冲突。`Name` 方法会为组内每个路由的名称加上前缀。Laravel 会原样添加你写下的前缀，所以请让前缀以 `.` 结尾：

```go
admin := route.Prefix("/admin").Name("admin.")

admin.Get("/users", adminusers.Index).Name("users.index") // 命名为 admin.users.index。
```

<a name="domain-routing"></a>
### 域名路由

使用 `Domain` 可以把一个路由组限定在某个主机上。域名可以把主机的一部分捕获为参数，比如多租户应用中每个客户的账户：

```go
route.Domain("admin.example.com").Group(func(route *routing.Router) {
	route.Get("/dashboard", admin.Dashboard)
})

route.Domain("{account}.example.com").Group(func(route *routing.Router) {
	route.Get("/users/{user}", users.Show)
})
```

第二个组匹配 `acme.example.com/users/42`。它的处理器用 `r.PathValue` 从域名中读取账户，这与从路径中读取用户所用的是同一个方法：

```go
func Show(r *web.Request) *web.Response {
	account, user := r.PathValue("account"), r.PathValue("user")

	return web.Text("User " + user + " on the " + account + " account")
}
```

域名参数只匹配主机的一个部分，所以 `{account}.example.com` 匹配 `acme.example.com`，但不匹配 `eu.acme.example.com`。带域名的路由优先于不带域名的路由，而参数较少的域名优先于参数较多的域名，因此无论你先注册哪个组，`admin.example.com` 都会到达它自己的路由。

> [!WARNING]
> 在生产环境中，Laravel 只响应发往 `APP_URL` 中的主机及其子域名的请求。如果某个域名路由使用了其他主机（例如你的 `APP_URL` 是 `https://example.com`，而路由使用了 `example.org`），请把该主机添加到你的[受信任主机](/go/docs/middleware#trusting-hosts)中。否则，Laravel 会以 `400` 拒绝它的请求。

当你链接到这些域名上的路由时，请把域名的参数与路径的参数一起传入：

```go
// http://acme.example.com/users/42
link, err := urls.Route(r, "users.show", "account", "acme", "user", 42)
```

要了解更多信息，请查阅 URL 生成指南中关于[域名参数](/go/docs/urls#domain-parameters)的章节。

<a name="head-metadata"></a>
### Head 元数据

`WithHead` 可以为一个路由或一个路由组设置 [Head 元数据](/go/docs/head#metadata-for-routes)，例如页面标题或 robots 规则。例如，搜索引擎不应该索引后台管理区域，而它的仪表盘需要一个标题：

```go
import "go.laravel.com/head"

admin := route.Prefix("/admin").WithHead(head.Head{Robots: "noindex, nofollow"})

admin.Get("/dashboard", dashboard.Show).WithHead(head.Head{Title: "Dashboard"})
```

当路由和它所在的组都设置了同一个标签（比如标题）时，Laravel 会使用路由的值。处理器仍然可以通过调用 [`head.Merge`](/go/docs/head#metadata-for-a-page) 为它自己的页面修改任意标签。

<a name="resource-routes"></a>
## 资源路由

大多数应用中都有一些模型需要同一套创建、读取、更新和删除（CRUD）路由。以照片库为例，它需要一个列出照片的页面、一个上传新照片的表单、一个显示单张照片的页面，以及编辑和删除照片的路由。为每个模型注册这七个路由会变得很重复，所以 Laravel 可以一次性把它们全部注册好。把资源的名称及其各个动作的[处理器](/go/docs/handlers)传给 `Resource`：

```go
import (
	"go.laravel.com/routing"

	"app/handlers/photos"
)

route.Resource("photos", routing.Resource{
	Index:   photos.Index,
	Create:  photos.Create,
	Store:   photos.Store,
	Show:    photos.Show,
	Edit:    photos.Edit,
	Update:  photos.Update,
	Destroy: photos.Destroy,
})
```

你设置的每个字段都会得到对应动作的路由和名称：

| 字段 | 方法 | URI | 路由名称 |
| --- | --- | --- | --- |
| `Index` | `GET` | `/photos` | `photos.index` |
| `Create` | `GET` | `/photos/create` | `photos.create` |
| `Store` | `POST` | `/photos` | `photos.store` |
| `Show` | `GET` | `/photos/{photo}` | `photos.show` |
| `Edit` | `GET` | `/photos/{photo}/edit` | `photos.edit` |
| `Update` | `PUT` 或 `PATCH` | `/photos/{photo}` | `photos.update` |
| `Destroy` | `DELETE` | `/photos/{photo}` | `photos.destroy` |

你省略的字段不会得到路由。例如，一个只列出和显示照片的 API 只需设置 `Index` 和 `Show`。

这些路由都是普通的路由，所以它们的处理器可以把照片作为[模型](#models-in-route-parameters)来查找。`model.FromRoute` 会按 `{photo}` 参数查找照片，或者返回一个以 `404` 响应的错误，而且你可以直接用模型本身来链接到该路由：

```go
// handlers/photos/photos.go
func Show(r *web.Request) *web.Response {
	photo, err := model.FromRoute[models.Photo](r, "photo")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(photo.Title)
}
```

```go
link, err := urls.Route(r, "photos.show", "photo", &photo) // http://localhost/photos/42
```

参数名是资源名称的单数形式，其中的连字符写作下划线。因此 `photos` 对应 `{photo}`，`blog-posts` 对应 `{blog_post}`，处理器通过 `r.PathValue("blog_post")` 读取它。如果你想用其他名称，请设置 `Parameter` 字段：

```go
route.Resource("categories", routing.Resource{
	Show:      categories.Show,
	Parameter: "slug",
})
```

要为资源添加前缀或中间件，请在某个[路由组](#route-groups)上注册该资源。

<a name="nested-resources"></a>
### 嵌套资源

有些资源只有放在另一个资源之内才有意义。例如，照片库中的每条评论都是发表在某张照片上的。你会在 `/photos/42/comments` 列出照片 42 的评论，在 `/photos/42/comments/7` 显示单条评论。要像这样嵌套资源，请把它注册在一个路由组上，该组以父资源的路径作为前缀，并带有一个[名称前缀](#route-name-prefixes)。这样评论的处理器就可以同时读取 `photo` 和 `comment` 两个参数：

```go
route.Prefix("/photos/{photo}").Name("photos.").Resource("comments", routing.Resource{
	Index: comments.Index, // GET /photos/{photo}/comments,命名为 photos.comments.index。
	Store: comments.Store,
	Show:  comments.Show, // GET /photos/{photo}/comments/{comment},命名为 photos.comments.show。
})
```

评论一旦存在，往往仅凭它自己的 ID 就足以找到它，而不需要在前面带上照片的 ID。如果你希望在这种情况下使用更短的 URI，可以把针对单条评论的动作注册为一个独立的资源。列出和保存评论的路由仍然留在照片之下，因为它们需要知道评论属于哪张照片：

```go
route.Prefix("/photos/{photo}").Name("photos.").Resource("comments", routing.Resource{
	Index: comments.Index, // GET /photos/{photo}/comments
	Store: comments.Store, // POST /photos/{photo}/comments
})

route.Resource("comments", routing.Resource{
	Show:    comments.Show,    // GET /comments/{comment}
	Update:  comments.Update,  // PUT /comments/{comment}
	Destroy: comments.Destroy, // DELETE /comments/{comment}
})
```

<a name="singleton-resources"></a>
### 单例资源

有些资源并不是一组事物的列表。每个用户有且只有一份个人资料，所以它的 URI 中不需要 ID：`/profile` 显示已登录用户的个人资料，`/profile/edit` 显示用于修改它的表单。要注册这样的资源，请调用 `Singleton`。单例资源可以拥有除 `Index` 之外的任何动作，因为它只有一个，没有什么可列出的：

```go
route.Singleton("profile", routing.Singleton{
	Show:   profile.Show,   // GET /profile,命名为 profile.show。
	Edit:   profile.Edit,   // GET /profile/edit
	Update: profile.Update, // PUT 或 PATCH /profile
})
```

单例资源也可以隶属于另一个资源。例如，每个用户在 `/users/{user}/avatar` 有一个头像：

```go
route.Prefix("/users/{user}").Name("users.").Singleton("avatar", routing.Singleton{
	Show:   avatars.Show, // GET /users/{user}/avatar,命名为 users.avatar.show。
	Update: avatars.Update,
})
```

<a name="resource-middleware"></a>
### 为部分动作添加中间件

有时只有资源的部分动作需要某个中间件。每个动作都是一个普通的路由，所以你可以通过一个路由器注册其中一些动作，再通过另一个路由器注册其余的动作。在这个示例中，任何已登录的用户都可以列出和查看照片，但只有[验证过邮箱地址](/go/docs/verification#requiring-a-verified-email)的用户才可以保存、修改或删除照片：

```go
signedIn := route.Middleware(auth.Authenticate{})

signedIn.Resource("photos", routing.Resource{
	Index: photos.Index,
	Show:  photos.Show,
})

signedIn.Middleware(auth.RequireVerifiedEmail{}).Resource("photos", routing.Resource{
	Store:   photos.Store,
	Update:  photos.Update,
	Destroy: photos.Destroy,
})
```

每个路由都保留它约定的路径和名称（例如 `photos.store`）。要让某些动作不运行路由组的某个中间件，请在 `Without` 返回的路由器上注册这些动作。

<a name="fallback-routes"></a>
## 回退路由

没有回退路由时，不匹配任何路由的请求会得到一个 `404` 页面。`Fallback` 方法可以定义一个路由来处理这些请求：

```go
route.Fallback(pages.NotFound)
```

新应用的 `routes/web.go` 以一个返回 `web.Abort(http.StatusNotFound)` 的回退路由结尾。`routes/web.go` 中的回退路由会像该文件中的其他路由一样运行 `web` 中间件组，因此未知的页面会渲染为你的 Inertia [错误页面](/go/docs/inertia#error-pages)。回退路由只处理它所在组的前缀之下的路径。例如，注册在 `route.Prefix("/v2")` 上的回退路由处理 `/v2` 下的未知路径，而 `routes/web.go` 末尾的回退路由处理其余的一切。

在请求到达你的回退路由之前，如果应用的 `public` 目录中有匹配的文件，Laravel 会先提供该文件。例如，对 `/robots.txt` 的请求会得到 `public/robots.txt`。

<a name="form-method-spoofing"></a>
## 表单方法伪造

HTML 表单只能发送 `GET` 和 `POST` 请求。要从表单调用 `PUT`、`PATCH` 或 `DELETE` 路由，请添加一个隐藏的 `_method` 字段。Laravel 会把该字段的值用作请求的方法。在视图中，`methodField` 会替你写出这个字段：

```html
<form action="/photos/7" method="POST">
    {{methodField "DELETE"}}
    {{csrfField}}

    <button>Delete photo</button>
</form>
```

在上传文件的表单中，请把 `_method` 字段放在文件输入框之前，因为 Laravel 只在请求体的开头查找该字段。[Inertia](/go/docs/inertia) 和其他 JavaScript 客户端发送的是真正的 `PUT`、`PATCH` 和 `DELETE` 请求，所以它们不需要 `_method`。

<a name="accessing-the-current-route"></a>
## 访问当前路由

有时处理器之外的代码需要知道匹配的是哪个路由，例如只对部分页面生效的[中间件](/go/docs/middleware)。路由中间件可以像处理器一样用 `r.PathValue` 读取域名参数或路径参数，当路由没有该参数时会得到 `""`：

```go
if account := r.PathValue("account"); account != "" {
	slog.InfoContext(r, "Serving an account page", "account", account)
}
```

`r.Route()` 返回与请求匹配的路由。它的字段保存着路由的名称、URI、域名、方法和处理器：

```go
current := r.Route()

current.Name    // "users.show"
current.URI     // "/users/{user}"
current.Handler // "app/handlers/users.Show"
```

要用一个或多个模式来检查路由的名称，请调用 `r.RouteIs`。模式中的 `*` 代表任意文本：

```go
if r.RouteIs("admin.*") {
	// ...
}
```

[全局中间件](/go/docs/middleware#global-middleware)在路由匹配之前运行，所以在那里 `r.Route()` 返回一个空路由。路由中间件和处理器则能看到匹配到的路由。

<a name="request-limits"></a>
## 请求限制

如果服务器接受任意大小的请求体，单个客户端就能占满它的内存或磁盘。所以 Laravel 会限制每个请求体，并在请求超出限制时以 `413 Content Too Large` 响应：

| 限制 | 默认值 | 限制的内容 |
| --- | --- | --- |
| `Body` | 2 MiB | JSON 或表单请求体的大小，外加一个累计的 JSON 键预算，为 `Body` 的十倍（默认 20 MiB）。 |
| `Uploads` | 16 MiB | multipart 请求体的大小，包括其中的文件。 |
| `Fields` | 1000 | JSON 请求体、表单请求体或查询字符串中的字段数量。 |
| `Files` | 20 | 请求体中的文件数量。 |

这些默认值适合大多数路由，但有些路由需要更大的空间，比如视频上传。在那个路由上调用 `Limits` 来提高它的限制，应用的其余部分则保持默认值。对于自行以流的方式读取请求体的路由，可以传入 `web.NoLimit` 来移除限制：

```go
import "go.laravel.com/web"

route.Post("/videos", videos.Store).Limits(web.Limits{Uploads: 512 << 20})
route.Post("/streams", streams.Ingest).Limits(web.Limits{Body: web.NoLimit})
```

你也可以在路由器上调用 `Limits`（`route.Prefix("/imports").Limits(...)`），以修改组内每个路由的限制。保持为零的字段会沿用路由原有的限制。要修改整个应用默认的字段数量和文件数量，请在 `.env` 文件中设置 `SERVER_MAX_INPUT_VARS` 和 `SERVER_MAX_FILE_UPLOADS`。

<a name="timeouts"></a>
## 超时

一个因慢查询而无限等待的处理器会一直占用一个连接，这样的处理器多了，就没有余地留给其他访问者了。所以每个路由有 30 秒的时间来作出响应。如果路由耗时更长，访问者会得到 `503 Service Unavailable`，同时 Laravel 会上报一个指明该路由的错误。

有些路由需要更多时间，比如生成大型报表的路由。在路由或路由组上调用 `Timeout` 可以修改它的超时时间。超时为零表示路由需要多久就可以运行多久：

```go
import "time"

route.Post("/reports", reports.Store).Timeout(2 * time.Minute)

exports := route.Prefix("/exports").Timeout(5 * time.Minute)
```

超时涵盖路由的中间件和处理器，但不包括发送响应的过程，所以[流式响应](/go/docs/responses#streamed-responses)或大文件下载可以在超时之后继续进行。

> [!WARNING]
> 到达截止时间时，Laravel 会响应访问者并取消[请求的上下文](/go/docs/context#when-a-request-ends)，但它无法停止你的处理器。请把 `r` 传给每一次查询和 HTTP 调用，这样它们的工作也会随之停止。

<a name="cors"></a>
## CORS

当另一个源上的 JavaScript 调用你的应用时，例如 `app.example.com` 上的单页应用调用你的 API，浏览器会先询问你是否允许这样做。Laravel 的 `HandleCORS` 中间件会替你响应这些跨源资源共享（CORS）请求。默认情况下，任何源都可以调用 `/api` 下的路径，但不能调用其他路径。

要修改谁可以调用你的应用，请在 `bootstrap/app.go` 的 `Middleware` 选项中替换这个中间件。下面这个示例只允许 `https://app.example.com`，允许它的请求携带 Cookie，并让浏览器把这个答复记住一小时：

```go
import (
	"time"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.HandleCORS{
		Paths:            []string{"api/*"},
		AllowedOrigins:   []string{"https://app.example.com"},
		AllowCredentials: true,
		MaxAge:           time.Hour,
	})
},
```

以下是 `HandleCORS` 接受的设置：

| 字段 | 允许的内容 | 为空时 |
| --- | --- | --- |
| `Paths` | 会响应其他源的路径，其中 `*` 代表任意文本 | `api/*` |
| `AllowedOrigins` | 可以调用你的应用的源（例如 `https://*.example.com`）| 所有源，除非你设置了 `AllowedOriginPatterns` |
| `AllowedOriginPatterns` | 用于匹配其他可以调用你的应用的源的正则表达式 | 无 |
| `AllowedMethods` | 其他源可以使用的方法 | 所有方法 |
| `AllowedHeaders` | 其他源可以发送的请求头 | 所有请求头 |
| `ExposedHeaders` | 它们的 JavaScript 可以读取的响应头 | 无 |
| `MaxAge` | 浏览器可以把预检请求的答复记住多久 | 浏览器的默认值 |
| `AllowCredentials` | 请求是否可以携带访问者的 Cookie | `false` |

当你需要允许的源遵循某种 `*` 无法表达的模式时（比如每个拉取请求的预览部署 `https://pr-42.preview.example.com`），请在 `AllowedOriginPatterns` 中为它们列出一个正则表达式。只要表达式匹配源的任意一部分，Laravel 就会允许该源，所以请让表达式以 `^` 开头、以 `$` 结尾，以匹配整个源：

```go
m.Replace(middleware.HandleCORS{
	AllowedOrigins: []string{"https://app.example.com"},
	AllowedOriginPatterns: []*regexp.Regexp{
		regexp.MustCompile(`^https://pr-\d+\.preview\.example\.com$`),
	},
})
```

如果你设置了 `AllowCredentials`，请同时在 `AllowedOrigins` 或 `AllowedOriginPatterns` 中列出你信任的源。否则，任何网站都可以以已登录访问者的身份调用你的应用。

<a name="the-health-route"></a>
## 健康检查路由

负载均衡器、容器平台和可用性监控服务在向你的应用发送流量之前，会先询问它是否正常运行。新应用在 `/up` 上响应它们，这个路径由 `bootstrap/app.go` 中的 `Health` 选项设置：

```go
Routes: laravel.Routes{
	Web:    routes.Web,
	Health: "/up",
},
```

健康检查路由会在任何中间件运行之前就以 `200` 响应 `GET` 请求，因此健康检查不需要 Session，并且在任何主机上都能工作。如果你不想要健康检查路由，把 `Health` 留空即可。
