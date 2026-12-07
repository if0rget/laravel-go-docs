# 认证

- [简介](#introduction)
- [准备工作](#setting-up)
    - [你的用户类型](#your-user-type)
    - [Session 中间件](#the-session-middleware)
    - [自行查找用户](#finding-users-yourself)
    - [为页面命名](#naming-pages)
- [用户登录](#logging-users-in)
    - [尝试登录](#attempting-a-login)
    - [限制登录尝试次数](#throttling-login-attempts)
    - [记住用户](#remembering-users)
    - [登录一个已有的用户](#logging-in-a-user-you-already-have)
    - [自行处理登录失败](#handling-a-failed-login-yourself)
- [获取已登录的用户](#retrieving-the-logged-in-user)
- [保护路由](#protecting-routes)
    - [重定向访客](#redirecting-guests)
    - [仅限访客的页面](#pages-for-guests-only)
- [退出登录](#logging-out)
    - [让其他设备退出登录](#logging-out-other-devices)
- [修改密码](#changing-a-password)
- [无状态认证](#stateless-authentication)
- [测试](#testing)

<a name="introduction"></a>
## 简介

Laravel 内置了基于 Session 的认证功能，可用于校验密码、通过 [Session](/go/docs/session) 和“记住我”Cookie 让用户保持登录状态、[重置忘记的密码](/go/docs/passwords)以及[验证邮箱地址](/go/docs/verification)。页面和表单由你的应用提供。如果你想让用户通过 Google、GitHub 或 Microsoft 登录，请查阅[社交登录指南](/go/docs/social-login)。

认证通过中间件和一组用户查询来工作。在 `web` 路由上，`auth.Session` 中间件根据 Session Cookie 识别每个请求的用户，而这些查询则负责从存储（通常是你的 `users` 表）中加载该用户。对于发送令牌而非 Session Cookie 的 API 客户端，你可以编写一个[请求守卫](#stateless-authentication)。

认证确定了用户是谁之后，[授权](/go/docs/authorization)再决定他们可以执行哪些操作。

<a name="setting-up"></a>
## 准备工作

新应用自带一个 `User` 模型、一个 `users` 表的迁移，以及位于 `bootstrap/app.go` 中的 Session 中间件，而登录、注册和退出登录的路由则留给你的应用自行实现。下面各节会逐一介绍每个部分，方便你进行定制（例如，让用户通过用户名而不是邮箱登录）。

<a name="your-user-type"></a>
### 你的用户类型

你的用户是一个[模型](/go/docs/models)，它带有一个 `ID`、一个保存密码[哈希](/go/docs/hashing)的 `Password`，以及一个 `RememberToken`。Laravel 按名称读取这些字段。新应用中位于 `models/user.go` 的 `User` 模型如下所示：

```go
package models

import "time"

type User struct {
	ID              int64      `json:"id"`
	Name            string     `json:"name"`
	Email           string     `json:"email"`
	EmailVerifiedAt *time.Time `json:"email_verified_at"`
	Password        string     `json:"-"`
	RememberToken   *string    `json:"-"`
	CreatedAt       time.Time  `json:"created_at"`
	UpdatedAt       time.Time  `json:"updated_at"`
}
```

`json:"-"` 标签可以让密码哈希和记住令牌不出现在任何包含用户的页面和 JSON 响应中，因此在添加自己的字段时请保留它们。

`users` 表需要一个 `password` 列和一个可为空的 `remember_token` 列。新应用中的[迁移](/go/docs/migrations)会创建这两列：

```go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createUsersTable(ctx context.Context) error {
	return schema.Create(ctx, "users", func(table *schema.Blueprint) {
		table.ID()
		table.String("name")
		table.String("email").Unique()
		table.Timestamp("email_verified_at").Nullable()
		table.String("password")
		table.RememberToken()
		table.Timestamps()
	})
}
```

<a name="the-session-middleware"></a>
### Session 中间件

`auth.Session` 中间件把已登录用户的 ID 保存在 Session 中，并在每个请求上加载该用户。它依赖 Session，因此要把它追加到 `web` 组中，放在 `StartSession` 之后。新应用在 `bootstrap/app.go` 中完成这一步：

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/auth"
	"go.laravel.com/config"

	"app/models"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(auth.Session[models.User]{})
},
```

类型参数指定你的用户类型。在没有其他设置的情况下，`auth.Session` 会在该模型的表中查找用户，用户使用邮箱地址登录。要让他们通过其他列（比如用户名）登录，请设置 `Username`：

```go
m.Web.Append(auth.Session[models.User]{Username: "username"})
```

如果你需要把特定账号（比如被封禁的用户）挡在应用之外，可以[自行查找用户](#finding-users-yourself)，或者在[登录](#handling-a-failed-login-yourself)时检查他们的账号状态。

一个应用只有一个 `auth.Session` 中间件，对应一种用户类型。对于管理员这样的角色，请把角色保存在 `User` 模型上，并在[能力](/go/docs/authorization)中进行检查。

<a name="finding-users-yourself"></a>
### 自行查找用户

Laravel 通过 `auth.ModelUsers` 来查找登录的用户、在每个请求上加载已登录的用户以及保存新密码，它会读写你的用户模型对应的表。如果你需要定制这些查询，请编写一个内嵌 `auth.ModelUsers` 的类型，并替换你需要的方法。例如，如果你的 `users` 表有一个可为空的 `suspended_at` 列，下面这个位于 `models/users.go` 的类型会排除被封禁的账号：

```go
package models

import (
	"context"

	"go.laravel.com/auth"
	"go.laravel.com/model"
)

type Users struct {
	auth.ModelUsers[User]
}

func (Users) Find(ctx context.Context, id string) (*User, error) {
	user, err := model.Query[User]().WhereNull("suspended_at").Find(ctx, id)

	return auth.Found(&user, err)
}

func (Users) FindForLogin(ctx context.Context, email string) (*User, error) {
	user, err := model.Query[User]().WhereNull("suspended_at").Where("email", "=", email).First(ctx)

	return auth.Found(&user, err)
}
```

然后在 `bootstrap/app.go` 中注册该类型，并以你的用户类型作为类型参数：

```go
Users: []laravel.UserProvider{laravel.Users[models.User](models.Users{})},
```

此后，Laravel 在所有查找用户的地方都会使用你的类型：通过 `auth.Session` 的登录、由[请求守卫](#stateless-authentication)认证的路由、[密码重置](/go/docs/passwords)以及[邮箱验证](/go/docs/verification)。已经登录的用户被封禁后，会在下一次请求时被退出登录。

<a name="naming-pages"></a>
### 为页面命名

Laravel 需要知道几个核心认证页面分别由哪些路由提供，这样它才能把访客重定向到你的登录表单，并生成密码重置和邮箱验证链接。Laravel 通过[路由名称](/go/docs/routing#named-routes)查找这些页面，因此请为应用中已有的这些路由指定如下名称：

| 路由名称 | 页面 | 谁会把用户送到这里 |
| --- | --- | --- |
| `login` | 登录页面 | [`Authenticate`](#redirecting-guests)，针对访客 |
| `dashboard`，否则为 `home` | 已登录用户的主页 | [`RedirectIfAuthenticated`](#pages-for-guests-only)，针对已登录用户 |
| `password.reset` | 设置新密码的表单 | [密码重置邮件](/go/docs/passwords#sending-reset-links)中的链接 |
| `verification.notice` | 要求用户验证邮箱的页面 | [`RequireVerifiedEmail`](/go/docs/verification#requiring-a-verified-email) |
| `verification.verify` | 验证邮箱的处理器 | [验证邮件](/go/docs/verification#sending-verification-links)中的链接 |

例如，`routes/web.go` 中的这个路由为你的登录页面命名：

```go
route.Get("/login", sessions.Create).Name("login")
```

你不需要为每个页面都命名，只需命名应用中已有的页面。例如，如果你的用户不需要验证邮箱，就可以省略 `verification.notice` 和 `verification.verify`。Laravel 邮件中的链接会填充对应路由的部分参数，因此 `password.reset` 路由需要一个 `{token}` 参数，`verification.verify` 路由需要 `{id}` 和 `{hash}`。

<a name="logging-users-in"></a>
## 用户登录

用户通过登录页面上的表单登录。表单提交到的处理器会检查用户的邮箱和密码，然后把用户保存到 Session 中，这样你的处理器就能在后续请求中获取到他们。

<a name="attempting-a-login"></a>
### 尝试登录

在该处理器中，验证表单并把邮箱和密码传给 `auth.Attempt`。它会查找用户、检查密码并让其登录：

```go
package sessions

import (
	"go.laravel.com/auth"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type Login struct {
	Email    string `json:"email" transform:"lowercase"`
	Password string `json:"password"`
	Remember bool   `json:"remember"`
}

func (f *Login) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntendedRoute("dashboard")
}
```

当邮箱或密码错误时，`Attempt` 会返回一个[验证](/go/docs/validation)错误。浏览器会回到表单页，并在 `email` 字段上显示“These credentials do not match our records.”，而 JSON 客户端会收到 `422`。如果你在 `auth.Session` 上设置了 `Username`，错误会改为挂在该字段上，因此请让表单字段使用相同的名称。

如果你的登录页面上还有注册表单，请用 `r.ValidateIn[Login]("login")` 代替 `r.Validate` 来验证登录表单。这样凭据错误会和该表单的其他错误一起放入 `login` 错误包中，视图可以用 `{{error "email" "login"}}` 读取它。想了解更多，请查阅验证指南中关于[包含多个表单的页面](/go/docs/validation#pages-with-several-forms)的章节。

登录成功时，`Attempt` 会为 Session 分配一个新 ID，并把用户保存到其中。`auth.RedirectIntendedRoute` 会把用户送往他们在被 [`Authenticate`](#redirecting-guests) 送去登录之前想要访问的页面，否则送往你指定的命名路由（`auth.RedirectIntended` 则回退到一个路径字符串）。

Laravel 使用 bcrypt 对密码进行哈希。当你调高 `BCRYPT_ROUNDS` 后，`Attempt` 会在用户下次登录时用新的轮数重新哈希其密码，详见[哈希](/go/docs/hashing#determining-if-a-password-needs-to-be-rehashed)。

<a name="throttling-login-attempts"></a>
### 限制登录尝试次数

请对登录处理器进行限流，以免攻击者每分钟尝试成千上万个密码。如果只想统计失败的尝试，并在用户登录成功后清除计数器，请在调用 `auth.Attempt` 之前检查[限流](/go/docs/rate-limiting#counting-only-some-attempts)，并且只在失败时调用 `rate.Hit`：

```go
package sessions

import (
	"errors"
	"strings"

	"go.laravel.com/auth"
	"go.laravel.com/rate"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	limit := rate.PerMinute(5)
	key := "login:" + strings.ToLower(form.Email) + "|" + r.IP()

	if _, err := rate.Check(r, key, limit); err != nil {
		if tooMany, ok := errors.AsType[*rate.TooManyAttemptsError](err); ok {
			return web.Fail(tooMany.On("email", "Too many login attempts. Please try again later."))
		}

		return web.Fail(err)
	}

	if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
		_, _ = rate.Hit(r, key, limit)

		return web.Fail(err)
	}

	_ = rate.Clear(r, key)

	return auth.RedirectIntendedRoute("dashboard")
}
```

<a name="remembering-users"></a>
### 记住用户

许多应用会在登录表单上显示一个“记住我”复选框。把复选框的值作为最后一个参数传给 `Attempt`：

```go
if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
	return web.Fail(err)
}
```

被记住的用户会得到一个加密的 Cookie `remember_web`，有效期为 400 天。在他们的 Session 过期之后，这个 Cookie 会在他们下次访问时让其重新登录。

<a name="logging-in-a-user-you-already-have"></a>
### 登录一个已有的用户

要在不检查密码的情况下让用户登录（例如刚注册完成时），请把用户传给 `auth.Login`。最后一个参数表示是否记住该用户：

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

	return web.RedirectRoute("dashboard")
}
```

在保存密码之前先对其进行[哈希](/go/docs/hashing)，这样明文就永远不会进入你的数据库。对于长到无法哈希的密码，`hash.Password` 规则会让验证失败，这样用户会在密码字段上看到错误，而不是看到一个错误页面。

在 PostgreSQL 和 SQLite 上，文本比较区分大小写，因此 `Taylor@example.com` 和 `taylor@example.com` 在注册或登录时不会匹配。添加 `transform:"lowercase"` 可以在 `model.Unique` 和 `auth.Attempt` 运行之前把邮箱地址规范化。想了解更多，请查阅验证指南中关于[转换输入字段](/go/docs/validation#transforming-input-fields)的章节。

<a name="handling-a-failed-login-yourself"></a>
### 自行处理登录失败

`Attempt` 会先调用 `auth.Validate`，再调用 `auth.Login`。如果你想自己决定登录失败时该做什么，可以自行调用这两个函数。`Validate` 返回邮箱和密码匹配的用户（但不会让其登录），没有匹配时返回 nil。

例如，假设你的 `users` 表有一个可为空的 `suspended_at` 列，你的 `User` 用一个 `SuspendedAt *time.Time` 字段保存它。下面这个处理器针对[上文](#attempting-a-login)的 `Login` 表单，它会记录失败的尝试，并告诉被封禁的用户为什么无法登录：

```go
import (
	"log/slog"

	"go.laravel.com/auth"
	"go.laravel.com/web"

	"app/models"
)

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	user, err := auth.Validate[models.User](r, form.Email, form.Password)
	if err != nil {
		return web.Fail(err)
	}
	if user == nil {
		slog.InfoContext(r, "failed login", "email", form.Email)

		return web.Invalid("email", "These credentials do not match our records.")
	}
	if user.SuspendedAt != nil {
		return web.Invalid("email", "This account has been suspended.")
	}

	if err := auth.Login(r, user, form.Remember); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntended("/dashboard")
}
```

<a name="retrieving-the-logged-in-user"></a>
## 获取已登录的用户

在处理器中，用你的用户类型调用 `r.User` 即可获取已登录的用户，对于访客则返回 `nil`：

```go
package dashboard

import (
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user := r.User[models.User]()

	return inertia.Render("Dashboard", inertia.Props{"name": user.Name})
}
```

在受 [`Authenticate`](#protecting-routes) 保护的路由上，用户永远不会是 nil。Session 中间件会在你的处理器运行之前加载一次用户，因此 `r.User` 不返回错误，并且请求期间的每次调用都共享这一次查询。

处理器之下的代码可以通过 `auth.User` 从其 `ctx` 中读取用户，因此不需要把用户作为参数传入。在访客也能看到的页面上，请检查是否为 nil：

```go
package dashboard

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
)

func greeting(ctx context.Context) string {
	if user := auth.User[models.User](ctx); user != nil {
		return "Welcome back, " + user.Name
	}

	return "Welcome"
}
```

处理器会调用 `greeting(r)`。同样的调用在[监听器](/go/docs/events)中也可以使用，此时 `auth.User` 返回分发该事件的用户。新应用在 `models/user.go` 中用 `models.CurrentUser` 包装了 `auth.User`，这样读取用户的代码就不必重复书写方括号中的类型：

```go
func CurrentUser(ctx context.Context) *User {
	return auth.User[User](ctx)
}
```

如果你只需要知道是否有人登录，而不需要用户本身，请调用 `auth.Check`。`auth.ID` 以文本形式返回已登录用户的 ID，对于访客则返回 `""`：

```go
if auth.Check(r) {
	// 用户已登录...
}

if id := auth.ID(r); id != "" {
	// ...
}
```

这两个函数同样接受上下文，因此它们可以在[中间件](/go/docs/middleware)以及处理器调用的代码中使用。

页面的布局通常也会显示用户，比如在导航栏中。你可以在 `bootstrap/app.go` 的 `share` 函数中，把已登录的用户作为 `auth.user` prop 共享给每个 Inertia 页面，这样各个处理器就不必再传入它。想了解更多，请查阅 Inertia 指南中关于[共享数据](/go/docs/inertia#shared-data)的章节。在[视图](/go/docs/templates)中，`user` 函数返回已登录的用户，详见模板指南中关于[用户与能力](/go/docs/templates#users-and-abilities)的章节。

[队列任务（job）](/go/docs/queues)、命令和调度任务都没有已登录的用户，因此在这些地方调用 `auth.User` 会 panic。请改为通过[模型字段](/go/docs/queues#models-in-jobs)把任务所代表的用户交给它。如果任务运行的代码会从上下文中读取已登录的用户（比如一个记录是谁发布了文章的监听器），请使用 `auth.WithUser` 让用户登录。它返回上下文的一个副本，用户在其中处于登录状态，因此 `auth.User`、`auth.Check` 和 `auth.Authorize` 会像在请求中一样工作：

```go
package jobs

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
	"app/posts"
)

type PublishPost struct {
	Author models.User `queue:"model"`
	Post   models.Post `queue:"model"`
}

func (j PublishPost) Handle(ctx context.Context) error {
	ctx = auth.WithUser(ctx, &j.Author)

	return posts.Publish(ctx, &j.Author, &j.Post)
}
```

这里的 `app/posts` 代表一个[你自己的包](/go/docs/structure#adding-your-own-packages)，它把作者作为参数接收。

<a name="protecting-routes"></a>
## 保护路由

`auth.Authenticate` 中间件只放行已登录的用户。在路由文件中把它附加到一组路由上：

```go
package routes

import (
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/dashboard"
	"app/handlers/settings"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
		route.Get("/dashboard", dashboard.Show).Name("dashboard")
		route.Get("/settings", settings.Show)
	})
}
```

<a name="redirecting-guests"></a>
### 重定向访客

`Authenticate` 会把访客送往名为 [`login`](#naming-pages) 的路由。如果访客是通过 `GET` 访问某个页面，`Authenticate` 会把该页面的 URL 保存到 Session 中，这样 `auth.RedirectIntended` 就能在他们登录后把他们送回那里。期望 JSON 的请求，或者没有 `login` 路由的应用，则会收到 `401`。

处理器或表单也可以通过以 `auth.ErrUnauthenticated` 失败来把访客送往登录页面。

<a name="pages-for-guests-only"></a>
### 仅限访客的页面

`auth.RedirectIfAuthenticated` 中间件会把已登录的用户送往名为 `dashboard` 的路由，否则是 `home`，再否则是 `/`。请把它用于登录页面这类仅限访客的页面：

```go
route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
	route.Get("/login", sessions.Create).Name("login")
	route.Post("/login", sessions.Store)
})
```

<a name="logging-out"></a>
## 退出登录

要让用户退出登录，请调用 `auth.Logout`。它会清除 Session 的数据，为 Session 分配新的 ID 和 CSRF 令牌，并让用户在所有设备上的“记住我”Cookie 失效：

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/web"
)

func Destroy(r *web.Request) *web.Response {
	if err := auth.Logout(r); err != nil {
		return web.Fail(err)
	}

	inertia.ClearHistory(r)

	return web.Redirect("/")
}
```

退出登录后，浏览器的后退按钮仍然可能显示用户登录期间看过的页面。使用 [Inertia](/go/docs/inertia#history-encryption) 时，请在 `bootstrap/app.go` 的 `inertia.Middleware` 中开启历史记录加密，并像上面那样在用户退出登录时调用 `inertia.ClearHistory`。这样后退按钮就无法恢复那些页面：

```go
m.Web.Append(inertia.Middleware{
	Share:          share,
	ErrorPage:      "Error",
	EncryptHistory: true,
})
```

<a name="logging-out-other-devices"></a>
### 让其他设备退出登录

在公用电脑上保持了登录状态的用户，可能希望从自己的设备上让那台电脑退出登录。要让用户退出其他所有 Session，同时不影响当前使用的设备，请确认其当前密码并把它传给 `auth.UpdatePassword`：

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type LogoutOtherDevices struct {
	Password string `json:"password"`
}

func (f *LogoutOtherDevices) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Password, rule.Required, auth.CurrentPassword))
}

func LogoutOthers(r *web.Request) *web.Response {
	form, err := r.Validate[LogoutOtherDevices]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.UpdatePassword(r, form.Password); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "You're logged out on your other devices.")

	return web.Back()
}
```

当字段与已登录用户的密码不匹配时，[`auth.CurrentPassword`](/go/docs/validation#current-password) 规则会拒绝该表单。

在底层，Laravel 会在每个 Session 和“记住我”Cookie 中保存用户密码哈希的一个签名指纹，并在每个请求上对其进行检查。bcrypt 每次哈希密码时都会生成新的随机盐，因此即使密码相同，`UpdatePassword` 保存的也是不同的哈希。Laravel 会把新指纹交给当前设备，使其保持登录状态，而其他所有设备的 Session 和“记住我”Cookie 会在下一次请求时无法通过检查，从而被退出登录。

<a name="changing-a-password"></a>
## 修改密码

要修改已登录用户的密码，请调用 `auth.UpdatePassword`。它会对密码进行哈希、保存哈希，并让当前设备保持登录状态。同时还应要求输入当前密码，这样即使有人发现用户的笔记本电脑没有锁屏，也无法接管该账号：

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type UpdatePassword struct {
	CurrentPassword string `json:"current_password"`
	Password        string `json:"password"`
}

func (UpdatePassword) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *UpdatePassword) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.CurrentPassword, rule.Required, auth.CurrentPassword),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdatePassword]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.UpdatePassword(r, form.Password); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Password updated.")

	return web.Back()
}
```

表单的 [`Authorize`](/go/docs/validation#authorizing-the-request) 方法会在表单验证之前把访客送往登录页面，而 `hash.Password` 会把密码限制在 bcrypt [能读取的长度](/go/docs/hashing#password-length)之内。

修改密码会让用户退出其他所有 Session 和“记住我”Cookie，包括攻击者正在使用的那些。只要保存的哈希发生变化，就会如此，即使你是通过其他方式（比如在命令中）保存它的。

<a name="stateless-authentication"></a>
## 无状态认证

API 客户端（比如移动应用或其他服务器）通常使用 bearer 令牌、API 密钥请求头或签名凭据来认证每个请求，而不是使用 Session Cookie。要认证这些无状态请求，请编写一个请求守卫。请求守卫是一个函数，它检查传入的请求并返回匹配的用户，当请求无法通过认证时返回 `nil`。

请保存每个 API 令牌的哈希而不是 API 令牌本身，这样即使数据库泄露，也不会泄露可用的令牌。对于足够长的随机令牌，SHA-256 哈希就已足够，而且与 bcrypt 哈希不同，数据库可以根据它查找行。例如，假设你的 `users` 表有一个保存 SHA-256 哈希的 `api_token` 列。下面这个位于 `handlers/apitokens/apitokens.go` 的守卫会从 `Authorization: Bearer` 请求头中读取 API 令牌：

```go
package apitokens

import (
	"crypto/sha256"
	"encoding/hex"

	"go.laravel.com/auth"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func User(r *web.Request) (*models.User, error) {
	token := r.BearerToken()
	if token == "" {
		return nil, nil
	}
	sum := sha256.Sum256([]byte(token))

	user, err := model.Query[models.User]().Where("api_token", "=", hex.EncodeToString(sum[:])).First(r)

	return auth.Found(&user, err)
}
```

要用该守卫保护路由，请使用 `auth.Via`，它会为每个请求运行守卫：

```go
func API(route *routing.Router, cfg *config.Config) {
	route.Middleware(auth.Via(apitokens.User)).Get("/me", users.Me)
}
```

如果守卫返回 nil，请求得到的结果与 `Authenticate` 给访客的相同：在 API 路由上是 `401`。否则，`r.User`、`auth.Can` 以及其他函数会在你的处理器中返回守卫给出的用户：

```go
func Me(r *web.Request) *web.Response {
	return web.JSON(r.User[models.User]())
}
```

请求守卫不需要 Session，因此它可以在 `api` 组的路由上工作。由于那里没有 Session，`Attempt`、`Login`、`Logout` 和 `UpdatePassword` 在这些路由上会返回错误。

<a name="testing"></a>
## 测试

要以已登录用户的身份发送测试请求，请在测试客户端上使用 `ActingAs`：

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/tests"
)

func TestTheDashboardGreetsTheUser(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.ActingAs(&user).Get("/dashboard").AssertOK().AssertSee("Hello, " + user.Name)
}
```

`ActingAs` 在受[请求守卫](#stateless-authentication)保护的路由上同样有效，并且不会运行守卫。

新应用中的 [`User` 工厂](/go/docs/factories)会创建一个密码为 `password` 的用户。要测试登录本身，请用工厂创建一个用户，并把其凭据提交到你的登录路由。客户端会保留响应中的 Cookie 以及随之而来的 Session，供下一个请求使用：

```go
import "net/url"

func TestUsersCanLogIn(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.Post("/login", url.Values{"email": {user.Email}, "password": {"password"}}).
		AssertRedirect("/dashboard").
		AssertAuthenticatedAs(&user)

	client.Get("/dashboard").AssertOK()
}
```

`AssertAuthenticated` 检查请求结束后 Session 中是否有已登录的用户，`AssertAuthenticatedAs(&user)` 检查是哪个用户，而 `AssertGuest` 检查其中没有已登录的用户（例如在登录失败之后）。要检查某次登录是否记住了用户，请使用 `AssertCookiePresent("remember_web")`。

> [!NOTE]
> 这些认证断言读取的是 Session，而 `ActingAs` 让用户登录时并不经过 Session。除非处理器让某个用户登录，否则用 `ActingAs` 发送的请求在这些断言中会被视为访客。
