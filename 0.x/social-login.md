# 社交登录

- [简介](#introduction)
- [配置](#configuration)
    - [Google](#google)
    - [GitHub](#github)
    - [Microsoft](#microsoft)
- [准备 users 表](#preparing-your-users-table)
- [认证](#authentication)
    - [路由](#routing)
    - [让用户登录](#logging-the-user-in)
    - [关联已有账号](#linking-existing-accounts)
    - [当用户取消时](#when-the-user-cancels)
    - [访问作用域与可选参数](#access-scopes-and-optional-parameters)
- [获取用户详情](#retrieving-user-details)
    - [将登录限制在你的组织内](#restricting-logins-to-your-organization)
- [添加提供商](#adding-providers)
    - [从提供商的 API 读取资料](#reading-profiles-from-the-providers-api)
- [测试](#testing)

<a name="introduction"></a>
## 简介

第一次试用你的应用的人，可能并不想再编一个新密码。例如，一个 **Continue with Google** 按钮可以让他们用已有的账号注册，之后只需点击一下就能重新登录。`auth/social` 包让你的用户可以使用 Google、GitHub 或 Microsoft 账号登录，你还可以[添加其他提供商](#adding-providers)，比如 GitLab、Okta 或 Keycloak。它会把用户送往提供商、检查返回的响应，并把用户的 ID、姓名和邮箱地址交给你。由你决定保存哪些内容，然后像其他任何登录之后那样，用 [`auth.Login`](/go/docs/authentication#logging-in-a-user-you-already-have) 让用户登录。

由于社交登录把每次登录的状态保存在 [Session](/go/docs/session) 中，请把它的路由添加到 `routes/web.go`，其中的路由运行在 `web` 中间件组里。

<a name="configuration"></a>
## 配置

在用户能够通过某个提供商登录之前，请先在该提供商的开发者控制台中创建一个 OAuth 应用。控制台会给你一个客户端 ID 和一个客户端密钥，把它们添加到你的 `.env` 文件中。只需添加你的应用提供的那些提供商：

```ini
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
```

创建应用时，控制台还会要求填写回调 URL。用户批准你的应用之后，提供商就会把他们送到这个地址。Laravel 期望的是你应用主机上的 `/auth/{provider}/callback`（例如 `https://example.com/auth/google/callback`）。对于本地开发，请同时注册 `http://localhost:8000/auth/google/callback`。

要使用其他回调 URL，请把 `GOOGLE_REDIRECT_URI`、`GITHUB_REDIRECT_URI` 或 `MICROSOFT_REDIRECT_URI` 设置为你在提供商处注册的 URL，并让你的[回调路由](#routing)使用相同的路径。单独的路径是相对于请求的主机的：

```ini
GOOGLE_REDIRECT_URI=/login/google/callback
```

<a name="google"></a>
### Google

在 [Google Cloud 控制台](https://console.cloud.google.com/apis/credentials)中，创建一个类型为 **Web application** 的 **OAuth client ID**，并在 **Authorized redirect URIs** 下添加你的回调 URL。

<a name="github"></a>
### GitHub

在你的 GitHub 设置中，打开 **Developer settings**，再打开 **OAuth Apps**，然后创建一个新应用。它的 **Authorization callback URL** 就是你的回调 URL。

如果你的组织使用 GitHub Enterprise Server，请在你的企业实例上创建 OAuth 应用，并把 `GITHUB_URL` 设置为它的基础 URL。Laravel 会把登录重定向到该服务器，并从 `/api/v3` 读取用户资料：

```ini
GITHUB_URL=https://github.example.com
```

<a name="microsoft"></a>
### Microsoft

在 Microsoft Entra 管理中心，打开 **App registrations** 并注册一个新应用。把你的回调 URL 添加为 **Web** 重定向 URI，然后在 **Certificates & secrets** 下创建一个客户端密钥。

你选择的 **Supported account types** 必须与 `MICROSOFT_TENANT` 相匹配：

| `MICROSOFT_TENANT` | 谁可以登录 |
| --- | --- |
| `common` | 任何拥有工作、学校或个人 Microsoft 账号的人。默认值 |
| `organizations` | 任何拥有工作或学校账号的人 |
| `consumers` | 任何拥有个人 Microsoft 账号的人 |
| 租户 ID | 仅限该组织内的人 |

在 **Token configuration** 下，把 `xms_edov` 可选声明添加到 ID 令牌中。这个声明告诉 Laravel 工作或学校账号的邮箱地址是否属于正在登录的人。没有它的话，Laravel 会把这些地址报告为未验证，你的应用也就无法把这些账号[关联](#linking-existing-accounts)到已有用户。个人 Microsoft 账号不需要这个声明。

<a name="preparing-your-users-table"></a>
## 准备 users 表

你的 users 表需要记录每个用户对应哪个提供商账号，因此请添加 `provider` 和 `provider_id` 列。通过提供商注册的用户没有密码，因此还要把 `password` 列改为可为空。下面这个迁移修改的是新应用创建的 `users` 表：

```go
// database/migrations/2026_11_12_000000_add_social_login_to_users_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func addSocialLoginToUsersTable(ctx context.Context) error {
	return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
		table.String("password").Nullable().Change()
		table.String("provider").Nullable()
		table.String("provider_id").Nullable()

		table.Unique("provider", "provider_id")
	})
}
```

把它列在 `database/migrations/migrations.go` 的 `All` 中，放在创建该表的迁移之后：

```go
{Name: "2026_11_12_000000_add_social_login_to_users_table", Run: addSocialLoginToUsersTable},
```

然后把这些字段添加到你的 `User` 模型上，并把它的密码改为指针，对于没有密码的用户，它是 `nil`。`social.Provider` 字段保存提供商的名称（`google` 或 `github`）。请保留你已经添加到模型上的方法，比如[密码重置](/go/docs/passwords)邮件所需的 `MailAddress`：

```go
// models/user.go
package models

import (
	"time"

	"go.laravel.com/auth/social"
)

type User struct {
	ID              int64            `json:"id"`
	Name            string           `json:"name"`
	Email           string           `json:"email"`
	EmailVerifiedAt *time.Time       `json:"email_verified_at"`
	Password        *string          `json:"-"`
	RememberToken   *string          `json:"-"`
	Provider        *social.Provider `json:"provider"`
	ProviderID      *string          `json:"-"`
	CreatedAt       time.Time        `json:"created_at"`
	UpdatedAt       time.Time        `json:"updated_at"`
}
```

对于有密码的用户，你的登录表单会照常工作。通过提供商注册的用户在通过[密码重置](/go/docs/passwords)设置密码之前，无法通过表单登录。

<a name="authentication"></a>
## 认证

<a name="routing"></a>
### 路由

要让用户通过提供商登录，你需要两个路由：一个把用户送往提供商，另一个在用户回来时接收他们。使用 `{provider}` 参数可以让一对路由服务所有提供商。请把它们添加到 `routes/web.go` 中的 [`RedirectIfAuthenticated`](/go/docs/authentication#pages-for-guests-only) 组里，与其他仅限访客的页面放在一起：

```go
// routes/web.go
package routes

import (
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/sociallogin"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
		route.Get("/auth/{provider}/redirect", sociallogin.Redirect)
		route.Get("/auth/{provider}/callback", sociallogin.Callback)
	})
}
```

重定向处理器位于你自己的 `sociallogin` 包中，它把提供商传给 `social.Redirect`，后者会把用户送往提供商的登录页面：

```go
// handlers/sociallogin/sociallogin.go
package sociallogin

import (
	"go.laravel.com/auth/social"
	"go.laravel.com/web"
)

func Redirect(r *web.Request) *web.Response {
	return social.Redirect(r, social.Provider(r.PathValue("provider")))
}
```

`social.Redirect` 接受 `google`、`github`、`microsoft` 以及[你添加的提供商](#adding-providers)的名称，因此 URL 中带有其他任何提供商名称的请求都会得到 `404`。没有设置客户端 ID 和密钥的提供商同样会得到 `404`，并且日志中会有一条警告指出需要设置的变量。

在登录页面上用 Inertia 的 `<Link>` 或普通的 `<a>` 标签链接到重定向路由。`social.Redirect` 会告诉 Inertia 以整页加载的方式离开你的应用：

```tsx
import { Link } from "@inertiajs/react";

<Link href="/auth/google/redirect">Continue with Google</Link>
<Link href="/auth/microsoft/redirect">Continue with Microsoft</Link>
```

<a name="logging-the-user-in"></a>
### 让用户登录

当用户批准你的应用后，提供商会把他们送回你的回调路由。在那里，`social.User` 会检查该回调是否属于这个用户的 Session 发起的一次登录，然后向提供商询问用户是谁。下面这个位于同一文件中的回调处理器会在用户首次访问时创建其账号，并让其登录：

```go
package sociallogin

import (
	"cmp"
	"context"
	"database/sql"
	"errors"

	"go.laravel.com/auth"
	"go.laravel.com/auth/social"
	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Callback(r *web.Request) *web.Response {
	profile, err := social.User(r, social.Provider(r.PathValue("provider")))
	if err != nil {
		return web.Fail(err)
	}

	user, err := findOrCreateUser(r, profile)
	if err != nil {
		return web.Fail(err)
	}
	if user == nil {
		inertia.Flash(r, "status", "We couldn't confirm your email address.")

		return web.Redirect("/login")
	}

	if err := auth.Login(r, user, true); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntended("/dashboard")
}

func findOrCreateUser(ctx context.Context, profile *social.Profile) (*models.User, error) {
	linked, err := model.Query[models.User]().
		Where("provider", "=", profile.Provider).
		Where("provider_id", "=", profile.ID).
		First(ctx)
	if err == nil {
		return &linked, nil
	}
	if !errors.Is(err, sql.ErrNoRows) {
		return nil, err
	}

	email := profile.VerifiedEmail()
	if email == "" {
		return nil, nil
	}

	user, err := model.Query[models.User]().Where("email", "=", email).First(ctx)
	if errors.Is(err, sql.ErrNoRows) {
		now := date.Now(ctx)
		user = models.User{
			Name:            cmp.Or(profile.Name, email),
			Email:           email,
			EmailVerifiedAt: &now,
			Provider:        &profile.Provider,
			ProviderID:      &profile.ID,
		}

		return &user, model.Create(ctx, &user)
	}
	if err != nil {
		return nil, err
	}

	if user.EmailVerifiedAt == nil {
		values := db.Values{"password": nil, "email_verified_at": date.Now(ctx)}
		if err := model.Update(ctx, &user, values); err != nil {
			return nil, err
		}
	}
	if user.Provider == nil {
		values := db.Values{"provider": profile.Provider, "provider_id": profile.ID}
		if err := model.Update(ctx, &user, values); err != nil {
			return nil, err
		}
	}

	return &user, nil
}
```

该处理器通过用户在提供商处的 ID 查找回访用户，即使他们在提供商那里更改了邮箱地址，这个 ID 也保持不变。请始终先通过 `profile.Provider` 和 `profile.ID` 查找用户，绝不要仅凭邮箱查找。

提供商已经确认了新用户的邮箱地址，因此处理器把它标记为已验证，用户不会收到[验证邮件](/go/docs/verification)。当提供商没有发来已验证的地址时，`findOrCreateUser` 不返回用户，处理器会带着一条消息把用户送回登录页面。处理器用 [`inertia.Flash`](/go/docs/inertia#flash-data) 闪存这条消息，这样登录页面就能收到它。

<a name="linking-existing-accounts"></a>
### 关联已有账号

用密码注册的人之后可能会点击 **Continue with Google**。上面的处理器会通过邮箱地址找到他们的账号，把它关联到他们的 Google 账号，并让他们登录。

在关联一个邮箱地址从未被你的应用验证过的账号之前，处理器会移除该账号的密码，并把地址标记为已验证。否则，有人可以用别人的地址和自己的密码注册，并在地址的主人关联其 Google 账号之后继续使用那个密码。移除密码还会让用它建立的所有 Session 和记住我 Cookie 退出登录。如果地址的主人想要密码，可以通过[密码重置](/go/docs/passwords)设置一个。

只能通过 `VerifiedEmail` 返回的邮箱地址来关联账号。只有当提供商确认用户控制着该地址时，它才会返回这个地址。未验证的地址可能是任何人的。例如，任何 Microsoft 组织的管理员都可以把你用户的邮箱地址分配给自己组织中的某个账号。按这个地址进行关联会让他们以你用户的身份登录。

当你需要把该地址用于其他用途（比如作为联系地址）时，请读取 `profile.Email`。即使提供商没有验证该地址，它也会保存这个地址，而 `profile.EmailVerified` 表示提供商是否验证过。

<a name="when-the-user-cancels"></a>
### 当用户取消时

当用户在提供商的授权同意页面上拒绝时，`social.User` 返回 `social.ErrDenied`。把它传给 `web.Fail` 会以 `403` 进行响应。大多数应用会改为把用户送回登录页面，做法是在回调处理器中先检查这个错误：

```go
profile, err := social.User(r, social.Provider(r.PathValue("provider")))
if errors.Is(err, social.ErrDenied) {
	return web.Redirect("/login")
}
if err != nil {
	return web.Fail(err)
}
```

其他错误请传给 `web.Fail`。`social.ErrInvalidState` 是一个 `403`，对应不属于本 Session 中某次登录的回调（例如再次打开了一个旧的回调 URL）。`*social.ProviderError` 是一个 `502`，对应提供商出现故障的情况，Laravel 会上报它，因此你可以在日志中找到原因。

<a name="access-scopes-and-optional-parameters"></a>
### 访问作用域与可选参数

每个提供商默认请求用户的资料和邮箱地址。要请求更多权限（比如访问用户的 GitHub 仓库），请带上作用域调用 `social.RedirectWith`。它们会追加到默认作用域之上：

```go
func ConnectGitHub(r *web.Request) *web.Response {
	return social.RedirectWith(r, social.GitHub, social.Options{Scopes: []string{"repo"}})
}
```

有些提供商在重定向时接受其他参数。例如，`prompt=select_account` 会让 Google 和 Microsoft 显示账号选择器，即使用户只登录了一个账号：

```go
return social.RedirectWith(r, social.Google, social.Options{
	Params: url.Values{"prompt": {"select_account"}},
})
```

不要把 `state`、`scope` 或 `redirect_uri` 放进 `Params`。社交登录会自行设置它们，`RedirectWith` 遇到它们会 panic。请使用 `Scopes` 来请求作用域。

<a name="retrieving-user-details"></a>
## 获取用户详情

`social.User` 返回一个 `*social.Profile`。它的字段如下：

| 字段 | 类型 | 保存的内容 |
| --- | --- | --- |
| `Provider` | `social.Provider` | 用户登录所用的提供商 |
| `ID` | `string` | 用户在提供商处的 ID。它永远不会改变 |
| `Name` | `string` | 用户的全名 |
| `Nickname` | `string` | 用户的用户名（例如其 GitHub 用户名）。Google 和 Microsoft 没有这一项 |
| `Email` | `string` | 邮箱地址，无论提供商是否验证过 |
| `EmailVerified` | `bool` | 提供商是否验证过用户拥有 `Email` |
| `Avatar` | `string` | 用户头像的 URL。Microsoft 不会发送这一项 |
| `Token` | `social.Token` | 访问令牌，用于代表用户调用提供商的 API |
| `Raw` | `map[string]any` | 提供商提供的关于用户的全部信息 |

提供商没有发送的字段为空。`Token` 字段中的 `social.Token` 在 `Access` 中保存访问令牌本身。当提供商发送了相应内容时，它的 `Refresh` 和 `ExpiresAt` 字段会被设置，而 `Scopes` 列出用户授予的作用域。打印 `social.Token` 时会隐藏访问令牌，但把它编码为 JSON 时不会。如果你之后需要调用提供商的 API，请把 `social.Token` 保存在一个[加密列](/go/docs/encryption#encrypted-lists-and-structs)中，这需要在迁移中使用 `text` 列（`table.Text("github_token").Nullable()`）：

```go
// models/user.go
package models

import (
	"go.laravel.com/auth/social"
	"go.laravel.com/crypt"
)

type User struct {
	ID int64 `json:"id"`
	// ...
	GitHubToken *crypt.Encrypted[social.Token] `json:"-" db:"github_token"`
}
```

`db` 标签指定了列名，因为该字段名转换成蛇形命名会是 `git_hub_token`。在回调中保存 `profile.Token`，之后每当需要通过 [HTTP 客户端](/go/docs/http-client)调用提供商的 API 时，读取令牌的 `Access` 即可：

```go
// 在回调中保存加密后的令牌...
err := model.Update(r, user, db.Values{"github_token": profile.Token})

// 之后，读取解密后的令牌来调用提供商的 API...
if user.GitHubToken != nil {
	repos, err := httpclient.Token(user.GitHubToken.Value.Access).
		Get(r, "https://api.github.com/user/repos")
}
```

对于提供商发送的其他任何内容，请在回调中读取 `Raw`。对于 Google 和 Microsoft，`Raw` 保存用户 ID 令牌中的声明。对于 GitHub，它保存 GitHub 的 `/user` API 的响应，其中包含用户的公司：

```go
company, _ := profile.Raw["company"].(string)
```

<a name="restricting-logins-to-your-organization"></a>
### 将登录限制在你的组织内

要只允许你自己组织的 Microsoft 账号登录，请把 [`MICROSOFT_TENANT`](#microsoft) 设置为你的租户 ID。这样 Microsoft 就会拒绝其他所有人。

Google 则需要在回调处理器中、紧接着 `social.User` 返回资料之后做一次检查。Google Workspace 账号在 `hd` 声明中带有其域名，而个人账号没有这个声明：

```go
if profile.Provider == social.Google && profile.Raw["hd"] != "example.com" {
	return web.Abort(http.StatusForbidden)
}
```

你也可以在 [`Params`](#access-scopes-and-optional-parameters) 中传入 `"hd": {"example.com"}`，这样 Google 的账号选择器就只会列出你组织的账号。不过仍然要保留这项检查，因为任何人都可以从 URL 中去掉这个参数。

<a name="adding-providers"></a>
## 添加提供商

除了 Google、GitHub 和 Microsoft 之外，你还可以用自己选择的名称注册任何 OAuth 2.0 提供商，比如 GitLab、Okta 或 Keycloak。注册之后，`social.Redirect`、`social.User` 和 `FakeSocial` 都会接受该提供商名称，并使用与内置提供商相同的 state 和 PKCE 校验，因此你的路由、回调处理器和测试无需改动即可工作。请在提供商的开发者设置中把 `/auth/{provider}/callback` 注册为回调 URL（比如 `/auth/gitlab/callback`）。

要添加提供商，请在 `bootstrap/app.go` 中选项的 `Register` 函数里注册一个 `social.OAuth2` 条目，并提供该提供商的授权 URL、令牌 URL 和用户信息 URL。从 `app.Env()` 读取设置会在测试中遵循 `.env.testing` 和 `laraveltest.Env`。例如，下面的代码注册了 GitLab，并允许你通过 `GITLAB_URL` 把它指向一个自托管的 GitLab 实例：

```go
// bootstrap/app.go
func Options() laravel.Options {
	return laravel.Options{
		Register: func(app *laravel.Registrar) error {
			gitlab := app.Env().String("GITLAB_URL", "https://gitlab.com")

			app.SocialProvider("gitlab", social.OAuth2{
				AuthorizeURL: gitlab + "/oauth/authorize",
				TokenURL:     gitlab + "/oauth/token",
				Scopes:       []string{"openid", "profile", "email"},
				ClientID:     app.Env().String("GITLAB_CLIENT_ID", ""),
				ClientSecret: app.Env().String("GITLAB_CLIENT_SECRET", ""),
				User:         social.UserInfo(gitlab + "/oauth/userinfo"),
			})

			return nil
		},
		// ...
	}
}
```

```ini
GITLAB_URL=https://gitlab.example.com
GITLAB_CLIENT_ID=
GITLAB_CLIENT_SECRET=
```

`social.UserInfo` 读取标准的 OpenID Connect 用户信息端点，GitLab、Okta、Keycloak 和 Auth0 等提供商都支持它。它把 `sub` 映射到 `ID`，把 `preferred_username` 映射到 `Nickname`，把 `picture` 映射到 `Avatar`，并把 `name`、`email` 和 `email_verified` 映射到 `social.Profile` 上对应的字段。端点返回的每个字段也都可以在 `Raw` 中取到（例如 GitLab 的 `groups`）。请在 `Scopes` 中包含 `"openid"`，这样提供商才会返回标准的 OpenID Connect 声明。

如果某个提供商的 `ClientID` 为空，它的路由会返回 `404` 响应。要为单次登录请求额外的作用域，请把它们传给 [`social.RedirectWith`](#access-scopes-and-optional-parameters)。

如果你要在一个[包](/go/docs/packages)中分发提供商，请在该包的 `Register` 方法中用 `app.SocialProvider("gitlab", provider)` 注册它。在你应用的 `Register` 函数中注册的提供商，优先级高于包中的提供商以及 Laravel 内置的 `google`、`github` 和 `microsoft` 提供商。

> [!WARNING]
> `VerifiedEmail` 信任提供商的 `email_verified` 字段。对于由第三方管理的提供商（比如某个客户的 Okta 组织），哪些地址算作已验证是由该管理员控制的。只有通过其管理员值得你信任的提供商，才可以按邮箱地址[关联已有账号](#linking-existing-accounts)。

<a name="reading-profiles-from-the-providers-api"></a>
### 从提供商的 API 读取资料

有些 OAuth 2.0 提供商不返回标准的 OpenID Connect 字段。例如，Discord 在 `username` 中返回用户的账号名，在 `verified` 中返回其邮箱验证状态。对于这些提供商，请提供一个 `User` 函数，用访问令牌获取用户的资料：

```go
// bootstrap/app.go
Register: func(app *laravel.Registrar) error {
	app.SocialProvider("discord", social.OAuth2{
		AuthorizeURL: "https://discord.com/oauth2/authorize",
		TokenURL:     "https://discord.com/api/oauth2/token",
		Scopes:       []string{"identify", "email"},
		ClientID:     app.Env().String("DISCORD_CLIENT_ID", ""),
		ClientSecret: app.Env().String("DISCORD_CLIENT_SECRET", ""),
		User:         sociallogin.DiscordUser,
	})

	return nil
},
```

`User` 函数通过 [HTTP 客户端](/go/docs/http-client)调用 Discord 的 API，并把响应映射为一个 `social.Profile`：

```go
// handlers/sociallogin/discord.go
package sociallogin

import (
	"context"

	"go.laravel.com/auth/social"
	"go.laravel.com/httpclient"
)

func DiscordUser(ctx context.Context, token social.Token) (*social.Profile, error) {
	res, err := httpclient.Token(token.Access).
		EnsureSuccessful().
		Get(ctx, "https://discord.com/api/users/@me")
	if err != nil {
		return nil, err
	}

	type discordUser struct {
		ID       string `json:"id"`
		Username string `json:"username"`
		Name     string `json:"global_name"`
		Email    string `json:"email"`
		Verified bool   `json:"verified"`
	}
	user, err := res.JSON[discordUser]()
	if err != nil {
		return nil, err
	}

	return &social.Profile{
		ID:            user.ID,
		Name:          user.Name,
		Nickname:      user.Username,
		Email:         user.Email,
		EmailVerified: user.Verified,
	}, nil
}
```

Laravel 会自动填充返回的资料上的 `Provider` 和 `Token`。如果你的 `User` 函数返回错误或空的 `ID`，登录会以 `*social.ProviderError` 失败，并返回 `502` 响应。只有当提供商明确确认用户拥有该邮箱地址时才设置 `EmailVerified`，因为[关联已有账号](#linking-existing-accounts)依赖于它。

<a name="testing"></a>
## 测试

你的测试不应该真的去登录 Google。测试客户端的 `FakeSocial` 方法返回一个客户端，用它通过某个提供商登录时会跳过该提供商。使用这个客户端时，`social.Redirect` 会把用户送往一个假的 URL，而 `social.User` 返回你提供的资料，既不询问提供商，也不检查 Session：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/auth/social"
	"go.laravel.com/db"

	"app/tests"
)

func TestPeopleCanSignUpWithGoogle(t *testing.T) {
	client := tests.New(t)
	google := client.FakeSocial(social.Google, &social.Profile{
		ID:            "google-123",
		Name:          "Taylor Otwell",
		Email:         "taylor@laravel.com",
		EmailVerified: true,
	})

	google.Get("/auth/google/redirect").AssertRedirect("https://social.fake/google/authorize")
	google.Get("/auth/google/callback").AssertRedirect("/dashboard")

	client.Get("/dashboard").AssertOK()
	client.AssertDatabaseHas("users", db.Values{
		"email":       "taylor@laravel.com",
		"provider_id": "google-123",
	})
}
```

这个假客户端与 `client` 共享 Cookie，因此它登录的用户在 `client` 的请求中也保持登录状态。

假资料的 `Raw` 是 `nil`，因此读取它的代码（比如 [`hd` 检查](#restricting-logins-to-your-organization)）找不到任何声明，会拒绝该用户。请在 `Raw` 中为假资料提供提供商本应发送的声明：

```go
google := client.FakeSocial(social.Google, &social.Profile{
	ID:            "google-123",
	Email:         "taylor@example.com",
	EmailVerified: true,
	Raw:           map[string]any{"hd": "example.com"},
})
```

要测试带着未验证邮箱地址到来的用户，请让 `EmailVerified` 保持 false。要测试取消登录的用户，请使用 `FakeSocialDenied`。下面这个测试针对的是[当用户取消时](#when-the-user-cancels)中的回调，它会把用户送回登录页面：

```go
client.FakeSocialDenied(social.Microsoft).Get("/auth/microsoft/callback").AssertRedirect("/login")
```
