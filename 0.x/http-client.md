# HTTP 客户端

- [简介](#introduction)
- [发起请求](#making-requests)
    - [响应](#responses)
    - [请求数据](#request-data)
    - [附加文件](#attaching-files)
    - [请求头](#headers)
    - [认证](#authentication)
    - [基础 URL 与可复用的客户端](#base-urls-and-reusable-clients)
    - [URL 参数](#url-parameters)
    - [超时](#timeouts)
    - [重试](#retries)
    - [错误处理](#error-handling)
- [并发请求](#concurrent-requests)
- [流式响应](#streaming-responses)
    - [服务器发送事件](#server-sent-events)
- [配置客户端](#configuring-the-client)
    - [传输层选项](#transport-options)
    - [专用客户端](#dedicated-clients)
- [日志](#logging)
- [测试](#testing)
    - [模拟响应](#faking-responses)
    - [响应序列](#response-sequences)
    - [模拟回调](#fake-callbacks)
    - [模拟流式响应](#faking-streamed-responses)
    - [检查请求](#inspecting-requests)
    - [漏网请求](#stray-requests)

<a name="introduction"></a>
## 简介

大多数应用都会调用其他服务的 API。例如，你可能要获取用户的 GitHub 个人资料、通过支付服务商扣款，或者向客户的 webhook 发送数据。Laravel 的 HTTP 客户端会为每个请求设置超时，在你要求时重试请求，并把失败转换成可以用 `web.Fail` 返回的错误。在测试中，你可以模拟每一个响应，这样测试套件永远不会访问网络。

该客户端位于 `httpclient` 包中，基于 `net/http` 构建。

<a name="making-requests"></a>
## 发起请求

要发起请求，请调用 `Get`、`Post`、`Put`、`Patch`、`Delete` 或 `Head`，并传入上下文和 URL。例如，下面这个处理器会获取一份 GitHub 个人资料：

```go
package profiles

import (
	"go.laravel.com/httpclient"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	res, err := httpclient.Get(r, "https://api.github.com/users/taylorotwell")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

发送请求时会读取整个响应体。无论状态码是什么，你都会拿到响应，因此 `404` 或 `500` 并不算错误。只有当请求无法发出或始终没有收到响应时，错误才不为 nil。要把失败的状态码当作错误处理，请查阅[错误处理](#error-handling)一节。对于其他 HTTP 方法，请使用 `Send(ctx, method, url)`。

你可以在处理器、控制台命令、队列任务（job）和监听器中发送请求。上下文携带着应用的客户端，因此你的[设置](#configuring-the-client)和测试中的[模拟](#testing)会应用到每个请求上。处理器传入 `r`，而任务（job）、监听器或命令则传入它收到的 `ctx`。当你在自己的 goroutine 中执行工作时，请使用 [`task.Run`](/go/docs/tasks#running-work-concurrently)，并用它交给你的 `ctx` 发送每个请求。

<a name="responses"></a>
### 响应

`*httpclient.Response` 以字段的形式保存响应的 `Status`、`Header`、`Body` 和最终的 `URL`。它还提供以下方法用于检查响应：

| 方法 | 返回值 |
| --- | --- |
| `Successful()` | 状态码是否为 2xx |
| `Redirect()` | 状态码是否为 3xx |
| `Failed()` | 状态码是否为 4xx 或 5xx |
| `ClientError()`、`ServerError()` | 状态码是否为 4xx，或是否为 5xx |
| `Text()` | 字符串形式的响应体 |
| `JSON[T]()` | 解码后的值；当响应体不是符合 `T` 的 JSON 时返回错误 |
| `EnsureSuccessful()` | 状态码不是 2xx 时返回 `*StatusError` |

要读取 JSON 响应体，请把它解码到你自己的结构体中。请为结构体的字段加上 `json` 标签，因为 Laravel 使用 `encoding/json/v2` 解码 JSON，它对名称进行精确匹配。如果只需要一两个字段，也可以解码为 `map[string]any`：

```go
type GitHubUser struct {
	Login string `json:"login"`
	Name  string `json:"name"`
}

user, err := res.JSON[GitHubUser]()
if err != nil {
	return web.Fail(err)
}

raw, err := res.JSON[map[string]any]()
if err != nil {
	return web.Fail(err)
}

name := raw["name"]
```

当你预期得到 2xx 的 JSON 响应，并且不需要自己检查响应头或状态码时，可以调用 `GetJSON`、`PostJSON`、`PutJSON`、`PatchJSON` 或 `DeleteJSON`。这些方法在状态码不是 2xx 时都会以 `*StatusError` 失败，否则把响应体解码为目标类型：

```go
user, err := httpclient.Token(token).
	GetJSON[GitHubUser](r, "https://api.github.com/user")
```

<a name="request-data"></a>
### 请求数据

大多数 API 接收 JSON。要发送 JSON 请求体，请使用 `JSON`，它接收任何 `encoding/json/v2` 能够编码的值：

```go
res, err := httpclient.JSON(map[string]string{"name": "Steve", "role": "Network Administrator"}).
	Post(r, "https://example.com/users")
```

要添加查询参数，可以链式调用 `QueryParam` 逐个添加，或者给 `Query` 传入一个 `url.Values`。每次调用都会把参数追加到 URL 中已有的参数之后：

```go
res, err := httpclient.QueryParam("name", "Taylor").
	QueryParam("page", "2").
	Get(r, "https://example.com/users")
```

要发送表单而不是 JSON，请使用 `Form`。要发送任意内容类型的原始请求体，请使用 `Body`。要发送磁盘上的文件而不把整个文件读入内存，请使用 `BodyFile`，它会相对于应用的基础路径解析相对路径：

```go
res, err := httpclient.Form(url.Values{"name": {"Sara"}, "role": {"Privacy Consultant"}}).
	Post(r, "https://example.com/users")

res, err = httpclient.Body([]byte("Remember the milk."), "text/plain").
	Put(r, "https://example.com/notes/1")

res, err = httpclient.BodyFile("storage/app/backup.zip", "application/zip").
	Put(r, "https://example.com/backups/latest")
```

<a name="attaching-files"></a>
### 附加文件

有些 API 接收文件，比如要存储的报表或要处理的图片。要以 multipart 表单的形式上传文件，请给 `Attach` 传入表单字段的名称和一个 `httpclient.Attachment`。客户端会把所有 `Form` 字段与文件一起发送：

```go
res, err := httpclient.Attach("report", httpclient.AttachFile("storage/app/reports/q3.pdf")).
	Form(url.Values{"quarter": {"Q3"}}).
	Post(r, "https://example.com/reports")
```

`httpclient.AttachFile` 以流的方式从磁盘发送文件，并相对于应用的基础路径解析相对路径。`httpclient.AttachData(data, "avatar.png")` 则以你指定的文件名发送已在内存中的字节。客户端会根据文件名猜测每个文件的内容类型。要发送不同的名称或内容类型，请使用 `As` 和 `WithMime`：

```go
httpclient.AttachFile("storage/app/exports/1234.tmp").As("export.csv").WithMime("text/csv")
```

要转发用户上传的文件，请附加该上传文件的 `Attachment()`。这个附件会保留用户给出的文件名，以及由文件字节内容判定出的内容类型。例如，下面这个处理器把上传的照片转交给一个存储服务：

```go
type PhotoForm struct {
	Photo *web.Upload `json:"photo"`
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[PhotoForm]()
	if err != nil {
		return web.Fail(err)
	}

	_, err := httpclient.EnsureSuccessful().
		Attach("photo", form.Photo.Attachment()).
		Post(r, "https://storage.example.com/photos")
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

请在处理器内部转发上传的文件，而不要放到队列任务或 `r.Background` 中，因为一旦响应发送完毕，Laravel 就会[删除上传的文件](/go/docs/requests#keeping-uploaded-files)。

<a name="headers"></a>
### 请求头

许多 API 要求带上它们自己的请求头，比如租户标识或幂等键。要添加一个请求头，请使用 `Header`。要一次添加多个，请使用 `Headers`。每个请求头都会替换之前设置的同名请求头：

```go
res, err := httpclient.Headers(map[string]string{"X-Tenant": "acme", "X-Locale": "en"}).
	Header("Idempotency-Key", "user-1234").
	JSON(map[string]string{"name": "Taylor"}).
	Post(r, "https://example.com/users")
```

要说明你期望返回的内容类型，请使用 `Accept`；如果是 JSON，则使用 `AcceptJSON`：

```go
res, err := httpclient.AcceptJSON().Get(r, "https://example.com/users")

res, err = httpclient.Accept("text/csv").Get(r, "https://example.com/reports/monthly")
```

<a name="authentication"></a>
### 认证

大多数 API 要求每个请求都带上密钥或令牌。要在 `Authorization` 请求头中发送 bearer 令牌（`Authorization: Bearer <token>`），请使用 `Token`：

```go
res, err := httpclient.Token("your-token").Get(r, "https://api.github.com/user")
```

如果 API 使用的是 HTTP 基本认证，请把用户名和密码传给 `BasicAuth`：

```go
res, err := httpclient.BasicAuth("taylor@laravel.com", "secret").Get(r, "https://example.com/user")
```

对于要求把密钥放在自定义请求头中的 API，请用 `Header` 发送该请求头：

```go
res, err := httpclient.Header("X-Api-Key", "your-api-key").Get(r, "https://api.example.com/events")
```

在生产应用中，不要把密钥和令牌写进源代码。请在 `services.New` 中从[你自己的设置](/go/docs/configuration#your-own-settings)里读取它们，并保存到应用的服务上：

```go
// services/services.go
type Services struct {
	GitHubToken string
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{GitHubToken: env.String("GITHUB_TOKEN", "")}
}
```

之后，处理器就可以通过 [`services.From(r)`](/go/docs/handlers#handlers-with-dependencies) 读取令牌：

```go
package profiles

import (
	"go.laravel.com/httpclient"
	"go.laravel.com/web"

	"app/services"
)

func Show(r *web.Request) *web.Response {
	res, err := httpclient.Token(services.From(r).GitHubToken).Get(r, "https://api.github.com/user")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

<a name="base-urls-and-reusable-clients"></a>
### 基础 URL 与可复用的客户端

当你在多个地方调用同一个 API 时，只需把客户端配置一次。每个选项都会返回一个新的客户端，而调用它的那个客户端保持不变，因此配置好的客户端就是一个模板，发往该 API 的每个请求都从它开始。客户端可以安全地在多个 goroutine 之间共享，因此你可以在[服务](/go/docs/services)中一次性构建它，并配置好基础 URL、令牌和错误处理：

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

请像这里的 `BaseURL` 一样，从 `httpclient` 包的某个函数开始构建模板，而不是从 `httpclient.New` 开始。这样，模板的请求会经过发送请求时所用上下文中的应用客户端，你的[测试](#testing)也就仍然可以模拟它们。

在处理器中，使用相对 URL 从模板发送请求，客户端会相对于基础 URL 解析它们：

```go
func Dashboard(r *web.Request) *web.Response {
	github := services.From(r).GitHub

	user, err := github.Get(r, "/user")
	if err != nil {
		return web.Fail(err)
	}

	repos, err := github.Query(url.Values{"per_page": {"100"}}).Get(r, "/user/repos")
	if err != nil {
		return web.Fail(err)
	}

	// ...
}
```

<a name="url-parameters"></a>
### URL 参数

不要用 `fmt.Sprintf` 把用户输入拼接成 URL，因为像 `../admin` 这样的值会改变你请求的路径。正确的做法是在 URL 中写入 `{name}` 占位符，并把每个占位符的名称及其值依次传给 `URLParameters`。客户端会把每个值编码为单个路径段：

```go
res, err := httpclient.URLParameters("owner", "laravel", "repo", "framework").
	Get(r, "https://api.github.com/repos/{owner}/{repo}")
```

要插入一个不经编码的值（比如完整的基础 URL），请写成 `{+name}`。例如，`{+api}/users` 搭配 `"api", "https://api.example.com/v2"` 会请求 `https://api.example.com/v2/users`。

<a name="timeouts"></a>
### 超时

一个缓慢的服务不应该让你的用户无限期地等待。默认情况下，一个请求最多等待 30 秒以获取完整的响应，最多等待 10 秒以建立连接。要修改单个请求的时限，请使用 `Timeout`：

```go
res, err := httpclient.Timeout(3*time.Second).Get(r, "https://example.com")
```

超时的请求会返回 `*httpclient.ConnectionError`，其 `Timeout()` 方法返回 `true`。要修改请求等待建立连接的时长，请使用 `ConnectTimeout`。当请求的上下文结束时（例如访客离开了页面），请求也会停止。要修改所有请求的默认值，请[配置客户端](#configuring-the-client)。

<a name="retries"></a>
### 重试

服务有时会短暂失败（例如在部署期间或负载很高时），而同样的请求一秒钟之后就能成功。要在请求无法连接或得到 2xx 之外的状态码时再试一次，请使用 `Retry`。给 `Retry` 传入尝试的次数以及两次尝试之间的等待时长。如果给出多个等待时长，客户端会依次使用它们，之后重复使用最后一个：

```go
res, err := httpclient.JSON(map[string]string{"event": "order.shipped"}).
	Retry(3, 100*time.Millisecond).
	Post(r, "https://example.com/webhooks")

res, err = httpclient.Retry(
	5,
	100*time.Millisecond,
	200*time.Millisecond,
	400*time.Millisecond,
	800*time.Millisecond,
).Get(r, "https://example.com")
```

当每次尝试都失败时，请求返回最后一次尝试的错误。

被限流或过载的服务通常会告诉你什么时候再来。当 `429` 或 `503` 响应带有 `Retry-After` 请求头（以秒数或日期表示）时，只要这段等待时间没有超出请求的[超时](#timeouts)或 `TotalTimeout`，客户端在下一次尝试之前至少会等待这么久。否则，客户端会停止重试并返回该响应的错误，这样你就可以自行处理或稍后再试。

每次尝试都有各自的[超时](#timeouts)，因此多次重试可能会让页面等待的时间远超你的预期。要把所有尝试以及它们之间的等待时间一并加以限制，请使用 `TotalTimeout`：

```go
res, err := httpclient.Timeout(2*time.Second).
	Retry(5, 200*time.Millisecond, 400*time.Millisecond, 800*time.Millisecond).
	TotalTimeout(5*time.Second).
	Get(r, "https://api.github.com/users/taylorotwell")
```

当 `TotalTimeout` 为 5 秒时，如果还剩 3 秒，客户端会遵守 3 秒的 `Retry-After`，即使每次尝试最多只能用 2 秒。而 24 小时的 `Retry-After` 则会立即返回错误。

要只重试某些失败，请使用 `RetryWhen`。它的函数会收到失败的那次尝试的错误以及尝试的序号（从 1 开始计数）。例如，下面这个请求只在无法连接时才重试：

```go
res, err := httpclient.Retry(3, 100*time.Millisecond).
	RetryWhen(func(err error, attempt int) bool {
		_, unreachable := errors.AsType[*httpclient.ConnectionError](err)

		return unreachable
	}).
	Get(r, "https://example.com")
```

> [!WARNING]
> 重试会把同一个请求再发送一次。只应重试可以安全重复的请求，比如读取操作，或带有幂等键的支付请求。

<a name="error-handling"></a>
### 错误处理

4xx 或 5xx 响应本身并不是错误。不过通常情况下，没有成功的响应，你的代码就无法继续执行。要把失败的状态码当作错误处理，请在客户端上调用 `EnsureSuccessful`。这样，对于 2xx 之外的任何状态码，发送请求都会返回 `*httpclient.StatusError`：

```go
res, err := httpclient.EnsureSuccessful().Get(r, "https://api.github.com/users/taylorotwell")
```

你也可以在已经检查过的响应上调用 `res.EnsureSuccessful()`。客户端会返回以下错误：

| 错误 | 发生时机 |
| --- | --- |
| `*httpclient.ConnectionError` | 没有收到响应，原因是主机无法访问、TLS 失败或请求超时 |
| `*httpclient.StatusError` | 使用了 `EnsureSuccessful` 或 `Retry`，且状态码在 2xx 之外。其 `Response` 字段保存着响应 |
| `*httpclient.DecodeError` | `JSON` 无法把响应体解码为你给定的值 |
| 其他任何错误 | 请求无法发出（例如 URL 或请求头无效） |

要处理特定的失败，比如超时或用户不存在，请用 `errors.As` 匹配错误：

```go
res, err := httpclient.EnsureSuccessful().Get(r, "https://api.github.com/users/taylorotwell")

var failed *httpclient.ConnectionError
var status *httpclient.StatusError
switch {
case errors.As(err, &failed) && failed.Timeout():
	// ...
case errors.As(err, &status) && status.Response.Status == http.StatusNotFound:
	// ...
case err != nil:
	return web.Fail(err)
}
```

当处理器返回 `web.Fail(err)` 时，Laravel 会[报告](/go/docs/errors)该错误并响应 `500`。报告中会指明 URL，并显示响应体的开头部分：

```text
httpclient: the request to https://api.example.com/users returned 404 Not Found: {"message":"Not found"}
```

<a name="concurrent-requests"></a>
## 并发请求

有时你需要多个互不依赖的响应，比如一个仓库及其最新的发布版本。逐个发送请求会让用户依次等待每一个请求。更好的做法是为每个请求向 [`task.Run`](/go/docs/tasks#running-work-concurrently) 传入一个函数，它会同时运行这些函数，并在它们全部返回后返回。每个函数用它收到的 `ctx` 发送请求：

```go
package releases

import (
	"context"

	"go.laravel.com/httpclient"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	var repo, release *httpclient.Response
	err := task.Run(r,
		func(ctx context.Context) (err error) {
			repo, err = httpclient.EnsureSuccessful().
				Get(ctx, "https://api.github.com/repos/laravel/framework")
			return err
		},
		func(ctx context.Context) (err error) {
			release, err = httpclient.EnsureSuccessful().
				Get(ctx, "https://api.github.com/repos/laravel/framework/releases/latest")
			return err
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	// ...
}
```

当其中一个请求失败时，`task.Run` 会结束另一个函数的上下文，这样仍在等待的请求会提前停止，并且 `task.Run` 会返回失败请求的错误。

发送大量请求时，你可能想限制同时运行的请求数量，以免把 API 压垮。[`task.Map`](/go/docs/tasks#limiting-how-many-run-at-once) 会为每个元素调用一次函数，同时运行的数量不超过你给定的值，并按元素的顺序返回结果：

```go
orgs := []string{"laravel", "golang", "kubernetes"}
responses, err := task.Map(
	r,
	orgs,
	5,
	func(ctx context.Context, org string) (*httpclient.Response, error) {
		return httpclient.URLParameters("org", org).Get(ctx, "https://api.github.com/orgs/{org}")
	},
)
if err != nil {
	return web.Fail(err)
}
```

<a name="streaming-responses"></a>
## 流式响应

发送请求时会把整个响应体读入内存。对于大文件下载，或者分片返回结果的 API（比如以流式输出回复的 AI 模型），请改用 `Stream`。`Stream` 除了 URL 之外还接收 HTTP 方法，并在响应头到达后立即返回标准的 `*http.Response`，这样你就可以在响应体到达时边收边读。用完后请关闭响应体。

例如，下面这个处理器把一份很大的导出文件写入你的 [`local` 磁盘](/go/docs/filesystem#streaming-large-files)，而不会把整份导出文件保存在内存中：

```go
res, err := httpclient.EnsureSuccessful().
	Stream(r, http.MethodGet, "https://example.com/exports/orders.csv")
if err != nil {
	return web.Fail(err)
}
defer res.Body.Close()

if err := storage.Use("local").WriteStream(r, "exports/orders.csv", res.Body); err != nil {
	return web.Fail(err)
}
```

使用流式传输时，[超时](#timeouts)限制的是每次等待后续响应体内容的时间，而不是整个响应体的时间，因此一个持续发送数据的长流永远不会超时。如果流停止发送数据，下一次读取会以 `*httpclient.ConnectionError` 失败。

<a name="server-sent-events"></a>
### 服务器发送事件

许多 AI 和实时 API 会以[服务器发送事件](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)的形式流式返回回复，这样聊天页面就可以在模型写出每个词时把它显示出来。`httpclient.Events` 从响应体中读取事件，并在每个事件完整到达后把它交给你。每个事件都保存着它的 `Data`，其 `JSON` 方法可以解码这些数据。

例如，下面这个处理器请 OpenAI 写一首俳句，并把回复的每个片段作为处理器自己的[事件流](/go/docs/responses#event-streams)转发给浏览器。处理器会在事件发送之前返回，因此它交给 `web.StreamEvents` 的函数会在回复结束后关闭 OpenAI 的响应体：

```go
package chat

import (
	"net/http"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"

	"app/services"
)

type completionChunk struct {
	Choices []struct {
		Delta struct {
			Content string `json:"content"`
		} `json:"delta"`
	} `json:"choices"`
}

func Show(r *web.Request) *web.Response {
	res, err := httpclient.Token(services.From(r).OpenAIKey).
		JSON(map[string]any{
			"model":    "gpt-6.2-sol",
			"stream":   true,
			"messages": []map[string]string{{"role": "user", "content": "Write a haiku about Go."}},
		}).
		EnsureSuccessful().
		Stream(r, http.MethodPost, "https://api.openai.com/v1/chat/completions")
	if err != nil {
		return web.Fail(err)
	}

	return web.StreamEvents(func(send func(web.Event) error) error {
		defer res.Body.Close()

		for event, err := range httpclient.Events(res.Body) {
			if err != nil {
				return err
			}
			if event.Data == "[DONE]" {
				return nil
			}

			chunk, err := event.JSON[completionChunk]()
			if err != nil || len(chunk.Choices) == 0 {
				continue
			}

			if err := send(web.Event{Data: chunk.Choices[0].Delta.Content}); err != nil {
				return err
			}
		}

		return nil
	})
}
```

<a name="configuring-the-client"></a>
## 配置客户端

应用发送的每个请求，无论是从 `httpclient.Get` 开始，还是从服务中的某个模板开始，都会经过应用的客户端。共享同一个客户端可以让整个应用的请求复用连接、默认超时和钩子。客户端从以下默认值开始，它们对大多数应用来说已经足够：

| 设置 | 默认值 |
| --- | --- |
| 超时 | 30 秒 |
| 连接超时 | 10 秒 |
| 重定向 | 最多 10 次 |
| `User-Agent` | `Laravel-Go/` 加上框架的版本号 |

要为所有请求修改这些设置，请在 `bootstrap/app.go` 的 `laravel.Options` 中设置 `HTTP`。你的函数会收到 Laravel 的客户端，并返回应用要使用的客户端：

```go
HTTP: func(client *httpclient.Client) *httpclient.Client {
	return client.
		Timeout(10 * time.Second).
		ConnectTimeout(5 * time.Second).
		UserAgent("Acme/1.0").
		BeforeSending(func(req *http.Request) error {
			req.Header.Set("X-Tenant", "acme")

			return nil
		}).
		AfterResponse(func(res *httpclient.Response) {
			slog.Debug("API response", "status", res.Status)
		})
},
```

请基于你收到的客户端来构建要返回的客户端，而不是基于 `httpclient.New`，这样你的测试仍然可以模拟它的请求。

钩子让你可以检查或修改经过客户端的每个请求和响应。`BeforeSending` 钩子按照添加的顺序，在每次尝试发送之前运行，钩子返回错误会使请求失败。`AfterResponse` 钩子会看到返回的每个响应，包括每次重试得到的响应以及测试中模拟的响应。如果钩子要对请求体签名，请用 `req.GetBody` 读取请求体，这样请求仍然有请求体可以发送。

如果某个 `BeforeSending` 钩子只应作用于一个 API（比如添加凭证的钩子），请在修改请求之前检查请求的 URL：

```go
client.BeforeSending(func(req *http.Request) error {
	if req.URL.Host == "api.example.com" {
		req.Header.Set("Authorization", "Bearer secret")
	}

	return nil
})
```

<a name="transport-options"></a>
### 传输层选项

当某个 API 需要连接选项（比如代理、私有证书颁发机构或客户端证书）时，请给 `Transport` 传入你自己的、带有这些选项的 `*http.Transport`。`Transport` 也接收任何包装了其他 `http.RoundTripper` 的 `http.RoundTripper`，比如用于记录指标的实现。要改变客户端跟随重定向的方式，请给 `CheckRedirect` 传入一个策略，它的工作方式与 `http.Client` 的 `CheckRedirect` 字段相同。要完全不跟随重定向，请返回 `http.ErrUseLastResponse`：

```go
transport := http.DefaultTransport.(*http.Transport).Clone()
transport.TLSClientConfig = &tls.Config{RootCAs: pool}

api := httpclient.Transport(transport).CheckRedirect(func(*http.Request, []*http.Request) error {
	return http.ErrUseLastResponse
})
```

拥有自己传输层的客户端会维护它自己的连接，与应用的其他请求相互独立。

<a name="dedicated-clients"></a>
### 专用客户端

有时某一个集成需要自己的 `User-Agent`、更长的超时、私有证书或重定向策略，而你并不希望把这些应用到每个请求上。这种情况下，请从 `httpclient` 包的某个函数开始构建一个专用客户端，并用它发送该集成的请求。

由于拥有自己传输层的客户端会维护它自己的连接，请不要在每个处理器内部构建它。正确的做法是在[服务](/go/docs/services)中一次性构建，并在需要的地方读取它：

```go
// services/services.go
type Services struct {
	Reports *httpclient.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Reports: httpclient.BaseURL("https://reports.example.com").
			Timeout(60 * time.Second).
			UserAgent("Acme Reports/1.0").
			EnsureSuccessful(),
	}
}
```

```go
func Monthly(r *web.Request) *web.Response {
	res, err := services.From(r).Reports.Get(r, "/monthly")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

即使请求经过的是专用客户端，你的[测试](#testing)仍然可以模拟它们。

<a name="logging"></a>
## 日志

每个请求都会记录一行 `debug` 日志，显示它的方法、URL、状态码和 `duration_ms`，或者导致它失败的错误。要查看这些日志，请设置 `LOG_LEVEL=debug`。日志和错误消息中的 URL 会略去凭证和查询字符串，因为 API 密钥经常出现在那里。

当你[导出链路追踪数据](/go/docs/tracing#traces-across-services)时，每个请求及其重试构成一个 span。每次尝试都会发送 W3C `traceparent` 请求头，这样你调用的服务就可以加入这条链路。

<a name="testing"></a>
## 测试

<a name="faking-responses"></a>
### 模拟响应

你的测试不应该等待其他服务，也不应该真的去扣款。`httpclienttest.New` 会在测试的应用中安装一个 fake。fake 在不访问网络的情况下应答应用的请求，并记录每个请求以供断言使用。默认情况下，每个请求都会得到一个空的 `200` 响应：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/httpclienttest"

	"app/tests"
)

func TestShowsAGitHubProfile(t *testing.T) {
	client := tests.New(t)
	github := httpclienttest.New(client)

	client.Get("/profile").AssertOK()

	github.AssertSentCount(1)
}
```

每个测试的应用都有自己的 fake，因此并行运行的测试绝不会共享 fake。一个应用只接受一个 fake，对同一个测试客户端第二次调用 `httpclienttest.New` 会使测试失败，所以请为测试调用的每个 API 在这唯一的fake上各配置一个模式。fake 也会应答测试自身通过 `client.Context()` 发送的请求（例如调用某个任务（job）的 `Handle`）。

要模拟特定的 URL，请把 URL 模式传给 `Respond`。模式可以匹配 URL 中的任意位置，`*` 可以匹配任意内容。每个请求都会得到第一个与之匹配的模式所对应的应答。`httpclienttest.Status`、`Text` 和 `JSON` 用于创建响应，`WithStatus`、`WithHeader` 和 `WithBody` 用于修改响应：

```go
github := httpclienttest.New(client).
	Respond("api.github.com/users/*", httpclienttest.JSON(map[string]string{
		"login": "taylorotwell",
		"name":  "Taylor Otwell",
	})).
	Respond("api.stripe.com/*", httpclienttest.JSON(map[string]string{
		"error": "card_declined",
	}).WithStatus(402)).
	Respond("example.com/health", httpclienttest.Status(503)).
	Respond("*", httpclienttest.Text("Hello World"))
```

要测试主机无法访问时的情况，请使用 `httpclienttest.FailedConnection()`。与其模式匹配的请求会以 `*httpclient.ConnectionError` 失败：

```go
github := httpclienttest.New(client).Respond("api.github.com/*", httpclienttest.FailedConnection())
```

模拟的请求和真实请求一样会经过客户端的钩子和重试，但两次重试之间不会等待。

> [!NOTE]
> fake 应答的是通过 Laravel 的 HTTP 客户端发送的请求。它不会模拟那些自行发起请求的库，比如自带 `http.Client` 的 SDK。要了解如何让这类库指向测试启动的服务器，请查阅测试指南中关于[替换依赖](/go/docs/testing#replacing-dependencies)的部分。

<a name="response-sequences"></a>
### 响应序列

要测试会重试的代码，你可能希望某个 URL 先失败几次，然后再成功。`httpclienttest.NewSequence` 会依次把下一个应答交给每个请求：

```go
github := httpclienttest.New(client).Respond("api.github.com/*", httpclienttest.NewSequence(
	httpclienttest.FailedConnection(),
	httpclienttest.Status(503),
	httpclienttest.JSON(map[string]string{"login": "taylorotwell"}),
))
```

序列用完之后，它的请求会以 `httpclient.ErrNotFaked` 失败。如果想继续应答，请给 `WhenEmpty` 传入用于之后所有请求的应答。`WhenEmpty` 接收任何应答，包括响应、`FailedConnection()` 或 [`AnswerFunc`](#fake-callbacks)：

```go
httpclienttest.NewSequence(httpclienttest.Text("Hello World")).
	WhenEmpty(httpclienttest.JSON(map[string]string{"error": "not_found"}).WithStatus(404))
```

<a name="fake-callbacks"></a>
### 模拟回调

有时应答取决于请求本身，比如状态码取决于请求发送的令牌。请使用 `httpclienttest.AnswerFunc`，它的函数会收到请求并返回任意应答：

```go
api := httpclienttest.New(client).Respond(
	"api.example.com/*",
	httpclienttest.AnswerFunc(func(req *httpclienttest.Request) httpclienttest.Answer {
		if req.HasHeader("Authorization", "Bearer secret") {
			return httpclienttest.Status(200)
		}

		return httpclienttest.Status(401)
	}),
)
```

该函数可以检查请求的任何部分，使用的是与断言相同的 [`Request` 字段和方法](#inspecting-requests)。

<a name="faking-streamed-responses"></a>
### 模拟流式响应

fake 应答 `Stream` 的方式与应答其他请求相同。要模拟服务器发送事件流，请给响应一个事件流格式的响应体。例如，下面这个测试为[聊天处理器](#server-sent-events)模拟了 OpenAI 的回复。处理器会把回复的每个片段作为它自己的事件发送给浏览器，因此测试会查找每个事件的 `data:` 行：

```go
func TestChatRepliesStream(t *testing.T) {
	client := tests.New(t)
	httpclienttest.New(client).Respond("api.openai.com/*", httpclienttest.Text(
		"data: {\"choices\":[{\"delta\":{\"content\":\"Hel\"}}]}\n\n"+
			"data: {\"choices\":[{\"delta\":{\"content\":\"lo!\"}}]}\n\n"+
			"data: [DONE]\n\n",
	).WithHeader("Content-Type", "text/event-stream"))

	client.Get("/chat").AssertOK().AssertSee("data: Hel").AssertSee("data: lo!")
}
```

<a name="inspecting-requests"></a>
### 检查请求

fake 会记录应用发送的每个请求，包括每次重试。`AssertSent` 接收一个函数，该函数会收到每个请求，只要它对至少一个请求返回 `true`，断言就通过：

```go
github.AssertSent(func(req *httpclienttest.Request) bool {
	return req.Method == http.MethodPost &&
		req.URL == "https://example.com/users" &&
		req.HasHeader("X-Tenant", "acme") &&
		req.Data()["name"] == "Taylor"
})

github.AssertNotSent(func(req *httpclienttest.Request) bool {
	return strings.Contains(req.URL, "/posts")
})
github.AssertSentCount(5)
github.AssertNothingSent()
```

无论是在 `AssertSent` 的函数中还是在[模拟回调](#fake-callbacks)中，`*httpclienttest.Request` 都保存着完整的请求：

| 字段或方法 | 说明 |
| --- | --- |
| `Method` | HTTP 方法（例如 `GET`） |
| `URL` | 完整的 URL，包括基础 URL 和查询字符串 |
| `Header` | 所有请求头，类型为 `http.Header` |
| `HasHeader(name, value)` | 是否发送了值与之完全相同的该请求头 |
| `Body` | 原始请求体，类型为 `[]byte` |
| `Data()` | JSON 对象请求体或表单的字段，类型为 `map[string]any` |
| `JSON[T]()` | 把 JSON 请求体解码为你自己的类型 |
| `Files` | 附加到 multipart 表单的文件 |
| `HasFile(field, name)` | 是否在该表单字段下附加了具有该文件名的文件 |

例如，用 `HasFile` 检查 multipart 上传：

```go
github.AssertSent(func(req *httpclienttest.Request) bool { return req.HasFile("report", "q3.pdf") })
```

对于其他检查，`Sent()` 返回所有请求。`Recorded()` 把每个请求与它的模拟响应配对，没有得到响应的请求所对应的响应为 nil：

```go
recorded := github.Recorded()
if recorded[0].Response.Status != 500 {
	t.Errorf("the first request got %d", recorded[0].Response.Status)
}
```

<a name="stray-requests"></a>
### 漏网请求

没有任何模式匹配的请求会得到一个空的 `200` 响应。要确保测试模拟了它预期的每一个请求，请调用 `PreventStrayRequests`。之后，没有任何模式匹配的请求会以 `httpclient.ErrNotFaked` 失败，错误中会指明该请求的方法和 URL：

```go
github := httpclienttest.New(client).
	Respond("api.github.com/*", httpclienttest.JSON(map[string]string{"login": "taylorotwell"})).
	PreventStrayRequests()
```

要让某些请求真正访问网络（比如发往测试所启动的服务器的请求），请用 `AllowStrayRequests` 放行它们的 URL 模式。这也是测试流在中途停滞或中断的方法：

```go
server := httptest.NewServer(handler)
t.Cleanup(server.Close)

github := httpclienttest.New(client).
	Respond("api.github.com/*", httpclienttest.JSON(map[string]string{"login": "taylorotwell"})).
	AllowStrayRequests(server.URL + "/*")
```
