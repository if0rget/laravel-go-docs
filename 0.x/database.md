# 数据库

- [简介](#introduction)
- [配置](#configuration)
    - [驱动](#drivers)
    - [SQLite](#sqlite)
    - [定义更多连接](#defining-more-connections)
    - [时间精度](#time-precision)
    - [驱动选项](#driver-options)
- [执行查询](#running-queries)
    - [执行 select 查询](#running-a-select-query)
    - [执行 insert、update 和 delete 语句](#running-insert-update-and-delete-statements)
    - [绑定值](#binding-values)
    - [把行映射到结构体](#mapping-rows-to-structs)
    - [返回插入的 ID](#returning-inserted-ids)
    - [JSON 列与自定义类型](#json-columns-and-types-of-your-own)
    - [枚举、UUID 与 IP 地址](#enums-uuids-and-ip-addresses)
    - [日期、时间与小数](#dates-times-and-decimals)
    - [流式读取结果](#streaming-results)
    - [处理错误](#handling-errors)
- [事务](#transactions)
    - [处理死锁](#handling-deadlocks)
    - [提交之后的工作](#after-commit-work)
    - [自己管理事务](#managing-a-transaction-yourself)
    - [事务中的并发工作](#concurrent-work-in-a-transaction)
- [使用多个数据库](#using-more-than-one-database)
    - [在运行时打开数据库](#opening-databases-at-runtime)
- [读写连接](#read-and-write-connections)
    - [防止跨请求读到过期数据](#preventing-stale-reads-across-requests)
- [记录查询日志](#logging-queries)
- [监听查询](#listening-for-queries)
- [直接使用 database/sql](#using-databasesql-directly)
- [测试](#testing)

<a name="introduction"></a>
## 简介

几乎所有现代 Web 应用都要与数据库打交道。Laravel 构建在 Go 的 `database/sql` 之上，为 PostgreSQL、MySQL、MariaDB 和 SQLite 提供官方支持，无论你是编写原生 SQL、使用流畅的[查询构造器](/go/docs/queries)，还是使用[模型](/go/docs/models)。这三种方式都通过你传入的上下文找到数据库，并加入该上下文所处的事务。

应用中的大多数查询都会通过模型和查询构造器完成。本指南将介绍如何配置数据库连接、使用事务和只读副本，以及在某个查询用 SQL 本身表达最清晰时如何编写原生 SQL。要创建和修改数据表，请参阅[迁移](/go/docs/migrations)。

<a name="configuration"></a>
## 配置

Laravel 从 `.env` 文件读取数据库设置。在 `DATABASE_URL` 中设置数据库的连接字符串。新应用默认指向 PostgreSQL：

```ini
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

Laravel 根据 URL 的 scheme 选择驱动：`postgres://`、`mysql://`、`mariadb://` 或 `sqlite:`。虽然 MySQL 和 MariaDB 共用一个驱动，但它们的 SQL 在某些地方有差异，所以对 MariaDB 服务器请使用 `mariadb://`，这样查询构造器才会生成 MariaDB 能接受的 SQL。

<a name="drivers"></a>
### 驱动

每个数据库驱动都是一个独立的包，所以你的程序只会编译它用到的驱动。在 `bootstrap/app.go` 中应用选项的 `Drivers` 字段里列出它们。新应用列出的是 PostgreSQL 驱动：

```go
// bootstrap/app.go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/db"
	"go.laravel.com/db/postgres"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...
		Drivers: []db.Driver{postgres.Driver},
	}
}
```

| 包 | 驱动 | 数据库 |
| --- | --- | --- |
| `db/postgres` | `postgres.Driver` | PostgreSQL |
| `db/mysql` | `mysql.Driver` | MySQL 和 MariaDB |
| `db/sqlite` | `sqlite.Driver` | SQLite |

如果 `DATABASE_URL` 使用的 scheme 没有被列表中的任何驱动处理，应用会在启动时停止，错误信息会指出需要添加的驱动。

<a name="sqlite"></a>
### SQLite

SQLite 把整个数据库保存在单个文件中，不需要运行单独的服务器，非常适合本地开发和小型应用。它的驱动是用 Go 编写的，所以不需要 C 编译器。要用它代替 PostgreSQL，在 `bootstrap/app.go` 中把 `postgres.Driver` 换成 `sqlite.Driver`，然后让 `DATABASE_URL` 指向该文件：

```ini
DATABASE_URL=sqlite:storage/database.sqlite
```

这个路径相对于应用的[基础路径](/go/docs/configuration#the-base-path)，而像 `sqlite:///var/data/app.sqlite` 这样的 URL 则包含一个绝对路径。只要文件所在的目录已经存在，Laravel 就会在首次使用时创建该文件，并开启外键约束，让 SQLite 像其他数据库一样强制执行它们。

<a name="defining-more-connections"></a>
### 定义更多连接

当应用需要与多个数据库通信时（比如一个单独的报表数据库），在选项的 [`configure` 函数](/go/docs/configuration#changing-laravels-configuration)中向 `cfg.Database.Connections` 添加命名连接，Laravel 会为你的应用及其测试运行这个函数。每个连接的 URL 从你自选的变量中读取：

```go
// bootstrap/app.go
package bootstrap

import "go.laravel.com/config"

func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Connections = map[string]config.Connection{
		"reporting": {
			URL:            env.String("REPORTING_DATABASE_URL", ""),
			MaxConnections: 20,
		},
	}
}
```

命名连接使用 `Options.Drivers` 中的驱动，所以要为每个 URL 的 scheme 列出对应的驱动。如果某个连接的 URL 为空（例如你的机器上没有设置该变量），该连接上的每个查询都会失败，错误信息会说明这一点。

应用定义了命名连接之后，就可以用 `DB_CONNECTION` 把其中一个设为默认数据库来代替 `DATABASE_URL`，从而在本地 SQLite 文件和 PostgreSQL 之间切换：

```ini
DB_CONNECTION=sqlite
```

默认情况下，每个连接维护一个最多 10 个打开连接的连接池。在高并发下，你可以用 `DB_MAX_CONNECTIONS` 调大默认连接的池大小，但要让应用所有副本的连接总数保持在数据库服务器的连接上限以下：

```ini
DB_MAX_CONNECTIONS=25
```

对于命名连接，设置 `config.Connection` 的 `MaxConnections` 字段，就像上面的 `reporting` 那样。Laravel 会在第一次查询时才惰性地打开连接，所以无法连接的数据库不会妨碍应用启动。

如果连接池中的每个新连接都需要会话设置（比如 PostgreSQL 的 `search_path` 或 SQLite 的 `PRAGMA`），把这些语句列在 `Init` 中，即 `cfg.Database.Init` 或某个命名 `config.Connection` 的 `Init`：

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Init = []string{"set search_path to app, public"}
}
```

要在命名连接上执行查询，请参阅[使用多个数据库](#using-more-than-one-database)。

> [!NOTE]
> 测试会忽略 `DB_CONNECTION`，因为 [`RefreshDatabase`](#testing) 是根据 `DATABASE_URL` 为测试数据库命名的。要在另一个数据库上运行测试，请为那次运行设置 `DATABASE_URL`（例如 `DATABASE_URL=mysql://root@127.0.0.1/laravel go test ./...`）。

<a name="time-precision"></a>
### 时间精度

默认情况下，每个数据库连接以微秒精度（秒的 6 位小数）存储时间，这与 PostgreSQL 和 MySQL 支持的最高精度一致。在查询写入 `time.Time` 之前，Laravel 会把它截断到连接的精度，而不是让数据库对它四舍五入，[Schema 构造器](/go/docs/schema#column-types)的时间列默认也使用同样的精度。这样一来，在 `date.Now(ctx)` 写入的行绝不会被向前舍入到未来，所以查询“截至现在”的记录时总能找到它。

如果想改为存储整秒，或者 `0` 到 `6` 位之间的任意精度，在 `.env` 文件中设置 `DB_TIME_PRECISION`：

```ini
DB_TIME_PRECISION=0
```

对于命名连接，在 `configure` 函数中设置 `config.Connection` 的 `TimePrecision` 字段，取值范围从 `time.Microsecond` 到 `time.Second`：

```go
cfg.Database.Connections = map[string]config.Connection{
	"legacy": {
		URL:           env.String("LEGACY_DATABASE_URL", ""),
		TimePrecision: time.Second,
	},
}
```

在迁移中用 `.Precision(n)` 自定义列时，给它的精度至少要与连接的精度相同。精度低于连接的列会让数据库对传入的值做四舍五入而不是截断，而精度更高的列收到的仍然只是按连接精度截断后的值。

> [!NOTE]
> 如果你在一个已经运行过迁移的应用中修改 `DB_TIME_PRECISION`，请编写一个新的迁移，用 `.Precision(n).Change()` 更新现有的时间列。

<a name="driver-options"></a>
### 驱动选项

你的数据库主机可能要求使用 TLS，或者你想要一个比默认值更短的连接超时时间。把这类设置放在 URL 的查询字符串中，使用你的驱动所识别的参数名：

```ini
# PostgreSQL
DATABASE_URL=postgres://app:secret@db.internal/app?sslmode=require

# MySQL 和 MariaDB
DATABASE_URL=mysql://app:secret@db.internal/app?tls=true
```

PostgreSQL 接受与它的 `psql` 工具相同的参数，比如 `sslmode` 和 `connect_timeout`。MySQL 和 MariaDB 接受 [Go 的 MySQL 驱动的选项](https://github.com/go-sql-driver/mysql#parameters)，包括 `tls` 和 `timeout`。如果你的密码包含 `@`、`/` 或 `:` 这样的字符，要在 URL 中对它做百分号编码，所以 `p@ss` 要写成 `p%40ss`。

<a name="running-queries"></a>
## 执行查询

配置好连接之后，你就可以用 `db.Select`、`db.SelectOne` 和 `db.Exec` 执行查询。像平常一样编写 SQL，在需要放值的地方写一个 `?`。Laravel 会把每个值作为查询参数绑定，所以值永远无法注入 SQL。下面这个处理器根据 URL 中的 ID 查找用户，当用户不存在时响应 `404`：

```go
// handlers/users/users.go
package users

import (
	"go.laravel.com/db"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("user")
	if err != nil {
		return web.Fail(err)
	}

	type userSummary struct {
		ID   int64  `json:"id"`
		Name string `json:"name"`
	}
	user, err := db.SelectOne[userSummary](r, "select id, name from users where id = ?", id)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

`?` 在所有数据库上都可用。在 PostgreSQL 上，Laravel 会在发送查询之前把占位符编号为 `$1`、`$2`，依此类推，所以你在它的错误信息和日志中看到的就是这种形式。

第一个参数是一个携带着应用的 `context.Context`，`db` 通过它找到你的数据库。在处理器中传入请求即可，这样查询也会在[请求结束时](/go/docs/context#when-a-request-ends)停止。处理器之下的代码则接收一个 `context.Context`，并用它执行查询：

```go
// orders/orders.go
package orders

import (
	"context"

	"go.laravel.com/db"
)

func Ship(ctx context.Context, id int64) error {
	_, err := db.Exec(ctx, "update orders set status = 'shipped' where id = ?", id)

	return err
}
```

处理器调用 `orders.Ship(r, id)`。控制台命令、队列任务、监听器和测试同样会收到一个携带着应用的上下文，所以它们也可以调用 `orders.Ship`。当调用方处于[事务](#transactions)中时，该函数的查询会加入那个事务。

<a name="running-a-select-query"></a>
### 执行 select 查询

要读取行，在方括号中把行的类型传给 `db.Select`，它会返回包含所有行的切片。`db.SelectOne` 只返回第一行。每一行都按列名扫描到结构体中，如[把行映射到结构体](#mapping-rows-to-structs)所述：

```go
// users/users.go
package users

import (
	"context"

	"go.laravel.com/db"

	"app/models"
)

func Verified(ctx context.Context) ([]models.User, error) {
	return db.Select[models.User](ctx, "select * from users where email_verified_at is not null")
}
```

当查询只选择一列时（比如每个用户的邮箱地址，或者一个计数），每一行会扫描为一个普通的值：

```go
emails, err := db.Select[string](ctx, "select email from users where name like ?", "T%")

count, err := db.SelectOne[int64](ctx, "select count(*) from users")
```

没有匹配的行时，`Select` 返回一个空切片，而 `SelectOne` 返回一个 `*db.NotFoundError`，它会以 `404` 响应，如[处理错误](#handling-errors)所述。（当你需要扫描到一个已有的指针时，例如在反射辅助函数中，`db.SelectInto` 和 `db.SelectOneInto` 接收一个指针作为目标。）

在 MySQL 或 MariaDB 上调用返回多个结果集的存储过程时（例如先返回客户的详细信息，再返回他们的订单），使用 `db.SelectSets`。它会把每个结果集扫描到列表中相同位置的切片里：

```go
var users []models.User
var orders []models.Order

err := db.SelectSets(ctx, []any{&users, &orders}, "call customer_summary(?)", 42)
```

<a name="running-insert-update-and-delete-statements"></a>
### 执行 insert、update 和 delete 语句

使用 `Exec` 执行会修改行的语句。它返回一个 `sql.Result`，其 `RowsAffected` 方法返回该语句修改的行数：

```go
_, err := db.Exec(ctx, "insert into users (name, email) values (?, ?)", "Taylor", "taylor@example.com")
if err != nil {
	return err
}

result, err := db.Exec(ctx, "update users set votes = 100 where name = ?", "Taylor")
if err != nil {
	return err
}

updated, err := result.RowsAffected()
```

不返回任何内容的语句（比如 `drop table`）也用 `Exec` 执行。要取回新行的 ID，请参阅[返回插入的 ID](#returning-inserted-ids)。

要执行用分号分隔的多条语句，并且不做预处理、不绑定值，使用 `db.Unprepared`：

```go
_, err := db.Unprepared(ctx, `
	create table audit_logs (id integer primary key, message text);
	create index audit_logs_message_index on audit_logs (message);
`)
```

> [!WARNING]
> 绝不要把用户输入拼接进 `db.Unprepared`。它会不经参数绑定直接发送 SQL。

<a name="binding-values"></a>
### 绑定值

每个 `?` 按你传入的顺序绑定一个值。值可以是字符串、数字、`bool`、`time.Time`、`[]byte`，或者指向其中之一的指针，`nil` 指针会绑定为 `NULL`：

```go
var nickname *string // nil，所以该列变为 NULL

_, err := db.Exec(ctx, "update users set nickname = ? where id = ?", nickname, 42)
```

要与一个列表匹配（例如拥有若干角色中任意一个的用户），用 `db.In` 包装切片。它会在自己的 `?` 处为每个元素绑定一个值：

```go
roles := []string{"admin", "editor"}

users, err := db.Select[models.User](ctx, "select * from users where role in (?)", db.In(roles))
```

空切片会直接返回错误而不执行查询，因为 `in ()` 不是合法的 SQL，所以当列表来自输入时要先检查是否为空。不用 `db.In` 而直接传入切片会把它绑定为单个值，大多数驱动都会拒绝。

<a name="inserting-many-rows"></a>
#### 插入多行

要用一条语句插入一个切片（比如你正在导入的用户列表），在 `values` 之后用 `db.Rows` 传入它。`db.Rows` 会为每个元素写出一个带括号的行，其中按顺序包含你指定的列。每个元素要么是一个结构体（其字段按[把行映射到结构体](#mapping-rows-to-structs)所述映射到列），要么是一个 `db.Values`：

```go
type NewUser struct {
	Name  string
	Email string
}

users := []NewUser{
	{Name: "Taylor", Email: "taylor@example.com"},
	{Name: "Jess", Email: "jess@example.com"},
}

result, err := db.Exec(ctx, "insert into users (name, email) values ?", db.Rows(users, "name", "email"))
```

把 `db.Rows` 的 `?` 直接放在 `values` 之后，外面不要加括号。每一行的每一列都是一个参数，PostgreSQL 和 MySQL 允许单个查询有 65,535 个参数，而 SQLite 允许 32,766 个。更大的切片请分块插入。

<a name="mapping-rows-to-structs"></a>
### 把行映射到结构体

大多数查询会把行读入你自己的结构体。Laravel 把每个字段与名称为该字段名蛇形命名（snake case）形式的列相匹配，所以 `CreatedAt` 读取 `created_at`，`UserID` 读取 `user_id`。`db` 标签可以指定另一个列名，`db:"-"` 则跳过该字段。对于可能为 `NULL` 的列，使用指针字段，`NULL` 时它为 `nil`：

```go
type Subscriber struct {
	ID          int64      `json:"id"`
	Email       string     `json:"email" db:"email_address"`
	Nickname    *string    `json:"nickname"`
	GitHubLogin string     `json:"github_login" db:"github_login"`
	ConfirmedAt *time.Time `json:"confirmed_at"`
	Unread      int        `json:"unread" db:"-"`
}

subscribers, err := db.Select[Subscriber](ctx, "select * from subscribers order by id")
```

要留意那些在单词内部有大写字母的名称：`GitHubLogin` 会读取 `git_hub_login`，除非用标签指定为 `github_login`。`db` 和 `json` 标签是相互独立的，所以要作为 JSON 返回的结构体两者都需要。

映射会忽略多余的列。非指针字段遇到 `NULL` 会返回错误。当[模型](/go/docs/models)或[查询构造器](/go/docs/queries)的查询读取所有列时，没有对应列的字段也是一个错误，所以拼写错误的标签会以 `db: subscribers has no column git_hub_login for Subscriber.GitHubLogin` 失败。对于不是列的字段，用 `db:"-"` 标记它，就像示例中的 `Unread` 那样。

当多张表有相同的列时（比如 `created_at` 和 `updated_at`），你可以把这些字段放进一个单独的结构体并嵌入它。被嵌入结构体的字段会映射到列，就像它们是由外层结构体声明的一样：

```go
type Timestamps struct {
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title"`
	Timestamps
}
```

<a name="returning-inserted-ids"></a>
### 返回插入的 ID

插入之后，你常常需要新行的 ID，以便重定向到展示它的页面。查询构造器的 [`InsertGetID`](/go/docs/queries#inserts) 在所有数据库上都能返回它。在 PostgreSQL、SQLite 和 MariaDB 上编写原生 SQL 时，写一个 `returning` 子句，并用 `SelectOne` 读取 ID：

```go
id, err := db.SelectOne[int64](ctx, "insert into users (name) values (?) returning id", "Taylor")
```

MySQL 不支持 `returning`。用 `Exec` 执行插入，然后用 `sql.Result` 的 `LastInsertId` 方法读取自增 ID，这个方法在 MySQL、MariaDB 和 SQLite 上都可用：

```go
result, err := db.Exec(ctx, "insert into users (name) values (?)", "Taylor")
if err != nil {
	return err
}

id, err := result.LastInsertId()
```

要从 insert、update 或 delete 中取回整行数据，包括数据库填充的默认值和键，使用查询构造器的 `InsertReturning`、`UpdateReturning` 或 `DeleteReturning` 方法（PostgreSQL、SQLite 支持，MariaDB 支持其中的 insert 和 delete）。

<a name="json-columns-and-types-of-your-own"></a>
### JSON 列与自定义类型

有些数据有固定的结构，却没有自己的列，比如用户的通知偏好。把它存储在 `json` 列中，并把对应字段声明为 `db.JSON`，类型参数是它所保存的 Go 类型：

```go
import "go.laravel.com/db"

type Preferences struct {
	Theme         string `json:"theme"`
	Notifications bool   `json:"notifications"`
}

type User struct {
	ID          int64                 `json:"id"`
	Roles       db.JSON[[]string]     `json:"roles"`
	Preferences *db.JSON[Preferences] `json:"preferences"`
}
```

`db.JSON` 把它的值保存在字段 `V` 中，和标准库的 `sql.Null` 一样。用 `db.NewJSON` 包装值，像绑定字符串或数字一样在查询中绑定它们，并在行扫描完成后读取 `V`：

```go
preferences := db.NewJSON(Preferences{Theme: "dark", Notifications: true})

_, err := db.Exec(ctx, "update users set preferences = ? where id = ?", preferences, 42)

user, err := db.SelectOne[User](ctx, "select id, roles, preferences from users where id = ?", 42)

theme := user.Preferences.V.Theme
```

把可为空的列的字段声明为指针（`*db.JSON[Preferences]`），`NULL` 时它为 `nil`。当你把用户作为 JSON 返回时，`db.JSON` 字段会编码为它所保存的值（`"roles": ["admin", "billing"]`），而不是一个带 `V` 键的对象。要按文档内部的某个键筛选（例如所有主题为 dark 的用户），请查看查询构造器中关于 [JSON 列](/go/docs/queries#json-columns)的部分。

对于自定义转换（例如以 `#ff2d20` 这样的文本存储的品牌颜色），给你的类型加一个 `Value` 方法，返回要写入的内容，再加一个 `Scan` 方法，把列读回来。它们就是标准库的 `driver.Valuer` 和 `sql.Scanner` 接口：

```go
import (
	"database/sql/driver"
	"fmt"
)

type Color struct {
	R, G, B uint8
}

func (c Color) Value() (driver.Value, error) {
	return fmt.Sprintf("#%02x%02x%02x", c.R, c.G, c.B), nil
}

func (c *Color) Scan(src any) error {
	var text string
	switch src := src.(type) {
	case string:
		text = src
	case []byte:
		text = string(src)
	default:
		return fmt.Errorf("color: can't scan a %T", src)
	}

	_, err := fmt.Sscanf(text, "#%02x%02x%02x", &c.R, &c.G, &c.B)

	return err
}
```

`Scan` 同时接受字符串和字节，因为有些驱动把文本列作为字符串返回，另一些则作为字节返回。

<a name="enums-uuids-and-ip-addresses"></a>
### 枚举、UUID 与 IP 地址

要存储少数几个固定值中的一个（比如文章的状态），声明一个字符串类型，并为每个值定义一个常量。字符串类型会按它所保存的字符串来绑定和扫描，所以不需要自己的方法：

```go
type Status string

const (
	Draft     Status = "draft"
	Published Status = "published"
)

_, err := db.Exec(ctx, "update posts set status = ? where id = ?", Published, 42)
```

对于 UUID，使用标准库的 `uuid.UUID`；对于 IP 地址，使用 `netip.Addr`。在所有数据库上，Laravel 都把它们写为文本（`203.0.113.7`），并把文本读回对应的类型。Schema 构造器的 [`UUID` 和 `IPAddress` 列](/go/docs/schema#column-types)保存的就是这种文本：

```go
import (
	"context"
	"net/netip"
	"uuid"

	"go.laravel.com/db"
)

func RecordLogin(ctx context.Context, userID int64, ip netip.Addr) error {
	_, err := db.Exec(ctx,
		"insert into logins (id, user_id, ip_address) values (?, ?, ?)",
		uuid.NewV7(), userID, ip,
	)

	return err
}
```

任何同时具有 `MarshalText` 和 `UnmarshalText` 方法的自定义类型也会以文本形式写入和读取，除非它是字符串、数字或布尔值，或者它有 `Value` 和 `Scan` 方法。读取一个被 `UnmarshalText` 拒绝的值会返回错误。可为空的列需要指针字段（`*netip.Addr`）。

<a name="dates-times-and-decimals"></a>
### 日期、时间与小数

把时刻（比如订单的支付时间）存储为 `time.Time`，把不含具体时间的日历日期（比如订单的发货日）存储为 [`date.Date`](/go/docs/time#calendar-dates)。可为空的列需要指针字段（`*time.Time`）：

```go
import (
	"context"
	"time"

	"go.laravel.com/date"
	"go.laravel.com/db"
)

type Order struct {
	ID      int64      `json:"id"`
	ShipsOn date.Date  `json:"ships_on"`
	PaidAt  *time.Time `json:"paid_at"`
}

func MarkPaid(ctx context.Context, id int64) (Order, error) {
	_, err := db.Exec(ctx, "update orders set paid_at = ? where id = ?", date.Now(ctx), id)
	if err != nil {
		return Order{}, err
	}

	return db.SelectOne[Order](ctx, "select id, ships_on, paid_at from orders where id = ?", id)
}
```

| Go 类型 | 保存的内容 | PostgreSQL | MySQL | SQLite |
| --- | --- | --- | --- | --- |
| `date.Date` | 日历日期 | `date` | `DATE` | 文本 |
| `time.Time` | 时刻 | `timestamptz` 或 `timestamp` | `TIMESTAMP` 或 `DATETIME` | 文本 |

无论 `time.Time` 的时区位置（location）是什么，Laravel 都以 UTC 写入，并以 UTC 读回时间，所以 `time.Time` 字段在所有数据库上都能读取 Schema 构造器的 `Timestamps()` 列，即使其中有些列不带时区。

对于价格或账户余额这类精确小数，使用 `numeric.Decimal` 而不是 `float64`，因为浮点数会产生舍入误差：`0.1 + 0.2` 的结果是 `0.30000000000000004`。例如，下面这个函数把运费加到订单总额上：

```go
import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/numeric"
)

func AddShipping(ctx context.Context, id int64) error {
	total, err := db.SelectOne[numeric.Decimal](ctx, "select total from orders where id = ?", id)
	if err != nil {
		return err
	}

	total = total.Add(numeric.MustParse("4.99"))
	_, err = db.Exec(ctx, "update orders set total = ? where id = ?", total, id)

	return err
}
```

`Add`、`Sub` 和 `Mul` 是精确的，而 `Div` 和 `Round` 会按你给定的小数位数做四舍五入（中间值向远离零的方向舍入）。比较小数要用 `Cmp` 或 `Equal` 而不是 `==`，因为 `==` 可能把两个相等的金额（`1.5` 和 `1.50`）判定为不同。可为空的列使用 `*numeric.Decimal` 字段。`Decimal` 编码为 JSON 时是一个字符串（`"149.99"`），所以 JavaScript 客户端能保留每一位数字。

`Decimal` 对应 `decimal` 列，Schema 构造器用 `table.Decimal` 创建它。用 `numeric.Parse` 从文本解析小数，而不要从浮点数转换，这样才能保留每一位数字。由于 SQLite 没有精确的小数类型，它把 `decimal` 列的小数部分存储为浮点数，大约只能保存 15 位数字，所以在 SQLite 上要把更高精度的小数存储在文本列中。

<a name="streaming-results"></a>
### 流式读取结果

`Select` 会一次性把所有匹配的行加载到内存中，在处理大表（比如完整的订阅者列表）时可能耗尽内存。要逐行处理，对 `db.Cursor` 使用 range，它会在数据库发送每一行时把它扫描为你指定的类型：

```go
for subscriber, err := range db.Cursor[Subscriber](ctx, "select * from subscribers order by id") {
	if err != nil {
		return err
	}

	// 发送新闻邮件...
}
```

游标会一直占用连接池中的一个连接，直到循环结束，所以不要在循环中做耗时的工作。要在遍历的同时更新这些行，使用查询构造器的 [`LazyByID`](/go/docs/queries#chunking-and-streaming)，它每次读取一页的行。

<a name="handling-errors"></a>
### 处理错误

失败的查询会返回一个 `*db.QueryError`，所以在处理器中把它传给 `web.Fail` 会产生 `500` 响应并上报该错误。错误信息包含数据库错误和 SQL，但不包含绑定的值，所以密码和令牌不会出现在日志中。

有两种失败通常需要 `500` 之外的应答：

- 当 `SelectOne` 找不到行时，它返回一个 `*db.NotFoundError`，它会以 `404` 响应，所以展示记录的处理器不需要自己做检查。要自己处理缺失的行，检查 `db.IsNotFound(err)`，它同时匹配 `*db.NotFoundError` 和 `sql.ErrNoRows`。
- 当一次写入违反了唯一索引时（例如第二个账户使用了相同的邮箱地址），`db.IsUniqueViolation(err)` 会报告这种情况。

例如，下面这个处理器为一个邮箱地址订阅新闻邮件。当该地址已经订阅时，它向用户显示一条验证错误，而不是 `500`：

```go
// handlers/subscribers/subscribers.go
package subscribers

import (
	"go.laravel.com/db"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type Subscribe struct {
	Email string `json:"email"`
}

func (f *Subscribe) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Email, rule.Required, rule.Email))
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Subscribe]()
	if err != nil {
		return web.Fail(err)
	}

	_, err = db.Exec(r, "insert into subscribers (email_address) values (?)", form.Email)
	if db.IsUniqueViolation(err) {
		return web.Invalid("email", "That email address is already subscribed.")
	}
	if err != nil {
		return web.Fail(err)
	}

	return web.Back().With("status", "You're subscribed!")
}
```

要对 PostgreSQL、MySQL、MariaDB 和 SQLite 上其他常见的数据库错误进行分类，`db.FailureOf(err)` 会返回失败的种类：

| 失败 | 匹配的情况 |
| --- | --- |
| `db.UniqueViolation` | 违反唯一约束或主键约束 |
| `db.ForeignKeyViolation` | 违反外键约束 |
| `db.CheckViolation` | 违反[检查约束](/go/docs/schema#check-constraints) |
| `db.Deadlock`、`db.LockTimeout` | 被数据库取消的事务，或者放弃等待锁的语句 |
| `db.ConnectionFailure`、`db.MissingDatabase` | 无法打开的连接，或者不存在的数据库 |
| `db.LostConnection` | 连接断开、服务器重启，或者故障转移后拒绝写入的原主库 |
| `db.InvalidValue` | 列的类型无法容纳的值 |

<a name="transactions"></a>
## 事务

在两个账户之间转账时，两次更新必须同时成功或同时失败。使用 `db.Transaction` 在数据库事务中执行一个函数。函数返回 `nil` 时 Laravel 提交事务，函数返回错误或发生 panic 时则回滚。该函数会收到一个处于事务中的上下文，你用它执行的每个查询都会加入这个事务：

```go
// accounts/accounts.go
package accounts

import (
	"context"

	"go.laravel.com/db"
)

func Transfer(ctx context.Context, from, to, amount int64) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		_, err := db.Exec(ctx, "update accounts set balance = balance - ? where id = ?", amount, from)
		if err != nil {
			return err
		}

		_, err = db.Exec(ctx, "update accounts set balance = balance + ? where id = ?", amount, to)

		return err
	})
}
```

`Transaction` 会原样返回函数的错误，所以其中的 `*db.NotFoundError` 仍然会以 `404` 响应，`errors.Is` 也仍然能匹配你自己的错误。当事务需要产生一个值时，使用 `db.TransactionValue`（或 `db.TransactionValueWithAttempts`），这样就不必在闭包之外声明变量：

```go
order, err := db.TransactionValue(r, func(ctx context.Context) (models.Order, error) {
	return createOrder(ctx, form)
})
```

要在命名连接上执行事务，把 [`db.Connection`](#using-more-than-one-database) 返回的上下文传给 `Transaction` 或 `TransactionValue`。

在函数内部，所有使用其上下文执行的操作都会加入事务：原生查询、[查询构造器](/go/docs/queries)、[模型](/go/docs/models)的写入及其钩子、[工厂](/go/docs/factories)、[`Unique` 和 `Exists`](/go/docs/validation#database-records) 验证规则，以及任何你把该上下文传进去的自定义函数。当缓存位于同一个数据库上时，对[数据库缓存存储](/go/docs/cache#the-database-store)的写入也会加入事务。

用一个已经处于事务中的上下文调用 `db.Transaction` 会创建一个保存点。当内层函数失败时，只有它的写入会回滚，外层事务继续进行。所以像 `accounts.Transfer` 这样的函数可以把自己的写入包在 `db.Transaction` 中，无论调用方是否处于事务中，它的行为都一样。

有几种查询在事务内部的行为有所不同：

- 你自己启动的 goroutine 如果在 `Transaction` 返回之后才查询，会以 `db.ErrTransactionEnded` 失败，因为事务已经不存在了。要么在函数内部等待这些工作完成，要么给 goroutine 传入 `db.Outside(ctx)`。
- 要写入一些必须在回滚后仍然保留的内容（比如一次失败的支付尝试的记录），用 `db.Outside(ctx)` 执行，它返回上下文的一个副本，其查询在事务之外执行。SQLite 同一时间只允许一个事务写入，所以在 SQLite 上要在事务开始之前或结束之后进行这类写入，因为它们会等待事务的锁。
- 在 [`db.Cursor`](#streaming-results) 循环内部的查询会以 `db.ErrCursorOpen` 失败，因为游标占用着事务的连接。请先用 `Select` 把行读出来。
- MySQL 和 MariaDB 在执行修改表结构的语句（比如 `create table`）时会提交事务，所以不要把 schema 变更放在事务中。

<a name="handling-deadlocks"></a>
### 处理死锁

在高并发下，两个事务可能发生死锁，数据库会取消其中一个。`TransactionWithAttempts` 会在发生死锁或锁等待超时时重新执行函数，直到达到你指定的总尝试次数：

```go
err := db.TransactionWithAttempts(ctx, 3, func(ctx context.Context) error {
	_, err := db.Exec(ctx, "update accounts set balance = balance + 1 where id = ?", 42)

	return err
})
```

其他错误（比如违反唯一约束）不会重试。不能执行两次的副作用（例如发送邮件）不要放在函数中，而是用 [`AfterCommit`](#after-commit-work) 把它们留到提交之后。

<a name="after-commit-work"></a>
### 提交之后的工作

有些工作只应在它所描述的数据提交之后才进行（比如通过邮件发送订单的收据）。`db.AfterCommit` 可以在事务内的任何位置注册这类工作，而不必把事务到处传递。下面这个函数记录一笔订单，并在订单提交后发送收据：

```go
import (
	"context"

	"go.laravel.com/db"

	"app/store"
)

func PlaceOrder(ctx context.Context, email string, total int64) error {
	_, err := db.Exec(ctx, "insert into orders (email, total) values (?, ?)", email, total)
	if err != nil {
		return err
	}

	return db.AfterCommit(ctx, func(ctx context.Context) error {
		return store.SendReceipt(ctx, email, total)
	})
}

err := db.Transaction(ctx, func(ctx context.Context) error {
	return PlaceOrder(ctx, "taylor@example.com", 4999)
})
```

这里的 `app/store` 代表你自己的一个包。没有活动的事务时，该函数会立即执行。如果事务回滚，Laravel 会丢弃它。在保存点内部，该函数会等到最外层的事务提交。

如果某个被暂存的函数失败了，数据已经提交，调用方没有什么可以撤销的。`Transaction` 会把这个错误作为 `*db.AfterCommitError` [上报](/go/docs/errors#reporting-and-carrying-on)并返回 `nil`，排在失败函数之后的那些被暂存的函数不会执行。

被暂存的函数保存在内存中，所以如果进程在它们执行之前停止，它们就会丢失。对于需要持久保证的后续工作，请改为[分发队列任务](/go/docs/queues#jobs-and-database-transactions)。用处于事务中的上下文分发的任务和[事件](/go/docs/events#database-transactions)会自动等待提交。

<a name="managing-a-transaction-yourself"></a>
### 自己管理事务

`db.Transaction` 会替你提交和回滚，对大多数代码来说它都是正确的选择。当你需要自己决定何时提交或回滚时，在 `db.From` 返回的 `*db.DB` 上调用 `Begin`，然后在 `Begin` 返回的事务上调用 `Commit` 或 `Rollback`。回滚一个已提交的事务不会有任何效果，所以在 `Begin` 之后立即 defer `Rollback`，这样任何提前返回都会回滚事务：

```go
tx, err := db.From(ctx).Begin(ctx)
if err != nil {
	return err
}
defer tx.Rollback(ctx)

if _, err := tx.Exec(ctx, "insert into notes (body) values ('Keep this note')"); err != nil {
	return err
}

savepoint, err := tx.Begin(ctx)
if err != nil {
	return err
}

if _, err := savepoint.Exec(ctx, "insert into notes (body) values ('Discard this note')"); err != nil {
	return err
}
if err := savepoint.Rollback(ctx); err != nil {
	return err
}

return tx.Commit(ctx)
```

如示例所示，在事务上调用 `Begin` 会创建一个保存点。查询构造器和模型只有在你传给它们 `tx.Context(ctx)` 时才会加入事务，它返回上下文的一个副本，其查询在 `tx` 上执行。

<a name="concurrent-work-in-a-transaction"></a>
### 事务中的并发工作

有时事务内的工作可以拆分成互不依赖的几个部分，比如在调用仓库服务的同时为订单中的每件商品预留库存。事务运行在一个连接上，而一个连接同一时间只能执行一个查询，所以各部分的查询会轮流执行，它们的其他工作则同时进行。嵌套的 `db.Transaction` 会一直占用连接直到它结束，所以其他部分的写入不会落进它的保存点。要在你自己的 goroutine 中执行各个部分，给每个 goroutine 传入 `db.Concurrent(ctx)`，它会把其查询标记为需要等待其他查询的工作：

```go
// orders/orders.go
package orders

import (
	"context"
	"errors"
	"sync"

	"go.laravel.com/db"

	"app/inventory"
	"app/models"
)

func Reserve(ctx context.Context, items []models.OrderItem) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		var wg sync.WaitGroup
		errs := make([]error, len(items))
		for i, item := range items {
			wg.Go(func() {
				errs[i] = inventory.Reserve(db.Concurrent(ctx), item)
			})
		}
		wg.Wait()

		return errors.Join(errs...)
	})
}
```

这里的 `app/inventory` 代表你自己的一个包，它的 `Reserve` 会执行自己的查询和嵌套事务。[`task`](/go/docs/tasks#tasks-in-a-transaction) 包的函数（包括 `task.Run`）会替你给每个函数传入一个 `db.Concurrent` 上下文。

当另一个 goroutine 的嵌套事务处于打开状态时，没有使用 `db.Concurrent` 的 goroutine 会以 `db.ErrSavepointOpen` 失败。在嵌套的 `db.Transaction` 内部，要用内层函数收到的 `ctx` 执行查询，因为使用外层函数的 `ctx` 执行查询会以同样的错误失败。

<a name="using-more-than-one-database"></a>
## 使用多个数据库

`db.Select`、`db.Exec` 等函数都在默认数据库上执行。要在[命名连接](#defining-more-connections)上执行查询，把上下文和连接的名称传给 `db.Connection`。它返回上下文的一个副本，其查询在该连接上执行，所以当你把这个上下文传给原生 SQL、[查询构造器](/go/docs/queries)、[模型](/go/docs/models)和事务时，它们都会在那个连接上执行：

```go
func Totals(r *web.Request) *web.Response {
	type regionTotal struct {
		Region string `json:"region"`
		Total  int64  `json:"total"`
	}

	reporting := db.Connection(r, "reporting")

	totals, err := db.Select[regionTotal](
		reporting,
		"select region, sum(total) as total from sales group by region",
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(totals)
}
```

使用不在 `cfg.Database.Connections` 中的名称会触发 panic，并列出现有的名称，因为拼错的名称是代码中的错误，而不是请求中的错误。要在命名连接上运行[迁移](/go/docs/migrations#choosing-a-connection)，把它的名称传给 `migrate --database`。

由于 Laravel 不会在不同数据库引擎之间转换原生 SQL，你可以在编写特定于数据库的 SQL 时检查连接的 `Dialect`。例如，PostgreSQL 的 `like` 区分大小写，所以在它上面按名称搜索要用 `ilike`：

```go
query := "select * from users where name like ?"
if db.From(ctx).Dialect() == db.Postgres {
	query = "select * from users where name ilike ?"
}

users, err := db.Select[models.User](ctx, query, "tay%")
```

方言有 `db.Postgres`、`db.MySQL`、`db.MariaDB` 和 `db.SQLite`。

<a name="opening-databases-at-runtime"></a>
### 在运行时打开数据库

有些应用把每个客户的数据放在各自独立的数据库中，并把每个客户的数据库 URL 存储在一张表里，而不是配置中。用 `db.Open` 打开这样的数据库，它接收 URL 和可供选择的驱动。`*db.DB` 的 `Context` 方法返回上下文的一个副本，其查询在该数据库上执行：

```go
conn, err := db.Open(db.Config{URL: customer.DatabaseURL, MaxConnections: 5}, postgres.Driver)
if err != nil {
	return err
}

ctx = conn.Context(ctx)

unpaid, err := db.Table("invoices").WhereEq("paid", false).Count(ctx)
```

`*db.DB` 是一个连接池，`db.Open` 直到第一次查询才会真正连接。每个客户的数据库只打开一次（例如保存在一个 map 中，由你的某个[服务](/go/docs/services)用互斥锁保护）并重复使用，因为每个请求都打开一次会让它的连接一直处于打开状态。对不再需要的 `*db.DB` 调用 `Close` 以关闭它的连接池。

<a name="read-and-write-connections"></a>
## 读写连接

随着流量增长，你可能希望把 `select` 语句发送到只读副本，而把所有写入发送到主库。在 `DB_READ_HOSTS` 中列出副本的主机：

```ini
DATABASE_URL=postgres://app:secret@primary.internal/app
DB_READ_HOSTS=replica-1.internal,replica-2.internal:5433
```

每个副本都使用 `DATABASE_URL` 的凭据、数据库和选项来连接，只改变主机。不带端口的主机（`replica-1.internal`）使用 `DATABASE_URL` 的端口。Laravel 会为每次 select 随机挑选一个副本。

有时某个副本需要自己的凭据（比如一个只读用户）或不同的数据库名。对于这样的副本，列出它的完整 URL 而不是主机，Laravel 会原样使用这个 URL。你可以在同一个列表中混用两种形式：

```ini
DATABASE_URL=postgres://app:secret@primary.internal/app
DB_READ_HOSTS=replica-1.internal,postgres://reader:secret@replica-2.internal/app
```

如果你的服务商为主库提供了单独的 URL（比如一个会故障转移到新主库的写入端点），把它设置在 `DB_WRITE_URL` 中。此后写入和事务使用 `DB_WRITE_URL`，而只写了主机的副本仍然从 `DATABASE_URL` 获取凭据、数据库和选项：

```ini
DATABASE_URL=postgres://app:secret@db.internal/app
DB_WRITE_URL=postgres://app:secret@writer.db.internal/app
DB_READ_HOSTS=reader-1.db.internal,reader-2.db.internal
```

一个连接上的所有 URL 必须使用同一种数据库驱动，所以你不能把 PostgreSQL 的写库和 MySQL 的副本搭配使用。对于命名连接，改为设置其 `config.Connection` 的 `WriteURL` 和 `ReadHosts` 字段。

事务之外的 select 会从副本读取，除非它用 `LockForUpdate` 或 `SharedLock` 锁定行。其他所有语句，以及事务中的所有查询，都使用主库：设置了 `DB_WRITE_URL` 时用它，否则用 `DATABASE_URL`。原生查询、查询构造器和模型都遵循这些规则。

副本可能会短暂地落后于主库。因此，一旦某个请求、队列任务或控制台命令向某个连接写入过数据，它之后在该连接上的读取就会使用主库，从而总能读到自己写入的内容。如果你希望这些读取仍然走副本，把 `DB_STICKY` 设置为 `false`，或者把命名连接的 `config.Connection` 的 `Sticky` 字段设置为 `config.NeverSticky`。要强制让单个查询走主库（例如读取另一个请求刚刚写入的行），把 `db.Writer(r)` 作为上下文传入：

```go
post, err := db.Table("posts").Find[models.Post](db.Writer(r), id)
```

要让请求余下部分的所有读取都走主库，用请求调用 `db.ReadFromWriter`：

```go
db.ReadFromWriter(r)
```

<a name="preventing-stale-reads-across-requests"></a>
### 防止跨请求读到过期数据

当有人编辑了一篇文章、浏览器重新加载它时，副本上可能还是旧标题。要给副本留出追赶的时间，在 `bootstrap/app.go` 中把 `PreventStaleDatabaseReads` 追加到 `web` 中间件组：

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(middleware.PreventStaleDatabaseReads{})
},
```

在某个请求向默认数据库连接写入并结束后的两秒内，同一 Session 中后续的请求会从该连接的主库读取。其他连接上的读取以及来自其他 Session 的请求保持原有的路由方式。执行写入的那个请求本身的读取已经在使用主库，除非你把 `DB_STICKY` 设置为 `false`。

如果副本通常需要更长时间才能追上，用 `middleware.PreventStaleDatabaseReads{Window: 5 * time.Second}` 设置更长的时间窗口。在执行写入的路由和执行读取的路由上，这个中间件都必须在 [Session 启动](/go/docs/session#interacting-with-the-session)之后运行。

<a name="logging-queries"></a>
## 记录查询日志

要在开发时查看应用执行的每个查询，把 `LOG_LEVEL` 设置为 `debug`：

```ini
LOG_LEVEL=debug
```

此后 Laravel 会[记录](/go/docs/logging)每个查询的 SQL 和耗时，但不包含绑定的值。处理器执行的查询会带有请求的 ID，所以你可以找出某个请求发出的所有查询：

```text
time=2026-11-10T14:03:27.512Z level=DEBUG msg=query sql="select * from users where id = $1" duration_ms=0.42 dialect=postgres request_id=6f1c0a9d2b3e4f5a8c7d9e0f1a2b3c4d
```

<a name="listening-for-queries"></a>
## 监听查询

要对应用执行的每个查询做出响应（例如报告慢查询），在 `bootstrap/app.go` 中给选项设置一个 `QueryListener`：

```go
// bootstrap/app.go
package bootstrap

import (
	"context"
	"log/slog"
	"time"

	laravel "go.laravel.com"
	"go.laravel.com/db"
)

func Options() laravel.Options {
	return laravel.Options{
		// ...
		QueryListener: func(ctx context.Context, q db.ExecutedQuery) {
			if q.Duration > 500*time.Millisecond {
				slog.WarnContext(
					ctx,
					"slow query",
					"connection", q.Connection,
					"sql", q.SQL,
					"duration", q.Duration,
				)
			}
		},
	}
}
```

Laravel 会在所有连接上的每个成功查询之后调用这个监听器，包括[事务](#transactions)的开始、提交、回滚和保存点。它会收到执行该查询的上下文和一个 `db.ExecutedQuery`，后者提供 `SQL`、`Duration`、`Dialect` 和 `Connection`（例如 `default` 或 `reporting`）。SQL 中保留占位符，但不包含绑定的值，所以密码和令牌不会出现在日志中。监听器在查询返回之前执行（对于返回行的查询，则是在行关闭之后），所以要让它保持快速。对于你自己用 `db.Open` 打开的连接，设置其 `db.Config` 的 `Listener` 字段。

<a name="using-databasesql-directly"></a>
## 直接使用 database/sql

当你需要 Laravel 没有封装的功能时，使用 `database/sql` 自己的方法。`*db.DB` 具有 `ExecContext`、`QueryContext`、`QueryRowContext` 和 `PrepareContext`，所以你可以把它传给调用这些方法的库，比如 [sqlc](https://sqlc.dev) 生成的代码。`db.From` 返回上下文中的 `*db.DB`。在 `db.Transaction` 内部，这个 `*db.DB` 就是事务本身，所以该库的查询会加入事务：

```go
// sqlc 根据你的 SQL 生成了 queries 包。
post, err := queries.New(db.From(r)).FindPost(r, id)
```

这些方法会把 SQL 原样发送给驱动，所以查询要使用驱动自己的占位符：PostgreSQL 上是 `$1`、`$2` 等，MySQL 和 SQLite 上是 `?`。缺失的行是 `sql.ErrNoRows` 而不是 `*db.NotFoundError`，所以要用 `errors.Is` 检查它，并在需要时返回 `web.Abort(http.StatusNotFound)`。

如果某个库需要 `*sql.DB`，`Pool` 方法会返回底层的那个。在这个 `*sql.DB` 上执行的查询会跳过 Laravel 的查询监听器，并且永远不会加入事务，即使你是在事务上调用的 `Pool`。

<a name="testing"></a>
## 测试

涉及数据库的测试需要有表可查，并且每次都要从干净的状态开始。新应用会在 `tests/tests.go` 中传入 [`laraveltest.RefreshDatabase`](/go/docs/testing#refreshing-the-database)，所以每个测试都会得到一个与你的数据库并列的数据库（比如 `laravel_test_1`），它由你的[迁移](/go/docs/migrations)构建，并且测试运行在一个会在测试结束时回滚的事务中。测试发出的请求以及你用 `client.Context()` 调用的代码都运行在这个事务中。要全面了解数据库断言、数据填充以及在测试中刷新数据库，请查看测试指南中关于[测试数据库](/go/docs/testing#testing-the-database)的部分。
