# 数据库：模型工厂

- [简介](#introduction)
- [定义工厂](#defining-factories)
    - [工厂的存放位置](#where-factories-live)
    - [工厂中的父模型](#parents-in-a-factory)
    - [工厂状态](#factory-states)
- [使用工厂创建模型](#creating-models-with-factories)
    - [在填充器中使用工厂](#using-factories-in-seeders)
    - [覆盖列的值](#overriding-columns)
    - [构建模型而不保存](#making-models-without-saving-them)
    - [序列](#sequences)
- [工厂关联](#factory-relationships)
    - [一对一与一对多](#has-one-and-has-many)
    - [从属关联](#belongs-to)
    - [多对多](#belongs-to-many)
    - [复用模型](#recycling-models)
- [创建后回调](#after-creating-callbacks)
- [批量插入大量数据行](#inserting-many-rows)
- [假数据](#fake-data)
    - [唯一值](#unique-values)
    - [密码](#passwords)
    - [可重现的值](#repeatable-values)
- [使用工厂进行测试](#testing-with-factories)

<a name="introduction"></a>
## 简介

在测试应用或填充数据库时，你经常需要一些贴近真实的数据行，比如授权测试需要一个用户和一篇文章，本地演示需要五十个用户。在每个测试里把每一列都写出来会增加大量样板代码，而且一旦新增一个必填列，所有这些测试都会失败。

模型工厂为每个模型的每一列提供合理的默认值，这样测试和填充器只需设置它们关心的列。在测试中，你通过测试客户端创建模型：

```go
user := client.Create(factories.User)
posts := client.CreateMany(3, factories.Post.For("user", user))
```

新应用在 `database/factories/user.go` 中自带了 `User` 模型的工厂：

```go
// database/factories/user.go
package factories

import (
	"go.laravel.com/factory"

	"app/models"
)

// User 生成一个已验证邮箱的用户，其密码为 "password"。
var User = factory.New(func(fake *factory.Faker) models.User {
	return models.User{
		Name:            fake.Name(),
		Email:           fake.Unique().Email(),
		EmailVerifiedAt: new(fake.Now()),
		Password:        fake.Password(),
	}
})

// Unverified 把用户的邮箱地址设为未验证。
func Unverified(_ *factory.Faker, user *models.User) {
	user.EmailVerifiedAt = nil
}
```

`factory.New` 接收工厂的定义，即一个函数，它接收用于生成[假数据](#fake-data)的 `*factory.Faker`，并返回带有默认值的模型。`factory.New` 返回一个 `*factory.Factory[models.User]`，你把它保存在包级变量中。`Unverified` 是一个可复用的[状态](#factory-states)，也就是一个普通函数，用来修改工厂构建出的模型。工厂和状态都不需要在任何地方注册。

工厂使用 [`model.Create`](/go/docs/models#creating-models) 插入模型，因此[钩子](/go/docs/models#hooks)、[事件](/go/docs/models#events)、时间戳和数据库默认值的行为与在处理器中一致。每次 `Create` 或 `CreateMany` 调用都在单个事务中执行，所以模型及其父模型、子模型会一起提交或一起回滚。

<a name="defining-factories"></a>
## 定义工厂

<a name="where-factories-live"></a>
### 工厂的存放位置

把每个模型的工厂及其状态放在 `database/factories` 中，文件以模型命名（例如 `database/factories/post.go`）。该目录下的每个文件都属于 `factories` 包，因此测试和填充器只需导入一次 `app/database/factories`，就能按名称访问每个工厂，比如 `factories.Post`。

工厂定义要为数据库中没有默认值的每一列赋值。ID 和时间戳由数据库和 `model.Create` 填充，无需设置；标记了 `db:",default"` 的列也不用设置。当你给模型新增一个必填列时，也要把它加到该模型的工厂中，这样使用该工厂的测试才能继续通过。

<a name="parents-in-a-factory"></a>
### 工厂中的父模型

文章属于用户，所以文章工厂需要为它创建的每篇文章准备一个用户。例如，下面是一个 `Post` 模型的工厂，该模型与[模型关联指南](/go/docs/model-relationships#belongs-to)中的类似，有一个 `UserID` 列、一个可为 NULL 的 `PublishedAt` 列，以及一个标记了 `model:"belongs_to"` 的 `User` 字段。在工厂末尾加上 `For("user", User)`，每篇文章就会拥有一个属于自己的用户：

```go
// database/factories/post.go
package factories

import (
	"go.laravel.com/factory"

	"app/models"
)

// Post 生成一篇草稿文章，并带有一个属于它自己的用户。
var Post = factory.New(func(fake *factory.Faker) models.Post {
	return models.Post{Title: fake.Sentence()}
}).For("user", User)
```

工厂在插入每篇文章之前，会在同一个事务中用 `User` 工厂创建一个用户，设置文章的 `user_id`，并把该用户放进文章的 `User` 字段。只要调用方自己提供了用户，无论是通过后续的 [`For`](#belongs-to)、[`Has`](#has-one-and-has-many)，还是通过设置 `UserID` 的状态，Laravel 都会完全跳过 `User` 工厂。

[`morph_to`](/go/docs/model-relationships#polymorphic-relationships) 关联同样接受工厂，所以评论工厂可以以 `For("commentable", Post)` 结尾，而调用 `For("commentable", video)` 的测试则会把评论挂到一个视频上。

<a name="factory-states"></a>
### 工厂状态

工厂状态让你可以定义对模型默认值的可复用修改，比如一篇已发布的文章，或一个尚未验证邮箱地址的用户。把每个状态写成一个函数，它接收 faker 和指向模型的指针，并设置它要修改的列：

```go
// database/factories/post.go
func Published(fake *factory.Faker, post *models.Post) {
	post.PublishedAt = new(fake.Now().AddDate(0, 0, -1))
}

func Scheduled(fake *factory.Faker, post *models.Post) {
	post.PublishedAt = new(fake.Future(7 * 24 * time.Hour))
}
```

要应用状态，把它们传给工厂的 `State` 方法。状态在定义之后按传入顺序执行，所以当两个状态设置同一列时，以后一个状态的值为准：

```go
post := client.Create(factories.Post.State(factories.Published))
```

如果状态需要调用方提供一个值（比如文章的标题），就写一个接收该值并返回状态的函数：

```go
// database/factories/post.go
func Titled(title string) func(*factory.Faker, *models.Post) {
	return func(_ *factory.Faker, post *models.Post) {
		post.Title = title
	}
}
```

然后像传递其他状态一样，把返回的状态传给 `State`：`factories.Post.State(factories.Titled("Hello"))`。

工厂的方法会返回一个新工厂，而不会改动你调用它们的那个工厂。如果多个测试使用同一种变体，你可以只调用一次 `State`，并把新工厂保存在变量中：

```go
// database/factories/post.go
var PublishedPost = Post.State(Published)
```

> [!NOTE]
> 设置时间的状态应当从 `fake.Now()`、`fake.Past` 或 `fake.Future` 读取时间，而不是从 `time.Now()` 读取。faker 以应用的时钟为基准计时，所以在[时间旅行](/go/docs/testing#time-travel)的测试中，`Published` 仍然会把文章的日期设为测试时间的前一天。

<a name="creating-models-with-factories"></a>
## 使用工厂创建模型

在测试中，使用测试客户端的 `Create` 和 `CreateMany` 方法创建模型。`Create` 插入单个模型，并按数据库中存储的样子返回它，包含 ID、时间戳和默认值。`CreateMany` 插入你指定数量的模型并返回一个切片：

```go
user := client.Create(factories.User)

users := client.CreateMany(3, factories.User.State(factories.Unverified))
```

这两个方法都通过客户端的数据库插入数据，因此配合 [`laraveltest.RefreshDatabase`](/go/docs/testing#refreshing-the-database) 使用时，这些数据行会在测试结束时消失。插入失败时，两者都会让测试失败，所以你不用检查错误。`CreateMany` 在一个事务中创建所有模型，因此只要有一次插入失败，就不会留下任何模型。

<a name="using-factories-in-seeders"></a>
### 在填充器中使用工厂

[填充器（seeder）](/go/docs/seeding)没有测试客户端，所以它调用工厂自身的 `Create`、`CreateMany` 和 `InsertMany` 方法，这些方法接收一个 `context.Context` 并返回错误。这些方法通过该上下文写入，因此数据行会加入填充器的事务。例如，下面的填充器创建十个用户，每个用户有三篇文章：

```go
// database/seeders/users.go
package seeders

import (
	"context"

	"app/database/factories"
)

func users(ctx context.Context) error {
	_, err := factories.User.Has("posts", 3, factories.Post).CreateMany(ctx, 10)

	return err
}
```

同一次 `db:seed` 运行中的所有工厂共享这次运行的 faker，因此 faker 的[唯一值](#unique-values)不会在不同填充器之间重复，并且它只对[密码](#passwords)做一次哈希。

> [!NOTE]
> 工厂会为它创建的每个模型分发[模型事件](/go/docs/models#events)，因此监听器可能会给每个填充出来的用户发送欢迎邮件。要在填充时不触发事件，请传入 `event.Muted(ctx)` 来代替 `ctx`。

<a name="overriding-columns"></a>
### 覆盖列的值

要为某一次调用设置特定的列（例如，测试要在个人资料页上检查的用户名），在工厂后面传入一个函数字面量。该函数接收的是工厂状态执行之后的模型，并且编译器会检查每个字段的名称和类型：

```go
taylor := client.Create(factories.User, func(u *models.User) {
	u.Name = "Taylor"
	u.Email = "taylor@laravel.com"
})
```

你可以把覆盖与 [`Has`](#has-one-and-has-many) 组合起来，同时创建关联模型：

```go
user := client.Create(factories.User.Has("posts", 3, factories.Post), func(u *models.User) {
	u.Name = "Taylor"
})
```

传给 `CreateMany` 的覆盖会应用到它创建的每个模型上。要给每个模型设置不同的值，请改用[序列](#sequences)。

<a name="making-models-without-saving-them"></a>
### 构建模型而不保存

有些代码接收模型但从不读取数据库，比如[策略（policy）](/go/docs/authorization)或格式化用户姓名的函数。对于这类代码，`Make` 会按定义和状态构建模型，但不插入数据库，因此它的 ID 为零：

```go
post := client.Make(factories.Post.State(factories.Published))
```

`Make` 不会创建父模型，所以上面的文章没有用户，除非你给 `For` 传入一个已存在的用户。

<a name="sequences"></a>
### 序列

当某一列需要在逐个创建的模型之间变化时，使用 `Sequence`。该函数接收 faker、每个模型，以及该模型在本次调用中从零开始的索引。例如，下面的代码创建十个用户，其中每隔一个用户是未验证的：

```go
users := client.CreateMany(10, factories.User.Sequence(func(_ *factory.Faker, user *models.User, i int) {
	if i%2 == 1 {
		user.EmailVerifiedAt = nil
	}
}))
```

<a name="factory-relationships"></a>
## 工厂关联

大多数测试都需要关联的数据行，比如一个有几篇文章的用户，或一篇带标签的文章。工厂的关联方法会在创建模型的同时创建这些数据行。每个方法都接收蛇形命名（snake case）的关联字段名，与 `model.Load` 一样（`User` 对应 `"user"`，`Posts` 对应 `"posts"`）。如果模型没有该名称的关联，或者关联的类型不对，方法会 panic 并给出说明如何修复的消息，因此第一个使用该工厂的测试就能发现错误。

<a name="has-one-and-has-many"></a>
### 一对一与一对多

使用 `Has` 通过 `has_one` 或 `has_many` 关联为每个模型创建关联的子模型。给 `Has` 传入关联名、要创建的子模型数量以及它们的工厂：

```go
user := client.Create(factories.User.Has("posts", 3, factories.Post.State(factories.Published)))

fmt.Println(len(user.Posts)) // 3
```

Laravel 会把每个子模型的外键设为新父模型的 ID，所以文章工厂自身的 `For("user", User)` 不会再创建另一个用户。返回的模型持有工厂写入的关联，因此 `user.Posts` 中有这三篇文章，每篇文章的 `User` 中也有这个新用户，无需额外查询。通过 `morph_one` 或 `morph_many` 关联创建的子模型，其类型列和 `morph_to` 字段也会被设置。你可以嵌套调用 `Has` 来构建多层级的树：

```go
users := client.CreateMany(5, factories.User.Has(
	"posts", 3, factories.Post.Has("comments", 2, factories.Comment),
))
```

这会在一个事务中创建 5 个用户、15 篇文章和 30 条评论。

由于 [`has_one`](/go/docs/model-relationships#has-one-and-has-many) 关联只持有单个模型（比如用户的 `Profile *Profile` 字段），请使用 `HasOne`：

```go
user := client.Create(factories.User.HasOne("profile", factories.Profile))
```

<a name="belongs-to"></a>
### 从属关联

使用 `For` 通过 `belongs_to` 关联为创建的模型指定父模型。`For` 既接受已存在的模型，也接受另一个工厂：

```go
user := client.Create(factories.User)

posts := client.CreateMany(3, factories.Post.For("user", user))

posts = client.CreateMany(3, factories.Post.For("user", factories.User.State(factories.Unverified)))
```

第一次调用把三篇文章都交给 `user`。第二次调用为每篇文章创建一个未验证的用户。在这两次调用中，`Post` 工厂里的 `For("user", User)` 都不会执行，因为针对同一关联的后一个 `For` 会替换它。要让多个模型共用一个新的父模型，请像第一次调用那样，先创建父模型再传入该模型。

`For` 也接受 [`morph_to`](/go/docs/model-relationships#polymorphic-relationships) 关联，可以传入实现了该关联接口的任意模型或其工厂。`For` 会在设置键的同时设置类型列：

```go
video := client.Create(factories.Video)

comments := client.CreateMany(3, factories.Comment.For("commentable", video))

comments = client.CreateMany(3, factories.Comment.For("commentable", factories.Post))
```

第一次调用把三条评论都挂到 `video` 上，第二次调用为每条评论创建一篇文章。如果传给 `For` 的模型 ID 为零，`For` 会 panic，因为尚不存在的模型不能作为父模型。请先创建该模型，或者传入它的工厂。

<a name="belongs-to-many"></a>
### 多对多

通过 `belongs_to_many` 关联，`Has` 会创建新的关联模型，并用一条中间表记录把每个模型关联起来。要关联已存在的模型，把这些模型（或它们的键）传给 `Attach`：

```go
post := client.Create(factories.Post.Has("tags", 3, factories.Tag))

tags := client.CreateMany(3, factories.Tag)

posts := client.CreateMany(5, factories.Post.Attach("tags", tags[0], tags[1], tags[2]))
```

第二次调用把同样的三个标签关联到五篇文章中的每一篇，并且返回的每篇文章都持有它的标签。要设置中间表上的额外列，比如标签是否在文章上置顶，请使用 `HasWith`，它接收一个函数，该函数根据关联模型从零开始的索引返回每条中间表记录的值。在下面的例子中，第一个标签被置顶，第二个没有：

```go
post := client.Create(factories.Post.HasWith("tags", 2, factories.Tag, func(i int) db.Values {
	return db.Values{"pinned": i == 0}
}))
```

要在关联已存在的标签时设置中间表记录的列，给 `AttachWith` 传入一个从每个标签的键到其值的 map，与 [`model.AttachWith`](/go/docs/model-relationships#writing-join-row-columns) 接收的参数一样：

```go
posts := client.CreateMany(5, factories.Post.AttachWith("tags", map[int64]db.Values{
	tags[0].ID: {"pinned": true},
	tags[1].ID: {"pinned": false},
}))
```

`Has` 和 `Attach` 也适用于 [`morph_to_many` 和 `morphed_by_many`](/go/docs/model-relationships#many-to-many-polymorphic-relationships) 关联，并会在每条中间表记录上设置类型列。

<a name="recycling-models"></a>
### 复用模型

当评论同时属于用户和文章，而文章也属于用户时，用评论工厂创建评论通常会创建两个不同的用户。`Recycle` 会把一个已存在的模型交给本次创建中的每一个 `For`（包括父模型自身工厂中的 `For`），只要该 `For` 原本会创建同类型的模型：

```go
user := client.Create(factories.User)

comments := client.CreateMany(3, factories.Comment.Recycle(user))
```

现在每条评论和每篇文章都属于 `user`。`Recycle` 也会作用到你传给 `For` 的工厂，因此 `factories.Comment.For("commentable", factories.PublishedPost).Recycle(user)` 会为每条评论创建一篇由 `user` 发布的已发布文章。你也可以给 `Recycle` 传入一个切片（比如 `users`），让它为每个父模型随机挑选其中一个模型。

<a name="after-creating-callbacks"></a>
## 创建后回调

当创建模型所需的工作超出了它的列和直接关联时，使用 `AfterCreating` 在本次创建的事务内针对每个已创建的模型运行一个函数。例如，下面的 `Admin` 工厂会查找或创建一个共享的 `admin` 角色，并把它关联到它创建的每个用户：

```go
// database/factories/user.go
var Admin = User.AfterCreating(func(ctx context.Context, user *models.User) error {
	role, _, err := model.FirstOrCreate[models.Role](ctx, db.Values{"name": "admin"}, nil)
	if err != nil {
		return err
	}

	return model.Attach(ctx, user, "roles", role)
})
```

该函数接收每个模型时，工厂通过 `Has` 写入的关联已经加载好了。请使用函数的 `ctx` 进行写入，这样这些工作会加入本次创建的事务。如果函数返回错误，整个创建都会回滚，调用方会得到该错误。

<a name="inserting-many-rows"></a>
## 批量插入大量数据行

在填充成千上万行数据、且不需要把它们作为模型取回时，调用 `InsertMany` 而不是 `CreateMany`。它使用分批的多行插入来写入数据，并且只返回一个错误。例如，下面的[填充器](#using-factories-in-seeders)把一万条评论分散到十个用户和五十篇文章上：

```go
func comments(ctx context.Context) error {
	users, err := factories.User.CreateMany(ctx, 10)
	if err != nil {
		return err
	}

	posts, err := factories.Post.Recycle(users).CreateMany(ctx, 50)
	if err != nil {
		return err
	}

	return factories.Comment.Recycle(users, posts).InsertMany(ctx, 10_000)
}
```

`InsertMany` 会设置时间戳，但会跳过钩子、事件和 `AfterCreating` 回调。由于它无法创建关联模型，请为工厂提供已存在的父模型，方式可以是 `Recycle`、传给 `For` 的模型，或设置外键的状态。否则，`InsertMany` 会在写入任何数据行之前返回错误。在测试中，`client.InsertMany` 以同样的方式写入数据行，并在出错时让测试失败。

<a name="fake-data"></a>
## 假数据

工厂定义、状态和序列都会接收一个 `*factory.Faker`，它在每次运行时生成贴近真实的随机值：

| 方法 | 返回值 |
| --- | --- |
| `Name()`, `FirstName()`, `LastName()`, `UserName()` | 人名，或人名的一部分 |
| `Email()` | 位于 `example.com`、`example.org` 或 `example.net` 的地址，这些地址无法接收邮件 |
| `Word()`, `Words(5)`, `Slug()`, `Sentence()`, `Paragraph()`, `Paragraphs(3)` | Lorem ipsum 文本；slug 则是用连字符连接的三个单词 |
| `Number(1, 100)`, `Decimal(1, 999, 2)`, `Float(0, 5)` | 范围内的一个 `int`、一个小数点后有两位的 `numeric.Decimal`，或一个 `float64` |
| `Boolean(25)` | 有 25% 的概率为 `true` |
| `Pick("draft", "review", "live")` | 这些值中的一个 |
| `Past(30 * 24 * time.Hour)`, `Future(7 * 24 * time.Hour)`, `Between(start, end)` | 一个早于或晚于应用时间的 `time.Time`，或介于两个时间之间的 `time.Time` |
| `PastDate(30 * 24 * time.Hour)`, `FutureDate(365 * 24 * time.Hour)`, `DateBetween(start, end)` | 一个早于或晚于今天的 `date.Date`，或介于两个日历日期之间的 `date.Date` |
| `Company()`, `StreetAddress()`, `City()`, `State()`, `PostalCode()`, `Country()`, `CountryCode()`, `PhoneNumber()` | 通讯录类数据 |
| `URL()`, `IPv4()`, `IPv6()` | 保留给示例和文档使用的 Web 地址与网络地址 |
| `UUID()`, `ULID()`, `Alphanumeric(10)` | 标识符 |
| `Password()` | `"password"` 的哈希值 |

<a name="unique-values"></a>
### 唯一值

对于带唯一索引的列，比如 `email`，在方法前调用 `Unique()`，这样 faker 就不会给出两次相同的值：

```go
Email: fake.Unique().Email(),
```

当生成的值连续多次重复时，`Unique()` 会追加一个数字（比如 `ayla.hirthe.2@example.net`），因此永远不会用尽。`Unique().Number(..)` 和 `Unique().Alphanumeric(..)` 无法在不改变值的形态的前提下追加数字，所以当它们的取值范围接近耗尽时会 panic。注意，`Unique()` 只跟踪 faker 生成过的值，不跟踪数据库表中已有的数据行。

<a name="passwords"></a>
### 密码

`Password()` 返回 `"password"` 的 bcrypt 哈希值，因此测试可以用这个密码以工厂创建的用户身份登录。faker 使用应用的[哈希器](/go/docs/hashing)只对密码做一次哈希并复用结果，所以创建 1,000 个测试用户只需计算一次哈希，而不是 1,000 次。

<a name="repeatable-values"></a>
### 可重现的值

当测试因某个假数据值而失败时，你会希望下一次运行仍然在这个值上失败。测试客户端用测试的名称作为 faker 的种子，因此同一个测试每次运行都会得到相同的假数据值。

如果你希望在测试之外也得到相同的值（例如，在构建演示数据库的填充器中），可以通过 `factory.WithFaker` 给工厂提供一个带有自定义 `Seed` 的 faker：

```go
ctx = factory.WithFaker(ctx, &factory.Faker{Hasher: hash.From(ctx), Seed: 42})
```

<a name="testing-with-factories"></a>
## 使用工厂进行测试

在测试中，使用工厂来准备数据库、发送请求，并用 `AssertModelExists`、`AssertModelMissing` 以及其他[数据库断言](/go/docs/testing#database-assertions)验证结果：

```go
// tests/feature/posts_test.go
package feature_test

import (
	"fmt"
	"testing"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanDeleteTheirPosts(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	post := client.Create(factories.Post.For("user", user))

	client.ActingAs(&user).Delete(fmt.Sprintf("/posts/%d", post.ID)).AssertRedirect("/posts")

	client.AssertModelMissing(&post)
}
```

由于假数据值在不同测试之间会变化，断言时请针对测试自己设置的值，或者从工厂返回的模型中读取，比如 `user.Email`。
