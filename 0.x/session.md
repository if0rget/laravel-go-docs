# Session

- [简介](#introduction)
    - [配置](#configuration)
    - [数据库 Session 表](#the-database-session-table)
    - [Redis Session](#redis-sessions)
- [与 Session 交互](#interacting-with-the-session)
    - [读取数据](#retrieving-data)
    - [存储数据](#storing-data)
    - [闪存数据](#flash-data)
    - [删除数据](#deleting-data)
    - [重新生成 Session ID](#regenerating-the-session-id)
- [自定义 Session 存储](#session-stores-of-your-own)
- [测试](#testing)

<a name="introduction"></a>
## 简介

由于 HTTP 是无状态的，Session 提供了一种在多次请求之间保存用户信息的方式。例如，Session 可以记录谁已登录、保存用户选择的配色主题，或者在重定向之间传递一条状态消息。

Laravel 的 `StartSession` 中间件会在处理器运行之前加载 Session，并在之后保存它。由于 `web` [中间件组](/go/docs/middleware#middleware-groups)包含 `StartSession`，`routes/web.go` 中的每个路由都自动可以访问 Session。`api` 组中的路由是无状态的，不会启动 Session。

<a name="configuration"></a>
### 配置

`SESSION_DRIVER` 环境变量配置 Laravel 把 Session 数据存储在哪里。新应用使用 `database` 驱动，它对大多数应用来说都是正确的选择，因为每台服务器共享同一份 Session，而且 Session 在部署之后依然存在。

Laravel 内置了几种 Session 驱动：

- `database` 把 Session 存储在数据库的一张[表](#the-database-session-table)中。
- `redis` 把 Session 存储在 [Redis / Valkey](#redis-sessions) 中。
- `file` 把 Session 存储在磁盘上的 `storage/framework/sessions` 目录中。
- `cookie` 把 Session 存储在加密的 Cookie 中，不需要服务端存储。未设置 `SESSION_DRIVER` 时默认使用它。
- `memory` 把 Session 存储在内存中，并在服务器重启时清空，非常适合用于测试。

Session 在闲置 `SESSION_LIFETIME` 分钟后过期（默认 120 分钟）。`cookie` 驱动始终会加密 Session 数据。要让其他驱动存储的 Session 数据也被加密，设置 `SESSION_ENCRYPT=true`：

```ini
SESSION_DRIVER=database
SESSION_LIFETIME=120
SESSION_ENCRYPT=false
```

你可以用下面这些环境变量自定义 Session Cookie 本身，不过默认值对大多数应用来说已经很合适：

| 变量 | 设置内容 | 默认值 |
| --- | --- | --- |
| `SESSION_COOKIE` | Cookie 的名称 | 应用的名称，形如 `laravel_session` |
| `SESSION_DOMAIN` | Cookie 的 `Domain` | 无 |
| `SESSION_SECURE_COOKIE` | Cookie 是否只通过 HTTPS 发送 | 请求通过 HTTPS 到达时为是 |
| `SESSION_SAME_SITE` | Cookie 的 `SameSite` | `lax` |
| `SESSION_EXPIRE_ON_CLOSE` | Session 是否在浏览器关闭时结束 | `false` |

只要你的 Session 保持较小，`cookie` 驱动就能很好地工作。浏览器会忽略超过 4 KB 的 Cookie，而这个限制还包含表单提交失败后闪存的旧输入和验证错误，所以一个很长的文本字段就可能让 Cookie 溢出。在调试模式和测试中，超出 Cookie 大小限制的 Session 会使请求失败。如果你遇到了这个限制，请减少存入 Session 的内容，或者切换到 `database` 或 `redis` 驱动。

<a name="the-database-session-table"></a>
### 数据库 Session 表

`database` 驱动把 Session 存储在 `sessions` 表中。新应用的初始迁移中已经包含这张表，与 `users` 表放在一起。如果你的应用还没有这张表，请生成一个[迁移](/go/docs/migrations)，`make:migration` 还会把它加入 `database/migrations/migrations.go` 中的 `All` 列表：

```shell
laravel make:migration create_sessions_table
```

然后在迁移中调用 `session.CreateTable(ctx)`，创建带有 `database` 驱动所需列的 `sessions` 表：

```go
// database/migrations/2026_01_01_000000_create_sessions_table.go
package migrations

import (
	"context"

	"go.laravel.com/session"
)

func createSessionsTable(ctx context.Context) error {
	return session.CreateTable(ctx)
}
```

如果你的用户使用 UUID 作为主键，请改用 `schema.Create` 创建这张表，并用 `table.UUID("user_id")` 定义 `user_id`。每一行都记录了该 Session 最近一次请求中已登录用户的 ID、IP 地址和 user agent，这让你可以向用户展示活跃设备的列表。

默认情况下，`database` 驱动使用你的默认[数据库连接](/go/docs/database#configuration)和名为 `sessions` 的表。要使用[其他连接](/go/docs/database#using-more-than-one-database)或表名，设置 `SESSION_CONNECTION` 或 `SESSION_TABLE`。

你不需要安排清理任务，因为 Laravel 会借助 [Lottery](/go/docs/lottery) 在每 100 次请求中的 2 次上自动删除过期的行。要自定义这个清理概率，在 `bootstrap/app.go` 中选项的 [`Configure` 函数](/go/docs/configuration#changing-laravels-configuration)里设置 `cfg.Session.Lottery`：

```go
import (
	"go.laravel.com/config"
	"go.laravel.com/lottery"
)

func configure(cfg *config.Config, env *config.Env) {
	cfg.Session.Lottery = lottery.Odds(1, 50)
}
```

<a name="redis-sessions"></a>
### Redis Session

要把 Session 存储在 Redis 中，在 `.env` 文件中选择 `redis` 驱动：

```ini
SESSION_DRIVER=redis
```

该驱动使用你的 `default` [Redis 连接](/go/docs/redis#configuration)（它读取 `REDIS_URL`），或者 `SESSION_CONNECTION` 指定的连接。Redis 会自动让闲置的 Session 过期，而且 Session 默认使用与[缓存](/go/docs/cache#the-redis-store)不同的 Redis 数据库，所以清空缓存不会让用户退出登录。

<a name="interacting-with-the-session"></a>
## 与 Session 交互

要在处理器中读写 Session 数据，在请求上调用 `r.Session()`：

```go
package settings

import (
	"fmt"

	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	theme, ok := r.Session().Value[string]("theme")
	if !ok {
		theme = "light"
	}

	return web.Text(fmt.Sprintf("You're using the %s theme", theme))
}
```

路由中间件也可以调用 `r.Session()`。在没有运行 `StartSession` 的路由（比如 `api` 路由）上调用 `r.Session()` 会 panic，请求会以服务器错误失败。如果你的中间件运行在可能没有 Session 的路由上，请先检查 `r.HasSession()`。

> [!NOTE]
> Laravel 在处理器返回之后、发送响应之前保存 Session。如果你返回的是[流式响应](/go/docs/responses#streamed-responses)，请在返回 `web.Stream` 之前在处理器中完成对 Session 的所有修改，因为 Laravel 是在 Session 保存之后才调用流的函数的。

<a name="retrieving-data"></a>
### 读取数据

`Value` 方法从 Session 中取出一项，并把它转换为你在方括号中指定的类型。如果键不存在，或者存储的值无法转换为所请求的类型，它的第二个返回值为 `false`。你可以用“点”语法读取嵌套的值：

```go
theme, ok := r.Session().Value[string]("settings.theme")

locale, ok := r.Session().Value[string]("settings.locale")
if !ok {
	locale = "en"
}
```

Session 以 JSON 存储数据，所以当你需要特定类型时，应该使用 `Value` 方法。`Get` 方法返回 JSON 解码后的原样结果，不存在时返回 `nil`，因此你以 `int` 存入的数字从 `Get` 取回时是 `float64`，结构体取回时是 `map[string]any`：

```go
status := r.Session().Get("status")
```

要检查某一项是否存在且不为 `nil`，使用 `Has`。要检查某个键是否存在（即使它的值是 `nil`），使用 `Exists`：

```go
if r.Session().Has("settings") {
	// ...
}

if r.Session().Exists("settings") {
	// ...
}
```

要一步完成取出带类型的项并将其从 Session 中移除，使用 `Pull`。与 `Value` 一样，它把存储的值转换为你在方括号中指定的类型，并在键不存在或类型不符时返回 `false`。要以 map 的形式取得 Session 中所有项的副本，使用 `All`：

```go
coupon, ok := r.Session().Pull[string]("coupon")

data := r.Session().All()
```

<a name="storing-data"></a>
### 存储数据

要在 Session 中存储一项，调用 `Put` 并传入键和任何 JSON 可以编码的值，比如字符串、数字、切片、map 或带有导出字段的结构体：

```go
r.Session().Put("theme", "dark")
```

你也可以用“点”语法存储嵌套的值。Laravel 会自动创建嵌套的 JSON 对象，所以之后你可以用 `Value` 把它读回到结构体中：

```go
type Settings struct {
	Theme  string `json:"theme"`
	Locale string `json:"locale"`
}

r.Session().Put("settings.theme", "dark")
r.Session().Put("settings.locale", "fr")

settings, ok := r.Session().Value[Settings]("settings")
```

<a name="flash-data"></a>
### 闪存数据

有时你只想把某一项在 Session 中保存到下一次请求，比如表单提交后的确认横幅。`Flash` 方法会为当前请求和下一次请求存储一个值，之后 Laravel 会删除它：

```go
package posts

import "go.laravel.com/web"

func Store(r *web.Request) *web.Response {
	// 创建文章...

	r.Session().Flash("status", "Post published!")

	return web.Redirect("/posts")
}
```

在下一次请求中，用 `r.Session().Value[string]("status")` 读取闪存的值。你也可以用 [`With`](/go/docs/responses#redirecting-with-flashed-session-data) 直接在重定向上闪存数据：

```go
return web.Redirect("/posts").With("status", "Post published!")
```

如果你需要把闪存数据多保留一次请求，调用 `Reflash` 保留所有闪存项，或调用 `Keep` 只保留指定的键：

```go
r.Session().Reflash()
r.Session().Keep("status", "error")
```

要让某一项只在当前请求中闪存，使用 `Now`：

```go
r.Session().Now("status", "Post published!")
```

<a name="deleting-data"></a>
### 删除数据

要从 Session 中移除某些项，把它们的键传给 `Forget`。要一次清空 Session 中的所有数据，调用 `Flush`。调用 `Flush` 会保留 Session 的 [CSRF 令牌](/go/docs/csrf)，所以用户已经打开的表单仍然可以提交：

```go
r.Session().Forget("coupon")

r.Session().Flush()
```

<a name="regenerating-the-session-id"></a>
### 重新生成 Session ID

重新生成 Session ID 可以防止攻击者利用 Session 固定攻击，即在用户登录之前把一个已知的 Session ID 植入其浏览器。Laravel 的[认证](/go/docs/authentication)会在用户登录时自动重新生成 Session ID，但如果你构建的是自定义登录流程，请调用 `Regenerate`。现有的 Session 数据会保留在新的 ID 之下：

```go
r.Session().Regenerate()
```

用户退出登录时，调用 `Invalidate` 可以一步清空所有 Session 数据并生成新的 Session ID。如果你使用的是 Laravel 内置的认证，[`auth.Logout`](/go/docs/authentication#logging-out) 已经替你调用了 `Invalidate`：

```go
r.Session().Invalidate()
```

`Regenerate` 和 `Invalidate` 还都会生成新的 CSRF 令牌。使用 `database` 或 `redis` 这类服务端驱动时，旧的 Session ID 会立即失效。由于 `cookie` 驱动在服务器上不保存任何状态，旧 Session Cookie 的副本在过期之前仍然有效，所以当退出登录必须在所有地方吊销 Session 时，请使用服务端驱动。

<a name="session-stores-of-your-own"></a>
## 自定义 Session 存储

如果你需要把 Session 存储到 Laravel 内置驱动没有覆盖的后端（例如 Memcached），请实现 `session.Store` 接口：

```go
package sessions

import (
	"context"
	"time"

	"go.laravel.com/session"
)

type MemcachedStore struct {
	Addr     string
	Lifetime time.Duration
	// 你的 Memcached 客户端...
}

func (s *MemcachedStore) Read(ctx context.Context, id string) ([]byte, error) {
	// 返回存储在该 ID 下的载荷...
	return nil, nil
}

func (s *MemcachedStore) Write(
	ctx context.Context,
	id string,
	payload []byte,
	write session.Write,
) error {
	// 把载荷存储在该 ID 下，并在有效期结束后让它过期...
	return nil
}

func (s *MemcachedStore) Destroy(ctx context.Context, id string) error {
	// 删除存储在该 ID 下的载荷...
	return nil
}
```

Laravel 会替你编码 Session，并在 `SESSION_ENCRYPT` 为 `true` 时加密它，所以你的存储只需保存每份载荷并原样返回：

- `Read` 返回存储在该 ID 下的载荷；当 Session 不存在，或 Session 的闲置时间超过了它的有效期时，返回 `nil` 且不返回错误。
- `Write` 存储载荷。当 `write.Existing` 为 `true` 时，只有在 Session 仍然存在的情况下才更新记录，这样在请求运行期间因退出登录而被销毁的 Session 才会保持被销毁的状态。`write` 还带有用户的 ID、IP 地址和 user agent，供需要记录它们的存储使用。
- `Destroy` 删除一个 Session（例如在它的 ID 被重新生成或失效之后）。

每个方法都会收到请求的上下文，所以你的存储可以用 `services.From(ctx)` 取得[服务](/go/docs/services#in-jobs-commands-and-domain-packages)中的客户端。

另外还有两个可选的接口。如果你的后端不会自动让键过期，请实现 `session.GarbageCollector` 来删除过期的 Session；如果你的存储可以按用户 ID 查找 Session，请实现 `session.UserSessions`，以便在用户修改密码时删除该用户的其他 Session。

实现存储之后，在 `bootstrap/app.go` 中选项的 `Register` 函数里用一个名称注册它，然后用 `SESSION_DRIVER=memcached` 选择它：

```go
Register: func(app *laravel.Registrar) error {
	app.SessionStore("memcached", &sessions.MemcachedStore{
		Addr:     app.Env().String("MEMCACHED_ADDR", "127.0.0.1:11211"),
		Lifetime: 2 * time.Hour,
	})

	return nil
},
```

由于存储是由 `SESSION_DRIVER` 选择的，你的测试仍然使用它们为你选定的 `memory` 驱动。包以同样的方式注册自定义驱动，即在它的 `Register` 方法中调用 `app.SessionStore("memcached", store)`。想进一步了解，请查阅包开发指南中关于[包可以添加什么](/go/docs/packages#what-a-package-can-add)的章节。

<a name="testing"></a>
## 测试

测试默认使用 `memory` Session 驱动。要给请求预置 Session 数据，调用 `WithSession`。要断言请求在 Session 中留下了什么（包括闪存数据），使用 `AssertSessionHas` 和 `AssertSessionMissing`：

```go
package feature_test

import (
	"net/url"
	"testing"

	"app/tests"
)

func TestPlacingAnOrderUsesTheCoupon(t *testing.T) {
	client := tests.New(t)

	client.WithSession(map[string]any{"coupon": "WELCOME10"}).
		Post("/orders", url.Values{"product": {"42"}}).
		AssertSessionHas("status", "Order placed!").
		AssertSessionMissing("coupon")
}
```

如果只想验证 Session 中存在某个键，而不断言它的具体值，使用 `AssertSessionPresent`。想进一步了解如何在多次请求之间保持 Session，或如何模拟第二个浏览器，请查阅测试指南中关于 [Cookie 与 Session](/go/docs/testing#cookies-and-sessions) 的章节。
