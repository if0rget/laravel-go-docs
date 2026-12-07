# Cookie

- [简介](#introduction)
- [读取 Cookie](#reading-cookies)
- [发送 Cookie](#sending-cookies)
    - [Cookie 属性](#cookie-attributes)
    - [删除 Cookie](#deleting-cookies)
- [Cookie 与加密](#cookies-and-encryption)
    - [将 Cookie 排除在加密之外](#excluding-cookies-from-encryption)
- [测试](#testing)

<a name="introduction"></a>
## 简介

Cookie 让你的应用可以在访客的浏览器中存储小块数据，并在之后的请求中读回来，比如他们偏好的配色主题，或者是否已关闭产品导览。你从请求中读取传入的 Cookie，并把要发出的 Cookie 附加到处理器返回的响应上。每个 Cookie 都是标准的 `*http.Cookie`，而 `cookie` 包会用大多数 Cookie 所需的属性来构建它。

`web` 中间件组中的路由会自动加密并签名 Cookie，所以访客无法读取或篡改它们。`web` 组之外的路由（比如 `routes/api.go` 中的路由）发送的 Cookie 不加密。对于应该留在服务器上的数据，请改用 [Session](/go/docs/session)。

<a name="reading-cookies"></a>
## 读取 Cookie

要从传入的请求中取得 Cookie，在请求上调用 `Cookie`。它返回 `*http.Cookie`；如果浏览器没有发送该 Cookie，则返回 `http.ErrNoCookie`：

```go
package settings

import "go.laravel.com/web"

func Show(r *web.Request) *web.Response {
	theme := "light"
	if c, err := r.Cookie("theme"); err == nil {
		theme = c.Value
	}

	return web.Text("Your theme is " + theme)
}
```

在 `web` 中间件组的路由上，`c.Value` 自动就是解密后的值。如果客户端修改了 Cookie 的值导致解密失败，`r.Cookie` 会返回 `http.ErrNoCookie`。要取得请求发送的所有 Cookie，调用 `r.Cookies`。

<a name="sending-cookies"></a>
## 发送 Cookie

要给发出的响应附加 Cookie，调用 `WithCookie`。给 `cookie.New` 传入 Cookie 的名称、值，以及以 [`time.Duration`](/go/docs/time#lengths-of-time) 表示的有效期，比如 `30*24*time.Hour`：

```go
package settings

import (
	"time"

	"go.laravel.com/cookie"
	"go.laravel.com/web"
)

func Update(r *web.Request) *web.Response {
	return web.Text("Saved").WithCookie(cookie.New("theme", "dark", 30*24*time.Hour))
}
```

每种响应都支持 `WithCookie`，包括重定向、视图和 JSON。例如，更新设置后重定向的处理器可以把 Cookie 直接附加到重定向上：

```go
func Update(r *web.Request) *web.Response {
	return web.Redirect("/settings").WithCookie(cookie.New("theme", "dark", 30*24*time.Hour))
}
```

附加一个 Cookie 会替换响应上已有的名称、路径和域名都相同的 Cookie。[中间件](/go/docs/middleware#middleware-and-responses)也可以给 `next` 返回的响应附加 Cookie。

<a name="cookie-attributes"></a>
### Cookie 属性

要让 Cookie 只保留到访客关闭浏览器为止，用 `cookie.Session` 构建它，或者给 `cookie.New` 传入 `0` 作为有效期。要让 Cookie 在浏览器允许的最长期限内一直保留，使用 `cookie.Forever`。每个 `cookie` 函数返回的都是标准的 `*http.Cookie`，所以你可以通过设置它的字段来自定义其他任何属性：

```go
package settings

import (
	"net/http"
	"time"

	"go.laravel.com/cookie"
	"go.laravel.com/web"
)

func Update(r *web.Request) *web.Response {
	embed := cookie.Session("embed", "1")
	embed.SameSite = http.SameSiteNoneMode
	embed.Secure = true

	return web.Text("Saved").
		WithCookie(cookie.New("theme", "dark", 30*24*time.Hour)).
		WithCookie(cookie.Forever("cookie_consent", "accepted")).
		WithCookie(embed)
}
```

| 函数或字段 | 属性 | 效果 |
| --- | --- | --- |
| `cookie.New(name, value, lifetime)` | `Max-Age` | 让 Cookie 保留这么长时间。传 `0` 则为会话 Cookie。 |
| `cookie.Session(name, value)` | | 让 Cookie 保留到访客关闭浏览器为止。 |
| `cookie.Forever(name, value)` | `Max-Age` | 让 Cookie 保留 400 天，这是浏览器允许的最长期限。 |
| `Expires` | `Expires` | 让 Cookie 保留到某个时间点，比如 `date.EndOfDay(date.Now(r))`。 |
| `Path`、`Domain` | `Path`、`Domain` | 浏览器把 Cookie 发往哪里。 |
| `Secure` | `Secure` | 只通过 HTTPS 发送 Cookie。 |
| `HttpOnly` | `HttpOnly` | 对 JavaScript 隐藏 Cookie。设为 `false` 可让脚本读取它。 |
| `SameSite` | `SameSite` | 浏览器是否在来自其他站点的请求中携带该 Cookie：`http.SameSiteLaxMode`、`http.SameSiteStrictMode` 或 `http.SameSiteNoneMode`。 |

除非你自己设置，否则 Cookie 会从你的 [Session 配置](/go/docs/session#configuration)继承 `Path`、`Domain`、`Secure` 和 `SameSite` 的默认值，并且 `cookie` 包的函数会启用 `HttpOnly`。这些默认值对大多数 Cookie 来说都是安全的，所以你通常只需要选择一个有效期。

<a name="deleting-cookies"></a>
### 删除 Cookie

要从浏览器中移除 Cookie，在响应上调用 `WithoutCookie`。Laravel 会发送一个已过期的 Cookie 来取代它，让浏览器把它删除：

```go
func Dismiss(r *web.Request) *web.Response {
	return web.Text("Dismissed").WithoutCookie("tour")
}
```

如果该 Cookie 最初是用自定义的路径或域名设置的，那么只有当用于移除的 Cookie 指定了相同的路径和域名时，浏览器才会删除它。这种情况下，用 `cookie.Forget` 构建用于移除的 Cookie，设置这些字段，再用 `WithCookie` 附加它：

```go
tour := cookie.Forget("tour")
tour.Path = "/admin"

return web.Text("Dismissed").WithCookie(tour)
```

<a name="cookies-and-encryption"></a>
## Cookie 与加密

`EncryptCookies` 中间件在 `web` [中间件组](/go/docs/middleware#middleware-groups)中最先运行，并使用应用的[加密密钥](/go/docs/encryption#configuration)加密每个发出的 Cookie。浏览器在之后的请求中把这些 Cookie 发回来时，`EncryptCookies` 会在处理器运行之前解密它们。如果某个 Cookie 因为被访客篡改而解密失败，`EncryptCookies` 会丢弃它，`r.Cookie` 则返回 `http.ErrNoCookie`，就像浏览器没有发送它一样。

> [!WARNING]
> `EncryptCookies` 只加密那些返回时经过它的响应上的 Cookie。运行在 `web` 组之外的中间件（比如全局中间件）发送的 Cookie 不加密。

<a name="excluding-cookies-from-encryption"></a>
### 将 Cookie 排除在加密之外

有时 JavaScript 或其他应用需要读取某个 Cookie，比如一段在页面渲染之前应用访客配色主题的脚本。要把特定的 Cookie 排除在加密之外，在 `bootstrap/app.go` 的 [`Middleware` 选项](/go/docs/middleware#customizing-the-defaults)中替换 `EncryptCookies`：

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.EncryptCookies{Except: []string{"theme"}})
},
```

要让 JavaScript 能在浏览器中读取这个 Cookie，构建它时还要清除它的 `HttpOnly` 字段：

```go
theme := cookie.Forever("theme", "dark")
theme.HttpOnly = false

return web.Text("Saved").WithCookie(theme)
```

> [!WARNING]
> 只排除不包含敏感数据的 Cookie。访客可以读取并修改未加密的 Cookie，所以始终要把它的值当作不可信的输入。

<a name="testing"></a>
## 测试

在测试中，用客户端的 `WithCookie` 发送传入的 Cookie，用 `AssertCookie` 和 `AssertCookieExpired` 断言发出的 Cookie。两者处理的都是明文值，所以你不需要自己加密或解密 Cookie：

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestTheThemeCanBeChanged(t *testing.T) {
	client := tests.New(t)

	client.WithCookie("theme", "dark").Get("/").AssertSee("Your theme is dark")

	client.Post("/theme", nil).AssertCookie("theme", "dark")

	client.Post("/tour/dismiss", nil).AssertCookieExpired("tour")
}
```

想进一步了解测试客户端如何把 Cookie 从一个响应带到下一次请求，请查阅测试指南中关于 [Cookie 与 Session](/go/docs/testing#cookies-and-sessions) 的章节。
