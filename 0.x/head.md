# Head 元数据

- [简介](#introduction)
- [渲染 head](#rendering-the-head)
    - [在视图中](#in-views)
    - [在 Inertia 页面中](#in-inertia-pages)
- [设置默认值](#setting-defaults)
    - [标题](#titles)
    - [错误页面](#error-pages)
- [路由的元数据](#metadata-for-routes)
- [页面的元数据](#metadata-for-a-page)
    - [各层如何合并](#how-layers-combine)
- [Open Graph 与 Twitter](#open-graph-and-twitter)
- [图标、资源提示与其他标签](#icons-hints-and-other-tags)
- [结构化数据](#structured-data)
- [测试 head](#testing-the-head)

<a name="introduction"></a>
## 简介

当有人在搜索结果中看到你的某篇博客文章，或者在聊天中分享它的链接时，他们看到的标题、描述和预览图都来自页面的 `<head>`。由于搜索爬虫和链接预览读取的是任何 JavaScript 运行之前的第一份 HTML 响应，这些标签需要在服务端渲染。`head` 包会在服务端为[视图](/go/docs/views)和 [Inertia](/go/docs/inertia) 页面构建页面的 Head 元数据。

你用 `head.Head` 描述元数据。你的应用为每个页面设置默认值，路由可以添加永远不变的元数据，而处理器在返回响应之前合并那些取决于请求的元数据。例如，下面的处理器根据模型的字段设置文章的标题和描述：

```go
package posts

import (
	"go.laravel.com/head"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Head{Title: post.Title, Description: post.Summary})

	return web.View("posts.show", post)
}
```

<a name="rendering-the-head"></a>
## 渲染 head

新应用已经在 Inertia 的根视图中渲染了 Head 元数据。如果你为自己的视图创建布局，也请在那里渲染 head。

<a name="in-views"></a>
### 在视图中

在布局的 `<head>` 元素内调用 `head`，紧跟在每个页面都相同的标签之后，比如 `charset` 和 `viewport`：

```html
<!-- resources/views/layout.html -->

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    {{head}}
    {{vite "resources/css/app.css"}}
</head>
```

由于 head 是随视图一起渲染的，请在处理器返回之前调用 `head.Merge`。请在 `{{head}}` 之后用 [`vite`](/go/docs/templates#assets-with-vite) 加载你的样式表和脚本。

视图也可以通过向 `head` 传入标题来设置自己的标题：`{{head "Users"}}`。Laravel 会通过[标题模板](#titles)渲染这个标题，并用它取代处理器合并的任何标题。要了解页面如何从布局内部设置自己的标题，请查阅模板指南中关于[布局](/go/docs/templates#layouts)的章节。

<a name="in-inertia-pages"></a>
### 在 Inertia 页面中

Inertia 的[根视图](/go/docs/inertia#the-root-view)使用 `{{.Head}}` 而不是 `head` 来渲染 head。Laravel 还会把页面的标签放进一个 `head` prop 中，这样当用户在页面之间导航时，Inertia 的客户端会更新文档的 head。新应用通过 `resources/js/app.tsx` 中的 `serverHead` 选项启用了这一功能：

```ts
createInertiaApp({
    serverHead: true,
    // ...
});
```

请不要使用 Inertia 客户端的 `title` 回调，因为 Laravel 已经在服务端应用了你的[标题模板](#titles)。用 `head.Merge` 设置标题、描述和社交标签，而把 Inertia 的 `<Head>` 组件留给服务端不渲染的标签。如果两者都设置了 `<title>`，页面完成水合（hydrate）后客户端会替换掉服务端的标题，而爬虫读取到的仍然是服务端的标题。

像 `router.reload({ only: ['reviews'] })` 这样的[局部重载](/go/docs/inertia#lazy-deferred-and-other-props)不会包含 `head` prop，所以页面在其他 props 刷新时会保留现有的 head 标签。

<a name="setting-defaults"></a>
## 设置默认值

开箱即用的情况下，Laravel 会把你应用的名称加到每个页面标题中，比如 `About · Laravel`。大多数应用还希望每个页面都有默认的描述、canonical 链接和社交标签。要设置这些默认值，请给 `bootstrap/app.go` 中的 `Head` 选项提供一个 `head.Config`：

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/head"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...
		Head: head.Config{
			Defaults: head.Head{
				Description: "Build something great.",
				Canonical:   head.CurrentURL(),
				Type:        "website",
				SiteName:    "Laravel",
				TwitterCard: "summary_large_image",
			},
		},
	}
}
```

`head.CurrentURL()` 会为不含查询字符串的当前 URL 渲染一个 `<link rel="canonical">` 标签，所以 `/posts?utm_source=news` 和 `/posts` 共用同一个 canonical URL。要保留特定的查询参数（比如列表的页码），请指明它们的名称：`head.CurrentURL("page")`。要指向一个完全不同的 URL，请使用 `head.CanonicalURL("/posts/1")`。

<a name="titles"></a>
### 标题

页面标题通过标题模板渲染，其中的 `%s` 会被替换为页面的标题。默认情况下，模板是 `%s · ` 后接你应用的名称，所以标题为 `About` 的页面会渲染为 `About · Laravel`。没有标题的页面只渲染你应用的名称，而在默认值中设置的 `Title` 会按原样渲染，不经过模板。

要为每个页面或某个[路由组](#metadata-for-routes)（比如管理后台）自定义模板，请设置 `TitleTemplate`。要让单个页面的标题按原样渲染，请在合并标题的同时合并一个 `"%s"` 模板：

```go
Defaults: head.Head{
	TitleTemplate: "%s | Laravel News",
},
```

```go
head.Merge(r, head.Head{Title: "Laravel News: Every update in one place", TitleTemplate: "%s"})
```

<a name="error-pages"></a>
### 错误页面

默认情况下，每个错误页面都用其状态码对应的原因短语作为标题，比如 `Not Found · Laravel`。由于搜索引擎不应索引错误页面，而且 `404` 页面有一段更清晰的描述会更好，请给 `head.Config` 提供一个 `Errors` 函数。Laravel 会用响应的状态码调用它，它则返回错误页面的元数据：

```go
Head: head.Config{
	Errors: func(status int) head.Head {
		if status == http.StatusNotFound {
			return head.Head{
				Robots:      "noindex, follow",
				Description: "The page you are looking for could not be found.",
			}
		}

		return head.Head{Robots: "noindex, follow"}
	},
},
```

错误元数据会覆盖任何路由或处理器的元数据，并应用于[错误视图](/go/docs/errors#error-pages)和 [Inertia 错误页面](/go/docs/inertia#error-pages)。如果你的 [`Render` 函数](/go/docs/errors#rendering-errors)会构建自己的错误页面，请在返回响应之前调用 `head.ErrorPage(r, status)`，让那个页面获得同样的元数据。错误页面不包含 canonical 链接，除非你的错误元数据设置了它。

<a name="metadata-for-routes"></a>
## 路由的元数据

当页面的元数据永远不变时，比如联系页面的标题，或整个管理后台的 robots 规则，请在 `routes/web.go` 中用 `WithHead` 把一个 `head.Head` 直接附加到路由或路由组上：

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/head"
	"go.laravel.com/routing"

	"app/handlers/dashboard"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.View("/contact", "contact", nil).
		WithHead(head.Head{Title: "Contact Us", Description: "Get in touch."})

	admin := route.Prefix("/admin").WithHead(head.Head{Robots: "noindex, nofollow"})

	admin.Get("/dashboard", dashboard.Show).WithHead(head.Head{Title: "Dashboard"})
}
```

当嵌套的路由组或路由设置了同一个标签时，Laravel 使用最具体的那个值：路由的元数据覆盖其所在组的元数据，内层组的元数据覆盖外层组的元数据。

<a name="metadata-for-a-page"></a>
## 页面的元数据

大多数元数据取决于当前请求，比如某篇具体文章的标题和图片。请在响应渲染之前，在处理器或中间件中调用 `head.Merge`，并传入 `r`。处理器调用的函数也可以合并元数据，只要把它从处理器收到的 `ctx` 传下去即可。在一次请求中你可以多次调用 `head.Merge`，后面的调用会覆盖前面的。

例如，下面的处理器根据文章的 `image_url` 和 `image_alt` 列设置它的 Open Graph 图片，并对搜索引擎隐藏未发布的草稿：

```go
package posts

import (
	"go.laravel.com/head"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Head{
		Title: post.Title,
		Type:  "article",
		Images: []head.Image{
			{URL: post.ImageURL, Alt: post.ImageAlt, Width: 1200, Height: 630},
		},
	})

	if post.PublishedAt == nil {
		head.Merge(r, head.Head{Robots: "noindex, nofollow"})
	}

	return web.View("posts.show", post)
}
```

如果有多个处理器描述同一个模型，你可以在模型的字段旁边给它添加一个返回其 `head.Head` 的方法，并在处理器中把该方法的结果传给 `head.Merge`：

```go
func (p Post) Head() head.Head {
	return head.Head{Title: p.Title, Description: p.Summary}
}
```

```go
head.Merge(r, post.Head())
```

<a name="how-layers-combine"></a>
### 各层如何合并

Laravel 会合并来自六个层的元数据，优先级从低到高依次为：

1. 你应用的名称，用作后备标题。
2. `head.Config` 中的默认值，在 `bootstrap/app.go` 中设置。
3. 附加到路由组的元数据，然后是直接附加到路由的元数据。
4. 请求期间的每一次 `head.Merge` 调用，按调用顺序。
5. 视图传给 `head` 的标题（例如 `{{head "Users"}}`）。
6. 在错误页面上，状态码对应的原因短语作为标题，然后是来自 `Errors` 函数的元数据。

对于每个字段（`Title`、`Description` 等），设置了它的最高层优先，而较低层的其他字段保持不变。所以当处理器只设置标题时，路由的描述仍然保留。`Meta`、`Links`、`ThemeColors`、`Icons`、`Preconnect`、`Preloads` 和 `Feeds` 会跨层合并，较高层会替换匹配的条目，比如相同的 `Meta` 名称、相同的 `ThemeColor` 媒体查询，或者 `Rel` 和 `Hreflang` 都相同的链接。页面的 `Images` 会替换较低层的图片，所以文章的照片不会与你站点的默认社交图片一同渲染。

<a name="open-graph-and-twitter"></a>
## Open Graph 与 Twitter

当有人在社交媒体或聊天应用中分享链接时，链接预览会读取页面的 Open Graph 和 Twitter Card 标签。在[前面设置的默认值](#setting-defaults)的基础上，在 `/posts/1` 的处理器中调用 `head.Merge`：

```go
head.Merge(r, head.Head{
	Title:       "Introducing head metadata",
	Description: "Titles and social tags for every page.",
	Images:      []head.Image{{URL: "/images/social.jpg", Alt: "Introducing head metadata"}},
})
```

会在文档的 `<head>` 中生成以下标签：

```html
<title>Introducing head metadata · Laravel</title>
<meta name="description" content="Titles and social tags for every page.">
<link rel="canonical" href="https://example.com/posts/1">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Laravel">
<meta property="og:title" content="Introducing head metadata · Laravel">
<meta property="og:description" content="Titles and social tags for every page.">
<meta property="og:image" content="https://example.com/images/social.jpg">
<meta property="og:image:alt" content="Introducing head metadata">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Introducing head metadata · Laravel">
<meta name="twitter:description" content="Titles and social tags for every page.">
<meta name="twitter:image" content="https://example.com/images/social.jpg">
<meta name="twitter:image:alt" content="Introducing head metadata">
```

一旦页面有了任何 Open Graph 字段（比如 `Type`），`og:title` 和 `og:description` 就会回退到页面的标题和描述。类似地，一旦页面有了 `TwitterCard`，Twitter 标签就会回退到 Open Graph 的值。要给社交网站提供不同的文本，请在 `Meta` 中设置该标签。`Meta` 条目始终优先于这些回退值，并且 Twitter 标签会跟随你设置的 `og:title` 或 `og:description`：

```go
head.Merge(r, head.Head{Meta: map[string]string{"og:title": "Read this first"}})
```

像 `/images/social.jpg` 这样的相对图片路径会被展开为绝对 URL，因为社交爬虫要求完整的 URL。

<a name="icons-hints-and-other-tags"></a>
## 图标、资源提示与其他标签

浏览器还会从 `<head>` 中读取 favicon、主题色、资源预加载以及 RSS 或 Atom 订阅源。大多数应用在 `bootstrap/app.go` 的 `Head.Defaults` 中一次性设置这些内容：

```go
Head: head.Config{
	Defaults: head.Head{
		ThemeColors: []head.ThemeColor{
			{Color: "#ffffff"},
			{Color: "#111827", Media: head.Dark},
		},
		Icons: []head.Icon{
			{Href: "/favicon.svg", Type: "image/svg+xml"},
			head.AppleTouchIcon("/apple-touch-icon.png", "180x180"),
		},
		Manifest:   "/site.webmanifest",
		Preconnect: []string{"https://fonts.bunny.net"},
		Preloads: []head.Preload{
			{Href: "/fonts/inter.woff2", As: "font", Type: "font/woff2"},
		},
		Feeds: []head.Feed{
			head.Atom("/feed.atom", "Laravel Atom"),
		},
	},
},
```

对于 `As: "font"` 的 `Preloads`，除非你显式设置了 `CrossOrigin`，否则 Laravel 会自动添加 `crossorigin` 属性，因为浏览器总是以 CORS 模式获取预加载的字体。对于 RSS 订阅源，请用 `head.RSS` 代替 `head.Atom`。

对于没有专门字段的 `<meta>` 标签（比如文章的作者），请按名称把该标签添加到 `Meta`。Open Graph 名称（比如 `og:locale` 和 `article:author`）会以 `property` 属性渲染，其他名称则以 `name` 属性渲染：

```go
head.Merge(r, head.Head{Meta: map[string]string{
	"article:author": post.Author,
	"twitter:site":   "@laravelphp",
}})
```

对于其他任何 `<link>` 标签，比如指向该页面其他语言版本的链接，或 OpenSearch 描述，请向 `Links` 添加条目：

```go
head.Merge(r, head.Head{Links: []head.Link{
	{Rel: "alternate", Href: "/fr/posts", Hreflang: "fr"},
	{Rel: "search", Href: "/opensearch.xml", Type: "application/opensearchdescription+xml", Title: "Search"},
}})
```

在分页的页面上，请把你的分页器传给 `head.Paginated`。它会在 canonical URL 中保留分页器的页码参数（`page` 或 `cursor`），并在存在相邻页时添加 `<link rel="prev">` 和 `<link rel="next">` 标签：

```go
package posts

import (
	"go.laravel.com/head"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().Latest("published_at").Paginate(r, r.Page(15))
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Paginated(posts))

	return web.View("posts.index", posts)
}
```

<a name="structured-data"></a>
## 结构化数据

搜索引擎会读取 JSON-LD 结构化数据来展示富媒体搜索结果，比如在搜索条目旁边显示商品的价格和库存状态。把数据添加到页面的 `Schemas` 中，每个 schema 都会渲染为一个 `<script type="application/ld+json">` 标签。`head/jsonld` 包内置了 `Article`、`BlogPosting`、`Product`、`Offer`、`Brand`、`Breadcrumbs`、`FAQ`、`Organization`、`Person`、`WebPage` 和 `WebSite` 等类型：

```go
package products

import (
	"go.laravel.com/head"
	"go.laravel.com/head/jsonld"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	product, err := model.FromRoute[models.Product](r, "product")
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Head{
		Title: product.Name,
		Schemas: []head.Schema{
			jsonld.Product{
				Name: product.Name,
				Offers: &jsonld.Offer{
					Price:        product.Price,
					Currency:     "USD",
					Availability: jsonld.InStock,
				},
			},
			jsonld.Breadcrumbs{
				{Name: "Home", URL: "https://example.com"},
				{Name: "Shop", URL: "https://example.com/shop"},
			},
		},
	})

	return web.View("products.show", product)
}
```

与其他字段不同，某一层的 schema 会追加到较低层的 schema 之上，所以你可以在[默认值](#setting-defaults)中用一个 `jsonld.WebSite` 把站点描述一次，而每个页面再添加自己的 schema。

对于其他任何 schema.org 类型，请使用 `jsonld.Thing`，并把类型放在 `@type` 下，例如 `jsonld.Thing{"@type": "Recipe", "name": "Pancakes"}`。如果你在整个应用中复用某个自定义的 schema 类型，请给你自己的结构体添加一个 `SchemaType` 方法：

```go
type JobPosting struct {
	Title    string `json:"title"`
	Location string `json:"jobLocation,omitzero"`
}

func (JobPosting) SchemaType() string { return "JobPosting" }
```

请像 `Location` 那样用 `omitzero` 省略空字段，而不要发送空字符串或 `nil`。包含空值的 schema 会让页面以 `500` 失败，在[调试模式](/go/docs/errors#debug-mode)下，错误页面会指出空值所在的路径。

<a name="testing-the-head"></a>
## 测试 head

在你的 [HTTP 测试](/go/docs/testing)中，head 断言检查的要么是 HTML 响应的 `<head>`，要么是 Inertia 页面的 `head` prop，所以同样的断言对视图和 Inertia 页面都适用：

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestPostPagesHaveSocialTags(t *testing.T) {
	client := tests.New(t)

	client.Get("/posts/1").AssertOK().
		AssertTitle("Hello World · Laravel").
		AssertMeta("og:title", "Hello World · Laravel").
		AssertLink("canonical", "http://example.com/posts/1").
		AssertMetaMissing("robots")
}
```

| 断言 | 检查的内容 |
| --- | --- |
| `AssertTitle(text)` | head 中包含唯一一个带有给定文本的 `<title>`。 |
| `AssertMeta(name, content)` | 具有给定 `name` 或 `property` 的 `<meta>` 标签拥有期望的内容。 |
| `AssertMetaMissing(name)` | head 中没有具有给定 `name` 或 `property` 的 `<meta>` 标签，比如 `robots`。 |
| `AssertLink(rel, href)` | 某个 `<link>` 标签具有给定的 `rel` 和 URL。 |
| `AssertLinkMissing(rel)` | head 中没有具有给定 `rel` 的 `<link>` 标签，比如错误页面上的 `canonical`。 |
| `AssertSchema(type)` | 某个 JSON-LD schema 具有给定的 `@type`，比如 `Product`。 |

要验证[局部重载](/go/docs/inertia#testing-partial-reloads)不包含 `head` prop，请重载页面并断言 `AssertPropMissing("head")`：

```go
func TestReviewsReloadWithoutTheHead(t *testing.T) {
	client := tests.New(t)

	client.Get("/products/1").ReloadOnly("reviews").AssertPropMissing("head")
}
```
