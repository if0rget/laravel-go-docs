# 重置密码

- [简介](#introduction)
- [准备你的应用](#preparing-your-application)
- [路由](#routing)
- [发送重置链接](#sending-reset-links)
- [重置密码](#resetting-the-password)
    - [重置后让用户登录](#logging-the-user-in-after-a-reset)
    - [在显示表单之前检查链接](#checking-a-link-before-showing-the-form)
- [自定义重置邮件](#customizing-the-reset-email)
- [测试](#testing)

<a name="introduction"></a>
## 简介

Laravel 内置了密码重置支持，可用于创建和验证重置令牌、通过邮件发送重置链接以及更新哈希后的密码，而路由和表单仍由你的应用掌控。

开始之前，请先配置好[认证](/go/docs/authentication)，让用户能够登录。

<a name="preparing-your-application"></a>
## 准备你的应用

Laravel 通过你的[mailer](/go/docs/mail)发送密码重置邮件，收件地址是 `User` 模型的 `MailAddress` 方法返回的地址。请按照邮件指南中关于[收件人](/go/docs/mail#recipients)的章节所述，把这个方法添加到 `models/user.go` 的 `User` 模型上：

```go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}
```

重置邮件会被[加入队列](/go/docs/mail#queueing-mail)，这样响应就不必等待你的邮件服务商，这也意味着必须有一个[队列 worker](/go/docs/queues#running-the-worker) 在运行才能把它们投递出去。

Laravel 把重置令牌保存在你的默认[缓存](/go/docs/cache)存储中。当你运行多台服务器时，请使用所有服务器共享的存储，比如 `database` 或 `redis`，而不是 `memory`。

重置链接以请求的主机名开头。在生产环境中，Laravel 只响应针对 `APP_URL` 中的主机及其子域名的请求，因此伪造的 `Host` 请求头无法让链接指向其他站点。如果你还为其他域名提供服务，请把它们添加到你的[受信任主机](/go/docs/middleware#trusting-hosts)中。

<a name="routing"></a>
## 路由

一次重置需要四个路由：两个用于显示忘记密码表单并发送链接，另外两个用于显示重置表单并保存新密码。请把它们添加到 `routes/web.go` 中，指向你自己的 `passwords` 包中的处理器，并放在 `RedirectIfAuthenticated` 之后，它会把已经登录的用户改为送往其主页。

请把重置表单的路由命名为 `password.reset`，因为重置邮件中的链接[指向它](/go/docs/authentication#naming-pages)。每个链接都在路由的 `{token}` 参数中携带重置令牌，因此如果 `password.reset` 路由缺少该参数，应用会拒绝启动：

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/routing"

	"app/handlers/passwords"
)

route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
	route.Get("/forgot-password", passwords.ShowForgotPassword)
	route.Post("/forgot-password", passwords.SendResetLink)
	route.Get("/reset-password/{token}", passwords.ShowResetPassword).Name("password.reset")
	route.Post("/reset-password", passwords.ResetPassword)
})
```

<a name="sending-reset-links"></a>
## 发送重置链接

你的忘记密码页面应该显示一个带有 `email` 字段的表单。当用户提交表单时，验证邮箱并把它传给 `auth.SendResetLink`，它会通过邮件向用户发送一个指向你的重置页面的链接：

```go
package passwords

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type ForgotPassword struct {
	Email string `json:"email"`
}

func (f *ForgotPassword) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Email, rule.Required, rule.Email))
}

func ShowForgotPassword(r *web.Request) *web.Response {
	return inertia.Render("auth/ForgotPassword")
}

func SendResetLink(r *web.Request) *web.Response {
	form, err := r.Validate[ForgotPassword]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.SendResetLink[models.User](r, form.Email); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "If that email has an account, we've sent it a reset link.")

	return web.Back()
}
```

该处理器在重定向之前用 `inertia.Flash` 闪存其状态，因此忘记密码页面会在其 `flash` 字段中收到这条消息。想了解更多，请查阅 Inertia 指南中关于[闪存数据](/go/docs/inertia#flash-data)的章节。

当没有用户与该邮箱匹配时，`SendResetLink` 什么也不发送并返回 `nil`，因此响应永远不会透露某个账号是否存在。请让你的状态消息在两种情况下保持完全一致。如果用户在 60 秒内再次请求链接，`SendResetLink` 会跳过发送；否则，新链接会取代之前的链接。

<a name="resetting-the-password"></a>
## 重置密码

邮件中的链接会打开你的 `password.reset` 路由。重置令牌通过 `{token}` 路由参数传入，邮箱地址通过查询字符串传入，例如 `https://acme.test/reset-password/4Fq…?email=taylor%40laravel.com`。

你的重置页面应该显示一个表单，其中包含邮箱、新密码及其确认，以及放在隐藏字段中的令牌。当用户提交表单时，把表单的值传给 `auth.ResetPassword`：

```go
package passwords

import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type NewPassword struct {
	Token    string `json:"token"`
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *NewPassword) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Token, rule.Required),
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func ShowResetPassword(r *web.Request) *web.Response {
	return inertia.Render("auth/ResetPassword", inertia.Props{
		"token": r.PathValue("token"),
		"email": r.URL.Query().Get("email"),
	})
}

func ResetPassword(r *web.Request) *web.Response {
	form, err := r.Validate[NewPassword]()
	if err != nil {
		return web.Fail(err)
	}

	if _, err := auth.ResetPassword[models.User](r, form.Email, form.Token, form.Password); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Your password has been reset.")

	return web.RedirectRoute("login")
}
```

请把邮箱字段设为只读，并加上 `autocomplete="username"`，这样密码管理器就会为该账号保存新密码。

`ResetPassword` 会验证重置令牌、保存新密码并返回用户。每个重置令牌只能使用一次，有效期为 60 分钟。如果重置令牌无效或已过期，`ResetPassword` 会在 `email` 字段上返回一个验证错误，消息为“This password reset token is invalid.”，因此请显示该字段的错误。与[修改密码](/go/docs/authentication#changing-a-password)一样，重置会让用户在所有设备上退出登录。

<a name="logging-the-user-in-after-a-reset"></a>
### 重置后让用户登录

`ResetPassword` 不会让用户登录。如果想让他们直接登录而不是把他们送往登录页面，请把 `ResetPassword` 返回的用户传给 `auth.Login`：

```go
func ResetPassword(r *web.Request) *web.Response {
	form, err := r.Validate[NewPassword]()
	if err != nil {
		return web.Fail(err)
	}

	user, err := auth.ResetPassword[models.User](r, form.Email, form.Token, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.Login(r, user, false); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("dashboard")
}
```

<a name="checking-a-link-before-showing-the-form"></a>
### 在显示表单之前检查链接

用户可能会打开一个已过期或已被使用过的链接。要在他们输入新密码之前就提醒他们，请在重置页面的处理器中调用 `auth.ValidateResetToken`。它返回匹配的用户或 `nil`，并且不会消耗重置令牌：

```go
func ShowResetPassword(r *web.Request) *web.Response {
	token, email := r.PathValue("token"), r.URL.Query().Get("email")

	user, err := auth.ValidateResetToken[models.User](r, email, token)
	if err != nil {
		return web.Fail(err)
	}
	if user == nil {
		return inertia.Render("auth/ResetLinkExpired")
	}

	return inertia.Render("auth/ResetPassword", inertia.Props{"token": token, "email": email})
}
```

<a name="customizing-the-reset-email"></a>
## 自定义重置邮件

默认情况下，Laravel 使用内置的 `auth.ResetPasswordEmail` mailable 发送密码重置链接，它的主题是“Reset your password”，并使用 Laravel 的[邮件布局](/go/docs/mail#customizing-the-layout)渲染。

如果只想自定义邮件的措辞而不想自己编写 mailable，请带上 `auth` 命名空间和视图名称运行 `vendor:publish`：

```shell
laravel vendor:publish auth reset-password
```

该命令会把 Laravel 的视图复制到 `resources/views/vendor/auth/reset-password.html`。按照你的品牌风格编辑这个文件，之后 Laravel 每次发送重置邮件时都会渲染你的副本。视图通过 `.URL` 接收重置链接，通过 `.Minutes` 接收有效期时长。

要修改主题，或者发送你自己的 [mailable](/go/docs/mail#writing-mailables)（比如一封用名字问候用户的 `mails.ResetPassword` 邮件），请调用 `auth.SendResetLinkWith` 来代替 `SendResetLink`。它会生成一个重置令牌，并把用户及其重置链接传给你的函数，这样你就可以把邮件加入队列。与 `SendResetLink` 一样，只有当该邮箱属于某个用户、且该用户在过去一分钟内没有请求过链接时，它才会调用你的函数：

```go
err := auth.SendResetLinkWith(
	r,
	form.Email,
	func(ctx context.Context, user *models.User, link string) error {
		return mail.To(user).Queue(ctx, mails.ResetPassword{Name: user.Name, Link: link})
	},
)
```

由于重置链接可以用来修改用户的密码，请不要让它出现在日志和未加密的存储中。请使用 `mail.To(..).Queue(..)` 把邮件加入队列（它会加密队列中的邮件），而不是把链接放进一个普通的[队列任务（job）](/go/docs/queues)里。

<a name="testing"></a>
## 测试

要测试密码重置，请为你的应用提供一个[邮件 fake](/go/docs/mail#testing)，从已入队的 `auth.ResetPasswordEmail` 中的链接里读取重置令牌，然后用它提交重置表单：

```go
package feature_test

import (
	"net/url"
	"strings"
	"testing"

	"go.laravel.com/auth"
	"go.laravel.com/mailtest"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanResetTheirPassword(t *testing.T) {
	client := tests.New(t)
	emails := mailtest.New(client)
	user := client.Create(factories.User)

	client.Post("/forgot-password", url.Values{"email": {user.Email}}).AssertRedirect("/")

	sent := emails.Queued[auth.ResetPasswordEmail]()
	link, _ := url.Parse(sent[0].Mailable.URL)
	token := strings.TrimPrefix(link.Path, "/reset-password/")

	client.Post("/reset-password", url.Values{
		"token":                 {token},
		"email":                 {user.Email},
		"password":              {"new-password"},
		"password_confirmation": {"new-password"},
	}).AssertRedirect("/login")
}
```
