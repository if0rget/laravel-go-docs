# Inertia

- [简介](#introduction)
- [Inertia 中间件](#the-inertia-middleware)
- [根视图](#the-root-view)
    - [使用其他根视图](#using-another-root-view)
- [渲染页面](#rendering-pages)
    - [Props](#props)
    - [延迟 prop](#deferred-props)
    - [可见时加载](#load-when-visible)
    - [惰性 prop 与其他 prop](#lazy-deferred-and-other-props)
- [共享数据](#shared-data)
- [链接与预获取](#links-and-prefetching)
    - [预获取](#prefetching)
- [表单](#forms)
    - [验证错误](#validation-errors)
    - [闪存数据](#flash-data)
    - [重定向](#redirects)
- [轮询](#polling)
- [实时 prop](#live-props)
    - [配置客户端](#set-up-the-client)
    - [只监听一个频道](#listen-on-one-channel)
    - [对刷新进行节流](#throttle-refreshes)
    - [广播新值](#broadcast-new-values)
- [错误页面](#error-pages)
    - [把错误渲染为页面](#rendering-an-error-as-a-page)
    - [过期页面](#expired-pages)
- [历史记录加密](#history-encryption)
- [资源版本控制](#asset-versioning)
- [服务端渲染](#server-side-rendering)
- [测试页面](#testing-pages)
    - [限定断言的作用域](#scoping-assertions)
    - [测试局部重载](#testing-partial-reloads)

<a name="introduction"></a>
## 简介

构建单页应用通常意味着要维护两个独立的应用：服务端的 JSON API，以及负责路由和数据获取的前端客户端。[Inertia](https://inertiajs.com) 让你可以省掉这层 API。你像编写服务端渲染的[视图](/go/docs/views)那样定义路由和处理器，每个处理器渲染一个 React、Vue 或 Svelte 页面组件，并把它需要的 props 传给它。

例如，`handlers/posts/posts.go` 中的处理器加载一篇文章，并把它传给 `Posts/Show` 组件：

```go
package posts

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post})
}
```

位于 `resources/js/pages/Posts/Show.tsx` 的 React 组件直接以 prop 的形式接收 `post`：

```tsx
type Post = {
    id: number;
    title: string;
    body: string;
};

export default function Show({ post }: { post: Post }) {
    return (
        <article>
            <h1>{post.title}</h1>
            <p>{post.body}</p>
        </article>
    );
}
```

Inertia 支持内置于 Laravel 的 `inertia` 包中。[新应用](/go/docs/installation)已经配置好 React、TypeScript、Tailwind 和 [Vite](/go/docs/vite)，并替你添加了 Inertia 中间件，所以你可以立即开始[渲染页面](#rendering-pages)。

> [!NOTE]
> 本指南介绍 Inertia 如何与 Laravel 集成，以及它最常用的功能。关于持久化布局、手动访问、滚动管理以及 Vue 或 Svelte 适配器等客户端功能的完整细节，请查阅 [Inertia 文档](https://inertiajs.com/docs/v3)。

<a name="the-inertia-middleware"></a>
## Inertia 中间件

你通过 `inertia.Middleware` 的字段来配置 Inertia。新应用会在 `bootstrap/app.go` 中把它追加到 `web` [中间件组](/go/docs/middleware)，位于[认证](/go/docs/authentication)中间件之后。每个字段都是可选的，所以只需设置你用得到的。默认情况下，新应用会把应用名称和 Session 中的 `status` 值共享给每个页面，并使用 `Error` 页面组件渲染错误：

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
	"app/resources"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...
		Views: resources.Views,
		Middleware: func(m *laravel.Middleware, cfg *config.Config) {
			m.Web.Append(auth.Session[models.User]{})
			m.Web.Append(inertia.Middleware{
				Share:     share,
				ErrorPage: "Error",
			})
		},
	}
}

func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":   config.From(r).App.Name,
		"status": r.Session().Get("status"),
	}, nil
}
```

`inertia.Middleware` 的其他字段用于自定义[根视图](#using-another-root-view)和[资源版本](#asset-versioning)，以及为每个页面开启[历史记录加密](#history-encryption)。`AllErrors` 会发送某个字段的[每一条验证消息](#validation-errors)，而不只是第一条。如果你的 `createInertiaApp` 调用把页面挂载到了 `app` 以外的元素上，请把 `RootID` 设置为相同的 `id`。

Inertia 只在运行了 `inertia.Middleware` 的路由上生效。在 `web` 组之外的路由（例如 `routes/api.go` 中的路由）上调用 `inertia.Render` 会返回服务器错误。

<a name="the-root-view"></a>
## 根视图

用户首次访问你的应用时，会收到一份完整的 HTML 文档，称为根视图，它负责引导你的前端并挂载页面。后续的访问只获取下一个页面的 JSON 数据。默认情况下，根视图是 `resources/views/app.html`：

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        {{viteReactRefresh}}
        {{vite "resources/js/app.tsx" (print "resources/js/pages/" .Component ".tsx")}}
        {{.Head}}
    </head>
    <body>
        {{.Body}}
    </body>
</html>
```

根视图的数据是一个 `inertia.Root`，它包含以下字段：

| 在根视图中 | 渲染的内容 |
| --- | --- |
| `{{.Body}}` | Inertia 挂载页面的根元素。 |
| `{{.Head}}` | 页面的 [Head 元数据](/go/docs/head#in-inertia-pages)，后面跟着[服务端渲染](#server-side-rendering)返回的其他 head 标签。 |
| `{{.Component}}` | 页面组件的名称（例如 `Users/Show`）。 |
| `{{.Props}}`、`{{.URL}}`、`{{.Version}}` | 页面的 props、URL 和[资源版本](#asset-versioning)。 |
| `{{.Data}}` | 你的处理器通过 `inertia.ViewData` 传入的数据，如下所示。 |

根视图是一个标准的[视图](/go/docs/views)，所以它可以调用任何 [Laravel 辅助函数](/go/docs/templates#laravels-helpers)（比如 `vite`），也可以使用布局。有时根视图需要一个页面组件用不到的值，比如为深色主题在 `<html>` 元素上加一个 class。要在单次响应中只把数据传给根视图，而不作为 Inertia prop 发送，请在渲染之前调用 `inertia.ViewData`：

```go
func Dashboard(r *web.Request) *web.Response {
	inertia.ViewData(r, "theme", "dark")

	return inertia.Render("Dashboard")
}
```

根视图从 `.Data` 读取这个值，例如 `<html lang="en" class="{{.Data.theme}}">`。Inertia 访问收到的是不含根视图的 JSON 页面，所以只有完整的页面加载才会用到 `.Data`。

在[调试模式](/go/docs/errors#debug-mode)之外，Laravel 只在启动时读取一次你的 Vite 构建产物，所以重新构建前端资源后请重启应用。

<a name="using-another-root-view"></a>
### 使用其他根视图

要把另一个模板渲染为根视图，请把 `inertia.Middleware` 的 `RootView` 字段设置为该视图的名称：

```go
m.Web.Append(inertia.Middleware{
	RootView:  "layouts.inertia",
	Share:     share,
	ErrorPage: "Error",
})
```

<a name="rendering-pages"></a>
## 渲染页面

要在处理器中渲染 Inertia 页面，请返回 `inertia.Render`，并传入页面组件的名称及其 props：

```go
package users

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r, "user")
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Users/Show", inertia.Props{"user": user})
}
```

页面组件位于 `resources/js/pages`，所以 `Users/Show` 渲染的是 `resources/js/pages/Users/Show.tsx`。

如果页面除了[共享数据](#shared-data)之外不需要其他 props，可以省略 props 参数：

```go
return inertia.Render("Dashboard")
```

如果你希望在编译期对页面的 props 做类型检查，可以定义一个带 `json` 标签和 `Component() string` 方法的结构体（以满足 `inertia.Page` 接口），然后返回 `inertia.RenderPage`。结构体字段可以是普通值，也可以是 `*inertia.Prop` 包装器，例如 [`inertia.Defer`](#deferred-props)、[`inertia.Lazy`](#lazy-deferred-and-other-props) 或 [`inertia.Optional`](#load-when-visible)：

```go
type ShowUserPage struct {
	User     models.User   `json:"user"`
	CanEdit  bool          `json:"canEdit"`
	Posts    *inertia.Prop `json:"posts"`
	Activity *inertia.Prop `json:"activity"`
}

func (ShowUserPage) Component() string { return "Users/Show" }

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r, "user")
	if err != nil {
		return web.Fail(err)
	}

	posts := model.Query[models.Post]().
		WhereEq("user_id", user.ID).
		Latest("created_at")

	activity := model.Query[models.Activity]().
		WhereEq("user_id", user.ID).
		Latest("created_at")

	return inertia.RenderPage(ShowUserPage{
		User:     user,
		CanEdit:  true,
		Posts:    inertia.Defer(posts.Get),
		Activity: inertia.Lazy(activity.Get),
	})
}
```

如果页面完全不需要处理器逻辑，可以在 `routes/web.go` 中用 [`route.Inertia`](/go/docs/routing#view-and-inertia-routes) 直接注册它，传入 URI 和组件名称：

```go
route.Inertia("/about", "About")
```

<a name="props"></a>
### Props

`inertia.Props` 是一个从 prop 名称到其值的 map，值可以是任何能编码为 JSON 的东西，包括模型。要设置嵌套的 prop，请用点号书写它的键，这样 `"auth.permissions"` 就会成为 `auth` 里的 `permissions`：

```go
return inertia.Render("Users/Show", inertia.Props{
	"user":             user,
	"canEdit":          true,
	"auth.permissions": []string{"users.edit"},
})
```

键会保留你书写时的大小写，它们就是组件读取时使用的名称，所以请按前端期望的方式给 prop 命名，通常是 camelCase。

要只在某些情况下包含某个 prop，请在渲染之前用 `if` 把它加入 map：

```go
props := inertia.Props{"user": user}
if user.EmailVerifiedAt == nil {
	props["verificationNotice"] = "Please verify your email address."
}

return inertia.Render("Users/Show", props)
```

没有加入的 prop 会被完全省略，而不是以 `null` 发送；这与 nil 指针不同，页面收到的 nil 指针是 `null`。

每个 prop 都会发送到浏览器，任何查看页面的人都能看到。只发送页面需要的数据，并用 `json:"-"` 把结构体的私密字段排除在 JSON 之外，新应用中的 `User` 模型就是这样处理密码和 remember token 的。

JavaScript 只能精确表示不超过 `9007199254740991` 的整数，所以浏览器会对更大的整数（比如来自其他系统的 64 位 ID）进行舍入，用它拼出的链接会指向错误的记录。如果你的 props 中包含这样的整数，请在 `inertia.Middleware` 上设置 `PreserveBigIntegers: true`，或者在单个页面的处理器中调用 `inertia.PreserveBigIntegers(r)`。如果已全局启用 `PreserveBigIntegers`，可以调用 `inertia.PreserveBigIntegers(r, false)` 为特定页面关闭它。之后 Inertia 的客户端会以 [`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) 的形式接收这些整数，所以请在组件中把该 prop 的类型声明为 `bigint`。

<a name="deferred-props"></a>
### 延迟 prop

当页面包含开销较大、又不应拖慢首次渲染的数据时（例如用户的文章或仪表盘的统计数据），请用 `inertia.Defer` 包装它。Inertia 会在首次响应中省略这个 prop，并在页面挂载后立即通过后台请求自动获取它：

```go
package users

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r, "user")
	if err != nil {
		return web.Fail(err)
	}

	posts := model.Query[models.Post]().WhereEq("user_id", user.ID).Latest("created_at")

	return inertia.Render("Users/Show", inertia.Props{
		"user":  user,
		"posts": inertia.Defer(posts.Get),
	})
}
```

prop 函数接收一个 `context.Context`，返回一个值和一个 error，所以你可以原样传入查询的 `Get` 方法。对于其他工作，请传入函数字面量：`inertia.Defer(func(ctx context.Context) (int, error) { ... })`。Laravel 会在你的处理器返回之后、页面渲染时运行 prop 函数，并把请求的上下文传给它们。

在前端，用 Inertia 的 `<Deferred>` 组件包裹延迟加载的内容，并传入一个 `fallback` 元素，在 prop 加载期间显示：

```tsx
import { Deferred } from '@inertiajs/react';

type User = { id: number; name: string };
type Post = { id: number; title: string };

export default function Show({ user, posts }: { user: User; posts?: Post[] }) {
    return (
        <div>
            <h1>{user.name}</h1>

            <Deferred data="posts" fallback={<div>Loading posts...</div>}>
                <ul>
                    {posts?.map((post) => (
                        <li key={post.id}>{post.title}</li>
                    ))}
                </ul>
            </Deferred>
        </div>
    );
}
```

默认情况下，页面上的所有延迟 prop 会在同一个后续请求中一起获取。要把较慢的 prop 放到单独的并行请求中获取，请把分组名称作为第二个参数传给 `inertia.Defer`。如果 prop 函数返回了错误，页面会失败，就像你的处理器把该错误传给了 `web.Fail` 一样。你可以链式调用 `.Rescue()`，这样失败的 prop 会被上报并略过，而同一请求中的其他 prop 仍会正常加载：

```go
"posts": inertia.Defer(posts.Get, "posts").Rescue(),
```

<a name="load-when-visible"></a>
### 可见时加载

有时页面靠下的某个区块（比如评论或相关条目）只有在用户真正滚动到那里时才需要加载。请把服务端的 `inertia.Optional` 与前端 Inertia 的 `<WhenVisible>` 组件搭配使用：

```go
func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	comments := model.Query[models.Comment]().WhereEq("post_id", post.ID)

	return inertia.Render("Posts/Show", inertia.Props{
		"post":     post,
		"comments": inertia.Optional(comments.Get),
	})
}
```

在前端，`<WhenVisible>` 使用 `IntersectionObserver` 监视该元素，并在它进入视口时通过一次局部重载请求 `comments` prop：

```tsx
import { WhenVisible } from '@inertiajs/react';

export default function Show({ post, comments }: { post: Post; comments?: Comment[] }) {
    return (
        <article>
            <h1>{post.title}</h1>
            <p>{post.body}</p>

            <WhenVisible data="comments" fallback={<div>Loading comments...</div>}>
                <ul>
                    {comments?.map((comment) => (
                        <li key={comment.id}>{comment.body}</li>
                    ))}
                </ul>
            </WhenVisible>
        </article>
    );
}
```

你可以传入以像素为单位的 `buffer` prop(`buffer={500}`)，在用户完全滚动到该元素之前就开始加载数据。

<a name="lazy-deferred-and-other-props"></a>
### 惰性 prop 与其他 prop

除了延迟 prop,Inertia 还提供了多种 prop 类型，用于控制每个 prop 何时求值，以及客户端在局部重载（例如用户更改筛选条件时的 `router.reload({ only: ['posts'] })`）期间如何更新它：

| Prop | 行为 |
| --- | --- |
| `inertia.Lazy(fn)` | 只有当响应包含该 prop 时才求值。`inertia.Props` 中的普通函数也是惰性的。 |
| `inertia.Optional(fn)` | 只有当局部重载明确请求它时才发送。 |
| `inertia.Always(value)` | 包含在每个响应中，即使局部重载没有请求它。 |
| `inertia.Merge(value)` | 追加到客户端已有的 prop 值上（例如用于"加载更多"列表）。链式调用 `.Prepend()` 可把新条目放在最前面，`.MatchOn("id")` 可替换页面上已有的条目，`.AppendAt("data")` 可只合并[分页器](/go/docs/pagination)内部的列表。`inertia.DeepMerge(value)` 会在每一层深度上合并。 |
| `inertia.Once(value)` | 只解析一次并缓存在客户端。链式调用 `.For(24 * time.Hour)` 可让它在一段时长后过期，`.Until(t)` 可让它在某个 `time.Time` 过期，`.Fresh(condition)` 可在条件为真时强制刷新。 |
| `inertia.Scroll(fn)` | 为 Inertia 的 `<InfiniteScroll>` 组件包装一个[分页器](/go/docs/pagination#infinite-scroll)。 |

你可以通过方法调用把它们组合起来，所以 `inertia.Defer(fn).Merge()` 是一个会合并的延迟 prop。

<a name="shared-data"></a>
## 共享数据

有些数据属于每一个页面，比如显示在导航栏中的已登录用户。与其在每个处理器中都传一遍，不如从 `inertia.Middleware` 的 `Share` 函数返回它，这样每个页面都会在自己的 props 之外收到它。`Share` 除了 props 还返回一个 error，所以它可以查询数据库；它返回的错误会让请求失败，就像处理器返回的错误一样。页面自己的 prop 会替换同名的共享 prop。请保持共享数据精简，因为每个 Inertia 响应都会携带它。

要把已登录用户共享给每个页面，请在 [`bootstrap/app.go`](#the-inertia-middleware) 的 `share` 函数中用 [`models.CurrentUser`](/go/docs/authentication#retrieving-the-logged-in-user) 添加 `"auth.user"`。对于访客，页面收到的是 `null`：

```go
func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":      config.From(r).App.Name,
		"auth.user": models.CurrentUser(r),
	}, nil
}
```

`Share` 在每个请求中都先于你的处理器运行。如果某个共享 prop 计算开销较大，或者可能被你的处理器修改（比如存在 Session 中的购物车数量），请用 [`inertia.Lazy`](#lazy-deferred-and-other-props) 包装它，这样 Inertia 会在处理器返回之后、页面渲染时才对它求值：

```go
package bootstrap

import (
	"context"

	"go.laravel.com/config"
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
)

func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":      config.From(r).App.Name,
		"auth.user": models.CurrentUser(r),
		"cartCount": inertia.Lazy(func(context.Context) (int, error) {
			cart, _ := r.Session().Value[[]string]("cart")

			return len(cart), nil
		}),
	}, nil
}
```

由于 `Share` 在你的处理器运行之前就读取了已认证用户，所以在让用户登录或登出之后务必重定向，这样下一个页面才能收到更新后的用户。

有时某个 prop 只属于一组路由，比如 `/teams/{team}` 之下各路由的当前团队。与其在 `bootstrap/app.go` 里判断路由，不如在该路由组的中间件或处理器中调用 `inertia.Share`：

```go
func ShareTeam(r *web.Request, next web.Next) *web.Response {
	team, err := model.FromRoute[models.Team](r, "team")
	if err != nil {
		return web.Fail(err)
	}

	inertia.Share(r, "team", team)

	return next(r)
}
```

用 `inertia.Share` 共享的 props 遵循与 `Middleware.Share` 相同的规则：页面自己的 prop 会替换同名的共享 prop，而 `"auth.can"` 这样带点号的键会合并进共享对象。

<a name="links-and-prefetching"></a>
## 链接与预获取

要在页面之间导航而不触发浏览器的整页重载，请用 Inertia 的 `<Link>` 组件代替标准的 `<a>` 标签：

```tsx
import { Link } from '@inertiajs/react';

export default function Navigation() {
    return (
        <nav>
            <Link href="/dashboard">Dashboard</Link>
            <Link href="/posts">Posts</Link>
            <Link href="/logout" method="post" as="button">
                Log out
            </Link>
        </nav>
    );
}
```

当链接使用 `GET` 以外的方法（`POST` 或 `DELETE`）时，请传入 `as="button"`，这样 Inertia 会渲染一个 `<button>` 元素而不是锚点标签。

<a name="prefetching"></a>
### 预获取

要让导航感觉是瞬时完成的，请给任意 `<Link>` 加上 `prefetch` prop。默认情况下，当用户在链接上悬停超过 75 毫秒时，Inertia 会预获取目标页面的数据，并短暂缓存响应，这样点击链接时就能立即渲染：

```tsx
import { Link } from '@inertiajs/react';

<Link href="/dashboard" prefetch>
    Dashboard
</Link>
```

要在链接挂载时就立即预获取页面，而不是等到悬停，请传入 `prefetch="mount"`。你还可以用 `cacheFor` 自定义预获取的响应缓存多久：

```tsx
<Link href="/dashboard" prefetch="mount" cacheFor="1m">
    Dashboard
</Link>
```

由于用户可能只是悬停在链接上而并不点击，你可以在处理器中检查 [`r.IsPrefetch()`](/go/docs/requests#content-negotiation)，以跳过诸如增加页面浏览计数之类的副作用：

```go
if !r.IsPrefetch() {
	// 统计浏览量...
}
```

<a name="forms"></a>
## 表单

Inertia 的 `<Form>` 组件和 `useForm` hook 会向你的 Laravel 处理器提交标准的 HTTP 请求，而不触发浏览器的整页重载。你的处理器验证输入、保存数据并返回重定向，Inertia 则更新页面或显示验证错误。

对于大多数表单，Inertia 的 `<Form>` 组件用起来就像标准的 HTML `<form>`，同时通过 render prop 暴露 `errors`、`processing` 等状态：

```tsx
import { Form } from '@inertiajs/react';

export default function CreatePost() {
    return (
        <Form action="/posts" method="post">
            {({ errors, processing }) => (
                <>
                    <div>
                        <input type="text" name="title" placeholder="Title" />
                        {errors.title && <p>{errors.title}</p>}
                    </div>

                    <div>
                        <textarea name="body" placeholder="Write your post..." />
                        {errors.body && <p>{errors.body}</p>}
                    </div>

                    <button type="submit" disabled={processing}>
                        {processing ? "Publishing..." : "Publish"}
                    </button>
                </>
            )}
        </Form>
    );
}
```

当你需要以编程方式控制表单状态时（例如动态修改字段，或在提交后重置值），请改用 `useForm` hook：

```tsx
import { useForm } from '@inertiajs/react';

export default function CreatePost() {
    const { data, setData, post, processing, errors } = useForm({
        title: "",
        body: "",
    });

    function submit(event: React.FormEvent) {
        event.preventDefault();
        post("/posts");
    }

    return (
        <form onSubmit={submit}>
            <div>
                <input
                    type="text"
                    value={data.title}
                    onChange={(event) => setData("title", event.target.value)}
                />
                {errors.title && <p>{errors.title}</p>}
            </div>

            <div>
                <textarea
                    value={data.body}
                    onChange={(event) => setData("body", event.target.value)}
                />
                {errors.body && <p>{errors.body}</p>}
            </div>

            <button type="submit" disabled={processing}>
                Publish
            </button>
        </form>
    );
}
```

在服务端，你的处理器用 `r.Validate` 验证提交的数据，保存记录，并返回重定向：

```go
package posts

import (
	"go.laravel.com/auth"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StorePost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (StorePost) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Body, rule.Required),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{UserID: models.CurrentUser(r).ID, Title: form.Title, Body: form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", "post", post.ID)
}
```

如果验证失败，Laravel 会重定向回去并填充页面上的 `errors`，于是 `<Form>` 和 `useForm` 会立即显示每个字段的错误，同时保留用户的输入。

> [!NOTE]
> 要进一步了解文件上传、重置字段、dirty 状态以及其他客户端表单选项，请查阅 [Inertia 表单文档](https://inertiajs.com/docs/v3/the-basics/forms)。

<a name="validation-errors"></a>
### 验证错误

用 [`r.Validate`](/go/docs/validation) 验证表单提交，并把它返回的错误传给 `web.Fail`。验证失败时，Laravel 会重定向回去，并用每个字段的第一条消息填充页面的 `errors` prop(`{"title": "The title field is required."}`)，这样 Inertia 的表单辅助工具就能显示每个字段的错误。

如果你的表单要一次性展示某个字段的所有问题（比如新密码违反的每一条规则），请在 `inertia.Middleware` 上设置 `AllErrors: true`。此时每个字段持有的是它的消息列表，所以请在页面上把 `errors` 的类型声明为字符串列表。

如果你的处理器发现了验证规则没有捕获的错误（例如名称已被占用），请返回 [`web.Invalid`](/go/docs/validation#adding-errors-after-validation)，并传入字段及其消息。Laravel 会重定向回去并填充 `errors` prop：

```go
return web.Invalid("name", "This name is already in use.")
```

<a name="flash-data"></a>
### 闪存数据

保存表单之后，你常常想在下一个页面显示一条 toast 或确认横幅。请调用 `inertia.Flash`，它的工作方式类似 [Session 闪存数据](/go/docs/session#flash-data)，但会把值放在页面的 `flash` 字段而不是 props 中，因此当用户用浏览器的后退按钮导航时，这条消息不会再次出现：

```go
func Store(r *web.Request) *web.Response {
	// 创建用户...

	inertia.Flash(r, "toast", "User created!")

	return web.Back()
}
```

闪存的值可以是任何能编码为 JSON 的东西。要把数据闪存到你直接渲染的页面上，请在 `inertia.Render` 之前调用 `inertia.Flash`：

```go
inertia.Flash(r, "toast", "Welcome back!")

return inertia.Render("Users/Index", inertia.Props{"users": users})
```

在你的 React 布局中，从 `usePage().flash` 读取闪存的值。Inertia 默认把闪存值的类型定为 `unknown`，所以在渲染之前请先检查 `toast` 是否为字符串：

```tsx
import { usePage } from '@inertiajs/react';
import type { ReactNode } from 'react';

export default function Layout({ children }: { children: ReactNode }) {
    const { toast } = usePage().flash;

    return (
        <main>
            {typeof toast === 'string' && <div role="status">{toast}</div>}
            {children}
        </main>
    );
}
```

<a name="redirects"></a>
### 重定向

在 Inertia 处理器中像往常一样使用 [`web.Redirect`](/go/docs/responses#redirects) 进行重定向。在 `PUT`、`PATCH` 或 `DELETE` 请求之后，`inertia.Middleware` 会把 `302` 重定向转换为 `303`，这样浏览器会用 `GET` 请求跟随重定向。

由于 Inertia 访问无法跟随指向其他域名的重定向，当你要重定向到外部 URL（比如 Stripe 结账页面），或者想强制整页重载时，请返回 `inertia.Location`：

```go
func Billing(r *web.Request) *web.Response {
	return inertia.Location("https://billing.stripe.com/p/session/test_123")
}
```

<a name="polling"></a>
## 轮询

当页面需要按固定间隔保持最新、又不想搭建 WebSockets 时，请使用 Inertia 的 `usePoll` hook。传入以毫秒为单位的轮询间隔，Inertia 就会按这个节奏重载页面，并在组件卸载时停止轮询：

```tsx
import { usePoll } from '@inertiajs/react';

export default function Dashboard({ stats }: { stats: Stats }) {
    usePoll(5000);

    return <div>Active users: {stats.activeUsers}</div>;
}
```

要在每次轮询时只刷新特定的 props，请把局部重载选项作为第二个参数传入。你还可以解构出 `start` 和 `stop` 来手动控制轮询：

```tsx
import { usePoll } from '@inertiajs/react';

export default function Notifications({ notifications }: { notifications: Notification[] }) {
    const { start, stop } = usePoll(
        5000,
        { only: ["notifications"] },
        { autoStart: false },
    );

    return (
        <div>
            <button onClick={start}>Start polling</button>
            <button onClick={stop}>Stop polling</button>
        </div>
    );
}
```

<a name="live-props"></a>
## 实时 prop

有些页面展示的值会在用户浏览期间发生变化，比如订单状态或未读通知数量。每当页面收到匹配的[广播事件](/go/docs/broadcasting)时，实时 prop 就会刷新。默认情况下，Inertia 的客户端会为该 prop 触发一次局部重载，从你的处理器获取最新的值。

要让一个 prop 成为实时 prop，请把事件传给它的 `Live` 方法。该 prop 会监听事件的 `BroadcastOn` 返回的每一个频道：

```go
package orders

import (
	"context"
	"fmt"

	"go.laravel.com/broadcast"
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

type OrderUpdated struct {
	OrderID int64 `json:"order_id"`
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("order")
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Orders/Show", inertia.Props{
		"order": inertia.Lazy(func(ctx context.Context) (models.Order, error) {
			return model.Find[models.Order](ctx, id)
		}).Live(OrderUpdated{OrderID: id}),
	})
}
```

在你的应用中，`OrderUpdated` 会和其他事件一起放在 `events` 包里，本页后面的示例也是这样假定的。`Live` 只读取事件的频道和名称，并不会广播该事件。要让一个 prop 响应多个事件而刷新，请把每个事件都传给 `Live`。实时 prop 也可以是 `Defer`、`Optional`、`Once` 或 `Always`，而 `inertia.Live(value, event)` 可以让一个普通值变为实时的，不过合并类的 prop 不能是实时的。

<a name="set-up-the-client"></a>
### 配置客户端

实时 prop 需要 `3.11` 或更高版本的 Inertia 前端客户端，并且要给 `createInertiaApp` 的 `live` 选项传入一个传输层（transport）。如果你的应用使用的是更早的客户端，请先升级：

```shell
npm install @inertiajs/react@^3.11.0 @inertiajs/vite@^3.11.0
```

在 React 中使用 Reverb 时，请先[安装并配置 Echo](/go/docs/broadcasting#installing-echo)，然后在 `resources/js/app.tsx` 中传入 `echo()` 传输层：

```js
import { createInertiaApp } from '@inertiajs/react';
import { echo } from '@inertiajs/react/echo';
import { configureEcho } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});

createInertiaApp({
    live: echo(),
    // ...
});
```

Inertia 会随着用户在页面之间导航而订阅和取消订阅。私有频道和 presence 频道需要频道授权。要了解更多，请查阅广播指南中关于[授权订阅](/go/docs/broadcasting#authorizing-subscriptions)的章节。

要在本地测试实时 prop，请把[广播](/go/docs/broadcasting#configuration)配置为使用 Reverb，并在运行应用和队列 worker 的同时运行 `laravel reverb:start`。要进一步了解如何运行本地服务器，请查阅 [WebSockets 指南](/go/docs/websockets)。

<a name="listen-on-one-channel"></a>
### 只监听一个频道

默认情况下，实时 prop 会监听其事件广播到的每一个频道。如果 `OrderUpdated` 同时广播到 `orders.42` 和 `orders`，那么任何订单发生变化时该 prop 都会刷新。要只监听某一个特定频道，请把频道和事件传给 `LiveOn`。传入事件的零值就够了，因为 `LiveOn` 只读取事件的名称：

```go
"orders": inertia.Defer(model.Query[models.Order]().Latest("id").Get).
	LiveOn(broadcast.Private("orders"), events.OrderUpdated{}),
```

<a name="throttle-refreshes"></a>
### 对刷新进行节流

默认情况下，Inertia 的客户端每秒最多刷新每个实时 prop 一次。要为特定的 prop 更改这个间隔，请链式调用 `.Throttle(...)` 并传入一个时长。客户端会把该间隔内收到的事件合并为一次刷新：

```go
"orders": inertia.Defer(model.Query[models.Order]().Latest("id").Get).
	LiveOn(broadcast.Private("orders"), events.OrderUpdated{}).
	Throttle(5 * time.Second),
```

<a name="broadcast-new-values"></a>
### 广播新值

默认情况下，每个监听某事件的已打开标签页都会向你的服务器发回一次局部重载请求，如果一个仪表盘同时在成千上万个浏览器中打开，就可能造成流量尖峰。要改为直接在广播载荷中推送更新后的 prop 值，请给事件添加一个 `BroadcastProps` 方法，返回以 prop 名称为键的新值：

```go
type OrderUpdated struct {
	OrderID int64  `json:"order_id"`
	Status  string `json:"status"`
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

func (e OrderUpdated) BroadcastProps() any {
	return map[string]any{"order": map[string]any{"id": e.OrderID, "status": e.Status}}
}
```

Inertia 的客户端会直接在浏览器中更新这些 props，而不会发起额外的 HTTP 请求。如果某个正在监听的 prop 在事件中没有携带对应的值，它仍会像往常一样通过局部重载刷新。要进一步了解事件的载荷，请查阅广播指南中关于[自定义广播](/go/docs/broadcasting#custom-broadcasts)的章节。

Inertia 的客户端会在每个请求中发送页面的 socket ID，所以用 [`broadcast.ToOthers`](/go/docs/broadcasting#dispatch-options) 返回的上下文广播事件时，会跳过对触发该变更的标签页的刷新。

> [!WARNING]
> 频道上的每个订阅者收到的都是完全相同的广播载荷。只广播每个订阅者都有权查看的 prop 值，而让因用户而异的数据通过普通的局部重载来刷新。

<a name="error-pages"></a>
## 错误页面

当发生错误，或访客请求了不存在的 URL 时，你通常希望错误页面与应用的布局保持一致。在 `inertia.Middleware` 的 `ErrorPage` 字段中指定一个页面组件，就会用这个 Inertia 组件来渲染错误，新应用在 [`bootstrap/app.go`](#the-inertia-middleware) 中的 `ErrorPage: "Error"` 就是这样做的：

```go
m.Web.Append(inertia.Middleware{
	Share:     share,
	ErrorPage: "Error",
})
```

位于 `resources/js/pages/Error.tsx` 的 `Error` 组件会收到你的共享 props，以及一个 `error` prop，其中包含错误的 `status` 和要显示的 `message`（`{"status": 404, "message": "Not Found"}`）。message 是状态码对应的原因短语，但 `403` 除外，此时它是错误自身的消息（比如某个策略的拒绝信息）。期望 JSON 的请求仍然会收到 JSON，而[调试模式](/go/docs/errors#debug-mode)下的服务器错误仍然会显示调试页面。

在运行了 `inertia.Middleware` 的路由上，这个组件会取代你的 HTML [错误视图](/go/docs/errors#error-pages)。由于未匹配到的 URL 不会运行路由中间件，新应用会在 `routes/web.go` 末尾放一个[回退路由](/go/docs/routing#fallback-routes)，这样 `404` 页面也会通过你的 Inertia `Error` 组件渲染：

```go
route.Fallback(func(*web.Request) *web.Response {
	return web.Abort(http.StatusNotFound)
})
```

<a name="rendering-an-error-as-a-page"></a>
### 把错误渲染为页面

要用专门的 Inertia 页面渲染某种特定的错误类型，比如一个带有"更新账单信息"链接的银行卡被拒页面，请给该错误类型添加一个渲染该页面的 [`Respond` 方法](/go/docs/errors#errors-that-build-their-own-response)。Laravel 会发送 `Respond` 构建的响应，而不是渲染你的 `Error` 组件：

```go
type CardDeclined struct {
	Code string
}

func (e *CardDeclined) Error() string {
	return "Your card was declined."
}

func (e *CardDeclined) Respond(r *web.Request) *web.Response {
	return inertia.Render("Billing/CardDeclined", inertia.Props{"code": e.Code}).
		WithStatus(http.StatusPaymentRequired)
}
```

<a name="expired-pages"></a>
### 过期页面

未通过 [CSRF 保护](/go/docs/csrf#how-laravel-protects-your-application)的请求会收到 `419 Page Expired` 响应。使用 HTTPS 的现代浏览器能通过来源校验，但在纯 HTTP 或较旧的浏览器上，如果用户的 Session 在表单打开期间过期了，就会得到 `419`。由于 CSRF 保护先于 `inertia.Middleware` 运行，Laravel 会渲染内置的 `419` 页面，而 Inertia 的客户端会把它显示在覆盖于表单之上的模态框中。

为了获得更顺畅的体验，可以把用户重定向回他们的表单，并附上一条提示。编写一个类似下面 `finishError` 的函数，并把它设置为 `bootstrap/app.go` 中 `Errors` 选项的 [`Respond` 函数](/go/docs/errors#adjusting-every-error-response)（`Errors: web.Errors{Respond: finishError}`）：

```go
func finishError(r *web.Request, res *web.Response, err error) *web.Response {
	if res.Status == 419 && r.Header.Get("X-Inertia") != "" {
		return web.Back().
			WithStatus(http.StatusSeeOther).
			With("status", "The page expired. Please try again.")
	}

	return res
}
```

请同时保留对 `X-Inertia` 请求头的检查和 `303` 状态码：

- 检查 `X-Inertia` 可以把重定向限定在 Inertia 访问上，这样 JSON 客户端仍然会收到 `419` JSON 响应，跨站表单提交仍然会收到错误页面。
- 返回 `303` 会指示浏览器用 `GET` 请求跟随重定向。由于 `inertia.Middleware` 还没有运行，Laravel 尚未为 `PUT`、`PATCH` 或 `DELETE` 请求把 `302` 转换为 `303`，而 `302` 会重复原来的请求方法。

这个重定向使用 `With` 把提示存为 [Session 闪存数据](/go/docs/session#flash-data)。要显示这条提示，请在你的 `share` 函数中从 Session 读取 `status`。目标页面是以 `props.status` 的形式收到这条提示的，而不是在它的 `flash` 字段中：

```go
func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		// 应用名称和用户...
		"status": r.Session().Get("status"),
	}, nil
}
```

<a name="history-encryption"></a>
## 历史记录加密

Inertia 会把每个页面的 props 缓存在浏览器的历史状态中，这样后退按钮无需请求服务器就能立即恢复之前的页面。然而在用户登出之后，别人按下后退按钮仍然可能看到其 Session 期间的私密页面。要防止这种情况，请在 `bootstrap/app.go` 中的 `inertia.Middleware` 上设置 `EncryptHistory`：

```go
m.Web.Append(inertia.Middleware{
	Share:          share,
	ErrorPage:      "Error",
	EncryptHistory: true,
})
```

然后在[让用户登出](/go/docs/authentication#logging-out)的处理器中调用 `inertia.ClearHistory(r)`。Inertia 会丢弃它的加密密钥，这样浏览器的后退按钮就再也无法解密之前访问过的页面。

如果你只想加密特定的页面（比如账单页面），请保持 `EncryptHistory` 关闭，并在这些页面的处理器中调用 `inertia.EncryptHistory(r)`：

```go
inertia.EncryptHistory(r)

return inertia.Render("Billing/Invoices", inertia.Props{"invoices": invoices})
```

如果你在 `inertia.Middleware` 上全局启用了 `EncryptHistory`，可以通过传入 `false` 让个别页面不参与加密：

```go
inertia.EncryptHistory(r, false)

return inertia.Render("Pricing")
```

历史记录加密依赖浏览器的 Web Crypto API，它只在 HTTPS 和 `localhost` 上可用。

<a name="asset-versioning"></a>
## 资源版本控制

当你部署新的前端资源时，已经打开你应用的用户仍在运行旧的 JavaScript。Inertia 会在他们下一次访问时检测到版本不匹配，并执行一次整页重载，让他们用上新的资源。

默认情况下，Laravel 通过对你的 Vite 构建清单（manifest）求哈希来计算资源版本，所以大多数应用无需更改它。如果你想提供自己的资源版本（例如发布版本对应的 Git 提交），请从 `inertia.Middleware` 的 `Version` 函数返回它：

```go
m.Web.Append(inertia.Middleware{
	Share:     share,
	ErrorPage: "Error",
	Version:   func(r *web.Request) string { return os.Getenv("RELEASE") },
})
```

<a name="server-side-rendering"></a>
## 服务端渲染

没有服务端渲染时，访客首次加载页面会收到一个空的根容器，直到浏览器下载并执行完你的 JavaScript 包。服务端渲染（SSR）会在服务器上渲染出这份初始 HTML，这样浏览器和搜索引擎能立即收到完整的标记。

SSR 默认是禁用的。请在 `.env` 中启用它：

```ini
INERTIA_SSR=true
```

在本地开发期间，只要 `npm run dev` 在运行，Vite 就会按需渲染你的页面。在生产环境中，请用 `npm run build:ssr` 构建 SSR 包，并用 `node bootstrap/ssr/app.js` 让 SSR 服务器与你的应用一同运行。Laravel 会把每个页面发送到位于 `http://127.0.0.1:13714` 的 SSR 服务器。如果你的 SSR 服务器运行在别处，请把 `INERTIA_SSR_URL` 设置为它的地址。

如果 SSR 服务器不可达，或者某个页面渲染失败，Laravel 会记录这次失败，并回退到普通的客户端渲染。

> [!NOTE]
> 如果你部署到 [Laravel Cloud](https://laravel.com/cloud)，Cloud 可以替你构建并运行 Inertia SSR 服务器，无需额外的服务器管理工作。

<a name="testing-pages"></a>
## 测试页面

在你的 [HTTP 测试](/go/docs/testing)中，对测试响应调用 `AssertInertia` 可以断言渲染出的页面组件，调用 `AssertProp` 可以断言它的 props：

```go
package feature_test

import (
	"fmt"
	"testing"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestTheUserPageShowsTheUser(t *testing.T) {
	client := tests.New(t)

	user := client.Create(factories.User, func(u *models.User) { u.Name = "Taylor" })

	client.Get(fmt.Sprintf("/users/%d", user.ID)).
		AssertOK().
		AssertInertia("Users/Show").
		AssertProp("user.name", "Taylor").
		AssertPropMissing("user.password")
}
```

prop 路径支持"点"表示法（`user.name` 或 `users.0.name`）。`AssertProp` 会把 prop 与你的期望值编码成的 JSON 进行比较，所以你可以传入结构体、map 或切片。`AssertInertia` 还会验证 `resources/js/pages` 中存在匹配的页面文件，所以拼错的组件名称会让测试失败。

| 断言 | 断言的内容 |
| --- | --- |
| `AssertInertia(component)` | 页面的组件。 |
| `AssertProp(path, want)`、`AssertPropMissing(path)` | 某个 prop 的值，或页面没有该 prop。 |
| `AssertDeferred(props...)` | 页面在渲染之后才加载每个 prop。 |
| `AssertFlash(path, want)` | 页面的[闪存数据](#flash-data)。 |
| `AssertInertiaMatches(check)` | 使用[流式 JSON 断言](/go/docs/testing#fluent-json-assertions)检查 props，如下文[限定断言的作用域](#scoping-assertions)所示。 |
| `AssertTitle(text)`、`AssertMeta(name, content)` | 页面的 [Head 元数据](/go/docs/head#testing-the-head)。 |

有时测试的下一步需要用到某个 prop 的值，比如要跟随的邀请链接。可以用 `Prop[T]` 直接解码该 prop，或用 `Flash[T]` 解码页面的[闪存数据](#flash-data)（例如页面只显示一次的新 API token）：

```go
link := client.Get("/events/7").AssertOK().Prop[string]("inviteLink")

client.Get(link).AssertOK()
```

<a name="scoping-assertions"></a>
### 限定断言的作用域

要对嵌套的 props 进行断言，请给 `AssertInertiaMatches` 传入一个函数，并用 `Scope` 进入嵌套对象的作用域。函数内部的路径相对于被限定的 prop。用 `First` 进入列表第一项的作用域，用 `Each` 对列表中的每一项进行断言：

```go
client.Get("/posts").AssertInertia("Posts/Index").AssertInertiaMatches(func(props *webtest.JSON) {
	props.Count("posts", 2).
		First("posts", func(post *webtest.JSON) {
			post.Equals("title", "Hello").
				Where("views", func(views int) bool { return views > 10 }).
				Scope("author", func(author *webtest.JSON) { author.Equals("name", "Taylor").Etc() })
		}).
		Each("posts", func(post *webtest.JSON) { post.Has("id").Missing("author.email").Etc() })
})
```

如果被限定的对象中有任何 prop 没有被断言，限定作用域的函数就会失败，从而发现混入页面的意外 prop，比如公开列表中的用户邮箱地址。当你想允许其余的 props 存在而不逐一断言时，请在作用域末尾调用 `Etc`。在顶层，你可以不检查某些 props，包括 `errors` 和每个页面共享的 props。

<a name="testing-partial-reloads"></a>
### 测试局部重载

要测试页面在[局部重载](#lazy-deferred-and-other-props)期间的行为，请直接重载已断言过的页面。`ReloadOnly` 只请求指定的 props，对应 `router.reload({ only: [...] })`；`ReloadExcept` 请求除所列 props 之外的所有 props；`Reload` 则重载整个页面。每次重载都会带上测试客户端的 Cookie 和已登录用户：

```go
page := client.Get("/posts/1").AssertPropMissing("reviews")

page.ReloadOnly("reviews").AssertProp("reviews.0.rating", 5)

page.ReloadExcept("reviews").AssertProp("post.id", 1).AssertPropMissing("reviews")
```

要模拟浏览器在首次渲染之后获取[延迟 prop](#deferred-props)，请调用 `LoadDeferredProps`，或调用 `LoadDeferredGroups` 只加载特定的延迟分组：

```go
page := client.Get("/dashboard").AssertDeferred("stats").AssertPropMissing("stats")

page.LoadDeferredProps().AssertProp("stats.visits", 120)

page.LoadDeferredGroups("sidebar").AssertProp("teams.0.name", "Laravel")
```
