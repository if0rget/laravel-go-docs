# 邮箱验证

- [简介](#introduction)
- [配置邮箱验证](#setting-up-verification)
- [发送验证链接](#sending-verification-links)
- [验证邮箱](#verifying-the-email)
- [要求邮箱已验证](#requiring-a-verified-email)
- [修改用户的邮箱](#changing-the-email)
- [自定义验证邮件](#customizing-the-verification-email)
- [测试](#testing)

<a name="introduction"></a>
## 简介

许多 Web 应用要求用户在使用敏感功能或接收事务性邮件之前先确认自己的邮箱地址。例如，一家商店可能允许新用户立即浏览商品，但要等他们验证了邮箱地址之后才允许付款。Laravel 可以向用户发送带签名的验证链接、在用户打开链接时对其进行检查，并把未验证的用户挡在你指定的路由之外，而路由和页面仍由你的应用掌控。

开始之前，请先配置好[认证](/go/docs/authentication)，让用户能够登录。

<a name="setting-up-verification"></a>
## 配置邮箱验证

Laravel 从 `User` 模型的 `Email` 字段读取用户的邮箱地址，从其 `EmailVerifiedAt` 字段读取验证时间，并在用户完成验证时设置 `email_verified_at` 列。新应用的 `User`（位于 `models/user.go`）已经带有这两个字段，其 `users` 迁移也会创建可为空的 `email_verified_at` 列：

```go
package models

import "time"

type User struct {
	ID              int64      `json:"id"`
	Email           string     `json:"email"`
	EmailVerifiedAt *time.Time `json:"email_verified_at"`
	// ...
}
```

Laravel 通过[邮件](/go/docs/mail)系统发送验证链接，收件地址是 `User` 模型的 `MailAddress` 方法返回的地址。请按照邮件指南中关于[收件人](/go/docs/mail#recipients)的章节所述，把这个方法添加到 `models/user.go` 的 `User` 模型上：

```go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}
```

邮箱验证需要在 `routes/web.go` 中、位于 `Authenticate` 之后的三个路由：一个提示用户查看收件箱的提示页面、一个发送新验证邮件的路由，以及处理用户所点击链接的路由。请对重发路由和验证路由进行限流，这样单个用户就无法刷爆自己的收件箱，也没有人能猜出链接。请为每个限流指定各自的[桶](/go/docs/rate-limiting#throttling-routes)，这样已经请求了六个新链接的用户仍然可以打开最新的那个：

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/middleware"
	"go.laravel.com/routing"

	"app/handlers/verification"
)

route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/email/verify", verification.Notice).Name("verification.notice")

	route.Post("/email/verification-notification", verification.Resend).
		Middleware(middleware.ThrottlePerMinute(6).WithBucket("verification-resend"))

	route.Get("/email/verify/{id}/{hash}", verification.Verify).Name("verification.verify").
		Middleware(middleware.ThrottlePerMinute(6).WithBucket("verification-verify"))
})
```

Laravel 通过[名称](/go/docs/authentication#naming-pages)查找提示页面和验证路由，因此请把它们命名为 `verification.notice` 和 `verification.verify`。每个验证链接都在 `{id}` 和 `{hash}` 参数中携带用户的 ID 及其邮箱地址的哈希，因此 `verification.verify` 路由需要这两个参数。如果缺少其中任何一个，应用会拒绝启动并报告缺失的参数。

<a name="sending-verification-links"></a>
## 发送验证链接

用户一注册就发送第一个链接，做法是把新用户传给 `auth.SendVerificationLink`。下面这个注册处理器会创建用户、让其登录并发送链接：

```go
package registrations

import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type SignUp struct {
	Name     string `json:"name"`
	Email    string `json:"email" transform:"lowercase"`
	Password string `json:"password"`
}

func (f *SignUp) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email, model.Unique[models.User]()),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[SignUp]()
	if err != nil {
		return web.Fail(err)
	}

	hashed, err := hash.Make(r, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	user := models.User{Name: form.Name, Email: form.Email, Password: hashed}
	if err := model.Create(r, &user); err != nil {
		return web.Fail(err)
	}

	if err := auth.Login(r, &user, false); err != nil {
		return web.Fail(err)
	}

	if err := auth.SendVerificationLink(r, &user); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("dashboard")
}
```

`SendVerificationLink` 会把一封 `auth.VerificationEmail` [加入队列](/go/docs/mail#queueing-mail)，其中带有一个 60 分钟内有效的签名链接，这样请求就不必等待你的邮件服务商，而是由 worker 来发送。如果用户的邮箱已经验证过，它什么也不做。

邮件可能丢失，链接也会过期，因此提示页面上有一个用于请求新链接的表单，它提交到 `Resend` 处理器。对于已经验证过邮箱的用户（比如在另一个标签页中完成了验证），这两个处理器都会把他们送往原本想访问的页面：

```go
package verification

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
)

func Notice(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.EmailVerifiedAt != nil {
		return auth.RedirectIntended("/dashboard")
	}

	return inertia.Render("auth/VerifyEmail", inertia.Props{"email": user.Email})
}

func Resend(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.EmailVerifiedAt != nil {
		return auth.RedirectIntended("/dashboard")
	}

	if err := auth.SendVerificationLink(r, user); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "We've sent you a new verification link.")

	return web.Back()
}
```

Inertia 页面在其 `flash` 字段中接收闪存消息，因此 `Resend` 在重定向之前用 [`inertia.Flash`](/go/docs/inertia#flash-data) 闪存其状态。

<a name="verifying-the-email"></a>
## 验证邮箱

当用户打开链接时，会运行 `verification.verify` 路由的处理器。请在其中调用 `auth.VerifyEmail`：

```go
func Verify(r *web.Request) *web.Response {
	if _, err := auth.VerifyEmail[models.User](r); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Your email is verified.")

	return auth.RedirectIntended("/dashboard")
}
```

`VerifyEmail` 会检查链接没有被篡改或过期，并且确实是 Laravel 发给已登录用户当前邮箱地址的链接。然后它把用户的 `email_verified_at` 设置为当前时间，并返回该用户。用户重复打开同一个链接会得到相同的结果。

`VerifyEmail` 会在以下三种情况下拒绝无效的请求：

- 访客会先被送往登录页面，登录之后 [`RedirectIntended`](/go/docs/authentication#attempting-a-login) 会把他们带回该链接。
- 已过期或被人篡改的链接会得到一个 `403`，它包装了 [`urls.ErrExpired` 或 `urls.ErrInvalidSignature`](/go/docs/urls#responding-to-invalid-signed-routes)。
- Laravel 发给其他用户的链接，或者发往用户已不再使用的地址的链接，会得到 `auth.ErrInvalidVerificationLink`，这是一个内容为“This verification link is invalid.”的 `403`。

对于过期或无效的链接，你可以不显示 `403` 错误页面，而是直接在处理器中用 `errors.Is` 检查错误，并带着一条状态消息把用户送回提示页面：

```go
import (
	"errors"

	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/urls"
	"go.laravel.com/web"

	"app/models"
)

func Verify(r *web.Request) *web.Response {
	_, err := auth.VerifyEmail[models.User](r)
	switch {
	case errors.Is(err, urls.ErrExpired), errors.Is(err, urls.ErrInvalidSignature),
		errors.Is(err, auth.ErrInvalidVerificationLink):
		inertia.Flash(
			r,
			"status",
			"That verification link has expired or is invalid. Please request a new one.",
		)

		return web.RedirectRoute("verification.notice")
	case err != nil:
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Your email is verified.")

	return auth.RedirectIntended("/dashboard")
}
```

你也可以通过[自行渲染错误](/go/docs/errors#rendering-errors)为所有路由统一处理这些错误。

<a name="requiring-a-verified-email"></a>
## 要求邮箱已验证

有些页面（比如账单页面）应该等用户验证邮箱之后才能访问。`auth.RequireVerifiedEmail` 中间件只放行这些已验证的用户。请把它放在 `Authenticate` 之后，因为它需要一个已登录的用户：

```go
route.Middleware(auth.Authenticate{}, auth.RequireVerifiedEmail{}).Group(func(route *routing.Router) {
	route.Get("/billing", billing.Show)
})
```

`RequireVerifiedEmail` 会把未验证的用户重定向到你的 `verification.notice` 页面。他们打开链接之后，`Verify` 处理器中的 `RedirectIntended` 会把他们送回最初请求的页面。期望 JSON 的请求则会收到 `403`。

要在你自己的代码中检查用户是否已验证邮箱，请检查其 `EmailVerifiedAt` 字段：

```go
if user.EmailVerifiedAt == nil {
	// ...
}
```

<a name="changing-the-email"></a>
## 修改用户的邮箱

每当用户修改邮箱地址时，请在同一次更新中清空 `email_verified_at`，并向新地址发送新的验证链接：

```go
package profile

import (
	"go.laravel.com/auth"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateEmail struct {
	Email string `json:"email" transform:"lowercase"`
}

func (f *UpdateEmail) Rules(r *web.Request) (validation.Rules, error) {
	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required,
			rule.Email,
			model.Unique[models.User]().Ignore(r.User[models.User]()),
		),
	), nil
}

func UpdateEmailAddress(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateEmail]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{
		"email":             form.Email,
		"email_verified_at": nil,
	}); err != nil {
		return web.Fail(err)
	}

	if err := auth.SendVerificationLink(r, user); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`model.Update` 还会设置用户的 `Email` 和 `EmailVerifiedAt` 字段，因此 `SendVerificationLink` 看到的是一个未验证的用户，并把链接发送到新地址。发往旧地址的所有链接会立即失效，因为每个链接都是根据用户当前的邮箱地址进行哈希的。

<a name="customizing-the-verification-email"></a>
## 自定义验证邮件

默认情况下，Laravel 使用 `auth.VerificationEmail` 这个 mailable 发送验证链接，它的主题是“Verify your email address”，并使用 Laravel 的[邮件组件](/go/docs/mail#mail-components)渲染。

如果只想修改邮件的措辞（比如加一句说明验证后能解锁什么）而不想自己编写 mailable，请用 `vendor:publish` 把 Laravel 的 `auth::verify-email` 视图复制到你的应用中：

```shell
laravel vendor:publish auth verify-email
```

该命令会写入 `resources/views/vendor/auth/verify-email.html`。按照你的品牌风格编辑这个文件，之后 Laravel 每次发送验证邮件时都会渲染你的副本。视图通过 `.URL` 接收签名链接，通过 `.Minutes` 接收链接的有效分钟数：

```html
{{template "mail::layout" .}}

{{define "content"}}
<h1>Welcome to {{config.App.Name}}!</h1>
<p>Confirm your email address to start your free trial.</p>
{{template "mail::button" (dict "Label" "Confirm my email" "URL" .URL)}}
<p>This link expires in {{.Minutes}} minutes.</p>
{{end}}
```

要发送你自己的 [mailable](/go/docs/mail#writing-mailables)（比如使用另一个主题），请在原本调用 `SendVerificationLink` 的地方改为调用 `auth.SendVerificationLinkWith`。它接受一个函数，该函数接收用户及其签名链接。下面这个 `VerifyYourEmail` mailable 会用名字问候用户，并渲染 `resources/views/mails/verify-your-email.html`：

```go
import (
	"context"

	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/mail"
	"go.laravel.com/web"

	"app/models"
)

type VerifyYourEmail struct {
	Name string
	URL  string
}

func (m VerifyYourEmail) Build() mail.Message {
	return mail.Message{
		Subject: "Confirm your email address",
		View:    "mails.verify-your-email",
		Data:    m,
	}
}

func Resend(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.EmailVerifiedAt != nil {
		return auth.RedirectIntended("/dashboard")
	}

	err := auth.SendVerificationLinkWith(
		r,
		user,
		func(ctx context.Context, user *models.User, link string) error {
			return mail.To(user).Queue(ctx, VerifyYourEmail{Name: user.Name, URL: link})
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "We've sent you a new verification link.")

	return web.Back()
}
```

与 `SendVerificationLink` 一样，`SendVerificationLinkWith` 只会为尚未验证邮箱的用户调用你的函数。如果无论如何都要把链接放进另一封邮件（比如欢迎邮件），请调用 `auth.VerificationLink(r, user)`，它会返回该链接。

<a name="testing"></a>
## 测试

要测试邮箱验证，请为你的应用提供一个[邮件 fake](/go/docs/mail#testing)，从已入队的 `auth.VerificationEmail` 中读取签名的 `URL`，然后以该用户的身份访问它：

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/auth"
	"go.laravel.com/mailtest"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanVerifyTheirEmail(t *testing.T) {
	client := tests.New(t)
	emails := mailtest.New(client)
	user := client.Create(factories.User.State(factories.Unverified))

	client.ActingAs(&user).Post("/email/verification-notification", nil)

	sent := emails.Queued[auth.VerificationEmail]()
	if len(sent) != 1 {
		t.Fatalf("queued %d verification emails, want one", len(sent))
	}
	link, _ := url.Parse(sent[0].Mailable.URL)

	client.ActingAs(&user).Get(link.RequestURI()).AssertRedirect("/dashboard")
}
```

新应用中的 `User` [工厂](/go/docs/factories)创建的是已验证邮箱的用户，因此需要已验证的用户时使用 `client.Create(factories.User)`，测试未验证的账号时则使用 `factories.Unverified` 状态。
