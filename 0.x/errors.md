# 错误处理

- [简介](#introduction)
- [调试模式](#debug-mode)
- [返回错误](#returning-errors)
    - [定义自己的错误](#defining-your-own-errors)
    - [自带状态码的错误](#errors-with-their-own-status)
    - [自行构建响应的错误](#errors-that-build-their-own-response)
    - [添加上下文](#adding-context)
- [HTTP 错误](#http-errors)
    - [响应头](#headers)
- [无效输入](#invalid-input)
- [故障与预期结果](#failures-and-expected-outcomes)
    - [上报后继续执行](#reporting-and-carrying-on)
    - [Panic](#panics)
- [错误页面](#error-pages)
- [自定义错误处理程序](#customizing-the-error-handler)
    - [上报错误](#reporting-errors)
    - [忽略错误](#ignoring-errors)
    - [渲染错误](#rendering-errors)
    - [调整每个错误响应](#adjusting-every-error-response)
    - [不让输入进入旧输入](#keeping-input-out-of-old-input)
    - [来自包的错误](#errors-from-packages)
    - [检查错误](#inspecting-errors)
- [测试错误](#testing-errors)

<a name="introduction"></a>
## 简介

创建新的 Laravel 项目时，错误处理已经为你配置好了。每当处理器因错误而失败（例如请求的文章不存在，或数据库查询失败），Laravel 都会把该错误转换为 HTTP 响应：为 API 客户端返回 JSON，为浏览器返回错误页面。当错误属于服务器[故障](#failures-and-expected-outcomes)时，Laravel 还会把它记入日志，方便你排查问题。

每当你需要自定义应用上报或渲染错误的方式时，在 `bootstrap/app.go` 中设置 `Errors` 选项即可。

<a name="debug-mode"></a>
## 调试模式

`APP_DEBUG` 环境变量控制服务器发生故障时 Laravel 暴露多少细节。当 `APP_DEBUG=true` 时，故障的错误页面会显示错误的消息及其 Go 类型、失败或 panic 所在行附近的源码、它所包装的错误、请求的请求头和路由，对于 panic 还会显示调用栈。JSON 响应会在 `error` 键中包含类型，在 `trace` 键中包含 panic 的调用栈。这里的类型是你用 `fmt.Errorf` 添加的上下文之下的那个类型，所以一个被包装成 `loading post 7: %w` 的 `*db.QueryError` 仍然显示为 `*db.QueryError`。

当 `APP_DEBUG=false` 时，Laravel 会把故障消息替换为“Server Error”，这样为日志而写的内部消息就不会泄露给用户。唯一的例外是你用 `web.Abort` 或 `web.Abortf` 有意为客户端抛出的故障（比如 `web.Abortf(http.StatusServiceUnavailable, "We're upgrading. Back in a minute.")`），它的消息会包含在 JSON 响应中。无论如何设置，Laravel 都会把完整的错误[记入日志](/go/docs/logging)。调试模式默认关闭，除非你打开它；新应用会在 `.env` 中为本地开发启用它：

```ini
APP_DEBUG=true
```

> [!WARNING]
> 在生产环境中务必把 `APP_DEBUG` 设置为 `false`。调试页面会向你的用户暴露调用栈和内部错误消息，比如查询语句或文件路径。

<a name="returning-errors"></a>
## 返回错误

处理器和中间件返回 `*web.Response`。当处理器从它调用的代码那里拿到一个错误时，通过返回 `web.Fail(err)` 以该错误失败。除非错误自己选择了状态码，否则 Laravel 会响应 `500 Internal Server Error`：

```go
package users

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r, "user")
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

如果数据库查询失败，`model.FromRoute` 返回的错误会以 `500` 响应。如果没有用户与路由中的 ID 匹配，它返回 `*db.NotFoundError`，该错误会以 `404` 响应，因为它带有[自己的状态码](#errors-with-their-own-status)。

只有处理器才会把错误变成响应。处理器调用的代码（例如[你自己的包](/go/docs/structure#adding-your-own-packages)中某个同时也被任务（job）调用的函数）返回的是普通的 `error`。想返回一次性的错误时，用 `errors.New` 或 `fmt.Errorf` 创建一个：

```go
func headerRow(contents string) (string, error) {
	header, _, _ := strings.Cut(contents, "\n")
	if header == "" {
		return "", errors.New("the import file has no header row")
	}

	return header, nil
}
```

当处理器以这个错误失败时，Laravel 把它当作 `500` 故障处理：记录这条消息，同时在非调试模式下向用户显示“Server Error”。

<a name="defining-your-own-errors"></a>
### 定义自己的错误

当调用你代码的一方需要区分不同的失败情况时（比如区分银行卡被拒和数据库宕机），就给这种失败定义一个专属的错误。对于不需要携带细节的失败，用 `errors.New` 声明一个哨兵错误。对于需要携带细节的失败（比如银行卡被拒的原因），定义一个带 `Error` 方法的类型：

```go
package billing

import "errors"

// ErrBelowMinimum 表示金额太小，无法扣款。
var ErrBelowMinimum = errors.New("The amount is below the minimum.")

// DeclinedError 表示发卡行拒绝了这笔扣款。
type DeclinedError struct {
	Reason string
}

func (e *DeclinedError) Error() string {
	return "The card was declined: " + e.Reason
}
```

调用方用 `errors.Is` 检查哨兵错误，用 `errors.As` 或 `errors.AsType` 检查错误类型。两者都会穿透[包装](#adding-context)在目标错误外面的每一层错误：

```go
if declined, ok := errors.AsType[*billing.DeclinedError](err); ok {
	// 向客户显示 declined.Reason...
}
```

<a name="errors-with-their-own-status"></a>
### 自带状态码的错误

要把 HTTP 状态码与某个错误关联起来，比如为银行卡被拒使用 `402 Payment Required`，给该错误加一个 `StatusCode` 方法。这样每个以该错误失败的处理器都会以这个状态码响应，而不必自己转换错误：

```go
func (e *DeclinedError) StatusCode() int {
	return http.StatusPaymentRequired
}
```

`errors.New` 创建的哨兵错误没有自己的方法，所以需要状态码的哨兵错误要改用一个未导出类型的值：

```go
// ErrBelowMinimum 表示金额太小，无法扣款。
var ErrBelowMinimum = belowMinimum{}

type belowMinimum struct{}

func (belowMinimum) Error() string   { return "The amount is below the minimum." }
func (belowMinimum) StatusCode() int { return http.StatusUnprocessableEntity }
```

来自第三方库的错误没有 `StatusCode` 方法，你也无法给它添加。要在返回这种错误的地方给它一个状态码，把它包装进 `web.Error`，设置状态码，并把该错误作为 `Err` 字段。例如，下面这个处理器在搜索服务宕机时响应 `503`：

```go
results, err := search.Posts(r, filters.Query)
if err != nil {
	return web.Fail(&web.Error{Status: http.StatusServiceUnavailable, Err: err})
}
```

<a name="errors-that-build-their-own-response"></a>
### 自行构建响应的错误

有些失败总是把用户送往同一个地方。例如，当某个功能需要订阅时，你可能想把浏览器重定向到套餐页面，而给 API 客户端返回 `402`。错误可以通过实现 `web.Responder` 来构建自己的完整响应，这样每个以该错误失败的处理器都会发送相同的响应：

```go
package billing

import (
	"net/http"

	"go.laravel.com/web"
)

// ErrSubscriptionRequired 把用户送往套餐页面。
var ErrSubscriptionRequired = subscriptionRequired{}

type subscriptionRequired struct{}

func (subscriptionRequired) Error() string { return "A subscription is required." }

func (subscriptionRequired) Respond(r *web.Request) *web.Response {
	if r.ExpectsJSON() {
		return web.Abort(http.StatusPaymentRequired)
	}

	return web.RedirectRoute("billing.plans")
}
```

如果你的应用使用 Inertia，`Respond` 方法还可以把错误渲染成一个独立的页面。想进一步了解，请查阅 Inertia 指南中关于[把错误渲染为页面](/go/docs/inertia#rendering-an-error-as-a-page)的章节。

<a name="adding-context"></a>
### 添加上下文

像 `connection refused` 这样的底层错误很少能说明它发生时你的应用正在做什么。要为日志附加上下文，用 `fmt.Errorf` 和 `%w` 包装该错误：

```go
post, err := model.FromRoute[models.Post](r, "post")
if err != nil {
	return web.Fail(fmt.Errorf("loading post %s for editing: %w", r.PathValue("post"), err))
}
```

上下文会成为消息的开头，所以你的日志读起来是 `loading post 42 for editing: ...`，后面跟着原始错误的消息。包装后的错误保留原始错误的状态码，所以带上下文的 `404` 仍然是 `404`，而且 `errors.Is` 和 `errors.As` 仍然能找到原始错误。

上下文是写给开发者看的，而不是最终用户。Laravel 会记录并上报完整的消息，但响应只显示选定状态码的那个错误的消息，所以你可以放心地包含 ID 或租户名称。带上下文的 `404` 仍然以“Not Found”响应。要自定义用户看到的页面，请自定义你的[错误页面](#error-pages)。

<a name="http-errors"></a>
## HTTP 错误

有时处理器需要停下来，直接以某个 HTTP 状态响应，比如 `404 Not Found` 或 `403 Forbidden`。`web.Abort` 返回与你给定的状态码对应的错误响应。例如，下面这个处理器只允许文章的作者删除它：

```go
package posts

import (
	"net/http"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Destroy(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	if post.UserID != models.CurrentUser(r).ID {
		return web.Abort(http.StatusForbidden)
	}

	// 删除文章...

	return web.RedirectRoute("posts.index")
}
```

用户看到的是该状态的标准文本，比如“Forbidden”。要改为显示你自己的消息，使用 `web.Abortf`，它像 `fmt.Errorf` 那样格式化消息：

```go
return web.Abortf(http.StatusConflict, "The name %q is taken.", user.Name)
```

`web.Abort` 和 `web.Abortf` 返回的是响应，所以只有处理器或中间件才能返回它们。处理器之下的代码返回的则是 `error`。例如，解决一个已经解决的工单属于冲突。这时返回 `web.Errorf`，它接受与 `web.Abortf` 相同的状态码和消息：

```go
func Resolve(ctx context.Context, ticket *models.Ticket) error {
	if ticket.Status == models.StatusResolved {
		return web.Errorf(http.StatusConflict, "Ticket #%d is already resolved.", ticket.ID)
	}

	// 解决工单...

	return nil
}
```

处理器像对待其他任何错误一样把这个错误传给 `web.Fail`，用户会收到带有该消息的 `409`。调用 `Resolve` 的任务（job）得到的则是一个普通的错误，其文本就是这条消息。

对于可在多个处理器之间复用的权限检查，使用[策略（policy）](/go/docs/authorization)通常比在每个处理器中重复条件判断更清晰。

<a name="headers"></a>
### 响应头

任何错误响应都可以携带响应头，比如 `503 Service Unavailable` 响应上的 `Retry-After`，而且无论错误渲染为 JSON 还是 HTML，Laravel 都会包含它们。在处理器中，在 `web.Abort` 返回的响应上链式调用 `WithHeader`：

```go
return web.Abort(http.StatusServiceUnavailable).WithHeader("Retry-After", "60")
```

处理器之下的代码返回的是错误而不是响应，所以它把响应头放在错误本身上。例如，一个导出函数可能会限制用户导出数据的频率。构建一个 `web.Error` 并设置它的 `Header` 字段，处理器照常把这个错误传给 `web.Fail`：

```go
return &web.Error{
	Status:  http.StatusTooManyRequests,
	Message: "You've already exported your data this minute. Try again shortly.",
	Header:  http.Header{"Retry-After": {"60"}},
}
```

<a name="invalid-input"></a>
## 无效输入

验证规则会在处理器动手之前拦下大多数无效输入。当处理器发现了规则无法表达的问题（比如某个邮箱地址已经被邀请过）时，返回 `web.Invalid`，并传入字段名称及其消息：

```go
return web.Invalid("email", "That email is already invited.")
```

Laravel 把这个错误当作一次失败的[验证](/go/docs/validation#adding-errors-after-validation)。对于浏览器的表单提交，Laravel 会带着错误和旧输入重定向回表单。对于 API 请求，Laravel 会响应 `422 Unprocessable Content`，并附带一个列出每个字段错误的 JSON 载荷：

```json
{
    "message": "That email is already invited.",
    "errors": {
        "email": ["That email is already invited."]
    }
}
```

想进一步了解如何定义验证规则和返回验证错误，请查阅[验证指南](/go/docs/validation)。

<a name="failures-and-expected-outcomes"></a>
## 故障与预期结果

Laravel 根据错误的 HTTP 状态码以不同的方式处理它们：

- **故障**带有 `5xx` 服务器状态码（`500`、`503` 等）。Laravel 会上报它们，即把错误记入日志并传给你的[上报钩子](#reporting-errors)，并在非调试模式下对用户隐藏它们的消息。
- **预期结果**带有其他任何状态码，通常是 `4xx` 客户端状态码（`404`、`403`、`422` 等）。Laravel 不会上报它们。JSON 响应包含错误的消息，而 HTML 错误页面显示其状态。

你用 `web.Abort`、`web.Abortf` 或不带 `Err` 字段的 `web.Error` 选定的状态并不是程序缺陷，所以 Laravel 不会上报它，即使是 `503` 也一样。当该状态背后确实出了问题时，用 `%w` 或 `Err` 字段给错误附上它的原因，Laravel 就会连同原因一起上报这次故障。

<a name="reporting-and-carrying-on"></a>
### 上报后继续执行

有时一次失败不应该毁掉整个请求。例如，商品页面即使没有推荐内容也能渲染，不过你仍然想知道推荐服务宕机了。调用 `r.Report` 可以记录并上报该错误，同时让处理器继续执行。

下面这个处理器用 [HTTP 客户端](/go/docs/http-client)获取推荐内容。如果请求失败，它会上报错误，并用空列表渲染页面：

```go
package products

import (
	"fmt"

	"go.laravel.com/httpclient"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	product, err := model.FromRoute[models.Product](r, "product")
	if err != nil {
		return web.Fail(err)
	}

	var recommendations []map[string]any

	url := fmt.Sprintf("https://recommendations.example.com/products/%d", product.ID)
	res, err := httpclient.EnsureSuccessful().Get(r, url)
	if err == nil {
		recommendations, err = res.JSON[[]map[string]any]()
	}
	if err != nil {
		r.Report(err)
	}

	return web.View("products.show", map[string]any{
		"Product":         product,
		"Recommendations": recommendations,
	})
}
```

`r.Report` 会连同请求的[上下文](/go/docs/logging#adding-context)一起记录该错误，并把它传给你的上报钩子。它会跳过预期结果，所以上报一个 `404` 什么也不会发生。

处理器之下的代码（比如任务（job），或者同时被处理器和命令调用的函数）拿到的是 `ctx` 而不是请求。这类代码用 `laravel.Report` 上报，它在请求、任务（job）、命令、监听器或调度任务中都能工作：

```go
if err := search.Index(ctx, post); err != nil {
	laravel.Report(ctx, fmt.Errorf("indexing post %d for search: %w", post.ID, err))
}
```

<a name="panics"></a>
### Panic

如果处理器或中间件发生 panic，Laravel 会恢复这个 panic，上报一个带有 panic 的值及其调用栈的 `*web.PanicError`，并渲染一个 `500` 响应，而你的应用会继续为其他请求提供服务。即便如此，对于你能预见的失败还是应该返回错误，把 panic 留给程序缺陷。

> [!WARNING]
> Laravel 不会恢复你自己启动的 goroutine 中的 panic，所以这种 panic 会终止整个进程。请用 [`r.Background`](/go/docs/context#background-work) 启动这项工作，它会恢复并上报 panic；或者自己在 goroutine 中恢复。

<a name="error-pages"></a>
## 错误页面

[期望 JSON](/go/docs/requests#content-negotiation) 的请求，以及发往 `routes/api.go` 中路由的每个请求，都会以 JSON 的形式收到错误，例如 `{"message": "Not Found"}`。其他所有请求收到的是 HTML 错误页面。

在 JSON 中，消息来自设定状态码的那个错误，无论它是传给 `web.Abortf` 或 `web.Errorf` 的消息，还是带有 [`StatusCode` 方法](#errors-with-their-own-status)的错误的 `Error` 方法所返回的消息：

```go
return web.Abortf(http.StatusNotFound, "That post doesn't exist.")
```

例如，以 `*billing.DeclinedError`（`402`）失败会产生“The card was declined: insufficient funds”，即使你在它外面包装了上下文。`web.Abort` 产生的是该状态的原因短语（比如“Not Found”或“Page Expired”），而数据库中找不到行在非调试模式下产生“Not Found”。服务器故障产生“Server Error”，除非开启了调试模式，或者你使用了 `web.Abort` 或 `web.Abortf`。

无论调试模式是否开启，HTML 错误页面都显示状态码和原因短语（比如“404 Not Found”或“419 Page Expired”）。`403` 页面则改为显示错误的消息，这样[策略的拒绝](/go/docs/authorization#denying-with-a-message)就可以解释访问被拒的原因。开启调试模式时，服务器故障会改为渲染调试页面。

要自定义错误页面，创建一个以状态码命名的[视图](/go/docs/views)，例如 `resources/views/errors/404.html`。你还可以在 `errors/4xx.html` 和 `errors/5xx.html` 创建回退视图，用于没有专属视图的任何状态。每个视图都会收到一个 `web.ErrorPage`，其中包含 `Status`、它的 `Title`（比如“Not Found”）以及页面显示的 `Message`：

```html
{{template "layout" .}}

{{define "content"}}
	<h1>{{.Status}}</h1>
	<p>{{.Message}}</p>
{{end}}
```

如果你的应用使用 [Inertia](/go/docs/inertia)，你可以改用前端页面组件来渲染错误。在 `bootstrap/app.go` 中 `inertia.Middleware` 的 `ErrorPage` 字段里指定该组件的名称，就像新应用用 `ErrorPage: "Error"` 所做的那样。想进一步了解，请查阅 Inertia 指南中关于[错误页面](/go/docs/inertia#error-pages)的章节。

想进一步了解如何在错误页面上设置标题和其他元数据，请查阅 Head 元数据指南中关于[错误页面](/go/docs/head#error-pages)的章节。

<a name="customizing-the-error-handler"></a>
## 自定义错误处理程序

要自定义应用上报和渲染错误的方式，在 `bootstrap/app.go` 中设置 `Errors` 选项。`web.Errors` 的每个字段都是可选的，所以你可以只设置需要的那些：

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/web"
)

func Options() laravel.Options {
	return laravel.Options{
		Errors: web.Errors{
			Ignore:  ignoreError,
			Report:  reportError,
			Render:  renderError,
			Respond: finishError,
		},

		// ...
	}
}
```

下面的各小节会在 `bootstrap` 包中定义这些函数。

<a name="reporting-errors"></a>
### 上报错误

Laravel 会自动以 `error` 级别记录每一次服务器故障。要把故障同时发送到外部服务，设置 `Report` 函数。Laravel 会用每个被上报的错误以及上报它时所处的上下文来调用该函数。在请求期间，这个上下文就是 `*web.Request` 本身，所以你可以读取请求的路由。`laravel.Report` 从任务（job）或命令中上报的错误没有请求；[命令](/go/docs/console#exit-status)、[队列任务](/go/docs/queues)或[调度任务](/go/docs/scheduling)失败时带出的错误同样没有请求，Laravel 也会上报这些错误：

```go
func reportError(ctx context.Context, err error) {
	if r, ok := ctx.(*web.Request); ok {
		// 用 r.Route().Name 给错误打标签...
	}

	// 把错误发送到你的错误追踪服务...
}
```

如果你的错误追踪服务集成了 `slog`（比如 Sentry），你就不需要 `Report` 函数。Laravel 以 `error` 级别记录每一次故障，所以[添加该追踪服务的 `slog` handler](/go/docs/logging#sentry)就能自动捕获它们。

Go 的错误不带调用栈。为了帮你找到故障发生的位置，Laravel 会在日志行中添加一个 `location` 字段，记录处理器或中间件调用 `web.Fail`、`web.Abort` 或 `web.Abortf` 时所在的文件和行号。每个被上报的错误还会记录它的 Go `type`：

```text
level=ERROR msg="charge failed: connection refused" method=POST path=/orders location=/srv/app/handlers/orders/orders.go:42 type=*net.OpError request_id=6f1c0a9d2b3e4f5a8c7d9e0f1a2b3c4d
```

<a name="ignoring-errors"></a>
### 忽略错误

要让预期中的故障不进入日志和错误追踪服务，对于每个 Laravel 不应上报的错误，让 `Ignore` 返回 `true`。例如，一个已经在别处监控其搜索服务的应用可以忽略该服务的错误：

```go
func ignoreError(err error) bool {
	return errors.Is(err, search.ErrUnavailable)
}
```

被忽略的错误仍然会照常渲染响应。

<a name="rendering-errors"></a>
### 渲染错误

要按你自己的方式渲染某些错误，设置 `Render` 函数。它接收请求和错误，并返回要发送的响应，或者返回 `nil` 以回退到 Laravel 的默认渲染。Laravel 会为每个错误调用 `Render`，包括没有路由匹配的路径所产生的 `404`，而且调用发生在错误自己的 [`Respond` 方法](#errors-that-build-their-own-response)之前。

例如，如果你的博客迁到了独立的域名，下面这个函数会把旧的 `/blog/` 地址重定向到新域名，并把其他所有错误留给 Laravel：

```go
func renderError(r *web.Request, err error) *web.Response {
	if web.StatusOf(err) == http.StatusNotFound && strings.HasPrefix(r.URL.Path, "/blog/") {
		return web.Redirect("https://blog.example.com" + strings.TrimPrefix(r.URL.Path, "/blog"))
	}

	return nil
}
```

`Render` 返回什么响应，Laravel 就发送什么响应，所以当它显示的是错误时，要用 `WithStatus` 设置状态码，否则响应会是 `200 OK`。当 `Render` 构建自己的页面时，请用 `web.PublicMessage(r, err)` 而不是 `err.Error()` 来显示错误，这样页面会略去你添加的上下文，并在非调试模式下对故障显示“Server Error”。

<a name="adjusting-every-error-response"></a>
### 调整每个错误响应

要修改每一个渲染出的错误响应，设置 `Respond` 函数。它接收请求、渲染出的响应和错误，并返回要发送的响应，无论该响应是 `Render` 构建的还是 Laravel 构建的。例如，下面这个函数阻止浏览器和代理缓存错误页面：

```go
func finishError(r *web.Request, res *web.Response, err error) *web.Response {
	return res.WithHeader("Cache-Control", "no-store")
}
```

如果你的应用使用 Inertia，你还可以用 `Respond` 在发生 `419` 页面过期错误时把用户重定向回他们的表单并附上一条消息。想进一步了解，请查阅 Inertia 指南中关于[过期页面](/go/docs/inertia#expired-pages)的章节。

<a name="keeping-input-out-of-old-input"></a>
### 不让输入进入旧输入

无效的表单重定向回去时，Laravel 会把提交的字段作为[旧输入](/go/docs/validation#errors-and-old-input)闪存到 Session。Laravel 永远不会闪存 `password`、`password_confirmation` 或 `current_password`。要排除更多的敏感字段，把它们列在 `DontFlash` 字段中，嵌套字段使用“点”语法：

```go
Errors: web.Errors{
	DontFlash: []string{"ssn", "card.number", "card.cvc"},
},
```

当你在[重定向](/go/docs/responses#redirecting-with-flashed-session-data)上用 `WithInput` 自己闪存输入时，Laravel 同样会略去这些字段。

<a name="errors-from-packages"></a>
### 来自包的错误

包通过在其 `Register` 方法中把一个 `web.Errors` 传给 `app.Errors` 来配置自己的错误。你的应用的 `Errors` 选项在所有包的选项之后应用，所以你的 `Render` 先于包的 `Render` 运行，而你的 `Respond` 最后看到响应。想进一步了解如何在包中注册错误，请查阅包开发指南中关于[错误](/go/docs/packages#errors)的章节。

<a name="inspecting-errors"></a>
### 检查错误

在错误处理程序的各个函数以及测试中，你可以用下面这些函数检查错误：

| 函数 | 返回 |
| --- | --- |
| `web.StatusOf(err)` | 该错误响应时使用的状态码（比如 `402`）；对于没有选定状态码的错误则为 `500`。 |
| `web.PublicMessage(r, err)` | 该错误的响应向用户显示的消息。 |
| `errors.Is(err, billing.ErrBelowMinimum)` | 该错误是否就是或包装了 `billing.ErrBelowMinimum`。 |
| `errors.AsType[*billing.DeclinedError](err)` | 底层的 `*billing.DeclinedError`（如果有的话）。 |
| `err.Error()` | 它的完整消息，包括你包装在它外面的所有上下文。 |

<a name="testing-errors"></a>
## 测试错误

在 [HTTP 测试](/go/docs/testing)中，每个响应都保留着渲染它时所依据的错误，所以你可以直接对错误做断言，而不必匹配 HTML 文本。用 `AssertError` 以 `errors.Is` 检查被渲染的错误，用 `AssertReportedWhere` 检查请求是否上报了给定类型的错误（包括传给 `r.Report` 的错误），用 `AssertNothingReported` 验证完全没有故障被上报：

```go
package feature_test

import (
	"fmt"
	"net/http"
	"net/url"
	"strings"
	"testing"

	"go.laravel.com/httpclient"
	"go.laravel.com/httpclienttest"
	"go.laravel.com/model"

	"app/billing"
	"app/models"
	"app/tests"
)

func TestASmallChargeIsRejected(t *testing.T) {
	client := tests.New(t)

	client.Post("/checkout", url.Values{"amount": {"10"}}).
		AssertStatus(http.StatusUnprocessableEntity).
		AssertError(billing.ErrBelowMinimum).
		AssertNothingReported()
}

func TestProductsShowWithoutRecommendations(t *testing.T) {
	client := tests.New(t)
	httpclienttest.New(client).
		Respond("recommendations.example.com/*", httpclienttest.FailedConnection())

	product := models.Product{Name: "Desk lamp"}
	if err := model.Create(client.Context(), &product); err != nil {
		t.Fatal(err)
	}

	client.Get(fmt.Sprintf("/products/%d", product.ID)).
		AssertOK().
		AssertReportedWhere(func(err *httpclient.ConnectionError) bool {
			return strings.HasPrefix(err.URL, "https://recommendations.example.com/")
		})
}
```

`AssertReportedWhere` 会像 `errors.AsType` 那样找出一个类型与其函数参数相符的已上报错误，并在函数返回 `true` 时通过。要检查渲染响应时所依据的错误的类型和字段，使用 `AssertErrorWhere`。要以 `errors.Is` 检查某个已上报的错误，使用 `AssertReported`；对于不应被上报的错误，使用 `AssertNotReported`：

```go
client.Post("/checkout", url.Values{"card": {"4000000000000002"}}).
	AssertErrorWhere(func(err *billing.DeclinedError) bool {
		return err.Reason == "insufficient funds"
	}).
	AssertNotReported(billing.ErrBelowMinimum)
```

当 `laravel.Report` 在请求之外上报错误时（比如在测试用 `client.Attempt` 运行的任务（job）中），没有哪个响应持有该错误。这时改为在测试客户端上调用 `AssertReported`，它记录了应用在测试期间上报的每一个错误：

```go
client.Attempt(jobs.PublishPost{PostID: post.ID}).AssertSucceeded()
client.AssertReported(search.ErrUnavailable)
```

被测应用运行在调试模式下，并把日志写到测试中，所以当某个请求以你意料之外的 `500` 失败时，测试的输出会显示导致它的错误。
