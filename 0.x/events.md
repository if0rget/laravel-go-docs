# 事件

- [简介](#introduction)
- [定义事件](#defining-events)
- [定义监听器](#defining-listeners)
    - [注册监听器](#registering-listeners)
    - [监听多个事件](#listening-for-several-events)
    - [来自包的监听器](#listeners-from-packages)
- [分发事件](#dispatching-events)
    - [失败](#failures)
    - [在后台分发](#dispatching-in-the-background)
- [队列监听器](#queued-listeners)
    - [队列选项](#queue-options)
    - [任务方法](#job-methods)
    - [监听器防抖](#debouncing-listeners)
- [数据库事务](#database-transactions)
    - [在事务中运行监听器](#running-listeners-in-the-transaction)
- [测试事件](#testing-events)
    - [仅模拟指定事件](#faking-selected-events)
    - [测试监听器](#testing-a-listener)
    - [测试队列监听器](#testing-queued-listeners)

<a name="introduction"></a>
## 简介

事件让你能够解耦应用的各个部分，使单个操作可以触发多个副作用。当顾客下单时，你可能想要通过邮件发送收据、记录一条审计日志，并通知仓库。与其每增加一个步骤就让订单代码膨胀一分，不如分发一个 `OrderPlaced` 事件，让相互独立的监听器对它作出响应。

事件是一个普通的 Go 结构体，监听器是一个接收上下文和事件的函数。你在 `listeners.All` 中列出监听器，代码则通过 `event.Dispatch` 分发事件。模型在被创建、更新或删除时也会分发[模型事件](/go/docs/models#events)，而[广播](/go/docs/broadcasting)让你能够通过 WebSocket 把事件推送到浏览器。

<a name="defining-events"></a>
## 定义事件

事件是一个结构体，保存着它的监听器需要知道的信息。你可以把事件放在一个 `events` 包中：

```go
// events/order_placed.go
package events

type OrderPlaced struct {
	OrderID int64
	Email   string
	Total   int64
}
```

事件不需要任何方法或标签。请把监听器需要的 ID 和值复制到事件中，而不是放入 `*web.Request`，这样当命令或测试分发该事件时，监听器同样可以工作。

<a name="defining-listeners"></a>
## 定义监听器

监听器是一个接收 `context.Context` 和事件并返回 `error` 的函数。新应用把监听器放在 `listeners` 包中。例如，下面这个监听器会把一封 `OrderReceipt` [mailable](/go/docs/mail#writing-mailables) 通过邮件发送给顾客：

```go
// listeners/send_receipt.go
package listeners

import (
	"context"

	"go.laravel.com/mail"

	"app/events"
	"app/mails"
)

func SendReceipt(ctx context.Context, e events.OrderPlaced) error {
	receipt := mails.OrderReceipt{OrderID: e.OrderID}

	return mail.To(mail.Addr(e.Email)).Send(ctx, receipt)
}
```

监听器通过它的 `ctx` 访问应用的其余部分，就像处理器通过 `r` 那样。使用 `ctx` 的查询和模型写入会在你的数据库上执行，`config.From(ctx)` 返回你的配置，[`services.From(ctx)`](/go/docs/services) 返回你自己的服务，比如某个支付服务商的客户端。监听器接收到的是分发事件时所用的上下文，因此在请求期间，[`auth.User`](/go/docs/authentication#retrieving-the-logged-in-user) 会返回已登录的用户。

<a name="registering-listeners"></a>
### 注册监听器

监听器只有在注册之后才会运行。新应用在 `listeners.All` 中列出监听器，`bootstrap.Options` 会把它传给应用。请用 `laravel.Listen` 包裹每个函数，它会从函数的第二个参数获取事件的类型：

```go
// listeners/listeners.go
package listeners

import laravel "go.laravel.com"

var All = []laravel.Listener{
	laravel.Listen(SendReceipt),
	laravel.Listen(RecordAuditEntry),
}
```

一个事件可以有任意数量的监听器。它们会按你列出的顺序依次运行。

<a name="listening-for-several-events"></a>
### 监听多个事件

有时一个监听器应当对多种事件作出响应，比如为用户所做的每一次更改记录一条审计日志。当监听器的事件类型是接口时，该监听器会接收到所有实现了该接口的事件。例如，如果你的每个可审计事件都有一个 `AuditEntry` 方法，那么一个监听器就可以记录所有这些事件：

```go
// listeners/record_audit_entry.go
package listeners

import (
	"context"

	"go.laravel.com/db"
)

type Auditable interface {
	AuditEntry() string
}

func RecordAuditEntry(ctx context.Context, e Auditable) error {
	return db.Table("audit_entries").Insert(ctx, db.Values{"entry": e.AuditEntry()})
}
```

事件类型为 `any` 的监听器会接收到应用分发的每一个事件。

<a name="listeners-from-packages"></a>
### 来自包的监听器

[包](/go/docs/packages)也可以对应用的事件作出响应（例如给每位新用户发送一条名言）。包在其 `Register` 方法中用 `app.Listeners` 注册它的监听器：

```go
func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Listeners(laravel.Listen(q.QuoteOnSignUp))

	return nil
}
```

对于同一个事件，包的监听器会先于应用自己的监听器运行。

<a name="dispatching-events"></a>
## 分发事件

要通知某个事件的监听器，请把该事件连同一个上下文传给 `event.Dispatch`。例如，假设有一个 `Order` [模型](/go/docs/models)，下面这个函数会创建一个订单并分发 `OrderPlaced`：

```go
// store/orders.go
package store

import (
	"context"

	"go.laravel.com/event"
	"go.laravel.com/model"

	"app/events"
	"app/models"
)

func PlaceOrder(ctx context.Context, customer models.User, total int64) (models.Order, error) {
	order := models.Order{UserID: customer.ID, Total: total}
	if err := model.Create(ctx, &order); err != nil {
		return models.Order{}, err
	}

	err := event.Dispatch(ctx, events.OrderPlaced{
		OrderID: order.ID,
		Email:   customer.Email,
		Total:   total,
	})

	return order, err
}
```

`Dispatch` 会依次运行事件的监听器，并在它们全部完成之后返回。处理器用 `r`（它是一个 `context.Context`）调用 `PlaceOrder`，而[命令](/go/docs/console)或任务（job）则传入它们接收到的 `ctx`。

<a name="failures"></a>
### 失败

如果某个监听器返回错误，该事件剩余的监听器就不会运行，`Dispatch` 会返回该错误。把该错误传给 `web.Fail` 的处理器会以[错误响应](/go/docs/errors)进行响应。此时订单已经保存，因此要避免失败的监听器导致请求失败，请用 `laravel.Report` 报告该错误，而不是返回它：

```go
err := event.Dispatch(ctx, events.OrderPlaced{
	OrderID: order.ID,
	Email:   customer.Email,
	Total:   total,
})
if err != nil {
	laravel.Report(ctx, err)
}

return order, nil
```

在[数据库事务](#database-transactions)中，监听器会在事务提交之后运行，因此改由 `db.Transaction` 报告它们的错误。

<a name="dispatching-in-the-background"></a>
### 在后台分发

当调用方不需要等待监听器时（比如某个向分析服务发送 ping 的监听器），请把事件作为[后台工作](/go/docs/context#background-work)来分发。`laravel.Background` 会在一个独立的 goroutine 中运行分发，并立即返回：

```go
placed := events.OrderPlaced{OrderID: order.ID, Email: customer.Email, Total: total}

laravel.Background(ctx, func(ctx context.Context) error {
	return event.Dispatch(ctx, placed)
})
```

在处理器中，请用同样的函数调用 `r.Background`。由于没有人等待这些监听器，Laravel 会[报告](/go/docs/errors#reporting-errors)它们的错误。在[数据库事务](#database-transactions)中，后台工作只会在事务提交之后才开始，而回滚会丢弃它。服务器[关闭](/go/docs/lifecycle#shutting-down)时，会等待后台工作完成，最长等待 `SERVER_SHUTDOWN_TIMEOUT`。

> [!WARNING]
> 后台工作只保存在内存中，并且不会重试，因此崩溃或重启可能导致它丢失。对于必须可靠完成的工作，请使用[队列监听器](#queued-listeners)。

<a name="queued-listeners"></a>
## 队列监听器

当监听器要执行较慢的工作时，比如发送邮件或调用其他服务，请改为在[队列](/go/docs/queues)上运行它。队列会把这项工作保存起来，直到某个 worker 运行它，因此队列监听器由两部分组成：一个[任务](/go/docs/queues#creating-jobs)，它的字段保存着工作所需的内容，它的 `Handle` 方法完成这项工作；以及一个根据事件构建该任务的函数。例如，下面这个队列监听器替换了[定义监听器](#defining-listeners)中的 `SendReceipt` 函数：

```go
// listeners/send_receipt.go
package listeners

import (
	"context"

	"go.laravel.com/mail"

	"app/events"
	"app/mails"
)

type SendReceipt struct {
	OrderID int64
	Email   string
}

func QueueReceipt(e events.OrderPlaced) SendReceipt {
	return SendReceipt{OrderID: e.OrderID, Email: e.Email}
}

func (j SendReceipt) Handle(ctx context.Context) error {
	receipt := mails.OrderReceipt{OrderID: j.OrderID}

	return mail.To(mail.Addr(j.Email)).Send(ctx, receipt)
}
```

用 `laravel.ListenQueued` 注册该监听器，它会从函数的参数获取事件的类型：

```go
var All = []laravel.Listener{
	laravel.ListenQueued(QueueReceipt),
}
```

现在分发 `OrderPlaced` 会推送一个 `SendReceipt` 任务，由[队列 worker](/go/docs/queues#running-the-worker) 来运行该监听器的工作，而该事件的其他监听器仍在分发过程中运行。Laravel 会把每个队列监听器的任务类型添加到队列的任务中，因此你不需要在 `jobs.All` 中列出它。在数据库事务中，该任务只会在事务提交之后才被推送，这与任何[队列任务](/go/docs/queues#jobs-and-database-transactions)一样。

该任务就是一个普通的任务，因此它的 `Handle` 可以对本次运行进行[释放、删除或标记失败](/go/docs/queues#releasing-deleting-and-failing)。队列以 JSON 形式存储任务的字段，因此请像 `QueueReceipt` 那样，把工作所需的 ID 和值从事件中复制出来。任务的字段也可以保存一个[模型](/go/docs/queues#models-in-jobs)，worker 会在 `Handle` 运行之前重新从数据库读取它。如果届时该模型对应的行已被删除，worker 会删除该任务而不运行它，除非任务的选项设置了 `FailWhenMissingModels`。

<a name="queue-options"></a>
### 队列选项

收据邮件可能适合放在 `emails` 队列上，并在邮件服务商宕机时重试几次。请为任务添加一个 `JobOptions` 方法来选择它的队列、尝试次数、退避时间和超时时间，这与[任何任务](/go/docs/queues#job-options)一样：

```go
func (SendReceipt) JobOptions() queue.Options {
	return queue.Options{
		Queue:   "emails",
		Tries:   3,
		Backoff: []time.Duration{time.Minute},
	}
}
```

要把任务推送到另一个连接，或延迟它，请在 `listeners.All` 中注册监听器时调用它的 `Connection` 和 `Delay`：

```go
laravel.ListenQueued(QueueReceipt).Connection("redis").Delay(10 * time.Minute)
```

队列以任务的类型名称（例如 `app/listeners.SendReceipt`）来存储任务。如果某个队列监听器的任务可能仍在等待，在重命名或移动它之前，请为该任务添加一个返回旧名称的 [`JobName`](/go/docs/queues#job-names) 方法。

<a name="job-methods"></a>
### 任务方法

当队列监听器需要的不止是 `Handle` 时，可以为它的任务添加下表中 `Handle` 之下的任意可选方法：

| 方法 | 用途 |
| --- | --- |
| `Handle(ctx) error` | 在 worker 上运行监听器的工作。 |
| `Failed(ctx, err) error` | 在任务[彻底失败](/go/docs/queues#handling-failures)时进行清理。 |
| `ShouldQueue() bool` | 返回 `false` 时，跳过为该事件推送任务。 |
| `JobOptions() queue.Options` | 选择任务的队列、尝试次数、退避时间、超时时间和[防抖](#debouncing-listeners)。 |
| `Middleware() []queue.Middleware` | 返回包裹 `Handle` 的[任务中间件](/go/docs/queues#job-middleware)。 |
| `DebounceID() string` | 为[防抖](#debouncing-listeners)的运行分组。 |

例如，下面这个监听器会为 50 美元及以上的订单奖励一张礼品卡（`Total` 以美分为单位），并在每次尝试都失败时记录一条警告日志：

```go
// listeners/reward_gift_card.go
package listeners

import (
	"context"
	"log/slog"

	"go.laravel.com/model"
	"go.laravel.com/queue"

	"app/events"
	"app/models"
)

type RewardGiftCard struct {
	OrderID int64
	Total   int64
}

func QueueGiftCard(e events.OrderPlaced) RewardGiftCard {
	return RewardGiftCard{OrderID: e.OrderID, Total: e.Total}
}

func (j RewardGiftCard) ShouldQueue() bool {
	return j.Total >= 5000
}

func (RewardGiftCard) JobOptions() queue.Options {
	return queue.Options{Queue: "rewards", Tries: 3}
}

func (j RewardGiftCard) Handle(ctx context.Context) error {
	return model.Create(ctx, &models.GiftCard{OrderID: j.OrderID, Amount: 500})
}

func (j RewardGiftCard) Failed(ctx context.Context, err error) error {
	slog.WarnContext(ctx, "Couldn't reward a gift card.", "order", j.OrderID, "error", err)

	return nil
}
```

`ShouldQueue` 在任务被推送之前运行，因此被跳过的事件永远不会到达队列。

<a name="debouncing-listeners"></a>
### 监听器防抖

当某个事件在短时间内反复触发时，你可能只想处理最后一次。例如，用户在一分钟内保存了五次个人资料，应当只收到一封确认邮件，而不是五封。请监听 [`model.Updated[models.User]`](/go/docs/models#events) 事件，并为任务添加一个 `DebounceFor` 选项和一个为相关事件分组的 `DebounceID` 方法：

```go
// listeners/send_profile_updated_email.go
package listeners

import (
	"context"
	"strconv"
	"time"

	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/queue"

	"app/mails"
	"app/models"
)

type SendProfileUpdatedEmail struct {
	User models.User `queue:"model"`
}

func QueueProfileUpdatedEmail(e model.Updated[models.User]) SendProfileUpdatedEmail {
	return SendProfileUpdatedEmail{User: e.Model}
}

func (SendProfileUpdatedEmail) JobOptions() queue.Options {
	return queue.Options{DebounceFor: time.Minute}
}

func (j SendProfileUpdatedEmail) DebounceID() string {
	return strconv.FormatInt(j.User.ID, 10)
}

func (j SendProfileUpdatedEmail) Handle(ctx context.Context) error {
	return mail.To(j.User).Send(ctx, mails.ProfileUpdated{User: j.User})
}
```

现在每位用户会在最后一次更新的一分钟之后收到一封邮件。如果没有 `DebounceID`，每个 `SendProfileUpdatedEmail` 任务都会替换它之前的任务，而且是跨所有用户的。要确保用户持续保存时邮件仍能发出，请用 `MaxWait` 为等待时间设置上限：`queue.Options{DebounceFor: time.Minute, MaxWait: 5 * time.Minute}`。

队列在你的默认[缓存](/go/docs/cache)存储中跟踪防抖任务，因此请使用所有服务器共享的存储，比如 `database` 或 `redis`。要进一步了解防抖选项，请查阅队列指南中关于[防抖任务](/go/docs/queues#debounced-jobs)的章节。

<a name="database-transactions"></a>
## 数据库事务

在[数据库事务](/go/docs/database#transactions)中分发的事件会等到最外层事务提交之后才运行其监听器。如果事务回滚，Laravel 会丢弃待处理的事件，因此监听器永远不会发送收据或读取从未保存过的行。在事务之外，`Dispatch` 会立即运行监听器。[任务](/go/docs/queues#jobs-and-database-transactions)和[广播](/go/docs/broadcasting#delivery-and-transactions)同样会等待事务提交。

例如，下面这个版本的 `PlaceOrder` 会把订单及其支付记录一起保存，并且只在二者都提交之后才分发 `OrderPlaced`：

```go
// store/orders.go
package store

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/event"
	"go.laravel.com/model"

	"app/events"
	"app/models"
)

func PlaceOrder(ctx context.Context, customer models.User, total int64) (models.Order, error) {
	order := models.Order{UserID: customer.ID, Total: total}
	err := db.Transaction(ctx, func(ctx context.Context) error {
		if err := model.Create(ctx, &order); err != nil {
			return err
		}

		payment := models.Payment{OrderID: order.ID, Amount: total}
		if err := model.Create(ctx, &payment); err != nil {
			return err
		}

		return event.Dispatch(ctx, events.OrderPlaced{
			OrderID: order.ID,
			Email:   customer.Email,
			Total:   total,
		})
	})

	return order, err
}
```

在事务内部，`Dispatch` 会立即返回 `nil`，并把事件保留到提交时。如果被保留的监听器在提交之后失败，此时订单已经保存，因此 `db.Transaction` 会[报告](/go/docs/errors#reporting-and-carrying-on)该监听器的错误并返回 `nil`。要进一步了解等待提交的工作，请查阅数据库指南中关于[提交后工作](/go/docs/database#after-commit-work)的章节。

请使用 `db.Transaction` 传给其函数的 `ctx` 进行分发。来自该函数之外的上下文（比如处理器的 `r`）不在事务中，因此用它分发会在提交之前立即运行监听器。

<a name="running-listeners-in-the-transaction"></a>
### 在事务中运行监听器

有些监听器必须参与到事务本身当中，比如预留库存的监听器，它应当与订单一同成功或回滚。请用 `laravel.ListenAtDispatch` 注册这些监听器，这样它们会在你分发事件时立即运行，而不是等待提交：

```go
// listeners/reserve_stock.go
package listeners

import (
	"context"

	"go.laravel.com/model"

	"app/events"
	"app/models"
)

func ReserveStock(ctx context.Context, e events.OrderPlaced) error {
	return model.Create(ctx, &models.Reservation{OrderID: e.OrderID})
}
```

```go
var All = []laravel.Listener{
	laravel.ListenAtDispatch(ReserveStock),
	laravel.ListenQueued(QueueReceipt),
}
```

该监听器接收到的是分发时的 `ctx`，它处于事务之中，因此监听器的写入会随订单一同提交或回滚。它的错误会让 `Dispatch` 失败，而从事务的函数中返回该错误会回滚事务。该事件的其他监听器仍会等待提交。请让这些监听器保持快速，因为在它们运行期间，事务会一直持有其行锁。

有些事件整体上就属于事务内部，比如一个 `StockReserved` 事件，它的每个监听器写入的行都必须随订单一同回滚。要在分发时运行某个事件的所有监听器（包括用 `laravel.Listen` 注册的监听器），请为该事件添加一个返回 `true` 的 `AtDispatch` 方法：

```go
type StockReserved struct {
	OrderID int64
}

func (StockReserved) AtDispatch() bool {
	return true
}
```

<a name="testing-events"></a>
## 测试事件

测试会分发事件的代码时，你通常想检查它是否分发了正确的事件，并单独测试监听器。`eventtest.New` 会在测试的应用中安装一个 fake，它会记录被分发的事件，而不运行它们的监听器。把测试客户端传给它，然后对它返回的 fake 进行断言：

```go
// tests/feature/orders_test.go
package feature_test

import (
	"testing"

	"go.laravel.com/eventtest"

	"app/database/factories"
	"app/events"
	"app/tests"
)

func TestPlacingAnOrderDispatchesAnEvent(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	dispatched := eventtest.New(client)

	client.ActingAs(&user).
		PostJSON("/api/orders", map[string]any{"total": 2500}).
		AssertCreated()

	dispatched.AssertDispatched[events.OrderPlaced]()

	dispatched.AssertDispatched(func(e events.OrderPlaced) bool {
		return e.Email == user.Email && e.Total == 2500
	})

	dispatched.AssertDispatchedTimes[events.OrderPlaced](1)
}
```

你还可以调用 `AssertNotDispatched`（它接收一个类型或一个匹配函数）以及 `AssertNothingDispatched()`。要直接检查已记录的事件，`dispatched.Dispatched[events.OrderPlaced]()` 会按分发顺序返回它们。

该 fake 也会记录模型事件，包括工厂创建用户时产生的 `model.Created[models.User]` 事件。请像上面的测试那样，在安装 fake 之前创建测试所需的行，这样 fake 就只会记录请求所分发的事件。每个测试都用 `tests.New` 构建自己的应用，因此并行运行的测试永远不会看到彼此的事件。

<a name="faking-selected-events"></a>
### 仅模拟指定事件

要只模拟特定的事件，而让其他所有事件照常运行其监听器，请用 `eventtest.Only` 指定它们：

```go
dispatched := eventtest.New(client,
	eventtest.Only(events.OrderPlaced{}, events.OrderCancelled{}),
)
```

要模拟除特定事件之外的所有事件，请使用 `eventtest.Except`（`eventtest.New(client, eventtest.Except(events.OrderShipped{}))`）。

<a name="testing-a-listener"></a>
### 测试监听器

要测试单个监听器而不运行同一事件的其他监听器，请用 `client.Context()` 和一个事件来调用该监听器。该上下文携带着被测应用，因此监听器的查询会在测试的数据库上执行，并且你安装在客户端上的 fake（比如[邮件 fake](/go/docs/mail#testing)）对该监听器同样生效：

```go
func TestReservingStock(t *testing.T) {
	client := tests.New(t)

	if err := listeners.ReserveStock(client.Context(), events.OrderPlaced{OrderID: 42}); err != nil {
		t.Fatal(err)
	}

	client.AssertDatabaseHas("reservations", db.Values{"order_id": 42})
}
```

使用 [`RefreshDatabase`](/go/docs/testing#refreshing-the-database) 时，等待提交的监听器仍会在应用自己的事务提交之后运行，尽管测试随后会回滚所有内容。

<a name="testing-queued-listeners"></a>
### 测试队列监听器

队列监听器会推送一个任务。要验证分发某个事件确实把监听器的任务入队了，请使用[队列 fake](/go/docs/queues#faking-the-queue)：

```go
func TestPlacingAnOrderQueuesTheReceipt(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	queued := queuetest.New(client)

	client.ActingAs(&user).
		PostJSON("/api/orders", map[string]any{"total": 2500}).
		AssertCreated()

	queued.AssertPushed(func(job queuetest.Job[listeners.SendReceipt]) bool {
		return job.Job.Email == user.Email && job.Queue == "emails"
	})
}
```

由于事件 fake 会让监听器完全不运行，当两个 fake 都安装时，不会有任何内容到达队列。测试队列监听器时，请单独使用队列 fake。

要测试任务的工作（例如一次释放或一次失败），请用你的函数构建该任务，并用 [`client.Attempt`](/go/docs/queues#testing-a-job) 运行一次尝试：

```go
job := listeners.QueueReceipt(events.OrderPlaced{
	OrderID: 42,
	Email:   "taylor@example.com",
	Total:   2500,
})

client.Attempt(job).AssertSucceeded()
```
