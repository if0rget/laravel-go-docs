# 数据库：迁移

- [简介](#introduction)
- [生成迁移](#generating-migrations)
- [迁移结构](#migration-structure)
    - [框架数据表](#framework-tables)
    - [修改已运行的迁移](#changing-a-migration-that-has-run)
    - [不使用事务运行迁移](#running-a-migration-without-a-transaction)
    - [支持多种数据库](#supporting-several-databases)
- [运行迁移](#running-migrations)
    - [创建不存在的数据库](#creating-a-missing-database)
    - [查看哪些迁移已运行](#checking-which-migrations-have-run)
    - [重建数据库](#rebuilding-the-database)
    - [选择连接](#choosing-a-connection)
    - [在生产环境运行迁移](#running-migrations-in-production)
- [注册迁移](#registering-migrations)
    - [包的迁移](#package-migrations)
- [压缩迁移](#squashing-migrations)
- [测试](#testing)

<a name="introduction"></a>
## 简介

迁移就像是数据库的版本控制。它让你的团队可以用代码定义数据库结构并共享它。如果你曾经不得不在队友拉取你的改动之后，告诉他们给本地数据库加上某一列，那么你遇到的正是迁移要解决的问题。

每个迁移都是 `database/migrations` 中的一个 Go 函数，它使用 [Schema 构造器](/go/docs/schema)或 SQL 来修改你的数据库结构。Laravel 把运行过的每个迁移记录在 `migrations` 表中，因此 `migrate` 命令只会运行某个数据库尚未执行过的迁移。迁移会被编译进应用的二进制文件，因此部署后的服务器无需你的源文件就能运行它们。

<a name="generating-migrations"></a>
## 生成迁移

你可以使用 `make:migration` 命令生成迁移。它会在 `database/migrations` 中写入一个文件，文件名以当前的 UTC 时间开头，因此你的迁移会按创建的顺序运行：

```shell
laravel make:migration create_posts_table
```

该命令还会把新迁移添加到 `database/migrations/migrations.go` 的 `All` 列表中，你的应用正是通过这个列表找到它的。要进一步了解这个列表，请参阅[注册迁移](#registering-migrations)一节。

`make:migration` 会根据迁移的名称来推测数据表，以及该迁移是否要创建这张表。`create_posts_table` 或 `create_posts` 这样的名称，会让迁移以一张带有 `id` 和时间戳的新 `posts` 表作为起点；而 `add_slug_to_posts_table` 这样的名称，则会让迁移以一个针对 `posts` 的空 `schema.Alter` 作为起点，表名取自最后一个 `_to_`、`_from_` 或 `_in_` 之后的部分。

如果名称中看不出是哪张表，生成的迁移就是空的。你也可以自己指定表名：用 `--create=posts` 表示新建表，或者用 `--table=posts` 表示已有的表：

```shell
laravel make:migration add_featured_flag --table=posts
```

<a name="migration-structure"></a>
## 迁移结构

每个迁移都是一个接收上下文并返回 error 的函数，Laravel 会在每个数据库上调用它一次。`make:migration` 根据迁移的名称为函数命名，因此 `create_posts_table` 会变成 `createPostsTable`。例如，下面这个迁移使用 [Schema 构造器](/go/docs/schema)创建一张 `posts` 表，它会为 PostgreSQL、MySQL、MariaDB 或 SQLite 生成正确的 SQL：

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
		table.Timestamp("published_at").Nullable()
		table.Timestamps()

		table.Index("user_id", "published_at")
	})
}
```

要查看可以添加到数据表上的所有列类型、索引和约束，请参阅 [Schema 构造器指南](/go/docs/schema)。迁移也可以像应用的其余部分一样查询数据库，使用 [`db.Exec`](/go/docs/database#running-queries)、[查询构造器](/go/docs/queries)或[模型](/go/docs/models)（例如，为已有的行填充新增的列）。

Laravel 在同一个事务中运行每个迁移并写入它在 `migrations` 表中的记录，这个事务由迁移的 `ctx` 携带。你用 `ctx` 执行的每一次 Schema 构造器调用、查询和模型写入都会加入这个事务。在 PostgreSQL 和 SQLite 上，失败的迁移会干净地回滚，不会留下不完整的结构变更，因此你可以修复迁移后再次运行 `migrate`。

MySQL 和 MariaDB 每执行一条修改数据表的语句（比如 `CREATE TABLE`）就会提交事务，因此在这些数据库上，失败的迁移可能会让它之前的语句保持已生效的状态。为了避免在 MySQL 和 MariaDB 上出现只执行了一半的迁移，请把每一项数据表变更放在单独的迁移中。

<a name="framework-tables"></a>
### 框架数据表

Laravel 的某些数据库驱动把数据保存在你很少改动的表中，比如 `database` 缓存存储的 `cache` 表，或者 `database` 队列驱动的 `jobs` 表。你不必在应用中逐一写出每个驱动的列，而是可以在 `database/migrations/migrations.go` 中直接把驱动的迁移辅助函数作为 `Run` 传入：

```go
// database/migrations/migrations.go
package migrations

import (
	"go.laravel.com/cache"
	"go.laravel.com/db"
	"go.laravel.com/queue"
)

var All = []db.Migration{
	{Name: "0001_01_01_000001_create_cache_table", Run: cache.CreateTables},
	{Name: "0001_01_01_000002_create_jobs_table", Run: queue.CreateTables},
}
```

| 辅助函数 | 创建的表 |
| --- | --- |
| `cache.CreateTables` | [缓存存储](/go/docs/cache#the-database-store)的 `cache` 和 `cache_locks` 表 |
| `feature.CreateTable` | [功能开关存储](/go/docs/feature-flags#the-features-table)的 `features` 表 |
| `queue.CreateTables` | [队列](/go/docs/queues#the-jobs-table)的 `jobs`、`failed_jobs`、`job_batches` 和 `job_batch_jobs` 表 |
| `session.CreateTable` | [Session 驱动](/go/docs/session#the-database-session-table)的 `sessions` 表 |
| `workflow.CreateTables` | [工作流存储](/go/docs/workflows#the-workflow-tables)的五张 `workflow_*` 表 |

如果你以后想定制其中某张表（比如添加索引或列），请在它运行之后编写一个新的前向迁移。

<a name="changing-a-migration-that-has-run"></a>
### 修改已运行的迁移

迁移只会向前运行：没有 `down` 函数，也没有回滚命令。在生产环境中回滚结构变更往往并不安全，因为删除表或列有丢失线上数据的风险。要在已上线的应用中修改或撤销之前某个迁移所做的事情，请编写一个新的迁移，比如删除之前某个迁移添加的列：

```go
// database/migrations/2026_11_12_090000_drop_posts_published_at.go
func dropPostsPublishedAt(ctx context.Context) error {
	return schema.Alter(ctx, "posts", func(table *schema.Blueprint) {
		table.DropColumn("published_at")
	})
}
```

Laravel 通过迁移在 `All` 中的条目所给出的 `Name` 来跟踪每个迁移，`make:migration` 会把它设为去掉 `.go` 的文件名。一旦某个迁移已经在共享环境或生产环境中运行过，就绝不要再编辑或重命名它：被编辑过的迁移不会再次运行，而被重命名的迁移会运行第二次。

> [!NOTE]
> 在本地开发期间，在应用上线之前或者新迁移部署之前，你可以直接编辑该表已有的迁移，然后运行 [`migrate:fresh`](#rebuilding-the-database) 从头重建本地数据库。

<a name="running-a-migration-without-a-transaction"></a>
### 不使用事务运行迁移

有些语句无法在事务中运行，比如 PostgreSQL 上的 [`Online`](/go/docs/schema#changing-large-tables) 索引构建；而大规模的数据回填往往需要分批提交，而不是让一个长事务一直开着。要让迁移不使用自动事务运行，请在它位于 `All` 中的条目上设置 `NoTransaction`：

```go
// database/migrations/migrations.go
var All = []db.Migration{
	// ...
	{Name: "2026_11_10_160000_index_posts_slug", Run: indexPostsSlug, NoTransaction: true},
}
```

这样一来，迁移的 `ctx` 携带的就是连接池而不是事务。例如，下面这个迁移在 PostgreSQL 上构建索引，而不会阻塞对 `posts` 的写入：

```go
// database/migrations/2026_11_10_160000_index_posts_slug.go
func indexPostsSlug(ctx context.Context) error {
	// 并发构建失败会留下一个无效的索引，因此在重试之前先删除它。
	if _, err := db.Exec(ctx, "drop index concurrently if exists posts_slug_index"); err != nil {
		return err
	}

	return schema.Alter(ctx, "posts", func(table *schema.Blueprint) {
		table.Index("slug").Online()
	})
}
```

每条语句都会立即提交，函数返回 `nil` 之后 Laravel 才会记录该迁移。如果不使用事务的迁移中途失败，已经执行过的语句会保持生效，下一次 `migrate` 会从头重新运行整个迁移。请把这类迁移写成运行两次也安全的形式（例如像上面那样使用 `if exists`）。

<a name="supporting-several-databases"></a>
### 支持多种数据库

虽然大多数应用只面向一种数据库，但[包](#package-migrations)附带的迁移往往需要在应用所使用的任意数据库上运行。Schema 构造器会替你转换可移植的结构定义，但你传给 `db.Exec` 的 SQL,Laravel 会原封不动地发送出去。当迁移需要针对某一种数据库编写 SQL 时，请用 `db.From(ctx).Dialect()` 检查连接的方言：

```go
// database/migrations/2026_11_11_090000_index_published_posts.go
func indexPublishedPosts(ctx context.Context) error {
	var query string

	switch db.From(ctx).Dialect() {
	case db.Postgres, db.SQLite:
		query = "create index posts_published_at_index on posts (published_at) " +
			"where published_at is not null"
	case db.MySQL, db.MariaDB:
		// MySQL 和 MariaDB 没有部分索引，因此它们会为每一行建立索引。
		query = "create index posts_published_at_index on posts (published_at)"
	}

	_, err := db.Exec(ctx, query)

	return err
}
```

<a name="running-migrations"></a>
## 运行迁移

要运行所有尚未运行的迁移，请使用 `migrate` 命令：

```shell
laravel migrate
```

`migrate` 在第一次运行时创建 `migrations` 表，然后按名称顺序运行待执行的迁移。如果某个迁移失败，`migrate` 会停下来，并打印数据库的错误以及引发错误的 SQL。在它之前的迁移保持已生效的状态，因此修复失败的迁移之后，再次运行 `migrate` 即可执行剩余的迁移。

<a name="creating-a-missing-database"></a>
### 创建不存在的数据库

在一台新机器上，`DATABASE_URL` 指向的数据库可能还不存在。在 PostgreSQL、MySQL 和 MariaDB 上，`migrate` 和 `migrate:fresh` 会询问是否创建它，你也可以传入 `--force` 不经询问直接创建。Laravel 使用该 URL 中的凭据进行连接，因此 URL 中的用户必须拥有创建数据库的权限。

SQLite 会在应用第一次打开数据库时自行创建数据库文件，只要该文件所在的目录存在即可，详见[数据库指南](/go/docs/database#sqlite)。

<a name="checking-which-migrations-have-run"></a>
### 查看哪些迁移已运行

`migrate:status` 会列出每个迁移以及它是否已经运行。每次运行 `migrate` 时，它所运行的迁移共用同一个批次号：

```text
Migration                                Batch  Status
2026_09_01_120000_create_audits_table    1      ran, not registered
2026_10_20_090000_create_teams_table     1      ran
2026_10_21_110000_add_team_to_users             pending, out of order
2026_10_27_143000_create_posts_table     2      ran
2026_10_28_101500_create_comments_table         pending
```

`pending, out of order` 标记的是一个待执行、但比某个已运行的迁移更早的迁移（比如从另一个分支合并进来的迁移），`migrate` 仍然会运行它。`ran, not registered` 标记的是数据库已经运行过、但 `All` 中已不再列出的迁移，这通常是因为你重命名或删除了它。

当 `database/migrations` 中存在 `All` 没有列出的迁移文件时（比如你手动添加的文件），`migrate:status` 会就此发出警告，因为在你把它加入 `All` 之前，`migrate` 不会运行它。

<a name="rebuilding-the-database"></a>
### 重建数据库

在本地开发期间，你可能想从头重建数据库。`migrate:fresh` 命令会删除数据库中的所有表和视图，然后从头运行你的全部迁移。在 PostgreSQL 上，它还会删除搜索路径上各个 schema 中的函数、存储过程、自定义类型（包括枚举）、域和序列，同时保留已安装的扩展（如 `citext`）及其对象：

```shell
laravel migrate:fresh
```

`migrate:fresh` 会删除数据库中的每一张表，包括那些并非由迁移创建的表，因此不要对与其他应用共用的数据库运行它。

要在重建之后立即填充数据库，请传入 `--seed` 来运行你的[填充器](/go/docs/seeding)，或者传入 `--seeder=posts` 按名称运行某一个填充器：

```shell
laravel migrate:fresh --seed
```

<a name="choosing-a-connection"></a>
### 选择连接

迁移在你的默认数据库（即 `DATABASE_URL` 指向的数据库）上运行，除非你给 `migrate`、`migrate:fresh` 或 `migrate:status` 传入 `--database` 并指定[另一个连接](/go/docs/database#using-more-than-one-database)的名称，比如一个报表数据库：

```shell
laravel migrate --database reporting
```

迁移的 `ctx` 携带着这个连接，因此迁移内部的 Schema 构造器和 `db.Exec` 调用同样会作用于它。每个连接都有自己的 `migrations` 表，因此每个数据库各自记录它运行过哪些迁移。

<a name="running-migrations-in-production"></a>
### 在生产环境运行迁移

由于迁移可能修改或删除生产数据，只要 `APP_ENV` 是 `production` 或者没有设置，`migrate` 和 `migrate:fresh` 就会要求确认。传入 `--force` 可以跳过确认提示直接运行（例如在部署脚本中）。如果没有 `--force`，没有终端可以回应提示的部署脚本会直接失败，而不会执行迁移。在服务器上，请直接运行编译好的二进制文件，而不是 `laravel`：

```shell
./app migrate --force
```

部署到多台服务器时，请只在一台服务器或一个部署步骤中运行 `migrate`。即使两台服务器确实同时运行了它，`migrate` 在运行期间也会持有一个数据库锁，因此每个迁移仍然只会运行一次。

> [!NOTE]
> 在 [Laravel Cloud](https://laravel.com/cloud) 上部署时，请把 `./app migrate --force` 放进你的部署命令中。无论你有多少个实例，Cloud 在每次部署时只运行它们一次，因此你无需自己协调。

<a name="registering-migrations"></a>
## 注册迁移

Go 无法在运行时发现某个目录中的函数，因此 `database/migrations/migrations.go` 在 `All` 中列出你的迁移，`make:migration` 会把每个新迁移添加到列表末尾：

```go
// database/migrations/migrations.go
package migrations

import "go.laravel.com/db"

// All 是应用的迁移，migrate 会按名称顺序运行它们。
var All = []db.Migration{
	{Name: "2026_11_10_120000_create_posts_table", Run: createPostsTable},
	{Name: "2026_11_10_160000_index_posts_slug", Run: indexPostsSlug, NoTransaction: true},
}
```

新应用在 `bootstrap/app.go` 中把这个列表传给 Laravel，因此 `All` 中的每个迁移都会自动运行：

```go
return laravel.Options{
	// ...
	Migrations: migrations.All,
}
```

无论迁移在 `All` 中的顺序如何，`migrate` 都按名称顺序运行它们，因此从另一个分支合并进来的迁移可以放在列表中的任何位置。如果两个迁移同名，`migrate` 会拒绝运行。

<a name="package-migrations"></a>
### 包的迁移

包可以附带自己的迁移，比如计费包用来存储发票的表，并在它们的 [`Register` 方法](/go/docs/packages#the-register-method)中添加这些迁移。Laravel 会把包的迁移与应用的迁移放在一起，按名称顺序运行：

```go
func (b *Billing) Register(app *laravel.Registrar) error {
	app.Migrations(migrations.All...)

	return nil
}
```

包把它的迁移放在自己的 `migrations` 包中，其中有一个与你的应用类似的 `All` 列表。要了解更多信息，请参阅[包开发指南中关于迁移的一节](/go/docs/packages#migrations)。

<a name="squashing-migrations"></a>
## 压缩迁移

随着应用的开发，你的 `database/migrations` 目录可能会积累数百个迁移，而每个新数据库（包括你的测试数据库）都必须把它们全部运行一遍。如果你愿意，可以用 `schema:dump` 命令把迁移压缩成单个 SQL 文件：

```shell
laravel schema:dump

# 导出数据库结构，并删除其中已包含的迁移...
laravel schema:dump --prune
```

运行这个命令时，Laravel 会把数据库的结构以及 `migrations` 表中的行写入 `database/schema/<connection>-schema.sql`。对于默认连接，这个文件是 `database/schema/default-schema.sql`（当 `DB_CONNECTION` 选择了某个具名[连接](/go/docs/database#using-more-than-one-database)时，则是 `<name>-schema.sql`）。传入 `--database` 可以导出另一个连接，传入 `--path` 可以把文件写到别处，传入 `--without-migration-data` 可以略去 `migrations` 表中的行。

传入 `--prune` 会删除 `database/migrations` 中的迁移文件（保留 `migrations.go` 和所有 `_test.go` 文件），并清空 `All`，使这个包仍然可以编译。

当你在 `migrations` 表为空的数据库（新数据库，或者刚执行完 `migrate:fresh` 的数据库）上运行 `migrate` 时，Laravel 会先加载该连接的结构文件，然后运行导出之后新增的迁移。`migrate:status` 不会在表格中列出已压缩的迁移，而是用一行文字汇总它们：

```text
Migration                              Batch  Status
2026_11_20_090000_add_avatar_to_users         pending

42 migrations are squashed into the schema dump.
```

新应用在 `database/schema/schema.go` 中嵌入 `database/schema`，并在 `bootstrap/app.go` 中把它传给 Laravel，这样只运行编译后二进制文件的服务器仍然可以根据导出文件构建新数据库：

```go
return laravel.Options{
	// ...
	Migrations: migrations.All,
	Schema:     schema.Dumps,
}
```

导出结构之后请重新构建二进制文件，就像添加迁移之后那样。如果某个连接没有嵌入的导出文件，Laravel 会改为从磁盘读取 `database/schema/<connection>-schema.sql`。你可以给 `migrate` 或 `migrate:fresh` 传入 `--schema-path` 来加载指定的文件，或者传入 `--schema-only` 只加载结构而不运行待执行的迁移。

你应该把结构文件提交到版本控制中，这样团队中的其他开发者就能快速创建应用的初始数据库结构。

你的测试同样会加载默认连接的结构文件。如果测试使用的数据库驱动与本地开发不同，比如开发时使用 PostgreSQL 而测试使用 SQLite，请在 `bootstrap/app.go` 中定义一个专用的[连接](/go/docs/database#defining-more-connections)，让它拥有自己的结构文件：

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Connections = map[string]config.Connection{
		"testing": {
			URL: env.String("TESTING_DATABASE_URL", "sqlite:database/testing.sqlite"),
		},
	}
}
```

在 [`.env.testing`](/go/docs/testing#configuring-your-tests) 中选择该连接：

```ini
DB_CONNECTION=testing
```

然后导出这两个连接，这样 `laraveltest.RefreshDatabase` 就会把 `database/schema/testing-schema.sql` 加载到每个测试数据库中：

```shell
laravel schema:dump
laravel migrate --database=testing
laravel schema:dump --database=testing --prune
```

> [!WARNING]
> 迁移压缩支持 PostgreSQL、MySQL、MariaDB 和 SQLite，并且会使用数据库的命令行客户端（`pg_dump` 和 `psql`、`mysqldump` 和 `mysql`，或者 `sqlite3`）。请在所有需要导出或加载结构的机器上安装该客户端，包括 CI 和生产服务器。内存中的 SQLite 测试数据库会直接加载结构文件，无需客户端。

<a name="testing"></a>
## 测试

要在测试之前运行迁移，请在构建测试客户端时传入 [`laraveltest.RefreshDatabase`](/go/docs/testing#refreshing-the-database)，新应用就是这样做的。Laravel 会在多次运行之间保留迁移好的测试数据库，并在你的代码或结构文件发生变化时，根据[结构文件](#squashing-migrations)和每个迁移重建它，因此你无需自己迁移测试数据库。
