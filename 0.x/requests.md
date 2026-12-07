# 请求

- [简介](#introduction)
- [访问请求](#accessing-the-request)
- [请求路径、主机与方法](#request-path-host-and-method)
- [请求头](#request-headers)
- [内容协商](#content-negotiation)
- [Cookie](#cookies)
- [输入](#input)
    - [获取输入](#retrieving-input)
    - [查询字符串输入](#query-string-input)
    - [原始请求体与 JSON](#the-raw-body-and-json)
    - [旧输入](#old-input)
- [文件](#files)
    - [获取上传的文件](#retrieving-uploaded-files)
    - [文件名、类型与扩展名](#file-names-types-and-extensions)
    - [保留上传的文件](#keeping-uploaded-files)
- [带类型、经验证的输入](#typed-validated-input)
- [中间件中的输入](#input-in-middleware)
    - [转换输入](#transforming-input)

<a name="introduction"></a>
## 简介

Laravel 的 `web.Request` 让你可以操作应用当前正在处理的 HTTP 请求。通过它，你可以读取请求的 URL、请求头和 Cookie，以及客户端提交的输入和文件。例如，注册表单的处理器可以读取用户输入的姓名和邮箱地址，API 端点可以读取客户端发送的 JSON。

对于大多数表单和 API 端点，你不需要逐个字段地读取。你可以把期望的输入描述为一个结构体，由 Laravel 为你填充该结构体并验证输入。

<a name="accessing-the-request"></a>
## 访问请求

每个[处理器](/go/docs/handlers)和[中间件](/go/docs/middleware)都以当前请求作为第一个参数，所以你可以从 `r` 中读取请求头、Cookie、路由参数和输入：

```go
package users

import (
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	id := r.PathValue("user")
	agent := r.Header.Get("User-Agent")

	// ...
	return web.Text(id + " (" + agent + ")")
}
```

Laravel 会在处理器运行之前读取请求体，所以 JSON 和表单输入已经准备就绪。`web.Request` 内嵌了 Go 的 `*http.Request`，因此你在 `net/http` 中熟悉的字段和方法都保持原有的名称，包括 `r.Method`、`r.URL`、`r.Header` 和 `r.PathValue`。如果某个库需要标准请求，你可以把 `r.Request` 传给它。

请求同时也是一个 `context.Context`。当你执行查询、调用缓存，或调用自己编写的接收 `ctx` 的函数时，直接传入 `r` 本身即可。

<a name="request-path-host-and-method"></a>
## 请求路径、主机与方法

处理器经常需要知道请求被发往何处。例如，你可能会根据请求的路径在导航中高亮当前页面，或者根据它的完整 URL 构建一个链接。路径和方法是标准请求的字段，请求还提供了若干方法用于读取它的 URL 和主机：

```go
import "net/http"

r.URL.Path     // "/users/1"
r.FullURL()    // "https://example.com/users/1?tab=posts"
r.Root()       // "https://example.com"
r.Host         // "example.com",URL 带端口时包含端口
r.Hostname()   // "example.com",不含端口
r.IsSecure()   // 是否通过 HTTPS 发起
r.IP()         // 客户端的 IP 地址，例如 "203.0.113.5"

if r.Method == http.MethodPost {
	// ...
}
```

要检查路径是否匹配某个模式，请使用 `r.Is`。`*` 可以匹配路径的任意部分，所以 `admin/*` 匹配 `/admin/users` 和 `/admin/users/1`。如果传入多个模式，只要路径匹配其中任意一个，`r.Is` 就返回 `true`：

```go
if r.Is("admin/*") {
	// ...
}
```

如果你的应用运行在负载均衡器之后，`r.IP`、`r.Host` 和 `r.IsSecure` 描述的是负载均衡器发给应用的请求，而不是客户端的原始请求。一旦你[把负载均衡器作为代理加以信任](/go/docs/middleware#trusting-proxies)，它们描述的就是客户端的请求了。

有时你会想链接到当前页面，但使用不同的查询字符串，比如对列表排序或翻页的时候。使用 `r.FullURLWithQuery` 添加或替换查询参数，使用 `r.FullURLWithoutQuery` 移除查询参数。例如，在 `https://example.com/users?page=2` 上：

```go
import "net/url"

r.FullURLWithQuery(url.Values{"sort": {"name"}}) // "https://example.com/users?page=2&sort=name"
r.FullURLWithoutQuery("page")                    // "https://example.com/users"
```

要读取路由参数，比如 `/users/{user}` 中的 `{user}`，请使用 `r.PathValue` 或 `r.PathInt`。想进一步了解路由参数，或了解如何用 `r.RouteIs` 检查请求匹配了哪条路由，请查阅路由指南中关于[路由参数](/go/docs/routing#route-parameters)和[访问当前路由](/go/docs/routing#accessing-the-current-route)的章节。

<a name="request-headers"></a>
## 请求头

要读取客户端发送的请求头，比如浏览器的 `User-Agent`，请使用标准的 `r.Header.Get`。当客户端没有发送该请求头时，它返回 `""`。如果你的 API 使用令牌认证客户端，`r.BearerToken` 会从 `Authorization: Bearer` 请求头中读取令牌，没有令牌时同样返回 `""`：

```go
agent := r.Header.Get("User-Agent")

token := r.BearerToken()
```

有时你需要客户端发送的全部请求头，比如在对接某个 webhook 服务商时记录它发给你的内容。`r.Header` 是一个标准的 `http.Header`，即从请求头名称到其各个值的映射，所以你可以遍历它：

```go
import "log/slog"

for name, values := range r.Header {
	slog.InfoContext(r, "Webhook header.", "header", name, "values", values)
}
```

客户端可能为同一个请求头名称发送多个值，比如多次发送 `Accept` 请求头。`r.Header.Get` 只返回第一个值。要读取全部的值，请使用 `r.Header.Values`：

```go
for _, value := range r.Header.Values("Accept") {
	// ...
}
```

<a name="content-negotiation"></a>
## 内容协商

有时同一个 URL 要服务于多种客户端，比如想要 HTML 页面的浏览器和想要 JSON 的脚本。每个客户端都会在它的 `Accept` 请求头中列出它能处理的响应类型，请求提供了几个方法来读取这份列表。

要检查客户端是否接受某种类型，请使用 `r.Accepts`。例如，在提供报表的 CSV 导出之前，你可以先检查客户端能否接收 CSV：

```go
if r.Accepts("text/csv") {
	// 提供 CSV 导出...
}
```

要以客户端偏好的格式作出响应，请把你提供的类型传给 `r.Prefers`。它遵循客户端 `Accept` 请求头中的顺序和质量值，当客户端不接受你提供的任何类型时返回 `""`。没有 `Accept` 请求头的请求会偏好你列出的第一个类型。例如，下面这个处理器对请求 Markdown 的 AI 智能体以 Markdown 形式提供文档页面，对浏览器则以 HTML 形式提供：

```go
package docs

import "go.laravel.com/web"

func Show(r *web.Request) *web.Response {
	markdown := "# Installation\n\nRun `laravel new example-app`."

	if r.Prefers("text/html", "text/markdown") == "text/markdown" {
		return web.Text(markdown).WithHeader("Content-Type", "text/markdown")
	}

	return web.View("docs.page", map[string]any{"markdown": markdown})
}
```

如果你只需要知道是否应该以 JSON 作答，请使用 `r.ExpectsJSON`。对于发往 `routes/api.go` 中路由的每个请求，它都返回 `true`，即使 `curl` 这样的 API 客户端没有发送 `Accept` 请求头；对于任何 `Accept` 请求头偏好 JSON 的请求，它也返回 `true`。Laravel 在决定是否把错误渲染为 JSON 时做的是同样的检查，所以对于同时注册在 `routes/web.go` 和 `routes/api.go` 中的处理器，请使用 `ExpectsJSON`。例如，下面这个处理器对 API 客户端以 JSON 返回文章，对其他所有人则返回一个页面：

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().Get(r)
	if err != nil {
		return web.Fail(err)
	}

	if r.ExpectsJSON() {
		return web.JSON(posts)
	}

	return web.View("posts.index", posts)
}
```

浏览器和包括 Inertia 在内的一些前端库可以在用户点击链接之前就加载目标页面，这样用户点击时页面会立刻出现。这类请求带有 `Sec-Purpose: prefetch` 或 `Purpose: prefetch` 请求头，`r.IsPrefetch` 对它们返回 `true`。用户可能永远不会看到预取的页面，所以请跳过统计页面浏览量之类的副作用：

```go
if !r.IsPrefetch() {
	// 统计页面浏览量...
}
```

<a name="cookies"></a>
## Cookie

要读取某个 Cookie 的值（例如用户选择的配色主题），请使用 `r.CookieValue`。当浏览器没有发送该 Cookie 时，它返回 `""`，所以你可以搭配 `cmp.Or` 来提供默认值：

```go
theme := cmp.Or(r.CookieValue("theme"), "light")
```

要查看 `*http.Cookie` 本身，或者区分空 Cookie 和缺失的 Cookie，请使用 `r.Cookie`，当浏览器没有发送该 Cookie 时它返回 `http.ErrNoCookie`：

```go
if c, err := r.Cookie("theme"); err == nil {
	// ...
}
```

在 `web` 中间件组的路由上，Laravel 会加密你的 Cookie，所以 `r.CookieValue` 和 `c.Value` 中保存的是解密后的值。如果浏览器改动了 Cookie 的值，`r.CookieValue` 返回 `""`，`r.Cookie` 返回 `http.ErrNoCookie`，就像浏览器没有发送它一样。想进一步了解如何设置和删除 Cookie，请查阅 Cookie 指南中关于[发送 Cookie](/go/docs/cookies#sending-cookies) 的章节。

<a name="input"></a>
## 输入

<a name="retrieving-input"></a>
### 获取输入

请求体输入来自 JSON 对象、URL 编码的表单，或 `multipart/form-data` 请求体。读取请求体输入的方式是：定义一个结构体，用 `json` 标签标注你期望的字段。这样处理器只会看到它所要求的内容，查询字符串参数也不会混入表单或 JSON 请求体。当这些字段需要最大长度之类的验证规则时，请使用 [`r.Validate`](#typed-validated-input)。不需要验证规则时，直接用 `r.Bind` 解码请求体：

```go
package users

import "go.laravel.com/web"

type newUser struct {
	Name      string   `json:"name"`
	Email     string   `json:"email"`
	Roles     []string `json:"roles"`
	Subscribe bool     `json:"subscribe"`
}

func Store(r *web.Request) *web.Response {
	input, err := r.Bind[newUser]()
	if err != nil {
		return web.Fail(err)
	}

	// 保存用户...

	return web.RedirectRoute("users.index")
}
```

`r.Bind` 会按字段要求的类型来读取表单文本。例如，`age=42` 会填入一个 `int`，被勾选的复选框所发送的 `on` 会把一个 `bool` 填为 `true`。嵌套的表单字段会填入嵌套的结构体和切片，所以 `address[city]` 填入 `Address` 结构体的 `City` 字段，`items[0][sku]` 填入 `Items` 切片中第一项的 `SKU`。如果请求没有发送某个字段，结构体的该字段保持其零值。如果需要绑定到一个已经填有数据的结构体，请调用 `r.BindInto(&input)`。

如果某个值不符合字段的类型（比如 `age=abc`），`r.Bind` 会返回一个[无效输入](/go/docs/errors#invalid-input)错误，其中列出每个出错的字段，并附带 "The age field must be an integer." 这样的消息。把该错误原样传给 `web.Fail`，Laravel 就会像验证失败时那样作出响应：把浏览器重定向回表单，并给其他客户端返回 `422` 响应。要修改某条消息或给字段起一个更友好的名称，请改用 [`r.Validate`](#typed-validated-input)。

Laravel 的默认中间件会去除每个输入字符串首尾的空白（密码除外），并把空字符串转换为 `nil`，这样用户留空的字段会被视为缺失。查询字符串和请求体都会经过这样的处理。想进一步了解如何关闭其中某一项或豁免某个字段，请查阅中间件指南中关于[自定义默认中间件](/go/docs/middleware#customizing-the-defaults)的章节。

<a name="query-string-input"></a>
### 查询字符串输入

搜索页或列表页通常从查询字符串中读取筛选条件，比如 `/products?status=archived&max_price=50`。把这些参数描述为一个带 `json` 标签的结构体，然后调用 `r.Query` 或 `r.QueryInto`。它们只读取查询字符串，忽略请求可能带有的请求体，并把文本解析为日期、数字、切片以及其他带类型的字段：

```go
package products

import (
	"fmt"

	"go.laravel.com/date"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type ProductFilters struct {
	Q        string     `json:"q"`
	Page     int        `json:"page"`
	Status   string     `json:"status"`
	MaxPrice *float64   `json:"max_price"`
	Since    *date.Date `json:"since"`
}

func (f *ProductFilters) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Page, rule.Min(1)),
		rule.Field(&f.Status, rule.In("active", "archived")),
	)
}

func Index(r *web.Request) *web.Response {
	filters := ProductFilters{Page: 1}
	if err := r.QueryInto(&filters); err != nil {
		return web.Fail(err)
	}

	// 列出产品...

	return web.Text(fmt.Sprintf("Page %d for %q", filters.Page, filters.Q))
}
```

`r.Query` 和 `r.QueryInto` 对可选字段比较宽容。当访客提交了一个空白的搜索表单（`?q=&page=`）或打开了一个过期的书签（`?status=deleted&page=abc&page=0`）时，Laravel 会丢弃有问题的参数，并保留字段的零值（在 `r.QueryInto` 中则保留其初始值，比如上面的 `Page: 1`），而不是让页面失败。

当某个查询参数是必需的（比如 OAuth 回调中的 `code` 和 `state`）时，请在 `Rules()` 中添加 `rule.Required`。如果必需的参数缺失、为空或无效，`r.Query` 会返回一个包装了 `*web.InputError` 的 `400 Bad Request` 错误：API 客户端会收到一个列出各字段错误的 `400` JSON 响应，浏览器则会收到 `400` 错误页面，而不是重定向：

```go
type OAuthCallback struct {
	Code  string `json:"code"`
	State string `json:"state"`
}

func (f *OAuthCallback) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Code, rule.Required),
		rule.Field(&f.State, rule.Required),
	)
}

func Callback(r *web.Request) *web.Response {
	params, err := r.Query[OAuthCallback]()
	if err != nil {
		return web.Fail(err)
	}

	// 用 params.Code 换取令牌，并校验 params.State...
	return web.Redirect("/")
}
```

<a name="the-raw-body-and-json"></a>
### 原始请求体与 JSON

`r.Validate` 和 `r.Bind` 只读取具名字段，所以它们无法读取顶层是数组或单个值的 JSON 请求体，例如 `[{"sku": "A-1", "quantity": 2}]`。要把 JSON 请求体直接解码为任意类型，请调用 `r.JSON[T]()`。对于空的或格式错误的 JSON，它返回一个 `400` 错误，并且会让 `r.Body` 保持可再次读取（要解码到一个已有的值，请使用 `r.JSONInto(&dst)`）：

```go
package orders

import (
	"fmt"

	"go.laravel.com/web"
)

type item struct {
	SKU      string `json:"sku"`
	Quantity int    `json:"quantity"`
}

func Import(r *web.Request) *web.Response {
	items, err := r.JSON[[]item]()
	if err != nil {
		return web.Fail(err)
	}

	// 导入这些条目...

	return web.Text(fmt.Sprintf("Imported %d items", len(items)))
}
```

有时你需要客户端发送的原始字节，例如用于校验 Stripe webhook 的签名。Laravel 会在处理器运行之前读取表单或 JSON 请求体，但会把请求体的字节留在原处，所以你可以像在任何 Go 程序中那样读取 `r.Body`。它保存的是客户端发送的原样请求体，即 Laravel 去除空白之前的内容。对于 JSON 请求体，就是 JSON 文本（`{"name":"  Taylor  "}`）。对于 URL 编码的表单，就是编码后的文本（`name=++Taylor++`）。对于 `multipart/form-data` 请求体，`r.Body` 是空的，因为 Laravel 在读取请求体时会把上传的文件保存到磁盘，而不是把请求体保留在内存中：

```go
import "io"

payload, err := io.ReadAll(r.Body)
if err != nil {
	return web.Fail(err)
}

signature := r.Header.Get("Stripe-Signature")

// 用载荷校验签名...
```

<a name="old-input"></a>
### 旧输入

当表单验证失败时，Laravel 会把表单的输入闪存到 [Session](/go/docs/session#flash-data) 中，这样你就可以用用户之前输入的内容重新填充表单。你的视图通常用 `old` 读取这些旧输入。想了解更多，请查阅模板指南中关于[验证错误与旧输入](/go/docs/templates#validation-errors-and-old-input)的章节。

如果你想在处理器中读取旧输入，请使用 Session 的 `OldInput` 方法。它返回该字段的值，以及旧输入中是否包含该字段：

```go
email, ok := r.Session().OldInput("email")
```

要自行闪存输入（例如在你自己的某项检查失败之后），请带着请求的输入重定向回去。Laravel 永远不会把 `password`、`password_confirmation` 和 `current_password` 字段保留在旧输入中：

```go
return web.Back().WithInput()
```

> [!NOTE]
> 如果你的应用使用 [Inertia](/go/docs/inertia)，就不需要旧输入。Inertia 表单会把用户的输入保留在浏览器中。

<a name="files"></a>
## 文件

<a name="retrieving-uploaded-files"></a>
### 获取上传的文件

当用户上传头像或给文章附加照片时，文件会通过 `multipart/form-data` 请求体到达，所以表单需要设置 `enctype="multipart/form-data"`。在输入结构体上把每个上传文件声明为一个 `*web.Upload` 字段（对于 `<input type="file" name="photos[]" multiple>` 这样的多文件输入，则声明为 `[]*web.Upload`），然后用 `r.Validate` 或 `r.Bind` 读取它。当用户没有选择文件时，`*web.Upload` 字段为 `nil`：

```go
package avatars

import "go.laravel.com/web"

type UpdateAvatar struct {
	Avatar *web.Upload   `json:"avatar"`
	Photos []*web.Upload `json:"photos"`
}

func Update(r *web.Request) *web.Response {
	form, err := r.Bind[UpdateAvatar]()
	if err != nil {
		return web.Fail(err)
	}

	if form.Avatar != nil {
		// ...
	}

	for _, photo := range form.Photos {
		// ...
	}

	return web.Back()
}
```

要在使用文件之前检查它的类型和大小，请在 `Rules()` 中添加文件规则并调用 `r.Validate`。想了解更多，请查阅验证指南中关于[验证文件](/go/docs/validation#files)的章节。

默认情况下，带上传文件的表单最大可以是 16 MiB，并且最多可以上传 20 个文件。如果某条路由需要接受更大的文件，请用 `Limits` 提高它的限制，例如用 `.Limits(web.Limits{Uploads: 100 << 20})` 设为 100 MiB。要允许上传更多文件，请设置 `SERVER_MAX_FILE_UPLOADS` 环境变量。超出任一限制的表单会在处理器运行之前收到 `413` 响应。想了解更多，请查阅路由指南中关于[请求限制](/go/docs/routing#request-limits)的章节。

<a name="file-names-types-and-extensions"></a>
### 文件名、类型与扩展名

`*web.Upload` 会告诉你用户所上传文件的相关信息，包括它的大小和类型：

```go
avatar.Name          // "Taylor's photo.PNG"
avatar.Size          // 以字节为单位
avatar.ContentType() // "image/png"
avatar.Extension()   // "png"
```

Laravel 通过读取文件自身的字节来确定 `ContentType` 和 `Extension`，而不是相信用户给出的文件名。所以请根据 `ContentType` 来决定接受什么。当 Laravel 无法识别文件的类型时，`ContentType` 返回 `application/octet-stream`，`Extension` 返回 `""`。

> [!WARNING]
> `Name` 是用户浏览器发送的名称，其中的目录部分已被去除。永远不要依靠它来判断文件是什么，也永远不要把它用作路径。

有时你会想自己读取上传文件的内容，比如导入 CSV 文件中的联系人。Laravel 把每个上传文件保存为一个临时文件，`Open` 会打开该文件以供读取。例如，下面这个处理器逐行读取上传的 CSV 文件（因此即使文件很大，也不会一次性全部载入内存），并把每一行添加到 `contacts` 表中：

```go
package contacts

import (
	"encoding/csv"
	"errors"
	"io"
	"net/http"

	"go.laravel.com/db"
	"go.laravel.com/web"
)

func Import(r *web.Request) *web.Response {
	var form struct {
		Contacts *web.Upload `json:"contacts"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}
	if form.Contacts == nil {
		return web.Abortf(http.StatusUnprocessableEntity, "Choose a CSV file to import.")
	}

	file, err := form.Contacts.Open()
	if err != nil {
		return web.Fail(err)
	}
	defer file.Close()

	rows := csv.NewReader(file)
	rows.FieldsPerRecord = 2

	for {
		row, err := rows.Read()
		if errors.Is(err, io.EOF) {
			break
		}
		if err != nil {
			return web.Abortf(
				http.StatusUnprocessableEntity,
				"Each row needs a name and an email address.",
			)
		}

		contact := db.Values{"name": row[0], "email": row[1]}
		if err := db.Table("contacts").Insert(r, contact); err != nil {
			return web.Fail(err)
		}
	}

	return web.Back()
}
```

如果某个库要自己读取文件，比如一个接收文件名的图像处理库，请把 `Path` 传给它，`Path` 返回临时文件所在的位置：

```go
path := upload.Path()
```

<a name="keeping-uploaded-files"></a>
### 保留上传的文件

Laravel 把每个上传文件保存为一个临时文件，并在响应发送之后将其删除。要保留某个上传文件，请在处理器返回之前用 `Store` 把它存到你的某个[存储磁盘](/go/docs/filesystem)上。传入请求、磁盘以及用于存放文件的目录，Laravel 会给文件起一个唯一的、随机生成的名称，并带上正确的扩展名：

```go
import "go.laravel.com/storage"

path, err := avatar.Store(r, storage.Use("public"), "avatars")
```

`Store` 返回文件在磁盘上的路径，你可以把它保存到数据库中，以便日后再次找到该文件。

如果你想自己指定文件名，请使用 `StoreAs`，并在目录之后传入名称：

```go
path, err := avatar.StoreAs(r, storage.Use("public"), "avatars", "profile.png")
```

想进一步了解如何存储上传文件，包括先对上传文件进行验证，请查阅文件存储指南中关于[文件上传](/go/docs/filesystem#file-uploads)的章节。

<a name="typed-validated-input"></a>
## 带类型、经验证的输入

要以你自己的类型接收表单输入，请在一个带 `json` 标签的结构体中描述各个字段，给该结构体添加一个 `Rules` 方法，然后在处理器中调用 `r.Validate`。例如，下面这个处理器接收新用户的姓名和邮箱地址：

```go
package users

import (
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type NewUser struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

func (f *NewUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(100)),
		rule.Field(&f.Email, rule.Required, rule.Email),
	)
}

func Store(r *web.Request) *web.Response {
	user, err := r.Validate[NewUser]()
	if err != nil {
		return web.Fail(err)
	}

	// 保存用户...

	return web.RedirectRoute("users.index")
}
```

当输入通过了它的规则时，`Validate` 会填充结构体，处理器继续执行。否则，把错误原样传给 `web.Fail`。Laravel 会带着错误信息和用户输入的内容把浏览器重定向回表单，并给 API 客户端返回一个列出各项错误的 `422` JSON 响应。想进一步了解可以使用的规则，请查阅[验证指南](/go/docs/validation)。

<a name="input-in-middleware"></a>
## 中间件中的输入

[中间件](/go/docs/middleware)同样会收到请求，并使用与处理器相同的方法读取输入。第一次调用 `r.Bind` 或 `r.Validate` 时会读取请求体，所以路由中间件和处理器一样，可以看到表单或 JSON 请求体中的字段。例如，下面这个中间件记录每次登录尝试所用的邮箱地址：

```go
package auth

import (
	"log/slog"

	"go.laravel.com/web"
)

type LogLoginAttempts struct{}

func (LogLoginAttempts) Handle(r *web.Request, next web.Next) *web.Response {
	var form struct {
		Email string `json:"email"`
	}
	if err := r.BindInto(&form); err == nil && form.Email != "" {
		slog.InfoContext(r, "Login attempt.", "email", form.Email)
	}

	return next(r)
}
```

请只在附加到路由或路由组的中间件中读取请求体输入。[全局中间件](/go/docs/middleware#global-middleware)在 Laravel 应用路由的[请求限制](/go/docs/routing#request-limits)之前运行，所以在那里读取请求体输入会使每条路由都受默认限制的约束。要在全局中间件中规范化输入而又不强制加载请求体，请使用 [`r.Transform`](#transforming-input)。

<a name="transforming-input"></a>
### 转换输入

有时中间件应当在所有路由上、每当某个字段被读取时就修改它，同时又不强制加载请求体。为此，请使用 `r.Transform`。Laravel 会用每个值的“点”表示法键名和该值来调用你的函数，并使用函数返回的值。它会先在请求目前已有的输入上运行你的函数，等请求读取了请求体之后，再在请求体的字段上运行一次。Laravel 自带的 `TrimStrings` 和 `ConvertEmptyStrings` 中间件就是这样工作的。例如，下面这个中间件把 `email` 字段转换为小写：

```go
package input

import (
	"strings"

	"go.laravel.com/web"
)

type LowercaseEmails struct{}

func (LowercaseEmails) Handle(r *web.Request, next web.Next) *web.Response {
	r.Transform(func(key string, value any) any {
		if email, ok := value.(string); ok && key == "email" {
			return strings.ToLower(email)
		}

		return value
	})

	return next(r)
}
```

如果你只需要把输入结构体上的特定字段转换为小写或大写，可以直接给这些字段加上 `transform:"lowercase"` 或 `transform:"uppercase"` 标签，而不必编写中间件。想了解更多，请查阅验证指南中关于[转换输入字段](/go/docs/validation#transforming-input-fields)的章节。
