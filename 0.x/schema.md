# 数据库：Schema 构造器

- [简介](#introduction)
- [数据表](#tables)
    - [创建数据表](#creating-tables)
    - [修改数据表](#changing-tables)
    - [重命名与删除数据表](#renaming-and-dropping-tables)
    - [数据表选项](#table-options)
- [列](#columns)
    - [列类型](#column-types)
    - [列修饰符](#column-modifiers)
    - [默认值](#defaults)
    - [生成列](#generated-columns)
    - [修改列](#changing-columns)
    - [重命名与删除列](#renaming-and-dropping-columns)
- [索引](#indexes)
    - [创建索引](#creating-indexes)
    - [重命名与删除索引](#renaming-and-dropping-indexes)
- [外键](#foreign-keys)
    - [关闭外键检查](#turning-foreign-key-checks-off)
- [检查约束](#check-constraints)
- [向量列](#vector-columns)
- [修改大表](#changing-large-tables)
- [查看数据库结构](#inspecting-the-schema)

<a name="introduction"></a>
## 简介

每种数据库的 `CREATE TABLE` 和 `ALTER TABLE` 写法都略有不同，因此一张为 PostgreSQL 编写的 SQL 数据表，未必能在队友笔记本上的 SQLite 数据库中运行。Laravel 的 Schema 构造器让你用 Go 一次性描述数据表、列和索引，然后由 Laravel 为你的数据库生成 SQL，因此同一份代码可以在 PostgreSQL、MySQL、MariaDB 和 SQLite 上运行。

大多数时候，你会在[迁移](/go/docs/migrations)中使用 Schema 构造器。`schema` 包中的函数修改的是 `ctx` 所在数据库的数据表，在迁移中，这就是该迁移的事务。例如，下面这个迁移给 `schema.Create` 传入一个描述 `posts` 表的函数：

```go
// database/migrations/2026_11_10_120000_create_posts_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createPostsTable(ctx context.Context) error {
	return schema.Create(ctx, "posts", func(table *schema.Blueprint) {
		table.ID()
		table.ForeignID("user_id").Constrained().CascadeOnDelete()
		table.String("title")
		table.String("slug").Unique()
		table.Text("body").Nullable()
		table.Timestamp("published_at").Nullable()
		table.Timestamps()

		table.Index("user_id", "published_at")
	})
}
```

`schema` 包中的每个函数都会在你调用它时立即执行变更，并返回一个 error，因此包含多项变更的迁移要在执行下一项变更之前检查每个 error：

```go
if err := schema.DropIfExists(ctx, "drafts"); err != nil {
	return err
}

return schema.Rename(ctx, "articles", "posts")
```

<a name="tables"></a>
## 数据表

<a name="creating-tables"></a>
### 创建数据表

要创建一张新表，请给 `schema.Create` 传入表名和一个函数。该函数接收一个 `*schema.Blueprint`，你把表的列、索引和外键添加到这个 blueprint 上：

```go
return schema.Create(ctx, "flights", func(table *schema.Blueprint) {
	table.ID()
	table.String("name")
	table.String("airline")
	table.Timestamps()
})
```

<a name="changing-tables"></a>
### 修改数据表

要修改一张已经存在的表，请用同样形式的函数调用 `schema.Alter`。`Alter` 会把你定义的每一列添加到表中，而 `RenameColumn` 和 `DropColumn` 等方法则修改表中已有的列：

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.Integer("votes").Default(0)
	table.RenameColumn("bio", "about")
	table.DropColumn("legacy_flags")
})
```

SQLite 无法就地完成某些变更，比如修改或删除列，或者添加外键。对于这些变更，Laravel 会替你重建数据表，并保留其中的数据行和索引。

<a name="renaming-and-dropping-tables"></a>
### 重命名与删除数据表

要给数据表改名，请调用 `schema.Rename`。要删除数据表及其数据行，请调用 `schema.Drop` 或 `schema.DropIfExists`：

```go
if err := schema.Rename(ctx, "articles", "posts"); err != nil {
	return err
}

return schema.Drop(ctx, "legacy_posts")
```

表不存在时，`Drop` 会返回 error，而 `DropIfExists` 不会。重命名数据表并不会重命名它的索引或外键，因此之后的迁移要用它们的旧名称来删除它们，例如 `articles_user_id_foreign`。

<a name="table-options"></a>
### 数据表选项

你可以在 `Create` 中的 blueprint 上设置以下选项。MySQL 和 MariaDB 支持全部选项，其他数据库会忽略自己不支持的选项：

| 方法 | 作用 |
| --- | --- |
| `table.Temporary()` | 创建临时表，只有当前数据库会话可见 |
| `table.Engine("InnoDB")` | 设置 MySQL 和 MariaDB 的存储引擎 |
| `table.Charset("utf8mb4")` | 设置 MySQL 和 MariaDB 的默认字符集 |
| `table.Collation("utf8mb4_unicode_ci")` | 设置 MySQL 和 MariaDB 的默认排序规则 |
| `table.Comment("Blog posts")` | 在 PostgreSQL、MySQL 和 MariaDB 上添加注释。在 `Alter` 中同样可用 |

<a name="columns"></a>
## 列

<a name="column-types"></a>
### 列类型

blueprint 为每种常见的列类型都提供了一个方法。除非方法后面带有 `()`，否则它接收列名作为参数：

| 方法 | 列 |
| --- | --- |
| `ID()` | 名为 `id` 的自增大整数主键 |
| `Increments`，`BigIncrements`，`MediumIncrements`，`SmallIncrements`，`TinyIncrements` | 相应大小的自增整数主键 |
| `Integer`，`BigInteger`，`MediumInteger`，`SmallInteger`，`TinyInteger` | 相应大小的整数 |
| `Float`，`Double` | 浮点数 |
| `Decimal(name, total, places)` | 精确小数，共 `total` 位数字，其中小数点后 `places` 位 |
| `Boolean` | 布尔值 |
| `Char`，`String` | 最多 255 个字符的文本。用 `.Length(n)` 设置其他长度 |
| `TinyText`，`Text`，`MediumText`，`LongText` | 更长的文本。只有 MySQL 和 MariaDB 区分这些大小 |
| `Enum(name, "draft", "published")` | 必须是所列值之一的文本 |
| `Set(name, "parking", "wifi")` | 所列值中的任意多个，适用于 MySQL 和 MariaDB |
| `JSON`，`JSONB` | JSON 文档。只有 PostgreSQL 区分 `JSONB` |
| `Date`，`Time`，`TimeTZ` | 日历日期或一天中的时间。只有 PostgreSQL 会存储 `TimeTZ` 的时区 |
| `DateTime` | 不带时区的本地日期和时间，比如无论在哪里举行都定在 9:00 的预约 |
| `Timestamp` | 一个时间点，Laravel 以 UTC 写入：在 PostgreSQL 上是 `timestamp`，在 MySQL、MariaDB 和 SQLite 上是 `datetime` |
| `Timestamps()` | 可为空的 `created_at` 和 `updated_at` 时间戳 |
| `SoftDeletes()` | 可为空的 `deleted_at` 时间戳 |
| `Year` | 年份 |
| `Binary` | 二进制数据 |
| `UUID`，`ULID` | UUID 或 ULID |
| `ForeignID`，`ForeignUUID`，`ForeignULID` | 另一张表的键，可直接用于[外键](#foreign-keys) |
| `IPAddress`，`MACAddress` | 网络地址 |
| `Geometry`，`Geography` | 空间值。PostgreSQL 需要 PostGIS 扩展 |
| `Vector(name, dimensions)` | 固定长度的嵌入向量，用于[向量列](#vector-columns) |
| `Morphs`、`UUIDMorphs`、`ULIDMorphs` 以及它们的 `Nullable` 形式 | `{name}_type` 和 `{name}_id` 两列，并在这两列上建立索引 |
| `RememberToken()` | 可为空、长度为 100 个字符的 `remember_token` |

无论你把列扫描进[模型](/go/docs/models)还是你自己的结构体，每种列在所有数据库上都会读取为相同的 Go 类型：

| 列 | Go 类型 |
| --- | --- |
| `ID`、`ForeignID` 以及各种整数 | `int64`，或者更小的整数，如 `int32` |
| `Float`, `Double` | `float64` |
| `Decimal` | [`numeric.Decimal`](/go/docs/database#dates-times-and-decimals)，因此不会丢失任何数位 |
| `Boolean` | `bool` |
| `Char`、`String`、各种文本类型、`Enum`、`Set`、`ULID` 和 `MACAddress` | `string` |
| `UUID`，`ForeignUUID` | `uuid.UUID`，来自标准库的 `uuid` 包 |
| `IPAddress` | `netip.Addr`，来自 `net/netip` |
| `JSON`，`JSONB` | 包在 [`db.JSON`](/go/docs/database#json-columns-and-types-of-your-own) 中的你自己的类型，或者 `string` 或 `[]byte` |
| `Date` | [`date.Date`](/go/docs/time#calendar-dates)，或者 `time.Time` |
| `DateTime`、`Timestamp`，以及 `Timestamps()` 和 `SoftDeletes()` 的列 | `time.Time` |
| `Time`, `TimeTZ` | `string` |
| `Year` | `int64` |
| `Binary` | `[]byte` |
| `Vector` | `db.Vector` |

当列是 `.Nullable()` 时，请把它读取到指向其类型的指针中，例如 `*string` 或 `*time.Time`。当列的值为 NULL 时，指针为 nil。

<a name="column-modifiers"></a>
### 列修饰符

除非你另行指定，否则列都是 `not null`。要修改列的定义，请在列上链式调用修饰符。例如，下面这一列最多容纳 50 个字符，允许 NULL，并带有注释：

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.String("nickname").Length(50).Nullable().Comment("Shown next to posts")
})
```

| 修饰符 | 作用 |
| --- | --- |
| `.Nullable()` | 允许 NULL |
| `.Default(value)` | 设置列的[默认值](#defaults)，用于插入时未提供该列的情况 |
| `.UseCurrent()` | 让日期或时间列默认取当前时间 |
| `.UseCurrentOnUpdate()` | 在 MySQL 和 MariaDB 上，每当所在行发生变化时，把时间戳设为当前时间 |
| `.StoredAs(expr)`，`.VirtualAs(expr)` | 定义[生成列](#generated-columns) |
| `.Unsigned()` | 在 MySQL 和 MariaDB 上把数字设为无符号 |
| `.AutoIncrement()` | 把整数设为自增，同时使它成为主键 |
| `.StartingValue(1000)` | 在 PostgreSQL、MySQL 和 MariaDB 上设置自增列的起始值 |
| `.Length(n)` | 设置 `String`、`Char` 或 `Binary` 列的长度 |
| `.Precision(n)` | 设置时间列保留的秒的小数位数，以取代连接的[时间精度](/go/docs/database#time-precision)；或者设置 `Float` 的位数 |
| `.Comment(text)` | 在 PostgreSQL、MySQL 和 MariaDB 上添加注释 |
| `.Charset(name)`，`.Collation(name)` | 在 MySQL 和 MariaDB 上设置文本列的字符集，或它的排序规则 |
| `.After(column)`，`.First()` | 在 MySQL 和 MariaDB 上指定新列的位置 |
| `.Invisible()` | 在 MySQL 和 MariaDB 上让该列不出现在 `select *` 中 |
| `.Instant()`，`.Lock(schema.LockNone)` | 在 MySQL 和 MariaDB 上修改[大表](#changing-large-tables)时，不复制数据行，也不阻塞写入 |
| `.Primary()`，`.Unique()`，`.Index()`，`.FullText()`，`.SpatialIndex()` | 在该列上添加[索引](#indexes) |

在 MySQL 或 MariaDB 上，要在某一列之后添加多列，比如在 `password` 之后添加地址的各行，请在 `table.After` 内部定义它们。每一列都紧跟在前一列之后，因此这些列会保持你书写的顺序。其他数据库则把这些列添加到表的末尾：

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.After("password", func(table *schema.Blueprint) {
		table.String("address_line1")
		table.String("address_line2").Nullable()
		table.String("city")
	})
})
```

<a name="defaults"></a>
### 默认值

当插入语句没有提供某一列时，默认值会填充该列。`.Default` 接收字符串、数字、bool，或者来自 `db.Raw` 的原生表达式。Laravel 会把字符串、数字或 bool 转义为适合你的数据库的字面量，而把 `db.Raw` 表达式原封不动地复制到 SQL 中：

```go
return schema.Create(ctx, "flights", func(table *schema.Blueprint) {
	table.ID()
	table.String("status").Default("scheduled")
	table.Integer("seats").Default(180)
	table.Boolean("international").Default(false)
	table.JSON("movies").Default("[]")
	table.Date("booked_on").Default(db.Raw("(current_date)"))
})
```

MySQL 只接受带括号的表达式默认值，比如本例中的 `(current_date)`；PostgreSQL 和 SQLite 也接受这对括号。

要让[模型](/go/docs/models)在插入时不提供某一列、从而使数据库的默认值生效，请给模型的字段加上 [`db:",default"`](/go/docs/models#database-defaults) 标签。

<a name="generated-columns"></a>
### 生成列

有时某一列的值总是由同一行的其他列推导而来，比如订单明细的小计。生成列让数据库替你计算这个值。把 SQL 表达式传给 `StoredAs` 或 `VirtualAs`：

```go
return schema.Create(ctx, "line_items", func(table *schema.Blueprint) {
	table.ID()
	table.Integer("price")
	table.Integer("quantity")
	table.Integer("total").StoredAs("price * quantity")
})
```

`StoredAs` 在每次插入或更新行时计算该值，并把它存储在表中。`VirtualAs` 在每次读取该列时计算该值，在 PostgreSQL 上需要 PostgreSQL 18 或更高版本。

<a name="changing-columns"></a>
### 修改列

要修改已有列的类型或修饰符，请在 `Alter` 中重新定义该列，并以 `.Change()` 结束链式调用：

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.String("name").Length(100).Nullable().Change()
})
```

新定义会取代旧定义，因此请列出该列应当保留的每一个修饰符。例如，一个可为空的列如果没有再次标记 `.Nullable()`，就会变成 `not null`。

当 PostgreSQL 无法自行把列中已有的值转换为新类型时，请给 `.Using` 传入一个类型转换表达式：

```go
table.Date("birthday").Change().Using("birthday::date")
```

<a name="renaming-and-dropping-columns"></a>
### 重命名与删除列

要重命名或移除列，请在 `Alter` 中调用 `RenameColumn` 和 `DropColumn`：

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.RenameColumn("bio", "about")
	table.DropColumn("legacy_flags", "legacy_notes")
})
```

`DropColumn` 接收一个或多个列名，并且会一并删除这些列上的索引。你还可以调用 `DropTimestamps`、`DropSoftDeletes`、`DropRememberToken` 和 `DropMorphs`，删除由 `Timestamps`、`SoftDeletes`、`RememberToken` 和 `Morphs` 添加的列。

<a name="indexes"></a>
## 索引

<a name="creating-indexes"></a>
### 创建索引

索引让数据库无需读取整张表就能找到数据行，唯一索引还会拒绝值相同的第二行。你可以用列修饰符在单列上添加索引，也可以用 blueprint 的方法在多列上添加索引：

```go
return schema.Create(ctx, "users", func(table *schema.Blueprint) {
	table.ID()
	table.String("email").Unique()
	table.ForeignID("team_id")
	table.Timestamps()

	table.Index("team_id", "created_at")
})
```

| 方法 | 索引 |
| --- | --- |
| `Primary(columns...)` | 主键 |
| `Unique(columns...)` | 唯一索引 |
| `Index(columns...)` | 普通索引 |
| `FullText(columns...)` | 用于[全文搜索](/go/docs/queries#full-text-search)的全文索引，适用于 PostgreSQL、MySQL 和 MariaDB |
| `SpatialIndex(columns...)` | `Geometry` 或 `Geography` 列上的空间索引，SQLite 除外 |
| `VectorIndex(column)` | 用于[向量相似度](/go/docs/queries#vector-similarity)搜索的余弦距离索引，适用于 PostgreSQL 和 MariaDB |

Laravel 按 `{table}_{columns}_{kind}` 的格式为索引命名，例如 `users_email_unique` 或 `users_team_id_created_at_index`。要给索引取别的名称，请调用 `.Name`：

```go
table.Unique("team_id", "email").Name("users_team_email_unique")
```

要选择索引算法，比如为 PostgreSQL 的 `JSONB` 列选择 `gin`，请调用 `.Algorithm`：

```go
table.Index("attributes").Algorithm("gin")
```

在 PostgreSQL 上，全文索引默认使用 `english` 文本搜索配置。要使用其他配置，请在索引上调用 `.Language("simple")`，并为你的[全文搜索](/go/docs/queries#full-text-search)指定相同的语言，这样搜索才能用上该索引。

<a name="renaming-and-dropping-indexes"></a>
### 重命名与删除索引

要删除或重命名索引，请在 `Alter` 中传入索引的名称：

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.DropUnique("users_email_unique")
	table.DropIndex("users_team_id_created_at_index")
	table.RenameIndex("users_name_index", "users_display_name_index")
})
```

请使用与索引种类相对应的删除方法：唯一索引用 `DropUnique`，全文索引、空间索引和向量索引分别用 `DropFullText`、`DropSpatialIndex` 和 `DropVectorIndex`，普通索引用 `DropIndex`。`DropPrimary()` 不接收参数，因为一张表只有一个主键。

<a name="foreign-keys"></a>
## 外键

外键让数据库检查某一行的键是否指向一个确实存在的行。例如，每篇文章都属于一个用户，因此文章的 `user_id` 应当始终与某个用户的 `id` 相匹配。`Constrained` 为键列添加外键，并根据列名推断被引用的表，因此 `user_id` 引用的是 `users` 表的 `id`：

```go
return schema.Create(ctx, "posts", func(table *schema.Blueprint) {
	table.ID()
	table.ForeignID("user_id").Constrained().CascadeOnDelete()
})
```

当列名与表不对应时，请调用 `References` 并传入表名；如果被引用的列不是 `id`，还要传入该列。要在已经定义的列上添加外键，比如由多列组成的键，请把这些列传给 `Foreign`。`.Nullable()` 等列修饰符要链在 `Constrained` 或 `References` 之前，因为这两个方法返回的是外键而不是列：

```go
table.ForeignID("author_id").Nullable().References("users").NullOnDelete()
table.ForeignUUID("team_uuid").References("teams", "uuid")
table.Foreign("order_number").References("orders", "number").CascadeOnUpdate()
```

当被引用的行被删除或它的键发生变化时，数据库需要知道如何处理引用它的那些行。用以下方法来选择：

| 方法 | 作用 |
| --- | --- |
| `CascadeOnDelete()`，`CascadeOnUpdate()` | 删除该行，或修改它的键 |
| `RestrictOnDelete()`，`RestrictOnUpdate()` | 拒绝这次变更 |
| `NullOnDelete()`，`NullOnUpdate()` | 把键设为 NULL |
| `NoActionOnDelete()`，`NoActionOnUpdate()` | 拒绝这次变更，在语句结束时检查 |

Laravel 按 `{table}_{columns}_foreign` 的格式为外键命名，例如 `posts_user_id_foreign`，你也可以用 `.Name` 给它取别的名称。要删除外键，请把它的名称传给 `DropForeign`。要同时删除外键及其所在的列，请用列名调用 `DropConstrainedForeignID`：

```go
table.DropForeign("posts_user_id_foreign")
table.DropConstrainedForeignID("author_id")
```

<a name="turning-foreign-key-checks-off"></a>
### 关闭外键检查

在清空或填充相互关联的表时，外键会迫使你遵循特定的顺序。例如，你必须先删除评论，才能删除它们所属的文章。`schema.WithoutForeignKeyConstraints` 会在一个关闭了外键检查的事务中运行你的函数，并在事务结束时重新开启检查，即使你的函数返回了 error 也是如此。你可以在迁移、[填充器](/go/docs/seeding)或控制台命令中调用它：

```go
err := schema.WithoutForeignKeyConstraints(ctx, func(ctx context.Context) error {
	if _, err := db.Table("posts").Delete(ctx); err != nil {
		return err
	}

	_, err := db.Table("comments").Delete(ctx)

	return err
})
```

请使用该函数的 `ctx` 来执行其中的查询，因为只有在这个事务的连接上，检查才是关闭的。

在 PostgreSQL 和 SQLite 上，到你的函数返回时，每个引用都必须重新变为有效。SQLite 会在提交前检查每个引用。PostgreSQL 无法关闭检查，因此它只是把使用 `.Deferrable()` 创建的外键的检查推迟到提交时进行：

```go
table.ForeignID("post_id").Constrained().Deferrable()
```

<a name="check-constraints"></a>
## 检查约束

检查约束是每一行都必须满足的条件，比如商品价格永远不能为负。无论是哪段代码写入数据行，数据库都会拒绝任何违反该条件的插入或更新。给检查约束起一个名称，并用 SQL 写出它的条件：

```go
return schema.Create(ctx, "products", func(table *schema.Blueprint) {
	table.ID()
	table.Decimal("price", 8, 2)
	table.Check("products_price_check", "price >= 0")
})
```

检查约束的条件不能使用绑定参数，因此请把每个值直接写进 SQL。要移除检查约束，请在 `Alter` 中把它的名称传给 `table.DropCheck("products_price_check")`。

<a name="vector-columns"></a>
## 向量列

如果你的应用按语义搜索文档，比如查找与用户问题相似的帮助文章，你就需要把每个文档的嵌入向量存储在向量列中。向量列的维度数与你的 AI 模型生成的嵌入向量一致，并可配合[向量相似度](/go/docs/queries#vector-similarity)查询使用。向量列适用于安装了 pgvector 扩展的 PostgreSQL，以及 MariaDB 11.7 或更高版本。

在 PostgreSQL 上，如果数据库尚未安装 pgvector 扩展，`schema.EnsureVectorExtension` 会安装它。MariaDB 内置了向量支持，因此在 MariaDB 上这个函数什么也不做：

```go
func createDocumentsTable(ctx context.Context) error {
	if err := schema.EnsureVectorExtension(ctx); err != nil {
		return err
	}

	return schema.Create(ctx, "documents", func(table *schema.Blueprint) {
		table.ID()
		table.String("title")
		table.Vector("embedding", 1536).Index()
	})
}
```

在向量列上调用 `.Index()` 会添加一个余弦距离索引，这样相似度搜索就不必读取每一行。要为已经存在的向量列建立索引，请在 `Alter` 中调用 `table.VectorIndex("embedding")`，而不是 `table.Index("embedding")`。MariaDB 每张表最多只能为一个向量列建立索引，并且该列必须是 `not null`。

<a name="changing-large-tables"></a>
## 修改大表

在新表上瞬间就能完成的变更，在繁忙的生产表上却可能阻塞数分钟，因为数据库需要复制表中的数据行或者持有表锁。PostgreSQL、MySQL 和 MariaDB 各自提供了一些选项，让数据表在你修改它的同时保持可用。

在 PostgreSQL 上，构建索引会阻塞对表的写入，直到索引就绪为止。调用 `.Online()` 可以并发地构建索引，这样写入就能继续进行。PostgreSQL 无法在事务中并发构建索引，因此请在该迁移位于 `All` 中的条目上设置 `NoTransaction`，以便[不使用事务运行迁移](/go/docs/migrations#running-a-migration-without-a-transaction)。其他数据库会忽略 `.Online()`：

```go
// database/migrations/migrations.go
var All = []db.Migration{
	// ...
	{Name: "2026_11_12_090000_index_users_last_seen_at", Run: indexUsersLastSeenAt, NoTransaction: true},
}
```

```go
// database/migrations/2026_11_12_090000_index_users_last_seen_at.go
func indexUsersLastSeenAt(ctx context.Context) error {
	return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
		table.Index("last_seen_at").Online()
	})
}
```

在 MySQL 和 MariaDB 上，`.Instant()` 只修改表的元数据就能添加、修改或删除列，而无需复制表中的数据行。在列、索引或外键上调用 `.Lock(...)`，可以设置数据库在执行变更时允许获取的最强的锁：`schema.LockNone` 允许读写继续进行，`schema.LockShared` 允许读取继续进行，而写入需要等待。如果数据库无法在这些限制内完成变更，语句会直接失败，而不是去复制或锁住数据表，这样你就能在部署卡住之前发现问题。其他数据库会忽略这两者：

```go
return schema.Alter(ctx, "orders", func(table *schema.Blueprint) {
	table.String("coupon").Nullable().Instant()
	table.Index("coupon").Lock(schema.LockNone)
	table.DropColumn("legacy_notes").Instant()
})
```

<a name="inspecting-the-schema"></a>
## 查看数据库结构

有时迁移需要了解数据库中已经有什么，比如之前的某次部署是否手动添加了某一列。`schema.HasTable` 和 `schema.HasColumn` 会读取数据库当前的结构：

```go
has, err := schema.HasColumn(ctx, "users", "email")
if err != nil {
	return err
}
if !has {
	return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
		table.String("email").Nullable()
	})
}

return nil
```

`schema` 包提供了以下函数来读取数据库的结构：

| 函数 | 返回值 |
| --- | --- |
| `HasTable(ctx, table)` | 该表是否存在 |
| `HasColumn(ctx, table, column)`，`HasColumns(ctx, table, columns...)` | 该表是否有这一列，或是否有所有这些列 |
| `HasView(ctx, view)` | 该视图是否存在 |
| `HasIndex(ctx, table, nameOrColumns...)`，`HasUnique(...)` | 该表是否有指定名称的索引或唯一索引，或者是否有按顺序建立在这些列上的索引或唯一索引 |
| `Tables(ctx)`，`Views(ctx)` | 数据库的数据表和视图 |
| `Columns(ctx, table)`，`Indexes(ctx, table)`，`ForeignKeys(ctx, table)` | 该表的列、索引和外键 |
| `Types(ctx)` | PostgreSQL 数据库自己的类型，比如它的枚举 |

`Columns` 按数据库报告的原样返回每一列的类型和默认值，因此同一列在 PostgreSQL、MySQL、MariaDB 和 SQLite 上读出来的结果各不相同。
