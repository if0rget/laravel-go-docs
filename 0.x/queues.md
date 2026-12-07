# 队列

- [简介](#introduction)
    - [连接与队列](#connections-and-queues)
- [配置](#configuration)
    - [驱动](#drivers)
    - [jobs 表](#the-jobs-table)
    - [Redis](#redis)
    - [Amazon SQS](#amazon-sqs)
    - [Laravel Cloud](#laravel-cloud)
    - [定义你自己的连接](#defining-your-own-connections)
- [创建任务](#creating-jobs)
    - [任务中的模型](#models-in-jobs)
    - [任务中的服务](#services-in-jobs)
    - [任务名称](#job-names)
- [分发任务](#dispatching-jobs)
    - [连接、队列与延迟](#connections-queues-and-delays)
    - [数据库事务](#jobs-and-database-transactions)
    - [同步分发](#synchronous-dispatching)
    - [批量分发任务](#dispatching-jobs-in-bulk)
    - [防抖任务](#debounced-jobs)
- [重试与超时](#job-options)
    - [限制错误次数](#limiting-errors)
- [任务内部](#inside-a-job)
    - [释放、删除与失败](#releasing-deleting-and-failing)
    - [处理失败](#handling-failures)
- [任务中间件](#job-middleware)
    - [定义中间件](#defining-middleware)
    - [为任务分配中间件](#assigning-middleware-to-jobs)
- [任务链](#job-chains)
    - [向任务链添加任务](#adding-jobs-to-the-chain)
    - [任务链失败](#chain-failures)
- [任务批次](#job-batches)
    - [批次表](#the-batches-tables)
    - [批次回调](#batch-callbacks)
    - [任务链与批次](#chains-and-batches)
    - [添加任务与取消批次](#adding-jobs-and-cancelling-batches)
    - [查看批次](#inspecting-batches)
    - [批次失败](#batch-failures)
    - [清理批次](#pruning-batches)
- [运行 worker](#running-the-worker)
    - [worker 选项](#worker-options)
    - [worker 并发](#worker-concurrency)
    - [在生产环境中运行 worker](#running-workers-in-production)
    - [在 Laravel Cloud 上运行 worker](#laravel-cloud-workers)
    - [重启 worker](#restarting-workers)
    - [暂停队列](#pausing-queues)
    - [统计任务数量](#counting-jobs)
- [失败的任务](#failed-jobs)
- [事件](#events)
- [编写驱动](#writing-a-driver)
- [测试](#testing)
    - [模拟队列](#faking-the-queue)
    - [测试任务](#testing-a-job)
    - [测试任务链](#testing-chains)
    - [测试批次](#testing-batches)
    - [测试 worker](#testing-the-worker)

<a name="introduction"></a>
## 简介

在构建 Web 应用时，你可能会遇到一些耗时太长、不适合让用户等待的工作，例如为上传的播客转码，或者发送一批邮件。队列让你可以把这类工作作为任务（job）延后处理，这样应用可以立即响应，而由一个独立的队列 worker 进程在后台处理它。

Laravel 为你的数据库、Redis、Amazon SQS 以及 Laravel Cloud 的托管队列提供了统一的队列 API，所以当你从一种后端迁移到另一种时，任务无需任何改动。每个任务都是一个带有 `Handle` 方法的结构体，当通过 `laravel queue:work` 启动的 worker 取到它时，该方法就会运行。

对于执行很快、即使在崩溃中丢失也无妨的工作，[`r.Background`](/go/docs/context#background-work) 可以在当前进程中运行它，无需队列。有些功能也会替你把工作放入队列：当你调用 `Queue` 而不是 `Send` 时，[邮件](/go/docs/mail#queueing-mail)和[通知](/go/docs/notifications#queueing-notifications)会由 worker 发送；[队列监听器](/go/docs/events#queued-listeners)则会在队列上运行事件的监听器。

<a name="connections-and-queues"></a>
### 连接与队列

在分发任务之前，有必要先了解连接与队列的区别。连接是保存任务的后端，比如你的数据库或一台 Redis 服务器。队列是某个连接上一个具名的任务列表，一个连接可以拥有任意数量的队列。

当你分发任务而不指定队列时，它会被推送到该连接的 `default` 队列。使用不同的队列可以让你为工作划分优先级。例如，你可以把紧急任务推送到 `high` 队列，并让 worker 优先处理它们：

```shell
laravel queue:work --queue=high,default
```

<a name="configuration"></a>
## 配置

默认情况下，Laravel 使用 `database` 队列连接，并把队列任务存储在默认数据库连接上的 `jobs` 表中。没有设置 `DATABASE_URL` 的应用则改用 `sync` 连接，它会在任务被分发时立即运行。你可以通过环境变量选择其他连接或自定义默认值：

| 变量 | 设置内容 | 默认值 |
| --- | --- | --- |
| `QUEUE_CONNECTION` | 默认连接 | `database`，没有数据库时为 `sync` |
| `DB_QUEUE_CONNECTION`、`DB_QUEUE_TABLE`、`DB_QUEUE` | `database` 连接所用的[数据库连接](/go/docs/database#using-more-than-one-database)、表和默认队列 | 默认数据库、`jobs` 和 `default` |
| `REDIS_QUEUE_CONNECTION`、`REDIS_QUEUE` | `redis` 连接所用的 Redis 连接和默认队列 | `default` 和 `default` |
| `DB_QUEUE_FAILED_CONNECTION`、`DB_QUEUE_FAILED_TABLE` | [失败的任务](#failed-jobs)的存储位置 | 默认数据库和 `failed_jobs` |

[Amazon SQS](#amazon-sqs) 和 [Laravel Cloud](#laravel-cloud) 连接有它们各自的环境变量。

<a name="drivers"></a>
### 驱动

Laravel 内置了多种队列驱动：

| 驱动 | 行为 |
| --- | --- |
| `database` | 把任务存储在某个[数据库连接](/go/docs/database)上的一张[表](#the-jobs-table)中 |
| `redis` | 把任务存储在 [Redis](#redis) 中 |
| `sqs` | 把任务推送到 [Amazon SQS](#amazon-sqs) 队列 |
| `cloud` | 把任务推送到 [Laravel Cloud 的托管队列](#laravel-cloud) |
| `sync` | 在你分发任务时立即在当前进程中运行它，并从分发调用中返回它的错误 |
| `discard` | 丢弃分发的任务而不运行它们 |

`sync` 驱动在本地开发时很有用，因为你不必运行单独的 worker,Laravel 在测试中也默认使用它。要彻底关闭队列工作，请设置 `QUEUE_CONNECTION=discard`。

<a name="the-jobs-table"></a>
### jobs 表

`database` 驱动把队列任务存储在 `jobs` 表中，并把永久[失败的任务](#failed-jobs)移到 `failed_jobs` 表，这样你之后可以查看并重试它们。应用的 `create_jobs_table` 迁移通过 `queue.CreateTables(ctx)` 创建这些表以及[批次表](#the-batches-tables)，所以请在分发任务之前运行迁移：

```shell
laravel migrate
```

如果你需要为已有的应用添加队列表，请在一个[迁移](/go/docs/migrations)中调用 `queue.CreateTables(ctx)`。它会使用你配置的表名（`DB_QUEUE_TABLE` 和 `DB_QUEUE_FAILED_TABLE`）创建 `jobs`、`failed_jobs`、`job_batches` 和 `job_batch_jobs`。无论你使用哪种队列驱动，永久失败的任务都会写入 `failed_jobs`，只有 [Laravel Cloud](#laravel-cloud) 例外：托管队列把失败的任务保存在 Laravel Cloud 控制面板中，你可以在那里查看、重试或删除它们。如果你宁愿丢弃失败的任务而不是存储它们，请在选项的 [`configure` 函数](/go/docs/configuration#changing-laravels-configuration)中设置 `cfg.Queue.Failed.Discard`：

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Queue.Failed.Discard = true
}
```

<a name="redis"></a>
### Redis

要把队列任务存储在 Redis 中，请配置一个 [Redis 连接](/go/docs/redis#configuration)并设置 `QUEUE_CONNECTION=redis`。`redis` 队列连接使用 `default` Redis 连接，该连接由 `REDIS_URL` 和 `REDIS_DB` 设定，默认为 `redis://127.0.0.1:6379` 的 0 号数据库。

请把队列任务与[缓存](/go/docs/cache)存放在不同的 Redis 数据库中，因为清空缓存会清除该数据库中的所有键。默认情况下，`default` Redis 连接使用 0 号数据库，`cache` 连接使用 1 号数据库。如果你的 `REDIS_URL` 指定了数据库编号，这两个连接就会共用它，所以你应该为队列添加一个专用的 Redis 连接，并把 `REDIS_QUEUE_CONNECTION` 设置为它的名称：

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Redis.Connections["queues"] = config.RedisConnection{
		URL: env.String("REDIS_QUEUES_URL", "redis://queues.internal:6379"),
	}
}
```

由于 Laravel 不会为队列的键添加前缀，不同的应用应当使用各自的 Redis 服务器或数据库。失败的任务和[批次](#job-batches)仍然会写入你的数据库，所以如果你用到它们，请保留 [jobs 表的迁移](#the-jobs-table)。

<a name="blocking"></a>
#### 阻塞

默认情况下，空闲的 worker 会休眠 `--sleep` 秒，然后再轮询新任务。设置 `BlockFor` 后，worker 会改为在 Redis 上最多等待这么长时间，并在有任务被推送的那一刻立即领取它。请在 `configure` 函数中为 `redis` 连接设置 `BlockFor`：

```go
redisQueue := cfg.Queue.Connections["redis"]
redisQueue.BlockFor = 5 * time.Second
cfg.Queue.Connections["redis"] = redisQueue
```

<a name="amazon-sqs"></a>
### Amazon SQS

要使用 [Amazon SQS](https://aws.amazon.com/sqs/) 作为队列，请设置 `QUEUE_CONNECTION=sqs`。你可以通过以下环境变量配置 `sqs` 连接：

| 变量 | 说明 | 默认值 |
| --- | --- | --- |
| `AWS_DEFAULT_REGION` | AWS 区域 | [AWS 找到的区域](/go/docs/filesystem#aws-credentials)（例如 `AWS_REGION`）|
| `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_SESSION_TOKEN` | AWS 凭据 | [默认凭据链](/go/docs/filesystem#aws-credentials)（比如容器的 IAM 角色）|
| `SQS_PREFIX` | 队列的基础 URL(`https://sqs.us-east-1.amazonaws.com/123456789012`) | 按名称查找每个队列的 URL |
| `SQS_SUFFIX` | 追加到每个队列名称之后的后缀（`-production`）| 无 |
| `SQS_QUEUE` | 该连接的默认队列 | `default` |
| `AWS_ENDPOINT_URL_SQS` | 自定义 SQS 端点（比如本地模拟器）| 该区域的 AWS 端点 |
| `SQS_OVERFLOW_ENABLED`、`SQS_OVERFLOW_STORE` | 把超出 SQS 限制的载荷存储到缓存存储中 | 关闭；使用默认缓存存储 |

每个队列名称直接对应一个 SQS 队列。使用上面的前缀和后缀时，`emails` 队列会解析为 `https://sqs.us-east-1.amazonaws.com/123456789012/emails-production`。由于 Laravel 不会创建 SQS 队列，请先在 AWS 中创建它们。要启用长轮询，让空闲的 worker 高效地等待新任务，请在 AWS 中设置每个队列的接收消息等待时间，最长 20 秒。

你可以分发延迟时间超过 SQS 15 分钟上限的任务，Laravel 会持有它们直到到期。由于来自 SQS 的失败任务会写入 [`failed_jobs` 表](#the-jobs-table)，除非你丢弃失败的任务，否则请保留该迁移。

<a name="fifo-queues"></a>
#### FIFO 队列

任何以 `.fifo` 结尾的队列名称都会被视为 SQS FIFO 队列，它会按分发顺序，一次一个地处理每个消息组内的任务。设置了 `SQS_SUFFIX` 时，Laravel 会把它插入到 `.fifo` 之前，所以 `orders.fifo` 会变成 `orders-production.fifo`。使用 `OnGroup` 指定消息组；没有指定消息组的任务会共用同一个组。例如，下面这个处理器给每位客户一个独立的组，这样同一位客户的订单会按下单顺序发货，而其他客户的订单可以同时发货：

```go
func Ship(r *web.Request) *web.Response {
	order, err := model.FromRoute[models.Order](r, "order")
	if err != nil {
		return web.Fail(err)
	}

	_, err = queue.OnQueue("orders.fifo").
		OnGroup(fmt.Sprintf("customer-%d", order.CustomerID)).
		Dispatch(r, jobs.ShipOrder{OrderID: order.ID})
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

带有 `OnGroup` 分发的[任务链](#job-chains)或[批次](#job-batches)会把其中每一个任务都放入该组。

对于去重 ID 与过去五分钟内分发的另一个任务相同的任务，SQS FIFO 队列会将其丢弃。默认情况下，Laravel 为每次分发生成一个唯一的 ID，所以重复的分发会各自运行。如果想对任务去重（例如客户点击了两次发货按钮），请传入你自己的 `DeduplicationID`：

```go
_, err := queue.OnQueue("orders.fifo").
	DeduplicationID(fmt.Sprintf("ship-order-%d", order.ID)).
	Dispatch(r, jobs.ShipOrder{OrderID: order.ID})
```

一个去重 ID 标识一个任务。带有 `DeduplicationID` 分发的任务链会把它交给第一个任务，而 `Bulk` 或包含多个任务的批次则会分发失败，因为队列只会保留其中的第一个。

SQS FIFO 队列不支持按消息设置延迟，所以请把延迟任务分发到标准队列。其他驱动会忽略 `OnGroup` 和 `DeduplicationID`。

<a name="large-payloads"></a>
#### 大载荷

SQS 消息的大小上限为 1 MiB，分发更大的任务会返回错误。要支持更大的载荷，请设置 `SQS_OVERFLOW_ENABLED=true`。这样，超大的载荷会存储在你的[缓存](/go/docs/cache)中，而 SQS 消息只携带缓存键。设置 `SQS_OVERFLOW_STORE` 可以选择特定的存储，省略它则使用默认存储。请确保使用所有进程共享的缓存存储，例如 `database` 或 `redis`，这样所有 worker 都能读取载荷。

<a name="laravel-cloud"></a>
### Laravel Cloud

在 [Laravel Cloud](https://laravel.com/cloud) 上，托管队列提供了完全托管、自动伸缩的队列基础设施，无需任何 AWS 配置。由于托管队列会自动伸缩以消化突发的大量任务，你不需要自己创建 SQS 队列、管理 IAM 凭据，或规划队列服务器的规模。使用托管队列的应用会自动获得一个预先配置好的 `cloud` 连接；设置 `QUEUE_CONNECTION=cloud` 即可把它用作默认连接。

托管队列以 SQS 为后端，所以它们支持 [`sqs` 驱动](#amazon-sqs)的全部功能，包括 [FIFO 队列](#fifo-queues)和[大载荷](#large-payloads)。你可以在 Laravel Cloud 的队列设置中开启载荷溢出，也可以使用 `CLOUD_QUEUE_OVERFLOW_ENABLED` 和 `CLOUD_QUEUE_OVERFLOW_STORE`。Laravel Cloud 控制面板会跟踪每个任务的进度，并存储永久失败的任务，而不是把它们写入你的 `failed_jobs` 表，所以你可以直接在控制面板中查看、重试或删除失败的任务。

<a name="defining-your-own-connections"></a>
### 定义你自己的连接

当你需要额外的连接时（例如一个 `reports` 连接，把任务存储在 `reporting` [数据库连接](/go/docs/database#using-more-than-one-database)上的 `report_jobs` 表中），请在选项的 [`configure` 函数](/go/docs/configuration#changing-laravels-configuration)中把它添加到 `cfg.Queue.Connections`。无论是为你的应用还是为它的测试，Laravel 调用 `configure` 时默认连接都已经就位，而且多个连接可以使用同一个驱动搭配不同的设置：

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Queue.Connections["reports"] = config.QueueConnection{
		Driver:     "database",
		Connection: "reporting",
		Table:      "report_jobs",
		Queue:      "reports",
	}
}
```

之后你就可以按名称把任务分发到该连接，如[连接、队列与延迟](#connections-queues-and-delays)所示。

<a name="creating-jobs"></a>
## 创建任务

任务是一个带有 `Handle(ctx context.Context) error` 方法的结构体。新应用把任务放在 `jobs` 包中，并在 `jobs.All` 中列出每种任务类型的一个值，这样 worker 在运行任务时就能找到它的类型。`make:job` 命令会编写一个新任务并把它添加到该列表：

```shell
laravel make:job ProcessPodcast
```

例如，设想一个播客发布应用，它会在发布之前处理每一期上传的节目。下面这个任务接收播客的 ID，并在运行时读取 `models.Podcast`：

```go
// jobs/process_podcast.go
package jobs

import (
	"context"

	"go.laravel.com/model"

	"app/models"
	"app/store"
)

type ProcessPodcast struct {
	PodcastID int64
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
	podcast, err := model.Find[models.Podcast](ctx, j.PodcastID)
	if err != nil {
		return err
	}

	return store.ProcessPodcast(ctx, podcast)
}
```

如果你手写任务，请自己把它添加到 `jobs.All`：

```go
// jobs/jobs.go
package jobs

var All = []any{
	ProcessPodcast{},
}
```

任务也可以放在你自己的包中，与分发它的代码放在一起。例如，`FulfillOrder` 任务可以放在 `store` 中，紧挨着把它放入队列的 `store.PlaceOrder` 函数。如果 `FulfillOrder` 放在 `jobs` 中，它需要导入 `store` 来完成工作，而 `store` 又要导入 `jobs` 来分发它，Go 不允许这样的循环导入。要编写这样的任务，请在类型前面写上它的包名：

```shell
laravel make:job store.FulfillOrder
```

该命令会编写 `store/fulfill_order.go`，并在 `jobs.All` 中列出 `store.FulfillOrder{}`。要进一步了解如何组织应用的包，请查阅目录结构指南中关于[添加你自己的包](/go/docs/structure#adding-your-own-packages)的部分。

由于队列会把任务的导出字段存储为 JSON，直到 worker 运行它，所以任务应当携带普通数据或[模型](#models-in-jobs)，而不是数据库连接或打开的文件。`json` 标签可以重命名字段，`json:"-"` 则会把字段排除在外。

任务成功时 `Handle` 返回 `nil`，返回错误则表示任务失败。它的 `ctx` 携带着你的应用，所以任务可以像命令一样通过 `ctx` 访问数据库、缓存、队列和配置，不过这里没有 HTTP 请求、Session 或已登录的用户。Laravel 会把分发该任务的上下文中的[日志值](/go/docs/context#adding-to-the-context)（比如当前租户）带入任务的 `ctx`。

<a name="models-in-jobs"></a>
### 任务中的模型

任务可以直接把[模型](/go/docs/models)存储为字段，而不必存储 ID 再自己读取记录。给模型字段加上 `queue:"model"` 标签，队列就只会存储该模型的 ID。在 `Handle` 运行之前，worker 会重新读取这一行，所以你的任务始终使用最新的数据：

```go
// jobs/send_welcome_email.go
package jobs

import (
	"context"

	"app/models"
)

type SendWelcomeEmail struct {
	User models.User `queue:"model"`
}

func (j SendWelcomeEmail) Handle(ctx context.Context) error {
	// 向 j.User.Email 发送欢迎邮件...

	return nil
}
```

分发时请传入已保存的模型（`jobs.SendWelcomeEmail{User: user}`），因为没有 ID 的模型会导致分发失败。`*models.User` 字段同样只存储用户的 ID，并且可以为 nil；`[]models.User` 字段则存储每个用户的 ID。关联不会被存储，所以请用 `model.Load(ctx, &j.User, "posts")` 加载 `Handle` 需要的关联。

如果模型位于[另一个数据库](/go/docs/database#using-more-than-one-database)中（比如报表数据库），请在标签中指定它的连接：

```go
type SummarizeRegion struct {
	Region models.Region `queue:"model,connection=reporting"`
}
```

如果任务运行时模型对应的行已不存在，worker 会删除该任务而不运行它。例如，没有理由给一个已经注销账号的用户发送欢迎邮件，而且重试任务也无法让这一行重新出现。worker 会以 `INFO` 级别记录每个以这种方式删除的任务，并指明缺失的模型及其 ID，该任务的 [`JobProcessed`](#events) 事件会报告 `queue.MissingModels` 结果。对于切片字段，worker 会剔除行已不存在的模型，任务带着剩下的模型运行。

当被删除的任务属于某个[任务链](#job-chains)时，链中其余的任务不会运行，[任务链的 `Catch` 回调](#chain-failures)也不会被调用，因为并没有任务失败。在[批次](#job-batches)中，该任务及其任务链的其余部分会被计为已跳过，所以批次仍然可以完成并运行它的 `Then` 回调。

如果行被删除意味着出了问题，例如一个发票绝不应该消失的支付任务，或者一个必须在 `Catch` 中撤销前面步骤的任务链，请设置 `FailWhenMissingModels` 选项，改为以 `*queue.MissingModelsError` 让任务永久失败：

```go
func (ChargeInvoice) JobOptions() queue.Options {
	return queue.Options{FailWhenMissingModels: true}
}
```

即使使用了 `FailWhenMissingModels`，失败任务的 `Failed` 方法也不会运行，因为 worker 无法读取任务的模型并传给它。

[队列监听器](/go/docs/events#queued-listeners)的任务同样可以在 `queue:"model"` 字段中持有模型。例如，`model.Created[models.User]` 的队列监听器可以把 `e.Model` 放入其任务的 `queue:"model"` 字段。

<a name="services-in-jobs"></a>
### 任务中的服务

任务的字段保存的是数据和模型，所以需要用到你自己的服务（比如支付服务商的客户端）的任务无法携带它。任务改为通过 `services.From`，从它的 `ctx` 中获取应用的[服务](/go/docs/services)：

```go
// jobs/charge_invoice.go
package jobs

import (
	"context"

	"app/services"
)

type ChargeInvoice struct {
	InvoiceID int64
}

func (j ChargeInvoice) Handle(ctx context.Context) error {
	return services.From(ctx).Billing.Charge(ctx, j.InvoiceID)
}
```

任务的 `Failed` 方法、它的中间件以及批次的回调，也都通过各自的 `ctx` 获取服务。在测试中，任务使用测试的应用运行，所以[替换了某个服务](#testing-a-job)的测试会让它的任务用上替换后的服务。

任务运行时并不带有分发它的用户，所以当任务需要该用户时，请通过模型字段把用户交给任务。要运行读取已登录用户或检查某项能力的代码，请用 [`auth.WithUser`](/go/docs/authentication#retrieving-the-logged-in-user) 让用户登录。

<a name="job-names"></a>
### 任务名称

Laravel 会把每个任务的名称记录在队列载荷中，并在 worker 运行它时按该名称查找任务的类型。默认情况下，名称是类型的包路径加类型名（例如 `app/jobs.ProcessPodcast`）。如果你重命名或移动了该类型，已经在队列中的任务就找不到可运行的类型了。要让任务名称在重构前后保持稳定，请为它添加 `JobName` 方法：

```go
func (ProcessPodcast) JobName() string { return "podcasts.process" }
```

已经在队列中的任务会保留它们被存储时的字段。你新增的字段从这些任务中读出来是其零值，所以请选择一个与旧任务原意相符的零值。重命名字段时，请在 `json` 标签中保留它的旧名称，这样之前入队的任务仍然可以解码。例如，下面这个任务把 `PodcastID` 重命名为 `EpisodeID`，并新增了 `IncludeTimestamps`，对于在此之前入队的任务，它的值为 false：

```go
type TranscribeEpisode struct {
	EpisodeID         int64 `json:"PodcastID"`
	IncludeTimestamps bool
}
```

如果你为任务新增模型字段，请把它声明为指针或切片，这样从已在队列中的任务读出来时它是 nil 或空。

<a name="dispatching-jobs"></a>
## 分发任务

编写好任务之后，把它传给 `queue.Dispatch` 即可分发，该函数会把任务推送到你的默认队列连接。下面这个处理器创建一个播客，并把它放入队列等待后台处理：

```go
package podcasts

import (
	"go.laravel.com/model"
	"go.laravel.com/queue"
	"go.laravel.com/web"

	"app/jobs"
	"app/models"
)

func Store(r *web.Request) *web.Response {
	var form struct {
		Title string `json:"title"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}

	podcast := models.Podcast{Title: form.Title}
	if err := model.Create(r, &podcast); err != nil {
		return web.Fail(err)
	}

	if _, err := queue.Dispatch(r, jobs.ProcessPodcast{PodcastID: podcast.ID}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/podcasts")
}
```

`Dispatch` 返回任务的 `queue.JobID`，它与 `queue.AttemptOf(ctx).ID()` 返回的 ID 以及[失败的任务](#failed-jobs)相关命令显示的 ID 一致。你可以从处理器、命令、调度任务、监听器或其他任务中分发任务。处理器传入 `r`，其他地方则传入它们收到的 `ctx`。

<a name="connections-queues-and-delays"></a>
### 连接、队列与延迟

有时任务应当放到另一个连接或队列上，或者应当稍后再运行。用 `queue.OnConnection`、`queue.OnQueue` 或 `queue.Delay` 开始分发，并在 `Dispatch` 之前链式调用其余方法：

```go
_, err := queue.OnConnection("reports").
	OnQueue("podcasts").
	Delay(10*time.Minute).
	Dispatch(r, jobs.ProcessPodcast{PodcastID: podcast.ID})
```

当任务应当在某个特定时间运行时，例如在活动开始前一小时发送提醒，请使用 `queue.DelayUntil`，而不必自己计算延迟。延迟是按应用的时钟倒计时的，所以[进行时间旅行](/go/docs/testing#time-travel)的测试会看到它预期的延迟：

```go
_, err := queue.DelayUntil(event.StartsAt.Add(-time.Hour)).
	Dispatch(r, jobs.SendReminder{EventID: event.ID})
```

如果指定的时间已经过去，任务会立即运行而不等待。`sync` 连接会忽略延迟并立即运行任务。

要让某个任务的每次分发都默认路由到特定队列，请在任务本身上设置 [`Queue` 选项](#job-options)（`queue.Options{Queue: "podcasts"}`）。分发时调用 `OnQueue` 会覆盖该默认值。

<a name="jobs-and-database-transactions"></a>
### 数据库事务

当你在[数据库事务](/go/docs/database#transactions)内部使用事务的 `ctx` 分发任务时，Laravel 会等到最外层事务提交之后才把任务推送到队列，如果事务回滚则丢弃它。这确保了 worker 绝不会在任务的数据库记录可见之前就尝试处理它：

```go
err := db.Transaction(r, func(ctx context.Context) error {
	podcast := models.Podcast{Title: form.Title}
	if err := model.Create(ctx, &podcast); err != nil {
		return err
	}

	_, err := queue.Dispatch(ctx, jobs.ProcessPodcast{PodcastID: podcast.ID})

	return err
})
```

在事务内部，`Dispatch` 会立即返回 `JobID`，并在事务提交后推送任务。`Bulk`、[任务链](#job-chains)和[批次](#job-batches)同样会等待提交。如果提交之后推送到队列失败，你的数据仍然保持已提交状态，`db.Transaction` 会上报该错误而不是返回它，详见[提交之后的工作](/go/docs/database#after-commit-work)。

在事务内部分发的[事件](/go/docs/events#database-transactions)也会等到事务提交之后才运行。

<a name="synchronous-dispatching"></a>
### 同步分发

如果你想在当前进程中立即执行任务，而不是把它推送到队列（例如，在一个你手动运行并希望看着它完成的命令中），请调用 `queue.DispatchSync`：

```go
err := queue.DispatchSync(r, jobs.ProcessPodcast{PodcastID: podcast.ID})
```

任务会走完它正常的生命周期，包括它的[中间件](#job-middleware)，`DispatchSync` 会返回 `Handle` 产生的任何错误。与 `Dispatch` 不同，即使处在一个未提交的数据库事务内部，它也会立即运行，所以任务能看到该事务中尚未提交的写入。

<a name="dispatching-jobs-in-bulk"></a>
### 批量分发任务

要一次将许多任务入队（比如为播客的每位订阅者各分发一个），请把它们（或者一个包含它们的类型化切片）传给 `queue.Bulk`。Laravel 会用尽可能少的后端请求发送它们，而不是逐个推送每个任务：

```go
subscriberIDs, err := db.Table("subscribers").
	WhereEq("podcast_id", podcast.ID).
	Pluck[int64](r, "id")
if err != nil {
	return web.Fail(err)
}

notify := make([]jobs.NotifySubscriber, len(subscriberIDs))
for i, id := range subscriberIDs {
	notify[i] = jobs.NotifySubscriber{PodcastID: podcast.ID, SubscriberID: id}
}

if _, err := queue.OnQueue("notifications").Bulk(r, notify); err != nil {
	return web.Fail(err)
}
```

`Bulk` 按顺序返回这些任务的 ID。如果推送在中途失败，前面的任务可能已经入队。当你需要把一组任务作为整体跟踪，或者在它们完成后运行回调时，请改用[任务批次](#job-batches)。

<a name="debounced-jobs"></a>
### 防抖任务

当某个任务可能在短时间内被反复分发时，你可能只希望执行最新的那一次分发。例如，如果一篇文章在几秒内被编辑了三次，它的搜索索引只需要更新一次。设置 `DebounceFor` 选项，并添加一个 `DebounceID` 方法，把应当相互取代的分发归为一组：

```go
type UpdateSearchIndex struct {
	PostID int64
}

func (UpdateSearchIndex) JobOptions() queue.Options {
	return queue.Options{DebounceFor: 30 * time.Second}
}

func (j UpdateSearchIndex) DebounceID() string {
	return strconv.FormatInt(j.PostID, 10)
}

func (j UpdateSearchIndex) Handle(ctx context.Context) error {
	// 更新文章的搜索索引...

	return nil
}
```

每次分发都要等待 30 秒才有资格运行。轮到它时，如果同一篇文章还有更新的分发在等待，worker 就会丢弃它。如果没有 `DebounceID` 方法，该任务类型的每次分发都会取代之前的分发。

如果编辑持续不断地到来，每次分发都会无限期地重置窗口。要限制总延迟，请设置 `MaxWait`。一旦最早的待处理分发达到这个时长，下一次分发就会立即运行：

```go
return queue.Options{DebounceFor: 30 * time.Second, MaxWait: 2 * time.Minute}
```

Laravel 在默认的[缓存](/go/docs/cache)存储中跟踪防抖状态，所以请确保使用 `database` 或 `redis` 这样的共享存储。由于 `sync` 连接会立即执行任务，它不会对分发进行防抖。

<a name="job-options"></a>
## 重试与超时

默认情况下，返回错误或发生 panic 的任务只会尝试一次，不会重试。调用其他服务的任务可能在第二次尝试时成功，所以你可以在 `JobOptions` 方法中配置重试、退避延迟和执行超时：

```go
func (ProcessPodcast) JobOptions() queue.Options {
	return queue.Options{
		Queue:   "podcasts",
		Tries:   3,
		Backoff: []time.Duration{10 * time.Second, time.Minute},
		Timeout: 2 * time.Minute,
	}
}
```

使用这些选项时，失败的任务会在第二次尝试之前等待 10 秒，在第三次尝试之前等待一分钟，之后才永久失败。`Backoff` 中的每一项设置对应那次重试之前的等待时间，最后一个时长会在之后的所有重试中重复使用。

| 选项 | 说明 | 默认值 |
| --- | --- | --- |
| `Queue` | 分发时没有调用 `OnQueue` 时使用的默认队列 | 连接的默认队列 |
| `Tries` | 最大尝试次数，包括释放 | `1` |
| `Backoff` | 每次重试之前的等待时间 | 无延迟 |
| `Timeout` | 单次尝试的最长持续时间 | 60 秒 |
| `RetryFor` | 分发之后允许重试任务的时间窗口，取代 `Tries` | 无限制 |
| `MaxErrors` | [停止重试](#limiting-errors)之前允许的最大失败尝试次数 | 由 `Tries` 决定 |
| `DebounceFor`、`MaxWait` | [防抖任务](#debounced-jobs)的去重窗口 | 不防抖 |
| `FailWhenMissingModels` | 当[模型的行缺失](#models-in-jobs)时让任务失败 | 删除任务 |

worker 会在它从队列读取到的任务上调用 `JobOptions`，所以一旦你部署了新代码，对该方法的修改就会应用到已经在队列中的任务。由于该方法能拿到任务本身，它也可以根据任务的字段返回选项，比如由分发代码选定的 `Tries` 值。

当任务超出其 `Timeout` 时，worker 会结束这次尝试的 `ctx`，并以 `*queue.TimeoutError` 让这次尝试失败。Go 无法从外部停止一个 goroutine，所以请把 `ctx` 传给任务发起的查询和请求，它们会在上下文结束时停止。

当一次尝试失败而任务将被重试时，worker 会把错误记录为警告。一旦任务永久失败，worker 会把它记录到[失败任务表](#failed-jobs)中，调用它的 [`Failed` 方法](#handling-failures)，并上报该错误，也就是把它写入日志并传给你的[错误上报](/go/docs/errors#reporting-errors)。带有 `RetryFor` 的任务，只要其窗口会在下一次尝试之前结束，就会立即永久失败，失败的任务会保留那次尝试的错误。

<a name="limiting-errors"></a>
### 限制错误次数

反复[释放自己](#releasing-deleting-and-failing)的任务（例如等待外部限流的任务）可能需要很多次尝试，但在出现意外错误时仍应快速失败。把 `RetryFor` 与 `MaxErrors` 搭配使用，任务就可以在时间窗口内不断释放，同时在出现指定次数的错误后永久失败：

```go
func (SyncContacts) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour, MaxErrors: 3}
}
```

worker 在默认的[缓存](/go/docs/cache)存储中跟踪错误次数，所以请使用 `database` 或 `redis` 这样的共享存储。

<a name="inside-a-job"></a>
## 任务内部

任务可以调用 `queue.AttemptOf(ctx)` 来查看当前的执行情况。`Number()` 返回尝试次数（从 1 开始），`ID()` 返回任务的 `JobID`：

```go
func (j ProcessPodcast) Handle(ctx context.Context) error {
	attempt := queue.AttemptOf(ctx)
	slog.InfoContext(ctx, "processing podcast", "id", attempt.ID(), "run", attempt.Number())

	// ...

	return nil
}
```

你还可以用 `Name()`、`Connection()` 和 `Queue()` 查看当前任务的名称、连接和队列。

<a name="releasing-deleting-and-failing"></a>
### 释放、删除与失败

任务还可以通过从 `Handle` 返回队列提供的某个错误来控制自己的生命周期。例如，下面这个任务在它的播客已被删除时删除自己，在音频上传仍在进行时把自己释放回队列：

```go
func (ProcessPodcast) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour}
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
	podcast, err := model.Find[models.Podcast](ctx, j.PodcastID)
	switch {
	case errors.Is(err, sql.ErrNoRows):
		return queue.Delete()
	case err != nil:
		return err
	case !podcast.Uploaded:
		return queue.Release(30 * time.Second)
	}

	// 处理已上传的播客...

	return nil
}
```

- `queue.Release(delay)` 把任务推回它的队列，在给定的延迟之后再次运行。释放会计入 `Tries`，所以频繁释放的任务应当改用 `RetryFor`，如[限制错误次数](#limiting-errors)所示。
- `queue.Delete()` 把任务从队列中移除，不再重试。
- `queue.Fail(err)` 以 `err` 让任务永久失败，不再重试。

其他任何错误都会让这次尝试失败，如果任务的选项允许，worker 会重试它。唯一的例外是[限流](/go/docs/rate-limiting#outside-a-request)的 `*rate.TooManyAttemptsError`：返回它会把任务释放回队列，直到限流允许它运行为止；如果这段等待会超出任务的 `RetryFor`，则让任务永久失败。

<a name="handling-failures"></a>
### 处理失败

当任务永久失败时，你可能想通知用户或清理做了一半的工作。在 `Handle` 旁边添加一个 `Failed` 方法，worker 会用导致任务失败的错误来调用它。例如，下面这个方法把错误记录到播客上，这样你的应用就可以向播客的所有者展示出了什么问题：

```go
func (j ProcessPodcast) Failed(ctx context.Context, err error) error {
	_, updateErr := db.Table("podcasts").
		WhereEq("id", j.PodcastID).
		Update(ctx, db.Values{"failure": err.Error()})

	return updateErr
}
```

`Failed` 收到的是从存储的载荷中解码出来的一份全新的任务副本，其中的模型字段也会重新读取，所以 `Handle` 对它自己那份副本所做的修改不会带过来。worker 会记录 `Failed` 返回的任何错误。

<a name="job-middleware"></a>
## 任务中间件

当多个任务共用相同的前置检查或限流逻辑时，例如不超出邮件服务商的发送限制，或者跳过未验证的用户，请把它提取到任务中间件中，而不是在每个 `Handle` 方法里重复。要防止任务与自身重叠运行，可以围绕[缓存锁](/go/docs/cache#atomic-locks)构建一个中间件。

<a name="defining-middleware"></a>
### 定义中间件

任务中间件是一个 `queue.Middleware`：一个函数，接收这次尝试的 `ctx` 和代表任务其余部分的 `next` 函数。例如，下面这个中间件把邮件任务[限流](/go/docs/rate-limiting#outside-a-request)为所有 worker 合计每秒 14 个。当任务超出限制时，`rate.Attempt` 返回 `*rate.TooManyAttemptsError`，worker 会把任务释放回队列，直到有可用额度为止：

```go
// jobs/middleware.go
package jobs

import (
	"context"

	"go.laravel.com/rate"
)

func MailRateLimit(ctx context.Context, next func(ctx context.Context) error) error {
	if _, err := rate.Attempt(ctx, "mail", rate.PerSecond(14)); err != nil {
		return err
	}

	return next(ctx)
}
```

`next(ctx)` 运行任务的其余部分并返回它的错误，这让你的中间件可以在 `Handle` 之前和之后运行代码，或者干脆跳过它。中间件的 `ctx` 就是任务的 `ctx`，所以它可以像 `Handle` 那样调用 `queue.AttemptOf(ctx)`，并返回 `queue.Release`、`queue.Delete` 或 `queue.Fail`。

要把任务中的数据（比如用户 ID）传给中间件，请编写一个接收这些数据并返回 `queue.Middleware` 的函数。然后在[为任务分配中间件](#assigning-middleware-to-jobs)时用任务的字段调用它：`SkipUnverifiedUsers(j.UserID)`。例如，下面这个中间件在用户尚未验证邮箱地址时删除任务：

```go
func SkipUnverifiedUsers(userID int64) queue.Middleware {
	return func(ctx context.Context, next func(ctx context.Context) error) error {
		user, err := model.Find[models.User](ctx, userID)
		switch {
		case errors.Is(err, sql.ErrNoRows):
			return queue.Delete()
		case err != nil:
			return err
		case user.EmailVerifiedAt == nil:
			return queue.Delete()
		}

		return next(ctx)
	}
}
```

中间件还可以拦截任务返回的错误。例如，下面这个中间件在 `Handle` 失败时把任务释放回队列，而不是让这次尝试失败：

```go
func ReleaseOnError(ctx context.Context, next func(ctx context.Context) error) error {
	if err := next(ctx); err != nil {
		slog.WarnContext(ctx, "releasing the job after an error", "error", err)

		return queue.Release(time.Minute)
	}

	return nil
}
```

<a name="assigning-middleware-to-jobs"></a>
### 为任务分配中间件

要为任务附加中间件，请添加一个返回这些中间件的 `Middleware` 方法。worker 会在它从队列读取到的任务上调用该方法，所以该方法可以把任务的字段传给中间件：

```go
type SendNewsletter struct {
	UserID      int64
	RetryErrors bool
}

func (j SendNewsletter) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour}
}

func (j SendNewsletter) Middleware() []queue.Middleware {
	return []queue.Middleware{SkipUnverifiedUsers(j.UserID), MailRateLimit}
}

func (j SendNewsletter) Handle(ctx context.Context) error {
	// 发送新闻简报...

	return nil
}
```

任务中间件按列出的顺序运行，所以这里 `SkipUnverifiedUsers` 最先运行，包裹着 `MailRateLimit`，后者又包裹着 `Handle`。

由于 `Middleware` 返回的是切片，你可以像构建其他任何切片一样构建这个列表。要只在满足某个条件时才应用某个中间件，请在 `if` 中追加它：

```go
func (j SendNewsletter) Middleware() []queue.Middleware {
	middleware := []queue.Middleware{SkipUnverifiedUsers(j.UserID)}
	if j.RetryErrors {
		middleware = append(middleware, ReleaseOnError)
	}

	return middleware
}
```

要在多个任务之间共用一组中间件，请从你自己的一个函数中返回它，并在每个任务的 `Middleware` 方法中调用该函数：

```go
func Mail() []queue.Middleware {
	return []queue.Middleware{MailRateLimit, ReleaseOnError}
}

func (j SendNewsletter) Middleware() []queue.Middleware {
	return Mail()
}
```

任务的 [`Timeout`](#job-options) 对它的中间件和 `Handle` 合并计时。无论任务在哪里执行，中间件都会运行，包括在 `sync` 连接上、使用 `DispatchSync` 时，以及在[测试尝试](#testing-a-job)中。

<a name="job-chains"></a>
## 任务链

任务链让你可以指定一系列依次运行的任务。例如，在播客上线之前，你的应用先处理它的音频，然后优化它，最后发布播客。每个任务只有在前一个任务成功之后才会被分发；如果任何一个任务失败，链中剩余的任务就不会运行。按顺序把任务传给 `queue.NewChain`，然后分发这条任务链：

```go
func Publish(r *web.Request) *web.Response {
	podcast, err := model.FromRoute[models.Podcast](r, "podcast")
	if err != nil {
		return web.Fail(err)
	}

	_, err = queue.NewChain(
		jobs.ProcessPodcast{PodcastID: podcast.ID},
		jobs.OptimizePodcast{PodcastID: podcast.ID},
		jobs.ReleasePodcast{PodcastID: podcast.ID},
	).Dispatch(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

当你只有在运行时才知道任务链包含哪些任务时，可以用任务链的 `Then` 方法追加更多任务，它返回任务链的一个副本，并把这些任务添加到末尾。例如，下面这个处理器只在播客尚未转录时才添加转录步骤：

```go
chain := queue.NewChain(jobs.ProcessPodcast{PodcastID: podcast.ID})
if !podcast.Transcribed {
	chain = chain.Then(jobs.TranscribePodcast{PodcastID: podcast.ID})
}

_, err := chain.Then(jobs.ReleasePodcast{PodcastID: podcast.ID}).Dispatch(r)
```

每个任务都保留它所配置的[选项](#job-options)，所以在任务链继续之前，它会自行重试。[释放自己](#releasing-deleting-and-failing)的任务会让任务链暂停，直到它成功；而删除自己的任务则让任务链继续。因为[模型的行已不存在](#models-in-jobs)而被删除的任务会终止任务链，它之后的任务不会运行。

默认情况下，链中的每个任务使用它自己的连接和队列。要把链中的每个任务都发送到同一个连接或队列，请在 `Dispatch` 之前链式调用 `OnConnection`、`OnQueue`、`Delay` 或 `DelayUntil`。`Delay` 延迟的是链中的第一个任务：

```go
_, err := queue.NewChain(
	jobs.ProcessPodcast{PodcastID: podcast.ID},
	jobs.OptimizePodcast{PodcastID: podcast.ID},
).
	OnConnection("redis").
	OnQueue("podcasts").
	Dispatch(r)
```

> [!NOTE]
> 请把任务链中的每个任务都设计成幂等的。如果某个任务成功了，但 worker 未能将链中的下一个任务入队，worker 会重试这个已完成的任务。

<a name="adding-jobs-to-the-chain"></a>
### 向任务链添加任务

正在运行的任务可以通过它的[尝试](#inside-a-job)向当前所在的任务链添加更多任务。`PrependToChain` 插入一个或多个紧接着运行的任务，`AppendToChain` 则把它们添加到任务链的末尾：

```go
func (j ProcessPodcast) Handle(ctx context.Context) error {
	// ...

	attempt := queue.AttemptOf(ctx)

	// 紧接着运行...
	attempt.PrependToChain(TranscribePodcast{PodcastID: j.PodcastID})

	// 在任务链末尾运行...
	attempt.AppendToChain(
		NotifyHosts{PodcastID: j.PodcastID},
		UpdatePodcastFeed{PodcastID: j.PodcastID},
	)

	return nil
}
```

当你向 `PrependToChain` 传入多个任务时，它们会按列出的顺序，在链中任何剩余任务之前运行。只有当前任务成功或删除自己时，添加的任务才会入队。如果当前任务不属于任何任务链，添加任务会开启一条新的任务链。

<a name="chain-failures"></a>
### 任务链失败

当链中的某个任务永久失败时，剩余的任务不会运行。要对任务链的失败做出反应，请向任务链的 `Catch` 传入一个回调：

```go
_, err := queue.NewChain(
	jobs.ProcessPodcast{PodcastID: podcast.ID},
	jobs.OptimizePodcast{PodcastID: podcast.ID},
).
	Catch(jobs.PodcastFailed{PodcastID: podcast.ID}).
	Dispatch(r)
```

与任务一样，回调也是一个结构体，Laravel 会把它与任务链一起存储，直到 worker 需要它，所以请把每个回调与你的任务一起列入 `jobs.All`。给它一个接收失败错误的 `Catch` 方法：

```go
// jobs/podcast_failed.go
package jobs

import (
	"context"

	"go.laravel.com/db"
)

type PodcastFailed struct {
	PodcastID int64
}

func (c PodcastFailed) Catch(ctx context.Context, err error) error {
	_, updateErr := db.Table("podcasts").
		WhereEq("id", c.PodcastID).
		Update(ctx, db.Values{"failure": err.Error()})

	return updateErr
}
```

worker 会立即调用 `Catch`，在运行失败任务的 [`Failed` 方法](#handling-failures)之前。由于回调是内联运行的，而不是作为队列任务运行，所以它们不会被重试，worker 会记录它们返回的任何错误。如果回调的某个模型的行已被删除，worker 会跳过该回调，除非它的 `JobOptions` 方法设置了 `FailWhenMissingModels`，此时会改为记录一个 `*queue.MissingModelsError`。对于耗时较长或需要重试的清理工作，请改为在回调中分发一个任务。

如果你之后[重试了失败的任务](#failed-jobs)并且它成功了，任务链会带着剩余的任务继续执行。

<a name="job-batches"></a>
## 任务批次

Laravel 的任务批处理让你可以并行执行一组任务，并在整个批次完成后运行回调。例如，如果用户上传了一个包含 300 个联系人的 CSV 文件，你可以把导入拆分成三个各处理 100 行的任务，让它们在多个 worker 上并发处理，并在三个任务都完成后把导入标记为完成。

把任务传给 `queue.NewBatch`，然后分发该批次。这里的 `ImportCsv` 是一个导入一段行范围的任务：

```go
func Start(r *web.Request) *web.Response {
	importID, err := r.PathInt("import")
	if err != nil {
		return web.Fail(err)
	}

	batchID, err := queue.NewBatch(
		jobs.ImportCsv{ImportID: importID, From: 1, To: 100},
		jobs.ImportCsv{ImportID: importID, From: 101, To: 200},
		jobs.ImportCsv{ImportID: importID, From: 201, To: 300},
	).
		Name("Import CSV").
		Then(jobs.ImportFinished{ImportID: importID}).
		Catch(jobs.ImportFinished{ImportID: importID}).
		Dispatch(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.Redirect(fmt.Sprintf("/imports/%d/batches/%s", importID, batchID))
}
```

`Dispatch` 会存储批次、分发其中的每个任务，并返回批次的 `queue.BatchID`，你可以用它来[查看批次的进度](#inspecting-batches)。批次中的任务可以按任意顺序完成。要为批次中的每个任务指定路由或延迟，请在 `Dispatch` 之前链式调用 `OnConnection`、`OnQueue`、`Delay` 或 `DelayUntil`，例如 `queue.NewBatch(...).OnQueue("imports").Dispatch(r)`。

<a name="the-batches-tables"></a>
### 批次表

Laravel 在两张数据库表中跟踪批次的进度：`job_batches` 和 `job_batch_jobs`。应用的 `create_jobs_table` 迁移通过 `queue.CreateTables(ctx)` 把它们与 [jobs 表](#the-jobs-table)一起创建，所以请在分发第一个批次之前运行迁移。

无论由哪种队列驱动运行任务，批次记录都存储在你的默认数据库连接上。

<a name="batch-callbacks"></a>
### 批次回调

你可以为批次生命周期中的三个时间点注册[回调](#chain-failures)。与任务链的回调一样，它们是列在 `jobs.All` 中的结构体，worker 会调用与时间点同名的方法：

| 方法 | 调用时机 |
| --- | --- |
| `Then(ctx context.Context) error` | 批次中的每个任务都成功时 |
| `Catch(ctx context.Context, err error) error` | 批次中第一个任务永久失败时 |
| `Finally(ctx context.Context) error` | 每个任务都已结束时，无论它是成功、失败还是被跳过 |

例如，下面这个回调把导入标记为完成，或者记录失败原因：

```go
// jobs/import_finished.go
package jobs

import (
	"context"

	"go.laravel.com/db"
)

type ImportFinished struct {
	ImportID int64
}

func (c ImportFinished) Then(ctx context.Context) error {
	_, err := db.Table("imports").
		WhereEq("id", c.ImportID).
		Update(ctx, db.Values{"completed": true})

	return err
}

func (c ImportFinished) Catch(ctx context.Context, err error) error {
	_, updateErr := db.Table("imports").
		WhereEq("id", c.ImportID).
		Update(ctx, db.Values{"failure": err.Error()})

	return updateErr
}
```

当回调需要批次的任务计数时（例如记录有多少任务失败），它的方法还可以在 `ctx` 之后接收一个 `*queue.Batch`。该批次反映的是回调运行那一刻的状态：

```go
func (c ImportFinished) Finally(ctx context.Context, batch *queue.Batch) error {
	slog.InfoContext(ctx, "import finished",
		"import", c.ImportID,
		"jobs", batch.TotalJobs,
		"failed", batch.FailedJobs,
	)

	return nil
}
```

任务链的回调没有批次，所以接收 `*queue.Batch` 的 `Catch` 方法在那里会收到 nil。你可以多次调用 `Then`、`Catch` 和 `Finally` 来注册更多回调。

<a name="chains-and-batches"></a>
### 任务链与批次

批次可以包含[任务链](#job-chains)。每条任务链依次运行自己的任务，同时与批次中的其他条目并行运行：

```go
_, err := queue.NewBatch(
	queue.NewChain(jobs.ReleasePodcast{PodcastID: 1}, jobs.SendReleaseNotification{PodcastID: 1}),
	queue.NewChain(jobs.ReleasePodcast{PodcastID: 2}, jobs.SendReleaseNotification{PodcastID: 2}),
).Then(jobs.ReleaseFinished{}).Dispatch(r)
```

批次也可以作为任务链中的一个步骤。一旦批次中的每个任务都结束，任务链就会继续前进：

```go
_, err := queue.NewChain(
	jobs.FlushPodcastCache{},
	queue.NewBatch(jobs.ReleasePodcast{PodcastID: 1}, jobs.ReleasePodcast{PodcastID: 2}),
	queue.NewBatch(
		jobs.SendReleaseNotification{PodcastID: 1},
		jobs.SendReleaseNotification{PodcastID: 2},
	),
).Dispatch(r)
```

如果批次被取消（例如其中某个任务失败时），外层的任务链也会停止。

<a name="adding-jobs-and-cancelling-batches"></a>
### 添加任务与取消批次

批次中的任务可以通过它的[尝试](#inside-a-job)向所在批次添加更多任务。对于大型导入，你的处理器可以分发一个只包含单个启动任务的批次，由它在后台拆分文件，而不是在 HTTP 请求期间构建成千上万个任务：

```go
// jobs/split_import.go
package jobs

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/queue"
)

type SplitImport struct {
	ImportID int64
}

func (j SplitImport) Handle(ctx context.Context) error {
	total, err := db.Table("imports").WhereEq("id", j.ImportID).Value[int64](ctx, "total_rows")
	if err != nil {
		return err
	}

	attempt := queue.AttemptOf(ctx)
	for from := int64(1); from <= total; from += 100 {
		attempt.AddToBatch(ImportCsv{ImportID: j.ImportID, From: from, To: from + 99})
	}

	return nil
}
```

批次会保持打开状态，直到所有添加的任务也都结束。要在任务内部取消批次，请调用 `attempt.CancelBatch()`；worker 会跳过所有剩余的待处理任务，批次的 `Then` 回调也不会运行。在任务之外，请用 `queue.CancelBatch(ctx, batchID)` 取消批次。

<a name="inspecting-batches"></a>
### 查看批次

使用 `queue.FindBatch` 可以按 ID 查找批次，并在导入状态页面上报告它的进度。如果不存在匹配的批次，它会返回 false：

```go
func Show(r *web.Request) *web.Response {
	batch, ok, err := queue.FindBatch(r, queue.BatchID(r.PathValue("batch")))
	switch {
	case err != nil:
		return web.Fail(err)
	case !ok:
		return web.Abort(http.StatusNotFound)
	}

	return web.JSON(batch)
}
```

`*queue.Batch` 编码为 JSON 时，除了它的字段之外还带有 `processed_jobs` 和 `progress`，所以你可以把它直接返回给轮询进度条的页面。它包含 `TotalJobs`、`PendingJobs` 和 `FailedJobs`，并提供 `Progress()`（0 到 100 的百分比），以及 `Finished()` 和 `Cancelled()`。

<a name="batch-failures"></a>
### 批次失败

默认情况下，当批次中的任何任务永久失败时，Laravel 会取消该批次，调用它的 `Catch` 回调，并跳过剩余的任务。要在部分任务失败时仍继续处理剩余的任务（比如一个应当保留每一行成功导入数据的导入），请调用 `AllowFailures`：

```go
_, err := queue.NewBatch(importJobs).
	AllowFailures().
	Catch(jobs.ImportFinished{ImportID: importID}).
	Dispatch(r)
```

使用 `AllowFailures` 时，`Catch` 回调在第一次失败时运行，而 `Then` 回调只有在每个失败的任务都已重试并成功之后才运行。你可以用 `queue:retry-batch` 重试批次中所有失败的任务。没有使用 `AllowFailures` 的批次会在第一次失败时被取消，无法以这种方式重试：

```shell
laravel queue:retry-batch 01a1cd68-56b9-78a0-97cb-35ffb6a41b05
```

被重试的任务可能会向已结束的批次添加新任务，或者恢复它的任务链。在这种情况下，批次会保持打开状态，直到这些任务结束，然后再次运行它的 `Finally` 回调，所以请把 `Finally` 回调编写成幂等的。

<a name="pruning-batches"></a>
### 清理批次

已完成的批次记录会一直留在数据库中，直到你清理它们。`queue:prune-batches` 会删除 24 小时之前结束的批次。传入 `--hours` 可以把它们保留更久，并在 `commands/schedule.go` 中把该命令[调度](/go/docs/scheduling)为每天运行：

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Command("queue:prune-batches --hours=48").Daily()
}
```

传入 `--unfinished=N` 可以同时清理超过 `N` 小时的未完成批次，传入 `--cancelled=N` 则清理已取消的批次。只清理你不再打算重试的未完成批次，因为一旦删除，它们的回调就永远不会运行了。

<a name="running-the-worker"></a>
## 运行 worker

使用 `queue:work` 命令启动一个队列 worker，开始处理队列中的任务：

```shell
laravel queue:work
```

worker 会持续运行，直到你停止它，并打印每个任务的名称（不带开头的 `app/`）、结果和耗时：

```text
◆ jobs.ProcessPodcast  412.4ms
▲ jobs.SendInvoice retrying  18.2ms
  the payment service timed out
```

由于 worker 是长期运行的进程，在被重启之前，它们会一直运行启动时的代码。在本地开发期间，你可以使用 `npm run dev`，而不必单独管理一个 worker 终端。它会同时启动你的 Web 服务器、队列 worker、调度器和 Vite 开发服务器，并在你的 Go 代码或 `.env` 文件发生变化时重启服务器和 worker：

```shell
npm run dev
```

<a name="worker-options"></a>
### worker 选项

默认情况下，worker 处理默认连接上的默认队列。你可以传入特定的连接名称，或者按优先级顺序列出多个队列。列出多个队列时，worker 会先清空优先级较高的队列，再从优先级较低的队列中取任务：

```shell
laravel queue:work redis
laravel queue:work --queue=high,default
```

| 选项 | 说明 | 默认值 |
| --- | --- | --- |
| `CONNECTION` | 要处理的队列连接 | 默认连接 |
| `--queue=high,default` | 要处理的队列，按优先级排序 | 连接的默认队列 |
| `--concurrency=4` | 并发处理的任务数量 | `1` |
| `--sleep=3` | 没有可用任务时，再次轮询之前等待的秒数 | `3` |
| `--max-jobs=1000` | 处理这么多任务之后退出 | 无限制 |
| `--max-time=3600` | 运行这么多秒之后退出 | 无限制 |
| `--stop-when-empty` | 所有被监视的队列都为空时退出 | 关闭 |

退出之前，worker 会完成所有正在处理中的任务。

<a name="worker-concurrency"></a>
### worker 并发

要在单个 worker 进程内并发处理多个任务，请传入 `--concurrency`：

```shell
laravel queue:work --concurrency=8
```

每个任务都运行在自己的 goroutine 中，所以并发最适合那些把时间花在等待网络或数据库上的任务。你也可以在一台或多台服务器上运行多个 worker 进程；每个任务只会被一个 worker 领取。

<a name="running-workers-in-production"></a>
### 在生产环境中运行 worker

在生产环境中，请在 systemd 或 Supervisor 这样的进程管理器之下运行队列 worker，这样它们退出后会自动重启：

```ini
# /etc/systemd/system/app-worker.service
[Unit]
Description=Queue worker
After=network.target

[Service]
WorkingDirectory=/srv/app
ExecStart=/srv/app/app queue:work --concurrency=4
Restart=always
KillSignal=SIGTERM
TimeoutStopSec=150

[Install]
WantedBy=multi-user.target
```

当 worker 收到 `SIGTERM` 时，它会停止领取新任务，并等待处理中的任务完成。请把进程管理器的停止超时设置为最长任务 `Timeout` 的两倍以上，这样在最后一次尝试中超时的任务仍有时间运行它的 `Failed` 方法。

如果 worker 被强行终止或它所在的服务器崩溃，大约一分钟后，另一个 worker 会重新领取它处理中的任务。被中断的这次运行计为一次尝试。

<a name="laravel-cloud-workers"></a>
### 在 Laravel Cloud 上运行 worker

使用[托管队列](#laravel-cloud)部署到 [Laravel Cloud](https://laravel.com/cloud) 时，你不需要配置 systemd 或 Supervisor，也不需要手动规划 worker 集群的规模。Laravel Cloud 会持续监控你的队列，并根据队列深度、任务延迟和吞吐量自动伸缩 worker 的并发数。

在流量高峰期间，Laravel Cloud 会启动额外的 worker，在等待时间累积之前消化积压的任务。当你的队列空闲时，worker 可以缩减到零，所以你不必为两次突发之间闲置的计算资源付费。worker 还会在每次部署时自动滚动更新，Laravel Cloud 控制面板会实时显示队列深度、吞吐量和失败的任务。

<a name="restarting-workers"></a>
### 重启 worker

由于 worker 会一直运行启动时的代码，所以每次部署时都要重启它们。运行 `queue:restart` 会通知所有正在运行的 worker 完成当前任务并优雅退出，这样你的进程管理器就可以用新版本启动它们：

```shell
laravel queue:restart
```

重启信号通过默认的[缓存](/go/docs/cache)存储进行协调，所以请使用 `database` 或 `redis` 这样的共享存储。

<a name="pausing-queues"></a>
### 暂停队列

要让 worker 停止从某个特定队列领取任务，而又不关闭 worker（例如在维护期间），请暂停该队列。指定 `connection:queue`，或者只传入队列名称以针对默认连接：

```shell
laravel queue:pause database:emails
laravel queue:pause emails
```

worker 会完成所有已在运行的任务，并让被暂停队列上的新任务原封不动，直到你用 `queue:continue` 恢复它：

```shell
laravel queue:continue database:emails
```

向 `queue:pause` 或 `queue:continue` 传入 `--all`，可以暂停或恢复所有连接上的每个队列。与 `queue:restart` 一样，暂停状态通过默认的缓存存储共享。

<a name="counting-jobs"></a>
### 统计任务数量

要监控队列深度，请在应用的队列上调用 `Sizes`（例如，在一个调度的健康检查中调用，当队列出现积压时提醒你）：

```go
sizes, ok, err := queue.From(ctx).Sizes(ctx, "database", "emails")
if err != nil {
	return err
}

if ok {
	slog.InfoContext(ctx, "emails",
		"pending", sizes.Pending,
		"running", sizes.Reserved,
		"total", sizes.Total(),
	)
}
```

`Pending` 表示已准备好运行的任务数，`Delayed` 表示正在等待延迟结束的任务数，`Reserved` 表示当前正在处理的任务数。对于无法统计任务数量的驱动，`ok` 为 false。

<a name="failed-jobs"></a>
## 失败的任务

事情并不总是按计划进行。当任务永久失败时，Laravel 会把它记录到 `failed_jobs` 表中。运行 `queue:failed` 可以查看失败的任务，最近的排在最前面：

```shell
laravel queue:failed
```

要重试某个失败的任务，请把它的 ID 传给 `queue:retry`，或者传入 `all` 来重试所有失败的任务。被重试的任务会被推回它们原来的连接和队列，尝试次数重新计算：

```shell
laravel queue:retry 01a1cd68-56b9-7d71-b378-e1ee2d238aa1
laravel queue:retry all
```

要删除单个失败的任务，请把它的 ID 传给 `queue:forget`。要清空整张表，请运行 `queue:flush`，或者传入 `--hours=48`，只删除 48 小时之前失败的任务。你可以[调度](/go/docs/scheduling) `queue:flush`，让这张表保持在可管理的大小：

```shell
laravel queue:forget 01a1cd68-56b9-7d71-b378-e1ee2d238aa1
laravel queue:flush --hours=48
```

要删除某个队列中所有待处理的任务（比如误入队的邮件），请运行 `queue:clear`：

```shell
laravel queue:clear database --queue=emails
```

> [!NOTE]
> 使用 [Laravel Cloud 托管队列](#laravel-cloud)时，永久失败的任务在 Laravel Cloud 控制面板中跟踪，而不是在你数据库的 `failed_jobs` 表中。你可以直接在控制面板中查看错误详情和载荷、单个或批量重试失败的任务，以及删除失败记录，无需在服务器上运行命令。

<a name="events"></a>
## 事件

worker 在处理任务的过程中会分发[事件](/go/docs/events)，所以你可以记录任务的耗时，或者把失败的任务上报给你自己的服务。`queue.JobProcessed` 和 `queue.JobFailed` 都有一个类型为 `queue.JobInfo` 的 `Job` 字段，用来描述任务：它的 `ID`、`Name`、`Connection`、`Queue` 以及从 1 开始的 `Attempt` 编号。

`JobProcessed` 在每次尝试之后触发，带有 `Duration` 和 `Outcome`，后者是 `queue.Succeeded`、`queue.Released`、`queue.Deleted`、`queue.Debounced`、`queue.MissingModels`、`queue.Retrying` 或 `queue.Failed` 之一。因为[模型的行被删除](#models-in-jobs)而被 worker 删除的任务会报告 `queue.MissingModels`，所以你可以对这些任务进行计数或告警，而不必让它们失败。例如，下面这个监听器在任务耗时超过 30 秒时记录一条警告：

```go
// listeners/warn_about_slow_jobs.go
package listeners

import (
	"context"
	"log/slog"
	"time"

	"go.laravel.com/queue"
)

func WarnAboutSlowJobs(ctx context.Context, e queue.JobProcessed) error {
	if e.Duration > 30*time.Second {
		slog.WarnContext(ctx, "slow job",
			"job", e.Job.Name,
			"queue", e.Job.Queue,
			"duration", e.Duration,
		)
	}

	return nil
}
```

用 `laravel.Listen(WarnAboutSlowJobs)` 在 `listeners.All` 中注册该监听器。没有任何代码会等待这些监听器，所以 worker 会记录它们返回的任何错误。

`JobFailed` 在任务永久失败、其 `Failed` 方法运行之后触发。由于 worker 已经会记录失败的任务，所以当你需要自定义告警或指标时再监听 `JobFailed`。除了 `Job`，它还提供 `Err`，你可以用 `errors.AsType` 或 `errors.Is` 检查它：

```go
func NotifyOnJobFailure(ctx context.Context, e queue.JobFailed) error {
	reason := "failed"
	if _, ok := errors.AsType[*queue.TimeoutError](e.Err); ok {
		reason = "timed out"
	} else if _, ok := errors.AsType[*queue.MissingModelsError](e.Err); ok {
		reason = "lost its models"
	}

	slog.ErrorContext(ctx, "job "+reason,
		"id", e.Job.ID,
		"job", e.Job.Name,
		"queue", e.Job.Queue,
		"attempt", e.Job.Attempt,
		"error", e.Err,
	)

	return nil
}
```

可以在 `Err` 上匹配的常见错误类型包括：

| 错误类型 | 原因 |
| --- | --- |
| `*queue.TimeoutError` | 这次尝试超出了任务配置的 `Timeout` |
| `*queue.MissingModelsError` | 在设置了 `FailWhenMissingModels` 的任务运行之前，某个[模型字段](#models-in-jobs)对应的数据库行已被删除 |
| `*queue.PanicError` | 任务发生了 panic |
| `*rate.TooManyAttemptsError` | 被限流的任务未能在其 `RetryFor` 窗口到期之前运行 |
| 应用错误 | 从 `Handle` 返回或传给 `queue.Fail(err)` 的任何错误 |

`sync` 连接和 `DispatchSync` 不会分发这些事件。

<a name="writing-a-driver"></a>
## 编写驱动

包可以通过添加自定义驱动来支持更多的队列后端，例如 Cloudflare Queues。实现 `queue.Driver` 来推送、预留和清空任务，实现 `queue.Reserved` 来管理每个被预留任务的租约和完成。Laravel 的 worker 负责处理重试、超时和失败任务的记录，并每隔 `queue.Heartbeat` 按 `queue.Lease` 时长为活跃的预留续期，所以驱动只需管理任务的存储和预留。

下面是一个针对 Cloudflare Queues HTTP pull API 的示例驱动，使用了 Laravel 的 [HTTP 客户端](/go/docs/http-client)：

```go
// cloudflare/driver.go
package cloudflare

import (
	"context"
	"fmt"
	"time"

	"go.laravel.com/httpclient"
	"go.laravel.com/queue"
)

type Driver struct {
	accountID string
	token     string
	http      *httpclient.Client
}

func New(accountID, token string) *Driver {
	return &Driver{accountID: accountID, token: token, http: httpclient.New(httpclient.Options{})}
}

func (d *Driver) queueAPI(queue string) *httpclient.Client {
	endpoint := fmt.Sprintf(
		"https://api.cloudflare.com/client/v4/accounts/%s/queues/%s",
		d.accountID,
		queue,
	)

	return d.http.
		BaseURL(endpoint).
		Token(d.token).
		AcceptJSON().
		EnsureSuccessful()
}

type pullResult struct {
	Result struct {
		Messages []struct {
			Body     string `json:"body"`
			Attempts int    `json:"attempts"`
			LeaseID  string `json:"lease_id"`
		} `json:"messages"`
	} `json:"result"`
}

type ackResult struct {
	Result struct {
		AckCount   int `json:"ackCount"`
		RetryCount int `json:"retryCount"`
	} `json:"result"`
}

func (d *Driver) Push(ctx context.Context, queue string, payload []byte, delay time.Duration) error {
	_, err := d.queueAPI(queue).
		JSON(map[string]any{
			"body":          string(payload),
			"content_type":  "text",
			"delay_seconds": int(delay.Seconds()),
		}).
		Post(ctx, "/messages")

	return err
}

func (d *Driver) Reserve(ctx context.Context, queues []string) (queue.Reserved, error) {
	for _, name := range queues {
		res, err := d.queueAPI(name).
			JSON(map[string]any{
				"batch_size":            1,
				"visibility_timeout_ms": queue.Lease.Milliseconds(),
			}).
			Post(ctx, "/messages/pull")
		if err != nil {
			return nil, err
		}

		pulled, err := res.JSON[pullResult]()
		if err != nil {
			return nil, err
		}

		if len(pulled.Result.Messages) > 0 {
			message := pulled.Result.Messages[0]

			return &Job{
				driver:   d,
				queue:    name,
				payload:  []byte(message.Body),
				attempts: message.Attempts,
				leaseID:  message.LeaseID,
			}, nil
		}
	}

	return nil, nil
}

func (d *Driver) Clear(ctx context.Context, queue string) (int64, error) {
	_, err := d.queueAPI(queue).
		JSON(map[string]any{"delete_messages_permanently": true}).
		Post(ctx, "/purge")

	return 0, err
}

type Job struct {
	driver   *Driver
	queue    string
	payload  []byte
	attempts int
	leaseID  string
}

func (j *Job) Queue() string   { return j.queue }
func (j *Job) Payload() []byte { return j.payload }
func (j *Job) Attempts() int   { return j.attempts }

func (j *Job) Renew(ctx context.Context) (bool, error) {
	// Cloudflare Queues 在拉取时设置可见性窗口，而不是按租约续期...
	return true, nil
}

func (j *Job) Delete(ctx context.Context) (bool, error) {
	acked, err := j.ack(ctx, map[string]any{
		"acks": []map[string]any{{"lease_id": j.leaseID}},
	})

	return acked.Result.AckCount > 0, err
}

func (j *Job) Release(ctx context.Context, delay time.Duration) (bool, error) {
	acked, err := j.ack(ctx, map[string]any{
		"retries": []map[string]any{{
			"lease_id":      j.leaseID,
			"delay_seconds": int(delay.Seconds()),
		}},
	})

	return acked.Result.RetryCount > 0, err
}

func (j *Job) ack(ctx context.Context, body map[string]any) (ackResult, error) {
	res, err := j.driver.queueAPI(j.queue).JSON(body).Post(ctx, "/messages/ack")
	if err != nil {
		return ackResult{}, err
	}

	return res.JSON[ackResult]()
}
```

如果预留已经失效并且另一个 worker 领取了该任务，请从 `Renew`、`Delete` 或 `Release` 返回 false，这会告诉当前 worker 不要再碰它。你还可以实现 `queue.BulkPusher` 以支持批量推送，实现 `queue.Sizer` 以报告 `queue.Sizes`；如果你的后端自己记录失败的任务，还可以在被预留的任务上实现 `queue.Failer`。

在 `bootstrap/app.go` 中选项的 `Register` 函数（或某个包的 `Register` 方法）里添加一个使用你的驱动的连接，并从 `app.Env()` 读取驱动所需的设置：

```go
// bootstrap/app.go
Register: func(app *laravel.Registrar) error {
	app.QueueConnection("cloudflare", queue.Connection{
		Driver: cloudflare.New(
			app.Env().String("CLOUDFLARE_ACCOUNT_ID", ""),
			app.Env().String("CLOUDFLARE_API_TOKEN", ""),
		),
		Queue: "emails-queue-id",
	})

	return nil
},
```

设置 `QUEUE_CONNECTION=cloudflare` 即可把它作为默认连接。包通过 `Registrar.Jobs` 列出它自己的任务类型，与应用的 `Options.Jobs` 并列。

要检查你的驱动是否遵守了 worker 所依赖的约定，请在驱动的测试中针对真实的后端运行 `queuetest.TestDriver`：

```go
func TestTheDriverKeepsTheContract(t *testing.T) {
	driver := cloudflare.New(
		os.Getenv("CLOUDFLARE_ACCOUNT_ID"),
		os.Getenv("CLOUDFLARE_API_TOKEN"),
	)

	queuetest.TestDriver(t, driver)
}
```

> [!NOTE]
> 在应用的整个生命周期内，Laravel 会在每次分发和每个 worker goroutine 之间共享每个连接的驱动值，所以它的方法必须是并发安全的。基于 TCP 协议构建的驱动应当持有一个连接池或一个可自动重连的客户端；基于 HTTP 客户端构建的驱动应当像示例那样，持有一个由 `httpclient.New` 创建的客户端，它会在多个请求之间复用连接。

<a name="testing"></a>
## 测试

测试分发任务的代码时，你通常希望验证正确的任务已经入队而不实际执行它，然后再单独测试任务的逻辑。

在测试中，Laravel 默认把所有任务路由到 `sync` 连接，即使任务、任务链、批次或队列通知指定了其他连接。除非你模拟了队列，否则分发的任务会立即执行。要[针对真实的队列进行测试](#testing-the-worker)，请用 `laraveltest.Queue` 给测试指定一个队列连接。

<a name="faking-the-queue"></a>
### 模拟队列

用测试的客户端调用 `queuetest.New`，可以拦截分发的任务，而不推送或执行它们，然后针对返回的fake进行断言：

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/queuetest"

	"app/jobs"
	"app/models"
	"app/tests"
)

func TestUploadingAPodcastQueuesItForProcessing(t *testing.T) {
	client := tests.New(t)
	queued := queuetest.New(client)

	client.Post("/podcasts", url.Values{"title": {"Episode 1"}}).AssertRedirect("/podcasts")

	podcast, err := model.Query[models.Podcast]().WhereEq("title", "Episode 1").First(client.Context())
	if err != nil {
		t.Fatal(err)
	}

	queued.AssertPushed[jobs.ProcessPodcast]()
	queued.AssertPushedTimes[jobs.ProcessPodcast](1)

	queued.AssertPushed(func(job queuetest.Job[jobs.ProcessPodcast]) bool {
		return job.Job.PodcastID == podcast.ID && job.Delay == 0
	})
}
```

匹配函数会收到一个 `queuetest.Job`，它在 `Job` 中保存着任务，同时带有任务的 `ID`、`Connection`、`Queue` 和 `Delay`。`Connection` 反映的是分发时请求的连接，`Delay` 是一个 `time.Duration`，所以你可以直接比较它（`job.Delay == 10*time.Minute`）。你还可以用 `AssertNotPushed[T]()`（它接收同样的可选匹配函数）和 `AssertNothingPushed()` 进行断言，`Pushed[T]()` 则返回某个类型已记录的任务。

fake 会遵循数据库事务，只在提交之后才记录任务。它还会像队列那样存储并读回每个任务，所以队列无法存储的任务会让你的测试立即失败。

要只模拟特定的任务类型，或者模拟除某些任务之外的所有任务，请传入 `queuetest.Only` 或 `queuetest.Except`，并附上每种类型的一个值。没有被模拟的任务会正常分发：

```go
queued := queuetest.New(client, queuetest.Only(jobs.ProcessPodcast{}))
queued := queuetest.New(client, queuetest.Except(jobs.SendInvoice{}))
```

<a name="testing-a-job"></a>
### 测试任务

要直接测试任务的 `Handle` 方法，请用 `client.Attempt` 执行单次尝试，并对结果进行断言。例如，下面这个测试验证 [`ProcessPodcast` 任务](#releasing-deleting-and-failing)在上传尚未完成时会释放自己：

```go
func TestUploadingPodcastsAreReleased(t *testing.T) {
	client := tests.New(t)

	podcast := models.Podcast{Title: "Episode 1"}
	if err := model.Create(client.Context(), &podcast); err != nil {
		t.Fatal(err)
	}

	client.Attempt(jobs.ProcessPodcast{PodcastID: podcast.ID}).
		AssertReleasedAfter(30 * time.Second)
}
```

任务会像在 worker 上那样经过它的[中间件](#job-middleware)，并访问测试应用的[服务](#services-in-jobs)。要测试一个为发票扣款的任务而不真的向任何人扣款，请把账单客户端替换为一个与模拟服务商通信的客户端，如[替换依赖](/go/docs/testing#replacing-dependencies)所示：

```go
client := tests.New(t)
services.From(client.Context()).Billing = fakeBilling

client.Attempt(jobs.ChargeInvoice{InvoiceID: 42}).AssertSucceeded()
```

传入 `queuetest.Number(3)` 可以为 `Number()` 模拟特定的重试次数。可用的结果断言包括 `AssertSucceeded`、`AssertReleased`、`AssertReleasedAfter`、`AssertDeleted`、`AssertFailed` 以及 `AssertFailedWith(target)`，后者用 `errors.Is` 检查错误。测试尝试只运行一次，不会重试，也不会调用 `Failed`。

<a name="testing-chains"></a>
### 测试任务链

[队列 fake](#faking-the-queue)会把每条任务链与它的第一个任务一起记录。使用 `AssertChained`，传入第一个任务的类型以及链中每个后续任务类型的一个值，来验证任务链的顺序：

```go
queued := queuetest.New(client)

client.Post("/orders/42/ship", nil).AssertRedirect("/orders/42")

queued.AssertChained[jobs.ShipOrder](jobs.RecordShipment{}, jobs.UpdateInventory{})
```

要检查链中后续任务的载荷，请在 `AssertPushed` 内部读取已记录任务的 `Chain`：

```go
queued.AssertPushed(func(job queuetest.Job[jobs.ShipOrder]) bool {
	if len(job.Chain) == 0 {
		return false
	}

	next, ok := job.Chain[0].(jobs.RecordShipment)

	return ok && next.OrderID == 42
})
```

`AssertPushedWithoutChain[T]()` 检查某个任务是单独分发的，其后没有任务链。

要测试一个[动态修改其任务链](#adding-jobs-to-the-chain)的任务，请用 [`client.Attempt`](#testing-a-job) 运行它，并调用 `AssertChained`，按它们将要运行的顺序传入每个被添加任务类型的一个值。结果的 `Chained` 字段保存着被添加的任务本身，所以你可以检查它们的字段：

```go
client.Attempt(jobs.ProcessPodcast{PodcastID: podcast.ID}).
	AssertSucceeded().
	AssertChained(jobs.TranscribePodcast{}, jobs.NotifyHosts{}, jobs.UpdatePodcastFeed{})
```

<a name="testing-batches"></a>
### 测试批次

[队列 fake](#faking-the-queue)会拦截分发的批次，既不写入批次表，也不执行其中的任务。使用 `AssertBatched` 对已分发的批次进行断言：

```go
queued := queuetest.New(client)

client.Post("/imports/7/start", nil)

queued.AssertBatched(func(batch queue.Batched) bool {
	if batch.Name != "Import CSV" || len(batch.Jobs) != 3 {
		return false
	}

	first, ok := batch.Jobs[0].(jobs.ImportCsv)

	return ok && first.From == 1 && first.To == 100
})
```

在匹配函数内部，你还可以检查批次的 `Then`、`Catch` 和 `Finally` 回调以及 `AllowFailures`。调用 `queued.AssertBatchCount(n)` 可以检查分发了多少个批次，调用 `queued.AssertNothingBatched()` 可以验证没有分发任何批次。

由于fake不会运行批次回调，你可以用 `client.Context()` 直接调用回调的方法来测试它，当方法需要 `*queue.Batch` 时自行构建一个：

```go
batch := &queue.Batch{TotalJobs: 3}

if err := (jobs.ImportFinished{ImportID: 7}).Finally(client.Context(), batch); err != nil {
	t.Fatal(err)
}
```

要测试一个向所在批次添加任务或取消批次的任务，请把 `queuetest.InBatch()` 传给 `client.Attempt`，然后读取结果的 `AddedToBatch` 或调用 `AssertBatchCancelled()`。例如，下面这个测试检查 [`SplitImport`](#adding-jobs-and-cancelling-batches) 会为一个 300 行的导入添加三个任务，以及 `ImportCsv` 在它的导入已被删除时会取消所在批次：

```go
// 导入 7 有 300 行...

result := client.Attempt(jobs.SplitImport{ImportID: 7}, queuetest.InBatch()).AssertSucceeded()

if len(result.AddedToBatch) != 3 {
	t.Fatalf("SplitImport added %d jobs, want 3", len(result.AddedToBatch))
}

client.Attempt(jobs.ImportCsv{ImportID: 404, From: 1, To: 100}, queuetest.InBatch()).
	AssertBatchCancelled()
```

<a name="testing-the-worker"></a>
### 测试 worker

要端到端地测试任务，请在测试数据库中运行迁移，并用 `laraveltest.Queue` 把任务发送到 `database` 连接。这样任务在被分发时不会运行，而是在 `jobs` 表中等待，直到测试运行 worker：

```go
func TestQueuedPodcastsAreProcessed(t *testing.T) {
	client := tests.New(t, laraveltest.Queue("database"))

	if _, err := queue.Dispatch(client.Context(), jobs.ProcessPodcast{PodcastID: 42}); err != nil {
		t.Fatal(err)
	}

	client.Command("queue:work --stop-when-empty").AssertSuccessful()
	client.AssertDatabaseCount("jobs", 0)
}
```
