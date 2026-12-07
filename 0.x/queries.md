# 数据库：查询构造器

- [简介](#introduction)
- [执行查询](#running-queries)
    - [获取行](#retrieving-rows)
    - [聚合](#aggregates)
    - [分块与流式读取](#chunking-and-streaming)
- [Select 语句](#select-statements)
- [条件](#conditions)
    - [比较列与值](#comparing-columns-and-values)
    - [组合条件](#combining-conditions)
    - [列表与范围](#lists-and-ranges)
    - [子查询与 exists](#subqueries-and-exists)
    - [JSON 列](#json-columns)
    - [日期](#dates)
    - [全文搜索](#full-text-search)
    - [向量相似度](#vector-similarity)
- [排序、分组、limit 与 offset](#ordering-grouping-limit-and-offset)
- [条件子句](#conditional-clauses)
- [连接（Join）](#joins)
- [联合（Union）](#unions)
- [原生表达式](#raw-expressions)
- [插入](#inserts)
    - [Upsert](#upserts)
- [更新](#updates)
- [删除](#deletes)
- [连接与事务](#connections-and-transactions)
    - [悲观锁](#pessimistic-locking)
- [调试](#debugging)

<a name="introduction"></a>
## 简介

大多数数据库交互归根结底就是读取和写入行：列出最近的文章、统计订单数，或者归档不活跃的记录。查询构造器让你用 Go 方法调用来构建这些查询，并把行扫描到你自己的结构体中。

Laravel 会为你的数据库编写 SQL，把每个值作为参数绑定，并在 PostgreSQL、MySQL、MariaDB 或 SQLite 上执行查询，使用的连接、只读副本和事务与[原生查询](/go/docs/database#running-queries)相同。由于[模型](/go/docs/models)构建在查询构造器之上，本页介绍的读取、更新和删除在模型查询中同样适用。

你可以用 `db.Table` 开始对某张表的查询。它返回一个 `*db.Query`，所以在用 `Get` 这样的方法执行查询之前，你可以在它上面链式添加子句。例如，下面这个处理器列出最受欢迎的十篇已发布文章：

```go
// handlers/posts/posts.go
package posts

import (
	"time"

	"go.laravel.com/db"
	"go.laravel.com/web"
)

type Post struct {
	ID          int64      `json:"id"`
	UserID      int64      `json:"user_id"`
	Title       string     `json:"title"`
	Votes       int64      `json:"votes"`
	PublishedAt *time.Time `json:"published_at"`
}

func Index(r *web.Request) *web.Response {
	posts, err := db.Table("posts").
		WhereGt("votes", 100).
		WhereNotNull("published_at").
		OrderByDesc("votes").
		Limit(10).
		Get[Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

`Get` 返回行的切片，并按名称把列与字段对应起来，如[把行映射到结构体](/go/docs/database#mapping-rows-to-structs)所述。

查询是一个普通的 Go 值。每个子句方法都返回一个新的查询，原查询保持不变，所以你可以保存一个查询、把它传给函数，并多次执行它。在你调用接收上下文的方法（`Get`、`Count` 或 `Update`）之前，不会有任何东西到达数据库。在处理器中，传入请求 `r`。在任务（job）、命令或你自己的函数中，传入它收到的 `context.Context`。查询会在上下文携带的数据库上执行，并加入该上下文所处的[事务](#connections-and-transactions)：

```go
published := db.Table("posts").WhereNotNull("published_at")

total, err := published.Count(ctx)
if err != nil {
	return err
}

posts, err := published.OrderByDesc("votes").Limit(20).Get[Post](ctx)
```

<a name="running-queries"></a>
## 执行查询

<a name="retrieving-rows"></a>
### 获取行

下面每个方法都会执行查询，并把读到的内容扫描为你在方括号中指定的类型：

| 方法 | 返回 |
| --- | --- |
| `Get[T](ctx)` | 所有行，类型为 `[]T` |
| `First[T](ctx)` | 第一行，类型为 `T`。没有行时返回 `*db.NotFoundError` |
| `Find[T](ctx, id)` | `id` 列等于 `id` 的行，类型为 `T`。没有行时返回 `*db.NotFoundError` |
| `Sole[T](ctx)` | 唯一匹配的行，类型为 `T`。没有行时返回 `*db.NotFoundError`，有多行时返回 `*db.MultipleRowsError` |
| `Value[V](ctx, column)` | 第一行的某一列。没有行时返回 `*db.NotFoundError` |
| `Pluck[V](ctx, column)` | 所有行的某一列，类型为 `[]V` |
| `Exists(ctx)` | 是否有任何行匹配 |

例如，你可以读取某个用户的邮箱地址，或者精选文章的标题：

```go
email, err := db.Table("users").WhereEq("name", "Taylor").Value[string](ctx, "email")

titles, err := db.Table("posts").WhereEq("featured", true).Pluck[string](ctx, "title")
```

对于可能为 `NULL` 的列，读取为指针，比如 `Value[*string]`，`NULL` 时它为 `nil`。（要扫描到一个已有的指针时，`GetInto`、`FirstInto`、`FindInto` 和 `SoleInto` 接收一个指针作为目标。）

`*db.NotFoundError` 会以 `404` 响应，所以展示单条记录的处理器只需把错误传给 `web.Fail`，不需要自己做检查。传给 `Find` 的应当是 `r.PathInt` 返回的整数，而不是 `r.PathValue` 返回的字符串，因为 PostgreSQL 会拒绝把 `hello` 这样的非数字文本用于整数列，导致请求以 `500` 而不是 `404` 失败：

```go
func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("post")
	if err != nil {
		return web.Fail(err)
	}

	post, err := db.Table("posts").Find[Post](r, id)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

<a name="aggregates"></a>
### 聚合

`Count` 和 `CountDistinct` 返回一个 `int`。`Sum`、`Avg`、`Min` 和 `Max` 以方括号中的类型返回该列的聚合值：

```go
users, err := db.Table("users").Count(ctx)

votes, err := db.Table("posts").WhereEq("user_id", 42).Sum[int64](ctx, "votes")

rating, err := db.Table("reviews").Avg[*float64](ctx, "stars")

buyers, err := db.Table("orders").WhereMonth("created_at", "=", 11).CountDistinct(ctx, "user_id")
```

没有匹配的行时，`Sum` 返回 `0`，但 `Avg`、`Min` 和 `Max` 读到的是 `NULL`。如果查询可能匹配不到任何行，就从这些方法中读取指针（例如 `Max[*int64]`），`NULL` 时它为 `nil`。

对 `decimal` 列（比如订单总额）求和时，把结果读入 [`numeric.Decimal`](/go/docs/database#dates-times-and-decimals)，它能保留 `float64` 会舍入掉的每一位数字：

```go
import "go.laravel.com/numeric"

revenue, err := db.Table("orders").WhereEq("status", "paid").Sum[numeric.Decimal](ctx, "total")
```

<a name="chunking-and-streaming"></a>
### 分块与流式读取

需要处理成千上万行数据时，你不会希望把它们一次性全部放进内存。`ChunkByID` 返回一个按页遍历行的迭代器，行按一个整数键列排序。每一页都从上一页的最后一个键之后开始，所以循环中可以更新或删除读到的行。在方括号中给出行的类型：

```go
type User struct {
	ID    int64
	Email string
}

inactive := db.Table("users").WhereEq("active", false)

for users, err := range inactive.ChunkByID[User](ctx, 100, "id") {
	if err != nil {
		return err
	}

	ids := make([]int64, len(users))
	for i, user := range users {
		ids[i] = user.ID
	}

	_, err = db.Table("users").
		WhereIn("id", ids).
		Update(ctx, db.Values{"archived": true})
	if err != nil {
		return err
	}
}
```

要从大到小遍历键，使用 `ChunkByIDDesc`。`LazyByID` 和 `LazyByIDDesc` 接收相同的参数，每次产出一行，但仍然是一次查询一页：

```go
for user, err := range db.Table("users").LazyByIDDesc[User](ctx, 500, "id") {
	if err != nil {
		return err
	}

	fmt.Println(user.ID, user.Email)
}
```

`Chunk(ctx, size)` 则用 limit 和 offset 来分页，所以查询需要带有 `OrderBy`。只有当循环不会改变哪些行匹配时才使用它。`Cursor` 会流式读取一次查询的所有行，并一直占用它的连接直到循环结束。在事务内部，游标循环中的查询会以 `db.ErrCursorOpen` 失败，所以当循环需要写入时，先用 `Get` 把行读出来。

<a name="select-statements"></a>
## Select 语句

你并不总是想选择数据表的所有列。使用 `Select` 指定你需要的列（可以带上可选的 `as` 别名），使用 `Distinct` 只返回不重复的行。每次调用 `Select` 都会在查询已读取的列之上追加：

```go
type author struct {
	ID     int64
	Author string
}
authors, err := db.Table("users").Select("id", "users.name as author").Get[author](ctx)

roles, err := db.Table("users").Distinct().Pluck[string](ctx, "role")
```

Laravel 会给你传给 `Select` 的每个名称加上引号，所以 `Select("count(*)")` 读取的是一个名为 `count(*)` 的列。要选择一个表达式，使用 `SelectRaw`：

```go
type userTotal struct {
	UserID        int64
	LifetimeTotal int64
}
totals, err := db.Table("orders").
	Select("user_id").
	SelectRaw("sum(total) as lifetime_total").
	GroupBy("user_id").
	Get[userTotal](ctx)
```

> [!WARNING]
> 虽然 Laravel 会给每个表名和列名加上引号以防止 SQL 注入，但把不可信的请求输入作为列名传入，仍然可能暴露用户本不应读取或用于排序的列。在把用户提供的列名传给查询之前，务必先用明确的白名单对它进行验证。

<a name="conditions"></a>
## 条件

<a name="comparing-columns-and-values"></a>
### 比较列与值

常见的比较可以使用运算符辅助方法；想要显式传入运算符时，使用 `Where`：

```go
db.Table("users").WhereEq("active", true).WhereGe("votes", 100)

db.Table("users").Where("votes", ">=", 100)
```

| 辅助方法 | `Or` 辅助方法 | 运算符 | SQL |
| --- | --- | --- | --- |
| `WhereEq(column, value)` | `OrWhereEq` | `=` | `=` |
| `WhereNe(column, value)` | `OrWhereNe` | `<>`, `!=` | `<>` |
| `WhereLt(column, value)` | `OrWhereLt` | `<` | `<` |
| `WhereLe(column, value)` | `OrWhereLe` | `<=` | `<=` |
| `WhereGt(column, value)` | `OrWhereGt` | `>` | `>` |
| `WhereGe(column, value)` | `OrWhereGe` | `>=` | `>=` |
| `Where(column, "like", value)` | `OrWhere` | `like`, `not like` | `like`, `not like` |

使用其他任何运算符的查询会在执行时失败，所以来自变量的运算符无法注入 SQL。

`Where` 的值始终是一个绑定参数，所以那里的字符串永远不会被当作列名。要比较同一行的两个列（例如创建之后被编辑过的文章），使用 `WhereColumn`：

```go
db.Table("posts").WhereColumn("updated_at", ">", "created_at")
```

`like` 运算符在 MySQL 和 SQLite 上不区分大小写，但在 PostgreSQL 上区分，在那里 `T%` 不会匹配 `taylor`。要让模式在所有数据库上表现一致，使用 `WhereLike`，它的最后一个参数指明是否区分大小写。搜索框通常不区分大小写，而优惠码可能需要区分，这样 `SUMMER25` 和 `summer25` 就是两个不同的优惠码：

```go
db.Table("users").WhereLike("name", "%taylor%", false)
db.Table("coupons").WhereLike("code", "SUMMER%", true)
```

`WhereNotLike` 接收相同的参数，保留不匹配的行。`OrWhereLike` 和 `OrWhereNotLike` 用 `or` 连接它们的条件。

`WhereNull` 检查 `NULL`，`WhereNotNull` 检查 `IS NOT NULL`。与 `nil` 比较，比如 `Where("deleted_at", "=", nil)`，同样会生成 `is null`：

```go
db.Table("users").WhereNotNull("email_verified_at")
```

在 SQL 中，`Where("team_id", "<>", 2)` 会漏掉 `team_id` 为 `NULL` 的行。想要包含这些行时，使用 `WhereDistinctFrom`，它把 `NULL` 当作一个独立的值。`WhereNotDistinctFrom` 与它相反，是一种 `NULL` 与 `NULL` 相匹配的相等比较：

```go
var teamID *int64 // 没有团队的用户为 nil

db.Table("users").WhereDistinctFrom("team_id", 2)
db.Table("users").WhereNotDistinctFrom("team_id", teamID)
```

对于没有对应方法的数据库特有运算符，比如 PostgreSQL 的正则运算符（`~*`），用 [`WhereRaw`](#raw-expressions) 编写条件：

```go
db.Table("users").WhereRaw("email ~* ?", pattern)
```

<a name="combining-conditions"></a>
### 组合条件

每个 `Where` 添加一个用 `and` 连接的条件，`OrWhere` 添加一个用 `or` 连接的条件。它们的分组方式与 SQL 一致，即 `and` 优先于 `or`，所以 `Where(a).OrWhere(b).Where(c)` 会按 `a or (b and c)` 求值。要自己给条件分组，把一个函数传给 `WhereGroup`，它会把该函数添加的条件用括号括起来：

```go
posts := db.Table("posts").
	WhereNotNull("published_at").
	WhereGroup(func(q *db.Query) *db.Query {
		return q.WhereEq("featured", true).OrWhereGe("votes", 50)
	})
```

```sql
select * from "posts" where "published_at" is not null and ("featured" = $1 or "votes" >= $2)
```

`OrWhereGroup` 用 `or` 连接它的分组。当查询在 `OrWhere` 之外还有其他条件时，把 `OrWhere` 放进一个分组里，这样之后由某个共享函数添加的条件仍然会作用于每一行。

<a name="lists-and-ranges"></a>
### 列表与范围

`WhereIn` 保留值在某个切片中的行，`WhereNotIn` 保留值不在其中的行。空切片在 `WhereIn` 中不匹配任何行，在 `WhereNotIn` 中匹配所有行：

```go
ids := []int64{3, 7, 42}

db.Table("users").WhereIn("id", ids)
db.Table("posts").WhereNotIn("status", []string{"draft", "archived"})
```

`WhereBetween` 保留值在某个闭区间内的行：

```go
db.Table("users").WhereBetween("votes", 1, 100)
```

<a name="subqueries-and-exists"></a>
### 子查询与 exists

你可以把另一个查询传给 `WhereIn` 和 `WhereNotIn`，按子查询的结果进行筛选，也可以把它作为 `Where` 中的值，与子查询的单个值比较。用 `db.Table` 构建子查询，但不要调用执行它的方法：

```go
following := db.Table("follows").Select("followed_id").WhereEq("follower_id", 42)

feed := db.Table("posts").WhereIn("user_id", following)

largest := db.Table("orders").SelectRaw("max(total)")

biggestOrders := db.Table("orders").WhereEq("total", largest)
```

想把子查询放在比较的左侧时，使用 `WhereSub`。子查询通过 `WhereColumn`，用表名来引用外层查询的列。例如，下面这个查询获取所有套餐名为 `"Pro"` 的用户：

```go
plan := db.Table("plans").Select("name").WhereColumn("plans.id", "=", "users.plan_id")

proUsers := db.Table("users").WhereSub(plan, "=", "Pro")
```

要把子查询的值作为一列选出来，使用带别名的 `SelectSub`。例如，下面这个查询选出每个用户的名字，以及他们的文章总数（作为 `posts_count`）：

```go
posts := db.Table("posts").SelectRaw("count(*)").WhereColumn("posts.user_id", "=", "users.id")

type author struct {
	Name       string
	PostsCount int64
}
authors, err := db.Table("users").Select("name").SelectSub(posts, "posts_count").Get[author](ctx)
```

要按子查询的值对行排序，使用 `OrderBySub` 或 `OrderBySubDesc`。例如，下面这个查询按最近一次登录时间列出用户，最后登录的用户排在最前：

```go
lastLogin := db.Table("logins").
	SelectRaw("max(created_at)").
	WhereColumn("logins.user_id", "=", "users.id")

users := db.Table("users").OrderBySubDesc(lastLogin)
```

`WhereExists` 匹配那些让子查询至少返回一行的行，`WhereNotExists` 匹配其余的行。例如，下面这个查询获取所有至少下过一笔订单的用户：

```go
orders := db.Table("orders").WhereColumn("orders.user_id", "=", "users.id")

customers := db.Table("users").WhereExists(orders)
```

<a name="json-columns"></a>
### JSON 列

在列名中使用 `->` 读取 JSON 列的内部，使用 `[n]` 读取数组元素。带路径的列可以用于 `Where`、`WhereIn`、`WhereNull`、`Select`、`OrderBy`、`GroupBy` 以及各种聚合：

```go
db.Table("users").WhereEq("options->language", "en")
db.Table("users").WhereEq("options->languages[0]", "en")
db.Table("users").WhereEq("options->notifications->mentions", true)
```

比较时要使用文档中保存的类型：JSON 数字用数字，JSON 字符串用字符串。在 SQLite 上，`WhereEq("options->size", "3")` 不会匹配 `{"size": 3}`。

你还可以查询 JSON 数组和对象的键。`WhereJSONContains` 保留数组中包含某个值（或某个切片的所有值）的行，`WhereJSONDoesntContain` 保留其余的行。`WhereJSONContainsKey` 保留文档中存在某个键的行，即使该键保存的是 `null`，`WhereJSONDoesntContainKey` 保留其余的行。`WhereJSONLength` 比较数组的长度：

```go
db.Table("users").WhereJSONContains("options->languages", "en")
db.Table("users").WhereJSONContains("options->languages", []string{"en", "de"})
db.Table("users").WhereJSONDoesntContainKey("options->theme")
db.Table("users").WhereJSONLength("options->languages", ">", 1)
```

被选出的 JSON 路径如果保存的是文本，会扫描为 `string`。要把路径扫描到结构体字段中，给它起一个与字段匹配的别名：

```go
type userLanguage struct {
	Name     string
	Language string
}
users, err := db.Table("users").Select("name", "options->language as language").Get[userLanguage](ctx)
```

<a name="dates"></a>
### 日期

你可以用 `WhereDate`、`WhereTime`、`WhereYear`、`WhereMonth` 或 `WhereDay` 比较日期时间列的某一部分。`WhereDate` 和 `WhereTime` 接收文本或 `time.Time`：

```go
db.Table("orders").WhereDate("created_at", "=", "2026-10-31")
db.Table("orders").WhereYear("created_at", "=", 2026)
```

这些子句会把列包在一个函数中，所以数据库无法使用该列上的索引。在大表上，请改为用范围来比较该列，比如 `WhereBetween("created_at", start, end)`。

许多日期条件是与当前时间比较的：例如逾期的发票，或者今天下的订单。`WherePast` 和 `WhereFuture` 把列与现在比较。`WhereToday`、`WhereBeforeToday` 和 `WhereAfterToday` 把列的日期与今天的日期比较：

```go
db.Table("invoices").WherePast("due_at").WhereNull("paid_at")
db.Table("orders").WhereToday("created_at")
db.Table("events").WhereAfterToday("starts_at")
```

要把当前时刻也包含进来，使用 `WhereNowOrPast`、`WhereNowOrFuture`、`WhereTodayOrBefore` 或 `WhereTodayOrAfter`。日期列为 `NULL` 的行不匹配这些条件中的任何一个。

这些条件会在查询执行时从上下文中以 UTC 读取 Laravel 的时钟。当你需要某个用户所在时区的“今天”时，请改为查询他们那一天的开始与结束之间的范围：

```go
chicago, err := time.LoadLocation("America/Chicago")
if err != nil {
	return err
}

start := date.TodayIn(ctx, chicago).In(chicago)
end := start.AddDate(0, 0, 1)

db.Table("orders").WhereGe("created_at", start).WhereLt("created_at", end)
```

<a name="full-text-search"></a>
### 全文搜索

`like` 条件在大文本列上会变慢，而且无法对匹配结果排名。对于文章或帖子的搜索框，请改用全文搜索。`db.FullText` 描述一次搜索，它匹配的是列中以单词形式（而不是精确子串）包含搜索词的行。它可以在 PostgreSQL、MySQL 和 MariaDB 上运行。用 `WhereFullText` 按搜索筛选并不会对结果排序，所以如果想让最相关的匹配排在最前，把同一个搜索传给 `OrderByRelevance`：

```go
func Search(r *web.Request) *web.Response {
	var params struct {
		Q string `json:"q"`
	}
	if err := r.QueryInto(&params); err != nil {
		return web.Fail(err)
	}

	search := db.FullText{Columns: []string{"title", "body"}, Terms: params.Q}

	posts, err := db.Table("posts").
		WhereFullText(search).
		OrderByRelevance(search).
		Limit(10).
		Get[Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

这些列需要一个恰好建立在被搜索列上的全文索引。在迁移中用 [`table.FullText`](/go/docs/schema#creating-indexes) 创建它，例如 `table.FullText("title", "body")`。

你可以用 `db.FullText` 的 `Mode` 字段自定义数据库解析搜索词的方式，并用它的 `Language` 字段设置 PostgreSQL 的文本搜索配置，除非你另行设置，否则它是 `english`：

```go
search := db.FullText{
	Columns:  []string{"title", "body"},
	Terms:    `"query builder" -legacy`,
	Mode:     db.WebSearch,
	Language: "english",
}
```

| 模式 | 数据库 | 说明 |
| --- | --- | --- |
| `db.NaturalLanguage` | PostgreSQL、MySQL、MariaDB | 默认模式。PostgreSQL 匹配包含所有单词的行，而 MySQL 和 MariaDB 匹配包含其中任意一个单词的行 |
| `db.WebSearch` | PostgreSQL | 搜索引擎语法：用引号表示短语，支持 `or`，用 `-` 排除某个单词 |
| `db.Phrase` | PostgreSQL | 匹配按顺序紧邻出现的单词 |
| `db.Boolean` | MySQL、MariaDB | 布尔模式：必须出现的单词前加 `+`，要排除的单词前加 `-`，前缀后加 `*` |
| `db.Expanded` | MySQL、MariaDB | 用最佳匹配中的单词扩展搜索 |

使用了其他数据库的模式的查询会在执行时失败。PostgreSQL 会对单词做词干提取，所以 “running” 能找到 “run”。MySQL 不会，所以要匹配单词的开头，请在 `db.Boolean` 模式下搜索 `run*`。

MySQL 和 MariaDB 无法搜索尚未提交的行，而测试中的行永远不会提交，所以如果测试自己插入要搜索的行，就什么也搜不到。请在填充器（seeder）中插入它们，并让测试用 [`laraveltest.SeedOnce`](/go/docs/testing#seeding-the-database) 运行这个填充器，它的行是会提交的。

> [!WARNING]
> `db.Boolean` 模式遇到 `taylor@example.com` 或 `C++` 这样的普通输入时会因语法错误而失败。只把它用于应用自己编写的搜索词。对于来自搜索框的文本，在 MySQL 上使用默认模式，在 PostgreSQL 上使用 `db.WebSearch`。

<a name="vector-similarity"></a>
### 向量相似度

向量搜索按含义而不是精确的单词匹配来查找行。为每一行存储一个向量嵌入（例如由 AI 模型返回的嵌入），然后查询与目标嵌入最接近的行。向量查询可以在安装了 [pgvector](https://github.com/pgvector/pgvector) 扩展的 PostgreSQL 上以及 MariaDB 11.7 或更高版本上运行。用 [`table.Vector`](/go/docs/schema#vector-columns) 创建这种列。

要存储一个嵌入，用 `db.Vector` 包装它，`db.Vector` 是一个 `[]float32`：

```go
// 你的 AI 服务商为文档文本返回的嵌入...
embedding := []float32{0.12, -0.53, 0.88}

err := db.Table("documents").Insert(ctx, db.Values{
	"title":     "Napa Valley wineries",
	"embedding": db.Vector(embedding),
})
```

`WhereVectorSimilarTo(column, embedding, minSimilarity)` 筛选出与该嵌入的相似度至少为 `minSimilarity` 的行，并把最接近的匹配排在最前。相似度分数的范围是 0 到 1，其中 1 表示完全匹配：

```go
type Document struct {
	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Embedding db.Vector `json:"-"`
}

documents, err := db.Table("documents").
	WhereVectorSimilarTo("embedding", embedding, 0.4).
	Limit(10).
	Get[Document](ctx)
```

用于搜索的嵌入必须与该列有相同的维度数。要查找最接近的行而不论相似度高低，比如与读者正在查看的文档最近的五篇文档，使用带 limit 的 `OrderByVectorDistance("embedding", document.Embedding)`。已存储的向量会扫描到 `db.Vector` 字段中，你可以把它原样传给这两个方法中的任意一个。

<a name="ordering-grouping-limit-and-offset"></a>
## 排序、分组、limit 与 offset

`OrderBy` 按某一列对查询结果升序排序，`OrderByDesc` 则降序排序。你可以链式调用多次，按多个列排序：

```go
db.Table("users").OrderByDesc("created_at").OrderBy("name")
```

`Latest` 和 `Oldest` 按日期列排序，分别是最新的在前或最旧的在前，这能覆盖大多数信息流和活动日志的需求：

```go
db.Table("logins").Latest("created_at").Limit(10)
```

请按不可能为 `NULL` 的列（比如 `created_at`）排序，因为各个数据库对 `NULL` 排在哪里并不一致。

要按你选定的值的顺序对行排序（例如按客服团队处理的先后顺序排列工单状态），使用 `InOrderOf`。值不在列表中的行排在最后：

```go
db.Table("tickets").InOrderOf("status", "escalated", "open", "pending").OrderBy("id")
```

你可以用 `InRandomOrder` 让行随机排序。要从一个被复用的查询（比如共享的信息流查询）中移除排序，调用 `Reorder`，它之后的 `OrderBy` 调用会开始一个新的排序：

```go
quote, err := db.Table("quotes").InRandomOrder().Value[string](ctx, "body")

newest := db.Table("posts").Latest("created_at")
byTitle := newest.Reorder().OrderBy("title")
```

要按请求中给出的方向排序（比如 `?direction=desc`），用 `db.ParseDirection` 解析它，再传给 `OrderByDirection`。它接受任意大小写的 `asc` 和 `desc`，其他任何值都是错误，会以 `400` 响应：

```go
var params struct {
	Direction string `json:"direction"`
}
if err := r.QueryInto(&params); err != nil {
	return web.Fail(err)
}

direction, err := db.ParseDirection(cmp.Or(params.Direction, "asc"))
if err != nil {
	return web.Fail(err)
}

posts := db.Table("posts").OrderByDirection("title", direction)
```

`GroupBy` 和 `Having` 方法对查询结果分组，并筛选分组后的结果。在 `Having` 中要重复写出聚合表达式，而不是引用它的别名，因为 PostgreSQL 不允许在 `having` 子句中使用列别名。`OrHaving` 用 `or` 连接条件，`HavingRaw` 则接收任何其他表达式：

```go
type authorCount struct {
	UserID int64
	Posts  int64
}
authors, err := db.Table("posts").
	Select("user_id").
	SelectRaw("count(*) as posts").
	GroupBy("user_id").
	Having("count(*)", ">", 10).
	Get[authorCount](ctx)
```

你可以用 `Limit` 和 `Offset` 限制返回的行数，或者跳过指定数量的行。`ForPage(page, perPage)` 方法使用从 1 开始的页码同时设置这两者：

```go
db.Table("users").OrderBy("id").ForPage(3, 15) // limit 15 offset 30
```

列出文章的页面常常会显示每篇文章最新的几条评论。`Limit(3)` 只会给你总共三条评论，所以要加上 `LimitPer("post_id")`，把这个限制改为作用于每篇文章的评论。当你通过模型关联加载评论时，带 limit 的[约束预加载](/go/docs/model-relationships#constraining-eager-loads)会替你完成这件事：

```go
newest := db.Table("comments").
	WhereIn("post_id", postIDs).
	Latest("created_at").
	Limit(3).
	LimitPer("post_id")
```

要从请求中读取当前页并自动生成分页链接，请改用 `Paginate`。要了解更多，请查看[分页](/go/docs/pagination)指南。

<a name="conditional-clauses"></a>
## 条件子句

有时你希望查询子句只在满足某个条件时才生效，比如按传入请求中的可选参数进行筛选。`When` 只在它的条件为真时才应用函数中的子句。例如，下面这个处理器按查询字符串中的任意筛选项搜索文章，当请求不带任何筛选项时则列出所有文章：

```go
func Search(r *web.Request) *web.Response {
	var filters struct {
		Title  string `json:"title"`
		Author int    `json:"author"`
	}
	if err := r.QueryInto(&filters); err != nil {
		return web.Fail(err)
	}

	posts, err := db.Table("posts").
		When(filters.Title != "", func(q *db.Query) *db.Query {
			return q.WhereLike("title", "%"+filters.Title+"%", false)
		}).
		When(filters.Author != 0, func(q *db.Query) *db.Query {
			return q.WhereEq("user_id", filters.Author)
		}).
		Latest("created_at").
		Get[Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

当多个查询共用相同的约束时，把它们提取到一个接收并返回 `*db.Query` 的函数中，并用 `Scope` 应用它：

```go
func published(q *db.Query) *db.Query {
	return q.WhereEq("status", "published").WhereNotNull("published_at")
}

posts := db.Table("posts").Scope(published).Latest("published_at").Limit(10)
count, err := db.Table("posts").Scope(published).WhereEq("user_id", 42).Count(ctx)
```

<a name="joins"></a>
## 连接（Join）

你可以用 `Join`、`LeftJoin` 和 `RightJoin` 把其他表连接到查询中。每个方法都接收一个表名（可以带别名），以及用某个运算符进行比较的两个列。在连接查询中，要用表名来限定每个列（例如 `o.id`），并把左连接的列扫描到指针字段中，因为没有匹配的行时它们为 `NULL`：

```go
type orderLine struct {
	ID       int64
	Email    string
	Refunded *int64
}
lines, err := db.Table("orders as o").
	Join("users as u", "u.id", "=", "o.user_id").
	LeftJoin("refunds as r", "r.order_id", "=", "o.id").
	Select("o.id", "u.email", "r.amount as refunded").
	Get[orderLine](ctx)
```

当连接需要多个条件时（比如只匹配已批准的退款），使用 `JoinOn`、`LeftJoinOn` 或 `RightJoinOn`。你传入的函数负责添加连接的条件，列之间的比较用 `WhereColumn`，与值的比较用其他 `Where` 方法：

```go
refunds := db.Table("orders as o").
	LeftJoinOn("refunds as r", func(q *db.Query) *db.Query {
		return q.WhereColumn("r.order_id", "=", "o.id").WhereEq("r.status", "approved")
	}).
	Select("o.id", "r.amount as refunded")
```

要得到没有连接条件的笛卡尔积，使用 `CrossJoin`：

```go
variants := db.Table("sizes").CrossJoin("colors")
```

你还可以用 `JoinSub` 或 `LeftJoinSub` 连接一个子查询，并给它一个别名。例如，下面这个查询把每个用户与他们最近一篇文章的时间戳连接起来：

```go
latest := db.Table("posts").
	Select("user_id").
	SelectRaw("max(created_at) as last_posted_at").
	GroupBy("user_id")

authors := db.Table("users").
	JoinSub(latest, "latest", "latest.user_id", "=", "users.id").
	Select("users.name", "latest.last_posted_at")
```

你也可以把一个子查询和一个别名传给 `db.TableSub`，直接从派生表中查询，例如找出累计消费超过 1,000 的客户：

```go
totals := db.Table("orders").Select("user_id").SelectRaw("sum(total) as spent").GroupBy("user_id")

bigSpenders, err := db.TableSub(totals, "totals").WhereGt("spent", 1000).Pluck[int64](ctx, "user_id")
```

<a name="unions"></a>
## 联合（Union）

你可以用 `Union`（去除重复行）或 `UnionAll`（保留所有行）把两个或多个查询的结果合并起来。这些查询选择的列数必须相同。第一个查询的排序、limit 和 offset 作用于合并后的结果集，`Count`、`Exists` 以及[分页器](/go/docs/pagination)统计的也是合并后的行：

```go
noFirstName := db.Table("users").Select("id", "email").WhereNull("first_name")

type userEmail struct {
	ID    int64
	Email string
}
users, err := db.Table("users").
	Select("id", "email").
	WhereNull("last_name").
	Union(noFirstName).
	OrderBy("id").
	Get[userEmail](ctx)
```

<a name="raw-expressions"></a>
## 原生表达式

有时你需要插入一个查询构造器没有直接建模的 SQL 表达式，比如窗口函数或自定义的算术运算。原生方法会把你的 SQL 嵌入查询中，并为每个 `?` 绑定一个值，和[原生查询](/go/docs/database#binding-values)一样。要绑定一个列表，用 [`db.In`](/go/docs/database#binding-values) 传入它：

| 方法 | 添加的内容 |
| --- | --- |
| `SelectRaw(sql, args...)` | 一个被选择的列 |
| `WhereRaw(sql, args...)`, `OrWhereRaw(sql, args...)` | 一个条件，带括号 |
| `HavingRaw(sql, args...)` | 一个针对分组的条件 |
| `OrderByRaw(sql, args...)` | 一个排序 |

```go
multiplier, minimum := 1.5, 1000
seasons := []int{2025, 2026}

type rankedPlayer struct {
	Name     string
	Position int64
}
ranked, err := db.Table("players").
	Select("name").
	SelectRaw("rank() over (order by score desc) as position").
	WhereRaw("score * ? > ?", multiplier, minimum).
	WhereRaw("season in (?)", db.In(seasons)).
	OrderByRaw("score * ? desc", multiplier).
	Get[rankedPlayer](ctx)
```

要在本该放值的位置使用表达式（例如赞成票数超过反对票数两倍的文章），用 `db.Raw` 包装它。`db.Raw` 可以作为 `Where`、insert 或 update 中的值：

```go
db.Table("posts").WhereGt("votes", db.Raw("downvotes * ?", 2))
```

> [!WARNING]
> Laravel 会把原生表达式的 SQL 原封不动地嵌入查询。请把输入作为 `?` 的参数传入，绝不要用用户输入拼接 SQL 字符串。

<a name="inserts"></a>
## 插入

下面的写入方法通过 `db.Table` 直接操作数据表。如果你使用的是模型，请改用 [`model.Create`](/go/docs/models#creating-models)，这样 Laravel 会替你设置模型的时间戳。查询构造器不会设置 `created_at` 这样的时间戳列，所以你需要自己提供它们。

使用 `Insert` 和一个从列名到值的 `db.Values` map，向表中插入一个新行：

```go
err := db.Table("users").Insert(ctx, db.Values{
	"name":  "Taylor",
	"email": "taylor@example.com",
	"votes": 0,
})
```

要用一条语句插入多行，传入多个指定了相同列的 `db.Values`。当这些行来自一个切片时，用 `...` 传入它：

```go
emails := []string{"taylor@example.com", "abigail@example.com", "jess@example.com"}

rows := make([]db.Values, len(emails))
for i, email := range emails {
	rows[i] = db.Values{"email": email, "subscribed": true}
}

err := db.Table("subscribers").Insert(ctx, rows...)
```

由于每个值都作为绑定参数发送，非常大的批量插入可能触及数据库的参数数量上限。对于大型导入，用 `slices.Chunk(rows, 1000)` 把行分块，并为每一块单独执行一次 `Insert`。

如果表有自增 ID，使用 `InsertGetID` 插入一行并取回它生成的 `id`，例如用来重定向到新行的页面。在 MySQL 和 MariaDB 上，`id` 必须是该表的自增列：

```go
func Store(r *web.Request) *web.Response {
	var form struct {
		Title string `json:"title"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}

	now := date.Now(r)

	id, err := db.Table("posts").InsertGetID(r, db.Values{
		"title":      form.Title,
		"created_at": now,
		"updated_at": now,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", "post", id)
}
```

在你的应用中，插入之前要先[验证](/go/docs/validation)输入。

要静默跳过会违反唯一索引的行，使用 `InsertOrIgnore`。它返回实际插入的行数：

```go
inserted, err := db.Table("users").InsertOrIgnore(ctx,
	db.Values{"id": 1, "email": "taylor@example.com"},
	db.Values{"id": 2, "email": "abigail@example.com"},
)
```

要直接用另一个查询的结果插入行，使用 `InsertUsing`。它按子查询所选列的顺序填充你指定的列，并返回插入的行数：

```go
inactive := db.Table("users").Select("id", "email").WhereEq("active", false)

archived, err := db.Table("archived_users").InsertUsing(ctx, []string{"user_id", "email"}, inactive)
```

<a name="upserts"></a>
### Upsert

`Upsert` 方法会插入尚不存在的行，并更新已经存在的匹配行。上下文之后的第一个参数提供要插入的行，第二个参数列出用于识别现有记录的唯一列，第三个参数列出找到匹配行时要更新的列：

```go
_, err := db.Table("flights").Upsert(ctx,
	[]db.Values{
		{"departure": "Oakland", "destination": "San Diego", "price": 99},
		{"departure": "Chicago", "destination": "New York", "price": 150},
	},
	[]string{"departure", "destination"},
	[]string{"price"},
)
```

用于识别的列必须有唯一索引。把最后一个参数传为 `nil`，可以更新除这些列之外的所有列。

当你需要根据现有的行计算更新后的值，而不是直接替换它们时，使用 `UpsertSet`，它接收要设置的值而不是列的列表，并用 `db.Excluded(column)` 引用传入的值。要用表名限定现有的列，这样 PostgreSQL 才能把它们与传入的值区分开。例如，下面这个 upsert 会在路径已存在时增加页面的浏览次数：

```go
_, err := db.Table("page_views").UpsertSet(ctx,
	[]db.Values{{"path": "/", "views": 1}},
	[]string{"path"},
	db.Values{"views": db.Raw("page_views.views + ?", db.Excluded("views"))},
)
```

<a name="updates"></a>
## 更新

使用 `Update` 和 `db.Values` 修改符合查询约束的行。它返回匹配的行数，每个值可以是一个 Go 值、一个 `db.Raw` 表达式，或者一个 [`validation.Sometimes`](/go/docs/validation#fields-a-request-may-leave-out) 字段（存在时写入该值，不存在时忽略该列）：

```go
_, err := db.Table("users").
	WhereEq("id", 1).
	Update(ctx, db.Values{"votes": db.Raw("votes + ?", 1), "name": "Taylor"})
```

对于更新计数器或余额这类数值列，查询构造器提供了 `Increment` 和 `Decrement`。对于金额和其他精确数值，传入一个 `numeric.Decimal`：

```go
_, err := db.Table("users").WhereEq("id", 1).Increment(ctx, "votes", 5)

_, err = db.Table("accounts").WhereEq("id", 42).Decrement(ctx, "balance", numeric.MustParse("25.00"))
```

要更新 JSON 列内的单个字段而不覆盖文档的其余部分，在列的键中使用 `->` 语法：

```go
_, err := db.Table("users").WhereEq("id", 1).Update(ctx, db.Values{"options->theme": "dark"})
```

如果你想更新一条已有的记录，或者在没有匹配记录时插入它，使用 `UpdateOrInsert`。第一个 `db.Values` 参数定义用于定位现有行的属性，第二个参数提供要更新或插入的值：

```go
err := db.Table("users").UpdateOrInsert(ctx,
	db.Values{"email": "taylor@example.com"},
	db.Values{"name": "Taylor", "votes": 2},
)
```

由于 `UpdateOrInsert` 在写入之前先检查是否有匹配的行，两个并发的请求可能都执行插入。需要原子的冲突处理时，请优先使用 [`Upsert`](#upserts)。

表级的更新和删除不能包含连接、分组、排序或 limit，否则会返回错误。如果需要用这些子句来约束一次写入，请改为通过子查询筛选，比如 `WhereIn("id", db.Table(...))`。

<a name="deletes"></a>
## 删除

使用 `Delete` 移除符合查询约束的行。它返回被删除的行数。要移除表中的所有行并重置它的自增计数器，调用 `Truncate`：

```go
_, err := db.Table("users").WhereLt("votes", 10).Delete(ctx)

err = db.Table("sessions").Truncate(ctx)
```

在 PostgreSQL 和 MySQL 上，如果某张表被另一张表的外键引用，对它执行 `Truncate` 会失败，所以请改用 `Delete` 清空这样的表。

<a name="connections-and-transactions"></a>
## 连接与事务

查询会在默认数据库连接上执行，除非上下文选择了另一个已配置的连接。使用 `db.Connection` 获取一个上下文，其查询在指定名称的连接上执行：

```go
reporting := db.Connection(ctx, "reporting")

signups, err := db.Table("events").WhereEq("kind", "signup").Count(reporting)
```

在 `db.Transaction` 的函数内部，你用该函数的上下文执行的每个查询都在事务中运行，所以所有语句会一起提交或一起回滚：

```go
func Transfer(ctx context.Context, from, to, amount int64) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		_, err := db.Table("accounts").
			WhereEq("id", from).
			Decrement(ctx, "balance", amount)
		if err != nil {
			return err
		}

		_, err = db.Table("accounts").
			WhereEq("id", to).
			Increment(ctx, "balance", amount)
		if err != nil {
			return err
		}

		return db.Table("transfers").Insert(ctx, db.Values{
			"from_id": from,
			"to_id":   to,
			"amount":  amount,
		})
	})
}
```

当连接配置了[读写连接](/go/docs/database#read-and-write-connections)时，读取查询会自动使用副本。要强制某个查询改为从写库读取（例如读取另一个请求刚刚写入的行），把 `db.Writer(r)` 作为它的上下文传入：

```go
order, err := db.Table("orders").Find[Order](db.Writer(r), id)
```

<a name="pessimistic-locking"></a>
### 悲观锁

当两个并发的请求读取并更新同一行（比如账户余额）时，其中一次写入可能悄无声息地覆盖另一次。在事务内部，你可以用 `LockForUpdate` 防止竞态条件，它会阻止其他事务修改或锁定被选中的行，直到你的事务结束；也可以用 `SharedLock`，它允许其他读取，但阻止修改：

```go
var ErrInsufficientFunds = errors.New("the account's balance is too low")

func Withdraw(ctx context.Context, id, amount int64) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		balance, err := db.Table("accounts").
			WhereEq("id", id).
			LockForUpdate().
			Value[int64](ctx, "balance")
		if err != nil {
			return err
		}
		if balance < amount {
			return ErrInsufficientFunds
		}

		_, err = db.Table("accounts").WhereEq("id", id).Decrement(ctx, "balance", amount)

		return err
	})
}
```

加锁查询始终在写库上执行。SQLite 不支持行级锁，所以这两个方法在它上面不起任何作用，但由于它同一时间只允许一个写入者，你可以用 [`db.TransactionWithAttempts`](/go/docs/database#handling-deadlocks) 安全地重试发生争用的事务。

默认情况下，加锁查询会一直等待，直到冲突的锁被释放。调用 `SkipLocked` 可以略过被其他事务锁定的行，这在多个 worker 从同一张共享表中领取任务时很有用；调用 `NoWait` 则会在行被锁定时立即失败。对于这种错误，`db.FailureOf` 返回 `db.LockTimeout`。当查询本身没有加锁时，这两个方法都会以 for update 方式锁定行。在 MySQL 上，这两个方法需要 MySQL 8.0 或更高版本；在 MariaDB 上，需要 MariaDB 10.6 或更高版本：

```go
id, err := db.Table("exports").
	WhereNull("started_at").
	OrderBy("id").
	SkipLocked().
	Value[int64](ctx, "id")
```

<a name="debugging"></a>
## 调试

要在不执行查询的情况下查看它将发送给数据库的 SQL 和绑定值，调用 `ToSQL`：

```go
sql, args, err := db.Table("users").WhereGt("votes", 100).ToSQL(ctx)

// 在 PostgreSQL 上，sql 为：select * from "users" where "votes" > $1
// args 为 []any{100}。
```

要查看应用执行的每个查询，把 `LOG_LEVEL` 设置为 `debug`。要对每个查询做出响应（例如报告慢查询），注册一个[查询监听器](/go/docs/database#listening-for-queries)。
