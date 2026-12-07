# 数据库：模型关联

- [简介](#introduction)
- [声明关联](#declaring-relationships)
    - [一对一与一对多](#has-one-and-has-many)
    - [从属关联](#belongs-to)
    - [多对多](#belongs-to-many)
    - [一对多中取一](#has-one-of-many)
    - [远程一对一与远程一对多](#has-many-through)
    - [带过滤条件的关联](#filtered-relationships)
- [查询关联模型](#querying-related-models)
- [按关联模型过滤](#filtering-by-related-models)
    - [按关联模型的数量过滤](#filtering-by-the-number-of-related-models)
- [预加载](#eager-loading)
    - [嵌套预加载](#nested-eager-loading)
    - [约束预加载](#constraining-eager-loads)
    - [统计关联模型的数量](#counting-related-models)
    - [求和、极值、平均值与存在性](#sums-extremes-averages-and-existence)
    - [为已有的模型加载关联](#loading-into-models-you-already-have)
    - [读取已加载的关联](#reading-loaded-relationships)
- [创建和更新关联模型](#creating-related-models)
- [附加与同步中间表记录](#attaching-and-syncing-join-rows)
    - [写入中间表记录的列](#writing-join-row-columns)
- [定义中间表模型](#defining-join-row-models)
    - [访问中间表记录的属性](#accessing-join-row-attributes)
    - [直接查询中间表记录](#querying-join-rows-directly)
    - [按中间表记录的列过滤和排序](#filtering-and-ordering-by-join-row-columns)
- [多态关联](#polymorphic-relationships)
    - [声明多态关联](#declaring-polymorphic-relationships)
    - [加载多态关联](#loading-polymorphic-relationships)
    - [按关联所指向的模型过滤](#filtering-polymorphic-relationships)
    - [写入多态关联](#writing-polymorphic-relationships)
    - [多对多多态关联](#many-to-many-polymorphic-relationships)
- [序列化关联](#serializing-relationships)

<a name="introduction"></a>
## 简介

数据库表之间往往相互关联。例如，一篇博客文章属于撰写它的用户，并且可能有很多评论。关联让你只需在[模型](/go/docs/models)上声明一次这些联系，之后就可以加载关联模型、按它们过滤、创建它们，而不必自己编写连接查询。

关联是模型上的一个字段，它带有一个 `model` 标签，用来指明关联的种类。例如，下面的 `Post` 属于一个用户，并且有多条评论：

```go
// models/post.go
package models

import "time"

type Post struct {
	ID          int64      `json:"id"`
	UserID      int64      `json:"user_id"`
	Title       string     `json:"title"`
	Votes       int64      `json:"votes" db:",default"`
	PublishedAt *time.Time `json:"published_at"`
	CreatedAt   time.Time  `json:"created_at"`
	UpdatedAt   time.Time  `json:"updated_at"`

	User     *User     `json:"user,omitzero" model:"belongs_to"`
	Comments []Comment `json:"comments,omitzero" model:"has_many"`
}
```

```go
// models/comment.go
package models

type Comment struct {
	ID       int64  `json:"id"`
	PostID   int64  `json:"post_id"`
	UserID   int64  `json:"user_id"`
	Body     string `json:"body"`
	Approved bool   `json:"approved" db:",default"`

	User *User `json:"user,omitzero" model:"belongs_to"`
}
```

声明关联之后，你就可以在查询模型时[预加载](#eager-loading)它。下面的处理器加载一篇文章及其作者和评论，然后像读取文章自身的字段一样读取作者和评论：

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.Query[models.Post]().
		With("user", "comments").
		FromRoute(r, "post")
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]any{
		"title":    post.Title,
		"author":   post.User.Name,
		"comments": len(post.Comments),
	})
}
```

读取关联字段绝不会在背后悄悄执行查询。你要么用 `With` 预先加载需要的关联，要么用 `model.Related` 直接查询它们，而且每个查询都要接收一个像 `r` 这样的上下文。因此你始终能看清代码在哪里访问数据库，遍历文章的循环也不可能悄悄地为每篇文章执行一次查询。

<a name="declaring-relationships"></a>
## 声明关联

每种关联要么持有一个关联模型，要么持有多个。例如，一篇文章有一个作者，但有多条评论，所以它的 `User` 字段是指针，`Comments` 字段是切片。要声明关联，用关联的种类标记字段，并按下表给字段指定相应的类型：

| 标签 | 字段类型 | 持有的内容 |
| --- | --- | --- |
| `model:"has_one"` | `*Profile` | 外键指向本模型的那个模型 |
| `model:"has_many"` | `[]Comment` | 外键指向本模型的那些模型 |
| `model:"belongs_to"` | `*User` | 本模型的外键所指向的模型 |
| `model:"belongs_to_many"` | `[]Tag` | 通过中间表与本模型相连的模型 |
| `model:"has_one_through,through=car.owner"` | `*Owner` | 经由另一个关联到达的模型（例如，修理工所修汽车的车主） |
| `model:"has_many_through,through=environments.deployments"` | `[]Deployment` | 经由另一个关联到达的多个模型（例如，项目各环境的部署） |
| `model:"morph_to"` | `Commentable`，一个接口 | 本模型的类型列和键列所指向的模型，可以是多种类型之一 |
| `model:"morph_one,name=imageable"` | `*Image` | 类型列和键列指向本模型的那个模型 |
| `model:"morph_many,name=commentable"` | `[]Comment` | 类型列和键列指向本模型的那些模型 |
| `model:"morph_to_many,name=taggable"` | `[]Tag` | 通过多态中间表与本模型相连的模型 |
| `model:"morphed_by_many,name=taggable"` | `[]Post` | 通过多态中间表与本模型相连的某一类型的模型 |

带 `morph` 的种类是[多态关联](#polymorphic-relationships)，它们可以指向不止一种模型，比如评论既可以属于文章，也可以属于视频。

关联字段不是数据库列，所以在你通过[预加载](#eager-loading)请求该关联之前，查询会让这个字段保持为空。关联的名称是其字段名的蛇形命名（snake case）形式，与列名的规则一样，所以 `Comments` 对应 `comments`，`BlogPosts` 对应 `blog_posts`。你把这个名称传给 `With`、`Has` 以及本页介绍的其他方法。如果你拼错了关联的名称，Laravel 会 panic 并列出该模型实际拥有的关联：

```text
model: Post has no relationship "coments": its relationships are user, comments
```

关联遵循 Laravel 对键和表的命名约定。如果你的列使用了其他名称，可以在标签中关联种类之后加一个逗号来指明它们，比如 `model:"belongs_to,foreign_key=author_id"`。

<a name="has-one-and-has-many"></a>
### 一对一与一对多

`has_many` 关联把一个模型与任意数量的关联数据行连接起来。例如，一个用户有多篇文章，每篇文章的 `user_id` 列保存着该用户的 ID。默认情况下，Laravel 期望关联表上的外键是本模型类型名的蛇形命名形式加上 `_id`（`User` 对应 `user_id`，`BlogPost` 对应 `blog_post_id`）。要让应用中的 `User` 模型拥有它的文章，添加一个字段：

```go
// models/user.go
type User struct {
	ID    int64  `json:"id"`
	Name  string `json:"name"`
	Email string `json:"email"`
	// 其他字段...

	Posts []Post `json:"posts,omitzero" model:"has_many"`
}
```

当每个用户最多只有一条关联数据行时（比如带有 `user_id` 列的 `Profile`），`has_one` 关联遵循同样的约定。它的字段是指针，用户没有个人资料时保持为 nil：

```go
Profile *Profile `json:"profile,omitzero" model:"has_one"`
```

如果关联模型的列使用了其他名称，或者保存的不是本模型的 ID，请用 `foreign_key` 和 `local_key` 指明这些列。例如，下面的关联持有 `author_email` 列与用户的 `email` 相匹配的文章：

```go
AuthoredPosts []Post `json:"authored_posts,omitzero" model:"has_many,foreign_key=author_email,local_key=email"`
```

<a name="belongs-to"></a>
### 从属关联

`belongs_to` 关联是 `has_one` 或 `has_many` 关联的另一侧。它读取本模型上的一个外键列，该列保存着关联模型的 ID。默认情况下，外键是关联的名称加上 `_id`，所以 `User` 读取 `user_id`。如果该列可为空（比如文章的 `editor_id`），就把键字段定义为指针。这样，没有编辑的文章加载出的 `Editor` 就是 nil：

```go
// models/post.go
type Post struct {
	ID       int64  `json:"id"`
	UserID   int64  `json:"user_id"`
	EditorID *int64 `json:"editor_id"`

	User   *User `json:"user,omitzero" model:"belongs_to"`
	Editor *User `json:"editor,omitzero" model:"belongs_to"`
}
```

如果你的列不遵循约定，就在标签中指明它们。`foreign_key` 是本模型的列，`owner_key` 是与之匹配的关联模型的列。例如，下面的 `Author` 关联读取文章的 `author_email` 列，该列保存的是用户的 `email` 而不是 ID：

```go
Author *User `json:"author,omitzero" model:"belongs_to,foreign_key=author_email,owner_key=email"`
```

<a name="belongs-to-many"></a>
### 多对多

有些关联是双向的。例如，一篇文章可以有多个标签，而每个标签也可以出现在多篇文章上。`belongs_to_many` 关联通过中间表把这样的两个模型连接起来，中间表的每一行保存一篇文章的键和一个标签的键。在两个模型上都声明这个关联：

```go
// models/post.go
type Post struct {
	ID int64 `json:"id"`
	// ...

	Tags []Tag `json:"tags,omitzero" model:"belongs_to_many"`
}
```

```go
// models/tag.go
type Tag struct {
	ID   int64  `json:"id"`
	Name string `json:"name"`

	Posts []Post `json:"posts,omitzero" model:"belongs_to_many"`
}
```

默认情况下，Laravel 期望中间表及其列使用如下名称：

| 选项 | 默认值 | 对于 `Post` 和 `Tag` |
| --- | --- | --- |
| `table` | 两个模型类型名的蛇形命名形式，按字母顺序排列，用 `_` 连接 | `post_tag` |
| `parent_column` | 本模型类型名的蛇形命名形式，加上 `_id` | `post_id` |
| `related_column` | 关联模型类型名的蛇形命名形式，加上 `_id` | `tag_id` |

在[迁移](/go/docs/migrations)中创建中间表。给它的两个键列加上唯一索引，这样一篇文章就不会两次得到同一个标签：

```go
// database/migrations/2026_11_10_130000_create_post_tag_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createPostTagTable(ctx context.Context) error {
	return schema.Create(ctx, "post_tag", func(table *schema.Blueprint) {
		table.ForeignID("post_id").Constrained().CascadeOnDelete()
		table.ForeignID("tag_id").Constrained().CascadeOnDelete()

		table.Unique("post_id", "tag_id")
	})
}
```

如果你的中间表或它的列使用了其他名称，就在标签中传入这些选项。例如，下面的关联从 `role_user` 表读取用户的角色，该表中表示用户的列是 `member_id`：

```go
Roles []Role `json:"roles,omitzero" model:"belongs_to_many,table=role_user,parent_column=member_id,related_column=role_id"`
```

<a name="has-one-of-many"></a>
### 一对多中取一

有时一个模型有多个关联模型，但你常常只需要其中一个。例如，一个用户可能下过很多订单，而他的账户页面只显示最新的一笔。在 `has_many` 字段旁边声明一个带 `of_many` 选项的 `has_one` 字段：

```go
// models/user.go
type User struct {
	ID int64 `json:"id"`
	// ...

	Orders      []Order `json:"orders,omitzero" model:"has_many"`
	LatestOrder *Order  `json:"latest_order,omitzero" model:"has_one,of_many=latest"`
}
```

`LatestOrder` 持有 ID 最大的订单，而 `of_many=oldest` 会选取 ID 最小的订单。对于还没下过订单的用户，该字段保持为 nil。

要按其他列来选取（例如，下单时间或订单金额），在 `max:` 或 `min:` 后面写上列名。下面的关联分别选取最近下的订单和金额最高的订单：

```go
LatestOrder  *Order `json:"latest_order,omitzero" model:"has_one,of_many=max:placed_at"`
LargestOrder *Order `json:"largest_order,omitzero" model:"has_one,of_many=max:price"`
```

如果两笔订单的最高金额相同，Laravel 会选取 ID 较大的订单，而 `min:` 会选取 ID 较小的订单。该列为 NULL 的订单永远不会被选中。`morph_one` 和 [`has_one_through`](#has-many-through) 关联同样接受 `of_many`。

带 `of_many` 的 `has_one` 关联在配合 `With`、`WithCount` 和 `WhereHas` 使用时，与其他 `has_one` 关联没有区别。条件作用于该关联选出的那笔订单。例如，下面的查询找出的是最新订单仍处于待处理状态的用户，而不是有任意一笔待处理订单的用户：

```go
waiting, err := model.Query[models.User]().
	WhereHas("latest_order", func(q *model.Builder[models.Order]) *model.Builder[models.Order] {
		return q.WhereEq("status", "pending")
	}).
	With("latest_order").
	Get(r)
```

[约束预加载](#constraining-eager-loads)同样是在 Laravel 选出订单之后才生效，所以 `WithQuery("latest_order", ...)` 只有在每个用户的最新订单满足这些子句时才会加载它。如果你想要的是满足某个条件的订单中最新的一笔，比如最新的已支付订单，请给关联加上 [`scope`](#filtered-relationships)。Laravel 会在选取订单之前应用该作用域。

<a name="has-many-through"></a>
### 远程一对一与远程一对多

远程（through）关联经由一个中间模型到达更远的数据行。例如，一个项目可以有多个环境，每个环境可以有多次部署。`deployments` 表中没有指向项目的列，但项目的部署就是它各个环境的部署。声明一个经由项目的环境的 `has_many_through` 关联：

```go
// models/project.go
type Project struct {
	ID   int64  `json:"id"`
	Name string `json:"name"`

	Environments []Environment `json:"environments,omitzero" model:"has_many"`
	Deployments  []Deployment  `json:"deployments,omitzero" model:"has_many_through,through=environments.deployments"`
}
```

```go
// models/environment.go
type Environment struct {
	ID        int64  `json:"id"`
	ProjectID int64  `json:"project_id"`
	Name      string `json:"name"`

	Deployments []Deployment `json:"deployments,omitzero" model:"has_many"`
}
```

`through` 选项指定用点号连接的两个关联。第一个是本模型到中间模型的关联，第二个是中间模型到关联模型的关联。它们各自可以是不带 `of_many` 的 `has_one`、`has_many`、`morph_one` 或 `morph_many` 关联。Laravel 从这两个关联中获取键和列，所以远程关联本身没有键或列的选项。

当最多只有一条关联数据行时，`has_one_through` 关联遵循同样的模式。例如，一个修理工有一辆车，一辆车有一个车主，所以修理工的 `CarOwner` 经由修理工的 `car` 关联到达：

```go
// models/mechanic.go
Car      *Car   `json:"car,omitzero" model:"has_one"`
CarOwner *Owner `json:"car_owner,omitzero" model:"has_one_through,through=car.owner"`
```

要经由中间模型从多条数据行中选取一条（比如项目在任意环境中的最新部署），把 [`of_many`](#has-one-of-many) 放在远程关联本身上，而不是放在中间模型的关联上：

```go
LatestDeployment *Deployment `json:"latest_deployment,omitzero" model:"has_one_through,through=environments.deployments,of_many=latest"`
```

你可以像使用 `has_many` 或 `has_one` 关联一样，把远程关联与 `With`、`WithCount`、`Has`、`WhereHas` 和 `model.Related` 一起使用。它的查询会连接中间表，所以你还可以按中间表的列过滤。例如，下面的查询只读取项目的生产环境部署：

```go
deployments, err := model.Related[models.Deployment](&project, "deployments").
	WhereEq("environments.name", "production").
	Get(r)
```

远程关联是只读的，因为 Laravel 无法判断一次新的部署应该属于哪个环境。请改为通过部署所属的环境来创建它：`model.CreateRelated(r, &environment, "deployments", &deployment)`。如果你通过项目的 `deployments` 关联调用 `model.CreateRelated`，Laravel 会 panic 并提示你使用 `Environment` 的 `deployments` 关联。

<a name="filtered-relationships"></a>
### 带过滤条件的关联

有时你想要一个只持有部分关联数据行的关联。例如，用户的个人主页可能只列出他已发布的文章，而管理页面可能只需要用户担任管理员的那些角色。在关联模型上写一个添加条件的方法，其形式与[作用域](/go/docs/models#scopes)相同，然后在未过滤的关联旁边，通过关联的 `scope` 选项指定这个方法：

```go
// models/post.go
func (Post) Published(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereNotNull("published_at")
}
```

```go
// models/user.go
type User struct {
	ID int64 `json:"id"`
	// ...

	Posts          []Post `json:"posts,omitzero" model:"has_many"`
	PublishedPosts []Post `json:"published_posts,omitzero" model:"has_many,scope=Published"`
}
```

`PublishedPosts` 的用法与其他 `has_many` 关联一样，但它只读取已发布的文章。`model.Related`、`With`、`WithCount`、`Has`、`WhereHas`、`DoesntHave` 以及[聚合](#sums-extremes-averages-and-existence)也都是如此。例如，下面的查询获取每个发布过文章的用户，以及这些已发布的文章：

```go
authors, err := model.Query[models.User]().Has("published_posts").With("published_posts").Get(r)
```

除 `morph_to` 之外，每种关联都接受 `scope`。如果标签指定的方法不存在，或者该方法不是接收并返回关联模型的构造器，Laravel 会在你第一次使用该关联时 panic，并指出它期望的方法。

#### 过滤中间表记录的列

`belongs_to_many` 的作用域还可以按中间表的列过滤。例如，下面的作用域只保留 `role_user` 记录中级别为 `admin` 的角色：

```go
// models/role.go
func (Role) Administered(q *model.Builder[Role]) *model.Builder[Role] {
	return q.WhereEq("role_user.level", "admin")
}
```

```go
// models/user.go
AdminRoles []Role `json:"admin_roles,omitzero" model:"belongs_to_many,table=role_user,scope=Administered"`
```

#### 通过带过滤条件的关联创建和更新

通过带过滤条件的关联写入时，不会设置其作用域所检查的列，所以你需要自己设置这些列。例如，`model.CreateRelated(r, &user, "published_posts", &post)` 创建的是一篇草稿，除非你设置了文章的 `PublishedAt`。同样，`model.Attach(r, &user, "admin_roles", role.ID)` 插入的中间表记录，其 `level` 是该列的默认值。要以管理员级别授予角色，请用 [`model.AttachWith`](#writing-join-row-columns) 传入级别：

```go
err := model.AttachWith(r, &user, "admin_roles", map[int64]db.Values{
	role.ID: {"level": "admin"},
})
```

当你通过带过滤条件的 `belongs_to_many` 关联[同步中间表记录](#attaching-and-syncing-join-rows)时，`model.Detach`、`Sync`、`Toggle` 和 `UpdateJoinRow` 只会改动作用域所保留的那些角色的中间表记录。所以下面的调用会替换用户的管理员角色，而不影响他的其他角色：

```go
_, err := model.Sync(r, &user, "admin_roles", form.RoleIDs)
```

由于一个用户对每个角色只有一条 `role_user` 记录，附加一个用户已经以其他级别持有的角色时，会因中间表的唯一索引而失败。要提升已有的成员关系，请改为通过未过滤的关联更新它的中间表记录：

```go
err := model.UpdateJoinRow(r, &user, "roles", role.ID, db.Values{"level": "admin"})
```

#### 把过滤条件与其他关联组合

无论在哪里使用该关联，作用域都会生效，所以你可以把它与 [`of_many`](#has-one-of-many) 以及[远程关联](#has-many-through)组合起来：

```go
// 选取最新的已发布文章...
LatestPublishedPost *Post `json:"latest_published_post,omitzero" model:"has_one,of_many=latest,scope=Published"`

// 只读取用户已发布文章上的评论...
PublishedComments []Comment `json:"published_comments,omitzero" model:"has_many_through,through=published_posts.comments"`
```

通过带过滤条件的关联查找模型的[嵌套路由](/go/docs/models#nested-models)（`model.Related[models.Post](&user, "published_posts").FromRoute(r, "post")`）同样只会找到作用域所保留的数据行。

<a name="querying-related-models"></a>
## 查询关联模型

有时你想给某个模型的关联模型加上它们自己的子句。`model.Related` 会针对某个模型的关联模型发起一个查询。它的类型参数是关联模型，并接收指向模型的指针和关联的名称。例如，`model.Related[models.Post](user, "posts")` 返回一个[模型查询](/go/docs/models#retrieving-models)，它已经限定为只保留该用户的文章，所以你可以在它上面使用所有子句和读取方法。下面的处理器返回已登录用户的草稿，最新的排在前面：

```go
func Drafts(r *web.Request) *web.Response {
	user := r.User[models.User]()

	drafts, err := model.Related[models.Post](user, "posts").
		WhereNull("published_at").
		Latest("created_at").
		Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(drafts)
}
```

统计和删除关联数据行遵循同样的模式：

```go
count, err := model.Related[models.Post](user, "posts").Count(r)

deleted, err := model.Related[models.Post](user, "posts").WhereLt("votes", -10).Delete(r)
```

Laravel 用 `and` 把你的条件与“只保留该用户的文章”这个条件连接起来。而用 `OrWhere` 添加的条件会改用 `or` 连接，从而也会匹配到其他用户的文章。要用 `or` 组合条件，请把它们放进 `WhereGroup` 中。例如，下面的查询读取该用户的热门文章以及他标题为“Hello”的文章，绝不会读到其他用户的文章：

```go
posts, err := model.Related[models.Post](user, "posts").
	WhereGroup(func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 100).OrWhereEq("title", "Hello")
	}).
	Get(r)
```

`model.Related` 适用于除 `morph_to` 之外的每种关联。对于 `belongs_to_many` 关联，查询会通过中间表读取关联模型。例如，下面的查询按字母顺序读取一篇文章的标签：

```go
tags, err := model.Related[models.Tag](&post, "tags").OrderBy("name").Get(r)
```

<a name="filtering-by-related-models"></a>
## 按关联模型过滤

有时你只想要拥有关联模型的那些模型。例如，作者页面可能只列出写过文章的用户。把关联传给 `Has` 即可。要找出没写过文章的用户，使用 `DoesntHave`：

```go
authors, err := model.Query[models.User]().Has("posts").Get(r)

lurkers, err := model.Query[models.User]().DoesntHave("posts").Get(r)
```

要保留关联模型满足单个条件的模型，而又不想写回调，可以使用 `WhereRelation` 或 `WhereRelationEq`。下面的查询分别找出写过得票超过 10 的文章的用户，以及写过已发布文章的用户：

```go
popular, err := model.Query[models.User]().
	WhereRelation("posts", "votes", ">", 10).
	Get(r)

publishers, err := model.Query[models.User]().
	WhereRelationEq("posts", "published", true).
	Get(r)
```

当过滤需要不止一个条件、需要作用域，或者涉及 `morph_to` 关联时，使用 `WhereHas`。它接收一个函数，该函数接收关联模型的构造器，并向其查询添加子句：

```go
popular, err := model.Query[models.User]().
	WhereHas("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 10).WhereNotNull("published_at")
	}).
	Get(r)
```

`WhereDoesntHave` 和 `WhereDoesntHaveRelation`（以及 `WhereDoesntHaveRelationEq`）则是与之相反的方法。下表列出了按文章过滤用户时，每个方法保留哪些模型：

| 方法 | 保留满足以下条件的模型 |
| --- | --- |
| `Has("posts")` | 至少有一篇文章 |
| `WhereRelation("posts", "votes", ">", 10)` | 至少有一篇文章满足该条件 |
| `WhereHas("posts", query)` | 至少有一篇文章被 `query` 匹配 |
| `DoesntHave("posts")` | 没有文章 |
| `WhereDoesntHaveRelation("posts", "status", "=", "flagged")` | 没有满足该条件的文章，包括一篇文章都没有的情况 |
| `WhereDoesntHave("posts", query)` | 没有被 `query` 匹配的文章，包括一篇文章都没有的情况 |

带点号的名称会依次穿过每一层关联。例如，`Has("posts.comments")` 保留的是拥有至少带一条评论的文章的用户，而 `WhereRelationEq("posts.tags", "name", "go")` 保留的是拥有带 `go` 标签的文章的用户。

这些方法都用 `and` 把自己的条件与前面的条件连接起来。要改用 `or` 连接，请使用 `OrHas`、`OrDoesntHave`、`OrWhereRelation`、`OrWhereRelationEq`、`OrWhereDoesntHaveRelation`、`OrWhereDoesntHaveRelationEq`、`OrWhereHas` 或 `OrWhereDoesntHave`。例如，下面的查询找出写过得票超过 10 的文章的用户，或者拥有 `laravel.com` 邮箱地址的用户：

```go
users, err := model.Query[models.User]().
	WhereLike("email", "%@laravel.com", false).
	OrWhereRelation("posts", "votes", ">", 10).
	Get(r)
```

<a name="filtering-by-the-number-of-related-models"></a>
### 按关联模型的数量过滤

当只检查是否存在一个关联模型还不够时（例如，排行榜只列出写过三篇及以上文章的用户），给 `HasCount` 传入关联、运算符和数量。Laravel 会把每个用户的文章数与该数量进行比较：

```go
prolific, err := model.Query[models.User]().HasCount("posts", ">=", 3).Get(r)
```

要只统计部分关联模型，使用 `WhereHasCount`，它还接收一个函数，用于向关联模型的查询添加子句。下面的查询找出至少有三篇得票超过 10 的文章的用户：

```go
popular, err := model.Query[models.User]().
	WhereHasCount("posts", ">=", 3, func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 10)
	}).
	Get(r)
```

传给 `WhereHas` 的函数中也可以进行计数。例如，下面的查询找出拥有至少带五条评论的文章的用户：

```go
discussed, err := model.Query[models.User]().
	WhereHas("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.HasCount("comments", ">=", 5)
	}).
	Get(r)
```

运算符可以是 `=`、`<>`、`<`、`<=`、`>` 或 `>=`。如果零满足比较条件，比如 `HasCount("posts", "<", 3)`，查询也会保留一篇文章都没有的用户。

排行榜还会把最高产的作者排在最前面。`OrderByCountDesc` 按每个模型拥有的关联模型数量对模型排序，`OrderByCount` 则把数量最少的排在前面。没有文章的用户按零计算。下面的查询获取文章最多的十个用户，数量相同的用户按姓名排序：

```go
busiest, err := model.Query[models.User]().
	OrderByCountDesc("posts").
	OrderBy("name").
	Limit(10).
	Get(r)
```

[带过滤条件的关联](#filtered-relationships)只统计其作用域所保留的数据行，所以 `OrderByCountDesc("published_posts")` 会按已发布文章的数量给用户排名。

<a name="eager-loading"></a>
## 预加载

假设某个页面列出 25 篇文章以及每篇文章作者的姓名。如果你在循环中查找每篇文章的作者，就要执行 26 次查询：一次查文章，再为每个作者各查一次。预加载只需要两次查询。把关联的名称传给 `With`，Laravel 就会把该关联加载到查询返回的每个模型中：

```go
posts, err := model.Query[models.Post]().With("user").Latest("created_at").Get(r)
if err != nil {
	return web.Fail(err)
}

for _, post := range posts {
	fmt.Println(post.Title, "by", post.User.Name)
}
```

查文章的查询先执行。随后再用一次查询加载所有这些文章的作者，Laravel 把每个作者放进对应文章的 `User` 字段。要加载多个关联，逐个写出它们的名称：`With("user", "comments")`。无论有多少篇文章，每个关联都只执行一次查询。

`With` 适用于所有读取模型的方法，包括 `Get`、`First`、`Find`、`Sole`、`ChunkByID`、`LazyByID` 以及[分页器](/go/docs/pagination)。

<a name="nested-eager-loading"></a>
### 嵌套预加载

有时你还需要关联模型自身的关联，比如一篇文章每条评论的作者。要加载它们，用点号把关联名称连接起来。下面的查询加载每篇文章的作者、每篇文章的评论，以及每条评论的作者：

```go
posts, err := model.Query[models.Post]().With("user", "comments.user").Get(r)
```

每一层执行一次查询，所以这个例子共执行四次查询：文章、文章的作者、文章的评论，以及评论的作者。

<a name="constraining-eager-loads"></a>
### 约束预加载

有时你并不需要所有的关联模型。例如，作者列表可能只显示每位作者最近发布的三篇文章。要对预加载获取的关联模型进行过滤、排序或限制数量，使用 `WithQuery`。它接收关联的名称和一个函数，该函数接收关联模型的构造器，并向加载它们的查询添加子句：

```go
users, err := model.Query[models.User]().
	WithQuery("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at").Latest("published_at").Limit(3)
	}).
	Get(r)
```

`Limit` 或 `Offset` 作用于每个用户各自的文章，而不是所有文章的总和，所以每个用户最多得到三篇属于自己的文章。限制加载数量时，请同时指定排序，这样才能决定每个用户得到哪几篇文章。

函数中的构造器本身就是一个模型查询，所以你可以在它上面调用 `With` 来加载关联模型的关联。例如，下面的查询加载每个用户最近发布的三篇文章，并且只加载这些文章上已通过审核的评论：

```go
users, err := model.Query[models.User]().
	WithQuery("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.
			WhereNotNull("published_at").
			Latest("published_at").
			Limit(3).
			WithQuery("comments", func(q *model.Builder[models.Comment]) *model.Builder[models.Comment] {
				return q.WhereEq("approved", true)
			})
	}).
	Get(r)
```

如果你给 `WithQuery` 传入带点号的名称，子句只作用于最后一个关联，它之前的关联会被 Laravel 完整加载。例如，`WithQuery("posts.comments", ...)` 会加载每个用户的所有文章，但只加载匹配这些子句的评论。

<a name="counting-related-models"></a>
### 统计关联模型的数量

有时你需要知道有多少个关联模型，但不需要加载它们。例如，文章列表可能要显示每篇文章有多少条评论。给模型添加一个指针字段，以关联名称加 `Count` 命名，并用 `model:"count"` 标记该字段：

```go
// models/post.go
type Post struct {
	// ...

	Comments      []Comment `json:"comments,omitzero" model:"has_many"`
	CommentsCount *int      `json:"comments_count,omitzero" model:"count"`
}
```

使用带 `omitzero` 的 `*int`，可以在查询没有统计评论数时把 `comments_count` 排除在 JSON 响应之外，而已加载且值为零的计数仍会编码为 `"comments_count": 0`。如果你不序列化该模型，或者不需要区分未加载的计数与零，也可以改用普通的 `int`。

然后把关联传给 `WithCount`，Laravel 就会设置每篇文章的 `CommentsCount` 字段：

```go
posts, err := model.Query[models.Post]().WithCount("comments").Get(r)
if err != nil {
	return web.Fail(err)
}

for _, post := range posts {
	fmt.Println(post.Title, "has", *post.CommentsCount, "comments")
}
```

要只统计部分关联模型，使用 `WithCountQuery`。与 `WithQuery` 一样，它接收一个向关联模型的查询添加子句的函数。例如，下面的查询统计每篇文章已通过审核的评论数：

```go
posts, err := model.Query[models.Post]().
	WithCountQuery("comments", func(q *model.Builder[models.Comment]) *model.Builder[models.Comment] {
		return q.WhereEq("approved", true)
	}).
	Get(r)
```

<a name="sums-extremes-averages-and-existence"></a>
### 求和、极值、平均值与存在性

除了统计关联模型的数量，Laravel 还可以在不加载关联模型的情况下，对关联模型的某一列求和、求平均值，或取最大值、最小值。例如，作者名录可能要显示每位作者所有文章的总得票数，以及他最近一次发布的时间。为每个值给模型添加一个字段，并用函数、关联以及关联模型的列来标记该字段：

```go
// models/user.go
type User struct {
	ID int64 `json:"id"`
	// ...

	Posts         []Post     `json:"posts,omitzero" model:"has_many"`
	PostsVotes    *int64     `json:"posts_votes,omitzero" model:"sum=posts.votes"`
	LastPublished *time.Time `json:"last_published,omitzero" model:"max=posts.published_at"`
	HasPosts      *bool      `json:"has_posts,omitzero" model:"exists=posts"`
}
```

然后把关联和列传给 `WithSum`、`WithAvg`、`WithMin` 或 `WithMax`。要检查是否存在任何关联模型，把关联传给 `WithExists`：

```go
users, err := model.Query[models.User]().
	WithSum("posts", "votes").
	WithMax("posts", "published_at").
	WithExists("posts").
	Get(r)
if err != nil {
	return web.Fail(err)
}

for _, user := range users {
	if user.PostsVotes != nil {
		fmt.Println(user.Name, "has", *user.PostsVotes, "votes")
	}
}
```

每个函数都需要一个类型能容纳其结果的字段。带 `omitzero` 的指针字段在查询没有加载它们时保持为 nil，并被排除在 JSON 响应之外；普通的值类型同样可用。下表列出了每个标签对应的字段类型，以及用户没有文章时该字段持有的值：

| 标签 | 字段 | 没有关联模型时 |
| --- | --- | --- |
| `sum=posts.votes` | 指向整数或浮点数的指针（或值类型） | `nil`，值类型则为 `0` |
| `avg=posts.votes` | 浮点数，通常是 `*float64` | `nil` |
| `min=posts.votes`, `max=posts.votes` | 该列的类型，通常是指向它的指针 | `nil`，或零值 |
| `exists=posts` | `*bool`（或 `bool`） | `false`（对 `*bool` 而言是非 nil 的） |

无论有多少个用户，每个聚合都只执行一次查询。如果模型没有与某个聚合对应的字段，Laravel 会 panic 并指出需要添加的标签。要只对部分关联数据行做聚合（比如已发布文章的得票数），请用 `sum=published_posts.votes` 对[带过滤条件的关联](#filtered-relationships)做聚合。

<a name="loading-into-models-you-already-have"></a>
### 为已有的模型加载关联

有时你已经有了一个模型（比如从路由得到的用户），之后才需要它的关联。把模型和关联名称传给 `model.Load`，这些名称可以是带点号的名称，与传给 `With` 的名称一样：

```go
func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r, "user")
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Load(r, &user, "posts.comments", "profile"); err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

要为一个模型切片加载关联，使用 `model.LoadMany`。与 `With` 一样，无论切片中有多少个模型，它都只为每个关联执行一次查询：

```go
err := model.LoadMany(r, users, "posts", "profile")
```

要[约束加载](#constraining-eager-loads)，给 `model.LoadQuery` 或 `model.LoadManyQuery` 传入一个向关联模型的查询添加子句的函数，就像传给 `WithQuery` 那样。例如，个人主页可能只显示用户最近发布的五篇文章：

```go
err := model.LoadQuery(
	r,
	&user,
	"posts",
	func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at").Latest("published_at").Limit(5)
	},
)
```

与 `WithQuery` 一样，`LoadManyQuery` 中的 `Limit` 作用于每个模型各自的关联模型，所以切片中的每个用户最多得到五篇文章。

`Load` 和 `LoadMany` 每次都会执行查询，并替换关联字段中已有的内容。如果你的某些模型可能已经持有某个关联，请改用 `model.LoadMissing` 或 `model.LoadManyMissing`。例如，某个辅助函数要准备一个带作者的文章信息流，而它的部分调用方已经用 `With` 加载过作者。`LoadManyMissing` 只为 `User` 字段为 nil 的文章加载作者，当每篇文章都已持有作者时不执行任何查询：

```go
func withAuthors(ctx context.Context, posts []models.Post) error {
	return model.LoadManyMissing(ctx, posts, "user")
}
```

带点号的名称会在每一层跳过已经加载的关联。例如，`model.LoadManyMissing(r, users, "posts.comments")` 先为尚未持有文章的用户加载文章，再为每一篇尚未持有评论的文章加载评论，其中也包括之前就已加载的文章。

#### 加载计数与聚合

你也可以为已有的模型统计关联模型的数量，或[聚合它们的列](#sums-extremes-averages-and-existence)。`model.LoadCount` 设置模型的计数字段，效果与查询中的 `WithCount` 相同；`model.LoadSum`、`LoadAvg`、`LoadMin`、`LoadMax` 和 `LoadExists` 则设置聚合字段。例如，下面的处理器显示从路由得到的用户，以及他的 `PostsCount` 和文章的总得票数：

```go
func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r, "user")
	if err != nil {
		return web.Fail(err)
	}

	if err := model.LoadCount(r, &user, "posts"); err != nil {
		return web.Fail(err)
	}

	if err := model.LoadSum(r, &user, "posts", "votes"); err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

这些函数一次只为一个模型加载。读取多个模型时，请改为在查询中加上 `WithCount` 和其他聚合，这样一次查询就能统计所有模型的关联模型。

<a name="reading-loaded-relationships"></a>
### 读取已加载的关联

关联加载之后，它的字段就持有关联模型，所以你可以像读取其他字段一样读取它们：`post.User` 是一个 `*User`，`post.Comments` 是一个可以用 range 遍历的 `[]Comment`：

```go
post, err := model.Query[models.Post]().With("user", "comments").FromRoute(r, "post")
if err != nil {
	return web.Fail(err)
}

fmt.Println(post.Title, "by", post.User.Name)

for _, comment := range post.Comments {
	fmt.Println(comment.Body)
}
```

nil 指针或 nil 切片表示关联没有被加载。`has_many` 或 `belongs_to_many` 关联一旦加载，即使没有任何关联模型，其字段持有的也是一个非 nil 的切片。已加载但没有关联模型的 `belongs_to` 或 `has_one` 关联则保持为 nil。所以，当某个关联可能没有被加载，或者可能没有关联模型时，请在通过它读取之前先检查该字段：

```go
if post.Editor != nil {
	fmt.Println("Edited by", post.Editor.Name)
}
```

计数或聚合只填充它自己的字段。例如，`WithCount("comments")` 设置 `CommentsCount`，而 `Comments` 仍为 nil，所以 `LoadMissing` 仍然会加载评论。同样，由于已加载但没有关联模型的 `belongs_to` 或 `has_one` 关联保持为 nil，`LoadMissing` 和 `LoadManyMissing` 会再次查询该关联。

> [!WARNING]
> 通过未加载的关联读取数据，比如在没有 `With("user")` 的查询之后读取 `post.User.Name`，会因 nil 指针解引用而 panic。遍历未加载的 `has_many` 关联不会 panic，但找不到任何模型，所以忘了写 `With("comments")` 的页面会不显示任何评论，而不是报错。

<a name="creating-related-models"></a>
## 创建和更新关联模型

当读者评论一篇文章时，新评论的 `post_id` 列必须保存该文章的 ID。你不必自己设置这个 ID，而是可以通过文章的 `comments` 关联来创建评论。给 `model.CreateRelated` 传入文章、关联的名称和评论，Laravel 会先设置 `post_id`，再像 [`model.Create`](/go/docs/models#creating-models) 那样创建评论：

```go
type StoreComment struct {
	Body string `json:"body"`
}

func (f *StoreComment) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Body, rule.Required, rule.Max(2000)),
	)
}

func Store(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[StoreComment]()
	if err != nil {
		return web.Fail(err)
	}

	comment := models.Comment{UserID: r.User[models.User]().ID, Body: form.Body}
	if err := model.CreateRelated(r, &post, "comments", &comment); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

之后，`comment` 就持有它的新 ID 和 `post_id`。如果关联指定了自己的键（`foreign_key=author_email,local_key=email`），Laravel 会改为设置那些列。`model.CreateRelated` 适用于 `has_one`、`has_many`、`morph_one`、`morph_many` 以及带中间表的关联。

对于 `belongs_to_many` 关联，`model.CreateRelated` 会在一个事务中插入关联模型以及连接它的中间表记录。例如，下面的代码创建一个标签并把它关联到文章上。如果插入中间表记录失败，Laravel 也会删除这个新标签：

```go
tag := models.Tag{Name: "Go"}
if err := model.CreateRelated(r, &post, "tags", &tag); err != nil {
	return web.Fail(err)
}
```

要一次创建多个关联模型，给 `model.CreateManyRelated` 传入一个切片。与 [`model.CreateMany`](/go/docs/models#creating-many-models) 一样，它在一个事务中创建所有模型，所以只要有一次插入失败，Laravel 就一个都不会创建：

```go
tags := []models.Tag{{Name: "Go"}, {Name: "Laravel"}}
if err := model.CreateManyRelated(r, &post, "tags", tags); err != nil {
	return web.Fail(err)
}
```

与 `model.Create` 一样，通过关联创建的每个模型都会运行它的 `Creating` [钩子](/go/docs/models#hooks)，并分发它的 `model.Created` [事件](/go/docs/models#events)。

`belongs_to` 关联的方向正好相反，因为外键位于你正在写入的模型上。要设置文章的作者，把用户传给 `model.Associate`。它把文章的 `user_id` 设为该用户的 ID，并把该用户的一份副本放进文章的 `User` 字段，所以你无需再次查询就能读取 `post.User`。然后照常创建文章：

```go
post := models.Post{Title: "Release notes"}
model.Associate(&post, "user", r.User[models.User]())

if err := model.Create(r, &post); err != nil {
	return web.Fail(err)
}
```

要把一篇已存在的文章转给另一位作者（例如，编辑把它转交出去时），先关联新作者，再用 [`model.Save`](/go/docs/models#saving-every-column) 保存文章：

```go
model.Associate(&post, "user", &author)

if err := model.Save(r, &post); err != nil {
	return web.Fail(err)
}
```

<a name="attaching-and-syncing-join-rows"></a>
## 附加与同步中间表记录

`has_many` 关联的外键位于关联表上，而 `belongs_to_many` 关联则把它的关联关系保存在中间表中，比如 `posts` 与 `tags` 之间的 `post_tag`。你不必自己插入和删除这些数据行，而是可以用 `model` 包中的函数来附加、分离、同步和切换它们。每个函数都接收一个上下文、一个指向模型的指针、关联的名称，以及关联模型或它们的 ID。

要把关联模型关联到某个模型上，把它们（或它们的 ID）传给 `model.Attach`。例如，一个每次点击都会保存的标签选择器，可以通过类似 `/posts/{post}/tags/{tag}` 的路由给文章添加一个标签：

```go
func AddTag(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	tag, err := model.FromRoute[models.Tag](r, "tag")
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Attach(r, &post, "tags", tag); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`Attach` 接收任意数量的已持久化模型或 ID：`model.Attach(r, &post, "tags", tag1, tag2)` 或 `model.Attach(r, &post, "tags", 1, 2)`。即使标签已经关联过，它也会插入一条中间表记录，而这次插入会因中间表的唯一索引而失败。如果其中某些标签可能已经关联过，请改用 `Sync`。

要移除关联关系而不删除关联模型本身，把模型或 ID 传给 `model.Detach`。它返回被删除的中间表记录数：

```go
removed, err := model.Detach(r, &post, "tags", tag)
```

当表单提交的是某个模型应当拥有的全部关联模型时（比如作者编辑文章时选定的标签），使用 `model.Sync`。它在一个事务中附加尚未关联的 ID，并分离已关联但不在列表中的 ID。要分离所有标签，同步一个空列表即可：

```go
type PostTags struct {
	TagIDs []int64 `json:"tag_ids"`
}

func (f *PostTags) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.TagIDs, rule.Max(20), rule.Each(model.Exists[models.Tag]())),
	)
}

func UpdateTags(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[PostTags]()
	if err != nil {
		return web.Fail(err)
	}

	if _, err := model.Sync(r, &post, "tags", form.TagIDs); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

如果你想翻转某些关联模型的关联状态，即分离已关联的、附加未关联的，使用 `model.Toggle`：

```go
_, err := model.Toggle(r, &post, "tags", []int64{tutorial.ID, release.ID})
```

`Sync` 和 `Toggle` 返回一个 `model.Changes`，它的 `Attached` 和 `Detached` 字段分别列出本次调用关联和解除关联的 ID。它的 `Updated` 字段列出那些原本已关联、且中间表记录被 [`SyncWith`](#writing-join-row-columns) 写入过的 ID。例如，你可以通知每个新添加标签的关注者：

```go
changes, err := model.Sync(r, &post, "tags", form.TagIDs)
if err != nil {
	return web.Fail(err)
}

if len(changes.Attached) > 0 {
	// 通知新标签的关注者...
}
```

<a name="writing-join-row-columns"></a>
### 写入中间表记录的列

中间表保存的内容往往不止两个键。例如，用户可能以某个级别持有每个角色，所以 `role_user` 在 `user_id` 和 `role_id` 之外还有一个 `level` 列。当管理员给用户授予角色时，管理页面也会设置级别。`model.AttachWith` 和 `model.SyncWith` 接收一个 map，把每个关联模型的 ID 映射到它的中间表记录的列值：

```go
type GrantRole struct {
	RoleID int64  `json:"role_id"`
	Level  string `json:"level"`
}

func (f *GrantRole) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.RoleID, rule.Required, model.Exists[models.Role]()),
		rule.Field(&f.Level, rule.Required, rule.In("owner", "member")),
	)
}

func Grant(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r, "user")
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[GrantRole]()
	if err != nil {
		return web.Fail(err)
	}

	err = model.AttachWith(r, &user, "roles", map[int64]db.Values{
		form.RoleID: {"level": form.Level},
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`SyncWith` 会把每个 ID 的列值写入它插入的中间表记录，以及它保留的中间表记录。所以，一个提交所有角色及其级别的表单，既能关联角色，又能更新它们的级别。与 `Sync` 一样，`SyncWith` 返回一个 `model.Changes`，它的 `Updated` 字段列出用户原本就持有、且级别被它写入过的角色。在下面的例子中，`owner` 和 `editor` 是 `models.Role` 值：

```go
changes, err := model.SyncWith(r, &user, "roles", map[int64]db.Values{
	owner.ID:  {"level": "owner"},
	editor.ID: {"level": "member"},
})
if err != nil {
	return web.Fail(err)
}

for _, roleID := range changes.Updated {
	// 把每个被设置的级别记录到审计日志中...
}
```

要修改某一条中间表记录的列而不附加或分离任何东西，把关联模型（或它的 ID）和新的列值传给 `model.UpdateJoinRow`。如果用户并不持有该角色，`UpdateJoinRow` 不会做任何改动：

```go
err := model.UpdateJoinRow(r, &user, "roles", owner, db.Values{"level": "member"})
```

要一步完成创建新角色并授予它，使授予失败时不会留下一个孤立的角色，请把两次写入包裹在一个[事务](/go/docs/database#transactions)中。把事务的 `ctx` 传给每一次写入：

```go
err := db.Transaction(r, func(ctx context.Context) error {
	role := models.Role{Name: "Billing"}
	if err := model.Create(ctx, &role); err != nil {
		return err
	}

	return model.AttachWith(ctx, &user, "roles", map[int64]db.Values{
		role.ID: {"level": "owner"},
	})
})
```

`db.Values` map 可以指定中间表的任意列。要在读取关联模型时一并读回这些列，并让 Laravel 设置中间表记录的 `created_at` 和 `updated_at` 列，请声明一个[中间表记录](#defining-join-row-models)。

<a name="defining-join-row-models"></a>
## 定义中间表模型

中间表记录保存了用户的级别之后，管理页面就会想要显示用户的每个角色及其级别。要在读取关联模型的同时读取中间表记录的列，需要声明两个结构体。第一个结构体为你用到的每个中间表记录列各声明一个字段。第二个结构体是关联的元素类型，它嵌入关联模型，并在一个标记了 `model:"join"` 的字段中持有中间表记录：

```go
// models/role.go
package models

import "time"

type Role struct {
	ID   int64  `json:"id"`
	Name string `json:"name"`
}

// Membership 是 role_user 的一行：用户在某个角色中的级别。
type Membership struct {
	Level     string    `json:"level"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

// UserRole 是用户的角色之一，附带它在 role_user 中的那一行。
type UserRole struct {
	Role
	Join Membership `json:"join" model:"join"`
}
```

中间表记录的字段与列的映射方式和模型的字段一样，所以 `CreatedAt` 读取 `created_at`。只需列出你需要的列。你也可以把键列 `user_id` 和 `role_id` 作为字段包含进来。

与模型一样，`CreatedAt` 和 `UpdatedAt` 字段会启用时间戳。关联的写入函数在插入中间表记录时会设置这两列，在修改中间表记录时会设置 `updated_at`，除非你为该列传入了自己的值。字段持有普通 `[]Role` 的关联没有声明中间表记录，所以它的写入不会触碰这些列。

然后把关联字段的类型设为该元素类型。这个关联读取的仍然是 `roles` 表，并以 `role_user` 作为它的中间表：

```go
// models/user.go
type User struct {
	ID int64 `json:"id"`
	// ...

	Roles []UserRole `json:"roles,omitzero" model:"belongs_to_many"`
}
```

<a name="accessing-join-row-attributes"></a>
### 访问中间表记录的属性

加载该关联时，Laravel 会在读取每个角色的同时读取它的中间表记录。由于 `UserRole` 嵌入了 `Role`，你可以直接读取角色的字段，并从它的 `Join` 字段读取中间表记录：

```go
func Show(r *web.Request) *web.Response {
	user, err := model.Query[models.User]().With("roles").FromRoute(r, "user")
	if err != nil {
		return web.Fail(err)
	}

	for _, role := range user.Roles {
		fmt.Println(role.Name, "as", role.Join.Level)
	}

	return web.JSON(user)
}
```

要把角色传给接收 `models.Role` 的函数，或者传给 `model.Update` 这样的写入操作，请传入 `role.Role`。

<a name="querying-join-rows-directly"></a>
### 直接查询中间表记录

有时你想要用户的角色及其中间表记录，但不想把角色加载到用户中，比如只显示一个长列表中的一页。把元素类型传给 `model.Related`。例如，下面的查询对用户的角色分页，每页 15 个，按每条成员关系的创建时间排序，并返回每个角色及其 `Membership`：

```go
roles, err := model.Related[models.UserRole](&user, "roles").
	Latest("role_user.created_at").
	Paginate(r, r.Page(15))
```

该查询读取的是 `roles` 表，但它的读取方法（比如 `Get`、`First`、`Find`、`ChunkByID` 和分页器）返回的是 `UserRole` 值。`Find` 按角色的 ID 读取一个已关联的角色及其中间表记录，当用户并不持有该角色时返回 `*db.NotFoundError`：

```go
role, err := model.Related[models.UserRole](&user, "roles").Find(r, 2)
```

这适用于每一个 `belongs_to_many` 关联，包括字段持有普通 `[]Role` 的关联。所以，如果只有少数页面需要中间表记录，关联字段可以保持为 `[]Role`，而 `model.Related[models.Role]` 读取的就是普通的角色。

<a name="filtering-and-ordering-by-join-row-columns"></a>
### 按中间表记录的列过滤和排序

有时你只需要中间表记录满足某个条件的关联模型，比如用户作为所有者的那些角色。`belongs_to_many` 关联的查询会连接中间表，所以只要给中间表的列加上表名前缀（`role_user.level`），就可以在子句中使用它们。这在 `model.Related` 查询中有效，在传给 `WithQuery`、`WithCountQuery`、`WhereHas` 和 `WhereDoesntHave` 的函数中也有效。例如，下面的查询加载每个用户作为所有者的角色，最新的排在前面：

```go
users, err := model.Query[models.User]().
	WithQuery("roles", func(q *model.Builder[models.UserRole]) *model.Builder[models.UserRole] {
		return q.WhereEq("role_user.level", "owner").Latest("role_user.created_at")
	}).
	Get(r)
```

要找出作为任意角色所有者的用户，在 `WhereHas` 中按中间表的列过滤：

```go
owners, err := model.Query[models.User]().
	WhereHas("roles", func(q *model.Builder[models.Role]) *model.Builder[models.Role] {
		return q.WhereEq("role_user.level", "owner")
	}).
	Get(r)
```

要在不加载角色的情况下检查某个用户的级别（例如，在[查询数据库的能力](/go/docs/authorization#abilities-that-query-the-database)中），对关联的查询加以过滤并调用 `Exists`。下面的查询检查用户是否是 `billing` 角色的所有者：

```go
isOwner, err := model.Related[models.Role](&user, "roles").
	WhereEq("name", "billing").
	WhereEq("role_user.level", "owner").
	Exists(r)
```

Laravel 把不带表名前缀的列名视为关联模型的列，并对照模型的字段检查该名称。Laravel 不会检查中间表列的名称，所以拼错的中间表列要到数据库执行查询时才会失败。

<a name="polymorphic-relationships"></a>
## 多态关联

有时一种模型会属于不止一种父模型。例如，你的应用可能允许用户同时评论博客文章和视频。多态关联不必为每种父模型各维护一张评论表，而是把所有评论都保存在一张 `comments` 表中。每一行记录该评论属于哪种模型，以及那个模型的键。

`comments` 表为父模型保存一个类型列和一个键列。在该表的迁移中，Schema 构造器的 `Morphs` 方法会添加这两列，并在这一对列上建立索引：

```go
// database/migrations/2026_11_13_090000_create_comments_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createCommentsTable(ctx context.Context) error {
	return schema.Create(ctx, "comments", func(table *schema.Blueprint) {
		table.ID()
		table.Text("body")
		table.Morphs("commentable")
		table.Timestamps()
	})
}
```

`Morphs("commentable")` 添加字符串类型的 `commentable_type` 和大整数类型的 `commentable_id`。当父模型使用 UUID 或 ULID 键时，使用 `UUIDMorphs` 或 `ULIDMorphs`；当某一行可能不属于任何模型时，使用对应的 `Nullable` 形式。

<a name="declaring-polymorphic-relationships"></a>
### 声明多态关联

评论的父模型可能是文章，也可能是视频，所以评论的关联字段持有一个 `*Post` 和 `*Video` 都实现了的接口。在 `Comment` 模型旁边声明这个接口，给接口一个未导出的方法，并用 `model:"morph_to"` 标记该字段：

```go
// models/comment.go
package models

import "time"

// Commentable 是用户可以评论的模型：*Post 或 *Video。
type Commentable interface{ commentable() }

type Comment struct {
	ID              int64     `json:"id"`
	Body            string    `json:"body"`
	CommentableType string    `json:"commentable_type"`
	CommentableID   int64     `json:"commentable_id"`
	CreatedAt       time.Time `json:"created_at"`
	UpdatedAt       time.Time `json:"updated_at"`

	Commentable Commentable `json:"commentable,omitzero" model:"morph_to"`
}
```

然后给每个父模型加上该接口的方法。有了这个方法，如果你试图把其他任何模型设为评论的父模型，编译器都会拒绝：

```go
// models/post.go
func (*Post) commentable() {}
```

```go
// models/video.go
func (*Video) commentable() {}
```

`morph_to` 字段读取以该字段命名的两个列，所以 `Commentable` 读取 `commentable_type` 和 `commentable_id`。如果这两列可为空，就把两个列字段都定义为指针，即 `*string` 和 `*int64`。

类型列保存的是每个模型的多态名称（morph name）。默认情况下，模型的多态名称是其类型名的蛇形命名形式，所以 `Post` 上的评论保存 `post`，`BlogPost` 上的评论保存 `blog_post`。因此，重命名 Go 类型会改变其数据行所需的名称。要保留数据行中已有的名称（例如，在你把 `Clip` 重命名为 `Video` 之后），给模型加一个 `MorphName` 方法：

```go
// models/video.go
func (Video) MorphName() string { return "clip" }
```

Go 无法列出实现了某个接口的类型，所以你要在 `bootstrap/app.go` 中应用选项的 `Morphs` 字段里，列出类型列可能指向的每一个模型。每个 `morph_to` 关联会读取 `Morphs` 中实现了其接口的模型：

```go
// bootstrap/app.go
return laravel.Options{
	// ...
	Morphs: []any{models.Post{}, models.Video{}},
}
```

如果某一行的类型列保存的名称没有被 `Morphs` 中的任何模型使用，读取该行时会失败并返回错误。

接下来，在每个父模型上声明关联的另一侧。`morph_many` 字段的 `name` 选项指定关联模型上的 `morph_to` 关联，所以 `name=commentable` 指的是 `Comment` 的 `Commentable` 字段：

```go
// models/post.go
type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title"`

	Comments []Comment `json:"comments,omitzero" model:"morph_many,name=commentable"`
	Image    *Image    `json:"image,omitzero" model:"morph_one,name=imageable"`
}
```

当父模型最多只有一条关联数据行时（比如文章的封面图），`morph_one` 关联遵循与 `morph_many` 相同的模式。在这个例子中，`Image` 有 `ImageableType` 和 `ImageableID` 字段，以及一个名为 `Imageable` 的 `morph_to` 字段，就像 `Comment` 有 `Commentable` 一样。

你可以像使用 `has_many` 和 `has_one` 关联一样，把 `morph_many` 和 `morph_one` 关联与 `With`、`Has`、`WhereHas`、`WithCount`、`model.Related` 和 `model.CreateRelated` 一起使用。它们只读取类型列保存着父模型多态名称的数据行，所以视频的评论绝不会出现在 ID 相同的文章下面：

```go
post, err := model.Query[models.Post]().With("comments", "image").FromRoute(r, "post")
if err != nil {
	return web.Fail(err)
}

recent, err := model.Related[models.Comment](&post, "comments").Latest("created_at").Limit(10).Get(r)
```

在 `morph_one` 关联上，你也可以使用 [`of_many`](#has-one-of-many) 来选取一条最具代表性的记录（比如文章的最新图片）：

```go
LatestImage *Image `json:"latest_image,omitzero" model:"morph_one,name=imageable,of_many=latest"`
```

<a name="loading-polymorphic-relationships"></a>
### 加载多态关联

你可以像加载 `belongs_to` 关联一样，用 `With` 加载 `morph_to` 关联。例如，一个显示最新评论的页面可能要在每条评论下面显示文章的标题或视频的名称。由于 `Commentable` 字段持有的是指向任意一种父模型的指针，请使用类型 switch 来取得具体的模型：

```go
func Index(r *web.Request) *web.Response {
	comments, err := model.Query[models.Comment]().
		With("commentable").
		Latest("created_at").
		Limit(50).
		Get(r)
	if err != nil {
		return web.Fail(err)
	}

	for _, comment := range comments {
		switch parent := comment.Commentable.(type) {
		case *models.Post:
			fmt.Println(comment.Body, "on", parent.Title)
		case *models.Video:
			fmt.Println(comment.Body, "on", parent.Name)
		}
	}

	return web.JSON(comments)
}
```

Laravel 为评论所指向的每种类型各执行一次查询，所以加载 50 条分别位于文章和视频上的评论需要三次查询。如果评论的父模型已被删除，该评论加载出的 `Commentable` 为 nil。

每种父模型都有它自己的关联，比如文章的作者或视频的频道。要加载这些关联，为每个需要加载关联的父模型各调用一次 `WithQuery`。Laravel 只会在针对该函数所属模型的查询上运行该函数。下面的查询加载每条评论及其父模型，以及每篇文章的作者、每个视频的频道和标签：

```go
comments, err := model.Query[models.Comment]().
	WithQuery("commentable", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.With("user")
	}).
	WithQuery("commentable", func(q *model.Builder[models.Video]) *model.Builder[models.Video] {
		return q.With("channel", "tags")
	}).
	Get(r)
```

带点号的名称不能越过 `morph_to` 关联，因为每种父模型拥有的关联各不相同。所以 `With("commentable.user")` 会 panic 并提示你使用 `WithQuery`。

你也可以用 `model.Load`、`model.LoadMany` 和 `model.LoadManyMissing` 为已有的评论加载 `morph_to` 关联。要查找某条评论的父模型而不把它加载到评论中，把评论的类型列和键列传给 [`model.FindMorph`](#writing-polymorphic-relationships)：

```go
parent, err := model.FindMorph[models.Commentable](r, comment.CommentableType, comment.CommentableID)
```

`morph_to` 关联只指向一个模型，所以 `WithCount("commentable")` 会 panic。要检查评论的父模型是否存在，请改用 `Has` 过滤。

<a name="filtering-polymorphic-relationships"></a>
### 按关联所指向的模型过滤

你可以像按其他关联过滤一样按 `morph_to` 关联过滤。`Has("commentable")` 保留父模型仍然存在的评论，`DoesntHave("commentable")` 保留父模型已不存在的评论。要按父模型的列过滤，给 `WhereHas` 传入一个接收某一种父模型构造器的函数。这样 `WhereHas` 就只保留该种模型上的评论。例如，下面的查询找出标题中提到 Go 的文章上的评论，并跳过视频上的所有评论：

```go
aboutGo, err := model.Query[models.Comment]().
	WhereHas("commentable", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereLike("title", "%Go%", false)
	}).
	Get(r)
```

要在一个查询中匹配不止一种父模型，用 `OrWhereHas` 连接第二个 `WhereHas`。例如，下面的查询找出标题中提到 Go 的文章上的评论，以及名称中提到 Go 的视频上的评论：

```go
aboutGo, err := model.Query[models.Comment]().
	WhereHas("commentable", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereLike("title", "%Go%", false)
	}).
	OrWhereHas("commentable", func(q *model.Builder[models.Video]) *model.Builder[models.Video] {
		return q.WhereLike("name", "%Go%", false)
	}).
	Get(r)
```

要查找你已有的某个模型上的评论，把父模型传给 `WhereBelongsTo`。它同时比较类型列和键列，所以与该文章 ID 相同的视频不会被匹配：

```go
comments, err := model.Query[models.Comment]().WhereBelongsTo("commentable", &post).Get(r)
```

`model.Related[models.Comment](&post, "comments")` 则是从父模型一侧读取同样的数据行。

要在手头没有模型的情况下按父模型的种类过滤，把类型列与 `model.MorphName` 返回的多态名称进行比较。下面的查询找出视频上的所有评论：

```go
onVideos, err := model.Query[models.Comment]().
	WhereEq("commentable_type", model.MorphName[models.Video]()).
	Get(r)
```

<a name="writing-polymorphic-relationships"></a>
### 写入多态关联

当你[通过父模型的关联创建评论](#creating-related-models)时，Laravel 会同时设置类型列和键列。例如，下面的代码在一篇文章上创建一条评论：

```go
comment := models.Comment{Body: form.Body}
if err := model.CreateRelated(r, &post, "comments", &comment); err != nil {
	return web.Fail(err)
}
```

要直接设置父模型，把任何实现了该接口的模型传给 `model.Associate`。它会设置类型列和键列，并把父模型的一份副本放进 `Commentable` 字段，所以之后读取 `comment.Commentable` 不会执行任何查询：

```go
comment := models.Comment{Body: "Great video!"}
model.Associate(&comment, "commentable", &video)

if err := model.Create(r, &comment); err != nil {
	return web.Fail(err)
}
```

要把评论移到另一个父模型上，先关联新的父模型，再用 `model.Save(r, &comment)` 保存评论。

有时父模型由表单指定。例如，图片的编辑表单可能让用户从列表中选择拥有该图片的文章或用户。把父模型的类型和键作为表单字段接收，并用 `model.FindMorph` 查找父模型。它的类型参数是 `morph_to` 关联的接口，并且它只会查找 `Morphs` 中实现了该接口的模型：

```go
type ImageOwner struct {
	ImageableType string `json:"imageable_type"`
	ImageableID   int64  `json:"imageable_id"`
}

func (f *ImageOwner) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.ImageableType, rule.Required, rule.In("post", "user")),
		rule.Field(&f.ImageableID, rule.Required),
	)
}

func UpdateOwner(r *web.Request) *web.Response {
	image, err := model.FromRoute[models.Image](r, "image")
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[ImageOwner]()
	if err != nil {
		return web.Fail(err)
	}

	owner, err := model.FindMorph[models.Imageable](r, form.ImageableType, form.ImageableID)
	if err != nil {
		return web.Fail(err)
	}

	model.Associate(&image, "imageable", owner)

	if err := model.Save(r, &image); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

如果该类型不对应该接口的任何模型，或者该模型中没有哪一行拥有这个键，`FindMorph` 会返回 `*db.NotFoundError`。把这个错误传给 `web.Fail` 会响应 404。

<a name="many-to-many-polymorphic-relationships"></a>
### 多对多多态关联

标签是多对多多态关联的常见用途。例如，一篇文章可以有多个标签，一个视频也可以有多个标签，而每个标签可以出现在多篇文章和多个视频上。一张 `taggables` 中间表保存所有的关联关系。每一行保存标签的键，以及该标签所在模型的类型和键：

```go
func createTaggablesTable(ctx context.Context) error {
	return schema.Create(ctx, "taggables", func(table *schema.Blueprint) {
		table.ForeignID("tag_id").Constrained().CascadeOnDelete()
		table.Morphs("taggable")

		table.Unique("tag_id", "taggable_type", "taggable_id")
	})
}
```

每个可以被打标签的模型声明一个 `morph_to_many` 关联，而 `Tag` 模型为它所标记的每种类型各声明一个 `morphed_by_many` 关联。`name` 选项是中间表类型列和键列的前缀，所以 `name=taggable` 读取 `taggable_type` 和 `taggable_id`：

```go
// models/post.go
Tags []Tag `json:"tags,omitzero" model:"morph_to_many,name=taggable"`
```

```go
// models/tag.go
type Tag struct {
	ID   int64  `json:"id"`
	Name string `json:"name"`

	Posts  []Post  `json:"posts,omitzero" model:"morphed_by_many,name=taggable"`
	Videos []Video `json:"videos,omitzero" model:"morphed_by_many,name=taggable"`
}
```

默认情况下，中间表的名称是 `name` 的复数形式，所以 `taggable` 变成 `taggables`。标签的列是标签模型名称的蛇形命名形式加上 `_id`，所以 `Tag` 读取 `tag_id`。如果你的表或列使用了其他名称，请设置 `table`，并在 `morph_to_many` 上设置 `related_column`，或在 `morphed_by_many` 上设置 `parent_column`。这些关联的每一侧都在字段中指明了自己的模型类型，所以它们既不需要接口，也不需要在 `Morphs` 中登记。

这些关联的工作方式与 [`belongs_to_many`](#belongs-to-many) 关联相同，包括[持有中间表记录](#defining-join-row-models)的元素类型。它们只读取保存着该模型多态名称的中间表记录。`model.Attach`、`Detach`、`Sync`、`Toggle`、`UpdateJoinRow` 和 `CreateRelated` 会替你写入 `taggable_type` 列，所以同步文章的标签绝不会影响视频的标签：

```go
if _, err := model.Sync(r, &post, "tags", form.TagIDs); err != nil {
	return web.Fail(err)
}

if err := model.Attach(r, &video, "tags", tag.ID); err != nil {
	return web.Fail(err)
}
```

<a name="serializing-relationships"></a>
## 序列化关联

当你以 JSON 形式返回模型时（通过 `web.JSON` 或放在 [Inertia](/go/docs/inertia) 的 props 中），每个已加载的关联都会以其字段的 `json` 名称进行编码。因此页面无需专门的响应结构体就能拿到关联模型。由于未加载的关联为 nil，`json` 标签中的 `omitzero` 会把它排除在外，响应中只包含你加载过的关联：

```go
func Show(r *web.Request) *web.Response {
	user, err := model.Query[models.User]().With("posts").FromRoute(r, "user")
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

这个处理器返回用户以及已加载的 `posts` 数组。已加载但没有任何模型的关联会编码为 `[]`：

```json
{
	"id": 1,
	"name": "Taylor",
	"posts": [
		{
			"id": 1,
			"user_id": 1,
			"title": "Hello"
		}
	]
}
```

已加载但没有关联模型的 `belongs_to` 或 `has_one` 关联同样为 nil，所以 `omitzero` 也会把它排除在外。如果不加 `omitzero`，每个未加载的关联都会编码为 `null`。关联模型遵循与你返回的模型相同的[序列化规则](/go/docs/models#serializing-models)，所以关联模型中标记了 `json:"-"` 的字段不会离开服务器。

#### 序列化聚合

计数或聚合会以其字段的 `json` 名称（`comments_count` 或 `posts_votes`）进行编码，与模型的列并列：

```json
{
	"id": 1,
	"title": "Hello",
	"comments_count": 3
}
```

由于 `*int` 和 `*bool` 这样的指针字段在查询加载它们之前保持为 nil，`omitzero` 会把未加载的计数和聚合排除在 JSON 响应之外。已加载且值为零的计数仍会编码为 `"comments_count": 0`，已加载但没有关联模型的存在性检查仍会编码为 `"has_posts": false`。如果你改用普通的 `int` 或 `bool` 来声明聚合，那么没有加载它的查询仍会向客户端发送 `0` 或 `false`，而加上 `omitzero` 又会把已加载的零值和 `false` 值也一并省略。

#### 序列化中间表记录

当关联的元素类型[持有中间表记录](#defining-join-row-models)时，每个关联模型在编码时会把它的中间表记录嵌套在中间表记录字段的 `json` 名称之下（例如 `join`）：

```json
{
	"id": 1,
	"name": "Taylor",
	"roles": [
		{
			"id": 2,
			"name": "admin",
			"join": {
				"level": "owner",
				"created_at": "2026-11-10T09:00:00Z",
				"updated_at": "2026-11-10T09:00:00Z"
			}
		}
	]
}
```

#### 序列化多态关联

已加载的 `morph_to` 关联会编码为它所持有的模型，不带指明模型类型的字段。要分辨父模型是哪一种模型，请读取评论的类型列（视频对应 `"commentable_type": "clip"`）：

```json
{
	"id": 4,
	"body": "Great video!",
	"commentable_type": "clip",
	"commentable_id": 1,
	"commentable": {
		"id": 1,
		"name": "Intro"
	}
}
```
