# Redis

- [简介](#introduction)
- [配置](#configuration)
    - [集群](#clusters)
- [执行命令](#running-commands)
    - [选择连接](#choosing-a-connection)
    - [其他命令与返回类型](#other-commands-and-return-types)
- [管道与事务](#pipelines-and-transactions)
    - [Lua 脚本](#lua-scripts)
- [发布 / 订阅](#pubsub)
- [阻塞命令](#blocking-commands)
- [连接丢失](#lost-connections)
- [在运行时添加连接](#adding-connections-at-runtime)

<a name="introduction"></a>
## 简介

[Redis](https://redis.io) 是一个开源的内存键值存储，支持字符串、哈希、列表、集合和有序集合，非常适合在多台应用服务器之间共享计数器、排行榜和分布式锁。Laravel 提供具名的 Redis 连接，其配置方式与[数据库连接](/go/docs/database)类似，并为每个连接提供一个 [go-redis](https://redis.uptrace.dev) 客户端。

这个客户端可以执行所有的 Redis 命令、管道、脚本和订阅。[缓存](/go/docs/cache#the-redis-store)、[Session](/go/docs/session#redis-sessions) 和[队列](/go/docs/queues#redis)也可以通过同样的连接把数据存储在 Redis 中。

<a name="configuration"></a>
## 配置

应用的 Redis 设置位于 `cfg.Redis.Connections` 中，它同样适用于 Valkey，包括 [Laravel Cloud](https://laravel.com/cloud) 上托管的 Laravel Valkey。新应用有两个连接：大多数代码使用的 `default`，以及缓存存储使用的 `cache`。两者读取相同的环境变量，默认值已按本地 Redis 服务器预先配置好：

| 连接 | URL | 默认数据库 |
| --- | --- | --- |
| `default` | `REDIS_URL`，或 `redis://127.0.0.1:6379` | `REDIS_DB`，或 0 |
| `cache` | `REDIS_URL`，或 `redis://127.0.0.1:6379` | `REDIS_CACHE_DB`，或 1 |

缓存使用它自己的数据库，因此清空缓存不会抹掉应用的数据。而 URL 中的数据库，比如 `redis://redis.internal:6379/2` 中的 `2`，则会同时作用于这两个连接，因此除非你希望它们共用一个数据库，否则不要在 URL 中指定。

URL 中还包含协议、主机和凭据。`redis://` 通过 TCP 连接，`rediss://` 通过 TLS 连接，`unix:///run/redis.sock` 通过 Unix 套接字连接：

```ini
REDIS_URL=rediss://app:secret@redis.internal:6380
```

请对在 URL 中具有特殊含义的字符（如 `@`、`:`、`/` 和 `#`）进行百分号编码，因此密码 `p@ss` 要写成 `p%40ss`。

当你在 `default` 和 `cache` 之外还需要额外的 Redis 连接时，请在 `bootstrap/app.go` 中选项的 [`Configure` 函数](/go/docs/configuration#changing-laravels-configuration)里把它添加到 `cfg.Redis.Connections`。下面的代码添加了一个使用数据库 2 的 `reports` 连接：

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Redis.Connections["reports"] = config.RedisConnection{
		URL: env.String("REDIS_REPORTS_URL", "redis://reports.internal:6379"),
		DB:  2,
	}
}
```

默认情况下，连接使用 5 秒的连接超时和 5 秒的响应超时。你可以在 URL 的查询部分覆盖其中任意一项，例如 `?read_timeout=10s`；查询部分也接受客户端的其他选项，例如 `pool_size=20`。

> [!WARNING]
> 队列的键（如 `queues:{default}`）以及你自己存储的键都没有应用前缀。如果你的生产环境和预发布环境共用一台 Redis 服务器，请通过 `REDIS_DB` 和 `REDIS_CACHE_DB` 为每个环境分配各自的数据库。否则，一个环境的队列 worker 会执行另一个环境的任务（job）。

<a name="clusters"></a>
### 集群

如果你的应用使用 [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)，请在连接的 `Cluster` 字段中列出一个或多个种子节点，以取代它的 `URL`，客户端会自动发现拓扑中的其余部分：

```go
cfg.Redis.Connections["sessions"] = config.RedisConnection{
	Cluster: []string{"redis://10.0.0.1:6379", "redis://10.0.0.2:6379"},
}
```

第一个节点的凭据和查询参数会应用到每个节点。Redis Cluster 只支持数据库 0，因此设置了 `DB` 的集群连接会失败。多键命令和事务要求涉及的所有键位于同一个哈希槽中，因此请用哈希标签把相关的键归为一组，例如 `{user:42}:name` 和 `{user:42}:email`。

<a name="running-commands"></a>
## 执行命令

用一个上下文调用 `redis.From`，即可获得默认连接的客户端，它为每个 Redis 命令都提供了一个方法。在处理器中，请把请求作为上下文传入。每个方法同样接收上下文，并返回一个命令，该命令的 `Result` 方法会等待回复。例如，下面这个处理器递增一篇文章的浏览计数器，并返回更新后的计数：

```go
package posts

import (
	"fmt"

	"go.laravel.com/redis"
	"go.laravel.com/web"
)

func View(r *web.Request) *web.Response {
	id, err := r.PathInt("post")
	if err != nil {
		return web.Fail(err)
	}

	views, err := redis.From(r).Incr(r, fmt.Sprintf("post:%d:views", id)).Result()
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(views)
}
```

在请求之外，比如在[控制台命令](/go/docs/console)或[任务（job）](/go/docs/queues)中，请改为传入你的 `Run` 或 `Handle` 方法收到的 `ctx`。

每个命令的回复都有对应的 Go 类型，例如 `Get` 是 `string`，`LRange` 是 `[]string`，`Incr` 是 `int64`，`HGetAll` 是 `map[string]string`。查询不存在的列表或哈希会返回空集合，但对不存在的键执行 `Get` 会返回错误 `redis.Nil`，因此当键可能不存在时，请检查这个错误：

```go
name, err := redis.From(r).Get(r, "user:42:name").Result()
if errors.Is(err, redis.Nil) {
	name = "Guest"
} else if err != nil {
	return web.Fail(err)
}
```

要让键自动过期，请给 `Set` 传入一个有效期，如 `Set(r, "report:42", data, 10*time.Minute)`，或者调用 `Expire`。给 `Set` 传入 `0` 则会一直保留该键，直到你删除它。

由于 Redis 的值是以字符串形式存储的，存储结构化的值时需要你自己进行编码。例如，下面这些处理器以 JSON 形式存储和读取用户的偏好设置：

```go
package preferences

import (
	"encoding/json/v2"
	"errors"
	"fmt"

	"go.laravel.com/redis"
	"go.laravel.com/web"
)

type Preferences struct {
	Theme string `json:"theme"`
}

func Update(r *web.Request) *web.Response {
	id, err := r.PathInt("user")
	if err != nil {
		return web.Fail(err)
	}

	preferences, err := r.Bind[Preferences]()
	if err != nil {
		return web.Fail(err)
	}

	data, err := json.Marshal(preferences)
	if err != nil {
		return web.Fail(err)
	}

	key := fmt.Sprintf("user:%d:preferences", id)
	if err := redis.From(r).Set(r, key, data, 0).Err(); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("user")
	if err != nil {
		return web.Fail(err)
	}

	data, err := redis.From(r).Get(r, fmt.Sprintf("user:%d:preferences", id)).Bytes()
	if errors.Is(err, redis.Nil) {
		return web.JSON(Preferences{Theme: "light"})
	} else if err != nil {
		return web.Fail(err)
	}

	var preferences Preferences
	if err := json.Unmarshal(data, &preferences); err != nil {
		return web.Fail(err)
	}

	return web.JSON(preferences)
}
```

如果你不想自己对值进行编码，可以把它们保存在[缓存](/go/docs/cache)中，缓存会替你编码。

<a name="choosing-a-connection"></a>
### 选择连接

调用 `redis.From` 可以访问默认连接，用名称调用 `redis.Connection` 则可以访问其他已配置的连接：

```go
reports := redis.Connection(r, "reports")

if err := reports.HSet(r, "report:42", "status", "done").Err(); err != nil {
	return web.Fail(err)
}
if err := reports.Expire(r, "report:42", time.Hour).Err(); err != nil {
	return web.Fail(err)
}
```

每次用相同的名称调用都会返回同一个客户端，它维护着一个由所有请求共享的连接池，因此请在需要的地方随时获取客户端，而不要把它们保存在结构体上，也不要关闭它们。对于 `cfg.Redis.Connections` 中不存在的名称，`redis.Connection` 会 panic。Laravel 会等到你执行第一条命令时才连接 Redis，因此在命令真正执行之前，你不会看到连接错误。

<a name="other-commands-and-return-types"></a>
### 其他命令与返回类型

要把回复解码为其他类型，比如原始字节或数字，请调用 `Bytes`、`Int` 或 `Bool` 等方法来代替 `Result`：

```go
avatar, err := redis.From(r).Get(r, "avatar:42").Bytes()
```

对于客户端上没有对应方法的命令，请把命令及其参数传给 `Do`，然后用 `Text`、`Int64`、`Slice` 或它的其他方法读取回复：

```go
info, err := redis.From(r).Do(r, "CLIENT", "INFO").Text()
```

<a name="pipelines-and-transactions"></a>
## 管道与事务

当你需要一次向 Redis 发送许多命令时，请使用 `Pipelined` 把它们合并到一次网络往返中，而不是逐条等待每个命令。Redis 会按顺序执行管道中的命令，不过其他客户端的命令可能会穿插在它们之间。

管道的函数接收一个 `redis.Pipeliner`，Laravel 的 `redis` 包重新导出了这个类型，因此你无需额外导入。例如，下面这个控制台命令的 `Run` 方法重置一千篇文章的浏览计数器：

```go
func (*ResetViews) Run(ctx context.Context, c *console.Console) error {
	_, err := redis.From(ctx).Pipelined(ctx, func(pipe redis.Pipeliner) error {
		for id := 1; id <= 1000; id++ {
			pipe.Set(ctx, fmt.Sprintf("post:%d:views", id), 0, 0)
		}

		return nil
	})

	return err
}
```

当你的命令必须原子地执行、不允许其他客户端的命令穿插其间时，请改用 `TxPipelined`。它把所有命令放在一个 `MULTI` / `EXEC` 块中发送，`TxPipelined` 返回之后，每个命令都持有各自的回复：

```go
var userVisits, totalVisits *redis.IntCmd

_, err := redis.From(r).TxPipelined(r, func(tx redis.Pipeliner) error {
	userVisits = tx.Incr(r, "user_visits")
	totalVisits = tx.Incr(r, "total_visits")

	return nil
})
if err != nil {
	return web.Fail(err)
}

return web.JSON(map[string]int64{"user": userVisits.Val(), "total": totalVisits.Val()})
```

由于 Redis 是在收到整个块之后才一并执行事务中的所有命令，同一事务中的命令无法查看前面命令的结果。当你需要基于中间值的条件逻辑时，请使用 Lua 脚本。

<a name="lua-scripts"></a>
### Lua 脚本

Lua 脚本在 Redis 服务器上原子地执行，同时允许你读取值并根据结果进行分支。用 `redis.NewScript` 定义一次脚本，然后调用它的 `Run` 方法，并传入客户端、键名（在 Lua 中以 `KEYS` 暴露）以及其他参数（以 `ARGV` 暴露）。例如，下面这个脚本递增一个计数器，并在第一个计数器超过 5 之后同时递增第二个计数器：

```go
var countVisit = redis.NewScript(`
local counter = redis.call("incr", KEYS[1])

if counter > 5 then
	redis.call("incr", KEYS[2])
end

return counter
`)

counter, err := countVisit.Run(r, redis.From(r), []string{"first-counter", "second-counter"}).Int64()
```

要进一步了解如何编写 Redis 脚本，请参阅 [Redis Lua 脚本文档](https://redis.io/docs/latest/develop/programmability/eval-intro/)。

<a name="pubsub"></a>
## 发布 / 订阅

Redis 的发布 / 订阅让一个进程可以向任意数量正在监听的进程广播消息。例如，处理器可以在订单发货时发布一个事件，这样每个订阅了 `orders` 频道的进程都会收到它。`Publish` 发送的是字符串或字节，因此请先把结构体编码为 JSON：

```go
type OrderShipped struct {
	ID int64 `json:"id"`
}

message, err := json.Marshal(OrderShipped{ID: 42})
if err != nil {
	return web.Fail(err)
}

if err := redis.From(r).Publish(r, "orders", message).Err(); err != nil {
	return web.Fail(err)
}
```

调用 `Subscribe` 会打开一个专用连接，并通过一个 Go channel 传递收到的消息。由于订阅者会一直监听到被停止为止，请在[控制台命令](/go/docs/console)中运行它，当你按下 Ctrl+C 时，命令的上下文就会结束：

```go
func (*WatchOrders) Run(ctx context.Context, c *console.Console) error {
	subscription := redis.From(ctx).Subscribe(ctx, "orders")
	defer subscription.Close()

	messages := subscription.Channel()
	for {
		select {
		case <-ctx.Done():
			return nil
		case message := <-messages:
			var order OrderShipped
			if err := json.Unmarshal([]byte(message.Payload), &order); err != nil {
				return err
			}

			// 处理已发货的订单...
		}
	}
}
```

每条消息都有以下字段：

| 字段 | 内容 |
| --- | --- |
| `Channel` | 消息发布到的频道 |
| `Pattern` | 对于模式订阅，是消息所匹配的模式；否则为空字符串 |
| `Payload` | 发布时的消息内容，以字符串表示 |

你可以传入多个名称来同时订阅多个频道，如 `Subscribe(ctx, "orders", "refunds")`；也可以调用 `PSubscribe(ctx, "users.*")` 来订阅所有匹配某个 glob 模式的频道。关闭订阅会取消订阅并关闭它的连接。

如果订阅丢失了连接，客户端会替你重新连接。由于 Redis 不会在订阅者断开期间缓冲消息，重连期间发布的消息会丢失。如果需要保证送达，请改用[队列](/go/docs/queues)。

<a name="blocking-commands"></a>
## 阻塞命令

`BLPOP` 这样的阻塞命令会一直等待，直到有值到达。命令在等待期间会占用客户端连接池中的一个连接，其他请求则继续在池中的其他连接上执行命令，因此你无需自己另开连接。

例如，下面这个 worker 最多等待 5 秒，从 `uploads` 列表中取出一个条目，返回列表名称和该条目，超时则返回 `redis.Nil`：

```go
upload, err := redis.From(ctx).BLPop(ctx, 5*time.Second, "uploads").Result()
```

阻塞命令会按你要求的时长等待，即使超过了客户端的响应超时也是如此，并在它的上下文结束时停止等待。

<a name="lost-connections"></a>
## 连接丢失

当 Redis 重启或发生故障转移时，客户端会自动为后续的命令打开新的连接。连接失败的命令最多会重试三次，写入命令也不例外，因此在连接断开之前已经到达 Redis 的写入可能会执行两次。在重复计数会造成影响的地方，请优先使用可以安全重复执行的写入，比如用 `SET` 而不是 `INCR`。

<a name="adding-connections-at-runtime"></a>
## 在运行时添加连接

当某个 Redis 连接的 URL 要到应用运行时才能确定时，比如从数据库中加载的某个团队自己的服务器，你可以用 `redis.Manager` 上的 `Add` 来添加或替换连接。你可以在处理器、控制台命令或任务（job）中调用它：

```go
redis.Manager(ctx).Add("team:"+team.Slug, config.RedisConnection{URL: team.RedisURL})

keys, err := redis.Connection(ctx, "team:"+team.Slug).DBSize(ctx).Result()
```

之后对 `redis.Connection` 的调用会使用新的设置。你之前获取的客户端会继续与旧服务器通信，直到应用关闭为止，缓存和 Session 存储也是如此。用连接已有的设置再次添加它，会保留现有的客户端，因此你可以在每个需要它的请求中添加团队的连接，而不会每次都打开一个新的连接池。请为每台服务器使用各自的连接名称，因为用同一个名称指向不同的服务器，会在设置每次变化时打开一个新的连接池。

由于添加的连接在被移除之前会一直留在内存中，请务必在停用动态连接时调用 `Remove`，比如在删除某个团队之后。`Remove` 会关闭该连接的客户端，仍在其上执行的命令都会失败：

```go
if err := redis.Manager(ctx).Remove("team:" + team.Slug); err != nil {
	return err
}
```
