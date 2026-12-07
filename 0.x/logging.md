# 日志

- [简介](#introduction)
- [配置](#configuration)
    - [日志级别](#log-levels)
    - [格式](#formats)
    - [通道](#channels)
    - [通道的级别与格式](#channel-levels-and-formats)
- [写入日志消息](#writing-log-messages)
    - [结构化字段](#structured-fields)
- [请求上下文](#request-context)
    - [请求 ID](#request-ids)
    - [命令、任务（job）与调度任务](#command-context)
    - [添加上下文](#adding-context)
- [错误与 panic](#errors-and-panics)
- [框架日志行](#framework-log-lines)
- [把日志发送到别处](#sending-logs-elsewhere)
    - [Sentry](#sentry)

<a name="introduction"></a>
## 简介

为了帮你在出问题时弄清应用内部发生了什么，Laravel 开箱即用地提供了结构化日志。你可以把日志消息写到标准错误、按天滚动的日志文件，或同时写到两者，格式可以是纯文本或 JSON。Laravel 会自动给每一行日志打上写出它的请求、命令或任务（job）的标签，这样你就能在繁忙的生产日志中追踪某一次操作。

你用 Go 的结构化日志库 `log/slog` 写入日志消息。应用启动时，Laravel 会把它的 logger 设为默认的 `slog` logger，所以你使用的每个通过 `slog` 记录日志的包，都会以相同的格式写入相同的通道。

<a name="configuration"></a>
## 配置

新应用的 `.env` 文件把 Laravel 配置为将 `info` 及以上级别的消息写到标准错误。除非你启用 `daily` 通道，否则 Laravel 不会写日志文件。

```ini
LOG_CHANNEL=stderr
LOG_LEVEL=info
```

Laravel 在配置日志时会读取下面这些环境变量：

| 变量 | 设置内容 | 默认值 |
| --- | --- | --- |
| `LOG_LEVEL` | 要写入的消息的[级别](#log-levels)，可附带按包覆盖的设置，比如 `info,sms=debug` | `info` |
| `LOG_FORMAT` | [格式](#formats)：`text` 或 `json` | `text` |
| `LOG_CHANNEL` | 要写入的[通道](#channels)（例如 `stderr,daily`）| `stderr` |
| `LOG_DAILY_LEVEL`、`LOG_STDERR_LEVEL`、`LOG_STDOUT_LEVEL` | [通道自己的级别](#channel-levels-and-formats) | `LOG_LEVEL` |
| `LOG_DAILY_FORMAT`、`LOG_STDERR_FORMAT`、`LOG_STDOUT_FORMAT` | [通道自己的格式](#channel-levels-and-formats) | `LOG_FORMAT` |
| `LOG_DAILY_DAYS` | `daily` 通道保留多少天的文件，`0` 表示全部保留 | `14` |

<a name="log-levels"></a>
### 日志级别

日志级别控制 Laravel 记录哪些消息：`debug`、`info`、`warning` 或 `error`。Laravel 会写入所配置级别及以上的消息，所以 `info` 会记录 `info`、`warning` 和 `error` 消息，并丢弃 `debug` 消息。

这个级别对你自己的消息和 Laravel 的消息同样生效。例如，设置 `LOG_LEVEL=debug` 还会显示应用执行的每条数据库查询，以及 Laravel 以 `debug` 级别写出的其他[框架日志行](#framework-log-lines)。

你还可以为特定的包设置不同的级别，方法是在 `LOG_LEVEL` 后面追加以逗号分隔的 `package=level` 条目。每个包名既可以匹配完整的导入路径，也可以匹配它末尾的若干路径段。例如，下面的设置让大多数日志保持在 `info`，为 `app/orders` 启用 `debug` 日志，并把 `sms` 提高到 `warning`：

```ini
LOG_LEVEL=info,app/orders=debug,sms=warning
```

<a name="formats"></a>
### 格式

`text` 格式把每条消息写成一行 `key=value` 对，本地开发时在终端里很容易阅读。`json` 格式每行写一个 JSON 对象，在生产环境中由日志服务收集并索引你的字段时非常合适：

```ini
LOG_FORMAT=json
```

每一行 JSON 都以消息的 UTC `time`、小写的 `level`（`debug`、`info`、`warning` 或 `error`）和 `message` 开头，后面是该记录的结构化字段，以及当前活动的请求、命令、任务（job）或调度任务的标签。你用 `log.With` [添加到上下文](#adding-context)的值出现在 `context` 之下。例如，一个在请求期间记录订单的处理器会在单独一行上写出下面这个 JSON 对象（这里为了便于阅读而排成了多行）：

```json
{
    "time": "2026-11-10T03:53:15.478213Z",
    "level": "info",
    "message": "Order placed.",
    "order": 1042,
    "total": 4999,
    "request_id": "ab42b08da41e7b2ddd21a1bf552b06d7",
    "context": {
        "tenant": "acme"
    }
}
```

在 [Laravel Cloud](https://laravel.com/cloud) 上，`laravel-cloud-socket` 通道会把同样的 JSON 行发送到 Cloud 的 Logs 页面。当启用了[链路追踪](/go/docs/tracing)且有活动的 span 时，JSON 行还会包含 `trace_id` 和 `span_id`，方便你在日志和链路之间跳转。

<a name="channels"></a>
### 通道

通道控制 Laravel 把日志写到哪里：

| 通道 | 目的地 |
| --- | --- |
| `stderr` | 标准错误，进程管理器和容器从这里收集日志。默认通道。 |
| `stdout` | 标准输出。 |
| `daily` | `storage/logs` 中每天一个文件（比如 `laravel-2026-11-12.log`）。 |

要同时写入多个通道，在 `LOG_CHANNEL` 中用逗号分隔通道名称。

<a name="channel-levels-and-formats"></a>
### 通道的级别与格式

默认情况下，`LOG_LEVEL` 和 `LOG_FORMAT` 适用于每个通道。要给某个通道设置不同的最低级别，设置 `LOG_DAILY_LEVEL`、`LOG_STDERR_LEVEL` 或 `LOG_STDOUT_LEVEL`。

如果你想在本地保留一份警告和错误的副本，在 `.env` 文件中把 `daily` 加入 `LOG_CHANNEL`。下面的配置让 `info` 及以上级别的消息继续写到标准错误，但只把警告和错误保存到磁盘：

```ini
LOG_CHANNEL=stderr,daily
LOG_LEVEL=info
LOG_DAILY_LEVEL=warning
```

要给某个通道设置自己的格式，设置 `LOG_DAILY_FORMAT`、`LOG_STDERR_FORMAT` 或 `LOG_STDOUT_FORMAT`。例如，下面的配置让 `stderr` 保持文本格式，同时以 JSON 写入每日文件：

```ini
LOG_CHANNEL=stderr,daily
LOG_FORMAT=text
LOG_DAILY_FORMAT=json
```

<a name="writing-log-messages"></a>
## 写入日志消息

你可以用 `log/slog` 中的函数在应用的任何地方写入日志消息。每个日志级别对应一个函数：

```go
slog.DebugContext(ctx, "Looking up the user.")
slog.InfoContext(ctx, "Order placed.")
slog.WarnContext(ctx, "The mail provider is slow.")
slog.ErrorContext(ctx, "The welcome email couldn't be sent.")
```

在处理器中把请求 `r` 作为上下文传入，在其他地方则传入你的代码收到的 `ctx`。这样每条消息都会自动包含当前请求、命令或任务（job）的[上下文](#request-context)，你不需要手动记录请求 ID。不带上下文记录的消息（例如用 `slog.Info`）不会携带这些信息，所以请始终使用名称以 `Context` 结尾的函数。

<a name="structured-fields"></a>
### 结构化字段

当日志消息涉及某条具体的记录（比如订单或用户）时，把它的细节作为结构化字段传入，而不是把它们格式化进消息文本。文本始终不变的消息才是你可以搜索和计数的消息。每个字段都是一个键后面跟着它的值。例如，下面这个处理器记录客户下的每一笔订单：

```go
package orders

import (
	"log/slog"

	"go.laravel.com/web"

	"app/store"
)

func Store(r *web.Request) *web.Response {
	var form struct {
		Product int `json:"product"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}

	order, err := store.PlaceOrder(r, form.Product)
	if err != nil {
		return web.Fail(err)
	}

	slog.InfoContext(r, "Order placed.", "order", order.ID, "total", order.Total)

	return web.Created(order)
}
```

在 `text` 格式中，字段出现在消息之后。在 `json` 格式中，每个字段都成为一个 JSON 键，所以你的日志服务可以搜索出与订单 `1042` 相关的每一行：

```text
time=2026-11-10T03:53:15.478Z level=INFO msg="Order placed." order=1042 total=4999 request_id=ab42b08da41e7b2ddd21a1bf552b06d7
```

要把几个相关的字段嵌套在同一个键之下（比如客户的 ID 和邮箱地址），使用 `slog.Group`。在 `text` 格式中，分组的名称会作为其中每个键的前缀（`customer.id=7`）：

```go
slog.InfoContext(r, "Order placed.",
	"order", order.ID,
	slog.Group("customer", "id", order.UserID, "email", order.Email),
)
```

<a name="request-context"></a>
## 请求上下文

由于你的应用会并发处理许多请求，来自不同请求的日志行会交错在一起。为了帮你追踪单个请求，Laravel 给每个请求分配一个 ID，并把它以 `request_id` 的形式添加到每一条用该请求的上下文记录的消息中，无论消息来自你的应用还是某个包：

```text
time=2026-11-10T03:53:15.478Z level=INFO msg="Looking up the user." request_id=4bf92f3577b34da6a3ce929d0e0e4736
```

请求结束时，Laravel 还会写一行日志记录它的[状态和耗时](#framework-log-lines)。

<a name="request-ids"></a>
### 请求 ID

每个响应都在 `X-Request-Id` 响应头中包含它的请求 ID，所以当用户报告错误时，你可以在日志中搜索这个 ID。如果请求到达时已经带有 `X-Request-Id` 请求头（例如来自负载均衡器），Laravel 会保留它。要在处理器内读取请求 ID，调用 `r.ID()`：

```go
func Show(r *web.Request) *web.Response {
	return web.Text("Your request was " + r.ID())
}
```

在只收到上下文的代码中（比如处理器调用的服务），请改用 `web.RequestID(ctx)`。

<a name="command-context"></a>
### 命令、任务（job）与调度任务

在 HTTP 请求之外运行的工作同样会被打上标签。每一行用[控制台命令](/go/docs/console)的上下文记录的日志都会记录该命令的名称：

```text
time=2026-11-10T04:00:00.112Z level=INFO msg="Generating the monthly report." command=reports:generate
```

`serve`、`schedule:work` 和 `queue:work` 这类[长时间运行的命令](/go/docs/console#long-running-commands)不会用自己的名称给日志行打标签。相反，它们运行的每个请求、[调度任务](/go/docs/scheduling)、[tick](/go/docs/tasks#ticks)、[队列任务](/go/docs/queues)或[工作流](/go/docs/workflows)会各自给自己的日志行打标签：调度任务把它的名称记录为 `task`，tick 把它的名称记录为 `tick`，任务（job）把它的名称和 ID 记录为 `job` 和 `job_id`，工作流把它的名称和运行 ID 记录为 `workflow` 和 `workflow_run`（运行某个步骤时还有 `step` 和 `attempt`）。

<a name="adding-context"></a>
### 添加上下文

有时请求期间写出的每一行日志都应该包含某些共同的信息，比如多租户应用中的当前租户。你用 Laravel 的 `log` 包中的 `log.With` 添加到请求上下文的任何值，都会自动附加到之后用该上下文记录的每一行日志上。[中间件](/go/docs/middleware)是添加它的好地方：

```go
package middleware

import (
	"strings"

	"go.laravel.com/log"
	"go.laravel.com/web"
)

func IdentifyTenant(r *web.Request, next web.Next) *web.Response {
	tenant, _, _ := strings.Cut(r.Host, ".")

	return next(r.WithContext(log.With(r, "tenant", tenant)))
}
```

这个值会出现在请求所调用代码的日志行中、请求上报的错误中，以及请求分发的[队列任务](/go/docs/queues)中。在 `text` 格式中，这个值出现在消息自身的字段之后；在 `json` 格式中，它出现在 `context` 之下：

```text
time=2026-11-10T03:53:15.478Z level=INFO msg="Order placed." order=1042 total=4999 request_id=ab42b08da41e7b2ddd21a1bf552b06d7 tenant=acme
```

Laravel 为每个已完成的请求写的那一行日志，使用的是请求开始时的上下文，所以这一行带有请求的 ID，但不带中间件添加的值。要存储一个值而不把它写进日志，请改用 [`log.WithHidden`](/go/docs/context#hidden-values)。想进一步了解，请查阅上下文指南中关于[用于日志行和任务的值](/go/docs/context#adding-to-the-context)的章节。

<a name="errors-and-panics"></a>
## 错误与 panic

[错误处理程序](/go/docs/errors)以 `error` 级别记录每一次 `5xx` 服务器故障，记录内容包括错误的消息、请求的方法和路径，以及请求上下文。由于 Go 的错误不带调用栈，这一行还包含一个 `location` 字段，记录处理器或中间件调用 `web.Fail` 时所在的文件和行号，以及一个 `type` 字段，记录错误的 Go 类型。处理器发生 panic 时，`location` 是发生 panic 的那一行，并且日志行还包含 panic 的 `stack`，从那一行开始：

```text
time=2026-11-10T03:53:15.478Z level=ERROR msg="charge declined" method=POST path=/orders location=/srv/app/handlers/orders/orders.go:42 type=*errors.errorString request_id=6f1c0a9d2b3e4f5a8c7d9e0f1a2b3c4d
time=2026-11-10T03:54:02.031Z level=ERROR msg="panic: runtime error: index out of range [3] with length 3" method=GET path=/reports location=/srv/app/handlers/reports/reports.go:27 type=*web.PanicError stack="goroutine 34 [running]:\n…" request_id=0b7e2d4c9a1f4e6b8d3c5a7f9e1b2d4c
```

错误处理程序只记录 `5xx` 故障。`404` 或验证失败这类客户端错误属于预期结果，不会产生 `error` 日志行。要把某个特定的服务器错误也排除在日志之外，请[忽略它](/go/docs/errors#ignoring-errors)。

当你处理了一个错误并继续执行时，应该上报它，而不是自己记录它。在处理器中调用 [`r.Report`](/go/docs/errors#reporting-and-carrying-on)，在其他代码中调用 `laravel.Report(ctx, err)`，Laravel 会记录该错误并把它传给你的错误追踪服务。

<a name="framework-log-lines"></a>
## 框架日志行

Laravel 也会记录它自己的活动。这些日志行大多以 `debug` 级别写出，所以在默认的 `info` 级别下它们不会出现。要查看它们，把 `LOG_LEVEL` 设置为 `debug`：

```ini
LOG_LEVEL=debug
```

| 消息 | 级别 | 记录内容 |
| --- | --- | --- |
| 方法、路径和状态码（例如 `GET /users/7 200`）| 本地为 `info`，其他环境为 `debug` | 每个已完成的请求，包含 `status` 和 `duration_ms`。发往[健康检查路由](/go/docs/routing#the-health-route)的请求始终以 `debug` 级别记录。 |
| `command finished` | `debug` | 每个已完成的[控制台命令](/go/docs/console)，包含 `exit_code` 和 `duration_ms` |
| 任务（job）或调度任务的错误 | `error` | [队列任务](/go/docs/queues)每次失败的尝试（包含 `attempt`），以及每个失败的[调度任务](/go/docs/scheduling) |
| `a workflow step failed and will be tried again` | `warning` | [工作流](/go/docs/workflows)步骤每次失败且将被重试的尝试，包含 `workflow`、`workflow_run`、`step`、`attempt` 和 `error` |
| 方法、URL 和状态码（例如 `GET https://api.example.com/rates 200`）| `debug` | 每个已完成的[外发请求](/go/docs/http-client#logging)，包含 `status` 或 `error` 以及 `duration_ms` |
| `cache hit`、`cache missed`、`cache written`、`cache forgotten` | `debug` | [缓存](/go/docs/cache#logging)读取、写入或移除的每个键 |
| `mail sent` | `debug` | [mailer](/go/docs/mail#tracing-and-logging) 发送的每封邮件，包含 `mailer`、`id` 和 `mailable` |
| `SMS sent` | `debug` | [短信](/go/docs/sms)发送器发送的每条短信，包含 `sender` 和 `id` |
| `Slack message posted` | `debug` | 发布的每条 [Slack](/go/docs/slack) 消息，包含 `route` |
| `process finished` | `debug` | 应用运行的每个[进程](/go/docs/processes)，包含 `program`、`exit_code` 和 `duration_ms` |
| `query` | `debug` | 每条[数据库](/go/docs/database#logging-queries)语句，包含 `sql` 和 `duration_ms` |

开发期间，在 `APP_ENV=local` 且使用 `text` 格式时，Laravel 会把标准错误和标准输出上的请求日志行缩短为方法、状态码、路径和耗时。每日文件则保留所有字段：

```text
GET     200  /users/7  1.5ms
```

如果你想隐藏请求日志行，把 `LOG_LEVEL` 提高到 `warning`。你仍然会看到每一个被上报的错误。

只有当 `APP_ENV` 为 `local` 时，请求日志行才以 `info` 级别记录。在生产环境中，托管平台的访问日志通常已经记录了每个请求，所以 Laravel 以 `debug` 级别记录这些行，以免每个请求被写两次。如果你的应用前面没有任何东西保存访问日志，你可以把这些行重新打开：

```ini
LOG_LEVEL=info,web=debug
```

<a name="sending-logs-elsewhere"></a>
## 把日志发送到别处

通道把日志写到标准输出或本地文件，但你可能还想把错误转发给一个会提醒团队的外部追踪服务。任何提供了 `slog.Handler` 的服务都可以通过 `bootstrap/app.go` 中的 `LogHandler` 选项接收你的日志。你的函数会以 `next` 的形式收到应用自己的 handler，并返回一个既把每条记录传给 `next`、也传给该服务的 handler，就像 [Sentry](#sentry) 示例所展示的那样。

如果你更想完全替换这些通道，可以用 `Logger` 选项给应用一个它自己的 logger。用 `web.LogHandler` 包装它的 handler，它会给每一行添加请求 ID、命令、任务（job）或调度任务，以及[你添加的值](#adding-context)。你提供的 logger 会忽略 `LOG_` 变量：

```go
Logger: slog.New(web.LogHandler(slog.NewJSONHandler(os.Stdout, nil))),
```

[包](/go/docs/packages)也可以在它的 `Register` 方法中用 `app.LogHandler` 添加 handler。想进一步了解如何从包中添加 handler，请查阅包开发指南中关于[日志](/go/docs/packages#logging)的章节。如果你想导出的是分布式链路而不是日志消息，请查阅[链路追踪指南](/go/docs/tracing)。

<a name="sentry"></a>
### Sentry

要把错误发送到 [Sentry](https://sentry.io)，把 Sentry 的 Go SDK 及其 `slog` handler 添加到你的应用：

```shell
go get github.com/getsentry/sentry-go github.com/getsentry/sentry-go/slog
```

然后在 `bootstrap/app.go` 中用 `LogHandler` 选项初始化 Sentry，并为错误注册它的 handler：

```go
package bootstrap

import (
	"context"
	"log/slog"
	"time"

	"github.com/getsentry/sentry-go"
	sentryslog "github.com/getsentry/sentry-go/slog"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/web"
)

func Options() laravel.Options {
	return laravel.Options{
		LogHandler: errorTracking,

		// ...
	}
}

func errorTracking(next slog.Handler, env *config.Env) (slog.Handler, error) {
	transport := sentry.NewHTTPSyncTransport()
	transport.Timeout = 3 * time.Second

	err := sentry.Init(sentry.ClientOptions{
		Dsn:         env.String("SENTRY_DSN", ""),
		Environment: env.String("APP_ENV", "production"),
		Transport:   transport,
	})
	if err != nil {
		return nil, err
	}

	errors := sentryslog.Option{
		LogLevel: []slog.Level{slog.LevelError},
	}.NewSentryHandler(context.Background())

	return slog.NewMultiHandler(next, web.LogHandler(errors)), nil
}
```

请在 `LogHandler` 中初始化 Sentry，而不是在 `services.New` 中。Laravel 先构建 logger，再构建你的服务，而 Sentry 的 handler 是通过创建该 handler 时已存在的客户端来发送的。这个函数会收到 `.env` 文件中的值，所以 `SENTRY_DSN` 是从那里读取的。当 `SENTRY_DSN` 为空时（例如在开发和测试中），Sentry 什么也不发送；而无效的 `SENTRY_DSN` 会让你的应用无法启动。

由于错误处理程序以 `error` 级别记录每一次服务器故障，故障会作为日志行到达 Sentry，与你自己记录的错误放在一起。用 `web.LogHandler` 包装 Sentry 的 handler，可以让每一行都带上请求 ID、任务（job）或调度任务，以及[你添加到请求上下文的值](#adding-context)。

要让每个服务器错误还在 Sentry 中创建一个带调用栈的 issue，从你的[上报钩子](/go/docs/errors#reporting-errors)发送该错误。请求、`r.Report` 或 `laravel.Report` 上报的每个服务器错误，以及导致命令、队列任务或调度任务失败的错误，Laravel 都会用它来调用这个钩子。下面这个钩子用请求的 ID 以及你添加到请求上下文的值给错误打标签：

```go
package bootstrap

import (
	"context"

	"github.com/getsentry/sentry-go"

	"go.laravel.com/log"
	"go.laravel.com/web"
)

func reportError(ctx context.Context, err error) {
	sentry.WithScope(func(scope *sentry.Scope) {
		if id := web.RequestID(ctx); id != "" {
			scope.SetTag("request_id", id)
		}
		for _, attr := range log.Attrs(ctx) {
			scope.SetTag(attr.Key, attr.Value.String())
		}

		sentry.CaptureException(err)
	})
}
```

然后在 `bootstrap/app.go` 中用 `Errors: web.Errors{Report: reportError}` 设置这个钩子。同步传输会在钩子返回之前发送每个 issue，所以即使部署在错误发生后立刻停止了服务器，错误也不会丢失。要把链路也导出到 Sentry，请查阅链路追踪指南中关于 [Sentry](/go/docs/tracing#sentry) 的章节。
