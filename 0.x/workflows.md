# 工作流

- [简介](#introduction)
    - [运行如何推进](#how-a-run-advances)
- [设置](#setup)
    - [工作流数据表](#the-workflow-tables)
    - [选择存储](#choosing-a-store)
- [定义工作流](#defining-workflows)
- [启动运行](#starting-runs)
    - [只启动一次运行](#starting-a-run-once)
    - [属性](#attributes)
    - [删除运行的数据](#deleting-a-runs-data)
- [步骤](#steps)
    - [重试与超时](#retries-and-timeouts)
    - [步骤的永久失败](#permanent-step-failures)
    - [并行步骤](#parallel-steps)
- [`Handle` 的规则](#rules-for-handle)
    - [在有运行尚未结束时修改工作流](#changing-a-workflow-with-runs-in-flight)
- [休眠](#sleeping)
- [等待与恢复](#waiting-and-resuming)
    - [提前到达的恢复](#early-resumes)
    - [带类型的令牌](#typed-tokens)
    - [恢复 URL](#resume-urls)
    - [收件箱](#inboxes)
- [查看与取消运行](#inspecting-and-cancelling-runs)
    - [命令](#commands)
- [事件](#events)
- [编写存储](#writing-a-store)
- [测试](#testing)
    - [模拟启动](#faking-starts)
    - [在测试中运行工作流](#running-a-workflow-in-a-test)
    - [测试等待与恢复](#testing-waits-and-resumes)

<a name="introduction"></a>
## 简介

应用中的有些流程会持续数天，而不是几秒。比如新用户引导：先发送一封欢迎邮件，等待三天，如果用户还没有创建项目，再发送入门提示。如果只用[队列任务](/go/docs/queues)来实现这个流程，你就得把多个延迟任务串联起来，用状态列跟踪进度，还要定期清查那些中途卡住的用户。

工作流让你把整个流程写成一个 Go 方法。Laravel 会让每个步骤只执行一次，保存它的返回值，并让这次运行（run）跨越休眠、webhook、部署和 worker 重启持续下去：

```go
// workflows/onboard_user.go
package workflows

import (
	"context"
	"time"

	"go.laravel.com/workflow"
)

type OnboardUser struct {
	UserID int64 `json:"user_id"`
}

func (o OnboardUser) Handle(run *workflow.Run) error {
	if err := run.Do("send welcome email", o.sendWelcomeEmail); err != nil {
		return err
	}
	if err := run.Sleep(3 * 24 * time.Hour); err != nil {
		return err
	}
	projects, err := run.Step("count projects", o.countProjects)
	if err != nil || projects > 0 {
		return err
	}

	return run.Do("send tips", o.sendTips)
}

func (o OnboardUser) sendWelcomeEmail(ctx context.Context) error {
	// 发送欢迎邮件...
	return nil
}

func (o OnboardUser) countProjects(ctx context.Context) (int, error) {
	// 统计用户的项目数...
	return 0, nil
}

func (o OnboardUser) sendTips(ctx context.Context) error {
	// 发送提示...
	return nil
}
```

<a name="how-a-run-advances"></a>
### 运行如何推进

工作流运行在你现有的队列 worker 和连接之上，因此不需要部署任何新东西。运行的每一次推进都是一个队列任务。worker 会从头调用 `Handle`，对每个已经执行过的步骤直接返回记录下来的结果，然后执行第一个尚未执行的步骤。

当运行到达一次休眠、一次等待或某个步骤的重试退避时，它会挂起。此时该操作不会返回，worker 结束当前任务，Laravel 则会把下一次推进排入队列，等到这次运行有事可做时再执行。工作流休眠期间没有任何 worker 空等，所以一次等待两周的运行在此期间不占用任何资源。

<a name="setup"></a>
## 设置

工作流需要一个[队列 worker](/go/docs/queues#running-the-worker)，并且所在的连接要支持延迟任务（`database`、`redis` 或 `sqs`）。

worker 推进一次运行时，Laravel 会按名称查找它所属的工作流，因此你需要向应用注册每种工作流类型的一个值。创建 `workflows/workflows.go`，在其中列出你的工作流：

```go
// workflows/workflows.go
package workflows

var All = []any{
	OnboardUser{},
	ApproveExpense{},
}
```

然后在 `bootstrap/app.go` 中把这个列表传给应用：

```go
return laravel.Options{
	// ...
	Jobs:      jobs.All,
	Workflows: workflows.All,
}
```

<a name="the-workflow-tables"></a>
### 工作流数据表

`database` 工作流存储会把运行保存在默认数据库连接的五张表中。新应用没有这些表，所以在启动工作流之前，先在一个[迁移](/go/docs/migrations)中用 `workflow.CreateTables` 创建它们：

```go
// database/migrations/2026_01_01_000000_create_workflow_tables.go
package migrations

import (
	"context"

	"go.laravel.com/workflow"
)

func createWorkflowTables(ctx context.Context) error {
	return workflow.CreateTables(ctx)
}
```

`workflow.CreateTables` 会创建 `workflow_runs`、`workflow_steps`、`workflow_waits`、`workflow_resumes` 和 `workflow_attributes` 及其索引。把这个迁移加入 `migrations.All`，然后运行 `laravel migrate`。如果想把这些表放在另一个数据库连接上，把 `DB_WORKFLOW_CONNECTION` 设置为该连接的名称即可。

<a name="choosing-a-store"></a>
### 选择存储

默认情况下，Laravel 把工作流运行保存在 `database` 存储中，并在测试中切换到 `memory` 存储，因此你的工作流测试不需要任何数据表。设置 `WORKFLOW_STORE` 可以选择其他存储。`memory` 存储会在进程退出时丢失所有运行，所以绝不要在生产环境中使用它。

在 `bootstrap/app.go` 的 `Register` 选项中按名称注册一个[你自己编写的存储](#writing-a-store)，然后用 `WORKFLOW_STORE=dynamodb` 选中它：

```go
return laravel.Options{
	// ...
	Workflows: workflows.All,
	Register: func(app *laravel.Registrar) error {
		app.WorkflowStore("dynamodb", dynamo.NewStore(
			app.Env().String("DYNAMO_WORKFLOWS_TABLE", "workflows"),
		))

		return nil
	},
}
```

由于存储是由 `WORKFLOW_STORE` 决定的，你的测试仍会使用测试环境为你选好的 `memory` 存储。[包](/go/docs/packages)也用同样的方式注册存储：在它的 `Register` 方法中调用 `app.WorkflowStore`。

<a name="defining-workflows"></a>
## 定义工作流

和[任务（job）](/go/docs/queues#creating-jobs)一样，工作流是一个结构体，它的字段就是输入，由 `Handle` 方法完成具体工作。把每个工作流放在 `workflows` 目录下各自的文件中，并在 `workflows.All` 中注册它的一个值。

`Handle` 接收 `*workflow.Run`，它的方法就是工作流的持久化操作：步骤、休眠和等待。`Handle` 返回一个错误，或者一个值加一个错误。返回的值是这次运行的输出，[`workflow.Find`](#inspecting-and-cancelling-runs) 和 `workflow:show` 会显示它。返回错误则会让运行失败。

Laravel 在运行启动时把工作流的字段编码为 JSON，并在每次推进时解码，因此要给字段加上 `json` 标签，并且只存放 ID 这类简单数据。在步骤内部，通过步骤的 `ctx` 读取你的服务和数据库，例如 `services.From(ctx)`。下面是一个完整的工作流文件：它为订单扣款、用邮件发送收据，并把收据作为运行的输出返回：

```go
// workflows/checkout.go
package workflows

import (
	"context"

	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/workflow"

	"app/mails"
	"app/models"
	"app/services"
)

type Receipt struct {
	ChargeID string `json:"charge_id"`
}

type Checkout struct {
	OrderID int64 `json:"order_id"`
}

func (c Checkout) Handle(run *workflow.Run) (Receipt, error) {
	receipt, err := run.Step("charge card", c.chargeCard)
	if err != nil {
		return Receipt{}, err
	}

	if err := run.Do("send receipt", c.sendReceipt(receipt)); err != nil {
		return Receipt{}, err
	}

	return receipt, nil
}

func (c Checkout) chargeCard(ctx context.Context) (Receipt, error) {
	order, err := model.Find[models.Order](ctx, c.OrderID)
	if err != nil {
		return Receipt{}, err
	}

	chargeID, err := services.From(ctx).Billing.Charge(ctx, order)
	if err != nil {
		return Receipt{}, err
	}

	return Receipt{ChargeID: chargeID}, nil
}

func (c Checkout) sendReceipt(receipt Receipt) func(context.Context) error {
	return func(ctx context.Context) error {
		order, err := model.Find[models.Order](ctx, c.OrderID)
		if err != nil {
			return err
		}

		return mail.To(mail.Addr(order.Email)).Send(ctx, mails.OrderReceipt{
			Order:    order,
			ChargeID: receipt.ChargeID,
		})
	}
}
```

Laravel 用工作流的包路径和类型为它命名（例如 `app/workflows.Checkout`），并把这个名称随每次运行一起保存。重命名或移动该类型会让它的运行留下一个再也无人响应的名称，所以如果某个工作流将来可能被移动，就给它加一个 `WorkflowName` 方法。如果想把某个工作流的任务发送到它专属的队列，再加一个 `WorkflowOptions` 方法：

```go
func (Checkout) WorkflowName() string {
	return "orders.checkout"
}

func (Checkout) WorkflowOptions() workflow.Options {
	return workflow.Options{Queue: "workflows"}
}
```

工作流还可以有一个 `Failed` 方法，Laravel 会在运行彻底失败后调用它一次，例如把订单标记为失败，好让你的客服团队看到：

```go
func (c Checkout) Failed(ctx context.Context, err error) error {
	_, updateErr := db.Table("orders").
		WhereEq("id", c.OrderID).
		Update(ctx, db.Values{"status": "failed"})

	return updateErr
}
```

`Failed` 返回的错误会被 Laravel 报告给你的[错误上报](/go/docs/errors)。如果想对所有失败的运行做出响应，而不只是某一个工作流的，可以监听 [`workflow.RunFailed`](#events)。

<a name="starting-runs"></a>
## 启动运行

要启动一次运行，把工作流传给 `workflow.Start`，就像分发任务一样。`Start` 会保存这次运行，把它的第一次推进排入队列，并返回运行的 ID：

```go
package registration

import (
	"go.laravel.com/web"
	"go.laravel.com/workflow"

	"app/models"
	"app/workflows"
)

func Store(r *web.Request) *web.Response {
	user := models.CurrentUser(r)
	if _, err := workflow.Start(r, workflows.OnboardUser{UserID: user.ID}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/dashboard")
}
```

你可以把运行的任务发送到指定的队列连接或队列，也可以延迟运行的启动时间。启动时选定的连接和队列在运行的整个生命周期内都有效：

```go
id, err := workflow.OnConnection("redis").
	OnQueue("workflows").
	Delay(time.Hour).
	Start(r, workflows.OnboardUser{UserID: user.ID})
```

要在指定时间启动运行，比如团队试用期结束时，使用 `DelayUntil`：

```go
id, err := workflow.DelayUntil(team.TrialEndsAt).
	Start(r, workflows.ConvertTrial{TeamID: team.ID})
```

在 `db.Transaction` 内启动的运行会等待事务提交，如果事务回滚则根本不会启动，这与[分发任务](/go/docs/queues#jobs-and-database-transactions)的行为一致。Laravel 还会保留请求的[上下文值](/go/docs/context#adding-to-the-context)（比如当前租户），并在运行的每次推进时恢复它们。

<a name="starting-a-run-once"></a>
### 只启动一次运行

表单被提交两次，或者 webhook 被投递两次，都可能让同一个工作流启动两次。要避免出现第二次运行，用 `workflow.StartOnce` 加一个键来启动。如果已有一次未结束的运行持有这个键，`StartOnce` 不会保存任何东西，而是返回那次运行：

```go
func Submit(r *web.Request) *web.Response {
	expenseID, err := r.PathInt("expense")
	if err != nil {
		return web.Abort(http.StatusNotFound)
	}
	key := fmt.Sprintf("expenses.%d", expenseID)

	started, err := workflow.StartOnce(r, key, workflows.ApproveExpense{ExpenseID: expenseID})
	if err != nil {
		return web.Fail(err)
	}
	if started.Outcome == workflow.StartedExisting {
		slog.InfoContext(r, "The expense is already waiting for approval.", "run", started.ID)
	}

	return web.Redirect("/expenses")
}
```

`started.Outcome` 是 `workflow.StartedNew` 或 `workflow.StartedExisting`，`started.ID` 则是新运行的 ID，或者持有该键的那次运行的 ID。运行在完成、失败或被取消后就会释放它的键，所以一笔报销被拒绝后再次提交，会启动一次新的运行。在 `db.Transaction` 内，`StartOnce` 返回 `workflow.StartedOnCommit`，并在事务提交时检查这个键。

<a name="attributes"></a>
### 属性

属性是附加在运行上的简短标签，比如它所属的租户或当前所处的阶段。你可以用 `workflow:list --attribute` 按属性筛选运行，并在 `workflow:show` 和 `RunInfo.Attributes` 中读取它们。要在运行启动时为它设置属性，使用 `workflow.Attribute`：

```go
id, err := workflow.Attribute("tenant", "acme").
	Attribute("plan", "pro").
	Start(r, workflows.OnboardUser{UserID: user.ID})
```

你也可以随着运行的进展修改它的属性，这样负责运维应用的人不必查看步骤就能知道一次运行处于哪个阶段。再次设置某个属性会替换它的值：

```go
if _, err := run.Step("charge card", c.chargeCard); err != nil {
	return err
}
run.SetAttribute("phase", "shipping")
```

每当一次推进因休眠、等待、完成或失败而结束时，Laravel 都会保存属性。属性值要保持简短，并且不要包含敏感数据，因为只要你保留这次运行，它们就会一直跟着它。

<a name="deleting-a-runs-data"></a>
### 删除运行的数据

在 `workflow:prune` 删除运行之前，运行会一直保留它的输入、各步骤的输出以及它自己的输出。对于处理敏感数据（比如银行账户信息）的工作流，用 `PurgeWhenFinished` 启动运行，这样运行一旦完成、失败或被取消，这些数据就会立即被删除：

```go
id, err := workflow.PurgeWhenFinished().
	Start(r, workflows.VerifyBankAccount{AccountID: account.ID})
```

运行会保留它的 ID、状态、属性以及各步骤的名称和时间，所以 `workflow:list` 和 `workflow:show` 仍然会显示它，只是输入的位置显示为 `<data deleted>`。它的 `RunInfo.Purged` 为 `true`，`Output` 为空，所以如果需要某些输出，请在步骤内部自行保存。已清除数据的失败运行无法重试。

<a name="steps"></a>
## 步骤

`run.Step` 会把一个函数执行一次，并把它的返回值保存在步骤的名称之下。在之后的推进中，`Step` 直接返回保存的值，不会再次调用该函数。这个函数接收一个它自己的 `ctx`，返回一个值和一个错误，因此它可以是工作流的方法，也可以是内联函数：

```go
receipt, err := run.Step("charge card", c.chargeCard)
if err != nil {
	return err
}

total, err := run.Step("total the order", func(ctx context.Context) (int64, error) {
	order, err := model.Find[models.Order](ctx, c.OrderID)
	if err != nil {
		return 0, err
	}

	return order.Total, nil
})
```

这个值在每次推进时（包括第一次）都会经过 JSON，所以要返回一个经得起 JSON 编码再解码的类型，比如带 `json` 标签的结构体。对于只返回错误的步骤，使用 `run.Do`：

```go
if err := run.Do("send receipt", c.sendReceipt(receipt)); err != nil {
	return err
}
```

步骤名称用于在多次推进之间标识已保存的结果，会显示在 `workflow:show` 中，测试也可以借助它替换步骤的输出。每个名称在一次运行内必须唯一，所以在循环中调用步骤时，要在名称里带上索引或键：

```go
for _, day := range []int{1, 3, 7} {
	if err := run.Sleep(time.Duration(day) * 24 * time.Hour); err != nil {
		return err
	}
	if err := run.Do(fmt.Sprintf("send reminder %d", day), o.sendReminder(day)); err != nil {
		return err
	}
}
```

<a name="retries-and-timeouts"></a>
### 重试与超时

默认情况下，Laravel 对失败的步骤最多尝试三次。第二次尝试前等待 10 秒，第三次尝试前等待一分钟，panic 也算作一次失败的尝试。你可以修改步骤的尝试次数、退避时间，以及单次尝试最长可以运行多久：

```go
receipt, err := run.Step("charge card", c.chargeCard,
	workflow.Tries(5),
	workflow.Backoff(10*time.Second, time.Minute, 10*time.Minute),
	workflow.Timeout(30*time.Second),
)
```

每次退避期间运行都会挂起，所以等待时不会占用任何 worker。当退避列表中的等待时间用完后，会重复使用最后一个。超过超时时间的尝试会失败，它的 `ctx` 也随之结束。

有些服务会告诉你何时重试，比如某个 API 的 `429` 响应带有 `Retry-After` 响应头。要按这个时长等待而不使用步骤的退避时间，通过 `workflow.RetryAfter` 返回错误，或者用 `workflow.RetryAt` 指定一个时间点。这次尝试仍然计入步骤的尝试次数：

```go
func (s SyncContacts) syncContacts(ctx context.Context) error {
	res, err := httpclient.Post(ctx, "https://crm.example.com/contacts/sync")
	if err != nil {
		return err
	}
	if wait, ok := res.RetryAfter(ctx); ok {
		return workflow.RetryAfter(wait, errors.New("the CRM is busy"))
	}

	return res.EnsureSuccessful()
}
```

`res.RetryAfter` 只会对带有 `Retry-After` 响应头的 `429` 或 `503` 响应报告等待时间。其他任何失败的响应都会通过 `EnsureSuccessful` 让这次尝试失败，步骤会在退避之后再次尝试。

如果 worker 在步骤的工作已经完成、但 Laravel 还没保存结果时崩溃，这个步骤会再执行一次，所以要让你的步骤可以安全地重复执行。在步骤内部，`workflow.CurrentStep(ctx)` 返回正在进行的这次尝试。它的 `Key` 由运行的 ID 和步骤的名称组合而成，在多次尝试之间保持不变，因此你可以把它作为幂等键传给支付服务商，避免重试时重复扣款：

```go
func (c Checkout) chargeCard(ctx context.Context) (Receipt, error) {
	res, err := httpclient.Header("Idempotency-Key", workflow.CurrentStep(ctx).Key).
		JSON(map[string]int64{"order_id": c.OrderID}).
		EnsureSuccessful().
		Post(ctx, "https://payments.example.com/charges")
	if err != nil {
		return Receipt{}, err
	}

	return res.JSON[Receipt]()
}
```

`CurrentStep(ctx).Number` 是这次尝试的序号，从 1 开始，你可以检查它，让步骤在最后一次尝试时采取不同的做法。

<a name="permanent-step-failures"></a>
### 步骤的永久失败

有些错误再试一次也不会消失，比如银行拒绝了一张卡。要让步骤立即失败，通过 `workflow.Fatal` 返回错误：

```go
receipt, err := gateway.Charge(ctx, c.OrderID)
if errors.Is(err, gateway.ErrDeclined) {
	return Receipt{}, workflow.Fatal(err)
}
```

当步骤用完尝试次数或返回了 `Fatal` 错误时，`Step` 会返回一个 `*workflow.StepFailedError`，其中包含步骤的名称和它的最后一个错误。从 `Handle` 中返回它会让运行失败。在之后的每次推进中，这个步骤都会返回同样的错误，所以检查该错误的代码每次都会走同一个分支。

这让你可以用普通的 Go 代码编写补偿步骤。例如，一个旅行预订工作流可以在预订酒店失败时取消航班：

```go
flight, err := run.Step("book flight", t.bookFlight)
if err != nil {
	return err
}
if _, err := run.Step("book hotel", t.bookHotel); err != nil {
	if cancelErr := run.Do("cancel flight", t.cancelFlight(flight)); cancelErr != nil {
		return cancelErr
	}

	return err
}
```

`"cancel flight"` 是一个普通步骤，所以 Laravel 会像对待 `"book flight"` 和 `"book hotel"` 一样重试它并保存它的结果。

<a name="parallel-steps"></a>
### 并行步骤

`run.Go` 会在一个独立的 goroutine 中执行步骤，因此多个步骤可以在当前 worker 上同时执行。它返回一个任务，任务的 `Wait` 返回该步骤的返回值：

```go
projects := run.Go("count projects", o.countProjects)
teammates := run.Go("count teammates", o.countTeammates)

p, err := projects.Wait()
if err != nil {
	return err
}
t, err := teammates.Wait()
if err != nil {
	return err
}
```

在进行下一个操作之前，要等待每一个任务。当某个任务的步骤必须等待重试时，运行会在其他任务完成后挂起，它们的结果会保留到下一次推进。

要把工作分散到多个队列 worker 上并等待全部完成，可以在一个步骤内分发一个[任务批次](/go/docs/queues#job-batches)，然后等待一个由该批次的 `Then` 回调来[恢复](#waiting-and-resuming)的令牌。Laravel 会把这个回调作为队列任务执行，所以要把它的类型列入 `jobs.All`：

```go
// jobs/import_finished.go
type ImportFinished struct {
	Token workflow.Token[bool] `json:"token"`
}

func (c ImportFinished) Then(ctx context.Context, batch *queue.Batch) error {
	_, err := workflow.Resume(ctx, c.Token, true)

	return err
}
```

```go
func (i ImportContacts) Handle(run *workflow.Run) error {
	token := workflow.Token[bool](fmt.Sprintf("imports.%d.done", i.ImportID))

	if err := run.Do("dispatch batch", func(ctx context.Context) error {
		chunks := make([]jobs.ImportCSV, len(i.Chunks))
		for n, rows := range i.Chunks {
			chunks[n] = jobs.ImportCSV{Rows: rows}
		}
		_, err := queue.NewBatch(chunks).
			Then(jobs.ImportFinished{Token: token}).
			Dispatch(ctx)

		return err
	}); err != nil {
		return err
	}
	if _, err := run.WaitFor(token); err != nil {
		return err
	}

	return run.Do("mark import complete", i.markComplete)
}
```

<a name="rules-for-handle"></a>
## `Handle` 的规则

`Handle` 在每次推进时都从头执行，所以它每次到达同一个位置时必须走同样的路径。Laravel 会检查它能检查的部分，并用一个指明所违反规则的错误让运行失败：

- **所有 I/O 都放在步骤内完成。** 步骤之外的查询或 HTTP 调用在下一次推进时可能返回不同的结果。
- **只根据工作流的字段以及步骤、休眠和等待的返回值来分支。** 读取时间和随机值要放在步骤内。`run.ID()` 和 `run.StartedAt()` 在每次推进时返回相同的值，所以你可以在任何地方使用它们。
- **给每个步骤和休眠各自起一个名称，每个令牌只等待一次。** 重复使用步骤的名称或等待的令牌会让运行失败，通过两个收件箱读取同一个令牌的收件箱也一样。
- **只通过 `run.Go` 在 goroutine 中执行步骤，并且在休眠或生成令牌之前等待每一个任务。** 在还有任务未完成时进行未命名的休眠或调用 `run.NewToken` 会让运行失败，因为它的编号在下一次推进时可能发生变化。

当某个操作挂起运行时，它不会返回，它之后的代码在这次推进中也不会执行。`Handle` 中的 defer 函数仍然会执行，所以不要把只应发生一次的工作（比如发送邮件）放进 defer。

<a name="changing-a-workflow-with-runs-in-flight"></a>
### 在有运行尚未结束时修改工作流

工作流会休眠和等待好几天，所以你经常会在某个工作流还有运行尚未结束时部署对它的修改。当休眠中的运行醒来时，worker 会执行你新的 `Handle`，并按名称把每个步骤与这次运行已保存的步骤对应起来。添加和删除步骤是安全的，但重命名步骤或修改它的返回值需要小心：

| 修改 | 尚未结束的运行会怎样 |
| --- | --- |
| 添加步骤 | 运行到达新步骤时会执行它。 |
| 删除步骤 | 运行会忽略该步骤已保存的结果。 |
| 重命名步骤 | 运行会以新名称再次执行该步骤，所以不要重命名有副作用的步骤。 |
| 修改步骤的类型 | 运行会失败并指出该步骤的名称，除非已保存的 JSON 仍能解码为新类型。 |
| 重写流程 | 编写一个新的工作流类型，并保留旧类型直到它的运行全部结束。 |

<a name="sleeping"></a>
## 休眠

调用 `run.Sleep` 让运行挂起一段时间，或者调用 `run.SleepUntil` 让它挂起到某个时间点。Laravel 按运行到达的先后顺序为休眠编号，所以 `workflow:show` 会把它们列为 `sleep 1`、`sleep 2`，依此类推。你也可以用 `workflow.Named` 为休眠命名：

```go
if err := run.Sleep(3 * 24 * time.Hour); err != nil {
	return err
}
if err := run.Sleep(time.Hour, workflow.Named("trial grace period")); err != nil {
	return err
}
if err := run.SleepUntil(t.TrialEndsAt); err != nil {
	return err
}
```

休眠是延迟的队列任务，所以需要一个支持延迟任务的队列连接。SQS FIFO 队列不支持延迟，而 `sync` 连接会在任务分发时立即执行它，所以在 `sync` 连接上的运行会停在第一次休眠处，直到测试或 `workflow:recover` 推进它。

<a name="waiting-and-resuming"></a>
## 等待与恢复

有些工作流需要等待某个人或另一个服务，比如等待经理审批一笔报销。`run.WaitFor` 会挂起运行，直到应用的其他部分用 `workflow.Resume` 为这次运行的令牌提供一个值。例如，下面这个工作流等待经理的决定：

```go
// workflows/approve_expense.go
package workflows

import (
	"fmt"

	"go.laravel.com/workflow"
)

type Decision string

const (
	Approved Decision = "approved"
	Rejected Decision = "rejected"
)

type ApproveExpense struct {
	ExpenseID int64 `json:"expense_id"`
}

func (a ApproveExpense) Handle(run *workflow.Run) error {
	if err := run.Do("ask the manager", a.askManager); err != nil {
		return err
	}
	token := workflow.Token[Decision](fmt.Sprintf("expenses.%d.decision", a.ExpenseID))
	decision, err := run.WaitFor(token)
	if err != nil {
		return err
	}
	if decision == Approved {
		return run.Do("pay out", a.payOut)
	}

	return run.Do("notify the employee", a.notifyRejected)
}
```

当运行到达 `WaitFor` 时，它会认领 `expenses.42.decision`，并持有这个令牌直到运行完成、失败或被取消。在这个例子中，发给经理的邮件链接到一个路由，该路由的处理器会恢复这次运行：

```go
func Approve(r *web.Request) *web.Response {
	token := workflow.Token[workflows.Decision](
		"expenses." + r.PathValue("expense") + ".decision",
	)
	resumed, err := workflow.Resume(r, token, workflows.Approved)
	if err != nil {
		return web.Fail(err)
	}
	if resumed == workflow.ResumeNotFound {
		return web.Redirect("/expenses").With(
			"status",
			"This expense was already decided.",
		)
	}

	return web.Redirect("/expenses")
}
```

当有一次未结束的运行持有该令牌并收到这个值时，`workflow.Resume` 返回 `workflow.ResumeDelivered`。当没有未结束的运行持有该令牌时，Laravel 不会存储任何东西，并返回 `workflow.ResumeNotFound`，所以对一笔已经决定的报销再点击一次，不会影响之后的运行。在 `db.Transaction` 内，`Resume` 会等待事务提交，并返回 `workflow.ResumeOnCommit`。

令牌是一个标识符，而不是密钥。任何能访问该路由的人都能恢复这次运行，所以要用[策略（policy）](/go/docs/authorization)（例如检查已登录的用户是否管理这笔报销）或[签名 URL](/go/docs/urls#signed-urls) 来保护这个路由。

像 `expenses.42.decision` 这样的令牌指向的是当前持有它的那次未结束的运行，所以一个留在旧标签页里的审批页面仍然可能对更新的一次运行做出决定。如果一个页面只应恢复渲染它的那次运行，就把运行的 ID 加入令牌，并在页面的表单或链接中传递这个令牌（[恢复 URL](#resume-urls) 会自动携带它的令牌）：

```go
token := workflow.Token[Decision](
	fmt.Sprintf("expenses.%d.decision.%s", a.ExpenseID, run.ID()),
)
decision, err := run.WaitFor(token)
```

同一时间只能有一次未结束的运行持有某个令牌。如果第二次运行等待一个已被另一次未结束的运行持有的令牌，第二次运行会失败，错误中会指出持有者。请在令牌中包含记录的 ID，并在一条记录同一时间最多只应有一次未结束的运行时使用 [`StartOnce`](#starting-a-run-once)。

要在一段时间后停止等待，使用带超时时间的 `run.WaitWithin`。如果在恢复到达之前时间已到，它会报告 `false`：

```go
decision, decided, err := run.WaitWithin(token, 3*24*time.Hour)
if err != nil {
	return err
}
if !decided {
	return run.Do("escalate", a.escalate)
}
```

要在恢复之前查看正在等待某个令牌的运行（例如读取它的属性），调用 `workflow.WaitingFor`。当前没有运行在等待该令牌时，它会报告 `false`，这也包括运行已经[认领](#early-resumes)了令牌但尚未到达等待处的情况：

```go
run, found, err := workflow.WaitingFor(r, token)
if err != nil {
	return web.Fail(err)
}
if !found {
	return web.Abort(http.StatusNotFound)
}
// 在恢复之前检查 run.Attributes...
```

<a name="early-resumes"></a>
### 提前到达的恢复

有时恢复会在运行到达等待处之前到来。例如，某个步骤请求支付服务商对一张卡扣款，而服务商的 webhook 可能在该步骤结束、运行到达 `WaitFor` 之前就到达了你的应用。由于此时还没有运行持有这个令牌，`workflow.Resume` 会返回 `workflow.ResumeNotFound`。

要接住提前到达的恢复，在启动运行时用 `workflow.ClaimToken` 认领令牌。运行会立即持有这个令牌，在它到达 `WaitFor` 之前发送的任何值都会按到达顺序排队：

```go
id, err := workflow.ClaimToken(workflows.ChargedFor(order.ID)).
	Start(r, workflows.ChargeOrder{OrderID: order.ID})
```

如果另一次未结束的运行已经持有该令牌，启动运行会失败并返回 `*workflow.TokenOwnedError`。你可以为运行将要等待的每个令牌链式调用 `ClaimToken`。

如果启动运行时还不知道令牌，那么当 `workflow.Resume` 返回 `workflow.ResumeNotFound` 时，用非 `2xx` 状态码响应 webhook，这样服务商会在运行进入等待后重试。[Webhook URL](#webhook-urls) 会自动返回 `404 Not Found`；在你自己的路由中，则需要检查结果：

```go
func Charged(r *web.Request) *web.Response {
	charge, err := r.JSON[workflows.Charge]()
	if err != nil {
		return web.Fail(err)
	}
	orderID, err := r.PathInt("order")
	if err != nil {
		return web.Abort(http.StatusNotFound)
	}
	resumed, err := workflow.Resume(r, workflows.ChargedFor(orderID), charge)
	if err != nil {
		return web.Fail(err)
	}
	if resumed == workflow.ResumeNotFound {
		return web.Abort(http.StatusNotFound)
	}

	return web.NoContent().WithStatus(http.StatusAccepted)
}
```

<a name="typed-tokens"></a>
### 带类型的令牌

`workflow.Token[T]` 是一个字符串，同时还指明了它的值的类型。工作流和恢复它的处理器共用同一个令牌，所以编译器会检查处理器发送的确实是一个 `Decision`，运行解码这个值时也就不会出错。定义一个返回令牌的函数，并在两边都调用它：

```go
func DecisionFor(expenseID int64) workflow.Token[Decision] {
	return workflow.Token[Decision](fmt.Sprintf("expenses.%d.decision", expenseID))
}
```

```go
// 在工作流中...
decision, err := run.WaitFor(DecisionFor(a.ExpenseID))

// 在路由的处理器中...
_, err := workflow.Resume(r, workflows.DecisionFor(expenseID), workflows.Approved)
```

令牌是一个字符串，所以模型或工作流结构体都可以保存它。

当你的代码都不需要知道令牌时（例如只有[恢复 URL](#resume-urls) 才会触达的等待），`run.NewToken` 可以根据运行的 ID 生成一个令牌：

```go
decision := run.NewToken[Decision]()
```

<a name="resume-urls"></a>
### 恢复 URL

当一个路由只是为了恢复工作流而存在时，比如上面的 `Approve` 处理器，Laravel 可以为你生成能恢复运行的签名 URL。

`workflow.ResumeURL` 返回一个签名链接，它用一个固定的值恢复运行，比如邮件中的“批准”按钮。在发送邮件的步骤内构建这个 URL：

```go
token := DecisionFor(a.ExpenseID)

if err := run.Do("email the manager", func(ctx context.Context) error {
	approve, err := workflow.ResumeURL(
		ctx,
		token,
		Approved,
		workflow.Expires(3*24*time.Hour),
	)
	if err != nil {
		return err
	}

	return mail.To(mail.Addr(a.ManagerEmail)).Send(ctx, mails.ApproveExpense{ApproveURL: approve})
}); err != nil {
	return err
}
decision, err := run.WaitFor(token)
```

这个 URL 对 `GET` 和 `POST` 请求响应 `202 Accepted`，如果没有未结束的运行持有该令牌，则响应 `404 Not Found`。`HEAD` 请求不会恢复任何东西，所以链接检查器无法批准这笔报销；签名无效或已过期的请求会收到 `403`。

<a name="webhook-urls"></a>
#### Webhook URL

`workflow.WebhookURL` 返回一个签名 URL，其他服务可以向它 POST JSON，运行会把请求体作为它的值。例如，下面这个步骤把一张收据连同回调 URL 发送给扫描服务，然后工作流等待扫描服务把收据的总金额 POST 回来：

```go
type Scan struct {
	TotalCents int64 `json:"total_cents"`
}
```

```go
token := workflow.Token[Scan](fmt.Sprintf("expenses.%d.scan", a.ExpenseID))

if err := run.Do("request receipt scan", func(ctx context.Context) error {
	callback, err := workflow.WebhookURL(ctx, token)
	if err != nil {
		return err
	}
	_, err = httpclient.JSON(map[string]string{
		"receipt_url":  a.ReceiptURL,
		"callback_url": callback,
	}).
		EnsureSuccessful().
		Post(ctx, "https://scanner.example.com/scans")

	return err
}); err != nil {
	return err
}
scan, err := run.WaitFor(token)
```

请求体不是 JSON 的请求会得到 `400`，运行则继续等待。运行会在下一次推进时把请求体解码为令牌的类型，如果解码失败，运行就会失败。

<a name="customizing-the-resume-response"></a>
#### 自定义响应

如果想用你自己的页面代替 `202 Accepted` 来响应（例如一个“谢谢，这笔报销已批准”的视图），用 `workflow.Through` 把 URL 指向你的某个路由，并以名称和值的形式提供路由参数。该路由的处理器用 `workflow.Accept` 恢复运行，它会检查签名并返回这个值：

```go
approve, err := workflow.ResumeURL(ctx, token, Approved,
	workflow.Expires(3*24*time.Hour),
	workflow.Through("expenses.decided", "expense", a.ExpenseID),
)
```

```go
// routes/web.go
route.Get("/expenses/{expense}/decided", expenses.Decided).Name("expenses.decided")
```

```go
func Decided(r *web.Request) *web.Response {
	resume, err := workflow.Accept[workflows.Decision](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.View("expenses.decided", map[string]any{
		"expense":        r.PathValue("expense"),
		"approved":       resume.Value == workflows.Approved,
		"alreadyDecided": resume.Outcome == workflow.ResumeNotFound,
	})
}
```

当签名无效或已过期时，`Accept` 返回一个会以 `403` 响应的错误，所以 `web.Fail` 会发送正确的响应。当没有未结束的运行持有该令牌时，`resume.Outcome` 为 `workflow.ResumeNotFound`，例如经理在运行结束后再次点击了链接。路由中间件在处理器之前执行，所以在路由上加上 `Authenticate` 可以确保只有已登录的用户才能恢复运行。

签名只能证明这个 URL 是你的应用生成的，不能证明是谁打开了它，所以任何拿到链接的人都能恢复运行，包括邮件服务商的链接扫描器。对于敏感的审批，把路由放在 `Authenticate` 之后，或者链接到一个页面，由页面上的表单调用 `workflow.Resume`。

<a name="inboxes"></a>
### 收件箱

`run.WaitFor` 等待的是一个值。要随着时间推移接收多个值，比如投票或回复，用 `run.Inbox` 为令牌打开一个收件箱。每次调用收件箱的 `Next` 都会挂起运行，直到下一个值到达，并且按到达顺序返回这些值。

例如，一笔大额报销可能需要两位经理批准。下面这个工作流先询问审批人，然后读取他们的投票。只要有人投反对票，它就拒绝这笔报销；有两位不同的经理投赞成票，它就批准；如果五天内没有任何投票，它就让这笔报销过期：

```go
type Vote struct {
	ApproverID int64 `json:"approver_id"`
	Approve    bool  `json:"approve"`
}

type Outcome string

type ApproveLargeExpense struct {
	ExpenseID int64 `json:"expense_id"`
}

func VotesFor(expenseID int64) workflow.Token[Vote] {
	return workflow.Token[Vote](fmt.Sprintf("expenses.%d.votes", expenseID))
}

func (a ApproveLargeExpense) Handle(run *workflow.Run) (Outcome, error) {
	if err := run.Do("ask the approvers", a.askApprovers); err != nil {
		return "", err
	}

	votes := run.Inbox(VotesFor(a.ExpenseID))
	approvers := map[int64]bool{}
	for len(approvers) < 2 {
		vote, ok, err := votes.NextWithin(5 * 24 * time.Hour)
		switch {
		case err != nil:
			return "", err
		case !ok:
			return "expired", nil
		case !vote.Approve:
			return "rejected", nil
		}
		approvers[vote.ApproverID] = true
	}

	return "approved", nil
}
```

每一票都通过 `workflow.Resume` 加上收件箱的令牌到达收件箱，和单次等待的值一样。当你的代码返回时，或者五天过去、`NextWithin` 报告 `false` 时，循环结束。

Laravel 会记录超时的读取，所以之后的每次推进都会在同一次读取处离开循环，即使之后又有投票到达。迟到的投票不会丢失。超时只作用于那一次读取，所以之后在同一个收件箱上调用 `NextWithin` 会立即返回这一票。

你也可以为收件箱的令牌构建[恢复 URL 和 webhook URL](#resume-urls)，比如每位审批人邮件中的“批准”和“拒绝”链接：

```go
approve, err := workflow.ResumeURL(
	ctx,
	VotesFor(a.ExpenseID),
	Vote{ApproverID: approver.ID, Approve: true},
)
```

对该 URL 的每次请求都会向收件箱添加一个值，所以点击链接两次的审批人就投了两票。要统计不同的审批人而不是值的数量，就像上面的 `approvers` map 那样。

第一次调用 `Next` 或 `NextWithin` 会为运行认领令牌，和 `WaitFor` 一样，此后收件箱会收到发送给该令牌的每一个值，包括运行正在执行步骤时到达的值。要接住第一次读取之前发送的值，请[在启动运行时认领令牌](#early-resumes)。一次运行最多可以读取收件箱 1,000 次，所以更长的对话要交给一次新的运行。

<a name="inspecting-and-cancelling-runs"></a>
## 查看与取消运行

`workflow.Find` 返回一次运行的状态、步骤，以及它的输出或错误。`workflow.RunInfo` 可以编码为 JSON，所以处理器可以直接返回它，用于进度页面：

```go
func Show(r *web.Request) *web.Response {
	run, found, err := workflow.Find(r, workflow.RunID(r.PathValue("run")))
	if err != nil {
		return web.Fail(err)
	}
	if !found {
		return web.Abort(http.StatusNotFound)
	}

	return web.JSON(run)
}
```

`RunInfo` 包含运行的 `Status`、带有尝试次数和时间的 `Steps`、JSON 形式的 `Output`、`Error` 以及 `Attributes`。它的 `WaitingFor` 方法返回运行正在等待的令牌，而等待的 `StepInfo.TimedOut` 可以区分一次等待是超时了，还是被某次恢复应答了。

要停止一次运行，调用 `workflow.Cancel`，`workflow:cancel` 调用的也是它。正在执行的步骤会执行完，之后不会再有步骤开始。Laravel 会分发 `workflow.RunCancelled`，其中带有你提供的原因，这个原因也会显示在 `workflow:show` 和 `RunInfo.Error` 中：

```go
cancelled, err := workflow.Cancel(ctx, id, "the customer closed their account")
```

当运行不存在或已经结束时，`Cancel` 会报告 `false`。

你可以把运行的 ID 保存在模型上，以便之后查找或取消这次运行，比如每个用户的引导运行。在迁移中添加一个可为空的 `onboarding_run_id` 列，类型为 `uuid` 列或 36 个字符的字符串，然后给模型添加一个 `*workflow.RunID` 字段：

```go
type User struct {
	ID              int64           `db:"id"`
	OnboardingRunID *workflow.RunID `db:"onboarding_run_id"`
}
```

启动运行时保存这个 ID，需要这次运行时再把它读出来：

```go
// 启动工作流时...
id, err := workflow.Start(r, workflows.OnboardUser{UserID: user.ID})
if err != nil {
	return web.Fail(err)
}
if err := model.Update(r, user, db.Values{"onboarding_run_id": id}); err != nil {
	return web.Fail(err)
}

// 之后，查看或取消运行时...
if user.OnboardingRunID != nil {
	run, found, err := workflow.Find(r, *user.OnboardingRunID)
}
```

<a name="commands"></a>
### 命令

| 命令 | 说明 |
| --- | --- |
| `workflow:list` | 列出运行，最新的排在最前。可以用 `--status failed`、`--name orders.checkout` 和 `--attribute tenant=acme` 筛选。 |
| `workflow:show ID` | 显示一次运行的输入、状态、属性、输出或错误，以及每个步骤的尝试次数、时间和错误。 |
| `workflow:retry ID` | 从失败的步骤处继续一次失败的运行。它之前的步骤保留各自的结果，失败的步骤则重新获得它的尝试次数。 |
| `workflow:cancel ID` | 取消未结束的运行。传入 `--reason` 说明原因。 |
| `workflow:recover` | 把休眠、超时、重试或恢复已经到期、但没有唤醒任务在排队的运行重新排入队列。 |
| `workflow:prune` | 删除结束超过 24 小时的运行，以及它们的步骤和恢复值。用 `--hours 72` 修改这个时长。 |

给 `workflow:list` 或 `workflow:show` 传入 `--json` 可以输出一行 JSON，供脚本和仪表盘使用。

不带 ID 时，`workflow:cancel` 会取消由 `--status`、`--name` 和 `--attribute` 筛选出的未结束的运行，数量上限为 `--limit`，默认是 50。取消之前它会先询问确认，除非你传入 `--force`：

```shell
laravel workflow:cancel --attribute tenant=acme --reason "the tenant closed their account"
```

唤醒是延迟的队列任务，所以如果 worker 在保存运行之后、把唤醒任务排入队列之前崩溃，或者有人清空了队列，运行就可能被搁浅。在 `commands/schedule.go` 中[调度](/go/docs/scheduling) `workflow:recover` 和 `workflow:prune`，以恢复被搁浅的运行，并让工作流数据表保持精简：

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Command("workflow:recover").EveryFiveMinutes()
	s.Command("workflow:prune").Daily()
}
```

<a name="events"></a>
## 事件

Laravel 会在运行结束时分发[事件](/go/docs/events)：工作流返回时分发 `workflow.RunCompleted`；运行彻底失败并且它的 `Failed` 方法执行完之后分发 `workflow.RunFailed`；运行被取消时分发带有 `Reason` 的 `workflow.RunCancelled`。Laravel 还会把失败运行的错误报告给你的[错误上报](/go/docs/errors)。监听器会收到运行启动时携带的[上下文值](/go/docs/context#adding-to-the-context)（包括当前租户），所以它们的日志条目中也会包含这些值：

```go
// listeners/log_failed_workflow.go
package listeners

import (
	"context"
	"log/slog"

	"go.laravel.com/workflow"
)

func LogFailedWorkflow(ctx context.Context, e workflow.RunFailed) error {
	slog.ErrorContext(ctx, "A workflow run failed.", "run", e.RunID, "error", e.Err)

	return nil
}
```

运行的每次推进都会得到一个以工作流命名的[链路追踪](/go/docs/tracing) span（比如 `workflow orders.checkout`），步骤的每次尝试则得到一个子 span（比如 `step charge card`）。这些 span 会记录运行的 ID、步骤的名称和尝试的序号。当推进或尝试失败时，对应的 span 会被标记为失败。当一个请求启动或恢复一次运行时，它排入队列的那次推进会延续该请求的 trace，所以请求和它引发的工作会出现在同一条 trace 中。

<a name="writing-a-store"></a>
## 编写存储

要把运行保存到其他后端，比如 DynamoDB，实现 `workflow.Store` 即可。重放运行、重试步骤、编码值和分发任务都由 Laravel 负责，所以你的存储只需要持久化运行，并协调四个原子操作：用一个全新的 `workflow.Lease` 令牌认领运行的租约，把每个令牌分配给一次未结束的运行，为令牌持有者保存的值编号，以及把等待与恢复配对。推进期间的每次写入（`Record`、`Wait`、`StopWaiting`、`SetAttributes`、`Renew` 和 `Release`）都会收到这个 `workflow.Lease`，如果租约已不再有效，必须在不修改任何状态的情况下返回 `workflow.ErrLeaseLost`。当没有未结束的运行持有某个令牌时，`Resume` 不存储任何东西。`workflow.Store` 的文档描述了每个方法的完整约定：

```go
package dynamo

import (
	"context"
	"time"

	"go.laravel.com/workflow"
)

type Store struct {
	table string
	// DynamoDB 客户端...
}

func NewStore(table string) *Store {
	return &Store{table: table}
}

func (s *Store) Create(
	ctx context.Context,
	run workflow.NewRun,
) (workflow.RunID, error) {
	// 保存运行并认领它的令牌，除非唯一键或令牌已被占用...
	return "", nil
}

func (s *Store) Claim(
	ctx context.Context,
	id workflow.RunID,
	lease time.Duration,
) (workflow.Claim, error) {
	// 用一个全新的 workflow.Lease 获取租约并返回运行...
	return workflow.Claim{State: workflow.Ended}, nil
}

func (s *Store) Record(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	entry workflow.Entry,
) error {
	// 在租约有效期间保存步骤、休眠或等待条目...
	return nil
}

func (s *Store) Wait(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	token string,
	number int,
) (string, bool, error) {
	// 在租约有效期间认领令牌、记录等待，或返回一个值...
	return "", false, nil
}

func (s *Store) StopWaiting(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	token string,
) error {
	// 在租约有效期间，超时后清除运行对该令牌的等待...
	return nil
}

func (s *Store) Resume(
	ctx context.Context,
	token, value string,
) (workflow.RunID, bool, error) {
	// 为令牌的持有者把值排队，如果无人持有则忽略...
	return "", false, nil
}

func (s *Store) Waiting(
	ctx context.Context,
	token string,
) (workflow.RunID, bool, error) {
	// 返回当前正在等待该令牌的运行...
	return "", false, nil
}

func (s *Store) SetAttributes(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	attributes map[string]string,
) error {
	// 在租约有效期间替换运行的属性...
	return nil
}

func (s *Store) Renew(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	duration time.Duration,
) error {
	// 在租约有效期间延长运行的租约...
	return nil
}

func (s *Store) Release(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	outcome workflow.Outcome,
	now time.Time,
) error {
	// 在租约有效期间保存结果、清除租约并释放令牌...
	return nil
}

func (s *Store) Find(
	ctx context.Context,
	id workflow.RunID,
) (workflow.RunRecord, bool, error) {
	// 按 ID 加载运行...
	return workflow.RunRecord{}, false, nil
}

func (s *Store) Entries(
	ctx context.Context,
	id workflow.RunID,
) ([]workflow.Entry, error) {
	// 按顺序加载运行的条目...
	return nil, nil
}

func (s *Store) List(
	ctx context.Context,
	filter workflow.Filter,
) ([]workflow.RunRecord, error) {
	// 返回匹配的运行，最新的排在最前...
	return nil, nil
}

func (s *Store) Cancel(
	ctx context.Context,
	id workflow.RunID,
	reason string,
	now time.Time,
) (bool, error) {
	// 取消一次未结束的运行，并释放它的唯一键和令牌...
	return false, nil
}

func (s *Store) Retry(
	ctx context.Context,
	id workflow.RunID,
	now time.Time,
) (bool, error) {
	// 把失败的运行重新标记为待处理，并去掉它失败的条目...
	return false, nil
}

func (s *Store) Overdue(
	ctx context.Context,
	now time.Time,
) ([]workflow.RunRecord, error) {
	// 返回唤醒、租约或恢复已逾期的运行...
	return nil, nil
}

func (s *Store) Prune(
	ctx context.Context,
	before time.Time,
) (int64, error) {
	// 删除在截止时间之前结束的运行，以及它们的条目和值...
	return 0, nil
}
```

`workflowtest.StoreContract` 会按这份约定检查一个存储。在测试中针对一个空存储运行它：

```go
func TestDynamoStore(t *testing.T) {
	workflowtest.StoreContract(t, t.Context(), dynamo.NewStore(testTable(t)))
}
```

然后就可以使用这个存储了。在选项的 `Register` 函数（或包的 `Register` 方法）中用 `app.WorkflowStore` 按名称注册它，这样 `WORKFLOW_STORE` 就可以指定它，如[选择存储](#choosing-a-store)所示。

<a name="testing"></a>
## 测试

在测试中，Laravel 默认使用 `memory` 工作流存储和 `sync` 队列连接，所以你的工作流测试既不需要数据表，也不需要 worker。

<a name="faking-starts"></a>
### 模拟启动

当你测试一个处理器、只需要知道它启动了某个工作流时，调用 `workflowtest.New`。这个 fake 会记录应用启动的运行，但不会保存或执行它们：

```go
func TestRegisteringStartsOnboarding(t *testing.T) {
	client := tests.New(t)
	started := workflowtest.New(client)

	client.Post("/register", url.Values{"email": {"taylor@laravel.com"}}).
		AssertRedirect("/dashboard")

	started.AssertStarted[workflows.OnboardUser]()
	started.AssertStarted(func(w workflows.OnboardUser) bool { return w.UserID == 1 })
}
```

这个 fake 还提供 `AssertStartedTimes`、`AssertNotStarted` 和 `AssertNothingStarted`。如果只想模拟部分工作流而让其他工作流正常启动，传入 `workflowtest.Only` 或 `workflowtest.Except`。

<a name="running-a-workflow-in-a-test"></a>
### 在测试中运行工作流

`workflowtest.Start` 启动一次运行并推进它，直到它完成或挂起。之后你可以用 `client.Travel` 拨动时钟，并像唤醒运行的 worker 那样调用运行的 `Advance`：

```go
func TestOnboardingSendsTipsWhenTheUserHasNoProjects(t *testing.T) {
	client := tests.New(t)
	sent := mailtest.New(client)
	user := client.Create(factories.User)

	run := workflowtest.Start(client, workflows.OnboardUser{UserID: user.ID})

	sent.AssertSent[mails.Welcome]()
	run.AssertSleeping()

	client.Travel(3 * 24 * time.Hour)
	run.Advance()

	sent.AssertSent[mails.GettingStartedTips]()
	run.AssertCompleted()
}
```

运行还提供 `AssertCompletedWith`、`AssertFailed`、`AssertFailedWith`、`AssertCancelled`、`AssertRetrying`、`AssertStepRan`、`AssertStepNotRan` 和 `AssertStepTries`。它们都返回运行本身，所以可以链式调用。

步骤是有名称的，所以测试可以用 `workflowtest.WithStep` 替换某个步骤的输出，而不必模拟该步骤调用的服务：

```go
run := workflowtest.Start(client, workflows.Checkout{OrderID: 1},
	workflowtest.WithStep("charge card", workflows.Receipt{ChargeID: "ch_1"}),
)
```

被替换的步骤会被记录为在 0 次尝试后完成，所以 `run.AssertStepTries("charge card", 0)` 可以检查测试提供的输出确实被使用了。

<a name="testing-waits-and-resumes"></a>
### 测试等待与恢复

当工作流用 `WaitFor` 等待或读取收件箱时，用 `run.AssertWaitingFor` 检查它的令牌，然后带上一个值调用 `run.Resume`。`Resume` 会把这个值交给令牌，并立即推进运行：

```go
func TestApprovedExpensesArePaidOut(t *testing.T) {
	client := tests.New(t)
	token := workflows.DecisionFor(42)

	run := workflowtest.Start(client, workflows.ApproveExpense{ExpenseID: 42})
	run.AssertWaitingFor(token)

	run.Resume(token, workflows.Approved).AssertStepRan("pay out").AssertCompleted()
}
```

对于[收件箱](#inboxes)，按顺序为每个值调用一次 `run.Resume`：

```go
token := workflows.VotesFor(42)
run := workflowtest.Start(client, workflows.ApproveLargeExpense{ExpenseID: 42})
run.AssertWaitingFor(token)

run.Resume(token, workflows.Vote{ApproverID: 1, Approve: true}).
	AssertWaitingFor(token)
run.Resume(token, workflows.Vote{ApproverID: 2, Approve: true}).
	AssertCompletedWith(workflows.Outcome("approved"))
```

要测试在运行到达等待处之前[提前到达的恢复](#early-resumes)，在启动测试运行时用 `workflowtest.ClaimToken` 认领令牌：

```go
run := workflowtest.Start(
	client,
	workflows.ChargeOrder{OrderID: 42},
	workflowtest.ClaimToken(workflows.ChargedFor(42)),
)
```

要测试 `WaitWithin` 超时后会发生什么，把时间拨到超时之后，然后不恢复运行、直接推进它：

```go
run := workflowtest.Start(client, workflows.ApproveExpense{ExpenseID: 42})

client.Travel(4 * 24 * time.Hour)
run.Advance().AssertCompleted()
```
