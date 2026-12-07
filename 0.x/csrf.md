# CSRF 保护

- [简介](#introduction)
- [Laravel 如何保护你的应用](#how-laravel-protects-your-application)
- [发送令牌](#sending-the-token)
    - [表单](#forms)
    - [JavaScript 与 Inertia](#javascript-and-inertia)
- [将 URI 排除在保护之外](#excluding-uris-from-protection)
- [接受来自子域名的请求](#accepting-requests-from-subdomains)

<a name="introduction"></a>
## 简介

跨站请求伪造（CSRF）是一种攻击：另一个网站让已登录用户的浏览器向你的应用发送请求。例如，假设你的应用有一个 `/user/email` 路由，接受 `POST` 请求来修改用户的邮箱地址。如果没有保护，恶意网站可以放置一个表单，把攻击者自己的邮箱地址提交到该路由，并在页面加载完成后立即提交：

```html
<form action="https://your-application.com/user/email" method="POST">
	<input type="email" name="email" value="malicious-email@example.com">
</form>

<script>
	document.forms[0].submit();
</script>
```

用户的浏览器会随请求一起发送他们的 Session Cookie。所以，只要攻击者把你的某个用户引诱到那个页面，你的应用就会把该用户的邮箱地址改成攻击者的。

Laravel 默认会保护你的应用免受这类请求的攻击。`web` [中间件组](/go/docs/middleware#middleware-groups)包含一个中间件，它会检查除 `GET`、`HEAD` 和 `OPTIONS` 之外的每个请求。由于这三种方法永远不会被检查，请确保响应这些方法的路由不会修改任何数据。

<a name="how-laravel-protects-your-application"></a>
## Laravel 如何保护你的应用

`web` 组中的 `ValidateCSRFToken` 中间件分两步检查每个请求：

1. 如果浏览器的 `Sec-Fetch-Site` 请求头表明请求来自你的应用自身的源，中间件就放行该请求。现代浏览器在 HTTPS 下会发送这个请求头，所以这一步覆盖了几乎所有来自你自己页面的请求。
2. 否则，请求必须携带存储在用户 [Session](/go/docs/session) 中的 CSRF 令牌。如果令牌缺失或不匹配，中间件会以 `419` 响应拒绝该请求。

其他站点无法读取你的用户的令牌，所以它无法伪造出携带该令牌的请求。每次用户登录或退出登录时，Laravel 还会更换令牌。

如果你的应用使用 [Inertia](/go/docs/inertia)，你可以把用户送回他们的表单并附上一条消息，而不是向他们显示 `419` 页面。想进一步了解，请查阅 Inertia 指南中关于[过期页面](/go/docs/inertia#expired-pages)的章节。

<a name="sending-the-token"></a>
## 发送令牌

大多数来自你自己页面的请求都能通过 `Sec-Fetch-Site` 检查，所以 `ValidateCSRFToken` 根本不需要查看它们的 CSRF 令牌。不过，较旧的浏览器不发送 `Sec-Fetch-Site` 请求头，而且没有任何浏览器会在明文 HTTP 下发送它，所以这些请求必须携带令牌。为了确保每个请求都能正常工作，请在所有表单和 JavaScript 请求中发送 CSRF 令牌。

<a name="forms"></a>
### 表单

HTML 表单通过一个隐藏的 `_token` 字段发送令牌。你不需要自己编写这个字段。在[视图](/go/docs/templates#forms-and-csrf)中，在表单内调用 `csrfField`，Laravel 会渲染出带有当前令牌的隐藏字段：

```html
<form method="POST" action="/profile">
    {{csrfField}}

    <!-- 渲染为 <input type="hidden" name="_token" value="..."> -->
</form>
```

<a name="javascript-and-inertia"></a>
### JavaScript 与 Inertia

JavaScript 请求通常不需要额外的工作。对于 `web` 组中路由的每个响应，`ValidateCSRFToken` 中间件都会把 CSRF 令牌放进 `XSRF-TOKEN` Cookie 中。Axios 这类 HTTP 客户端以及 [Inertia](/go/docs/inertia) 客户端会读取这个 Cookie，并自动在 `X-XSRF-TOKEN` 请求头中把它的值发送回来。

有些客户端（比如浏览器内置的 `fetch`）不会读取这个 Cookie。对于它们，请改为在 `X-CSRF-TOKEN` 请求头中发送令牌。首先，在布局视图中用 `csrfToken` 把令牌渲染到一个 `<meta>` 标签里：

```html
<meta name="csrf-token" content="{{csrfToken}}">
```

然后在每次发送请求时读取这个标签，而不是只在页面加载时读取一次，因为用户登录时令牌会变化：

```js
fetch("/messages", {
	method: "POST",
	headers: {
		"Content-Type": "application/json",
		"X-CSRF-TOKEN": document.querySelector('meta[name="csrf-token"]').content,
	},
	body: JSON.stringify({ body: "Hello!" }),
});
```

<a name="excluding-uris-from-protection"></a>
## 将 URI 排除在保护之外

有时你可能需要把少数 URI 排除在 CSRF 保护之外。例如，如果你用 Stripe 处理支付并使用它的 webhook，Stripe 的服务器会直接向你的应用发送 POST 请求，而 Stripe 无从得知你的用户的 CSRF 令牌。在适用的情况下，请改用服务商发送的签名来验证这些请求。

webhook 很少需要 Session，所以最适合放它的地方通常是 `routes/api.go`，那里不在 CSRF 保护的覆盖范围内。如果你想把 webhook 留在 `routes/web.go` 中，可以改为把它从 `ValidateCSRFToken` 中排除。

要一次排除多个 URI（比如所有 webhook 路由），在 `bootstrap/app.go` 中把 `ValidateCSRFToken` 中间件替换为一个列出了要跳过的 URI 的版本。`*` 匹配 URI 的任意部分，所以 `stripe/*` 会排除 `/stripe/webhook`、`/stripe/refunds` 以及 `/stripe` 下的其他所有 URI：

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.ValidateCSRFToken{Except: []string{"stripe/*", "webhooks/*"}})
},
```

要排除单个路由，你可以改为在路由文件中该路由的定义上链式调用 `Without`。这样排除规则就紧挨着它所作用的路由：

```go
import "go.laravel.com/middleware"

route.Post("/stripe/webhook", webhooks.Stripe).Without(middleware.ValidateCSRFToken{})
```

<a name="accepting-requests-from-subdomains"></a>
## 接受来自子域名的请求

有些应用跨越多个互相提交请求的子域名。例如，`dashboard.example.com` 上的页面可能会向 `example.com` 提交表单。浏览器会把这个请求标记为来自同一站点而不是同一源，所以 `ValidateCSRFToken` 会检查它是否带有 CSRF 令牌。要让来自你其他子域名的请求无需令牌就能通过，在 `bootstrap/app.go` 中把该中间件替换为一个设置了 `AllowSameSite` 的版本：

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.ValidateCSRFToken{AllowSameSite: true})
},
```
