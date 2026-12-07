# 搜索

- [简介](#introduction)
- [配置](#configuration)
    - [搜索引擎](#search-engines)
    - [创建索引](#creating-indexes)
- [让模型可搜索](#making-models-searchable)
    - [搜索标签](#search-tags)
    - [各引擎的特有行为](#engine-specific-behavior)
    - [为索引命名](#naming-the-index)
    - [选择哪些数据行可被搜索](#choosing-which-rows-are-searchable)
- [执行搜索](#searching)
    - [过滤与排序](#filtering-and-ordering)
    - [加载关联](#loading-relationships)
    - [分页](#pagination)
    - [引擎选项](#engine-options)
- [语义搜索](#semantic-search)
    - [为模型生成嵌入向量](#embedding-your-models)
    - [按语义搜索](#searching-by-meaning)
    - [混合搜索](#hybrid-search)
    - [让引擎生成嵌入向量](#letting-the-engine-embed)
- [保持索引同步](#keeping-the-index-in-sync)
    - [将同步放入队列](#queueing-syncs)
    - [跳过模型事件的写入](#writes-that-skip-model-events)
    - [暂停同步](#pausing-syncing)
    - [导入与清空](#importing-and-flushing)
- [自定义引擎](#custom-engines)
- [测试](#testing)

<a name="introduction"></a>
## 简介

`search` 包可以为你的[模型](/go/docs/models)添加全文搜索和语义搜索。例如，博客可以让读者按标题和正文搜索文章，同时只显示已发布的条目。你在模型上标记搜索应当读取的字段，`search.Query` 就会返回匹配的模型，并且可以像任何模型查询一样进行过滤、排序和分页：

```go
// models/post.go
package models

import "time"

type Post struct {
	ID        int64     `json:"id"`
	UserID    int64     `json:"user_id" search:"filterable"`
	Title     string    `json:"title" search:"text,weight=3"`
	Body      string    `json:"body" search:"fulltext"`
	Published bool      `json:"published" search:"filterable"`
	CreatedAt time.Time `json:"created_at" search:"filterable,sortable"`
	UpdatedAt time.Time `json:"updated_at"`
}
```

然后，处理器把读者的搜索词传给 `search.Query`，以获取匹配的文章：

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	Limit(15).
	Get(r)
```

默认情况下，Laravel 使用 `database` 引擎，它直接在模型的表上执行每次搜索，使用 `like` 条件，并在 PostgreSQL、MySQL 和 MariaDB 上使用数据库的全文索引。由于它不需要额外的服务，也不需要另外保存一份数据副本，所以非常适合作为起点。

当你的应用不再满足于数据库搜索时，比如读者期望搜索能容忍拼写错误，或者某张表有数百万行数据，你可以通过修改环境变量切换到 [Meilisearch](#meilisearch)、[Typesense](#typesense) 或 [Turbopuffer](#turbopuffer)。这些服务为可搜索的数据行维护一份专用索引，当模型发生变化时，Laravel 会让该索引[保持同步](#keeping-the-index-in-sync)。在不同引擎之间，你的模型定义和搜索查询保持不变。

<a name="configuration"></a>
## 配置

在 `bootstrap/app.go` 的 `Searchable` 中列出每个可搜索模型的零值：

```go
// bootstrap/app.go
Searchable: []any{models.Post{}},
```

应用启动时，Laravel 会验证每个已列出模型的搜索标签，如果某个模型没有搜索标签或使用了未知的标签，就会返回错误。

Laravel 从环境变量读取搜索设置。默认值适用于大多数应用：

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `SEARCH_ENGINE` | `database` | 选择搜索引擎：`database`、`meilisearch`、`typesense`、`turbopuffer` 或 `discard`。 |
| `SEARCH_QUEUE` | `false` | 通过[队列任务](#queueing-syncs)执行索引同步，而不是在请求期间执行。 |
| `SEARCH_PREFIX` | 无前缀 | 在每个索引名称和同步锁的键前面加上一段文本（例如 `staging_`），这样共用同一个搜索服务或缓存的应用就不会互相冲突。 |

<a name="search-engines"></a>
### 搜索引擎

`database` 引擎直接搜索 PostgreSQL、MySQL、MariaDB 和 SQLite，不需要额外的环境变量。当你想禁用索引和搜索时（例如，在与生产环境共用数据库的预发布服务器上），设置 `SEARCH_ENGINE=discard`。`discard` 引擎不存储任何内容、不查找任何内容，也不生成任何嵌入向量，所以它永远不会调用你的[嵌入器](#embedding-your-models)。

要使用专用的搜索服务，请在 `.env` 文件中设置 `SEARCH_ENGINE` 以及该服务的凭据。

<a name="meilisearch"></a>
#### Meilisearch

[Meilisearch](https://www.meilisearch.com) 是一个开源搜索引擎，你可以自行托管，也可以在 Meilisearch Cloud 上运行。设置 `SEARCH_ENGINE`、服务器 URL，以及主密钥或 API 密钥：

```ini
SEARCH_ENGINE=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=masterKey
```

`MEILISEARCH_HOST` 默认为 `http://localhost:7700`。对于启动时未设置主密钥的本地服务器，你可以不设置 `MEILISEARCH_KEY`。

<a name="typesense"></a>
#### Typesense

[Typesense](https://typesense.org) 是一个开源搜索引擎，你可以自行托管，也可以在 Typesense Cloud 上运行。设置 `SEARCH_ENGINE` 以及服务器的主机、端口、协议和 API 密钥：

```ini
SEARCH_ENGINE=typesense
TYPESENSE_HOST=127.0.0.1
TYPESENSE_PORT=8108
TYPESENSE_PROTOCOL=http
TYPESENSE_API_KEY=xyz
```

`TYPESENSE_HOST` 默认为 `localhost`，`TYPESENSE_PORT` 默认为 `8108`，`TYPESENSE_PROTOCOL` 默认为 `http`。

<a name="turbopuffer"></a>
#### Turbopuffer

[Turbopuffer](https://turbopuffer.com) 是一个构建在对象存储之上的托管搜索引擎。设置 `SEARCH_ENGINE`、API 密钥，如果你的区域不是默认的 `gcp-us-central1`，还要设置区域：

```ini
SEARCH_ENGINE=turbopuffer
TURBOPUFFER_API_KEY=tpuf_your_key
TURBOPUFFER_REGION=gcp-us-central1
```

<a name="creating-indexes"></a>
### 创建索引

专用搜索引擎会记录由[搜索标签](#search-tags)推导出的索引设置，包括哪些字段可搜索、可过滤、可排序。运行 `search:index` 来创建缺失的索引并推送这些设置：

```shell
laravel search:index
```

是否需要预先运行 `search:index` 取决于引擎：

- **Meilisearch** 在过滤、排序或使用嵌入器之前必须运行 `search:index`，因为在这些设置推送之前，Meilisearch 会拒绝过滤和排序。Laravel 会等待设置更新完成，这样部署之后立即执行的搜索就能用上这些设置。
- **Typesense** 会在第一次写入时自动创建缺失的集合，所以只有在向已有集合添加新的带标签字段时，才需要运行 `search:index`。
- **Turbopuffer** 会在每次写入时自动创建命名空间并应用你的 schema，所以你无需先运行 `search:index` 就可以立即开始写入文档（运行它会在下一次写入之前推送 schema 变更）。
- **`database` 和 `discard`** 不保存单独的索引，所以 `search:index` 和 `search:delete-index` 会报告没有需要执行的操作。

Typesense 和 Turbopuffer 都不能更改已有字段的类型，所以在修改带标签字段的 Go 类型之后，请依次运行 `search:delete-index`、`search:index` 和 `search:import` 来重建索引。在没有任何变更时再次运行 `search:index` 是安全的，所以你仍然可以把它放在部署脚本中 `search:import` 之前。

要为特定模型创建或更新索引，传入它们的名称：

```shell
laravel search:index Post
```

搜索一个尚不存在的索引会返回空结果而不是失败，所以在首次导入之前页面仍能正常工作。如果新服务器上的搜索什么都找不到，请检查 `SEARCH_PREFIX` 是否与创建索引时使用的前缀一致。

要删除索引及其所有文档和设置（例如，在用 `SearchIndex` 重命名索引之后），运行 `search:delete-index` 并传入模型名称或索引名称。除非名称已经以 `SEARCH_PREFIX` 开头，否则会自动加上它：

```shell
laravel search:delete-index Post
laravel search:delete-index old_posts
```

当索引不存在时，该命令会提示没有可删除的内容，并且仍然执行成功，所以清理旧索引的部署脚本可以安全地多次运行。

<a name="making-models-searchable"></a>
## 让模型可搜索

要让模型可搜索，给搜索要读取的字段加上 `search` 结构体标签，并在 `bootstrap/app.go` 的 `Searchable` 中列出该模型的零值：

```go
// models/post.go
package models

type Post struct {
	ID        int64  `json:"id"`
	Title     string `json:"title" search:"text"`
	Published bool   `json:"published" search:"filterable"`
}
```

<a name="search-tags"></a>
### 搜索标签

搜索只读取你标记过的字段，所以像 `stripe_customer_id` 这样未标记的列不会进入索引。把字段标记为 `text` 表示它是可搜索的文本。要让某个文本字段中的匹配比另一个字段排名更高（在支持字段权重的引擎上），加上 `weight=N`：

```go
// models/post.go
package models

type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title" search:"text,weight=3"`
	Body  string `json:"body" search:"text"`
}
```

过滤和排序同样需要标签，因为搜索只能按索引记录的字段进行过滤或排序。把字段标记为 `filterable` 可使它在搜索查询中可过滤，标记为 `sortable` 可使它可排序。用逗号组合多个标签（`search:"filterable,sortable"` 或 `search:"text,filterable"`）。

每个搜索标签控制索引如何处理该字段：

| 标签 | 用途 |
| --- | --- |
| `text` | 把字段标记为可搜索的文本。 |
| `weight=N` | 在支持权重的引擎上，让该文本字段中的匹配排名高于权重较低的字段。 |
| `filterable` | 使该字段可用于搜索过滤。 |
| `sortable` | 使该字段可用于对搜索结果排序。 |

文本类标签适用于字符串字段，每个可搜索模型至少需要一个。`filterable` 和 `sortable` 适用于字符串、数字、布尔值、`time.Time` 字段，以及可序列化为文本的类型（比如 `uuid.UUID`）。模型的主键总是会被索引，无需标签即可用于过滤或排序。主键不能被标记用于文本搜索；如果查询内容可能是一个 ID，请改为在处理器中按主键查找该行。

<a name="engine-specific-behavior"></a>
### 各引擎的特有行为

虽然在不同引擎之间你的模型定义和搜索查询保持不变，但每个引擎在匹配文本、索引字段和对结果排序时都有各自的长处和细微差别。在选择或切换引擎时，请留意以下细节。

<a name="database-engine"></a>
#### Database

在 `database` 引擎上，`text` 执行不区分大小写的子串 `like` 匹配（`%terms%`），`weight=N` 会被忽略。为了让数据库查询获得更好的性能或更严格的匹配，你可以使用另外两个文本类标签：

- `prefix` 执行前缀 `like` 匹配（`terms%`），它可以利用普通索引，适合邮箱地址或 slug 这类字段。
- `fulltext` 执行基于单词的全文搜索，并按相关性排名，适合个人简介或文章正文这类长文本。

```go
// models/user.go
package models

type User struct {
	ID    int64  `json:"id"`
	Name  string `json:"name" search:"text"`
	Email string `json:"email" search:"prefix"`
	Bio   string `json:"bio" search:"fulltext"`
}
```

专用引擎把 `prefix` 和 `fulltext` 当作 `text` 处理，因为它们本身已经自动处理了分词、前缀匹配和全文索引。

在 PostgreSQL、MySQL 和 MariaDB 上，`fulltext` 字段需要全文索引。在迁移中用 [`table.FullText`](/go/docs/schema#creating-indexes) 创建它：

```go
table.Text("body")
table.FullText("body")
```

<a name="meilisearch-and-typesense"></a>
#### Meilisearch 与 Typesense

Meilisearch 和 Typesense 匹配的是完整单词和单词前缀，并能容忍拼写错误，而不是匹配任意子串，所以 `onara` 不会匹配“Editorial Carbonara”，而 `otw` 会匹配“Taylor Otwell”。

在 Typesense 上，主键以文本形式存储，所以搜索不能按主键排序，也不能用 `WhereLt`、`WhereLe`、`WhereGt` 或 `WhereGe` 对主键过滤（只能用 `WhereEq`、`WhereNe`、`WhereIn` 和 `WhereNotIn`）。

<a name="turbopuffer-engine"></a>
#### Turbopuffer

Turbopuffer 匹配完整单词，并把搜索词的最后一个单词当作前缀。Turbopuffer 不支持对带搜索词的查询排序，所以除非搜索词为空，否则 `OrderBy`、`Latest` 和 `Oldest` 在该引擎上会返回错误。

<a name="naming-the-index"></a>
### 为索引命名

默认情况下，每个可搜索模型的索引以其表名命名，并在前面加上 `SEARCH_PREFIX`。在 `database` 引擎上，索引就是表本身。如果你想使用不同的索引名称（例如，两个模型共用一张表时），在模型上定义 `SearchIndex` 方法：

```go
func (Post) SearchIndex() string {
	return "articles"
}
```

<a name="choosing-which-rows-are-searchable"></a>
### 选择哪些数据行可被搜索

默认情况下，模型表中的每一行都可被搜索。当只有部分数据行应该出现在搜索结果中时（比如只有已发布的文章，绝不包含草稿），在模型上定义 `SearchIndexed` 方法。它接收模型的查询并缩小其范围。每一次搜索、同步和导入都从它返回的查询出发，所以即使不写 `WhereEq("published", true)`，草稿也绝不会出现：

```go
func (Post) SearchIndexed(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereEq("published", true)
}
```

由于 `SearchIndexed` 使用的是普通的模型查询，它支持任何条件，也支持用 `With` 进行预加载。

<a name="searching"></a>
## 执行搜索

调用 `search.Query` 并传入模型类型和要查找的搜索词，然后用 `Get`、`First`、`Keys`、`Paginate` 或 `SimplePaginate` 这样的终结方法来执行它。默认情况下，结果按相关性排名。例如，下面的处理器用 [`r.Query`](/go/docs/requests#query-string-input) 读取查询参数 `q`，并以 JSON 形式返回匹配的文章：

```go
// handlers/posts/index.go
package posts

import (
	"go.laravel.com/search"
	"go.laravel.com/web"

	"app/models"
)

type PostSearch struct {
	Q string `json:"q"`
}

func Index(r *web.Request) *web.Response {
	params, err := r.Query[PostSearch]()
	if err != nil {
		return web.Fail(err)
	}

	posts, err := search.Query[models.Post](params.Q).Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

除了 `Get`，你还可以只获取最佳匹配、限制结果数量，或者只获取匹配的主键而不加载模型：

```go
post, err := search.Query[models.Post]("carbonara").First(r)

posts, err := search.Query[models.Post]("carbonara").Limit(5).Get(r)

ids, err := search.Query[models.Post]("carbonara").Keys(r)
```

没有任何匹配时，`First` 返回 `*db.NotFoundError`（它会响应 `404`）。要对结果分页，调用 `Paginate` 或 `SimplePaginate`，详见[分页](#pagination)。

<a name="filtering-and-ordering"></a>
### 过滤与排序

搜索接受与模型查询相同的过滤条件。使用 `WhereEq`、`WhereNe`、`WhereLt`、`WhereLe`、`WhereGt` 和 `WhereGe` 把列与某个值比较，使用 `WhereIn` 或 `WhereNotIn` 与一个值切片比较：

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	WhereNe("user_id", user.ID).
	WhereGe("created_at", time.Now().AddDate(0, 0, -30)).
	Limit(20).
	Get(r)
```

默认情况下，结果按相关性排名。如果你的搜索页面允许用户覆盖相关性排名（例如，把匹配的文章按最新优先排序，或把商品按价格排序），调用 `OrderBy`、`OrderByDesc`、`Latest` 或 `Oldest`：

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	Latest("created_at").
	Get(r)
```

外键是最常见的过滤条件之一（例如，在多租户应用中把文档限定在当前团队范围内）。把外键标记为 `search:"filterable"`，并在每次搜索时按它过滤：

```go
type Document struct {
	ID     int64  `json:"id"`
	TeamID int64  `json:"team_id" search:"filterable"`
	Title  string `json:"title" search:"text"`
}

documents, err := search.Query[models.Document](terms).
	WhereEq("team_id", team.ID).
	Paginate(r, r.Page(15))
```

有些过滤条件只在读者提出要求时才生效，比如从搜索框旁边的菜单中选择的分类。把条件和一个添加过滤的函数传给 `When`，它只在条件为真时才调用该函数，这样搜索就能保持为一条链，而不必对变量重新赋值：

```go
type PostSearch struct {
	Q        string `json:"q"`
	Category string `json:"category"`
}

params, err := r.Query[PostSearch]()
if err != nil {
	return web.Fail(err)
}

posts, err := search.Query[models.Post](params.Q).
	WhereEq("published", true).
	When(params.Category != "", func(
		q *search.Builder[models.Post],
	) *search.Builder[models.Post] {
		return q.WhereEq("category", params.Category)
	}).
	Paginate(r, r.Page(15))
```

给每个过滤条件传入与字段类型一致的值，比如 `team_id` 用整数、`published` 用 `bool`、`created_at` 用 `time.Time`。Laravel 会把值原样发送给引擎，只是把 `time.Time` 转换为索引中保存的 Unix 秒数，所以从查询字符串读到的日期或数字要先解析，再用来过滤。

每个 `Where` 方法都会添加一个所有匹配项必须满足的条件。要匹配某个字段的若干值中的任意一个（比如属于两个分类之一的文章），使用 `WhereIn`：

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	WhereIn("category", []string{"go", "rust"}).
	Get(r)
```

搜索只能按主键或标记为 `filterable` 的字段过滤，只能按主键或标记为 `sortable` 的字段排序。

<a name="loading-relationships"></a>
### 加载关联

由于搜索返回的是普通模型，你可以像在模型查询中那样，用 `With` 预加载它们的[关联](/go/docs/model-relationships)：

```go
posts, err := search.Query[models.Post](terms).
	With("user").
	Paginate(r, r.Page(15))
```

要在该模型的每次搜索中都预加载某个关联，在 [`SearchIndexed`](#choosing-which-rows-are-searchable) 中调用 `With`。

<a name="pagination"></a>
### 分页

要对搜索结果分页，调用 `Paginate` 或 `SimplePaginate`。它们返回的正是[分页指南](/go/docs/pagination)中介绍的 `*pagination.Paginator` 和 `*pagination.SimplePaginator` 类型。它们的分页链接会保留请求的整个查询字符串，所以 `/posts?q=carbonara&sort=new` 的第 2 页会链接到 `/posts?q=carbonara&sort=new&page=2`：

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	Paginate(r, r.Page(15))
```

`Paginate` 会统计所有匹配的数据行，以便显示总页数。如果你只需要“上一页”和“下一页”链接，调用 `SimplePaginate` 可以跳过计数。

<a name="engine-options"></a>
### 引擎选项

每个搜索服务都提供了一些 Laravel 没有封装的功能，比如 Meilisearch 用于按字段值统计匹配数的 facet。用 `Options` 传入服务自身的参数，它会把这些参数合并到发出的请求中；当你需要服务完整的 JSON 响应时，调用 `Raw` 以 `map[string]any` 的形式获取它。`database` 引擎不发送任何请求，所以在该引擎上带 `Options` 或 `Raw` 的搜索会返回错误。在下面的例子中，处理器按作者统计匹配的文章数：

```go
results, err := search.Query[models.Post](terms).
	Options(map[string]any{"facets": []string{"user_id"}}).
	Raw(r)
if err != nil {
	return web.Fail(err)
}

return web.JSON(results["facetDistribution"])
```

任何与 Laravel 所发送参数同名的选项都会替换 Laravel 的值。例如，传入 Meilisearch 的 `filter` 或 Typesense 的 `filter_by` 会替换 Laravel 生成的过滤条件，传入 `per_page` 这样的分页选项会覆盖 `Limit` 和 `Paginate`。

传入原生过滤选项也是表达跨字段 `OR` 条件的方式。由于它会替换 Laravel 构建的所有过滤条件（包括 `team_id` 这样的租户过滤条件），请在表达式中包含所有必需的条件。例如，在 Meilisearch 上，当 `team_id`、`shared` 和 `owner_id` 都标记为 `filterable` 时：

```go
filter := fmt.Sprintf(
	"team_id = %d AND (shared = true OR owner_id = %d)",
	team.ID,
	user.ID,
)

documents, err := search.Query[models.Document](terms).
	Options(map[string]any{"filter": filter}).
	Get(r)
```

<a name="semantic-search"></a>
## 语义搜索

文本搜索找到的是包含读者所输入词语的文章，但读者常常会用不同的词来描述他们想要的内容。输入“pasta recipes”的人想找的正是你那篇标题为“How I make carbonara”的文章，尽管文中从未出现“pasta”这个词。

语义搜索按含义匹配文章。嵌入模型把每篇文章的文本转换为嵌入向量（embedding），也就是一组数字，它让含义相近的文本彼此靠近；每次搜索都会把读者的搜索词与已存储的嵌入向量进行比较。

<a name="embedding-your-models"></a>
### 为模型生成嵌入向量

要让模型可以按含义搜索，在模型上定义 `SearchEmbeddingDimensions`，返回你的嵌入模型所产生的维度数（例如，OpenAI 的 `text-embedding-3-small` 是 1,536）：

```go
// models/post.go
func (Post) SearchEmbeddingDimensions() int {
	return 1536
}
```

Laravel 如何存储这些向量取决于你的搜索引擎：

- **Meilisearch、Typesense 和 Turbopuffer** 把每个模型的嵌入向量与其他字段一起直接存储在搜索索引中，所以你的数据库表不需要 `embedding` 列。添加 `SearchEmbeddingDimensions` 之后，运行 `search:index`（在 Meilisearch 和 Typesense 上），使索引包含向量字段，然后运行 [`search:import`](#importing-and-flushing) 为已有的数据行生成嵌入向量。
- **`database`** 把每个模型的嵌入向量存储在模型表上名为 `embedding` 的向量列中（在带 pgvector 的 PostgreSQL 和 MariaDB 11.7+ 上受支持）。

<a name="storing-embeddings-in-your-database"></a>
#### 在数据库中存储嵌入向量

如果你使用的是 `database` 引擎，请在迁移中添加一个可为空的 `embedding` 向量列，其维度数与上面一致。你的模型结构体不需要为它声明字段。在 PostgreSQL 上，先调用 `schema.EnsureVectorExtension`，以便在需要时安装 pgvector：

```go
// database/migrations/2026_11_21_090000_add_embedding_to_posts_table.go
func addEmbeddingToPostsTable(ctx context.Context) error {
	if err := schema.EnsureVectorExtension(ctx); err != nil {
		return err
	}

	return schema.Alter(ctx, "posts", func(table *schema.Blueprint) {
		table.Vector("embedding", 1536).Nullable()
	})
}
```

在 PostgreSQL 上，你可以链式调用 `.Index()`（或调用 `table.VectorIndex("embedding")`）来添加 HNSW 向量索引，以加快大表上的语义搜索。要了解更多信息，请参阅 [Schema 构造器指南中关于向量列的章节](/go/docs/schema#vector-columns)：

```go
table.Vector("embedding", 1536).Nullable().Index()
```

<a name="registering-an-embedder"></a>
#### 注册嵌入器

Laravel 本身不会调用嵌入服务提供商，所以你需要实现 `search.Embedder`（按相同顺序为每段输入文本返回一个 `db.Vector`），并在 `bootstrap/app.go` 中把它注册为 `SearchEmbedder`：

```go
// services/embedder.go
package services

import (
	"context"

	"go.laravel.com/db"
)

type Embedder struct{}

func (Embedder) Embed(ctx context.Context, texts []string) ([]db.Vector, error) {
	// 使用 OpenAI 或其他提供商生成嵌入向量...
	return nil, nil
}
```

```go
// bootstrap/app.go
return laravel.Options{
	SearchEmbedder: services.Embedder{},
	// ...
}
```

注册之后，Laravel 会在每次[同步](#keeping-the-index-in-sync)模型时为它生成嵌入向量（每次调用最多 100 行）。在 `database` 引擎上，Laravel 仍然会在 `model.Create` 之后以及带标签字段更新之后为模型生成嵌入向量，把向量保存到 `embedding` 列，且不会触发另一次同步。要为已存在的数据行生成嵌入向量，运行 [`search:import`](#importing-and-flushing)。

<a name="customizing-the-embedded-text"></a>
#### 自定义用于嵌入的文本

默认情况下，Laravel 会嵌入所有标记为 `text`、`prefix` 或 `fulltext` 的非空文本字段，并用空行把它们连接起来。未标记的列永远不会被嵌入，也不会被发送到索引。

要自定义用于嵌入的文本（例如，当正文超出模型的 token 上限时只嵌入标题），定义 `SearchEmbeddingInput`。由于 Laravel 无法知道 `SearchEmbeddingInput` 读取了哪些字段，定义它之后每次更新都会同步，除非你同时定义了 [`SearchNeedsReindex`](#keeping-the-index-in-sync)：

```go
func (p Post) SearchEmbeddingInput() string {
	return p.Title
}
```

当用于嵌入的文本为空时，Laravel 会跳过对嵌入器的调用，并清除该模型已存储的嵌入向量。

<a name="searching-by-meaning"></a>
### 按语义搜索

调用 `Semantic`，按文章已存储的嵌入向量与读者搜索词的嵌入向量的接近程度对文章排名，最相似的排在最前。Laravel 在搜索执行时为搜索词生成嵌入向量，并且不直接匹配文章的文本，所以“pasta recipes”能找到那篇关于 carbonara 的文章：

```go
posts, err := search.Query[models.Post]("pasta recipes").
	Semantic().
	Limit(10).
	Get(r)
```

接近程度用余弦相似度衡量，1 表示含义完全相同，文本越不相关，值越趋近于 0。在 `database` 引擎上，语义搜索默认保留相似度不低于 `0.4` 的文章。Meilisearch、Typesense 和 Turbopuffer 按相似度对所有文章排名，自身没有截断阈值。传入 `MinSimilarity` 可以自行设置阈值。Turbopuffer 不支持相似度阈值，所以在该引擎上 `MinSimilarity` 会返回错误：

```go
posts, err := search.Query[models.Post](q).
	Semantic().
	MinSimilarity(0.5).
	Paginate(r, r.Page(15))
```

在 Meilisearch 上，`MinSimilarity` 是针对 Meilisearch 排名分数的阈值，而不是针对余弦相似度的阈值，在该引擎上含义不相关的文章得分约为 0.5。

由于每个嵌入模型的余弦相似度分数分布各不相同，你可能需要针对自己的数据调整 `MinSimilarity`：测试几个示例查询，并把阈值提高到开始出现不相关结果的位置。

过滤条件、`With`、`Limit` 以及所有终结方法的用法与文本搜索中相同。由于顺序由相似度决定，在语义搜索上调用 `OrderBy`、`OrderByDesc`、`Latest` 或 `Oldest` 会返回一个指明冲突的错误。搜索词为空的语义搜索或混合搜索同样会返回错误，所以当搜索框为空时请回退到文本搜索。

<a name="hybrid-search"></a>
### 混合搜索

语义搜索可能漏掉包含精确关键词或产品编号的文章，而文本搜索会漏掉用不同词语表达同一意思的文章。调用 `Hybrid` 可以把两者结合起来，合并文本排名和语义排名，使两方面得分都高的文章排在最前：

```go
posts, err := search.Query[models.Post](q).
	Hybrid().
	Paginate(r, r.Page(15))
```

默认情况下，文本排名和语义排名的权重相等（`1` 和 `1`）。要偏重其中一方，调用 `Weights` 并依次传入文本权重和语义权重。这些数字是相对的：传入 `1` 和 `2` 会让语义含义的影响力是文本匹配的两倍，这在帮助中心这类读者很少能猜中你确切用语的场景中效果很好：

```go
posts, err := search.Query[models.Post](q).
	Hybrid().
	Weights(1, 2).
	Paginate(r, r.Page(15))
```

`MinSimilarity` 为混合搜索的语义部分设置最低相似度，所以既不匹配读者的词语、也不匹配其含义的文章永远不会出现。

每个引擎都以各自的方式合并这两种排名，所以同一个搜索在不同引擎上的文章顺序可能不同。

<a name="letting-the-engine-embed"></a>
### 让引擎生成嵌入向量

如果你不想从应用中调用嵌入服务提供商，Meilisearch、Typesense 和 Turbopuffer 可以自行为你的文档和搜索词生成嵌入向量。你的模型只需要标准的 `search` 标签，不需要 `SearchEmbeddingDimensions` 方法，也不需要注册 `SearchEmbedder`：

```go
// models/post.go
package models

type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title" search:"text,weight=3"`
	Body  string `json:"body" search:"text"`
}
```

按照下面的某个示例为你选择的引擎配置好嵌入相关的环境变量之后，`Semantic()` 和 `Hybrid()` 就会自动生效。

<a name="typesense-embeddings"></a>
#### Typesense

把 `TYPESENSE_EMBEDDING_MODEL` 设置为 Typesense 支持的模型（比如它内置的 `ts/all-MiniLM-L12-v2`），然后运行 `laravel search:index`。该命令会添加一个 `embedding` 字段，由 Typesense 根据模型的文本字段计算得出：

```ini
TYPESENSE_EMBEDDING_MODEL=ts/all-MiniLM-L12-v2
```

<a name="turbopuffer-embeddings"></a>
#### Turbopuffer

把 `TURBOPUFFER_EMBEDDING_MODEL` 设置为你所在区域可用的 [Turbopuffer 嵌入模型](https://turbopuffer.com/docs/embedding)之一。Laravel 会把每篇文章的文本字段用空行连接起来，写入 `embedding_input` 属性，由 Turbopuffer 对它进行嵌入：

```ini
TURBOPUFFER_EMBEDDING_MODEL=openai/text-embedding-3-small
```

由于 Turbopuffer 按嵌入的 token 数计费，请只运行一次 `laravel search:import` 来为已有的数据行生成嵌入向量，而不要在每次部署时都运行。如果命名空间中已经存有你设置 `TURBOPUFFER_EMBEDDING_MODEL` 之前的文档，请用 `search:delete-index`、`search:index` 和 `search:import` 重建该命名空间。

<a name="meilisearch-embeddings"></a>
#### Meilisearch

把 `MEILISEARCH_EMBEDDING_SOURCE` 设置为 `huggingFace` 以使用由 Meilisearch 自己运行的 Hugging Face 模型，或者设置为 `openAi`，并在 `MEILISEARCH_EMBEDDING_MODEL` 中指定模型。OpenAI 模型还需要 `MEILISEARCH_EMBEDDING_API_KEY`：

```ini
MEILISEARCH_EMBEDDING_SOURCE=huggingFace
MEILISEARCH_EMBEDDING_MODEL=BAAI/bge-small-en-v1.5
```

```ini
MEILISEARCH_EMBEDDING_SOURCE=openAi
MEILISEARCH_EMBEDDING_MODEL=text-embedding-3-small
MEILISEARCH_EMBEDDING_API_KEY=sk-your-key
```

由于 Meilisearch 把嵌入器配置保存在每个索引的设置中，请运行 `laravel search:index`（即使是在还没有数据的新应用上），以便在可搜索的索引上注册嵌入器。Meilisearch 会嵌入每个模型带标签文本字段的前 400 个字节，这些字段用空行连接。

如果你之后更改了来源、模型或带标签的文本字段（或者取消设置 `MEILISEARCH_EMBEDDING_SOURCE`），请再次运行 `laravel search:index` 来更新或移除嵌入器。

如果你更愿意自己配置嵌入器（例如，带有自定义 `documentTemplate` 的嵌入器，如 [Meilisearch 的 AI 搜索指南](https://www.meilisearch.com/docs/capabilities/hybrid_search/getting_started)所述），请改为把 `MEILISEARCH_EMBEDDER` 设置为它的名称，这样 `search:index` 就不会改动它的设置：

```ini
MEILISEARCH_EMBEDDER=posts
```

<a name="keeping-the-index-in-sync"></a>
## 保持索引同步

每当你的应用对可搜索模型调用 `model.Create`、`model.Update`、`model.Save` 或 `model.Delete` 时，Laravel 都会在该写入的[数据库事务](/go/docs/database#transactions)提交之后同步这一行。如果事务回滚，则不会同步任何内容。

Typesense 和 Turbopuffer 在同步写入返回时就已反映该写入。Meilisearch 在后台异步应用写入，所以在 `model.Create` 或 `model.Update` 返回之后，新建或更新的文章可能要过一会儿才会出现在搜索结果中。

每次同步都会通过 [`SearchIndexed`](#choosing-which-rows-are-searchable) 重新读取该行。如果 `SearchIndexed` 仍然返回该行，Laravel 会把它的带标签字段发送到索引。如果不再返回（例如，文章被取消发布或被删除），Laravel 会从索引中移除该行。

只有搜索标签的模型，仅当带标签的字段发生变化时才会在更新时同步，所以在每次页面浏览时调用 `model.Increment(r, &post, "views", 1)` 会跳过同步。定义了 `SearchIndexed` 或 `SearchEmbeddingInput` 的模型在每次更新时都会同步，因为任何一列的更新都可能改变该行是否属于索引，或者改变它在索引中的内容。要改为指定哪些列会触发同步，定义 `SearchNeedsReindex`：

```go
func (Post) SearchNeedsReindex(e model.Updated[Post]) bool {
	for _, column := range []string{"title", "body", "published"} {
		if _, ok := e.Changed(column); ok {
			return true
		}
	}

	return false
}
```

如果搜索引擎在同步期间失败（例如，搜索服务不可达），数据库写入仍然成功，因为该行已经保存，而重试请求可能会把它保存两次。无论在 `db.Transaction` 之内还是之外，`model.Create` 和其他模型写入都返回 `nil`，Laravel 则把同步错误报告给应用的错误报告器。要在短暂故障期间自动重试，请启用[队列同步](#queueing-syncs)。服务恢复之后，调用 `search.Sync` 或运行 [`search:import`](#importing-and-flushing) 来发送遗漏的数据行。由于 `search.Sync` 是你直接调用的，它会把同步错误返回给调用方。

`database` 引擎直接查询你的表，没有需要同步的单独索引，但定义了 [`SearchEmbeddingDimensions`](#embedding-your-models) 的模型的嵌入向量除外。

<a name="queueing-syncs"></a>
### 将同步放入队列

默认情况下，Laravel 在写入模型的请求期间同步索引。在生产环境中，设置 `SEARCH_QUEUE=true`，让同步在你的[队列](/go/docs/queues)上运行，这样缓慢的搜索服务就不会拖慢 Web 请求：

```ini
SEARCH_QUEUE=true
```

队列中的同步只携带模型的键，并在 worker 执行它时重新读取该行，所以索引收到的是最新保存的版本。当编辑器在几秒内多次自动保存一篇文章时，Laravel 会对单行同步进行 5 秒的[防抖](/go/docs/queues#debounced-jobs)（最长不超过 1 分钟），然后才执行。如果搜索服务暂时不可用，队列中的同步会以 1 秒、5 秒和 30 秒的退避间隔最多重试 10 次，之后才会进入失败任务表，并附带一条指明模型和键的错误（`search: syncing models.Post 42: ...`）。

每次单行同步还会在默认[缓存](/go/docs/cache)存储中获取该行的锁，这样较旧、较慢的同步就无法覆盖较新的同步。如果队列中的同步发现该行已被锁定，它会把自己释放回队列，并在一秒后重试，这也算作它 10 次尝试中的一次。由于防抖和行锁都保存在缓存中，在生产环境中请使用 `database` 或 `redis` 这样的共享缓存存储。

要调整防抖窗口，在 `bootstrap/app.go` 中 `laravel.Options` 的 [`Configure` 回调](/go/docs/configuration#changing-laravels-configuration)里设置 `cfg.Search.DebounceFor` 和 `cfg.Search.MaxWait`：

```go
// bootstrap/app.go
return laravel.Options{
	Configure: func(cfg *config.Config, env *config.Env) {
		cfg.Search.DebounceFor = 10 * time.Second
		cfg.Search.MaxWait = 2 * time.Minute
	},
	// ...
}
```

<a name="writes-that-skip-model-events"></a>
### 跳过模型事件的写入

`db.Table("posts").Update` 或 `Insert` 这样的批量查询操作不会分发[模型事件](/go/docs/models#events)，所以 Laravel 不会自动同步它们。执行批量写入之后，把一个模型、一个模型切片或一个模型查询传给 `search.Sync`：

```go
_, err := db.Table("posts").
	WhereEq("user_id", user.ID).
	Update(r, db.Values{"published": false})
if err != nil {
	return web.Fail(err)
}

err = search.Sync(r, model.Query[models.Post]().WhereEq("user_id", user.ID))
```

`search.Sync` 从你传入的模型、切片或查询中提取主键，通过 [`SearchIndexed`](#choosing-which-rows-are-searchable) 以每批 500 行重新查询数据库，对仍然匹配的行执行 upsert，并移除已不存在或不再匹配 `SearchIndexed` 的键。当 `SEARCH_QUEUE=true` 时，它为每 500 行分发一个队列任务，且不做防抖。

查询只能找到仍然存在的行，所以在批量删除之后，传给 `search.Sync` 的查询找不到已删除的文章，也就无法移除它们。请在删除之前先读取它们的键，然后把只包含这些键的文章传给 `search.Sync`。每次同步在执行时都会重新读取它的行，并移除那些对应行已不存在的键：

```go
posts := model.Query[models.Post]().WhereEq("user_id", user.ID)

ids, err := posts.Pluck[int64](r, "id")
if err != nil {
	return web.Fail(err)
}

if _, err := posts.Delete(r); err != nil {
	return web.Fail(err)
}

deleted := make([]models.Post, len(ids))
for i, id := range ids {
	deleted[i] = models.Post{ID: id}
}

err = search.Sync(r, deleted)
```

<a name="pausing-syncing"></a>
### 暂停同步

当你需要写入大量数据行而又不想逐行同步时（例如，在之后会导入整张表的填充器中），传入一个用 `search.Muted` 包装过的上下文：

```go
muted := search.Muted(ctx)

for _, post := range posts {
	if err := model.Create(muted, &post); err != nil {
		return err
	}
}
```

由于 `search.Muted` 返回的是一个派生上下文，不会修改 `ctx`，之后使用 `ctx` 的写入仍会正常同步。其他模型事件监听器仍然会收到这些写入的事件，而显式调用 `search.Sync` 仍然会同步静默上下文中写入的行。要跳过包括同步在内的所有事件监听器，请使用 `event.Muted`。

<a name="importing-and-flushing"></a>
### 导入与清空

当你让一个已有的模型变为可搜索，或者修改了它的标签时，运行 `search:import` 并传入模型名称（`Post` 或 `models.Post`），它会以每批 500 行对 `SearchIndexed` 返回的每一行执行 upsert，就地更新已有的文档。当 `SEARCH_QUEUE=true` 时，Laravel 会改为每 500 行放入一个队列任务。传入 `--fresh` 可以先清空索引（例如，用来移除不再匹配 `SearchIndexed` 的过期文档）：

```shell
laravel search:import Post
laravel search:import Post --fresh
```

要移除某个模型索引中的所有文档而不重新导入，运行 `search:flush`：

```shell
laravel search:flush Post
```

对于定义了 [`SearchEmbeddingDimensions`](#embedding-your-models) 的模型，`search:import` 还会为每一行重新生成嵌入向量（包括在 `database` 引擎上，它会填充 `embedding` 列）。在切换嵌入模型或更改模型用于嵌入的文本之后，请运行它。由于 Laravel 以每批 100 行调用你的嵌入服务提供商，导入一张大表可能需要一些时间。

<a name="custom-engines"></a>
## 自定义引擎

如果你想使用 Laravel 没有内置的搜索服务，比如 Algolia，请实现 `search.Engine`。引擎负责存储文档，并以匹配的键来应答搜索。Laravel 把每个查询转换为 `search.Request`，根据你的标签验证过滤和排序，并为引擎返回的键加载模型，所以引擎永远接触不到模型或数据库查询：

```go
type Engine interface {
	Upsert(
		ctx context.Context,
		index *search.Index,
		documents []search.Document,
	) error
	Delete(ctx context.Context, index *search.Index, keys []any) error
	Search(
		ctx context.Context,
		index *search.Index,
		request search.Request,
	) (search.Hits, error)
	Flush(ctx context.Context, index *search.Index) error
	SyncIndex(ctx context.Context, index *search.Index) error
	DeleteIndex(ctx context.Context, name string) (bool, error)
}
```

`search.Index` 描述了模型的带标签字段，这样你的引擎就能据此推导出自己的设置。`SyncIndex` 在索引缺失时创建它并发送这些设置，`search:index` 会为每个可搜索模型调用它。在 `bootstrap/app.go` 的 `Register` 选项中按名称注册你的引擎，然后用 `SEARCH_ENGINE=algolia` 选择它：

```go
// bootstrap/app.go
return laravel.Options{
	// ...

	Register: func(app *laravel.Registrar) error {
		app.SearchEngine("algolia", algolia.New())

		return nil
	},
}
```

[包](/go/docs/packages#what-a-package-can-add)以同样的方式，在它的 `Register` 方法中用 `app.SearchEngine` 注册搜索引擎。在 `bootstrap/app.go` 中注册的引擎会覆盖包中同名的引擎。

<a name="testing"></a>
## 测试

我们建议在 `database` 引擎上运行测试。它搜索的是你的测试数据库，所以测试可以创建文章并搜索它们，而无需搜索服务。新应用在 `tests/tests.go` 中把 `SEARCH_ENGINE` 设置为 `database`：

```go
// tests/tests.go
laraveltest.Env(map[string]string{
	// ...
	"SEARCH_ENGINE": "database",
	// ...
}),
```

在下面的例子中，测试创建两篇文章，并搜索已发布的那一篇：

```go
// tests/feature/search_test.go
package feature_test

import (
	"testing"

	"go.laravel.com/search"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestSearchesFindOnlyPublishedPosts(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.Post, func(p *models.Post) {
		p.Title, p.Published = "Carbonara at home", true
	})
	client.Create(factories.Post, func(p *models.Post) {
		p.Title, p.Published = "Draft about carbonara", false
	})

	posts, err := search.Query[models.Post]("carbonara").
		WhereEq("published", true).
		Get(client.Context())
	if err != nil || len(posts) != 1 || posts[0].Title != "Carbonara at home" {
		t.Errorf("found %v, %v, want only the published post", posts, err)
	}
}
```

如果你的大多数测试并不关心搜索，可以改为在 `tests/tests.go` 中把 `SEARCH_ENGINE` 设置为 `discard`。`discard` 引擎不保存任何内容，也找不到任何内容，Laravel 在该引擎上也不生成任何嵌入向量，所以创建定义了 [`SearchEmbeddingDimensions`](#embedding-your-models) 的模型不会调用你的嵌入器。需要搜索的测试再用 `laraveltest.Env(map[string]string{"SEARCH_ENGINE": "database"})` 重新设置为 `database` 引擎。

<a name="testing-against-a-dedicated-engine"></a>
#### 针对专用引擎进行测试

引擎特有的行为（比如 Typesense 的拼写容错）只有在真实服务上才会体现出来（参见[各引擎的特有行为](#engine-specific-behavior)）。把这些测试放在带有 `integration` 这类构建标签的文件中，用 `laraveltest.Env` 覆盖 `SEARCH_ENGINE`，并设置专用的 `SEARCH_PREFIX`（`test_blog_`），这样清空或删除测试索引就绝不会影响你的开发索引：

```go
//go:build integration

// tests/feature/search_integration_test.go
package feature_test

import (
	"testing"

	"go.laravel.com/laraveltest"
	"go.laravel.com/search"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestTypesenseToleratesTypos(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"SEARCH_ENGINE": "typesense",
		"SEARCH_PREFIX": "test_blog_",
	}))

	client.Command("search:flush Post").AssertSuccessful()
	client.Command("search:index Post").AssertSuccessful()

	// 延迟执行删除，使它在测试上下文结束之前运行...
	defer client.Command("search:delete-index Post")

	client.Create(factories.Post, func(p *models.Post) {
		p.Title = "Carbonara at home"
	})

	posts, err := search.Query[models.Post]("carbonra").Get(client.Context())
	if err != nil || len(posts) != 1 {
		t.Errorf("found %v, %v, want the carbonara post", posts, err)
	}
}
```

使用 `-tags` 运行标记为 `integration` 的测试。普通的 `go test ./...` 会排除带构建标签的文件，所以日常的测试运行不需要搜索服务：

```shell
go test -tags integration ./...
```

语义搜索会调用你的 `SearchEmbedder` 来为读者的搜索词生成嵌入向量，所以也请把语义搜索放进集成测试这一组。

> [!NOTE]
> 在 MySQL 和 MariaDB 上，全文搜索看不到在未提交事务中写入的数据行，而使用数据库刷新的测试从不提交。要在 MySQL 或 MariaDB 上测试 `fulltext` 搜索，请在填充器中用 [`laraveltest.SeedOnce`](/go/docs/testing#seeding-the-database) 插入数据行，它写入的行是已提交的。
