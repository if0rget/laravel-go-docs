# 缓存

- [简介](#introduction)
- [配置](#configuration)
    - [database 存储](#the-database-store)
    - [Redis 存储](#the-redis-store)
    - [failover 存储](#the-failover-store)
    - [使用多个存储](#using-several-stores)
- [使用缓存](#using-the-cache)
    - [获取缓存项](#retrieving-items)
    - [获取并存储](#retrieve-and-store)
    - [Stale while revalidate](#stale-while-revalidate)
    - [存储缓存项](#storing-items)
    - [计数器](#counters)
    - [移除缓存项](#removing-items)
    - [记忆化读取](#memoizing-reads)
- [原子锁](#atomic-locks)
    - [管理锁](#managing-locks)
    - [跨进程管理锁](#managing-locks-across-processes)
    - [刷新锁](#refreshing-locks)
- [日志](#logging)
- [自定义缓存存储](#cache-stores-of-your-own)
- [测试](#testing)

<a name="introduction"></a>
## 简介

应用执行的某些工作可能很慢或代价很高，比如生成一份需要几秒钟的报表，或调用一个限制调用频率的外部 API。当这些数据并非每次请求都会变化时，你可以把它缓存一段时间，这样后续请求就会读取已存储的值，而不必重复这项工作。

Laravel 为所有缓存存储提供了同一套 API，因此你可以从内存存储起步，之后迁移到数据库或 Redis，而无需修改应用代码。例如，下面这个仪表盘处理器最多每 10 分钟统计一次用户数：

```go
package dashboard

import (
	"context"
	"fmt"
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/db"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	users, err := cache.Remember(
		r,
		"users:count",
		10*time.Minute,
		func(ctx context.Context) (int, error) {
			return db.Table("users").Count(ctx)
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(fmt.Sprintf("%d users", users))
}
```

<a name="configuration"></a>
## 配置

`CACHE_STORE` 环境变量用于选择 `cache` 包的函数所使用的默认存储。Laravel 内置了几种存储：

| 存储 | 值保存在 |
| --- | --- |
| `memory` | 每个进程的内存中，存续到进程退出为止。未设置 `CACHE_STORE` 时 Laravel 会使用它。 |
| `database` | 共享的[数据库](/go/docs/database)表中，详见 [database 存储](#the-database-store)。 |
| `redis` | 共享的 [Redis](/go/docs/redis) 服务器上，详见 [Redis 存储](#the-redis-store)。 |
| `failover` | 多个存储中第一个可用的存储里，详见 [failover 存储](#the-failover-store)。 |
| `discard` | 不保存到任何地方。每次读取都会未命中，相当于关闭缓存。 |

新应用使用 `database` 存储，因此所有进程和服务器都共享缓存值、[锁](#atomic-locks)和[限流](/go/docs/rate-limiting)：

```ini
CACHE_STORE=database
```

当你的应用运行在单台服务器上，且不需要缓存在重启后保留时，`memory` 存储就很合适。

Laravel 会在每个缓存键前面加上 `CACHE_PREFIX`，这样共享同一个存储的应用就不会读到彼此的值。该前缀默认根据应用名称生成（如 `laravel_cache_`）。

<a name="the-database-store"></a>
### database 存储

`database` 存储把缓存值保存在 `cache` 表中，把[原子锁](#atomic-locks)保存在 `cache_locks` 表中。应用的 `create_cache_table` 迁移使用 `cache.CreateTables(ctx)` 创建这两张表，因此在使用 `database` 存储之前请先运行迁移：

```shell
laravel migrate
```

如果你需要为现有应用添加缓存表，请在[迁移](/go/docs/migrations)中调用 `cache.CreateTables(ctx)`。它会使用你配置的表名（`DB_CACHE_TABLE` 和 `DB_CACHE_LOCK_TABLE`）创建这两张表。

默认情况下，`database` 存储使用 `DATABASE_URL` 指定的数据库。你可以用 `DB_CACHE_TABLE` 和 `DB_CACHE_LOCK_TABLE` 为这两张表另取名称。要把缓存放在另一个数据库上，请把该数据库添加到 [`cfg.Database.Connections`](/go/docs/database#defining-more-connections)，并在 `DB_CACHE_CONNECTION` 中指定它的名称。

锁与缓存值位于同一个数据库上。如果你想把锁放在另一个数据库上，同样把该数据库添加到 `cfg.Database.Connections`，并在 `DB_CACHE_LOCK_CONNECTION` 中指定它的名称：

```ini
DB_CACHE_LOCK_CONNECTION=locks
```

Laravel 大约每小时删除一次过期的行，因此不需要任何调度任务。要立即删除过期的行，请运行 `cache:prune`，还可以传入一个可选的存储名称，以清理该存储而不是默认存储：

```shell
laravel cache:prune
laravel cache:prune database
```

> [!NOTE]
> 在该存储所在数据库的[数据库事务](/go/docs/database#transactions)中，缓存写入会加入该事务，并在事务失败时回滚。要让缓存写入独立于你的事务，请用 `DB_CACHE_CONNECTION` 把缓存放在另一个数据库上。[锁](#atomic-locks)不会加入你的事务，因此你一旦获取锁，其他请求就能立刻看到它，并且回滚不会释放它。SQLite 同一时间只允许一个写入，因此在 SQLite 上锁会加入事务，因为在事务之外获取的锁会一直等到事务结束。

<a name="the-redis-store"></a>
### Redis 存储

`redis` 存储把缓存值保存在 `cache` [Redis 连接](/go/docs/redis#configuration)上（除非你设置了 `REDIS_CACHE_DB`，否则该连接使用 1 号数据库），并把锁保存在 `default` 连接上。它同样适用于 Valkey，包括 [Laravel Cloud](https://laravel.com/cloud) 上托管的 Valkey。配置好 Redis 连接之后，在 `.env` 文件中选择 `redis` 存储：

```ini
CACHE_STORE=redis
```

如果你想把值或锁发送到其他 Redis 连接，请在 `REDIS_CACHE_CONNECTION` 和 `REDIS_CACHE_LOCK_CONNECTION` 中指定它们的名称。Redis 会自行让键过期，因此无需清理。

> [!WARNING]
> 清空 `redis` 存储会删除 `cache` 连接所用 Redis 数据库中的每一个键，无论其前缀是什么。请像默认配置那样，让 `cache` 连接使用一个专属的 Redis 数据库，并把你自己的 Redis 键放在另一个数据库中。

<a name="the-failover-store"></a>
### failover 存储

如果主缓存存储不可用，每个读写缓存的请求都会随之失败。`failover` 存储会按顺序尝试一组存储，只要某个操作失败，就转到下一个存储。`CACHE_FAILOVER_STORES` 列出这些存储，默认为 `database,memory`：

```ini
CACHE_STORE=failover
CACHE_FAILOVER_STORES=redis,database
```

当某个存储开始出现故障时，Laravel 会记录一条警告日志。故障转移期间不会在存储之间复制值，并且[原子锁](#atomic-locks)永远不会故障转移：锁始终使用列表中的第一个存储，因此在该存储宕机期间，获取锁会干净利落地失败。

<a name="using-several-stores"></a>
### 使用多个存储

大多数应用只需要 `CACHE_STORE` 所选择的存储。有时你还会需要第二个存储，例如把报表保存在数据库中，而其他一切都放在 Redis 中。把存储名称传给 `cache.Use`，它会返回一个 `*cache.Cache`，本页介绍的每个函数在它上面都有对应的方法：

```go
reports := cache.Use("database")

total, err := reports.Remember(
	r,
	"reports:total",
	time.Hour,
	func(ctx context.Context) (int, error) {
		return db.Table("orders").Count(ctx)
	},
)
```

`cache.Use` 接受[存储表格](#configuration)中任意存储的名称、[你自己的存储](#cache-stores-of-your-own)，或某个[包](/go/docs/packages)添加的存储。如果指定了不存在的存储，或在没有数据库的应用中指定了 `database` 存储，那么在调用它的方法时会 panic，并给出说明如何修复的信息。

<a name="using-the-cache"></a>
## 使用缓存

`cache` 包的函数（`Get`、`Remember` 等）都以 `context.Context` 作为第一个参数，并使用该上下文所携带的应用的缓存。在处理器中，传入请求 `r` 即可。[队列任务（job）](/go/docs/queues)、[事件监听器](/go/docs/events)或[控制台命令](/go/docs/console)则传入它们接收到的 `ctx`，因此同一段缓存代码在它们当中都能工作。

如果你想在一个生命周期超出请求的 goroutine 中使用缓存，请用 [`r.Background`](/go/docs/context#background-work) 启动该 goroutine，并使用它传给你的函数的上下文，而不是自己用 `go` 启动 goroutine。

<a name="retrieving-items"></a>
### 获取缓存项

使用 `cache.Get` 获取一个值，其类型为你在方括号中写明的类型。Go 无法根据键推断出类型，因此方括号是必需的。当键不存在或已过期时，`Get` 会报告 `false`。你可以用 `cache.Has` 检查某个键是否有值：

```go
name, ok, err := cache.Get[string](r, "user:42:name")

cached, err := cache.Has(r, "user:42:name")
```

要在一次调用中获取一个值并把它从缓存中移除，请使用 `cache.Pull`。例如，邀请码应当只能使用一次：

```go
code, ok, err := cache.Pull[string](r, "invitation:42:code")
```

要在一次调用中获取多个键，请使用 `cache.Many`。它返回一个 map，把每个有值的键映射到对应的值，因此不存在的键不会出现在 map 中：

```go
names, err := cache.Many[string](r, "user:1:name", "user:2:name")
```

<a name="retrieve-and-store"></a>
### 获取并存储

很多时候，你会想从缓存中读取一个值，并在它不存在时计算出来。`cache.Remember` 在一次调用中同时处理这两件事：如果有缓存值就返回它，否则调用你的函数，并把函数的返回值按给定的时长存储起来。例如，下面的代码把已发布文章的标题缓存一小时：

```go
titles, err := cache.Remember(r, "posts:titles", time.Hour, func(ctx context.Context) ([]string, error) {
	return db.Table("posts").WhereNotNull("published_at").Pluck[string](ctx, "title")
})
```

如果你的函数返回错误，`Remember` 会返回该错误，且不缓存任何内容。

如果多个请求同时未命中缓存，它们每一个都会调用该函数。当这项工作同一时间只应运行一次时，请用[原子锁](#atomic-locks)进行协调。

<a name="stale-while-revalidate"></a>
### Stale while revalidate

使用 `Remember` 时，第一个发现值已过期的请求必须等待你的函数重新计算。对于较慢的查询或 API 调用，`cache.Flexible` 可以避免这种等待：它会立即返回过期的旧值，同时在后台刷新该值。依次传入该值保持新鲜的时长，以及 Laravel 总共可以提供该值的时长：

```go
posts, err := cache.Flexible(
	r,
	"posts:count",
	5*time.Minute,
	10*time.Minute,
	func(ctx context.Context) (int, error) {
		return db.Table("posts").Count(ctx)
	},
)
```

在最初的 5 分钟内，`Flexible` 直接返回缓存值。在 5 到 10 分钟之间，它会立即返回旧值，并在一个新的 goroutine 中调用你的函数来替换它，因此请求无需等待。10 分钟之后，该值过期，下一个请求会像 `Remember` 那样，在 `Flexible` 返回之前调用该函数。

由于后台调用可能在响应发送之后才完成，它接收到的上下文不会因请求结束而被取消。在你的函数内部，请使用这个 `ctx` 而不是请求来完成工作。如果后台调用失败，Laravel 会记录该错误，并继续提供旧值。

<a name="storing-items"></a>
### 存储缓存项

使用 `cache.Put` 按给定的有效期存储一个值。每个缓存值都需要有效期，因此对于很少变化的值，请给它一个较长的有效期：

```go
err := cache.Put(r, "user:42:name", "Taylor", 10*time.Minute)

err = cache.Put(r, "settings", map[string]string{"theme": "dark"}, 24*time.Hour)
```

值以 JSON 形式存储，因此你可以存储任何 `encoding/json` 能够编码的内容，并以任何它能解码成的类型读回来。如果 `Get` 发现某个值无法解码为你要求的类型，它会返回错误，而不是报告 `false`。与之相对，`Remember` 和 `Flexible` 会把这样的值视为不存在并重新计算，因此即使某次部署修改了结构体的字段，它们也能继续正常工作。

使用 `cache.Add` 仅在键尚无值时存储一个值。Laravel 会在一步之内完成检查和写入，如果 `Add` 存储了该值就报告 `true`，如果另一个请求抢先一步则报告 `false`：

```go
started, err := cache.Add(r, "report:monthly:started", true, 10*time.Minute)
if err != nil {
	return web.Fail(err)
}
if started {
	// 由当前请求生成报表...
}
```

使用 `cache.PutMany` 以相同的有效期存储多个键值对，使用 `cache.Touch` 为已有的键设置新的有效期而不重写它的值。`Touch` 会报告该键是否有值可供更新：

```go
err := cache.PutMany(r, map[string]any{
	"user:1:name": "Taylor",
	"user:2:name": "Abigail",
}, 10*time.Minute)

touched, err := cache.Touch(r, "report:monthly", 30*time.Minute)
```

<a name="counters"></a>
### 计数器

使用 `cache.IncrementOrAdd` 递增一个整数计数器并返回它的新值。如果计数器尚不存在，`IncrementOrAdd` 会用给定的数值和有效期创建它。例如，下面的代码统计某个客户端在一分钟窗口内的请求数：

```go
hits, err := cache.IncrementOrAdd(r, "hits:"+r.IP(), 1, time.Minute)
```

`cache.Increment` 会调整已有的计数器而不改变其有效期，如果键不存在则报告 `false`。要递减计数器，请传入负数：

```go
visits, ok, err := cache.Increment(r, "visits", 1)

remaining, ok, err := cache.Increment(r, "credits", -1)
```

<a name="removing-items"></a>
### 移除缓存项

使用 `cache.Forget` 移除单个键，或使用 `cache.Flush` 清空存储中的所有值：

```go
err := cache.Forget(r, "user:42:name")

err = cache.Flush(r)
```

你也可以使用 `cache:clear` 命令清空默认存储，或按名称清空某个存储：

```shell
laravel cache:clear
laravel cache:clear database
```

每个运行中的进程都有自己的 `memory` 存储，因此 `cache:clear` 无法清空正在运行的 Web 服务器的 `memory` 存储。要清空 `memory` 存储，请重启服务器。

> [!WARNING]
> 清空操作会忽略 `CACHE_PREFIX`。清空 `database` 存储会清空整张缓存表，包括共享该表的其他应用写入的值。

<a name="memoizing-reads"></a>
### 记忆化读取

当单个请求多次读取同一个缓存键时（例如某个设置值，中间件、布局和处理器各自都需要它），`cache.Memo` 可以避免多余的存储往返。它返回带有 memo 的默认存储，memo 会把读取到的每个值保存在内存中，直到当前请求结束：

```go
settings := cache.Memo()

theme, ok, err := settings.Get[string](r, "settings:theme") // 读取存储...
theme, ok, err = settings.Get[string](r, "settings:theme")  // 从内存中返回...
```

同一个请求中的每个 `cache.Memo()` 都共享同一个 memo，因此中间件和处理器合起来只会读取一次存储。要对另一个存储进行记忆化，请在它上面调用 `Memo`：`cache.Use("database").Memo()`。写入或移除某个键会清除它的记忆化值，因此请求始终能看到自己的写入。

<a name="atomic-locks"></a>
## 原子锁

原子锁让你能够协调工作，使同一时间只有一个进程运行临界区，比如生成一份多个用户同时请求的高开销报表。`database` 和 `redis` 存储上的锁由所有进程和服务器共享。`memory` 存储上的锁只在单个进程内进行协调，而 `discard` 存储不会强制执行锁。

<a name="managing-locks"></a>
### 管理锁

调用 `cache.Lock` 并传入锁的名称以及持有该锁的最长时间。`Run` 会尝试获取锁，成功后运行你的函数，并在函数返回或 panic 时自动释放锁。在这个示例中，报表生成期间到达的请求会得到一条消息，而不是再生成一次报表：

```go
package reports

import (
	"context"
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/web"
)

func Generate(r *web.Request) *web.Response {
	lock := cache.Lock("reports", 10*time.Second)

	acquired, err := lock.Run(r, func(ctx context.Context) error {
		// 生成报表...
		return nil
	})
	if err != nil {
		return web.Fail(err)
	}
	if !acquired {
		return web.Text("The report is already being generated.")
	}

	return web.Text("Report generated.")
}
```

如果锁不可用，你可以用 `BlockRun` 等待它，传入等待时长和要运行的函数。如果在时间耗尽之前无法获取锁，`BlockRun` 会返回一个 `*cache.LockTimeoutError`，当你把它传给 `web.Fail` 时，Laravel 会将其渲染为 `423 Locked` 响应：

```go
lock := cache.Lock("reports", 10*time.Second)
err := lock.BlockRun(r, 5*time.Second, func(ctx context.Context) error {
	// 最多等待 5 秒后获取到锁...
	return nil
})
if err != nil {
	return web.Fail(err)
}
```

要自行管理锁的获取与释放，比如在[刷新锁](#refreshing-locks)或在另一个进程中释放锁时，请调用 `Acquire` 或 `Block`，并搭配 `defer lock.Release(r)`。

要自行处理超时（例如请用户稍后重试），请用 `errors.AsType` 检查错误：

```go
if _, ok := errors.AsType[*cache.LockTimeoutError](err); ok {
	// 无法获取锁...
}
```

用锁保护[数据库事务](/go/docs/database#transactions)时，请在开始事务之前获取锁，这样锁只会在事务提交之后才被释放。

> [!WARNING]
> 使用 `Acquire` 或 `Block` 手动获取锁时，请用 `Release` 释放你获取的每一个锁（或者优先使用会自动释放的 `Run` 和 `BlockRun`）。未释放的锁会一直被持有，直到其时间耗尽，因此请选择一个比锁所保护的工作更长的时间，或随着工作的推进[刷新](#refreshing-locks)该锁。

<a name="managing-locks-across-processes"></a>
### 跨进程管理锁

有时你需要在一个进程中获取锁，并在另一个进程中释放它，比如在处理器中获取锁，并在[队列任务](/go/docs/queues)完成时释放它。`Owner` 返回用于标识锁持有者的令牌，因此请把该令牌传给任务：

```go
package podcasts

import (
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/queue"
	"go.laravel.com/web"

	"app/jobs"
)

func Process(r *web.Request) *web.Response {
	podcastID, err := r.PathInt("podcast")
	if err != nil {
		return web.Fail(err)
	}

	lock := cache.Lock("processing", 2*time.Minute)

	acquired, err := lock.Acquire(r)
	if err != nil {
		return web.Fail(err)
	}
	if acquired {
		job := jobs.ProcessPodcast{PodcastID: podcastID, Owner: lock.Owner()}

		if _, err := queue.Dispatch(r, job); err != nil {
			return web.Fail(err)
		}
	}

	return web.Back()
}
```

在任务内部，用 `cache.RestoreLock` 和持有者令牌恢复该锁，然后释放它：

```go
// jobs/process_podcast.go
package jobs

import (
	"context"

	"go.laravel.com/cache"
)

type ProcessPodcast struct {
	PodcastID int64
	Owner     string
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
	// 处理播客...

	_, err := cache.RestoreLock("processing", j.Owner).Release(ctx)

	return err
}
```

要无视当前持有者直接释放锁，请调用 `ForceReleaseLock`：

```go
err := cache.ForceReleaseLock(r, "processing")
```

<a name="refreshing-locks"></a>
### 刷新锁

对于长时间运行的工作，请获取一个短时间的锁，并随着工作的推进延长它，而不是一开始就猜测一个很长的时间。`Refresh` 会从当前时刻起按锁的原始有效期延长它，如果锁被另一个持有者持有则报告 `false`：

```go
lock := cache.Lock("yearly-reports", time.Minute)

acquired, err := lock.Acquire(r)
if err != nil {
	return web.Fail(err)
}
if !acquired {
	return web.Text("The reports are already being generated.")
}
defer lock.Release(r)

for month := 1; month <= 12; month++ {
	refreshed, err := lock.Refresh(r)
	if err != nil {
		return web.Fail(err)
	}
	if !refreshed {
		return web.Text("Another process took over the reports.")
	}

	// 生成该月的报表...
}
```

如果锁已过期，且在此期间没有其他人获取它，`Refresh` 会重新获取它并报告 `true`。在锁空闲期间，另一个进程可能已经完成了部分工作，因此请在每一步之前而不是之后刷新锁。

由于恢复出来的锁不知道自己的原始有效期，请改用 `RefreshFor` 来延长它（`RefreshFor(ctx, 2*time.Minute)`）。

<a name="logging"></a>
## 日志

缓存每读取、写入或移除一个键，都会写入一行 `debug` 级别的[日志](/go/docs/logging)。每一行都包含存储的名称以及不带 `CACHE_PREFIX` 的键，并且不包含缓存值。请求期间写入的日志行会带有该请求的 ID，因此你可以找出某个请求读取过的所有键。把日志级别设置为 `debug` 即可显示这些日志行：

```ini
LOG_LEVEL=debug
```

| 消息 | 写入时机 |
| --- | --- |
| `cache hit` | 读取时找到了值。 |
| `cache missed` | 读取时没有找到值。 |
| `cache written` | 存储了某个值，或计数器发生了变化。 |
| `cache forgotten` | 某个键被移除。 |
| `cache flushed` | 某个存储被清空。 |

<a name="cache-stores-of-your-own"></a>
## 自定义缓存存储

要把缓存值存储到没有内置存储的后端（如 Memcached），请实现 `cache.Store` 接口。你的存储只需要按键保存字节即可；JSON 编码、键前缀、有效期和日志都由 Laravel 替你处理：

```go
type Store interface {
	Get(ctx context.Context, key string) ([]byte, error)
	Put(ctx context.Context, key string, value []byte, ttl time.Duration) error
	CompareAndSwap(ctx context.Context, key string, old, value []byte, ttl time.Duration) (bool, error)
	Increment(ctx context.Context, key string, by int64) (int64, bool, error)
	Forget(ctx context.Context, key string) error
	Flush(ctx context.Context) error
	AcquireLock(ctx context.Context, name, owner string, ttl time.Duration) (bool, error)
	ReleaseLock(ctx context.Context, name, owner string) (bool, error)
	LockOwner(ctx context.Context, name string) (string, error)
}
```

每个方法的文档注释都说明了该方法必须做什么。`CompareAndSwap` 必须在一步之内完成检查和写入，因为 `Add` 和[限流](/go/docs/rate-limiting)都依赖于它。如果你的后端能够在一次往返中读写多个键，你还可以实现 `cache.ManyStore` 的 `GetMany` 和 `PutMany` 方法，`cache.Many` 和 `cache.PutMany` 就会使用它们。如果你的后端会保留过期的值直到有人删除它们，请实现 `cache.PruningStore` 的 `Prune` 方法，`cache:prune` 就会调用它。

在 `bootstrap/app.go` 的 `Register` 选项中按名称注册你的存储。在这个示例中，`stores` 是你自己的一个包，其中包含 Memcached 存储：

```go
return laravel.Options{
	// ...

	Register: func(app *laravel.Registrar) error {
		app.CacheStore("memcached", stores.NewMemcachedStore(
			app.Env().String("MEMCACHED_ADDR", "127.0.0.1:11211"),
		))

		return nil
	},
}
```

[包](/go/docs/packages#what-a-package-can-add)也以同样的方式，在其 `Register` 方法内用 `app.CacheStore` 注册存储。接下来，在 `.env` 文件中选择该存储：

```ini
CACHE_STORE=memcached
```

该名称可以用在其他任何使用存储名称的地方，包括 `cache.Use("memcached")` 和 `CACHE_FAILOVER_STORES=memcached,memory`。与内置存储同名（如 `redis`）的存储会替换该内置存储。

<a name="testing"></a>
## 测试

测试使用 `memory` 存储，详见[配置你的测试](/go/docs/testing#configuring-your-tests)。每个测试都使用自己的应用运行，并从空缓存开始。`client.Context()` 携带着测试的应用，因此在测试中你可以把它传给 `cache` 包中的任何函数：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/cache"

	"app/tests"
)

func TestReportsAreCached(t *testing.T) {
	client := tests.New(t)

	client.Get("/reports/monthly").AssertOK()

	cached, err := cache.Has(client.Context(), "report:monthly")
	if err != nil || !cached {
		t.Errorf("the monthly report isn't cached (%v)", err)
	}
}
```

缓存值按应用的时钟过期，因此你可以使用[时间旅行](/go/docs/testing#time-travel)（`client.Travel(2 * time.Hour)`）来测试值过期之后会发生什么，而不必等待。
