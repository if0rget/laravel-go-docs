# 广播

- [简介](#introduction)
- [配置](#configuration)
- [广播事件](#broadcasting-events)
    - [频道](#channels)
    - [载荷](#the-payload)
    - [自定义广播](#custom-broadcasts)
- [授权订阅](#authorizing-subscriptions)
- [接收广播](#receiving-broadcasts)
    - [安装 Echo](#installing-echo)
    - [监听事件](#listening-for-events)
    - [公共频道与 presence 频道](#public-and-presence-channels)
    - [客户端事件](#client-events)
    - [连接状态](#connection-status)
- [分发选项](#dispatch-options)
- [一次性广播](#one-off-broadcasts)
- [队列与事务](#delivery-and-transactions)
- [测试](#testing)


<a name="introduction"></a>
## 简介

在许多现代 Web 应用中，WebSocket 为实时更新的用户界面提供支持。当订单发货、部署完成或有队友加入房间时，你的应用可以通过 WebSocket 连接把它的[事件](/go/docs/events)广播到浏览器，而不必让页面轮询服务器来获取变化。

设想一位顾客一直开着订单页面，而仓库正在为他打包货物。订单发货时，你的应用会分发一个 `OrderShipped` 事件，它的监听器会通过邮件发送物流单号。有了广播，同一个事件还会到达顾客的浏览器，页面无需刷新就能显示物流单号。

Laravel 把广播事件发布到 [Reverb](https://reverb.laravel.com) 服务器，由它维护用户的 WebSocket 连接。每个事件会发布到一个或多个具名频道，每个页面则通过 Laravel Echo 或 Inertia 的 [live props](/go/docs/inertia#live-props) 订阅自己需要的频道。任何人都可以订阅公共频道。对于私有频道和 presence 频道的订阅，则由你的应用进行授权，其中 presence 频道还会告知订阅者当前还有谁订阅了该频道。

<a name="configuration"></a>
## 配置

`BROADCAST_CONNECTION` 环境变量控制 Laravel 如何发布广播：

| 连接 | 行为 |
| --- | --- |
| `reverb` | 把事件发布到 Reverb 服务器。 |
| `log` | 把每个广播的事件名称、频道和载荷写入日志，而不进行发布。新应用在本地开发时使用该连接。 |
| `discard` | 丢弃所有广播且不记录日志。未设置 `BROADCAST_CONNECTION` 时会选用该连接。 |

只有 Reverb 服务器才能为订阅签名，因此在使用 `log` 或 `discard` 时，即使你的回调允许，Laravel 也会以 `403` 拒绝所有对私有频道或 presence 频道的订阅。要在浏览器中试用私有频道，请在本地运行 Reverb 并切换到 `reverb` 连接。

要把事件广播到你本机上的浏览器，需要一个正在运行的 Reverb 服务器。Laravel 通过 `reverb:start` 命令内置了一个本地 Reverb 服务器。首先，把 `BROADCAST_CONNECTION` 切换为 `reverb`，并在 `.env` 文件中选定凭据。本地 Reverb 服务器与 `reverb` 广播连接读取相同的 `REVERB_APP_ID`、`REVERB_APP_KEY` 和 `REVERB_APP_SECRET` 变量，因此像下面这样的值无需额外设置即可用于本地开发：

```ini
BROADCAST_CONNECTION=reverb
REVERB_APP_ID=my-app
REVERB_APP_KEY=my-key
REVERB_APP_SECRET=my-secret
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http
```

请把 `REVERB_APP_SECRET` 保留在服务器端。浏览器只需要应用密钥（application key）。

使用 `reverb:start` 命令启动本地 Reverb 服务器：

```shell
laravel reverb:start
```

要进一步了解如何配置和运行本地服务器，请查阅 [WebSockets 指南](/go/docs/websockets)。在生产环境中，请使用 Laravel Cloud 托管的 [Reverb 服务器](https://laravel.com/cloud/docs/resources/websockets)，而不是运行 `reverb:start`。

Laravel 通过你的[队列](/go/docs/queues)投递广播。要让事件在本地到达浏览器，你的应用、一个[队列 worker](/go/docs/queues#running-the-worker) 以及 `laravel reverb:start` 都需要处于运行状态。由于 `laravel dev` 会启动你的应用、队列 worker 和 Vite，请在另一个终端中与 `laravel dev` 一起运行 `laravel reverb:start`。你可以使用 `BROADCAST_QUEUE_CONNECTION` 和 `BROADCAST_QUEUE` 选择专用的队列连接或队列名称，它们默认为应用的默认队列连接和队列。如果某个广播需要不等待 worker 就到达浏览器，你可以[立即发布它](#delivery-and-transactions)。

<a name="broadcasting-events"></a>
## 广播事件

任何[事件](/go/docs/events#defining-events)只要有一个返回其频道的 `BroadcastOn` 方法，就可以被广播。例如，应用 `events` 包中的这个 `OrderShipped` 事件会在其订单对应的私有频道上广播：

```go
package events

import (
	"fmt"

	"go.laravel.com/broadcast"
)

type OrderShipped struct {
	OrderID        int64  `json:"order_id"`
	TrackingNumber string `json:"tracking_number"`
	InternalNote   string `json:"-"`
}

func (e OrderShipped) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}
```

像平常一样分发该事件即可，例如在把订单标记为已发货的处理器中：

```go
package orders

import (
	"go.laravel.com/event"
	"go.laravel.com/web"

	"app/events"
)

func Ship(r *web.Request) *web.Response {
	// 发货订单...

	err := event.Dispatch(r, events.OrderShipped{
		OrderID:        42,
		TrackingNumber: "TRACK-123",
		InternalNote:   "Packed by warehouse B",
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

这会把一个 `OrderShipped` 事件发布到 `private-orders.42` 频道，其载荷中包含 `order_id` 和 `tracking_number`。为该事件注册的所有[监听器](/go/docs/events#defining-listeners)仍会照常运行。Laravel 会先广播事件，再运行监听器，而且广播失败不会阻止监听器运行，因此 Reverb 故障不会让顾客收不到物流邮件。`event.Dispatch` 仍会返回广播的错误，并与监听器的错误合并在一起。

<a name="channels"></a>
### 频道

使用 `broadcast.Public`、`broadcast.Private` 或 `broadcast.Presence` 来选择每个频道的可见性。它们都接收不带 `private-` 或 `presence-` 前缀的频道名称。要在多个频道上广播，比如订单自身的频道、其顾客的频道以及一个公共的发货看板，把它们逐一返回即可：

```go
type OrderShipped struct {
	OrderID int64 `json:"order_id"`
	UserID  int64 `json:"user_id"`
}

func (e OrderShipped) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{
		broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID)),
		broadcast.Private(fmt.Sprintf("users.%d", e.UserID)),
		broadcast.Public("shipping"),
	}
}
```

针对特定用户或特定订单的更新请使用私有频道，因为任何人都可以订阅公共频道。频道名称的各部分请用点号分隔（`orders.42`），因为名称只能包含字母、数字以及 `_ - = @ , . ;`。

<a name="the-payload"></a>
### 载荷

Laravel 根据事件的 JSON 编码构建广播载荷，因此事件的 `json` 标签决定了浏览器会收到什么。标签可以重命名字段，`json:"-"` 会忽略该字段，而未导出的字段永远不会被发送：

```go
type OrderShipped struct {
	OrderID        int64  `json:"order_id"`
	TrackingNumber string `json:"trackingNumber"`
	Warehouse      string `json:"-"`
	internalNote   string
}
```

在这个示例中，`order_id` 和 `trackingNumber` 会被发送到浏览器，而 `Warehouse` 和 `internalNote` 会被忽略。

频道上的每个订阅者收到的载荷都相同，因此只应包含每个已授权订阅者都可以查看的数据。

<a name="custom-broadcasts"></a>
### 自定义广播

有时事件的字段并不适合作为载荷，或者你只想在特定条件下广播。Laravel 会在事件上查找几个可选方法：`BroadcastWith` 返回载荷，`BroadcastAs` 返回事件名称，`BroadcastWhen` 返回 `false` 时跳过广播：

```go
package events

import (
	"fmt"

	"go.laravel.com/broadcast"
)

type OrderUpdated struct {
	OrderID int64
	Status  string
	Notify  bool
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

func (e OrderUpdated) BroadcastWith() any {
	return map[string]any{"id": e.OrderID, "status": e.Status}
}

func (e OrderUpdated) BroadcastAs() string {
	return "order.updated"
}

func (e OrderUpdated) BroadcastWhen() bool {
	return e.Notify
}
```

`BroadcastWith` 返回的值必须能编码为 JSON 对象。当 `BroadcastWhen` 返回 `false`，或 `BroadcastOn` 没有返回任何频道时，Laravel 会跳过广播，但仍会运行事件的监听器。默认情况下，事件以其类型名称（如 `OrderUpdated`）进行广播。在 Echo 中[监听事件](#listening-for-events)时，对于任何包含点号的自定义名称，都要在前面加一个点号（`'.order.updated'`）。

要把更新后的值推送给 Inertia 的 live props，请为事件添加一个 `BroadcastProps` 方法，详见 [Inertia 指南](/go/docs/inertia#broadcast-new-values)。这些 props 会随载荷一起传输，因此每个订阅者也都会收到它们。

<a name="authorizing-subscriptions"></a>
## 授权订阅

在浏览器能够订阅私有频道或 presence 频道之前，Echo 会向你的应用发送一个授权请求，以验证当前用户是否可以监听。新应用在 `routes/channels.go` 中注册频道，`bootstrap/app.go` 会把它作为 `Routes.Channels` 传入，从而在 `POST /broadcasting/auth` 上处理 Echo 的请求。每个频道都把一个模式与一个授权回调配对，回调会接收到请求，因此它可以像[处理器](/go/docs/handlers)一样读取已登录用户和频道的参数。

例如，假设你的应用有一个 `Order` [模型](/go/docs/models)，并且每个用户都有一个 `TeamID` 字段。下面的频道定义允许用户订阅自己的订单以及所在团队的 presence 频道：

```go
package routes

import (
	"strconv"

	"go.laravel.com/broadcast"
	"go.laravel.com/model"
	"go.laravel.com/routing"
	"go.laravel.com/web"

	"app/models"
)

func Channels(channel *routing.Channels) {
	channel.Private("orders.{order}", order)
	channel.Presence("teams.{team}", team)
}

func order(r *web.Request, user *models.User) (bool, error) {
	order, err := model.FromRoute[models.Order](r, "order")
	if err != nil {
		return false, err
	}

	return order.UserID == user.ID, nil
}

func team(r *web.Request, user *models.User) (*broadcast.Member, error) {
	if strconv.FormatInt(user.TeamID, 10) != r.PathValue("team") {
		return nil, nil
	}

	return &broadcast.Member{
		ID:   strconv.FormatInt(user.ID, 10),
		Info: map[string]any{"id": user.ID, "name": user.Name},
	}, nil
}
```

Laravel 会在运行你的回调之前以 `403` 拒绝未认证的访客，因此 `user` 永远不会是 `nil`。私有频道的回调返回 `true` 表示授权订阅，返回 `false` 表示拒绝。presence 频道的回调返回一个 `*broadcast.Member`，其中包含对频道上其他订阅者可见的成员数据，返回 `nil` 则表示拒绝订阅。成员字段只应包含频道上每个订阅者都可以查看的内容，并且要取自已登录用户，绝不要取自请求的输入。

频道模式省略 `private-` 或 `presence-` 前缀，每个 `{parameter}` 匹配一个以点号分隔的片段，回调可以用 `r.PathValue` 读取它，或用 `model.FromRoute` 把它绑定到模型。浏览器无法订阅任何未注册的私有频道或 presence 频道。

如果回调返回的错误本应以 `401`、`403` 或 `404` 响应（例如来自 `auth.Authorize` 或模型不存在），Laravel 会以 `403` 拒绝订阅，而不是重定向到登录页面。其他任何错误都会让请求失败，就像处理器失败时一样。浏览器只会得知自己被拒绝，因此 Laravel 会把原因连同频道名称一起记录到日志中。

新应用在 `routes/channels.go` 中包含一个示例 `example-channel`，它会授权任何已登录用户；请把它替换为你自己的频道。对于不借助用户模型进行认证的频道（比如签名的结账令牌，或一个不了解应用用户类型的可复用[包](/go/docs/packages#routes)），请使用 `channel.PrivateRequest` 或 `channel.PresenceRequest`，它们只传入 `*web.Request`，并把访客检查留给你的回调。

<a name="receiving-broadcasts"></a>
## 接收广播

在浏览器中，[Laravel Echo](https://github.com/laravel/echo) 负责订阅频道并监听事件。Echo 提供了 React hooks，可以与 Laravel 的 React 前端顺畅集成。

如果页面只需要在事件到达时重新加载或更新其 Inertia props，请使用 [live props](/go/docs/inertia#live-props)，而不必手写 Echo 监听器。

<a name="installing-echo"></a>
### 安装 Echo

Reverb 使用 Pusher 协议，因此请把 Echo 的 React 包与 `laravel-echo` 和 `pusher-js` 一起安装：

```shell
npm install @laravel/echo-react laravel-echo pusher-js
```

Echo 从 Vite 的环境变量中读取 Reverb 服务器的地址。应用的 `.env` 文件会把这些值暴露给 Vite，以便浏览器能够连接（只共享应用密钥，绝不共享 secret）：

```ini
VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

接下来，在 `resources/js/app.tsx` 的顶部配置一次 Echo：

```js
import { configureEcho } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});
```

默认情况下，Echo 会给事件名称加上 `App.Events` 前缀，而 Laravel 的事件并不使用它。设置 `namespace: false` 会禁用该前缀，这样你就可以用事件广播时的确切名称来监听，比如 `'OrderShipped'`。

最后，用 `npm run build` 重新构建资源，或在本地开发时运行 `laravel dev`。

<a name="listening-for-events"></a>
### 监听事件

在组件中调用 `useEcho`，并传入频道名称、事件名称和一个回调。Echo 会自动为私有频道的订阅完成授权，并在组件卸载时离开频道：

```js
import { useEcho } from '@laravel/echo-react';

export function OrderStatus({ order }) {
    useEcho(`orders.${order.id}`, 'OrderShipped', (event) => {
        console.log(event.tracking_number);
    });

    // ...
}
```

回调会接收到事件的载荷。要在同一个频道上监听多个事件，请传入事件名称数组：

```js
useEcho(`orders.${order.id}`, ['OrderShipped', 'OrderCancelled'], (event) => {
    console.log(event.order_id);
});
```

在 TypeScript 中，可以传入类型参数来为事件载荷指定类型：

```ts
type OrderShippedPayload = {
    order_id: number;
    tracking_number: string;
};

useEcho<OrderShippedPayload>(`orders.${order.id}`, 'OrderShipped', (event) => {
    console.log(event.tracking_number);
});
```

`useEcho` 还会返回一些辅助函数，用于暂停监听、恢复监听或提前离开频道：

```js
const { stopListening, listen, leaveChannel } = useEcho(
    `orders.${order.id}`,
    'OrderShipped',
    (event) => {
        console.log(event.tracking_number);
    },
);

// 停止监听但不离开频道...
stopListening();

// 重新开始监听...
listen();

// 离开频道...
leaveChannel();
```

> [!WARNING]
> 即使设置了 `namespace: false`，Echo 也会把事件名称中的点号转换为反斜杠。对于任何包含点号的事件名称，请在前面加一个点号（如 `'.order.updated'` 或 `'.export.progress'`），这样 Echo 就会按原样使用该名称。

<a name="public-and-presence-channels"></a>
### 公共频道与 presence 频道

`useEcho` 默认订阅私有频道。要订阅公共频道，请使用 `useEchoPublic`：

```js
import { useEchoPublic } from '@laravel/echo-react';

useEchoPublic('deploys', 'DeployFinished', (event) => {
    console.log(event.environment);
});
```

presence 频道还会跟踪当前有谁订阅。使用 `useEchoPresence` 订阅，然后在频道上挂接 `here`、`joining` 和 `leaving` 回调。`here` 会接收到已在场成员的列表，而 `joining` 和 `leaving` 会在用户加入或离开时接收到单个成员。每个成员对象就是你的频道授权回调返回的 `Info`：

```js
import { useEffect, useState } from 'react';
import { useEchoPresence } from '@laravel/echo-react';

export function TeamMembers({ team }) {
    const [members, setMembers] = useState([]);
    const { channel } = useEchoPresence(`teams.${team.id}`);

    useEffect(() => {
        channel()
            ?.here((members) => setMembers(members))
            .joining((member) => setMembers((members) => [...members, member]))
            .leaving((member) =>
                setMembers((members) =>
                    members.filter((other) => other.id !== member.id),
                ),
            );
    }, [channel]);

    return members.map((member) => <span key={member.id}>{member.name}</span>);
}
```

<a name="client-events"></a>
### 客户端事件

有时浏览器需要直接通知其他浏览器，而不经过你的应用服务器，比如显示"正在输入"的提示。使用 `whisper` 通过 Reverb 发送客户端事件，并用 `listenForWhisper` 接收它们。客户端事件可用于私有频道和 presence 频道：

```js
import { useEffect } from 'react';
import { useEchoPresence } from '@laravel/echo-react';

export function MessageBox({ team, user }) {
    const { channel } = useEchoPresence(`teams.${team.id}`);

    useEffect(() => {
        channel()?.listenForWhisper('typing', (event) => {
            console.log(`${event.name} is typing...`);
        });
    }, [channel]);

    const typing = () => channel()?.whisper('typing', { name: user.name });

    return <textarea onChange={typing} />;
}
```

<a name="connection-status"></a>
### 连接状态

要显示浏览器是否已连接到 Reverb，请调用 `useConnectionStatus`。它会返回 `connected`、`connecting`、`reconnecting`、`disconnected` 或 `failed`：

```js
import { useConnectionStatus } from '@laravel/echo-react';

export function ConnectionIndicator() {
    const status = useConnectionStatus();

    return <div>Connection: {status}</div>;
}
```

<a name="dispatch-options"></a>
## 分发选项

通常，触发操作的浏览器已经反映了这次变化，不需要再接收广播。要排除当前用户的浏览器标签页，请使用 `broadcast.ToOthers` 返回的上下文来分发事件：

```go
import (
	"go.laravel.com/broadcast"
	"go.laravel.com/event"
)

err := event.Dispatch(broadcast.ToOthers(r), events.OrderShipped{
	OrderID:        42,
	TrackingNumber: "TRACK-123",
	InternalNote:   "Packed by warehouse B",
})
```

`ToOthers` 从请求的 `X-Socket-ID` 请求头中读取 socket ID，并且只排除那一个浏览器标签页，用户打开的其他标签页仍保持订阅。如果请求没有携带 socket ID，`ToOthers` 不会排除任何人。

要在每个 Inertia 请求中发送 socket ID，请在 `resources/js/app.tsx` 中让 Inertia 从 Echo 读取它：

```js
import { socketId } from '@inertiajs/react';
import { configureEcho, echo } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});

socketId.resolveUsing(() => echo().socketId());
```

使用 `fetch` 发起请求时，请从 Echo 的 `useSocketId` hook 读取 socket ID，并通过 `X-Socket-ID` 请求头传递它。在请求之外（例如在队列任务（job）中），你可以用 `broadcast.ExceptSocket(ctx, "123.456")` 直接排除某个特定的 socket。

事件还可以通过定义以下可选方法来选择其广播的传输方式：

| 方法 | 作用 |
| --- | --- |
| `BroadcastVia() string` | 通过 `cfg.Broadcasting.Connections` 中的具名连接发布。 |
| `BroadcastQueue() (connection, queue string)` | 通过给定的队列连接或队列投递广播。空字符串表示保持默认值。 |

例如，下面这个事件把它的广播放在一个专属队列上，这样繁忙的信息流就不会拖慢应用的其他任务：

```go
func (OrderShipped) BroadcastQueue() (connection, queue string) {
	return "", "broadcasts"
}
```

<a name="one-off-broadcasts"></a>
## 一次性广播

有些消息不值得为其定义专门的事件类型，比如长时间运行的导出操作的进度更新。你可以把频道、事件名称和载荷传给 `broadcast.Send`，直接向频道发布。例如，一个导出报表的[任务](/go/docs/queues)可以使用它的 `ExportID` 来广播进度：

```go
package jobs

import (
	"context"
	"fmt"

	"go.laravel.com/broadcast"
)

type ExportReport struct {
	ExportID int64
}

func (j ExportReport) Handle(ctx context.Context) error {
	// 导出前面几行...

	return broadcast.Send(
		ctx,
		broadcast.Private(fmt.Sprintf("exports.%d", j.ExportID)),
		"export.progress",
		map[string]any{"percent": 75},
	)
}
```

载荷必须能编码为 JSON 对象。`Send` 与广播事件一样通过队列投递，而 `SendNow` 会立即发布。当你向它们传入 `ToOthers` 或 `ExceptSocket` 返回的上下文时，二者都会排除相应的浏览器。要选择连接或队列，请以 `broadcast.Via`、`broadcast.OnConnection` 或 `broadcast.OnQueue` 开头（例如 `broadcast.OnQueue("exports").Send(...)`）。由于上面的事件名称包含点号，在 Echo 中监听它时要在前面加一个点号：`'.export.progress'`。

一次性广播不会分发应用事件，因此不会运行任何监听器。

<a name="delivery-and-transactions"></a>
## 队列与事务

分发广播事件时，Laravel 会先准备好它的频道和载荷，然后把一个任务推送到队列中来发布它们。如果 Reverb 暂时无法访问，该任务会自动重试。如果 Reverb 拒绝了广播（例如因为 `REVERB_APP_SECRET` 无效），该任务会立即失败，并带上 Reverb 的错误信息。在[数据库事务](/go/docs/database#transactions)中，广播会等到最外层事务提交之后才进行，而回滚会丢弃它，因此浏览器永远不会收到已回滚数据的更新：

```go
err := db.Transaction(r, func(ctx context.Context) error {
	_, err := db.Table("orders").
		Where("id", "=", 42).
		Update(ctx, db.Values{"status": "shipped"})
	if err != nil {
		return err
	}

	return event.Dispatch(ctx, events.OrderShipped{OrderID: 42})
})
```

要不经过队列直接发布，请为事件添加一个返回 `true` 的 `BroadcastNow` 方法。这样分发时会立刻发布，并直接返回 Reverb 的任何错误。在事务中，广播仍会等待提交。如果届时广播失败，数据仍保持已提交状态，`db.Transaction` 会以 `*db.AfterCommitError` 的形式报告该错误，而不是直接返回它：

```go
func (OrderShipped) BroadcastNow() bool {
	return true
}
```

大多数应用应当让广播留在队列上，这样 Reverb 故障就不会导致传入的请求失败。只有当某个更新必须不等待队列 worker 就到达浏览器时，才使用 `BroadcastNow`。

<a name="testing"></a>
## 测试

用测试的客户端调用 `broadcasttest.New`，即可把广播记录在内存中，而不是将其入队或发布。事件的监听器仍会照常运行：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/broadcast"
	"go.laravel.com/broadcasttest"

	"app/events"
	"app/tests"
)

func TestShippingAnOrderBroadcastsIt(t *testing.T) {
	client := tests.New(t)
	broadcasts := broadcasttest.New(client)

	client.Post("/orders/42/ship", nil).AssertNoContent()

	broadcasts.AssertBroadcasted(func(_ events.OrderShipped, b broadcasttest.Broadcast) bool {
		return b.Channels[0] == broadcast.Private("orders.42") &&
			b.Payload()["tracking_number"] == "TRACK-123" &&
			b.Payload()["InternalNote"] == nil
	})
}
```

该函数会接收到事件及其 `Broadcast`，后者保存着订阅者本应收到的频道和载荷。`Payload` 会把载荷解码为 `map[string]any`（其中 JSON 数字解码为 `float64`），你也可以调用 `b.JSON[T]()` 把它解码为带类型的结构体。广播 fake 还提供了 `AssertBroadcastedTimes`、`AssertNotBroadcasted` 和 `AssertNothingBroadcasted`，并且调用 `AssertBroadcasted` 时可以只传入事件的类型：`broadcasts.AssertBroadcasted[events.OrderShipped]()`。要检查一次性广播，请按事件名称查找它：

```go
progress := broadcasts.Named("export.progress")
if len(progress) != 1 || progress[0].Payload()["percent"] != 75.0 {
	t.Errorf("the export's progress was broadcast as %v", progress)
}
```

[事件 fake](/go/docs/events#testing-events) 只会记录事件而不广播它，因此在测试广播时请单独使用 `broadcasttest.New`。如果测试同时还 模拟了[队列](/go/docs/queues#testing)，也请安装广播 fake，否则队列 fake 会把每个广播的任务保留下来而不运行。
