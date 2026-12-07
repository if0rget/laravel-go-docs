# 链路追踪

- [简介](#introduction)
- [导出链路](#exporting-traces)
    - [Sentry](#sentry)
    - [采样](#sampling)
- [哪些内容会被追踪](#whats-traced)
    - [span 导出哪些内容](#what-spans-export)
- [自定义 span](#your-own-spans)
- [跨服务的链路](#traces-across-services)
- [用其他方式导出](#exporting-another-way)

<a name="introduction"></a>
## 简介

当某个页面或 API 端点很慢时，链路（trace）能准确地告诉你时间花在了哪里。每个请求都会产生一条时间线，由每次数据库查询、缓存操作和外发 HTTP 请求对应的带计时的 span 组成，这样你就能看出哪一步耗时最长。Laravel 使用 [OpenTelemetry](https://opentelemetry.io) 把链路导出到任何接受 OTLP 的工具，比如 Sentry 或 Grafana。

你不需要手动给应用埋点就能上手。请求、控制台命令、队列任务、数据库查询，以及[哪些内容会被追踪](#whats-traced)中列出的其他所有内容都已经会记录 span，所以只要设置好导出器的端点，链路就会开始出现在你的追踪工具中。

<a name="exporting-traces"></a>
## 导出链路

要导出链路，在 `.env` 文件中配置 OpenTelemetry 的标准环境变量。一旦配置了端点，Laravel 就会开始导出链路：

```ini
OTEL_SERVICE_NAME=storefront
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

要在本地试用链路追踪，你可以在 Docker 中运行 [Jaeger](https://www.jaegertracing.io)。它在上面的端点接收链路，并在 `http://localhost:16686` 提供它的 UI：

```shell
docker run --rm -p 4318:4318 -p 16686:16686 jaegertracing/jaeger
```

下面是大多数应用会配置的环境变量：

| 变量 | 作用 |
| --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | 发送链路的基础 URL。Laravel 会在后面追加 `/v1/traces`。 |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | 发送链路的完整 URL，不再给基础 URL 追加 `/v1/traces`。 |
| `OTEL_EXPORTER_OTLP_HEADERS`、`OTEL_EXPORTER_OTLP_TRACES_HEADERS` | 要包含的请求头（例如 API 密钥：`x-api-key=secret`）。 |
| `OTEL_SERVICE_NAME` | 追踪工具用来给链路分组的服务名称。默认为 `APP_NAME`。 |
| `OTEL_RESOURCE_ATTRIBUTES` | 额外的服务属性（例如 `deployment.environment.name=production`）。 |
| `OTEL_SDK_DISABLED` | 设为 `true` 可以在不删除端点配置的情况下禁用导出。 |

Laravel 在后台批量导出 span，所以传入的请求永远不必等待你的追踪工具。如果该工具无法访问，你的应用会继续运行并记录一条警告。在控制台命令退出或服务器关闭之前，Laravel 会导出所有仍在等待的 span。在你配置端点之前，Laravel 根本不会记录 span，所以链路追踪不会给你的应用带来任何开销。

<a name="sentry"></a>
### Sentry

[Sentry](https://sentry.io) 通过 OTLP 接收链路。在项目设置的 **Client Keys (DSN)** 下找到项目的 OTLP traces 端点和公钥，然后把它们添加到 `.env` 文件中：

```ini
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://o123456.ingest.us.sentry.io/api/7891011/integration/otlp/v1/traces
OTEL_EXPORTER_OTLP_TRACES_HEADERS="x-sentry-auth=sentry sentry_key=your-public-key"
```

要把错误也转发到 Sentry，请查阅日志指南中关于 [Sentry](/go/docs/logging#sentry) 的章节。

<a name="sampling"></a>
### 采样

默认情况下，Laravel 会导出每一条链路。在繁忙的生产应用上，导出每一条链路的成本可能很高，所以你可以配置一个采样器，只保留其中一定比例：

```ini
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

使用这些设置时，Laravel 会保留源自你的服务的链路中的 10%。当请求延续的是来自另一个服务的已有链路时，Laravel 会改为遵循那个服务的采样决定，所以链路永远不会被拦腰截断。

<a name="whats-traced"></a>
## 哪些内容会被追踪

Laravel 遵循 OpenTelemetry 的语义约定给每个 span 命名并附加属性：

| Span | 名称 |
| --- | --- |
| 每个 HTTP 请求，[健康检查路由](/go/docs/routing#the-health-route)除外 | 方法和路由（`GET /users/{user}`）；对于标准方法之外的方法，则为 `HTTP` 和路由 |
| 每个[控制台命令](/go/docs/console)，[长时间运行的命令](/go/docs/console#long-running-commands)除外 | 命令的名称（`reports:generate`）|
| [队列任务](/go/docs/queues)的每次尝试 | 任务（job）的名称 |
| 每个[调度任务](/go/docs/scheduling) | 调度任务的名称 |
| 每个 [tick](/go/docs/tasks#ticks) | tick 的名称 |
| 每个用 `r.Background` 或 `laravel.Background` 启动的[后台任务](/go/docs/tasks#background-work) | `background` |
| [工作流运行](/go/docs/workflows#how-a-run-advances)的每次推进 | `workflow` 和工作流的名称（`workflow orders.checkout`）|
| [工作流步骤](/go/docs/workflows#steps)的每次尝试 | `step` 和步骤的名称（`step charge card`）|
| [外发 HTTP 请求](/go/docs/http-client)的每次尝试 | HTTP 方法（`GET`），或 `HTTP` |
| 每条[数据库](/go/docs/database)查询 | SQL 操作和表（`SELECT orders`）；没有适用的表时只有操作 |
| 每个被开启、提交或回滚的[数据库事务](/go/docs/database#transactions) | `BEGIN`、`COMMIT` 或 `ROLLBACK` |
| 每次[缓存](/go/docs/cache)操作 | 操作名称（`cache.get`）|
| 每个 [Redis](/go/docs/redis) 命令、管道或事务 | 命令名称（`GET`），或 `PIPELINE` 或 `MULTI` |
| 每封被渲染和发送的[邮件](/go/docs/mail#tracing-and-logging) | `mail.render` 或 `mail.send` |
| 每条发送的[短信](/go/docs/sms) | `sms.send` |

在下列情况下，Laravel 会把 span 标记为失败：请求返回 `5xx` 状态码；命令以错误退出；任务（job）的某次尝试、调度任务、tick、后台任务、工作流运行或工作流步骤失败；数据库查询、缓存操作、Redis 命令、邮件发送或短信发送失败；或者外发请求收到 `4xx` 或 `5xx` 响应，或根本没有收到响应。缓存读取到的值无法解码为你所要求的类型时，也算失败。

外发请求被重试时，每次尝试都是一个独立的 span，并且每次都会发送自己的 `traceparent`。例如，一个先收到 `503`、重试后收到 `200` 的请求会显示为一个失败的 `GET` span 后面跟着一个成功的 span，其中第二个会把 `http.request.resend_count` 记录为 `1`。

<a name="what-spans-export"></a>
### span 导出哪些内容

链路往往会离开你的基础设施，进入某个托管工具，所以 Laravel 不会让用户的数据进入链路。span 永远不会包含绑定的查询参数、Redis 命令的参数、缓存的值、邮箱地址、邮件主题和正文、短信的手机号码和文本，以及外发请求的响应体：

- 查询的 `db.query.text` 是把每个字面量都替换为 `?` 之后的 SQL，所以 `where email = 'taylor@laravel.com'` 导出为 `where email = ?`。像 `$1` 这样的占位符保持你写的样子。
- 外发请求的 `url.full` 会略去用户名和密码，并把查询字符串中的每个值替换为 `REDACTED`，所以 `?token=abc` 导出为 `?token=REDACTED`。
- 当 Laravel 自身的某个操作失败时，span 会把失败的种类记录为 `error.type`，并记录一段不含任何数据的简短描述，比如表示 PostgreSQL 无法转换某个值的 `database error 22P02`，以及 `redis error WRONGTYPE`、`HTTP 404`、`timeout`、`cache decode failed` 或 `Resend rejected the email with HTTP 422`。如果请求、命令或任务（job）的 span 上的错误包装了这类失败之一（例如你以 `fmt.Errorf("charge: %w", err)` 返回的错误），同样的描述会取代该错误的消息。
- JSON 错误可能会引用它无法处理的值，因此被记录为 `JSON error`，并把 `error.type` 设为 `json`。这包括载荷已无法解码的队列任务、无法编码的 JSON 响应，以及你自己的代码包装的任何 `encoding/json` 错误。
- 来自你自己代码的其他任何错误都会保留它的消息（比如 `the payment gateway timed out`），并把 `error.type` 设为 `_OTHER`，因为这条消息是你写的。

完整的错误仍然会到达你的日志和[错误上报](/go/docs/errors#reporting-errors)，所以你可以在那里看到到底出了什么问题。

Laravel 自己的日志行只会把 ID、计数、耗时、状态、名称以及以简短描述表示的错误导出到 span 事件中，而 log 邮件传输和 log 短信传输对每条消息的预览只留在你的日志里。第三方包通过 `slog` 记录的日志行也只留在你的日志里，因为 Laravel 无法判断它们引用了什么。你自己记录的日志行会按你写的原样导出，URL 路径、路由参数和缓存键也是如此，所以不要把机密信息放进去。

当查询返回行时（例如使用 `QueryContext`），它的 span 会一直保持打开，直到这些行被关闭，这样 span 就覆盖了读取它们所花的时间。Redis span 还会记录服务器的地址、端口和数据库编号，方便你分辨是哪台服务器执行了慢命令。

启用 OpenTelemetry 链路追踪后，JSON 日志行还会包含活动 span 的 `trace_id` 和 `span_id`，这样日志工具可以直接链接到对应的链路。

Laravel 通过你传入的 `context.Context` 找到当前的 span，所以只有当你用请求、命令、任务（job）或[自定义 span](#your-own-spans) 的上下文来调用查询、缓存操作或外发请求时，它才会出现在链路中。请把 `r`，或者你的命令或任务（job）收到的 `ctx`，一路传递给实际干活的代码。新建的 `context.Background()` 既不携带 span，也不携带你的应用，所以用它执行的查询不会出现在任何链路中。

<a name="your-own-spans"></a>
## 自定义 span

Laravel 内置的 span 能告诉你哪条查询慢，但不能告诉你是你自己代码的哪一部分触发了它。要在链路中看到你自己的函数，用 `tracing.Start` 把它们包在自定义 span 里。你的 span 会成为当前请求或命令 span 的子 span，而你用 `tracing.Start` 返回的上下文执行的任何查询或外发请求，都会成为你的 span 的子 span。

例如，下面这个函数为每周摘要邮件找出某个用户最受欢迎的文章：

```go
package digest

import (
	"context"

	"go.laravel.com/model"
	"go.laravel.com/tracing"

	"app/models"
)

func PopularPosts(ctx context.Context, user models.User) ([]models.Post, error) {
	ctx, span := tracing.Start(ctx, "PopularPosts", "user.id", user.ID)
	defer span.End()

	return model.Query[models.Post]().
		WhereEq("user_id", user.ID).
		WhereGt("votes", 100).
		OrderByDesc("votes").
		Limit(5).
		Get(ctx)
}
```

span 只记录你传给 `tracing.Start` 的属性。你可以像 `slog` 那样传入键值对（`"user.id", user.ID`）、`slog.Attr` 值，或 OpenTelemetry 的 `attribute.KeyValue` 值。这个 span 记录了用户的 ID，而用户邮箱地址这类敏感字段则不会进入你的链路。返回的 `tracing.Span` 是 OpenTelemetry 的 `trace.Span` 的别名，所以你可以在工作进行过程中用 `span.SetAttributes` 添加属性，或者用 `span.SetStatus(codes.Error, err.Error())` 把 span 标记为失败。

你用某个 span 的上下文[记录](/go/docs/logging)的任何消息，只要级别达到或高于你配置的日志级别，都会作为事件附加到该 span 上。你用 [`task` 包](/go/docs/tasks)运行的工作，以及用 `r.Background` 或 `laravel.Background` 启动的[后台工作](/go/docs/context#background-work)，都会留在启动它的那个 span 之内。

[长时间运行的命令](/go/docs/console#long-running-commands)没有自己的 span，所以 Laravel 不会追踪它的查询。在长时间运行的命令内部，`tracing.Start` 开启的是一条新链路而不是子 span，所以你可以为每一轮工作各启动一个 span。例如，如果你的 `feeds:watch` 命令每五分钟刷新一次订阅源，它在每一轮调用的函数可以启动一个 span，这样每次刷新都会作为一条独立的链路出现：

```go
func refresh(ctx context.Context) error {
	ctx, span := tracing.Start(ctx, "feeds:refresh")
	defer span.End()

	return refreshFeeds(ctx)
}
```

在这个例子中，`refreshFeeds` 代表你的应用自己的代码，它抓取每个订阅源并存储其中的新文章。

<a name="traces-across-services"></a>
## 跨服务的链路

当一个服务调用另一个服务时，Laravel 会使用 W3C Trace Context 请求头自动传播链路。带有 `traceparent` 请求头的传入请求会延续上游的那条链路，而每个[外发 HTTP 请求](/go/docs/http-client)都会发送 `traceparent` 请求头，让下游服务可以加入你的链路。

[队列任务](/go/docs/queues)也会延续分发它的请求或命令的链路，即使该任务是由另一台服务器上的 worker 处理的。[任务链](/go/docs/queues#job-chains)中的每个任务都会延续它前一个任务的链路。同样，当[调度器](/go/docs/scheduling)运行一个被调度的控制台命令时，Laravel 会把该命令的 span 挂在调度任务之下，这样整个 `schedule:run` 就出现在同一条链路中。由于 `schedule:work` 是一个没有自己 span 的长时间运行的命令，它执行的每个任务都会开启自己的链路，任务的命令则挂在其下。Laravel 通过 `TRACEPARENT` 和 `TRACESTATE` 环境变量传递链路上下文，所以读取这些变量的外部程序或 shell 命令会自动加入同一条链路。

<a name="exporting-another-way"></a>
## 用其他方式导出

`OTEL_*` 环境变量配置的是一个基于 HTTP 的 OTLP 导出器。如果你需要别的导出器，比如来自追踪服务商的 Go 模块的导出器，或用于本地调试的 stdout 导出器，请构建你自己的 OpenTelemetry tracer provider。首先，把 OpenTelemetry 的 SDK 和导出器添加到你的模块：

```shell
go get go.opentelemetry.io/otel/sdk go.opentelemetry.io/otel/exporters/stdout/stdouttrace
```

然后在 `main.go` 中把你的 provider 设置为 `TracerProvider` 选项。例如，下面这个 provider 会把每个 span 打印到终端，方便你在本地检查 span 的属性：

```go
package main

import (
	"log"

	laravel "go.laravel.com"
	"go.opentelemetry.io/otel/exporters/stdout/stdouttrace"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"

	"app/bootstrap"
)

func main() {
	options := bootstrap.Options()

	exporter, err := stdouttrace.New(stdouttrace.WithPrettyPrint())
	if err != nil {
		log.Fatal(err)
	}
	options.TracerProvider = sdktrace.NewTracerProvider(sdktrace.WithBatcher(exporter))

	laravel.Run(options)
}
```

设置了 provider 之后，Laravel 会用它来代替 `OTEL_*` 导出器，并在应用退出时干净地关闭它。在 `main.go` 而不是 `bootstrap/app.go` 中设置 provider，可以避免你的测试打印 span。

由于 `main` 是在 Laravel 读取 `.env` 之前构建你的 provider 的，OpenTelemetry 的 SDK 只会从进程的环境中读取 `OTEL_SERVICE_NAME` 和 `OTEL_TRACES_SAMPLER` 这类变量，而不会从你的 `.env` 文件中读取。要改为在代码中给服务命名，用 `sdktrace.WithResource` 给 provider 传入一个 resource。
