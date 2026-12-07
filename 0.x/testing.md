# 测试

- [简介](#introduction)
- [编写测试](#writing-tests)
    - [运行测试](#running-tests)
- [配置你的测试](#configuring-your-tests)
- [发起请求](#making-requests)
    - [命名路由](#named-routes)
    - [自定义请求头](#customizing-request-headers)
    - [发送输入](#sending-input)
    - [上传文件](#uploading-files)
    - [Cookie 与 Session](#cookies-and-sessions)
    - [以某个用户的身份操作](#acting-as-a-user)
    - [跟随重定向](#following-redirects)
    - [重定向回上一页](#redirecting-back)
- [可用断言](#available-assertions)
    - [状态断言](#status-assertions)
    - [重定向断言](#redirect-assertions)
    - [响应头与下载断言](#header-and-download-assertions)
    - [内容断言](#content-assertions)
    - [验证断言](#validation-assertions)
    - [直接检查响应](#inspecting-responses-directly)
- [测试 JSON API](#testing-json-apis)
    - [流式 JSON 断言](#fluent-json-assertions)
- [测试 Inertia 页面](#testing-inertia-pages)
- [测试视图](#testing-views)
- [测试 Head 元数据](#testing-head-metadata)
- [测试错误](#testing-errors)
- [测试数据库](#testing-the-database)
    - [刷新数据库](#refreshing-the-database)
    - [填充数据库](#seeding-the-database)
    - [数据库断言](#database-assertions)
- [Fake](#fakes)
- [替换依赖](#replacing-dependencies)
- [时间旅行](#time-travel)
- [直接调用你的代码](#calling-your-code-directly)
- [测试控制台命令](#testing-console-commands)

<a name="introduction"></a>
## 简介

Laravel 在构建时就考虑到了测试。你无需启动服务器，就可以让 HTTP 请求经过应用的中间件、路由和处理器，然后用几行代码检查响应：

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestTheWelcomePageRenders(t *testing.T) {
	client := tests.New(t)

	client.Get("/").AssertOK()
}
```

在这个测试中，`tests.New` 构建你的应用并返回一个它的客户端。`Get` 发送一个 `GET` 请求，让它经过你的中间件、路由和错误处理，就像来自浏览器的请求那样，`AssertOK` 则检查状态码是否为 `200`。你的大多数测试都应该像这个一样，因为发送请求的测试会把你的路由、中间件和处理器放在一起检查。

当处理器启动了[后台工作](/go/docs/context#background-work)时，请求会在该工作完成后才返回，因此测试可以检查这项工作做了什么。

<a name="writing-tests"></a>
## 编写测试

Laravel 测试就是普通的 Go 测试，因此你可以用已经在用的工具运行它们。测试是一个名称以 `Test` 开头的函数，位于一个名称以 `_test.go` 结尾的文件中。

应用的测试位于 `tests/feature` 目录下的 `feature_test` 包中。新应用自带 `tests/feature/welcome_test.go`，它会检查欢迎页面。请在它旁边为应用的每个部分添加一个文件（例如为文章添加 `posts_test.go`）。每个测试都用 `tests.New` 构建你的应用，该函数定义在 `tests/tests.go` 中：

```go
package tests

import (
	"testing"

	"go.laravel.com/laraveltest"

	"app/bootstrap"
)

func New(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	with = append([]laraveltest.Option{
		laraveltest.Env(map[string]string{
			"APP_ENV":              "testing",
			"APP_DEBUG":            "true",
			"BCRYPT_ROUNDS":        "4",
			"BROADCAST_CONNECTION": "discard",
			"CACHE_STORE":          "memory",
			"FEATURE_STORE":        "memory",
			"INERTIA_SSR":          "false",
			"MAIL_MAILER":          "log",
			"OTEL_SDK_DISABLED":    "true",
			"QUEUE_CONNECTION":     "sync",
			"SESSION_DRIVER":       "memory",
			"SMS_SENDER":           "log",
			"WORKFLOW_STORE":       "memory",
		}),
		laraveltest.RefreshDatabase,
	}, with...)

	return laraveltest.New(t, bootstrap.Options(), with...)
}
```

`laraveltest.New` 会像 `main.go` 那样，根据 [`bootstrap.Options`](/go/docs/structure#configuring-your-application) 构建应用，其中包括你的[服务](/go/docs/services)。`with` 中的每个选项都会为单个测试修改应用（例如 [`laraveltest.FakeDisk("public")`](/go/docs/filesystem#testing)）。应用的 `tests.New` 添加了 [`RefreshDatabase`](#refreshing-the-database)，因此每个测试都有自己的数据库。请把每个测试都需要的东西放在 `tests.New` 中，这样每个测试只需写出它要修改的部分。针对任务（job）、监听器和命令的测试同样使用 `tests.New`，因此它们也应该放在 `tests/feature` 中。

只计算一个值的代码（例如为订单计价的函数）不需要应用。请在代码旁边、同一个包中用普通的 Go 测试来测试它：

```go
package orders

import "testing"

func TestShippingIsFreeOverFiftyDollars(t *testing.T) {
	if got := Shipping(Order{Subtotal: 6000}); got != 0 {
		t.Errorf("shipping was %d, want 0", got)
	}
}
```

当断言失败时，它会在测试上报告失败，并给出它期望的内容和实际得到的响应，然后测试继续执行。每个断言都返回响应，因此你可以链式调用它们：

```go
client.Get("/").AssertOK().AssertSee("Laravel").AssertHeader("Content-Type", "text/html; charset=utf-8")
```

每次调用 `tests.New` 都会构建一个新的应用，它拥有自己的服务、时钟、Session 和配置，因此一个测试无法改变另一个测试所看到的内容，并且测试可以通过 `t.Parallel()` 并行运行。

<a name="running-tests"></a>
### 运行测试

使用 Go 的测试运行器运行你的测试。要只运行其中一部分，请指定包并传入一个匹配其名称片段的模式：

```shell
go test ./...

go test ./tests/feature -run Invitations
```

被测应用会把日志输出到测试中，因此失败的测试会显示它发送的每个请求以及应用报告的每个错误。传入 `-v` 也可以看到通过的测试的日志。在 CI 服务器上，请添加 `-race` 以便用 Go 的竞态检测器运行测试，它能找出未加锁就共享数据的处理器。

<a name="configuring-your-tests"></a>
## 配置你的测试

`laraveltest.New` 会读取你的 `.env` 文件（在 shell 中设置的变量优先），把 `APP_ENV` 设置为 `testing`，并应用 `tests/tests.go` 中通过 `laraveltest.Env` 传入的覆盖值。`.env` 中任何没有被 `tests/tests.go` 覆盖的变量，包括 `DATABASE_URL` 或你的应用自己的 API 密钥，都会照常生效。

如果 `.env` 中的某个变量缺失或为空（例如 CI 中没有 `.env` 文件时的 `APP_KEY`），`laraveltest.New` 会填入一个新的 `APP_KEY`，以及与 `tests/tests.go` 所设置的相同的快速内存回退值，这样你的测试仍然可以运行。

要为每个测试修改某个变量，请在 `tests/tests.go` 的 `laraveltest.Env` 中添加或编辑一项。要让 `.env` 中的值生效而不是被 `tests/tests.go` 中的覆盖值取代（例如针对 `.env` 中配置的 Redis 缓存进行测试），请从 `tests/tests.go` 中移除那一项。

你也可以在项目根目录创建一个 `.env.testing` 文件。当 `.env.testing` 存在时，`laraveltest.New` 会读取它而不是 `.env`，并且 `tests/tests.go` 中的覆盖值仍然会叠加在它之上。

要为单个测试覆盖某个变量，请把 `laraveltest.Env` 传给 `tests.New`。后面的 `laraveltest.Env` 选项会叠加在前面的之上，它们既配置 Laravel 的设置，也配置你的[服务](/go/docs/services)和[包](/go/docs/packages#testing-packages)所读取的设置。例如，下面这个测试在关闭调试模式的情况下检查一个页面，就像生产环境那样：

```go
func TestErrorsHideTheirDetailsInProduction(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"APP_DEBUG": "false",
	}))

	client.Get("/reports/broken").AssertStatus(500).AssertDontSee("connection refused")
}
```

同一个选项也可以设置你自己的服务在 `services.New` 中从 `env` 读取的变量：

```go
func TestPricesAreShownInEuros(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"BILLING_CURRENCY": "eur",
	}))

	client.Get("/pricing").AssertSee("€")
}
```

传入空字符串（`"STRIPE_KEY": ""`）可以为单个测试清除从 `.env` 继承来的变量。

<a name="making-requests"></a>
## 发起请求

客户端为每种 HTTP 方法都提供了一个方法。每个方法接收一个路径（可以包含查询字符串），并返回一个 `*webtest.Response` 以便链式调用[断言](#available-assertions)：

```go
func TestPostsAreListed(t *testing.T) {
	client := tests.New(t)

	client.Get("/posts?page=2").AssertOK().AssertSee("Posts")
}
```

`Post`、`Put` 和 `Patch` 接收要发送的表单，`Delete` 和 `Head` 只接收路径。客户端会随每个请求发送 `Sec-Fetch-Site: same-origin`，就像浏览器对你自己的页面所做的那样，因此它的请求无需令牌就能通过 [CSRF 保护](/go/docs/csrf)。

<a name="named-routes"></a>
### 命名路由

为了避免硬编码路由器已经命名的路径，请用 `client.Route`、`client.SignedRoute` 和 `client.TemporarySignedRoute` 构建 URL。如果路由名称或参数无效，它们都会让测试失败：

```go
post := client.Create(factories.Post)

client.Get(client.Route("posts.show", "post", &post)).AssertOK()

link := client.TemporarySignedRoute("invitations.accept", time.Hour, "invitation", invitation.ID)
client.Get(link).AssertOK()
```

<a name="customizing-request-headers"></a>
### 自定义请求头

`WithHeader` 返回一个会随每个请求发送某个请求头的客户端：

```go
client.WithHeader("Accept-Language", "fr").Get("/").AssertSee("Bienvenue")
```

要用 bearer 令牌认证 API 请求，请调用 `WithToken`，它会设置 `Authorization` 请求头：

```go
client.WithToken("test-token").GetJSON("/api/user").AssertOK()
```

`WithHeader` 或 `WithToken` 返回的客户端与派生出它的客户端共享 Cookie，因此你可以只为单个请求添加请求头而不丢失 Session。

请求来自地址 `192.0.2.1`。要从其他 IP 地址发送请求，例如在测试[受信任代理](/go/docs/middleware#trusting-proxies)或[限流](/go/docs/rate-limiting#testing)时，请使用 `WithIP`：

```go
client.WithIP("203.0.113.7").Post("/login", nil).AssertRedirect("/login")
```

<a name="sending-input"></a>
### 发送输入

`Post`、`Put` 和 `Patch` 会像浏览器提交表单那样发送一个表单，因此验证失败的表单会带着错误重定向回去。表单是一个 `url.Values`，即标准库中表示表单字段的类型，传入 `nil` 则不发送任何输入。如果要向 API 发送 JSON，请使用 `PostJSON`、`PutJSON` 或 `PatchJSON`，[测试 JSON API](#testing-json-apis) 一节对此有介绍：

```go
func TestUsersCanSignUp(t *testing.T) {
	client := tests.New(t)

	client.Post("/sign-up", url.Values{
		"name":                  {"Taylor"},
		"email":                 {"taylor@laravel.com"},
		"password":              {"secret123"},
		"password_confirmation": {"secret123"},
	}).AssertRedirect("/dashboard")

	client.PostJSON("/api/users", map[string]any{"name": "Abigail", "email": "abigail@laravel.com"}).
		AssertCreated()
}
```

要原封不动地发送你写好的原始请求体（例如带签名的 webhook 载荷），请使用 `PostBody`、`PutBody` 或 `PatchBody`，并传入内容类型和字节：

```go
client.WithHeader("Stripe-Signature", signature).
	PostBody("/webhooks/stripe", "application/json", []byte(`{"type": "invoice.paid"}`)).
	AssertOK()
```

对于其他任何 HTTP 方法或自定义的请求设置，请用 `httptest.NewRequest` 构建一个 `*http.Request`，并用 `Do` 发送它：

```go
request := httptest.NewRequest("POST", "/webhooks/stripe", strings.NewReader(`{"type": "invoice.paid"}`))
request.Header.Set("Content-Type", "application/json")

client.Do(request).AssertOK()
```

<a name="uploading-files"></a>
### 上传文件

要测试文件上传，请调用 `Upload`，它会在一个 `POST` 请求中发送一个 multipart 表单，其中包含你提供的字段和文件。`webtest.File` 指定表单字段、文件名和文件内容，内容可以从 `testdata` 目录中的夹具文件读取：

```go
png, err := os.ReadFile("testdata/avatar.png")
if err != nil {
	t.Fatal(err)
}

client.Upload("/profile/avatar", url.Values{"caption": {"Me"}}, webtest.File{
	Field:   "avatar",
	Name:    "avatar.png",
	Content: png,
}).AssertRedirect("/profile")
```

要测试大小限制或图片上传，而又不想在仓库中保留夹具文件，请使用 `webtest.FakeFile(field, name, kilobytes)`，它会生成一个指定大小的文件，或者使用 `webtest.FakeImage(field, name, width, height)`，它会生成一张指定尺寸的有效 PNG：

```go
client.Upload("/profile/avatar", nil, webtest.FakeImage("avatar", "avatar.png", 640, 480)).
	AssertRedirect("/profile")

client.Upload("/documents", nil, webtest.FakeFile("document", "report.pdf", 6000)).
	AssertInvalid("document")
```

由于 `FakeFile` 用零填充文件，检查文件内容的验证规则（`rule.Image` 和 `rule.Mimes`）会拒绝它。

<a name="cookies-and-sessions"></a>
### Cookie 与 Session

客户端会保留它收到的 Cookie，并在之后的请求中发送它们，就像浏览器那样。因此一个测试可以跟随一位访客跨越多个请求，Session 会从一个请求延续到下一个请求：

```go
func TestTheCartRemembersItsItems(t *testing.T) {
	client := tests.New(t)

	client.Post("/cart", url.Values{"product": {"42"}}).AssertRedirect("/cart")

	client.Get("/cart").AssertOK().AssertSee("1 item")
}
```

每个测试开始时都没有 Session。要以一个已经带有数据的 Session 开始（例如之前某个页面存储的优惠券），请调用 `WithSession`。然后使用 `AssertSessionHas` 和 `AssertSessionMissing` 检查处理器存储或[闪存](/go/docs/session#flash-data)了什么：

```go
client.WithSession(map[string]any{"coupon": "WELCOME10"}).
	Post("/checkout", nil).
	AssertRedirect("/orders").
	AssertSessionHas("status", "Order placed!").
	AssertSessionMissing("coupon")
```

Session 键可以使用点号表示法（`settings.theme`）。使用 `AssertSessionPresent` 只检查某个键是否有值，或者使用 `AssertSessionWhere` 用你自己的函数检查该值，函数的参数类型就是读取该值时使用的类型：

```go
client.Post("/cart", url.Values{"product": {"7"}}).
	AssertSessionPresent("cart").
	AssertSessionWhere("cart", func(cart []int) bool { return slices.Contains(cart, 7) })
```

Session 断言只对运行了 Session 中间件的路由有效，例如 `routes/web.go` 中的路由。

要发送你自己的 Cookie，请用它的明文值调用 `WithCookie`，即使该路由会[加密其 Cookie](/go/docs/cookies#cookies-and-encryption) 也是如此。在响应上，`AssertCookie` 检查应用所设置的、加密之前的 Cookie 值，`AssertCookieExpired` 检查响应是否移除了某个 Cookie。`AssertCookiePresent` 和 `AssertCookieMissing` 检查响应是否设置了某个 Cookie：

```go
client.WithCookie("theme", "dark").Get("/").AssertSee("dark")

client.Post("/theme", url.Values{"theme": {"dark"}}).AssertCookie("theme", "dark")

client.Post("/tour/dismiss", nil).AssertCookieExpired("tour")
```

一个客户端相当于一个浏览器。你通过 `WithHeader`、`WithCookie`、`From` 或 `ActingAs` 从它派生出的每个客户端都共享它的 Cookie，因而也共享它的 Session。要跟随第二位访客，或者同一用户的第二台设备，请调用 `NewBrowser`。它返回同一个应用的客户端，拥有相同的数据库、时钟和 fake，但有自己的 Cookie 罐。例如，下面这个测试检查修改密码会让用户在其他设备上退出登录：

```go
func TestChangingThePasswordLogsOutOtherDevices(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.User, func(u *models.User) { u.Email = "taylor@laravel.com" })
	login := url.Values{"email": {"taylor@laravel.com"}, "password": {"password"}}

	laptop := client
	laptop.Post("/login", login).AssertAuthenticated()
	phone := client.NewBrowser()
	phone.Post("/login", login).AssertAuthenticated()

	laptop.Put("/settings/password", url.Values{
		"current_password":      {"password"},
		"password":              {"new-password"},
		"password_confirmation": {"new-password"},
	}).AssertValid()

	laptop.Get("/dashboard").AssertOK()
	phone.Get("/dashboard").AssertRedirect("/login")
}
```

再次调用 `tests.New` 并不会给你第二个浏览器。它会构建一个独立的应用，拥有自己的加密密钥、数据库事务和时钟。

<a name="acting-as-a-user"></a>
### 以某个用户的身份操作

应用的大多数页面是给已登录用户使用的，例如仪表盘。要以某个用户的身份发送请求，请用[工厂](/go/docs/factories)创建一个用户并把它传给 `ActingAs`，它会返回一个以该用户身份发送请求的客户端：

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/tests"
)

func TestUsersSeeTheirDashboard(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.ActingAs(&user).Get("/dashboard").AssertOK()
}
```

要在登录、注册或退出登录请求之后检查当前登录的是谁，请使用 `AssertAuthenticated`、`AssertAuthenticatedAs(&user)` 或 `AssertGuest`。它们读取的是请求留下的 Session，因此用 `ActingAs` 发送的请求会被算作访客的请求，除非你的处理器让该用户登录。由工厂创建的用户的密码是 `password`：

```go
client.Post("/login", url.Values{"email": {user.Email}, "password": {"password"}}).
	AssertRedirect("/dashboard").
	AssertAuthenticatedAs(&user)

client.NewBrowser().Post("/login", url.Values{"email": {user.Email}, "password": {"wrong"}}).
	AssertGuest()
```

要了解更多信息，请查看认证指南中关于[测试](/go/docs/authentication#testing)的章节。

<a name="following-redirects"></a>
### 跟随重定向

表单通常以重定向作为应答，访客看到的是重定向所指向的页面。客户端会像浏览器那样跟随每个重定向：它带着收到的 Cookie 发送一个 `GET` 请求，因此一个请求就能检查这两个步骤。`AssertRedirect` 检查你发送的请求重定向到了哪里，它之后的断言则检查访客最终到达的页面，包括其中的[闪存消息](/go/docs/session#flash-data)：

```go
client.Post("/posts", url.Values{"title": {"Hello"}}).
	AssertRedirect("/posts").
	AssertOK().
	AssertSee("Post created!")
```

验证断言和 Session 断言读取的是你发送的请求留下的 Session，也就是客户端跟随重定向之前的状态，因此它们仍然能看到该请求闪存的错误和数据。

客户端会在遇到指向其他站点的重定向（例如支付服务商的结账页面）时停下，并返回该重定向，供你用 `AssertRedirect` 检查。要检查重定向本身的状态或响应头，请用 `WithoutRedirects` 发送请求：

```go
client.WithoutRedirects().Post("/posts", url.Values{"title": {"Hello"}}).
	AssertFound().
	AssertHeader("Location", "/posts")
```

<a name="redirecting-back"></a>
### 重定向回上一页

验证失败的表单会把浏览器送回它来自的页面，并闪存错误以及它所发送的输入。请用 `From` 告诉测试客户端请求来自哪个页面，然后用 `AssertRedirectBackWithErrors` 检查重定向：

```go
func TestSignUpsNeedAValidEmail(t *testing.T) {
	client := tests.New(t)

	form := url.Values{"name": {"Taylor"}, "email": {"taylor"}, "password": {"secret123"}}

	client.From("/sign-up").Post("/sign-up", form).
		AssertRedirectBackWithErrors("email").
		AssertSessionHasInput("email", "taylor").
		AssertSessionMissingInput("password")
}
```

`From` 会设置请求的 `Referer` 请求头。`AssertRedirectBack` 只检查重定向，`AssertRedirectBackWithoutErrors` 还会检查验证是否通过。`AssertSessionHasInput` 检查下一个页面的表单所显示的[旧输入](/go/docs/validation#errors-and-old-input)，而密码字段永远不会被闪存。

<a name="available-assertions"></a>
## 可用断言

响应上的每个断言都返回该响应，因此你可以把多个检查链在一起。除了下面的断言之外，还有专门的章节介绍 [Cookie 与 Session](#cookies-and-sessions)、[认证](#acting-as-a-user)、[JSON](#testing-json-apis)、[Inertia](#testing-inertia-pages)、[视图](#testing-views)、[Head 元数据](#testing-head-metadata)和[错误](#testing-errors)。

<a name="status-assertions"></a>
### 状态断言

使用 `AssertStatus` 并传入状态码，或者调用针对常见 HTTP 状态的具名断言之一：

```go
client.Get("/posts").AssertOK()
client.PostJSON("/api/posts", map[string]any{"title": "Hello"}).AssertCreated()
client.Delete("/api/posts/1").AssertNoContent()
client.Get("/missing").AssertNotFound()
client.Get("/custom").AssertStatus(http.StatusTeapot)
```

| 断言 | 断言内容 |
| --- | --- |
| `AssertStatus(status)` | 确切的状态码 |
| `AssertOK()`，`AssertCreated()`，`AssertAccepted()`，`AssertNoContent()` | `200`、`201`、`202`，或者带空响应体的 `204` |
| `AssertSuccessful()`，`AssertClientError()`，`AssertServerError()` | 任意 `2xx`、`4xx` 或 `5xx` 状态 |
| `AssertBadRequest()`，`AssertUnauthorized()`，`AssertPaymentRequired()`，`AssertForbidden()`，`AssertNotFound()` | `400`、`401`、`402`、`403` 或 `404` |
| `AssertMethodNotAllowed()`，`AssertNotAcceptable()`，`AssertRequestTimeout()`，`AssertConflict()`，`AssertGone()` | `405`、`406`、`408`、`409` 或 `410` |
| `AssertUnsupportedMediaType()`，`AssertUnprocessable()`，`AssertFailedDependency()`，`AssertTooManyRequests()` | `415`、`422`、`424` 或 `429` |
| `AssertInternalServerError()`，`AssertServiceUnavailable()` | `500` 或 `503` |

<a name="redirect-assertions"></a>
### 重定向断言

要检查请求重定向到了哪里，请把路径或 URL 传给 `AssertRedirect`。要检查它是否重定向到了某个命名路由，请使用 `AssertRedirectToRoute` 并传入路由的名称和参数，传法与 [`urls.Route`](/go/docs/urls) 相同。`AssertRedirectToSignedRoute` 还会检查该 URL 是否带有有效且未过期的[签名](/go/docs/urls#signed-urls)：

```go
client.Post("/posts", url.Values{"title": {"Hello"}}).AssertRedirect("/posts")

client.Post("/orders", url.Values{"plan": {"pro"}}).AssertRedirectToRoute("orders.show", "order", 1)

client.Post("/invitations", url.Values{"email": {"abigail@laravel.com"}}).
	AssertRedirectToSignedRoute("invitations.accept", "invitation", 7)
```

| 断言 | 断言内容 |
| --- | --- |
| `AssertRedirect(location)`，`AssertRedirectContains(text)` | 你发送的请求重定向到了该路径或 URL，或者重定向到了一个包含该文本的位置 |
| `AssertRedirectToRoute(name, params...)` | 重定向到了该命名路由 |
| `AssertRedirectToSignedRoute(name, params...)` | 重定向到了该命名路由的一个有效[签名 URL](/go/docs/urls#signed-urls) |
| `AssertRedirectBack()`，`AssertRedirectBackWithErrors(fields...)`，`AssertRedirectBackWithoutErrors()` | 重定向回了请求[来自](#redirecting-back)的页面 |
| `AssertMovedPermanently()`，`AssertFound()`，`AssertNotModified()`，`AssertTemporaryRedirect()`，`AssertPermanentRedirect()` | `301`、`302`、`304`、`307` 或 `308`，只有在[不跟随重定向](#following-redirects)时才能看到 |

<a name="header-and-download-assertions"></a>
### 响应头与下载断言

要检查响应的响应头，或者检查响应是否下载了文件，请使用响应头断言和下载断言：

```go
client.Get("/api/posts").
	AssertHeader("X-Request-Id", "req_123").
	AssertHeaderContains("Cache-Control", "no-store").
	AssertHeaderPresent("ETag").
	AssertHeaderMissing("X-Powered-By")

client.Get("/invoices/1/download").AssertOK().AssertDownload("invoice-1.pdf")
```

| 断言 | 断言内容 |
| --- | --- |
| `AssertHeader(key, value)`，`AssertHeaderContains(key, text)` | 响应头的确切值，或其中的一部分 |
| `AssertHeaderPresent(key)`，`AssertHeaderMissing(key)` | 响应带有该响应头，或者没有 |
| `AssertDownload(name)` | 响应下载了一个具有该名称的文件 |

<a name="content-assertions"></a>
### 内容断言

要检查响应体中的文本或 HTML，请使用内容断言：

```go
client.Get("/posts").
	AssertOK().
	AssertSee("Taylor's Post").
	AssertDontSee("Draft Post").
	AssertSeeInOrder("First Post", "Second Post").
	AssertSeeHTML("<h1>Posts</h1>")
```

| 断言 | 断言内容 |
| --- | --- |
| `AssertSee(text)`，`AssertDontSee(text)` | 响应体包含该文本（或不包含），无论是原样书写的形式还是经模板转义后的形式 |
| `AssertSeeInOrder(texts...)` | 响应体按顺序包含这些文本 |
| `AssertSeeHTML(markup)`，`AssertDontSeeHTML(markup)` | 响应体包含与书写完全一致的标记，或者不包含 |

<a name="validation-assertions"></a>
### 验证断言

要检查哪些字段未通过或通过了验证，请使用验证断言。它们从 `422` JSON 响应中读取错误，或者在表单被送回时从 Session 中读取：

```go
client.Post("/sign-up", url.Values{"name": {"Taylor"}, "email": {"not-an-email"}}).
	AssertInvalid("email", "password").
	AssertValid("name").
	AssertInvalidMessage("email", "valid email")

client.Post("/settings/password", url.Values{"password": {"short"}}).
	AssertInvalidIn("password", "password")
```

| 断言 | 断言内容 |
| --- | --- |
| `AssertInvalid(fields...)` | 验证失败，并且每个字段都有一个错误 |
| `AssertValid(fields...)` | 这些字段都没有错误；不传字段时，表示验证通过 |
| `AssertInvalidMessage(field, text)` | 该字段的某条错误消息包含该文本 |
| `AssertInvalidIn(bag, fields...)`，`AssertInvalidMessageIn(bag, field, text)`，`AssertValidIn(bag, fields...)` | 同样的检查，用于把错误放在[命名错误包](/go/docs/validation#pages-with-several-forms)中的表单 |

<a name="inspecting-responses-directly"></a>
### 直接检查响应

对于没有断言能覆盖的检查，请读取响应的 `Status`、`Header` 和 `Body` 字段，并用 `t.Errorf` 报告，就像在任何 Go 测试中那样。`Cookie(name)` 返回响应设置的某个 Cookie，其中保存着解密后的值；`JSON[T]()` 把响应体解码为类型 `T` 的值。`Request` 字段保存着应用所看到的请求，包括是哪个路由作出了应答：

```go
res := client.Get("/users/7").AssertOK()

if name := res.Request.Route().Name; name != "users.show" {
	t.Errorf("the route was %q", name)
}

t.Log(res.Body)
```

Go 只有在测试失败时，或者在你给 `go test` 传入 `-v` 时，才会显示测试记录的日志。

<a name="testing-json-apis"></a>
## 测试 JSON API

`GetJSON` 发送一个要求返回 JSON 的 `GET` 请求。`PostJSON`、`PutJSON` 和 `PatchJSON` 也是如此，并且会把你提供的值（例如结构体或 map）作为 JSON 请求体发送。`DeleteJSON` 发送一个要求返回 JSON 的 `DELETE` 请求，可以带一个可选的 JSON 请求体。

`AssertJSON` 检查响应体是否包含某个值。请按照结构一路写到你关心的字段，Laravel 会忽略对象中你没有提到的键（`id`、`email` 或 `meta`），以及列表中排在你给出的项之后的项。列表的项从第一项开始按顺序比较。例如，如果 `/api/users` 返回：

```json
{
	"data": [
		{ "id": 1, "name": "Taylor", "email": "taylor@laravel.com" },
		{ "id": 2, "name": "Abigail", "email": "abigail@laravel.com" }
	],
	"meta": { "total": 2 }
}
```

你只需要给出想要检查的键：

```go
func TestUsersAreListed(t *testing.T) {
	client := tests.New(t)

	client.GetJSON("/api/users").AssertOK().AssertJSON(map[string]any{
		"data": []any{
			map[string]any{"name": "Taylor"},
			map[string]any{"name": "Abigail"},
		},
	})
}
```

当断言失败时，失败信息会指出 JSON 第一处不同的位置（例如 `data.1.name`）。

要按点号路径检查单个值，请调用 `AssertJSONPath`。路径的各段是对象的键和列表的索引，因此 `data.0.name` 读取第一个用户的名字。要统计列表或对象的项数，请使用 `AssertJSONCount`，其中路径 `""` 统计的是响应体本身：

```go
client.GetJSON("/api/users").
	AssertJSONPath("data.0.name", "Taylor").
	AssertJSONCount("data", 2)
```

要用你自己的代码检查某个值，请把一个函数传给 `AssertJSONPathWhere`，函数的参数类型就是读取该值时使用的类型。要检查某个路径没有值，请使用 `AssertJSONMissingPath`：

```go
client.GetJSON("/api/users").
	AssertJSONPathWhere("meta.total", func(total int) bool { return total >= 2 }).
	AssertJSONMissingPath("data.0.password")
```

要匹配整个响应体，不允许有其他键或项，请使用 `AssertExactJSON`，或者使用 `AssertSimilarJSON` 以接受任意顺序的列表。

`AssertJSON` 从响应体的顶层开始匹配，而 `AssertJSONFragment` 检查某个对象是否出现在响应体中的任何位置（例如列表中的某个用户），`AssertJSONMissing` 则检查它没有出现在任何位置：

```go
client.GetJSON("/api/users").
	AssertJSONFragment(map[string]any{"name": "Taylor", "role": "admin"}).
	AssertJSONMissing(map[string]any{"name": "Jess"})
```

要检查响应体的键和嵌套结构而不限定其值，请使用 `AssertJSONStructure`。列表给出必需的键，map 给出每个键的值的结构，键 `*` 给出列表中每一项的结构：

```go
client.GetJSON("/api/users").AssertJSONStructure(map[string]any{
	"data": map[string]any{"*": []any{"id", "name", map[string]any{"team": []any{"id", "name"}}}},
	"meta": []any{"total"},
})
```

如果结构中没有提到的键也应该让测试失败，请使用 `AssertExactJSONStructure`。

要把响应体当作你自己的类型来处理，请用 `JSON[T]()` 解码它，当响应体不是该类型的有效 JSON 时它会让测试失败。字段只匹配与其名称完全一致的键，因此请为每个字段添加 `json` 标签：

```go
type usersResponse struct {
	Data []struct {
		Name string `json:"name"`
	} `json:"data"`
}

body := client.GetJSON("/api/users").AssertOK().JSON[usersResponse]()
```

<a name="fluent-json-assertions"></a>
### 流式 JSON 断言

API 响应有可能开始发送一个没有人打算发送的字段，例如添加到模型上的某个敏感列。`AssertJSONMatches` 把响应体以 `*webtest.JSON` 的形式传给你的函数，如果响应体中有任何键未被检查就会失败，除非你用 `Etc` 允许其余的键：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/webtest"

	"app/tests"
)

func TestUsersAreShownWithoutTheirPassword(t *testing.T) {
	client := tests.New(t)

	client.GetJSON("/api/users/1").AssertJSONMatches(func(j *webtest.JSON) {
		j.Equals("id", 1).
			Equals("name", "Taylor").
			Missing("password").
			Scope("team", func(team *webtest.JSON) { team.Has("id").Etc() })
	})
}
```

使用 `Scope` 检查某个路径处的对象或列表，函数内部的路径从该处开始；使用 `First` 检查列表的第一项；使用 `Each` 检查每一项；使用 `Etc` 允许你没有检查的键：

```go
client.GetJSON("/api/users").AssertJSONMatches(func(j *webtest.JSON) {
	j.Count("data", 2).
		First("data", func(user *webtest.JSON) { user.Equals("name", "Taylor").Etc() }).
		Each("data", func(user *webtest.JSON) {
			user.Where("id", func(id int) bool { return id > 0 }).Missing("password").Etc()
		}).
		Etc()
})
```

| 方法 | 断言内容 |
| --- | --- |
| `Has(path)`，`HasAny(paths...)`，`Missing(path)` | 某个路径有值、多个路径中有一个有值，或者该路径没有值 |
| `Equals(path, want)` | 某个路径处的值 |
| `Where(path, check)` | 某个路径处的值通过你的检查，该值按函数的参数类型读取 |
| `Contains(path, item)` | 列表或对象包含该项 |
| `Count(path, n)`，`CountBetween(path, least, most)` | 列表或对象有多少项 |
| `Scope(path, check)`，`First(path, check)`，`Each(path, check)` | 用各自的函数检查某个路径处的值、列表的第一项，或者每一项 |
| `Etc()` | 不断言任何内容：它允许函数没有检查的键 |

<a name="testing-inertia-pages"></a>
## 测试 Inertia 页面

要测试一个 [Inertia](/go/docs/inertia) 页面，请用页面的组件调用 `AssertInertia`，然后用 `AssertProp` 和 `AssertPropMissing` 按点号路径检查它的 props：

```go
client.Get("/users/1").
	AssertOK().
	AssertInertia("Users/Show").
	AssertProp("user.name", "Taylor").
	AssertPropMissing("user.password")
```

关于延迟 props、闪存数据、局部重新加载，以及用 `AssertInertiaMatches` 检查每个 prop，请查看 Inertia 指南中关于[测试页面](/go/docs/inertia#testing-pages)的章节。

<a name="testing-views"></a>
## 测试视图

渲染了[视图](/go/docs/views)的响应会保留视图的名称以及处理器传给它的数据，因此你可以检查它们而无需匹配 HTML。`AssertViewIs` 检查名称，`AssertViewHas` 检查某个点号路径处的值，路径可以穿过 map 的键、导出的结构体字段、无参数的导出方法（例如分页器的 `Items`）以及切片索引（`Users.0.Name` 或 `Posts.Items.0.Title`）：

```go
func TestTheUserListShowsEachUser(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.User, func(u *models.User) { u.Name = "Taylor" })

	client.Get("/users").
		AssertOK().
		AssertViewIs("users.index").
		AssertViewHas("Users.0.Name", "Taylor")
}
```

要把整个页面与用你期望的数据渲染出的视图进行比较，请使用 `AssertRenders`，视图指南中关于[测试视图](/go/docs/views#testing-views)的章节对它有介绍。

<a name="testing-head-metadata"></a>
## 测试 Head 元数据

要检查页面的 [Head 元数据](/go/docs/head)（例如它的标题和社交标签），请使用 `AssertTitle`、`AssertMeta` 和 `AssertMetaMissing`。它们读取 HTML 页面的 `<head>` 或 Inertia 页面的 `head` prop，因此同一个测试对两者都适用：

```go
client.Get("/posts/1").
	AssertOK().
	AssertTitle("Hello World · Laravel").
	AssertMeta("og:title", "Hello World · Laravel").
	AssertMetaMissing("robots")
```

关于结构化数据、规范 URL 之类的链接，以及其余的 head 断言，请查看 head 指南中关于[测试 head](/go/docs/head#testing-the-head) 的章节。

<a name="testing-errors"></a>
## 测试错误

为[错误](/go/docs/errors)渲染的响应会保留它所源自的错误，因此你可以检查错误本身，而不是匹配页面的文本。例如，假设你的结账处理器在银行卡被拒时以 `store.ErrCardDeclined` 失败。`AssertError` 像 `errors.Is` 那样检查响应的错误，`AssertErrorWhere` 则像 `errors.As` 那样找到某个类型的错误，并检查它的字段：

```go
client.Post("/checkout", nil).AssertPaymentRequired().AssertError(store.ErrCardDeclined)

client.Post("/checkout", nil).AssertErrorWhere(func(err *store.DeclinedError) bool {
	return err.Reason == "insufficient funds"
})
```

`AssertReported` 检查请求是否[上报](/go/docs/errors)了一个匹配的错误，无论是因为请求以该错误失败，还是因为你的代码把它传给了 `r.Report`。`AssertNotReported` 检查请求没有上报匹配的错误，`AssertNothingReported` 检查它完全没有上报任何错误。

当 `laravel.Report` 在请求之外上报错误时（例如来自某个任务），没有响应持有该错误。这时请改为在客户端上调用 `AssertReported`，它会检查应用在测试期间上报的每个错误。要了解更多信息，请查看错误处理指南中关于[测试错误](/go/docs/errors#testing-errors)的章节。

<a name="testing-the-database"></a>
## 测试数据库

为用户注册或下订单的测试需要一个包含你的数据表的数据库，并且其中没有之前的测试遗留的行。Laravel 为每个测试提供一个由你的迁移构建的数据库，并在测试结束时回滚该测试写入的内容。

<a name="refreshing-the-database"></a>
### 刷新数据库

应用的 `tests.New` 把 `laraveltest.RefreshDatabase` 传给了 `laraveltest.New`，因此它构建的每个测试都有数据库：

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/db"

	"app/tests"
)

func TestPublishingAPostSavesIt(t *testing.T) {
	client := tests.New(t)

	client.Post("/posts", url.Values{"title": {"Hello"}}).AssertRedirect("/posts")

	client.AssertDatabaseHas("posts", db.Values{"title": "Hello"})
}
```

测试不会针对 `DATABASE_URL` 指定的数据库运行，因为那样会改动你的开发数据。取而代之的是，每个测试包会借用旁边一个测试数据库的带编号副本，该副本不会被其他正在运行的包使用，因此 `go test ./...` 可以同时运行你的各个包。例如，当 `DATABASE_URL` 为 `postgres://postgres@127.0.0.1/laravel` 时，测试会使用 `laravel_test_1`、`laravel_test_2`，依此类推。`RefreshDatabase` 使用来自你的 `.env` 或 `.env.testing` 文件、shell 环境或 `laraveltest.Env` 的 `DATABASE_URL`。在 PostgreSQL 和 MySQL 上它会创建这些副本，因此数据库用户需要有创建数据库的权限。在 SQLite 上，每个客户端则会得到一个新的内存数据库。

这些副本会在多次测试运行之间保留，因此你的测试不必每次都等待迁移。当应用的代码或包的测试发生变化（包括迁移的变化）时，Laravel 会根据你的全部[迁移](/go/docs/migrations)重建该包的副本。如果你已经把[迁移压缩](/go/docs/migrations#squashing-migrations)成了一个 schema 文件，Laravel 会先加载该文件，然后只运行你在那之后添加的迁移，当你有数百个迁移时，这样构建测试数据库要快得多。修改 schema 文件同样会重建副本。

如果你的应用没有数据库，请从 `tests/tests.go` 中移除 `laraveltest.RefreshDatabase`，这样你的测试就不需要数据库服务器了。

每个客户端都运行在一个永不提交的事务中，因此它的更改会在测试结束时消失。客户端的请求、它的工厂，以及你用 [`client.Context()`](#calling-your-code-directly) 调用的代码都使用这个事务，而应用自己的事务会作为其中的保存点运行。请记住以下差异：

- 自增 ID 会从一个测试延续计数到下一个测试，因为回滚不会重置它们。请断言应用返回的 ID，而不是 `1` 这样的固定值。
- 请在迁移中创建表，而不要在测试中创建。在 MySQL 上，`CREATE TABLE` 这样的语句会提交事务。
- 测试写入的行对其他连接不可见（例如你自己启动的队列 worker）。

要为测试提供它所需的行，请用客户端的 `Create` 和[模型工厂](/go/docs/factories)创建它们，就像[以某个用户的身份操作](#acting-as-a-user)中那样。`Create` 通过客户端的事务插入模型，并在插入失败时让测试失败。

<a name="seeding-the-database"></a>
### 填充数据库

如果测试只需要一两条记录，请优先使用[模型工厂](/go/docs/factories)而不是填充器（seeder），这样每个测试都能展示它所依赖的数据：

```go
user := client.Create(factories.User)

posts := client.CreateMany(3, factories.Post.For("user", user))
```

当测试需要更大的一组行时，请用你的某个[填充器](/go/docs/seeding)的名称调用客户端的 `Seed`。它在客户端的事务中运行，因此它的行会在测试结束时消失。不传名称时，它会运行所有填充器，就像 `db:seed` 那样：

```go
func TestTheArchiveListsEveryPost(t *testing.T) {
	client := tests.New(t)

	client.Seed("posts").Get("/archive").AssertOK().AssertSee("Archive")
}
```

当你的大多数测试都需要相同的行（例如你的角色）时，请改为对测试数据库的每个副本只填充一次。在 `tests/tests.go` 中的 `RefreshDatabase` 旁边添加 `laraveltest.SeedOnce`：

```go
func New(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	with = append([]laraveltest.Option{
		laraveltest.RefreshDatabase,
		laraveltest.SeedOnce("roles"),
	}, with...)

	return laraveltest.New(t, bootstrap.Options(), with...)
}
```

填充器会在迁移重建副本之后立即运行，并且它们的行会被提交。每个测试只回滚自己的更改，因此每个测试开始时都带有已填充的行，包括那些统计或列出行的测试。与迁移一样，填充器会在你的代码或测试发生变化时再次运行，并且运行时不带测试的 fake。

同一个包的测试共享一个副本，因此同一个包的每个测试都需要相同的 `SeedOnce`，这就是为什么它应该放在 `tests.New` 中。传入其他填充器的测试会失败，并说明该副本带有哪些填充器。

`Seed` 和 `SeedOnce` 都需要 `RefreshDatabase`，因此测试无法把填充数据写入你的开发数据库。

<a name="database-assertions"></a>
### 数据库断言

要检查应用写入了什么，请使用客户端上的 `AssertDatabaseHas` 和其他数据库断言。每个断言都通过客户端的事务读取数据表：

```go
func TestCancellingAnImportFailsIt(t *testing.T) {
	client := tests.New(t)

	client.Post("/imports/7/cancel", nil).AssertRedirect("/imports")

	client.AssertDatabaseHas("imports", db.Values{"id": 7, "status": "failed"})
	client.AssertDatabaseMissing("imports", db.Values{"id": 7, "failed_at": nil})
	client.AssertDatabaseEmpty("import_chunks")
}
```

| 断言 | 断言内容 |
| --- | --- |
| `AssertDatabaseHas(table, values)` | 有一行具有全部给定的列值 |
| `AssertDatabaseMissing(table, values)` | 没有任何行具有全部给定的列值 |
| `AssertDatabaseCount(table, count)` | 该表恰好有 `count` 行 |
| `AssertDatabaseEmpty(table)` | 该表没有任何行 |
| `AssertModelExists(&model)` | 该模型的行存在，按其 ID 查找 |
| `AssertModelMissing(&model)` | 该模型的行不存在 |

`nil` 值匹配 NULL。当 `AssertDatabaseHas` 失败时，它会显示该表的前几行，这样你就能看到应用实际写入了什么。

这些断言读取的是你的默认数据库。如果你的应用写入某个[具名连接](/go/docs/database#using-more-than-one-database)（例如 `reporting` 数据库中的审计行），请先用该连接的名称调用 `OnConnection`：

```go
client.OnConnection("reporting").AssertDatabaseCount("audits", 1)
```

你也可以用 `client.Context()` 加载模型并自行检查它的字段，对于日期和计算值来说这样通常更清晰：

```go
imported, err := model.Find[models.Import](client.Context(), importID)
if err != nil {
	t.Fatal(err)
}

if imported.FailedAt == nil {
	t.Error("the import has no failed_at time")
}
```

<a name="fakes"></a>
## Fake

在测试中，你不必调用外部 API、发送真实邮件或运行外部进程，Laravel 提供了 fake 来记录应用发出的内容，供你检查。先构建客户端，再把它传给每个 fake 的 `New`，后者会在该客户端的应用中安装这个 fake 并返回它。请求运行之后，用 fake 自己的断言检查它发出了什么：

```go
func TestPlacingAnOrder(t *testing.T) {
	client := tests.New(t)
	dispatched := eventtest.New(client)
	emails := mailtest.New(client)

	client.Post("/orders", url.Values{"total": {"2500"}}).AssertRedirect("/orders")

	emails.AssertSent[mails.OrderConfirmed]()
	dispatched.AssertDispatched[events.OrderPlaced]()
}
```

每个子系统的指南都介绍了它的 fake 和断言：

- [广播](/go/docs/broadcasting#testing)（`broadcasttest.New`）
- [事件](/go/docs/events#testing-events)（`eventtest.New`）
- [HTTP 客户端](/go/docs/http-client#testing)（`httpclienttest.New`）
- [邮件](/go/docs/mail#testing)（`mailtest.New`）
- [通知](/go/docs/notifications#testing)（`notificationtest.New`）
- [进程](/go/docs/processes#testing)（`processtest.New`）
- [队列](/go/docs/queues#faking-the-queue)（`queuetest.New`）
- [Slack](/go/docs/slack#testing)(`slacktest.New`)
- [短信](/go/docs/sms#testing)（`smstest.New`）

有少数 fake 改变的是请求读取的内容，而不是它发出的内容。`laraveltest.FakeDisk("public")` 选项会用临时目录替换[存储磁盘](/go/docs/filesystem#testing)，`feature.Fake(client.Context(), features.NewAPI, true)` 则把某个[功能开关](/go/docs/feature-flags#testing)固定为某个值。

> [!NOTE]
> 一个应用中每种 fake 只有一个，因此对同一个客户端第二次调用同一个包的 `New` 会让测试失败。请保留第一次调用返回的 fake。

<a name="replacing-dependencies"></a>
## 替换依赖

要测试与外部系统（例如支付服务商）通信的代码，请把应用使用的服务替换成一个不会离开当前进程的服务。你的处理器和任务通过 `services.From(ctx)` 获取服务，它返回 `services.New` 为应用构建的服务。每个测试都会构建自己的应用，因此测试可以替换某个服务，并且事后无需换回来。

如果该服务使用 Laravel 的 [HTTP 客户端](/go/docs/http-client#base-urls-and-reusable-clients)发送请求，请用 `httpclienttest` 模拟这些请求，如 [Fake](#fakes) 一节所示。对于自行发起请求的客户端（例如服务商的 SDK），请让它指向你的测试启动的服务器。例如，假设你的 `billing.Client` 会调用其 `BaseURL` 字段中地址所对应的服务商。下面这个测试用标准库的 `httptest` 包启动一个假的服务商，并设置 `services.From(client.Context())` 返回的服务的 `Billing` 字段：

```go
package feature_test

import (
	"io"
	"net/http"
	"net/http/httptest"
	"testing"

	"app/billing"
	"app/services"
	"app/tests"
)

func TestInvoicesAreListed(t *testing.T) {
	provider := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		io.WriteString(w, `[{"id": 1, "total": 4200}]`)
	}))
	t.Cleanup(provider.Close)

	billingClient := billing.NewClient("sk_test_key", "usd")
	billingClient.BaseURL = provider.URL

	client := tests.New(t)
	services.From(client.Context()).Billing = billingClient

	client.Get("/invoices").AssertOK().AssertSee("4200")
}
```

应用在每个请求上都会读取它的服务，因此下一个请求会使用替换后的服务，而其他服务则保持 `services.New` 构建时的样子。

当服务是一个接口时（例如查找地址坐标的 `Geocoder`），你的 fake 可以是一个实现该接口的小型自定义类型。下面这个 fake 返回固定的坐标，并记录它被询问的每个地址，因此测试永远不会调用真实的地理编码服务：

```go
package feature_test

import (
	"context"
	"slices"
	"testing"

	"app/geo"
	"app/services"
	"app/tests"
)

type fakeGeocoder struct {
	addresses []string
}

func (g *fakeGeocoder) Locate(ctx context.Context, address string) (geo.Coordinates, error) {
	g.addresses = append(g.addresses, address)

	return geo.Coordinates{Latitude: 41.8781, Longitude: -87.6298}, nil
}

func TestStoresAreFoundNearTheAddress(t *testing.T) {
	client := tests.New(t)
	geocoder := &fakeGeocoder{}
	services.From(client.Context()).Geocoder = geocoder

	client.Get("/stores?address=Chicago").AssertOK()

	if !slices.Equal(geocoder.addresses, []string{"Chicago"}) {
		t.Errorf("geocoded %v, want [Chicago]", geocoder.addresses)
	}
}
```

> [!WARNING]
> 请在第一个使用某个服务的请求之前替换它，并且不要在请求运行期间更改它。

<a name="time-travel"></a>
## 时间旅行

要测试之后会发生的事情（例如邀请过期），请把应用的时间向前拨，而不是干等。例如，假设你的邀请链接有效期为一天：

```go
package feature_test

import (
	"testing"
	"time"

	"app/tests"
)

func TestInvitationsExpireAfterADay(t *testing.T) {
	client := tests.New(t)

	type invitationResponse struct {
		Link string `json:"link"`
	}
	invitation := client.PostJSON("/invitations", nil).AssertCreated().JSON[invitationResponse]()

	client.Travel(25 * time.Hour)

	client.Get(invitation.Link).AssertForbidden()
}
```

`Travel` 把时间向前拨动一个 `time.Duration`。穿越之后，应用的时间会保持静止，直到你调用 `TravelBack`。每个方法都返回客户端，因此你可以在它之后链式发起请求。你还可以调用以下方法：

- `TravelTo(t)` 穿越到某个 `time.Time`。对于一个月或一年，请把它加到当前时间上：`client.TravelTo(client.Now().AddDate(0, 1, 0))`。
- `Now()` 返回应用的当前时间，用于构建应用会拿来与自身时间比较的时间（例如，一篇定于两小时后发布的文章：`client.Now().Add(2 * time.Hour)`）。
- `Freeze()` 让时间停在当前位置。
- `FreezeSecond()` 让时间停在当前这一秒的开始，这样你的测试拿来与数据库中精确到秒存储的时间进行比较的时间就能完全匹配。
- `TravelBack()` 回到现在。

凡是 Laravel 检查时间的地方，它读取的都是被拨动后的时间，例如 Session、缓存值、[签名 URL](/go/docs/urls#signed-urls)、[限流](/go/docs/rate-limiting)、延迟任务以及模型时间戳。每个测试的应用都有自己的时钟，因此并行运行的测试不会拨动彼此的时间。在你自己的代码中，请用 [`date.Now(ctx)`](/go/docs/time#the-current-time) 而不是 `time.Now()` 读取时间，这样测试才能拨动它。

<a name="calling-your-code-directly"></a>
## 直接调用你的代码

有些代码直接调用比通过请求来测试更容易，例如监听器、模型的钩子，或者为文章排名的函数。请像调用任何 Go 函数那样调用它，在它接收上下文的地方传入 `client.Context()`。该上下文携带着客户端的应用，因此你的代码能访问到与客户端请求相同的配置、服务和 fake，并且它的查询会在客户端的事务中运行。

例如，假设你的应用有一个 `digest` 包，其中有一个函数返回某个用户得票最多的文章：

```go
package digest

import (
	"context"

	"go.laravel.com/model"

	"app/models"
)

func PopularPosts(ctx context.Context, user models.User) ([]models.Post, error) {
	return model.Query[models.Post]().WhereEq("user_id", user.ID).OrderByDesc("votes").Limit(5).Get(ctx)
}
```

下面这个测试创建两篇文章，然后用客户端的上下文调用该函数：

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/digest"
	"app/models"
	"app/tests"
)

func TestPopularPostsStartWithTheMostVoted(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	client.Create(factories.Post.For("user", user), func(p *models.Post) { p.Votes = 10 })
	popular := client.Create(factories.Post.For("user", user), func(p *models.Post) { p.Votes = 150 })

	posts, err := digest.PopularPosts(client.Context(), user)
	if err != nil {
		t.Fatal(err)
	}

	if len(posts) != 2 || posts[0].ID != popular.ID {
		t.Errorf("got %v, want the post with 150 votes first", posts)
	}
}
```

对于用 `auth.User` 读取已登录用户的代码，请从以该用户身份操作的客户端获取上下文：`client.ActingAs(&user).Context()`。要像 worker 那样、经过其中间件运行队列任务的一次尝试，请使用 `client.Attempt`，队列指南中关于[测试任务](/go/docs/queues#testing-a-job)的章节对它有介绍。

> [!NOTE]
> 请传入 `client.Context()`，而不是 `t.Context()` 或 `context.Background()`。后两者不携带应用，因此 Laravel 的函数会 panic 并告诉你应该传入哪个上下文。

<a name="testing-console-commands"></a>
## 测试控制台命令

要在测试中运行一个[控制台命令](/go/docs/console)，请调用客户端的 `Command`，并传入你在 `laravel` 之后会输入的命令行。该命令在客户端的应用和事务中运行，Laravel 会捕获它的输出和退出状态供你检查：

```go
func TestStaleDraftsArePruned(t *testing.T) {
	client := tests.New(t)

	client.Command("posts:prune --days=30").
		AssertSuccessful().
		AssertErrorOutputContains("Deleted 2 drafts.")
}
```

`Line` 和 `Table` 的结果会输出到标准输出，因此请用 `AssertOutputContains` 检查它们。`Info`、`Success`、`Warn` 和 `Error` 的消息，以及 `Run` 返回的错误，会输出到标准错误，因此请用 `AssertErrorOutputContains` 检查它们。你还可以用 `AssertOutputMissing`、`AssertErrorOutputMissing` 和 `AssertNoOutput` 检查某些输出不存在。

要回答命令的提示，请为每个提示传入一个 `laraveltest.Answer`，顺序与命令提问的顺序一致：

```go
client.Command("user:create",
	laraveltest.Answer("What is the user's name?", "Taylor"),
	laraveltest.Answer("Create the user?", "yes"),
).AssertSuccessful()
```

要了解更多信息，请查看控制台指南中关于[测试命令](/go/docs/console#testing-commands)的章节。
