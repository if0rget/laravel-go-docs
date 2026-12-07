# 短信

- [简介](#introduction)
- [配置](#configuration)
    - [Telnyx](#telnyx)
    - [添加发送方](#adding-senders)
- [发送短信](#sending-messages)
    - [手机号码](#phone-numbers)
    - [短信队列](#queueing-messages)
- [测试](#testing)

<a name="introduction"></a>
## 简介

短信可以触达那些没有在看邮箱的用户，因此非常适合用来发送登录验证码和紧急告警。`sms` 包在生产环境中通过 [Telnyx](https://telnyx.com) 发送短信，在开发环境中则把短信写入日志。

当你想通过多个渠道触达用户时，例如就同一张已支付的发票同时发送一封邮件和一条短信，请改为发送[通知](/go/docs/notifications#sms-messages)。通知会使用本页的配置来发送短信。

<a name="configuration"></a>
## 配置

Laravel 从以下环境变量读取短信配置：

| 变量 | 设置项 | 默认值 |
| --- | --- | --- |
| `SMS_SENDER` | 默认发送方 | `log` |
| `SMS_FROM` | 短信发出时使用的号码、短号码或发送方 ID | 无 |
| `SMS_QUEUE_CONNECTION`，`SMS_QUEUE` | [队列中的短信](#queueing-messages)的去向 | 默认的队列连接和队列 |

默认情况下，Laravel 使用 `log` 发送方，因此新应用在你配置 Telnyx 之前绝不会发送真实的短信。它以 `info` 级别记录每个收件人，以 `debug` 级别记录短信文本。要在本地查看短信文本而不必在所有地方开启调试日志，可以调高 `sms` 包的日志级别：

```ini
LOG_LEVEL=info,sms=debug
```

<a name="telnyx"></a>
### Telnyx

在 Telnyx 控制台中创建一个 API 密钥，然后选择 `telnyx` 发送方：

```ini
SMS_SENDER=telnyx
SMS_FROM=+15555550100
TELNYX_KEY=KEY0123
```

Telnyx 需要知道短信从哪个号码发出，因此请设置 `SMS_FROM`、`TELNYX_MESSAGING_PROFILE_ID`，或两者都设置。如果只设置了消息配置（messaging profile），Telnyx 会从该配置的号码池中挑选一个号码。

`Send` 在 Telnyx 接受短信后即返回，但运营商仍有可能拒绝投递。例如，美国运营商会拦截来自未注册 10DLC 的号码的短信。这类失败会体现在 Telnyx 控制台中该短信的状态里，而不会体现在 `Send` 返回的错误中。

<a name="adding-senders"></a>
### 添加发送方

如果你的应用需要第二个 Telnyx 账号或消息配置，例如把值班告警与客户短信分开，请在 `bootstrap/app.go` 中选项的 [`Configure` 函数](/go/docs/configuration#changing-laravels-configuration)里添加一个具名发送方：

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.SMS.Senders = map[string]config.Telnyx{
		"alerts": {
			Key:                env.String("TELNYX_ALERTS_KEY", ""),
			MessagingProfileID: "40017f8e-49bd-4f6a-a7a2-9c1b5d7a2f61",
			From:               "+15555550150",
		},
	}
}
```

发送方的 `From` 号码会在其短信中取代 `SMS_FROM`，为空时则回退到 `SMS_FROM`。[在短信本身上](#sending-messages)设置号码会覆盖这两者。

要通过 `alerts` 发送方发送，请用 `sms.Use` 指定它的名称。它可以与 `Send` 和 `Queue` 配合使用：

```go
err := sms.Use("alerts").To("+15555550123").Send(ctx, "The deploy finished.")
```

<a name="sending-messages"></a>
## 发送短信

要发送一条短信，先把收件人的号码传给 `sms.To`，再把请求和文本传给 `Send`。例如，假设你的应用有一个 `Order` [模型](/go/docs/models)，并且 `users` 表上有一个可能为空的 `phone` 列。下面这个处理器会在订单发货时给客户发短信：

```go
package orders

import (
	"fmt"

	"go.laravel.com/model"
	"go.laravel.com/sms"
	"go.laravel.com/web"

	"app/models"
)

func Ship(r *web.Request) *web.Response {
	order, err := model.FromRoute[models.Order](r, "order")
	if err != nil {
		return web.Fail(err)
	}

	customer, err := model.Find[models.User](r, order.UserID)
	if err != nil {
		return web.Fail(err)
	}

	// 发货...

	if customer.Phone != "" {
		text := fmt.Sprintf("Order #%d has shipped.", order.ID)
		if err := sms.To(customer.Phone).Send(r, text); err != nil {
			return web.Fail(err)
		}
	}

	return web.Back()
}
```

`Send` 会等待服务商接受短信。[命令](/go/docs/console)、任务（job）或监听器则传入它们收到的 `ctx` 来代替 `r`。要从 `SMS_FROM` 以外的号码发送，请在 `Send` 之前调用 `From`：

```go
err := sms.To("+15555550123").From("+15555550199").Send(r, "Your order shipped.")
```

Laravel 会在调用 Telnyx 之前验证收件人和文本，因此无效的号码或空短信会让 `Send` 立即返回错误。短信不会被自动截断：Telnyx 会把长短信拆分成多段并按段计费（GSM 文本每段最多 160 个字符，包含 emoji 或非 GSM 字符时每段最多 70 个字符），因此请保持告警和验证码简短。

<a name="phone-numbers"></a>
### 手机号码

收件人的手机号码必须采用 E.164 格式，以 `+` 开头并带有国家代码，例如 `+15555550123`。`sms.To` 会去除空格、短横线、点和括号等格式字符，因此 `+1 (555) 555-0123` 是有效的。

不带国家代码的号码（例如 `555-0123`）无法通过验证，因为国内号码在不同国家之间存在歧义，所以请在收集用户手机号码时就以 E.164 格式存储。`sms.Normalize` 会返回该格式的号码或一个错误，因此保存用户设置的处理器可以检查号码并告诉用户需要修正什么：

```go
phone, err := sms.Normalize(form.Phone)
if err != nil {
	return web.Invalid(
		"phone",
		"Enter your phone number with its country code, such as +1 555 555 0123.",
	)
}
```

<a name="queueing-messages"></a>
### 短信队列

在请求期间同步发送短信会增加外部网络延迟，并把请求的成功与否和 Telnyx 的可用性绑定在一起。请改为调用 `Queue`，通过[队列 worker](/go/docs/queues#running-the-worker) 投递短信，并在失败时自动重试。在调用 `Queue` 之前，你可以用 `Delay` 延迟投递，或者用 `OnQueue` 选择特定的队列、用 `OnConnection` 选择连接：

```go
err := sms.To("+15555550123").
	Delay(5*time.Minute).
	OnQueue("sms").
	Queue(r, "Your order shipped.")
```

任务会以应用密钥加密的形式保存短信，因此你可以把登录验证码放入队列。和所有任务一样，它会等待当前的[数据库事务](/go/docs/queues#jobs-and-database-transactions)提交，事务回滚则会丢弃它。重试不会给客户发两次短信，因为每次尝试都会向 Telnyx 发送相同的幂等键。

<a name="testing"></a>
## 测试

你肯定不希望测试套件给真实的手机发短信。`smstest.New` 会在测试应用中安装一个 fake，它只记录短信而不实际发送，并且会像真实发送那样检查每条短信，因此无效的号码仍然会让测试失败：

```go
package feature_test

import (
	"fmt"
	"strings"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/sms"
	"go.laravel.com/smstest"

	"app/models"
	"app/tests"
)

func TestCustomersHearWhenTheirOrderShips(t *testing.T) {
	client := tests.New(t)
	texts := smstest.New(client)

	user := models.User{Name: "Taylor", Email: "taylor@laravel.com", Phone: "+15555550123"}
	if err := model.Create(client.Context(), &user); err != nil {
		t.Fatal(err)
	}

	order := models.Order{UserID: user.ID, Total: 2500}
	if err := model.Create(client.Context(), &order); err != nil {
		t.Fatal(err)
	}

	page := fmt.Sprintf("/orders/%d", order.ID)
	client.From(page).Post(page+"/ship", nil).AssertRedirectBack()

	texts.AssertSent(func(message sms.Message) bool {
		return message.To == "+15555550123" && strings.Contains(message.Text, "has shipped")
	})
}
```

这个 fake 把 `Send` 计为已发送，把 `Queue` 计为已入队，并为两者分别提供了断言：

| 方法 | 断言或返回 |
| --- | --- |
| `AssertSent(match)`，`AssertQueued(match)` | 有一条已发送（或已入队）的短信与 `match` 匹配 |
| `AssertSentTimes(count)`，`AssertQueuedTimes(count)` | 恰好发送（或入队）了 `count` 条短信 |
| `AssertNothingSent()` | 没有任何短信被发送或入队 |
| `Sent()`，`Queued()` | 按顺序返回每条已发送（或已入队）的短信 |

`AssertSent` 会向 `match` 传入一个 `sms.Message`，它带有 `To`、`From` 和 `Text` 字段。`AssertQueued` 传入的是 `sms.QueuedMessage`，它还带有 `Sender`、`Connection`、`Queue` 和 `Delay` 字段，因此你可以检查它的任务会去往哪里：

```go
texts.AssertQueued(func(message sms.QueuedMessage) bool {
	return message.Queue == "sms" && message.Delay == 5*time.Minute
})
```
