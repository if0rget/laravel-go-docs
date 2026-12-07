# 功能开关

- [简介](#introduction)
- [配置](#configuration)
    - [features 表](#the-features-table)
- [定义功能](#defining-features)
    - [列出你的功能](#listing-your-features)
    - [存储名称](#stored-names)
    - [查询、服务与配置](#services-and-config)
- [富值](#rich-values)
- [检查功能](#checking-features)
    - [用户](#users)
    - [团队与其他作用域](#teams-and-other-scopes)
    - [访客](#guests)
    - [应用级功能](#application-wide-features)
    - [中间件](#middleware)
    - [与页面共享功能](#sharing-features-with-pages)
    - [预加载](#eager-loading)
- [Before 钩子](#before-hooks)
- [更新值](#updating-values)
    - [一次更新所有作用域](#every-scope-at-once)
    - [清除功能](#purging-features)
- [按名称使用功能](#features-by-name)
- [自定义功能存储](#feature-stores-of-your-own)
- [测试](#testing)

<a name="introduction"></a>
## 简介

功能开关让你能够逐步推出新功能，而无需在每一步都进行部署。你可以先为内部员工开启一个新 API，再扩大到百分之一的顾客，最终为所有人开启。你还可以进行 A/B 实验，例如为每位用户显示三种颜色之一的"立即购买"按钮，并保留销量最好的那种颜色。

在 Laravel 中，功能是一个 Go 函数，它为某个用户、某个团队或整个应用决定该功能的初始值。Laravel 会存储这个值，因此该用户在之后的每次请求中都会得到相同的答案，直到你更改或移除它。`feature` 包负责定义你的功能，并使用你传给它的上下文（比如处理器中的请求）来检查它们。

<a name="configuration"></a>
## 配置

默认情况下，Laravel 把功能值存储在你的数据库中，因此每台服务器对每位用户的值都保持一致，并且已存储的值在部署之后依然保留。请用以下环境变量配置 Laravel 存储功能值的位置：

| 变量 | 默认值 | 用途 |
| --- | --- | --- |
| `FEATURE_STORE` | `database` | `database`、`memory`，或某个[包](/go/docs/packages#what-a-package-can-add)添加的存储的名称。 |
| `DB_FEATURE_CONNECTION` | 默认数据库 | `database` 存储使用的连接，取自 [`cfg.Database.Connections`](/go/docs/database#using-more-than-one-database) 之一。 |
| `DB_FEATURE_TABLE` | `features` | `database` 存储使用的表。 |

`memory` 存储把值保存在每个进程的内存中，进程停止时这些值就会丢失。它适合本地开发和测试，并且当你的应用没有数据库（即未设置 `DATABASE_URL`）时，Laravel 会自动使用它。

<a name="the-features-table"></a>
### features 表

`database` 存储把值保存在 `features` 表中。在检查你的第一个功能之前，请创建一个调用 `feature.CreateTable(ctx)` 的[迁移](/go/docs/migrations)，并把它列入 [`migrations.All`](/go/docs/migrations#registering-migrations)：

```go
// database/migrations/2026_01_01_000000_create_features_table.go
package migrations

import (
	"context"

	"go.laravel.com/feature"
)

func createFeaturesTable(ctx context.Context) error {
	return feature.CreateTable(ctx)
}
```

然后运行你的迁移：

```shell
laravel migrate
```

`feature.CreateTable` 会创建 `features` 表（或 `DB_FEATURE_TABLE` 配置的表），并在 `name` 和 `scope` 上建立唯一索引，这样并发的首次检查就会对同一个存储值达成一致。

<a name="defining-features"></a>
## 定义功能

要定义一个功能，请用功能的名称和它的函数调用 `feature.Define`，并把结果保存在 `features` 包的一个包级变量中。该函数接收一个上下文以及它要为之作出决定的作用域（通常是你的 `*models.User`），并返回该功能是否激活。例如，如果你的 `User` 模型有一个 `IsStaff` 字段，下面这个功能会为内部员工以及百分之一的其他用户启用新 API：

```go
// features/features.go
package features

import (
	"context"

	"go.laravel.com/feature"
	"go.laravel.com/lottery"

	"app/models"
)

var NewAPI = feature.Define("new_api", func(ctx context.Context, user *models.User) (bool, error) {
	return user.IsStaff || lottery.Odds(1, 100).Draw(ctx), nil
})
```

该函数会为每位用户运行一次，即在首次为该用户检查这个功能时运行，Laravel 会存储它的返回值。之后的检查会读取已存储的值，而不再运行该函数，因此每位用户只会进行一次 [Lottery](/go/docs/lottery) 抽取，并保留其结果。

<a name="listing-your-features"></a>
### 列出你的功能

Laravel 需要知道应用定义的每一个功能，因此请把它们逐一列入 `Options.Features`。Laravel 会用这个列表来检查没有两个功能重名，把每个功能[共享](#sharing-features-with-pages)给你的页面，并在你[清除](#purging-features)已移除的功能时保留列表中功能的值。请把这个列表保存在 `features.All` 中，与你的功能放在一起，并在 `bootstrap/app.go` 中把它传给 `Options.Features`：

```go
// features/features.go
var All = []feature.Definition{NewAPI, PurchaseButton, BillingV2}
```

```go
// bootstrap/app.go
return laravel.Options{
	// ...
	Features: features.All,
}
```

检查一个不在列表中的功能会 panic，并给出提示你添加它的信息。[包](/go/docs/packages#feature-flags)在注册时会用 `app.Features` 添加它自己的功能，因此你不需要自己列出包的功能。

<a name="stored-names"></a>
### 存储名称

Laravel 以你传给 `feature.Define` 的名称来存储每个值，而不是以 Go 变量的名称。重命名功能会让已经存储在旧名称之下的所有值变成孤立数据，因此在重命名变量时请保留存储名称：

```go
var NewServersAPI = feature.Define(
	"new_api",
	func(ctx context.Context, user *models.User) (bool, error) {
		return user.IsStaff, nil
	},
)
```

名称可以是任意文本，因此你也可以给功能取一个在页面或管理界面中读起来更顺的名称，比如 `purchase-button`。

<a name="services-and-config"></a>
### 查询、服务与配置

功能的函数会接收到本次检查的上下文，因此它可以在作出决定之前查询数据库或调用其他服务。例如，下面这个功能会为至少发布过十篇文章的作者启用新编辑器：

```go
// features/features.go
package features

import (
	"context"

	"go.laravel.com/feature"
	"go.laravel.com/model"

	"app/models"
)

var NewEditor = feature.Define("new_editor", func(ctx context.Context, user *models.User) (bool, error) {
	published, err := model.Query[models.Post]().
		Where("user_id", "=", user.ID).
		WhereNotNull("published_at").
		Count(ctx)
	if err != nil {
		return false, err
	}

	return published >= 10, nil
})
```

如果该函数返回错误，这次检查会以该错误失败，不会存储任何内容，下一次检查会再次运行该函数。

该上下文还携带着应用，因此函数可以用 `services.From(ctx)` 访问应用的[服务](/go/docs/services)，用 `config.From(ctx)` 访问它的配置。该函数只在某个作用域首次被检查时运行，因此之后更改配置不会改变已经存储的值。

<a name="rich-values"></a>
## 富值

并非每个功能都只有开和关两种状态。对于有多个变体的实验（例如为"立即购买"按钮测试三种颜色），请从函数中返回该变体，其类型可以是 `encoding/json` 能够编码的任意类型。该类型的零值（`""` 或 nil 指针）表示该功能未激活：

```go
// features/features.go
type ButtonColor string

const (
	BlueSapphire ButtonColor = "blue-sapphire"
	SeafoamGreen ButtonColor = "seafoam-green"
	TartOrange   ButtonColor = "tart-orange"
)

var PurchaseButton = feature.Define(
	"purchase-button",
	func(ctx context.Context, user *models.User) (ButtonColor, error) {
		colors := []ButtonColor{BlueSapphire, SeafoamGreen, TartOrange}

		return colors[user.ID%3], nil
	},
)
```

Laravel 以 JSON 形式存储富值（如 `"seafoam-green"`）。如果已存储的值无法再解码为该功能的类型（例如你把类型从字符串改成了结构体），Laravel 会再次运行该函数并存储新的结果。

<a name="checking-features"></a>
## 检查功能

每次检查都要指定一个功能和一个作用域，作用域就是该功能为之作出决定的用户、团队或其他值。要检查一个功能，请把作用域传给 `feature.For`，然后用请求或其他上下文调用 `Active` 或 `Value`。

<a name="users"></a>
### 用户

功能通过调用作用域的 `FeatureScope` 方法来检查它，该方法返回 Laravel 存储该作用域的值时所用的键。请在 `models/user.go` 中为你的 `User` 模型添加一个用 `feature.KeyOf` 构建的 `FeatureScope` 方法：

```go
// models/user.go
func (u *User) FeatureScope() string {
	return feature.KeyOf("User", u.ID)
}
```

在处理器中，把 `r.User` 返回的已登录用户传给 `feature.For`，然后调用 `Active`：

```go
package servers

import (
	"go.laravel.com/feature"
	"go.laravel.com/web"

	"app/features"
	"app/handlers/servers/v1"
	"app/handlers/servers/v2"
	"app/models"
)

func Index(r *web.Request) *web.Response {
	user := r.User[models.User]()
	active, err := feature.For(user).Active(r, features.NewAPI)
	if err != nil {
		return web.Fail(err)
	}
	if active {
		return v2.Index(r)
	}

	return v1.Index(r)
}
```

使用 `Value` 可以获取函数返回的带类型的值，无论它是 `bool` 还是[富值](#rich-values)：

```go
color, err := feature.For(user).Value(r, features.PurchaseButton)
if err != nil {
	return web.Fail(err)
}

if color == "" {
	// 不显示按钮...
} else {
	// 用这种颜色显示按钮...
}
```

Laravel 会把每个值保存在内存中，直到请求结束，因此为同一位用户多次检查同一个功能只会读取一次存储。下一个请求会重新从存储中读取。[命令](/go/docs/console)或[队列任务（job）](/go/docs/queues)用它们接收到的 `ctx` 检查功能，命令的每次运行和任务的每次尝试都会重新读取存储。

<a name="teams-and-other-scopes"></a>
### 团队与其他作用域

要把功能的作用域设为整个团队，比如一个团队的所有成员应当同时看到的新账单页面，请同样为你的 `Team` 模型添加一个 `FeatureScope` 方法：

```go
// models/team.go
func (t *Team) FeatureScope() string {
	return feature.KeyOf("Team", t.ID)
}
```

请向 `feature.KeyOf` 传入一个简短且永不改变的类别，比如 `"Team"`。更改该类别会让已经为你的团队存储的所有值变成孤立数据。

团队功能的函数接收一个 `*models.Team`。例如，下面这个功能会为拥有 50 个及以上席位的团队，以及百分之一的较小团队启用新账单页面：

```go
var BillingV2 = feature.Define("billing_v2", func(ctx context.Context, team *models.Team) (bool, error) {
	return team.Seats >= 50 || lottery.Odds(1, 100).Draw(ctx), nil
})
```

然后为你已加载的团队检查该功能：

```go
active, err := feature.For(team).Active(r, features.BillingV2)
if err != nil {
	return web.Fail(err)
}
if active {
	return web.Redirect("/billing/v2")
}
```

每个功能的类型都与它的作用域绑定，因此为用户检查团队功能的代码无法通过编译。

<a name="guests"></a>
### 访客

没有人登录时，`r.User` 返回一个 nil 用户，因此上面的处理器在访客可见的页面上同样可以工作。对于 nil 用户，功能处于未激活状态，Laravel 不会运行该功能的函数。要同时为访客决定某个功能，请在定义该功能的地方调用 `ForGuests`。这样 Laravel 会对访客以 nil 用户运行该函数，并且所有访客共享同一个存储值：

```go
var HolidayBanner = feature.Define(
	"holiday_banner",
	func(ctx context.Context, user *models.User) (bool, error) {
		return user == nil || !user.IsStaff, nil
	},
).ForGuests()
```

<a name="application-wide-features"></a>
### 应用级功能

当某个功能对所有人只有一个值时，比如一个通告计划内维护的横幅，请用一个接收 `feature.Global`（代替作用域）的函数来定义它：

```go
var MaintenanceBanner = feature.Define(
	"maintenance_banner",
	func(ctx context.Context, _ feature.Global) (bool, error) {
		return false, nil
	},
)
```

请使用 `feature` 包的顶层函数来检查和更新应用级功能，这些函数不接收作用域：

```go
active, err := feature.Active(r, features.MaintenanceBanner)
if err != nil {
	return web.Fail(err)
}

if active {
	// 显示横幅...
}
```

<a name="middleware"></a>
### 中间件

要把某个路由限制为只有拥有某功能的用户才能访问，请在路由文件中挂接 `middleware.RequireFeature`。对于以用户为作用域的功能，它会自动从请求中读取已登录用户；对于 `feature.Global` 功能，它会检查全局作用域。当功能未激活时，Laravel 会以 `400 Bad Request` 响应：

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/middleware"
	"go.laravel.com/routing"

	"app/features"
	"app/handlers/servers"
)

func API(route *routing.Router, cfg *config.Config) {
	route.Middleware(middleware.RequireFeature(features.NewAPI)).
		Get("/servers", servers.Index)
}
```

要同时要求多个功能，请为每个功能各挂接一个 `RequireFeature`。要在功能未激活时返回不同的响应（比如重定向到升级页面），请向 `Otherwise` 传入一个处理器，它会代替路由的处理器运行：

```go
route.Middleware(
	middleware.RequireFeature(features.NewAPI).Otherwise(func(r *web.Request) *web.Response {
		return web.Redirect("/upgrade")
	}),
).Get("/servers", servers.Index)
```

对于团队这样的自定义作用域，请链式调用 `For`，并传入一个从请求中解析出该作用域的函数：

```go
route.Middleware(
	middleware.RequireFeature(features.BillingV2).For(func(r *web.Request) (*models.Team, error) {
		team, err := model.FromRoute[models.Team](r, "team")

		return &team, err
	}),
).Get("/teams/{team}/billing", billing.Show)
```

<a name="sharing-features-with-pages"></a>
### 与页面共享功能

你的页面常常需要功能值来显示或隐藏部分 UI，比如某个链接或某个按钮的颜色。`All` 会返回该作用域类型对应的每个功能的值，并以存储名称为键。未激活的功能为 `false`，富值则是变体本身（例如 `"seafoam-green"`），因此这个 map 会编码为你的页面可以读取的 JSON：

```json
{ "new_api": true, "purchase-button": "seafoam-green", "holiday_banner": false }
```

如果你的应用使用 [Inertia](/go/docs/inertia)，请把这个 map 添加到 `bootstrap/app.go` 中 `share` 函数返回的 props 里，这样每个页面都会收到它：

```go
// bootstrap/app.go
func share(r *web.Request) (inertia.Props, error) {
	user := models.CurrentUser(r)

	flags, err := feature.For(user).All(r)
	if err != nil {
		return nil, err
	}

	return inertia.Props{
		"name":      config.From(r).App.Name,
		"auth.user": user,
		"features":  flags,
	}, nil
}
```

`feature.For(user).All` 返回的 map 不包含应用级功能。如果你的页面也需要它们，请加上 `feature.All(r)` 返回的 map。

如果你的页面是[视图](/go/docs/views)，每个视图都有一个内置的 `feature` 函数，它按存储名称为已登录用户检查功能，对于应用级功能则进行全局检查。未激活的功能返回其类型的零值（`false` 或 `""`），富值返回该值本身，而不存在任何功能与之对应的名称会导致渲染失败：

```html
{{if feature "new_api"}}
	<a href="/api/docs">Try the new API</a>
{{end}}

{{if eq (feature "purchase-button") "tart-orange"}}
	<button class="bg-orange-500">Buy now</button>
{{end}}
```

对于以其他模型（如团队）为作用域的功能，或在没有已登录用户的邮件视图中，请把作用域作为第二个参数传入：

```html
{{if feature "billing_v2" .Team}}
	<a href="/billing">Manage billing</a>
{{end}}
```

> [!WARNING]
> 隐藏链接或按钮并不能保护它背后的路由。务必同时在路由的处理器中检查该功能，或用 [`RequireFeature`](#middleware) 保护该路由。

<a name="eager-loading"></a>
### 预加载

当你渲染一个作用域列表（比如一张团队表格）并为其中每一项检查某个功能时，Laravel 会为每个团队查询一次存储。要用一次查询读取所有团队的值，请在循环之前用这些团队调用 `feature.Load`：

```go
if err := feature.Load(r, features.BillingV2, teams...); err != nil {
	return web.Fail(err)
}

for _, team := range teams {
	billing, err := feature.For(team).Active(r, features.BillingV2)
	if err != nil {
		return web.Fail(err)
	}

	// ...
}
```

<a name="before-hooks"></a>
## Before 钩子

有时你需要暂时覆盖某个功能，同时又不丢失它已存储的值。例如，你可能在新结账流程推出到一半时发现了一个 bug，想在修复期间对内部员工以外的所有人隐藏该结账流程。before 钩子会在每次检查时、在 Laravel 读取存储值之前运行，因此它可以决定这次检查的结果，而不改变已存储的内容。用 `Before` 为功能添加一个钩子。在这个示例中，当你的 `.env` 文件中 `CHECKOUT_PAUSED` 为 `true` 时，只有内部员工能看到新结账流程：

```go
// features/features.go
var NewCheckout = feature.Define(
	"new_checkout",
	func(ctx context.Context, user *models.User) (bool, error) {
		return lottery.Odds(1, 10).Draw(ctx), nil
	},
).Before(func(ctx context.Context, user *models.User) (bool, bool) {
	if os.Getenv("CHECKOUT_PAUSED") != "true" {
		return false, false
	}

	return user.IsStaff, true
})
```

该钩子返回一个值，以及该值是否决定这次检查。当它报告 `true` 时，检查会返回钩子的值，而存储中保留原有的值。当它报告 `false` 时，由已存储的值决定，因此一旦你取消设置 `CHECKOUT_PAUSED`，每位用户都会恢复为各自已存储的值。Laravel 会在应用启动时把 `.env` 读入进程的环境，因此 `os.Getenv` 能看到其中的变量。

<a name="updating-values"></a>
## 更新值

你可以在处理器、命令或任务中自行更新某个作用域的存储值（例如让某位顾客提前使用新 API）：

```go
flags := feature.For(user)

err := flags.Activate(r, features.NewAPI)
err = flags.ActivateWith(r, features.PurchaseButton, features.TartOrange)
err = flags.Deactivate(r, features.NewAPI)
err = flags.Forget(r, features.PurchaseButton)
```

对返回 `bool` 的功能使用 `Activate`，对带有富值的功能使用 `ActivateWith`。`Forget` 会删除已存储的值，因此下一次检查会再次运行该函数。对于应用级功能，请调用 `feature` 包中的同名函数，比如 `feature.Deactivate(r, features.MaintenanceBanner)`。

<a name="every-scope-at-once"></a>
### 一次更新所有作用域

当某个功能已经可以面向所有人，或者某个实验已经决出胜者时，请调用 `feature.ForEveryone` 一次性更新该功能的所有存储值：

```go
err := feature.ForEveryone().Activate(r, features.NewAPI)

err = feature.ForEveryone().ActivateWith(r, features.PurchaseButton, features.SeafoamGreen)
```

`Activate`、`ActivateWith` 和 `Deactivate` 只会更改已经存储的值。尚未被检查过的用户在首次检查时仍会得到函数的结果，因此在完成一次推出时也请更新该函数。`Forget` 会删除该功能的所有存储值，因此每个作用域在下一次检查时都会再次运行该函数。

<a name="purging-features"></a>
### 清除功能

`feature:purge` 命令会删除你指定的功能的存储值。清除一个代码中仍有定义的功能，会让每个作用域在下一次检查时再次运行它的函数；清除一个你已移除的功能，则会清理它遗留下来的值：

```shell
laravel feature:purge new_api purchase-button
```

不带任何名称运行 `feature:purge` 会清除所有已存储的功能，因此每个功能都会被重新决定。要保留某些功能，请为每个要保留的功能各传入一次 `--except`。你也可以传入 `--except-defined`（例如在部署期间），只清除那些已不在 `Options.Features` 中的功能：

```shell
laravel feature:purge --except-defined
```

<a name="features-by-name"></a>
## 按名称使用功能

管理后台或 API 接收到的功能名称是文本，而不是你的 Go 变量。调用 `feature.Find` 可以按存储名称查找功能。它以 `feature.Definition` 的形式返回该功能，并在你的应用没有定义该名称的功能时报告 `false`。`ValueOf` 和 `Set` 接收一个 `Definition`，并处理无类型的值，比如来自请求的 JSON。

例如，下面这个处理器在 `PUT /admin/users/{user}/features` 上为某位用户设置功能。请按照[授权](/go/docs/authorization)指南的说明保护该路由，使其只有管理员才能访问：

```go
package admin

import (
	"net/http"

	"go.laravel.com/feature"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func UpdateFeature(r *web.Request) *web.Response {
	type featureInput struct {
		Name  string `json:"name"`
		Value any    `json:"value"`
	}
	input, err := r.Bind[featureInput]()
	if err != nil {
		return web.Fail(err)
	}

	flag, ok := feature.Find(r, input.Name)
	if !ok {
		return web.Abort(http.StatusNotFound)
	}

	user, err := model.FromRoute[models.User](r, "user")
	if err != nil {
		return web.Fail(err)
	}

	if err := feature.For(&user).Set(r, flag, input.Value); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

该值必须是该功能的类型编码之后的结果（比如 `features.SeafoamGreen` 对应 `"seafoam-green"`），而 `false` 或 `null` 会停用该功能。当该值与功能的类型不匹配时，Laravel 会以 `422` 响应并指出是哪个功能，且不存储任何内容。要列出应用定义的所有功能，请调用 `feature.Defined(r)`。

<a name="feature-stores-of-your-own"></a>
## 自定义功能存储

要把功能值保存在其他后端，比如 Redis 或外部的功能开关服务，请实现 `feature.Store` 接口。每个值都是某个功能针对一个作用域的 JSON，以功能名称和作用域的键作为键，因此你的存储只需保存这些字节并原样返回它们：

```go
type Store interface {
	Get(ctx context.Context, features, scopes []string) (map[feature.Pair][]byte, error)
	Add(ctx context.Context, feature, scope string, value []byte) ([]byte, error)
	Set(ctx context.Context, feature, scope string, value []byte) error
	UpdateAll(ctx context.Context, feature string, value []byte) error
	Forget(ctx context.Context, feature, scope string) error
	Purge(ctx context.Context, features ...string) error
	Names(ctx context.Context) ([]string, error)
}
```

每个方法的文档注释都说明了该方法必须做什么。`Add` 必须在一个原子步骤中完成检查和存储，比如一次忽略唯一键冲突的插入，这样并发的首次检查才会对同一个值达成一致。

在 `bootstrap/app.go` 的 `Register` 选项中按名称注册该存储。在这个示例中，`stores` 是你自己的一个包，其中包含 Redis 存储：

```go
return laravel.Options{
	// ...

	Features: features.All,
	Register: func(app *laravel.Registrar) error {
		app.FeatureStore("redis", stores.NewRedisFeatureStore(
			app.Env().String("REDIS_ADDR", "127.0.0.1:6379"),
		))

		return nil
	},
}
```

然后在 `.env` 中用 `FEATURE_STORE=redis` 选择该存储。由于存储是由 `FEATURE_STORE` 选定的，你的测试仍会使用测试环境为你选好的 `memory` 存储。包也以同样的方式，在其 `Register` 方法内用 `app.FeatureStore` 注册存储。要了解更多，请查阅包指南中关于[包可以添加的内容](/go/docs/packages#what-a-package-can-add)的章节。

<a name="testing"></a>
## 测试

测试使用 `memory` 存储，并且每个测试都构建自己的应用，因此每个测试都从空存储开始，不需要 features 表。

要在测试的剩余部分为所有作用域固定某个功能的值，请用客户端的上下文调用 `feature.Fake`：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/feature"

	"app/features"
	"app/tests"
)

func TestTheNewAPIListsServers(t *testing.T) {
	client := tests.New(t)
	feature.Fake(client.Context(), features.NewAPI, true)
	feature.Fake(client.Context(), features.PurchaseButton, features.TartOrange)

	client.Get("/api/servers").AssertOK()
}
```

要在测试中途更改某个值，请再次调用 `feature.Fake`。要为每个作用域返回不同的值，请调用 `feature.FakeUsing`，并传入一个接收该功能的作用域（如 `*models.User`）并返回该作用域的值的函数：

```go
feature.FakeUsing(client.Context(), features.NewAPI, func(user *models.User) bool {
	return user.ID == 1
})
```

对于会进行 [Lottery](/go/docs/lottery#testing) 抽取的功能，你也可以用 `laraveltest.Lottery(lottery.AlwaysWin)` 或 `laraveltest.Lottery(lottery.AlwaysLose)` 构建客户端。在某个特定功能至关重要的 HTTP 测试中，请优先使用 `feature.Fake` 而不是 `lottery.Fix`，因为 Session 中间件可能在你的处理器运行之前就用掉固定的抽取结果。
