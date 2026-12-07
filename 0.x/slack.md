# Slack

- [简介](#introduction)
- [设置 Slack 应用](#setting-up-a-slack-app)
- [路由通知](#routing-notifications)
    - [发布到你自己的工作区](#posting-to-your-own-workspace)
    - [发布到用户的工作区](#posting-to-your-users-workspaces)
- [编写消息](#writing-messages)
    - [文本与转义](#text-and-escaping)
    - [区块](#blocks)
    - [消息选项](#message-options)
    - [Slack 的限制](#slacks-limits)
- [按钮与菜单](#buttons-and-menus)
    - [接收交互](#receiving-interactions)
    - [编写动作](#writing-actions)
    - [菜单](#menus)
    - [回复用户](#replying-to-the-user)
- [测试](#testing)

<a name="introduction"></a>
## 简介

许多团队本来就在 Slack 上关注部署、付款和运维告警，因此它是投递通知的天然场所。Laravel 可以把[通知](/go/docs/notifications)以 [Block Kit](https://docs.slack.dev/block-kit) 消息的形式发送到 Slack，消息可以包含 section、字段、图片以及交互式按钮，有人点击按钮时会运行你应用中的代码（例如，从一条付款告警中为发票退款）。

例如，假设你的应用有一个 `Team` 模型。下面这个通知会在团队的站点部署完成时提醒该团队：

```go
// notifications/deployed.go
package notifications

import (
	"go.laravel.com/notification"
	"go.laravel.com/slack"

	"app/models"
)

type Deployed struct {
	Site   string
	Commit string
	URL    string
}

func (n Deployed) Messages(team *models.Team) (notification.Messages, error) {
	return notification.Messages{
		Channels: []any{slack.Message{
			Text: slack.Markdownf("%s was deployed", n.Site),
			Blocks: []slack.Block{
				slack.Header{Text: "Deployment finished"},
				slack.Section{Text: slack.Markdownf("Deployed `%s` to *%s*.", n.Commit, n.Site)},
				slack.Actions{Elements: []slack.Element{
					slack.Button{Label: "View deployment", URL: n.URL, Style: slack.Primary},
				}},
			},
		}},
	}, nil
}
```

在你[设置好 Slack 应用](#setting-up-a-slack-app)并为团队提供了 [Slack 路由](#routing-notifications)之后，就可以用 `notification.Send(r, deployed, team)` 发送它。

<a name="setting-up-a-slack-app"></a>
## 设置 Slack 应用

在发送 Slack 消息之前，请先创建一个 Slack 应用。这个应用就是发布你的消息的机器人，它的令牌放在 `SLACK_BOT_TOKEN` 中。要发布到你自己的工作区（例如给你的团队发告警）：

1. 打开 [Your Apps](https://api.slack.com/apps)，选择 **Create New App**，然后选择 **From scratch**。为应用命名并选择你的工作区。
2. 打开 **OAuth & Permissions**。在 **Bot Token Scopes** 下添加 `chat:write`。
3. 选择 **Install to Workspace**，然后选择 **Allow**。
4. 把以 `xoxb-` 开头的 **Bot User OAuth Token** 复制到 `SLACK_BOT_TOKEN` 中。
5. 在应用要发布消息的每个频道中输入 `/invite @YourApp`，把应用邀请进频道。

要在无需邀请的情况下发布到任意公开频道，请再添加 `chat:write.public` 权限范围。私有频道则始终需要邀请。

当你的消息包含按钮或菜单时，还需要设置 `SLACK_SIGNING_SECRET` 以便[接收交互](#receiving-interactions)。只向客户的工作区发布消息的应用会为每个工作区存储一个令牌，并且不设置 `SLACK_BOT_TOKEN`，如[发布到用户的工作区](#posting-to-your-users-workspaces)中所述。

<a name="routing-notifications"></a>
## 路由通知

可通知对象（notifiable）有一个 `SlackRoute` 方法，它返回一个 `slack.Route`，用来说明其 Slack 消息投递到哪里。

<a name="posting-to-your-own-workspace"></a>
### 发布到你自己的工作区

假设你的 teams 表有一个 `slack_channel_id` 列，对于尚未选择频道的团队，该列为空：

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	return slack.Route{Channel: t.SlackChannelID}
}
```

当 `SlackRoute` 返回的路由既没有频道也没有 webhook 时（就像这里尚未选择频道的团队那样），该可通知对象不会收到 Slack 消息。

路由的 `Channel` 接收频道 ID（`C0123ABCDEF`）或名称（`#ops`）。请优先使用 ID，因为即使有人重命名了频道，ID 依然有效。你可以在 Slack 中频道详情的底部找到频道的 ID。在 Slack 应用的设置中开启 **App Home** 下的 **Messages Tab** 之后，使用用户 ID（例如 `U0123ABCDEF`）会把消息发布到该用户与你的应用之间的私信中。

如果你不需要在应用运行时选择频道，也不想管理机器人令牌，可以通过设置路由的 `Webhook`，改为把通知路由到 Slack 的[传入 webhook](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks)。这适用于让客户把 webhook URL 粘贴到他们的通知设置中，或者在不设置 `SLACK_BOT_TOKEN` 的情况下发布内部告警：

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	return slack.Route{Webhook: t.SlackWebhookURL}
}
```

每个传入 webhook 都绑定到在 Slack 中创建它时所选的频道，因此 Laravel 会把每条消息都发布到那个频道。与机器人令牌不同，传入 webhook 不能发布到其他频道，也不能更改发送者的名称和图标。

<a name="posting-to-your-users-workspaces"></a>
### 发布到用户的工作区

一个需要通知其客户的平台（例如在每个团队的频道中发布部署消息）需要把它的应用安装到每个客户的工作区中。每个客户通过 Slack 的 OAuth 流程添加你的应用，该流程会为你的应用提供一个用于其工作区的机器人令牌。

<a name="distributing-your-app"></a>
#### 分发你的应用

1. 在应用的设置中，打开 **OAuth & Permissions**。在 **Redirect URLs** 下添加你的回调 URL，例如 `https://example.com/slack/callback`。它必须使用 HTTPS。
2. 添加你的应用需要的机器人令牌权限范围，例如 `chat:write` 和 `incoming-webhook`。有了 `incoming-webhook`，添加应用的人会在 Slack 的授权页面上选择一个频道。
3. 打开 **Manage Distribution** 并启用公开分发。这样其他工作区无需应用在 Slack Marketplace 上架就可以添加它。
4. 从 **Basic Information** 中复制 **Client ID** 和 **Client Secret**，并把它们添加到 `.env` 文件中：

```ini
SLACK_CLIENT_ID=1234567890.1234567890
SLACK_CLIENT_SECRET=your-client-secret
```

Laravel 会替你读取这两个值，下一节中的 `slack` 函数会使用它们，因此你的应用不需要自己到处传递它们。

<a name="adding-the-app-to-a-workspace"></a>
#### 把应用添加到工作区

添加应用需要两个处理器：一个把客户带到 Slack，另一个是 Slack 把客户送回来的地方。第一个处理器在 [Session](/go/docs/session) 中存储一个随机的 `state`，第二个处理器检查它，这样其他站点就无法把它自己的工作区连接到你客户的团队上。

假设每个用户都有一个 `team_id` 列，并且你的 teams 表有一个 `slack_channel_id` 列和一个名为 `slack_bot_token` 的可为空的 `text` 列。任何持有机器人令牌的人都可以在客户的工作区中以你的应用的身份发布消息，因此请[加密该列](/go/docs/encryption#encrypting-model-columns)：

```go
// models/team.go
type Team struct {
	ID             int64                    `json:"id"`
	Name           string                   `json:"name"`
	SlackChannelID string                   `json:"slack_channel_id"`
	SlackBotToken  *crypt.Encrypted[string] `json:"-"`
	CreatedAt      time.Time                `json:"created_at"`
	UpdatedAt      time.Time                `json:"updated_at"`
}
```

`slack.AuthorizeURL` 返回 Slack 授权页面的地址，其中带有你的 client ID、权限范围和 state。在客户允许该应用之后，`slack.Install` 会用 Slack 发回的 code 换取该工作区的机器人令牌以及客户选择的频道。回调处理器把这两者都存储到团队上：

```go
// handlers/slackapp/slackapp.go
package slackapp

import (
	"crypto/rand"
	"net/http"

	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/slack"
	"go.laravel.com/web"

	"app/models"
)

func Connect(r *web.Request) *web.Response {
	state := rand.Text()

	r.Session().Put("slack.state", state)

	return web.Redirect(slack.AuthorizeURL(r, state, "chat:write", "incoming-webhook"))
}

func Callback(r *web.Request) *web.Response {
	var params struct {
		State string `json:"state"`
		Code  string `json:"code"`
	}
	if err := r.QueryInto(&params); err != nil {
		return web.Fail(err)
	}

	state, _ := r.Session().Pull[string]("slack.state")
	if state == "" || state != params.State {
		return web.Abort(http.StatusForbidden)
	}

	if params.Code == "" {
		return web.Abort(http.StatusBadRequest)
	}

	installation, err := slack.Install(r, params.Code)
	if err != nil {
		return web.Fail(err)
	}

	team, err := model.Find[models.Team](r, r.User[models.User]().TeamID)
	if err != nil {
		return web.Fail(err)
	}

	err = model.Update(r, &team, db.Values{
		"slack_channel_id": installation.Webhook.ChannelID,
		"slack_bot_token":  installation.BotToken,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/settings/notifications")
}
```

当客户取消时，Slack 把他们送回来时带的是 `error` 查询参数而不是 `code`，因此回调处理器会以 `400` 响应。

在 `routes/web.go` 中为已认证的用户注册这两个处理器，这样 Session 中间件才会生效：

```go
// routes/web.go
route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/slack/connect", slackapp.Connect)
	route.Get("/slack/callback", slackapp.Callback)
})
```

然后在团队的设置页面上用一个 **Add to Slack** 按钮链接到第一个路由：

```html
<a href="/slack/connect">Add to Slack</a>
```

<a name="routing-to-an-installation"></a>
#### 路由到某次安装

一旦团队连接了他们的工作区，请更新团队的 `SlackRoute` 方法，让每条通知都使用该团队自己的机器人令牌而不是 `SLACK_BOT_TOKEN` 来发布。由于 `SlackBotToken` 是一个 `crypt.Encrypted[string]`，Laravel 会在模型加载时解密它，因此你可以把它的 `Value` 作为路由的 `Token` 传入：

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	if t.SlackBotToken == nil || t.SlackChannelID == "" {
		return slack.Route{}
	}

	return slack.Route{Channel: t.SlackChannelID, Token: t.SlackBotToken.Value}
}
```

尚未添加你的应用的团队会得到一个空路由，因此该团队不会收到 Slack 消息。

团队之后常常会想把消息发到另一个频道，例如他们在你的设置页面上选择的频道。这时请把那个频道的 ID 存到 `slack_channel_id` 中，并请团队用 `/invite @YourApp` 把你的应用邀请进该频道。当应用拥有 `chat:write.public` 权限范围时，公开频道无需邀请。

<a name="writing-messages"></a>
## 编写消息

通知通过把一个 `slack.Message` 添加到它的 `Channels` 中来发布到 Slack。消息以它的后备文本开头。Slack 会在桌面和移动端的通知中显示这段文本，并把它提供给屏幕阅读器以代替区块，因此请让它与你的区块保持一致：

```go
message := slack.Message{Text: "Invoice #42 was paid by Taylor"}
```

<a name="text-and-escaping"></a>
### 文本与转义

Slack 会把 `&`、`<` 和 `>` 当作标记来读取。例如，`<!channel>` 会通知整个频道，`<https://example.com|click>` 是一个链接。消息的文本、section 的文本以及 section 的字段都是 `slack.Markdown`，Laravel 会原样发送它，因此你在代码中写的文本可以使用 Slack 的格式，例如 `*bold*`、`_italic_` 和 `` `code` ``。

来自其他任何地方的文本（例如客户的名字）都必须转义，这样把自己命名为 `<!channel>` 的客户就无法通知你的整个频道。Go 不允许把 `string` 变量放进 `slack.Markdown` 字段，因此请用下面这些函数构建 markdown：

| 函数 | 返回 |
| --- | --- |
| `slack.Markdownf("*%s* paid", name)` | 像 `fmt.Sprintf` 那样格式化的 markdown，它会转义每个参数，除非该参数是 `slack.Markdown` |
| `slack.Escape(text)` | 转义了 `&`、`<` 和 `>` 的文本 |
| `slack.Mention(userID)` | 一个会通知该用户的提及（例如 `<@U0123ABCDEF>`）|
| `slack.Link(url, label)` | 一个标签已转义的链接 |
| `slack.Date(t)` | 一个日期和时间，每位读者看到的都是自己时区的时间 |

用 `Markdownf` 把它们组合起来，它会让每一个都保持原样，因为它们已经是 `slack.Markdown` 了：

```go
text := slack.Markdownf(
	"%s deployed %s at %s",
	slack.Mention("U0123ABCDEF"),
	slack.Link("https://forge.test", "forge.test"),
	slack.Date(date.Now(ctx)),
)
```

要发送你自己的标记（例如 `<!here>`），请转换一个常量：`slack.Markdown("<!here> The deploy failed.")`。绝不要转换用户编写的文本。

<a name="blocks"></a>
### 区块

![一条发票已支付的 Slack 消息，带有金额和套餐字段，以及查看发票和打开账单的按钮](/go/docs/0.x/images/slack-invoice-paid.webp)

在消息的 `Blocks` 中按从上到下的顺序列出 [Block Kit 元素](https://docs.slack.dev/reference/block-kit/block-elements)：

```go
message := slack.Message{
	Text: "Invoice #42 was paid",
	Blocks: []slack.Block{
		slack.Header{Text: "Invoice paid"},
		slack.Section{
			Text: "Taylor paid invoice *#42*.",
			Fields: []slack.Field{
				{Label: "Amount", Value: "$1,200"},
				{Label: "Plan", Value: "Pro"},
			},
			Accessory: slack.Image{URL: "https://example.com/avatars/taylor.png", AltText: "Taylor"},
		},
		slack.Divider{},
		slack.Image{URL: "https://example.com/charts/revenue.png", AltText: "Revenue this month"},
		slack.Actions{Elements: []slack.Element{
			slack.Button{
				Label: "View invoice",
				URL:   "https://example.com/invoices/42",
				Style: slack.Primary,
			},
			slack.Button{Label: "Billing", URL: "https://example.com/billing"},
		}},
		slack.Context{Elements: []slack.ContextElement{slack.Markdown("Sent by Example")}},
	},
}
```

| 区块 | 添加的内容 |
| --- | --- |
| `slack.Header` | 大号、加粗的纯文本 |
| `slack.Section` | Markdown 文本、最多十个双列字段，以及单个附属元素（按钮、菜单或图片）|
| `slack.Divider` | 区块之间的一条分隔线 |
| `slack.Image` | 一张图片 |
| `slack.Actions` | 并排的按钮和菜单 |
| `slack.Context` | 小号文本和图片，例如 `slack.Markdown("Deployed by Taylor")` 旁边放一个 `slack.Image` |
| `slack.JSONBlock` | 任意区块，以 Slack 的 JSON 书写，用于这里没有对应类型的区块，例如 `rich_text` |

带 `URL` 的 `slack.Button` 会打开该 URL，带 `Action` 的则会运行一个[交互动作](#writing-actions)。设置 `Style: slack.Primary` 得到绿色按钮，设置 `slack.Danger` 得到红色按钮，设置 `Confirm: &slack.Confirm{Text: "Refund $1,200?"}` 则要求在动作运行之前进行确认。

> [!NOTE]
> 要在设计消息时查看它的布局，可以打印 `message.BuilderURL()` 返回的链接，它会打开 Slack 的 Block Kit Builder 并预先载入你的区块。

<a name="message-options"></a>
### 消息选项

除了区块之外，消息还有用于消息串和链接预览的字段：把 `Thread` 设置为某条消息的时间戳，即可在它的消息串中回复；设置 `ReplyBroadcast` 可以让回复同时显示在频道中；设置 `HideLinkPreviews` 或 `HideMediaPreviews` 可以关闭 Slack 的自动预览。

要以其他名称或图标发布（例如带火箭图标的"Deploy bot"），请设置 `Username`，以及 `IconEmoji` 或 `IconURL`。这些字段需要 `chat:write.customize` 权限范围，并且 webhook 会忽略它们：

```go
message := slack.Message{
	Text:             "Deploy finished.",
	Thread:           "1700000000.000100",
	HideLinkPreviews: true,
	Username:         "Deploy bot",
	IconEmoji:        ":rocket:",
}
```

<a name="slacks-limits"></a>
### Slack 的限制

Slack 会拒绝超出其 Block Kit 限制的消息，例如每条消息 50 个区块、section 文本 3,000 个字符、按钮标签 75 个字符。Laravel 会在通知构建每条消息时、在发送任何内容之前，对照这些限制进行检查，因此超出限制的消息会在你的测试中失败，而不是只在生产环境中失败。

当 Slack 因其他原因拒绝消息时，发送会失败并带有 Slack 的错误，例如 `channel_not_found` 或 `not_in_channel`。

<a name="buttons-and-menus"></a>
## 按钮与菜单

有些消息需要对方作出回应，例如带有 **Refund** 按钮的付款告警，或者带有设置优先级菜单的事故消息。当有人点击按钮或从菜单中选择时，Slack 会向你的应用发送一个请求。Laravel 会检查该请求是否由 Slack 签名，然后运行按钮的动作，动作可以更新消息或回复点击的人。

<a name="receiving-interactions"></a>
### 接收交互

只有当你的消息包含带 `Action` 的按钮或菜单时，才需要交互端点。如果你只发送单向通知或带 `URL` 的按钮，可以跳过这项设置。

1. 在 `routes/api.go` 中挂载 `slack.Interactions`，该文件中的路由会跳过 CSRF 保护：

    ```go
    // routes/api.go
    route.Handle("POST /slack/interactions", slack.Interactions{})
    ```

2. 在应用的设置中，打开 **Interactivity & Shortcuts** 并开启 **Interactivity**。把 **Request URL** 设置为该路由的 URL，例如 `https://example.com/api/slack/interactions`。如果启用了 **Socket Mode**，请先在 **Settings** 下把它关闭，因为 `slack.Interactions` 通过 HTTP 接收请求。
3. 把 **Basic Information** 中的 **Signing Secret** 复制到 `SLACK_SIGNING_SECRET` 中。

Slack 期望在三秒内得到响应，因此 `slack.Interactions` 会把每个动作放入队列并立即响应。请[运行一个队列 worker](/go/docs/queues#running-the-worker)，或者在开发环境中设置 `QUEUE_CONNECTION=sync`，以便在请求期间运行动作。

<a name="writing-actions"></a>
### 编写动作

动作是一个类型，它的字段就是它的数据。它的 `Handle` 方法接收 `ctx` 和一个 `*slack.Interaction`。你可以把动作定义在渲染其按钮的通知旁边，也可以随着应用的增长把动作集中放到一个 `actions` 包中。

例如，假设你的 users 表有 `slack_id` 和 `is_admin` 列，并且你的 invoices 表有一个可为空的 `refunded_at` 列。下面这个动作会在管理员点击按钮时为发票退款：

```go
// actions/refund.go
package actions

import (
	"context"
	"database/sql"
	"errors"

	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/slack"

	"app/models"
)

type Refund struct {
	InvoiceID int64 `json:"invoice_id"`
}

func (a Refund) Handle(ctx context.Context, interaction *slack.Interaction) error {
	user, err := model.Query[models.User]().Where("slack_id", "=", interaction.UserID).First(ctx)
	if errors.Is(err, sql.ErrNoRows) {
		return interaction.Reply(ctx, slack.Message{
			Text: "Connect your Slack account to refund invoices.",
		})
	}
	if err != nil {
		return err
	}

	if !user.IsAdmin {
		return interaction.Reply(ctx, slack.Message{Text: "Only admins can refund invoices."})
	}

	_, err = db.Table("invoices").
		Where("id", "=", a.InvoiceID).
		Update(ctx, db.Values{"refunded_at": date.Now(ctx)})
	if err != nil {
		return err
	}

	text := slack.Markdownf("Invoice #%d refunded by %s", a.InvoiceID, slack.Mention(interaction.UserID))

	return interaction.Update(ctx, slack.Message{Text: text})
}
```

请在 `bootstrap/app.go` 中应用的选项里列出每种动作类型的一个值，这样当 Slack 把动作发回来时，队列 worker 才能找到它。点击未列出的动作类型不会有任何效果：

```go
SlackActions: []slack.Action{actions.Refund{}},
```

把动作放进按钮中，Slack 就会在每次点击时把它发回来：

```go
slack.Button{
	Label:   "Refund",
	Action:  actions.Refund{InvoiceID: 42},
	Style:   slack.Danger,
	Confirm: &slack.Confirm{Text: "Refund $1,200?"},
}
```

`Handle` 返回一个 `error`，它会让该动作的任务（job）失败，就像错误会让其他任何任务失败一样。

消息会把动作的字段存储为 JSON，因此字段中请只保留 ID，其余内容在 `Handle` 中加载。没有人能修改这些字段，因为 Slack 会为每个请求签名，但任何能看到这条消息的人都可以点击按钮。请始终在 `Handle` 中检查点击的人是否有权执行该动作所做的事情，就像上面的 `Refund` 那样。

由于动作以[队列任务](/go/docs/queues)的形式运行，动作可以拥有与[其他任务](/go/docs/queues#job-options)相同的 `JobOptions` 方法，例如为它指定专属的队列和若干次尝试：

```go
func (Refund) JobOptions() queue.Options {
	return queue.Options{Queue: "slack", Tries: 3}
}
```

Slack 还会在每次点击时把动作的名称发回来。默认情况下，名称是该类型的包路径加类型名，例如 `app/actions.Refund`，因此移动或重命名该类型会让你已经发出的消息中的按钮失效。在重命名一个动作之前，请为它添加一个返回旧名称的 `ActionName` 方法。例如，如果你把 `Refund` 重命名为 `IssueRefund`：

```go
func (IssueRefund) ActionName() string { return "app/actions.Refund" }
```

> [!NOTE]
> 要填充用户的 `slack_id`，大多数应用要么通过 Slack 的 [`users.lookupByEmail`](https://docs.slack.dev/reference/methods/users.lookupByEmail) Web API 方法按邮箱查找（这需要 `users:read.email` 机器人权限范围）并把 ID 存到用户上，要么在用户通过 OAuth 连接其 Slack 账号时存储它。

<a name="menus"></a>
### 菜单

你可以在 `Actions` 区块中添加菜单，也可以把菜单作为 section 的 `Accessory` 附加在 section 文本的旁边。

`slack.Select` 显示一个最多包含 100 个选项的下拉菜单，每个选项都带有一个相同类型的动作，选择某个选项就会运行它的动作。例如，假设你的应用定义了一个带有 `IncidentID` 和 `Level` 的 `SetPriority` 动作：

```go
priority := slack.Select{Placeholder: "Set priority", Options: []slack.Option{
	{Label: "Low", Action: actions.SetPriority{IncidentID: 7, Level: "low"}},
	{Label: "High", Action: actions.SetPriority{IncidentID: 7, Level: "high"}},
}}

message := slack.Message{
	Text:   "Incident #7 opened",
	Blocks: []slack.Block{slack.Actions{Elements: []slack.Element{priority}}},
}
```

当你想要一个紧凑的"⋯"按钮而不是完整的下拉菜单时，请使用最多包含五个选项的 `slack.Overflow`。它很适合搭配 section 的 `Accessory` 来放置次要动作：

```go
menu := slack.Overflow{Options: []slack.Option{
	{Label: "Acknowledge", Action: actions.ManageIncident{IncidentID: 7, Status: "acknowledged"}},
	{Label: "Close", Action: actions.ManageIncident{IncidentID: 7, Status: "closed"}},
}}

section := slack.Section{Text: "Incident *#7*: API latency spike", Accessory: menu}
```

要让人从工作区的用户中进行选择，请使用 `slack.UsersSelect` 并指定要运行的动作：

```go
assign := slack.UsersSelect{
	Placeholder: "Assign to...",
	Action:      actions.AssignIncident{IncidentID: 7},
}
```

在动作的 `Handle` 方法中，从 `interaction.SelectedUser` 读取所选用户的 Slack ID：

```go
if slackUserID := interaction.SelectedUser; slackUserID != "" {
	// 指派该事故...
}
```

类似地，`slack.ConversationsSelect` 让人从工作区中选择一个频道或会话，在 `Handle` 中 `interaction.SelectedConversation` 保存着所选会话的 ID：

```go
forward := slack.ConversationsSelect{
	Placeholder: "Forward to channel...",
	Action:      actions.ForwardIncident{IncidentID: 7},
}
```

<a name="replying-to-the-user"></a>
### 回复用户

`*slack.Interaction` 通过 Slack 随每次点击发送的响应 URL 进行响应，因此它不需要机器人令牌。

要发送一条只有点击按钮或菜单的人才能看到的消息，请调用 `Reply`：

```go
err := interaction.Reply(ctx, slack.Message{Text: "Only admins can refund invoices."})
```

要替换包含该按钮或菜单的消息，请调用 `Update`。`Reply` 和 `Update` 都接收一个 `slack.Message`，因此响应同样可以带有区块：

```go
err := interaction.Update(ctx, slack.Message{
	Text:   "Invoice #42 refunded",
	Blocks: []slack.Block{slack.Section{Text: "Invoice *#42* has been refunded."}},
})
```

要彻底移除这条消息，请调用 `Delete`：

```go
err := interaction.Delete(ctx)
```

Slack 允许在 30 分钟内对一次点击作出最多五次响应。超过之后，请改为发送通知。

<a name="testing"></a>
## 测试

在测试中，你可以检查 Slack 通知是否带着预期的内容被发送，而无需发布到真实的工作区。[通知 fake](/go/docs/notifications#testing) 会把 Slack 消息与其他渠道的消息一起记录下来，`Message[slack.Message]()` 返回所构建的消息：

```go
package feature_test

import (
	"fmt"
	"strings"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/notificationtest"
	"go.laravel.com/slack"

	"app/models"
	"app/notifications"
	"app/tests"
)

func TestDeployingNotifiesTheTeam(t *testing.T) {
	client := tests.New(t)
	sent := notificationtest.New(client)

	team := &models.Team{Name: "Forge", SlackChannelID: "C0123ABCDEF"}
	if err := model.Create(client.Context(), team); err != nil {
		t.Fatal(err)
	}

	client.Post(fmt.Sprintf("/teams/%d/deployments", team.ID), nil).AssertOK()

	sent.AssertSentTo(team, func(deployed notificationtest.Sent[notifications.Deployed]) bool {
		message, ok := deployed.Message[slack.Message]()

		return ok && strings.Contains(string(message.Text), "was deployed")
	})
}
```

超出 [Slack 的限制](#slacks-limits)的消息会让测试失败，就像它会让真实发送失败一样。要检查 Slack 收到的 JSON，请改为 fake [HTTP 客户端](/go/docs/http-client#testing)，并读取发往 `slack.com/api/chat.postMessage` 的请求的请求体。

要测试一个动作，你可以用自己构造的 `Interaction` 调用它的 `Handle` 方法。`slacktest.Fake` 会记录动作的响应而不是把它发送给 Slack，并把响应的 `Response` 字段设置为 `slack.Replied`、`slack.Updated` 或 `slack.Deleted`。例如，下面这个测试检查 [`Refund`](#writing-actions) 动作会拒绝不是管理员的用户：

```go
func TestOnlyAdminsCanRefundInvoices(t *testing.T) {
	client := tests.New(t)
	posts := slacktest.New(client)

	// 创建一个不是管理员的用户，其 Slack ID 为 U0123ABCDEF...

	interaction := &slack.Interaction{UserID: "U0123ABCDEF", ChannelID: "C0123ABCDEF"}

	err := actions.Refund{InvoiceID: 42}.Handle(client.Context(), interaction)
	if err != nil {
		t.Fatal(err)
	}

	posts.AssertSent(func(post slack.Post) bool {
		return post.Response == slack.Replied && post.Message.Text == "Only admins can refund invoices."
	})
}
```
