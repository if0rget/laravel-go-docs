# 数据库：分页

- [简介](#introduction)
- [基本用法](#basic-usage)
    - [对查询结果分页](#paginating-query-results)
    - [对模型分页](#paginating-models)
    - [游标分页](#cursor-pagination)
    - [分页器方法](#paginator-methods)
    - [自定义分页 URL](#customizing-pagination-urls)
    - [同一页面使用多个分页器](#multiple-paginators-per-page)
    - [获取指定页](#fetching-a-specific-page)
    - [手动创建分页器](#manually-creating-a-paginator)
- [展示分页结果](#displaying-pagination-results)
    - [将结果转换为 JSON](#converting-results-to-json)
    - [在视图中渲染链接](#rendering-links-in-views)
    - [使用 Inertia 渲染链接](#rendering-links-with-inertia)
    - [无限滚动](#infinite-scroll)

<a name="introduction"></a>
## 简介

随着应用不断增长，在一次响应中返回整张数据库表很快就会变得不切实际。Laravel 的分页器无需额外配置即可与[查询构造器](/go/docs/queries)和[模型](/go/docs/models)配合使用。在处理器中，`r.Page` 从请求的 `page` 查询参数读取当前页码，查询的 `Paginate` 方法则只取出该页的数据行，并构建指向前后各页的链接。你可以在 API 处理器中把分页器作为 JSON 返回，把它传给 [Inertia](/go/docs/inertia) 页面，或者在[视图](/go/docs/views)中渲染它的链接。

<a name="basic-usage"></a>
## 基本用法

<a name="paginating-query-results"></a>
### 对查询结果分页

要对查询分页，请调用 `Paginate` 并传入请求和你想要的页，同时在方括号中给出每一行的类型。`r.Page(15)` 从请求的 `page` 查询参数读取页码，并让每页包含 15 行。务必为查询指定排序，这样每一行在前后多次请求中都会落在同一页上。例如，下面这个处理器以 JSON 形式每页返回 15 个订阅者：

```go
package subscribers

import (
	"go.laravel.com/db"
	"go.laravel.com/web"
)

type Subscriber struct {
	ID    int64  `json:"id"`
	Email string `json:"email"`
}

func Index(r *web.Request) *web.Response {
	subscribers, err := db.Table("subscribers").OrderBy("email").Paginate[Subscriber](r, r.Page(15))
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(subscribers)
}
```

`Paginate` 返回一个 `*pagination.Paginator[Subscriber]`。除了把分页器作为 JSON 返回或传给视图之外，你还可以在处理器中调用它的方法，读取当前页的数据行、总数以及导航 URL（完整列表请参阅[分页器方法](#paginator-methods)）：

```go
for _, subscriber := range subscribers.Items() {
	fmt.Println(subscriber.Email)
}

page := subscribers.CurrentPage()
total := subscribers.Total()
nextURL := subscribers.NextPageURL()
```

由于 `Paginate` 需要给出总页数，它会额外执行一条查询来统计所有匹配的行。如果你的页面只显示“上一页”和“下一页”链接，请改用 `SimplePaginate`。它在大表上省去了计数查询，并返回一个 `SimplePaginator`：

```go
subscribers, err := db.Table("subscribers").OrderBy("id").SimplePaginate[Subscriber](r, r.Page(15))
```

<a name="paginating-models"></a>
### 对模型分页

你也可以对模型查询分页。模型查询的每一行本身就是模型，因此 `Paginate` 不需要方括号。例如，下面这个处理器使用[模型指南](/go/docs/models)中的 `Post` 模型，按从新到旧的顺序列出已发布的文章：

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().
		WhereNotNull("published_at").
		Latest("published_at").
		Paginate(r, r.Page(15))
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

与 `Get` 一样，分页的模型查询会预加载传给 [`With`](/go/docs/model-relationships#eager-loading) 的所有关联。如果你想在返回分页器之前转换每个模型，比如转换成更精简的响应结构体，请调用 `Map`。它返回一个新的分页器，其中每一项都被替换为你的函数的返回值，页码和链接则保持不变：

```go
type PostSummary struct {
	ID    int64  `json:"id"`
	Title string `json:"title"`
}

summaries := posts.Map(func(post models.Post) PostSummary {
	return PostSummary{ID: post.ID, Title: post.Title}
})
```

<a name="cursor-pagination"></a>
### 游标分页

`Paginate` 和 `SimplePaginate` 通过 SQL 的 `offset` 子句跳过数据行。在页码很深时，数据库仍然必须读取并丢弃每一个被跳过的行；而且如果用户翻页期间有新记录插入，数据行会向后移动，可能在相邻的两页中重复出现。

`CursorPaginate` 避免了这两个问题：它把当前页最后一行的排序列的值编码进一个不透明的 `cursor` 查询参数，下一次请求便直接从这一行之后继续。在处理器中，`r.Page` 从请求读取这个游标。`CursorPaginate` 返回一个 `CursorPaginator`：

```go
posts, err := model.Query[models.Post]().
	Latest("created_at").
	Latest("id").
	CursorPaginate(r, r.Page(15))
```

例如，在第 500 页时，`Paginate` 会要求数据库读取并丢弃 7,485 行：

```sql
select * from posts order by created_at desc, id desc limit 15 offset 7485
```

相比之下，`CursorPaginate` 请求的是上一页游标之后的行，排序列上的索引可以直接定位到它们。它会多读一行，以判断是否还有下一页：

```sql
select * from posts
where (created_at < ? or (created_at = ? and (id < ?)))
order by created_at desc, id desc
limit 16
```

对于信息流、无限滚动和大表，我们推荐使用游标分页。由于游标分页器只能链接到上一页和下一页，当你的页面需要显示带页码的链接时，请使用 `Paginate`。

请按能够唯一标识每一行的列组合排序，比如时间戳加 ID。没有指定排序的查询会按 `id` 分页。排序列不能包含 `NULL`。

<a name="paginator-methods"></a>
### 分页器方法

每种分页器（`Paginator`、`SimplePaginator` 和 `CursorPaginator`）都提供以下方法：

| 方法 | 说明 |
| --- | --- |
| `Items()` | 返回当前页的条目。 |
| `PerPage()` | 返回每页的条目数。 |
| `HasMorePages()` | 返回当前页之后是否还有下一页。 |
| `PreviousPageURL()`，`NextPageURL()` | 返回上一页或下一页的 URL，在首尾两端则返回 `""`。 |
| `Map(fn)` | 返回一个新的分页器，其中当前页的每一项都被替换为 `fn` 的返回值。 |
| `WithQueryString()`，`Appends(values)`，`WithPath(path)` | 返回一个带有自定义分页 URL 的新分页器。 |

基于偏移量的分页器（`Paginator` 和 `SimplePaginator`）还提供：

| 方法 | 说明 |
| --- | --- |
| `CurrentPage()` | 返回当前页码，从 1 开始。 |
| `URL(page)` | 返回指定页码的 URL。 |

`Paginator`（由 `Paginate` 返回）增加了基于总行数的方法：

| 方法 | 说明 |
| --- | --- |
| `Total()` | 返回所有页中匹配行的总数。 |
| `LastPage()` | 返回最后一页的页码。 |
| `Links()` | 返回要渲染的页码链接，与 JSON 中 `links` 数组的内容相同。 |
| `OnEachSide(count)` | 返回一个新的分页器，其 `Links` 中当前页的每一侧有 `count` 个页码链接。 |

`CursorPaginator`（由 `CursorPaginate` 返回）增加了游标相关的辅助方法：

| 方法 | 说明 |
| --- | --- |
| `PreviousCursor()`，`NextCursor()` | 返回上一页或下一页的游标，在首尾两端则返回零值游标。 |
| `OnFirstPage()` | 返回当前页是否为第一页。 |

<a name="customizing-pagination-urls"></a>
### 自定义分页 URL

默认情况下，分页 URL 以当前请求的 URL 为基础，只添加 `page` 参数，例如 `https://example.com/users?page=2`。请求中的其他查询参数不会被带上，因此跳转到第 2 页会丢掉当前的搜索条件或排序方式。调用 `WithQueryString` 可以保留整个查询字符串：

```go
users, err := model.Query[models.User]().OrderBy("name").Paginate(r, r.Page(15))
if err != nil {
	return web.Fail(err)
}

return web.JSON(users.WithQueryString())
```

`WithQueryString` 会保留请求中的每一个参数，包括你的处理器从未读取的参数。如果你只想保留处理器用到的参数，请把它们以 `url.Values`（来自标准库的 `net/url` 包）的形式传给 `Appends`。`Appends` 会略去空值，因此当请求没有搜索条件时，分页 URL 中也不会出现 `search=` 参数。例如，下面这个处理器按名称搜索用户，并在每个分页链接中保留搜索条件：

```go
var filters struct {
	Search string `json:"search"`
}
if err := r.QueryInto(&filters); err != nil {
	return web.Fail(err)
}

users, err := model.Query[models.User]().
	When(filters.Search != "", func(q *model.Builder[models.User]) *model.Builder[models.User] {
		return q.Where("name", "like", "%"+filters.Search+"%")
	}).
	OrderBy("name").
	Paginate(r, r.Page(15))
if err != nil {
	return web.Fail(err)
}

return web.JSON(users.Appends(url.Values{"search": {filters.Search}}))
```

要基于另一个路径构建分页 URL，例如 `https://example.com/admin/users?page=2`，请调用 `WithPath`：

```go
return web.JSON(users.WithPath("/admin/users"))
```

`WithQueryString`、`Appends` 和 `WithPath` 都会返回一个新的分页器，而不会改动调用它们的那个分页器，因此请返回或继续传递它们给出的分页器。

<a name="multiple-paginators-per-page"></a>
### 同一页面使用多个分页器

在同一页面上渲染多个分页列表时，比如一个把用户和文章并排展示的仪表盘，请用 `r.PageNamed` 为每个列表指定各自的查询参数。它从你指定的参数中读取页码（对 `CursorPaginate` 则是游标），并在分页 URL 中把页写入该参数。对两个分页器都调用 `WithQueryString`，这样翻动其中一个列表时就能保留另一个列表的位置：

```go
users, err := model.Query[models.User]().OrderBy("name").Paginate(r, r.PageNamed("users", 15))
if err != nil {
	return web.Fail(err)
}

posts, err := model.Query[models.Post]().Latest("id").Paginate(r, r.PageNamed("posts", 15))
if err != nil {
	return web.Fail(err)
}

return inertia.Render("Dashboard", inertia.Props{
	"users": users.WithQueryString(),
	"posts": posts.WithQueryString(),
})
```

<a name="fetching-a-specific-page"></a>
### 获取指定页

默认情况下，`r.Page` 从请求的查询字符串读取页码或游标。当页来自其他地方（比如 JSON 请求体）时，请设置 `r.Page` 返回的 `pagination.Page` 的 `Number` 字段。如果是游标，则用 `pagination.ParseCursor` 解析文本，并改为设置 `Cursor` 字段：

```go
type UserSearch struct {
	Page int `json:"page"`
}

func Search(r *web.Request) *web.Response {
	search, err := r.Bind[UserSearch]()
	if err != nil {
		return web.Fail(err)
	}

	page := r.Page(15)
	page.Number = search.Page

	users, err := model.Query[models.User]().OrderBy("id").Paginate(r, page)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(users)
}
```

[控制台命令](/go/docs/console)或测试中没有可供读取的请求，因此请自行构建 `pagination.Page`，并传入命令的上下文。没有 `URL` 时，分页 URL 以 `/` 为起点：

```go
posts, err := model.Query[models.Post]().
	OrderBy("id").
	Paginate(ctx, pagination.Page{Number: 2, Size: 15})
```

<a name="manually-creating-a-paginator"></a>
### 手动创建分页器

有时条目来自查询构造器之外的数据源，比如原生 SQL 或外部 API。这时请自行取出一页的条目，然后把该页的条目、总数和页传给 `pagination.New`。`page.Offset()` 返回该页之前的行数，可用于查询中的 `offset`：

```go
package subscribers

import (
	"go.laravel.com/db"
	"go.laravel.com/pagination"
	"go.laravel.com/web"
)

func Index(r *web.Request) *web.Response {
	page := r.Page(15)

	subscribers, err := db.Select[Subscriber](r,
		"select id, email from subscribers order by id limit ? offset ?", page.Size, page.Offset())
	if err != nil {
		return web.Fail(err)
	}

	total, err := db.SelectOne[int](r, "select count(*) from subscribers")
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(pagination.New(subscribers, total, page))
}
```

<a name="displaying-pagination-results"></a>
## 展示分页结果

<a name="converting-results-to-json"></a>
### 将结果转换为 JSON

分页器实现了 `json.Marshaler`，会把条目编码到 `data` 下，并附带分页元数据和 URL。用 `web.JSON` 直接返回分页器即可；`r.Page(15)` 的第 2 页编码结果如下：

```json
{
    "current_page": 2,
    "data": [{ "id": 16, "name": "Taylor" }],
    "first_page_url": "https://example.com/users?page=1",
    "from": 16,
    "last_page": 3,
    "last_page_url": "https://example.com/users?page=3",
    "links": [
        { "url": "https://example.com/users?page=1", "label": "&laquo; Previous", "page": 1, "active": false },
        { "url": "https://example.com/users?page=1", "label": "1", "page": 1, "active": false },
        { "url": "https://example.com/users?page=2", "label": "2", "page": 2, "active": true },
        { "url": "https://example.com/users?page=3", "label": "3", "page": 3, "active": false },
        { "url": "https://example.com/users?page=3", "label": "Next &raquo;", "page": 3, "active": false }
    ],
    "next_page_url": "https://example.com/users?page=3",
    "path": "https://example.com/users",
    "per_page": 15,
    "prev_page_url": "https://example.com/users?page=1",
    "to": 16,
    "total": 45
}
```

当页数很多时，`links` 包含最前面两页、当前页两侧各三页以及最后两页，并在被省略的间隔处插入 `{ "url": null, "label": "...", "active": false }` 条目。对分页器调用 `OnEachSide` 可以调整当前页每一侧显示的页数：

```go
return web.JSON(users.OnEachSide(1))
```

例如，在共 20 页的第 10 页使用 `OnEachSide(1)` 时，`links` 数组包含 `1`、`2`、`...`、`9`、`10`、`11`、`...`、`19` 和 `20` 这些条目：

```json
[
    { "url": "https://example.com/users?page=9", "label": "&laquo; Previous", "page": 9, "active": false },
    { "url": "https://example.com/users?page=1", "label": "1", "page": 1, "active": false },
    { "url": "https://example.com/users?page=2", "label": "2", "page": 2, "active": false },
    { "url": null, "label": "...", "active": false },
    { "url": "https://example.com/users?page=9", "label": "9", "page": 9, "active": false },
    { "url": "https://example.com/users?page=10", "label": "10", "page": 10, "active": true },
    { "url": "https://example.com/users?page=11", "label": "11", "page": 11, "active": false },
    { "url": null, "label": "...", "active": false },
    { "url": "https://example.com/users?page=19", "label": "19", "page": 19, "active": false },
    { "url": "https://example.com/users?page=20", "label": "20", "page": 20, "active": false },
    { "url": "https://example.com/users?page=11", "label": "Next &raquo;", "page": 11, "active": false }
]
```

`SimplePaginator` 的 JSON 输出中没有 `last_page`、`last_page_url`、`links` 和 `total`，并增加了 `current_page_url`。`CursorPaginator` 编码的是 `data`、`path`、`per_page`、`next_cursor`、`next_page_url`、`prev_cursor` 和 `prev_page_url`。

<a name="rendering-links-in-views"></a>
### 在视图中渲染链接

在[视图](/go/docs/views)中，Laravel 内置了一个 `pagination::links` 视图，可以替你渲染分页器的链接。把分页器作为视图的数据传入，然后在需要放置链接的位置引入 `pagination::links`。它会渲染带页码的链接，使用 Tailwind CSS 设置样式，两端分别是 **Previous** 和 **Next**；当所有条目一页就能放下时，它什么也不渲染：

```go
return web.View("posts.index", posts)
```

```html
<!-- resources/views/posts/index.html -->

{{range .Items}}
    <article>{{.Title}}</article>
{{end}}

{{template "pagination::links" .}}
```

来自 [`SimplePaginate`](#paginating-query-results) 或 [`CursorPaginate`](#cursor-pagination) 的分页器不统计页数，因此无法渲染带页码的链接。请改为引入 `pagination::simple`，它只渲染 **Previous** 和 **Next**，并且适用于每一种分页器：

```html
{{template "pagination::simple" .}}
```

Tailwind CSS 只会生成它在你自己的文件中找到的类，因此新应用的 `resources/css/app.css` 中列出了这些链接用到的类。如果你应用的样式表里没有这一行，请加上，否则链接渲染出来将没有样式：

```css
@source inline("flex items-center justify-between gap-1 rounded-md border border-gray-200 border-gray-300 border-gray-900 bg-gray-900 hover:bg-gray-50 px-3 py-1.5 text-sm text-white text-gray-400 text-gray-700");
```

如果你更愿意自己编写标记，可以遍历分页器的 `.Links`。每个链接都有 `URL`、`Label`、`Page` 页码，以及标记当前页的 `Active` 标志。标签是纯文本，例如 `« Previous`、`2` 和 `Next »`，间隔的标签是 `...`：

```html
<nav>
    {{range .Links}}
        {{if .URL}}
            <a href="{{.URL}}" {{if .Active}}aria-current="page"{{end}}>{{.Label}}</a>
        {{else}}
            <span>{{.Label}}</span>
        {{end}}
    {{end}}
</nav>
```

要在整个应用中调整 `pagination::links` 和 `pagination::simple` 渲染出的链接的样式，请用 `vendor:publish` 把 Laravel 的分页视图复制到你的应用中，然后编辑 `resources/views/vendor/pagination/link.html`：

```shell
laravel vendor:publish pagination
```

<a name="rendering-links-with-inertia"></a>
### 使用 Inertia 渲染链接

把分页器作为 prop 传入，例如 `inertia.Props{"users": users}`，然后用 Inertia 的 `Link` 组件渲染它的 `links`。“Previous”和“Next”标签中含有 HTML 实体，因此请把标签作为 HTML 渲染：

```tsx
import { Link } from '@inertiajs/react';

export default function Index({ users }) {
    return (
        <nav>
            {users.links.map((link, index) =>
                link.url ? (
                    <Link
                        key={index}
                        href={link.url}
                        className={link.active ? 'font-bold' : ''}
                        dangerouslySetInnerHTML={{ __html: link.label }}
                    />
                ) : (
                    <span key={index} dangerouslySetInnerHTML={{ __html: link.label }} />
                ),
            )}
        </nav>
    );
}
```

如果你在多个页面上渲染分页链接，请把这段代码提取成可复用的组件（例如 `<Pagination links={users.links} />`），让分页的标记和样式集中在一处。

<a name="infinite-scroll"></a>
### 无限滚动

对信息流来说，一个随用户滚动而不断增长的长列表往往比带页码的分页更易于阅读。Inertia 的 `<InfiniteScroll>` 组件会在用户接近列表末尾时加载下一页。给 `inertia.Scroll` 传入一个用于获取该页的函数：

```go
package posts

import (
	"context"

	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	return inertia.Render("Posts/Index", inertia.Props{
		"posts": inertia.Scroll(func(ctx context.Context) (any, error) {
			return model.Query[models.Post]().Latest("id").CursorPaginate(ctx, r.Page(15))
		}),
		"authors": inertia.Lazy(model.Query[models.User]().OrderBy("name").Get),
	})
}
```

加载下一页时，该组件只请求 `posts` 这个 prop。由于 Inertia 只在响应包含某个 prop 时才运行它的函数，滚动请求会执行文章查询，而跳过作者查询。

`inertia.Scroll(posts)` 也接受一个你已经取好的分页器。但这样一来，处理器会在 Inertia 得知请求需要哪些 prop 之前就执行完所有查询，因此只要页面还包含其他 prop，就应优先传入函数。

在页面上，用 `<InfiniteScroll>` 包裹条目，并把 `data` 设为该 prop 的名称；还可以选择传入 `loading` prop，在获取下一页期间渲染一个加载指示：

```tsx
import { InfiniteScroll } from '@inertiajs/react';

export default function Index({ posts }) {
    return (
        <InfiniteScroll data="posts" loading={() => <div>Loading more posts...</div>}>
            {posts.data.map((post) => (
                <article key={post.id}>{post.title}</article>
            ))}
        </InfiniteScroll>
    );
}
```

如果你更喜欢“加载更多”按钮而不是自动滚动，请添加 `manual` prop，并传入一个接收 `loading`、`fetch` 和 `hasMore` 的 `next` 渲染 prop：

```tsx
import { InfiniteScroll } from '@inertiajs/react';

export default function Index({ posts }) {
    return (
        <InfiniteScroll
            data="posts"
            manual
            next={({ loading, fetch, hasMore }) =>
                hasMore ? (
                    <button onClick={fetch} disabled={loading}>
                        {loading ? 'Loading...' : 'Load more'}
                    </button>
                ) : null
            }
        >
            {posts.data.map((post) => (
                <article key={post.id}>{post.title}</article>
            ))}
        </InfiniteScroll>
    );
}
```

关于反向滚动、滚动缓冲区和表格布局等更多选项，请参阅 [Inertia 的无限滚动文档](https://inertiajs.com/docs/v3/data-props/infinite-scroll)。
