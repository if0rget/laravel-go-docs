# 通知

- [简介](#introduction)
- [编写通知](#writing-notifications)
    - [邮件消息](#mail-messages)
    - [短信消息](#sms-messages)
    - [Slack 消息](#slack-messages)
- [可通知对象](#notifiables)
- [发送通知](#sending-notifications)
    - [通知队列](#queueing-notifications)
    - [按需通知](#on-demand-notifications)
- [为每个可通知对象选择渠道](#choosing-channels)
- [包渠道](#package-channels)
    - [通过包渠道发送](#sending-through-a-package-channel)
    - [编写渠道](#writing-a-channel)
- [测试](#testing)

<a name="introduction"></a>
## 简介

当客户支付了一张发票时，你可能会给他们发邮件、发短信，并把这笔付款发布到他们团队的 Slack 频道。通知只需把这个事件描述一次，并为每个渠道构建一条消息，然后 Laravel 会把这些消息投递给你指定的每个用户或团队。

Laravel 通过邮件、短信、Slack 以及 Discord 这样的[包渠道](#package-channels)投递通知。邮件使用[邮件](/go/docs/mail)功能，短信使用[短信](/go/docs/sms)功能。这两个渠道都使用对应指南中的配置和队列，因此请先配置好你打算使用的每个渠道。

请保持通知简短并以传达信息为主。要发送一封带有自己的布局和附件的邮件（例如订单收据），请直接发送 [mailable](/go/docs/mail)。

<a name="writing-notifications"></a>
## 编写通知

通知是一个类型，它保存着其消息所需的数据。它的 `Messages` 方法返回一个 `notification.Messages`，其中 `Mail` 字段保存邮件，`Channels` 字段保存所有其他渠道的消息（例如短信）。你可以把通知放在 `app/notifications` 这样的包中，每个通知一个文件。

例如，假设你的应用有一个 `Invoice` [模型](/go/docs/models)和一个 `InvoicePaidEmail` [mailable](#mail-messages)。下面这个通知会在用户的发票被支付时提醒用户：

```go
// notifications/invoice_paid.go
package notifications

import (
	"fmt"

	"go.laravel.com/notification"
	"go.laravel.com/sms"

	"app/mails"
	"app/models"
)

type InvoicePaid struct {
	Invoice models.Invoice
}

func (n InvoicePaid) Messages(user *models.User) (notification.Messages, error) {
	return notification.Messages{
		Mail: mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
		Channels: []any{
			sms.Text{Body: fmt.Sprintf("Invoice #%d is paid. Thanks!", n.Invoice.ID)},
		},
	}, nil
}
```

该方法的参数是接收这些消息的可通知对象（notifiable），这里是 `*models.User`，它的类型决定了通知可以发给谁。要把同样的消息也发给团队，请再编写一个通知类型，让它的 `Messages` 方法接收 `*models.Team`，就像 [Slack 示例](#slack-messages)那样。

Laravel 会在发送通知的处理器或任务（job）中，在发送任何内容之前，为每个可通知对象调用一次 `Messages`。`Messages` 不接收 `ctx`，因此它无法查询数据库或构建路由 URL。请在发送通知之前加载好所需的关联模型并构建好所有 URL，并为通知的每一项数据添加一个字段。如果 `Messages` 返回错误，发送会在任何消息发出之前停止。

<a name="mail-messages"></a>
### 邮件消息

`Mail` 保存一个可通知对象收到的邮件。它可以是你自己的 [mailable](/go/docs/mail#writing-mailables)，也可以是 `mail.Message`，后者同样是一个 mailable。`InvoicePaidEmail` 是一个 mailable，它用自己的 `Name` 和 `InvoiceID` 渲染 `resources/views/mails/invoice-paid.html`：

```go
// mails/invoice_paid.go
package mails

import (
	"fmt"

	"go.laravel.com/mail"
)

type InvoicePaidEmail struct {
	Name      string
	InvoiceID int64
}

func (m InvoicePaidEmail) Build() mail.Message {
	return mail.Message{
		Subject: fmt.Sprintf("Invoice #%d is paid", m.InvoiceID),
		View:    "mails.invoice-paid",
		Data:    m,
	}
}
```

Laravel 会自动把邮件发往可通知对象的[邮件地址](#notifiables)，因此 mailable 不需要指定收件人。要进一步了解视图、主题和附件，请查看[邮件指南](/go/docs/mail#writing-mailables)。

<a name="sms-messages"></a>
### 短信消息

短信是通知的 `Channels` 中的一个 `sms.Text`。Laravel 会从你的 `SMS_FROM` 号码发送它的 `Body`。要从其他号码发送，请设置短信的 `From`：

```go
sms.Text{Body: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID), From: "+15555550199"}
```

<a name="slack-messages"></a>
### Slack 消息

Slack 消息是通知的 `Channels` 中的一个 [`slack.Message`](/go/docs/slack#writing-messages)，带有 section 和按钮等区块。Slack 消息通常发往团队的频道而不是某一个用户，因此它们位于 `Messages` 方法接收团队的通知中。例如，假设你的应用有一个带 `slack_channel_id` 列的 `Team` 模型。由于 `Messages` 无法构建路由 URL，处理器会用 `urls.Route(r, "invoices.show", "invoice", invoice.ID)` 构建发票的 URL 并传进来：

```go
// notifications/team_invoice_paid.go
package notifications

import (
	"go.laravel.com/notification"
	"go.laravel.com/slack"

	"app/models"
)

type TeamInvoicePaid struct {
	Invoice models.Invoice
	URL     string
}

func (n TeamInvoicePaid) Messages(team *models.Team) (notification.Messages, error) {
	amount := slack.Markdownf("$%.2f", float64(n.Invoice.Total)/100)

	return notification.Messages{
		Channels: []any{slack.Message{
			Text: slack.Markdownf("Invoice #%d is paid", n.Invoice.ID),
			Blocks: []slack.Block{
				slack.Section{
					Text:   "Invoice paid.",
					Fields: []slack.Field{{Label: "Amount", Value: amount}},
				},
				slack.Actions{Elements: []slack.Element{
					slack.Button{Label: "View invoice", URL: n.URL},
				}},
			},
		}},
	}, nil
}
```

消息会发往团队的 [Slack 路由](#notifiables)。要设置你的 Slack 应用并处理按钮点击，请查看 [Slack 指南](/go/docs/slack)。

<a name="notifiables"></a>
## 可通知对象

可通知对象是接收通知的类型，例如 `*models.User` 或 `*models.Team`。对于它支持的每个渠道，可通知对象都有一个 `MailAddress`、`SMSNumber` 或 `SlackRoute` 方法，分别返回它的邮件地址、手机号码或 [Slack 路由](/go/docs/slack#routing-notifications)。假设你的 users 表还有一个 `phone` 列，其中保存着 [E.164 格式](/go/docs/sms#phone-numbers)的号码或者为空，并且你的 teams 表有一个 `slack_channel_id` 列：

```go
// models/user.go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}

func (u User) SMSNumber() string {
	return u.Phone
}

// models/team.go
func (t Team) SlackRoute() slack.Route {
	return slack.Route{Channel: t.SlackChannelID}
}
```

当这些方法之一返回其零值（例如空的手机号码）时，发送会为该可通知对象跳过这个渠道，且不会报错。注册时没有填写手机号码的用户仍然会收到邮件。

可通知对象需要为其通知所构建的每个渠道提供一个方法。如果 `User` 没有 `SMSNumber` 方法，那么发送会构建短信的 `InvoicePaid` 时就会 panic，并指出需要实现的接口，这里是 `sms.Notifiable`。

<a name="sending-notifications"></a>
## 发送通知

要发送通知，请把请求、通知及其可通知对象传给 `notification.Queue` 或 `notification.Send`。大多数处理器应该把通知[放入队列](#queueing-notifications)，这样 HTTP 响应就不必等待外部服务商。下面这个处理器对一张发票扣款并通知客户：

```go
// handlers/invoices/pay.go
package invoices

import (
	"go.laravel.com/model"
	"go.laravel.com/notification"
	"go.laravel.com/web"

	"app/models"
	"app/notifications"
)

func Pay(r *web.Request) *web.Response {
	invoice, err := model.FromRoute[models.Invoice](r, "invoice")
	if err != nil {
		return web.Fail(err)
	}
	customer, err := model.Find[models.User](r, invoice.UserID)
	if err != nil {
		return web.Fail(err)
	}

	// 对发票扣款...

	if err := notification.Queue(r, notifications.InvoicePaid{Invoice: invoice}, &customer); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`Send` 会立即投递消息，并等待每个服务商接受它们。[命令](/go/docs/console)、任务或监听器则传入它们收到的 `ctx` 来代替 `r`。这两个函数都接收任意数量的可通知对象，而当你有一个来自查询的模型切片（例如 `[]models.Team`）时，可以把它直接传给 `notification.QueueAll` 或 `notification.SendAll`：

```go
err := notification.SendAll(ctx, notifications.WeeklySummary{Report: report}, teams)
```

<a name="queueing-notifications"></a>
### 通知队列

`Queue` 会从[队列 worker](/go/docs/queues#running-the-worker) 中发送消息，当服务商失败时 worker 会重试每条消息，因此请在把通知放入队列之前先启动一个 worker。你可以延迟这些消息并选择其任务进入的队列：以 `notification.Delay`、`notification.OnQueue` 或 `notification.OnConnection` 开头，并在 `Queue` 之前链式调用其他方法：

```go
err := notification.OnQueue("notifications").
	Delay(5*time.Minute).
	Queue(r, notifications.InvoicePaid{Invoice: invoice}, &customer)
```

`Queue` 会立即构建并渲染每条消息，因此模板错误会导致什么都不入队。然后它会为每个可通知对象和渠道分发一个任务，就像[队列邮件](/go/docs/mail#queueing-mail)和[队列短信](/go/docs/sms#queueing-messages)那样。三个用户和两个渠道会产生六个任务，而一条失败的短信只会重试那条短信，绝不会重试邮件。

如果没有使用 `OnConnection` 和 `OnQueue`，邮件任务使用 `MAIL_QUEUE_CONNECTION` 和 `MAIL_QUEUE`，短信任务使用 `SMS_QUEUE_CONNECTION` 和 `SMS_QUEUE`，Slack 和包渠道的任务则使用默认的连接和队列。

如果你在[数据库事务](/go/docs/database#transactions)中把通知放入队列，并传入该事务的 `ctx`，Laravel 会等到事务提交后才分发这些任务。如果事务回滚，已入队的通知会被丢弃，这样用户就绝不会收到关于未保存的更改的通知。`Send` 不会等待提交，因此在事务中发送的通知请使用队列。

<a name="on-demand-notifications"></a>
### 按需通知

有时你需要通知一个不属于你的模型的对象，例如运维团队的邮箱。`notification.Routes` 是一个可通知对象，它把每个渠道的名称映射到该渠道上的一个地址。例如，一个导入数据的[命令](/go/docs/console)可以在导入完成时告知运维：

```go
ops := notification.Routes{
	"mail":  mail.Addr("ops@example.com", "Operations"),
	"slack": slack.Route{Channel: "C0123ABCDEF"},
}

err := notification.Send(ctx, notifications.ImportFinished{Rows: count}, ops)
```

`"mail"` 使用 `mail.Address`，`"sms"` 使用手机号码字符串，`"slack"` 使用 `slack.Route`。Laravel 会跳过路由中没有指定的每个渠道。按需发送的通知以 `notification.Routes` 作为其 `Messages` 的参数：

```go
func (n ImportFinished) Messages(ops notification.Routes) (notification.Messages, error) {
	return notification.Messages{
		Mail:     mail.Message{Subject: fmt.Sprintf("Imported %d rows", n.Rows)},
		Channels: []any{slack.Message{Text: slack.Markdownf("Imported %d rows", n.Rows)}},
	}, nil
}
```

<a name="choosing-channels"></a>
## 为每个可通知对象选择渠道

默认情况下，可通知对象会在 `Messages` 为它填充的每个渠道上收到一条消息。不过，你可能想让单个用户选择开启或关闭特定渠道，或者根据通知的数据决定使用哪些渠道。由于 `Messages` 会接收可通知对象，它可以为该收件人省略某个渠道的消息。例如，假设你的 users 表有一个在设置页面上配置的 `sms_alerts` 列：

```go
func (n InvoicePaid) Messages(user *models.User) (notification.Messages, error) {
	messages := notification.Messages{
		Mail: mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
	}

	if user.SMSAlerts && n.Invoice.Total >= 10_000 {
		text := sms.Text{Body: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID)}
		messages.Channels = append(messages.Channels, text)
	}

	return messages, nil
}
```

在这个示例中，每个用户都会收到邮件，只有开启了短信提醒的用户才会收到短信，并且仅限于 100 美元及以上的发票。

<a name="package-channels"></a>
## 包渠道

你的用户可能希望在 Laravel 没有提供渠道的地方收到通知，例如 Discord。包可以添加这样的渠道，而你的通知可以在构建邮件和短信的同时构建它的消息。

<a name="sending-through-a-package-channel"></a>
### 通过包渠道发送

要通过包渠道发送，请把该渠道的消息添加到通知的 `Channels` 中。Laravel 会根据消息的类型找到对应的渠道。例如，假设 `github.com/example/discord` 包提供了一个把 `discord.Message` 发送到 webhook URL 的渠道：

```go
func (n InvoicePaid) Messages(user *models.User) (notification.Messages, error) {
	return notification.Messages{
		Mail: mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
		Channels: []any{
			discord.Message{Content: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID)},
		},
	}, nil
}
```

可通知对象实现该包的 `discord.Notifiable` 接口，其 `DiscordWebhookURL` 方法返回 webhook URL。假设你的 users 表有一个可为空的 `discord_webhook_url` 列：

```go
// models/user.go
func (u User) DiscordWebhookURL() string {
	if u.DiscordWebhook == nil {
		return ""
	}

	return *u.DiscordWebhook
}
```

与内置渠道一样，只要 `DiscordWebhookURL` 返回了 URL，用户就会收到 Discord 消息。要让用户[选择自己的渠道](#choosing-channels)，请为关闭了它的用户在 `Channels` 中省略 Discord 消息。

<a name="writing-a-channel"></a>
### 编写渠道

一个渠道包含一个名称、一个由其可通知对象实现并用来给出路由的方法，以及一个把一条消息发送到一个路由、并在服务商接受消息后返回的函数。`notification.NewChannel` 用这三部分构建一个渠道。下面是该包会提供的 Discord 渠道，它使用 Laravel 的 [HTTP 客户端](/go/docs/http-client)发布每条消息：

```go
// discord 包把 Laravel 通知发送到 Discord webhook。
package discord

import (
	"context"
	"errors"

	"go.laravel.com/httpclient"
	"go.laravel.com/notification"
)

// Notifiable 通过 webhook URL 接收 Discord 通知。
type Notifiable interface {
	DiscordWebhookURL() string
}

// Message 是一条 Discord 消息。
type Message struct {
	Content string `json:"content"`
}

// Validate 根据 Discord 的限制检查消息。
func (m Message) Validate() error {
	if len([]rune(m.Content)) > 2000 {
		return errors.New("a Discord message holds at most 2,000 characters")
	}

	return nil
}

// Channel 把 Discord 消息发送到每个可通知对象的 webhook URL。
var Channel = notification.NewChannel("discord", Notifiable.DiscordWebhookURL, send)

func send(ctx context.Context, webhookURL string, message Message) error {
	_, err := httpclient.JSON(message).EnsureSuccessful().Post(ctx, webhookURL)

	return err
}
```

发送函数的参数类型会成为该渠道的路由类型和消息类型。队列任务会把两者都存储为 JSON，因此它们必须能编码为 JSON 并解码回来，字符串和带 `json` 标签的结构体就可以做到。发送函数会收到 worker 或发送方的 `ctx`，因此它可以读取配置和应用的服务（例如 API 令牌）。

当消息类型有 `Validate() error` 方法时（就像 `Message` 那样），Laravel 会在通知构建每条消息时对其调用该方法。这样，服务商会拒绝的消息就会在发送它的代码中以及你的测试中失败，而不是在队列 worker 上失败。请把它用于服务商文档中写明的限制，例如 Discord 的 2,000 个字符。

当发送函数失败时，队列任务会重试，除非该错误有一个返回 true 的 `Permanent() bool` 方法。对于已删除的 webhook 返回的 `404`，`EnsureSuccessful` 返回的错误已经带有这个方法，因此上面的 Discord 渠道无需自己编写任何代码就会停止重试。

当你为包渠道把通知放入队列时，Laravel 会在队列任务中记录渠道的名称（这里是 `"discord"`），这样 worker 就知道该调用哪个渠道的发送函数。一旦你的包投入使用，请保持这个名称不变，这样已经在队列中的任务才能继续运行。

包在其 `Register` 方法中注册它的渠道，之后每个安装了该包的应用都可以通过它发送：

```go
func (p *Package) Register(app *laravel.Registrar) error {
	app.NotificationChannels(Channel)

	return nil
}
```

如果你是在自己的应用内部编写渠道，请把它列在 `bootstrap/app.go` 中应用的选项里（`NotificationChannels: []notification.Channel{discord.Channel}`）。当两个渠道共用同一个名称或同一个消息类型时，应用会启动失败。

<a name="testing"></a>
## 测试

大多数测试应该检查你的代码是否发送了通知，而不是服务商是否投递了它。`notificationtest.Fake` 会记录通知而不实际发送。先构建客户端，再把它传给 `notificationtest.New`，后者会在该客户端的应用中安装这个 fake。fake 仍然会像真实发送那样构建、渲染并验证每条消息，因此模板错误或过长的 Discord 消息都会让测试失败：

```go
package feature_test

import (
	"fmt"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/notificationtest"

	"app/models"
	"app/notifications"
	"app/tests"
)

func TestPayingAnInvoiceNotifiesTheCustomer(t *testing.T) {
	client := tests.New(t)
	sent := notificationtest.New(client)

	customer := models.User{Name: "Taylor", Email: "taylor@laravel.com"}
	if err := model.Create(client.Context(), &customer); err != nil {
		t.Fatal(err)
	}

	invoice := models.Invoice{UserID: customer.ID, Total: 120_000}
	if err := model.Create(client.Context(), &invoice); err != nil {
		t.Fatal(err)
	}

	client.Post(fmt.Sprintf("/invoices/%d/pay", invoice.ID), nil).AssertRedirectBack()

	sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
		return paid.Notification.Invoice.ID == invoice.ID && paid.Mail != nil
	})
}
```

fake 会为每个可通知对象记录一个 `notificationtest.Sent`。它的 `Notification` 字段是原始的通知，`Queued` 字段告诉你它是被放入了队列还是被直接发送。你还可以在它的 `Mail` 字段中检查渲染后的邮件，并用 `Mailable` 取出构建该邮件的 mailable：

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	if !paid.Queued || paid.Mail == nil {
		return false
	}
	email, ok := paid.Mailable[mails.InvoicePaidEmail]()

	return ok &&
		paid.Mail.Subject == fmt.Sprintf("Invoice #%d is paid", invoice.ID) &&
		email.Name == customer.Name
})
```

当可通知对象没有收到邮件时，`Mail` 为 `nil`。对于其他每个渠道，`Message` 返回可通知对象收到的消息，当该渠道被跳过时返回 `false`。例如，上面的 Taylor 没有手机号码，因此没有发送短信。对于有手机号码的客户，可以检查短信：

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	text, ok := paid.Message[sms.Text]()

	return ok && strings.Contains(text.Body, "Thanks!")
})
```

要检查 Slack 或包渠道的消息，同样以该消息的类型调用 `Message`：

```go
sent.AssertSentTo(&team, func(paid notificationtest.Sent[notifications.TeamInvoicePaid]) bool {
	message, ok := paid.Message[slack.Message]()

	return ok && strings.Contains(string(message.Text), fmt.Sprintf("Invoice #%d", invoice.ID))
})

sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	message, ok := paid.Message[discord.Message]()

	return ok && strings.Contains(message.Content, fmt.Sprintf("Invoice #%d", invoice.ID))
})
```

fake 的断言接收通知的类型。`AssertSent` 和 `AssertSentTo` 还接收可选的函数，这些函数会收到每个 `notificationtest.Sent`；当你传入这样的函数时，Go 会从中推断出类型，就像上面的示例那样。不传函数时，请显式写出类型：`sent.AssertSentTo[notifications.InvoicePaid](&customer)`。fake 提供以下断言：

| 方法 | 断言或返回 |
| --- | --- |
| `AssertSent[T](match...)` | 类型为 `T` 的通知至少被发送或入队了一次，并且在你传入 `match` 时与之匹配 |
| `AssertSentTo[T](notifiable, match...)` | 类型为 `T` 的通知被发送或入队给了这个可通知对象，并且在你传入 `match` 时与之匹配 |
| `AssertNotSentTo[T](notifiable)` | 没有类型为 `T` 的通知被发送或入队给这个可通知对象 |
| `AssertSentTimes[T](count)` | 类型为 `T` 的通知恰好到达了 `count` 个可通知对象 |
| `AssertNotSent[T]()` | 没有类型为 `T` 的通知被发送或入队 |
| `AssertNothingSent()` | 没有任何通知被发送或入队 |
| `Sent[T]()` | 按顺序返回每个类型为 `T` 的 `notificationtest.Sent` 及其通知 |

fake 通过地址和路由来区分可通知对象，因此测试自己的 `customer` 能与处理器加载的用户匹配。它会记录入队的通知而不是真的把它放入队列，因此测试不需要 worker；在事务中入队的通知会在事务提交时被记录。请使用 `Queued` 字段来区分已发送和已入队的通知。

当通知 fake 处于激活状态时，通知不会到达[邮件 fake](/go/docs/mail#testing) 或[短信 fake](/go/docs/sms#testing)。没有它时，这些 fake 会把通知消息与你的其他邮件和短信一起记录下来。
