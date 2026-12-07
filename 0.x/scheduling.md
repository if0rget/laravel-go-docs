# 任务调度

- [简介](#introduction)
- [定义调度](#defining-schedules)
    - [调度命令和程序](#scheduling-commands-and-programs)
    - [调度队列任务](#scheduling-queued-jobs)
- [运行调度器](#running-the-scheduler)
    - [在本地运行调度器](#running-the-scheduler-locally)
    - [列出任务](#listing-tasks)
- [频率与约束](#frequencies-and-constraints)
    - [其他约束](#additional-constraints)
    - [时区](#timezones)
- [避免重叠](#preventing-overlap)
- [只在一个运行器上运行](#running-on-one-runner)
    - [为任务命名](#naming-tasks)
- [按顺序运行任务](#running-tasks-in-order)
- [亚分钟级任务](#sub-minute-tasks)
    - [中断亚分钟级任务](#interrupting-sub-minute-tasks)
- [任务输出](#task-output)
- [任务钩子](#task-hooks)
- [事件](#events)
- [在包中调度](#scheduling-from-packages)
- [测试](#testing)

<a name="introduction"></a>
## 简介

应用中有些工作是按时间触发的，而不是为了响应请求，例如发送每周摘要，或者每晚删除过期记录。过去，你可能会在服务器上为每一个这样的任务编写一条 cron 条目。这样一来，调度就保存在服务器上而不在版本控制中，每次想查看或修改它，你都得登录服务器。

Laravel 的调度器让你可以在应用代码中定义调度，就放在它所运行的命令旁边。调度会经过代码评审，并随应用的其余部分一起部署，而你的服务器只需要一条 cron 条目，用来每分钟运行一次调度器。

<a name="defining-schedules"></a>
## 定义调度

新应用在 `commands/schedule.go` 的 `Schedule` 函数中定义调度，`bootstrap/app.go` 会把它作为 `Options.Schedule` 传给应用。例如，下面这个调度每天午夜调用一个函数来清空一张表：

```go
package commands

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/schedule"
)

func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Call("prune-recent-users", func(ctx context.Context) error {
		_, err := db.Table("recent_users").Delete(ctx)

		return err
	}).Daily()
}
```

`Call` 接收任务的名称和要运行的函数。这个名称用于在 `schedule:list`、日志以及调度器的锁中标识该任务。如果函数返回错误或发生 panic，任务即告失败。

任务每次运行时，它的函数都会收到一个自己的 `ctx`，其中携带着你的应用。传递这个 `ctx` 即可访问数据库、队列，以及通过 `services.From(ctx)` 访问应用的[服务](/go/docs/services)。例如，下面这个任务每小时把到期的发票同步到你的账单服务商：

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Call("sync-invoices", func(ctx context.Context) error {
		return services.From(ctx).Billing.SyncDueInvoices(ctx)
	}).Hourly()
}
```

这里的 `Billing` 代表你自己的账单客户端，由 `services/services.go` 中的 `services.New` 构建。

`Schedule` 函数同样会收到一个上下文，所以调度本身也可以依赖你的设置。例如，你可以只在启用了账单功能时才同步发票，并在账单设置指定的时间执行：

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	billing := services.From(ctx).Billing

	if billing.SyncEnabled {
		s.Call("sync-invoices", billing.SyncDueInvoices).DailyAt(billing.SyncAt)
	}
}
```

Laravel 自身的设置也可以通过 `config.From(ctx)` 获取。

<a name="scheduling-commands-and-programs"></a>
### 调度命令和程序

除了函数之外，你还可以调度自己的[控制台命令](/go/docs/console#writing-commands)和其他程序。`Command` 会在应用的一个新进程中运行你的某个命令。命令行的写法与你在 `laravel` 之后输入的内容相同。调度器会像 shell 那样把这一行拆分成单词，但它并不会启动 shell，所以 `$HOME` 和 `*` 会原样传给命令：

```go
s.Command("emails:send Taylor --force").DailyAt("08:00")
```

当某个参数是由代码计算得出时（比如来自配置的值），请把该值放在命令行之后传入。调度器会原样添加这些参数，所以空格、引号和 `$` 都不需要转义。要运行其他程序，请使用 `Exec`，它接收程序名称，后面跟着程序的参数：

```go
s.Command("backup:run --disk", config.From(ctx).Filesystems.Default).Daily()
s.Exec("node", "scripts/report.js").Hourly()
```

如果命令行需要用到 shell 的管道或重定向，请使用 `Shell`：

```go
s.Shell("node scripts/report.js | gzip > storage/report.gz").Daily()
```

只能把你自己编写的命令行传给 `Shell`，绝不要传入用户输入。每个进程都在应用的基础目录中运行，所以相对路径从那里算起。

<a name="scheduling-queued-jobs"></a>
### 调度队列任务

被调度的函数运行在 `schedule:run` 进程内部，因此一次部署或崩溃可能会让函数中途停止。对于耗时超过几秒的工作，请用 `Job` 调度一个[队列任务（job）](/go/docs/queues)。任务到期时，调度器会把这个 job 推送到你的队列，由 worker 来运行它：

```go
s.Job(jobs.SendWeeklyDigest{}).WeeklyOn(time.Monday, "08:00")
```

使用 `OnQueue` 和 `OnConnection` 可以覆盖 job 的默认队列或队列连接：

```go
s.Job(jobs.SendWeeklyDigest{}).
	OnConnection("redis").
	OnQueue("emails").
	WeeklyOn(time.Monday, "08:00")
```

和其他任何要分发的 job 一样，请把该 job 的类型列入 `jobs.All`。

<a name="running-the-scheduler"></a>
## 运行调度器

`schedule:run` 命令会启动当前这一分钟内到期的所有任务。在服务器上添加一条 cron 条目，使用你构建好的二进制文件每分钟运行它一次：

```cron
* * * * * cd /path/to/your-app && ./app schedule:run >> /dev/null 2>&1
```

到期的任务会同时运行，`schedule:run` 会等它们全部完成后才退出。如果某个任务失败，调度器会记录错误，照常运行其他任务，然后以状态码 1 退出。调度器不会补跑它错过的分钟（例如服务器宕机期间）。

> [!NOTE]
> 在 [Laravel Cloud](https://laravel.com/cloud) 上，Cloud 会替你的应用运行调度器，所以你不需要 cron 条目。

<a name="running-the-scheduler-locally"></a>
### 在本地运行调度器

你通常不会在本地机器上添加 cron 条目。可以改为运行 `schedule:work`，它会在每分钟开始时运行到期的任务并显示其输出，直到你停止它：

```shell
laravel schedule:work
```

<a name="listing-tasks"></a>
### 列出任务

要查看每个任务及其调度和下次运行时间（UTC），请运行 `schedule:list`。加上 `-v` 可以显示每个任务的完整命令行，加上 `--json` 则输出可供其他工具读取的格式：

```shell
laravel schedule:list
```

<a name="frequencies-and-constraints"></a>
## 频率与约束

调度器以 UTC 来计算 cron 表达式、星期几以及时间窗口。除非你为任务指定了其他频率，否则它每分钟运行一次。你可以选用以下任意频率方法：

| 方法 | 调度 |
| --- | --- |
| `Cron("*/5 8-17 * * MON-FRI")` | 自定义的五字段 cron 表达式 |
| `EverySecond()`、`EveryFiveSeconds()`、`EveryThirtySeconds()` 等 | 每分钟内运行多次，详见[亚分钟级任务](#sub-minute-tasks) |
| `EveryMinute()` | 每分钟 |
| `EveryTwoMinutes()`、`EveryFiveMinutes()`、`EveryFifteenMinutes()` 等 | 每隔几分钟 |
| `Hourly()`、`HourlyAt(17)` | 每小时，在第 0 分钟或指定的分钟 |
| `EveryTwoHours()`、`EverySixHours()` 等 | 每隔几小时，从午夜起算 |
| `Daily()`、`DailyAt("13:00")` | 每天，在午夜或指定的时间 |
| `TwiceDaily(1, 13)`、`TwiceDailyAt(1, 13, 15)` | 每天在指定的两个小时，在第 0 分钟或指定的分钟 |
| `Weekly()`、`WeeklyOn(time.Monday, "08:00")` | 周日午夜，或指定的星期几和时间 |
| `Monthly()`、`MonthlyOn(4, "15:00")` | 每月第一天午夜，或指定的日期和时间 |
| `DaysOfMonth(1, 10, 20)` | 每月指定的几天，在午夜 |
| `TwiceMonthly(1, 16, "13:00")` | 每月的两天，在指定的时间 |
| `LastDayOfMonth("15:00")` | 每月最后一天，在指定的时间 |
| `Quarterly()`、`QuarterlyOn(4, "14:00")` | 一月、四月、七月和十月的第一天午夜，或这些月份中指定的日期和时间 |
| `Yearly()`、`YearlyOn(time.June, 1, "17:00")` | 1 月 1 日午夜，或指定的月、日和时间 |

你可以用 `Weekdays`、`Weekends`，或者 `Mondays` 到 `Sundays`，把频率限定在一周中的某几天。`Days(time.Sunday, time.Wednesday)` 选择你指定的那几天，`At("13:00")` 设置一天中的时间。下面这个任务在每周一 13:00 运行：

```go
s.Command("reports:generate").Weekly().Mondays().At("13:00")
```

<a name="additional-constraints"></a>
### 其他约束

有时任务只应在特定时间运行，比如在工作时间内发送邮件。`Between` 让任务只在某个时间窗口内运行，`UnlessBetween` 则让任务在某个时间窗口内跳过。这两个方法都包含结束时间，并且窗口可以跨越午夜（例如 `23:00` 到 `04:00`）：

```go
s.Command("emails:send").Hourly().Between("08:00", "17:00")
```

`Environments` 让任务只在给定的[环境](/go/docs/configuration#determining-the-current-environment)中运行，环境由 `APP_ENV` 设定：

```go
s.Command("emails:send").Daily().Environments("staging", "production")
```

`When` 让任务只在你提供的函数返回 `true` 时运行，`Skip` 则在其函数返回 `true` 时跳过任务。如果你添加了多个 `When` 函数，只有当它们全部返回 `true` 时任务才会运行。函数返回错误会让任务失败。例如，下面这个任务会跳过圣诞节当天：

```go
s.Command("emails:send").Daily().Skip(func(ctx context.Context) (bool, error) {
	_, month, day := date.Now(ctx).UTC().Date()

	return month == time.December && day == 25, nil
})
```

<a name="timezones"></a>
### 时区

调度器以 UTC 计算所有时间。如果任务必须在夏令时切换前后始终遵循某个本地时区（例如全年都在芝加哥时间上午 8:00 发送报告），请把两个候选的 UTC 小时都加入调度，并在 `When` 判断函数中检查本地小时：

```go
chicago, _ := time.LoadLocation("America/Chicago")

s.Command("reports:send").TwiceDaily(13, 14).When(func(ctx context.Context) (bool, error) {
	return date.Now(ctx).In(chicago).Hour() == 8, nil
})
```

<a name="preventing-overlap"></a>
## 避免重叠

默认情况下，即使任务的上一次运行仍在进行，它也会再次启动。要在前一次运行尚未结束时跳过本次运行，请使用 `WithoutOverlapping`：

```go
s.Command("emails:send").EveryMinute().WithoutOverlapping()
```

`WithoutOverlapping` 在任务运行期间会在你的[缓存](/go/docs/cache)中持有一把锁。每次 `schedule:run` 都是一个独立的进程，所以这把锁需要一个所有进程共享的存储，例如带有锁表的 [`database` 存储](/go/docs/cache#the-database-store)。`memory` 存储把锁保存在单个进程内部，下一分钟的 `schedule:run` 看不到它。如果你在 `memory` 存储上使用锁，`schedule:list` 会向你发出警告。

如果你的默认缓存存储不是所有进程共享的，可以用 `UseCache` 把调度器的锁保存到另一个存储中。把 [`cache.Use`](/go/docs/cache#using-several-stores) 返回的存储传给它，所有任务的锁就都会存放在那里：

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.UseCache(cache.Use("database"))

	s.Command("emails:send").EveryMinute().WithoutOverlapping()
}
```

锁会在 24 小时后过期，以防崩溃导致它残留下来。要选择更短的时间，请使用 `WithoutOverlappingFor`，并传入一个比任务最长运行时间更长的时长：

```go
s.Call("prune-recent-users", pruneRecentUsers).EveryMinute().WithoutOverlappingFor(10 * time.Minute)
```

如果崩溃导致某个任务的锁残留，`schedule:clear-cache` 命令可以释放所有任务的重叠锁。只应在从崩溃中恢复时运行它，因为它同样会释放仍在运行的任务的锁：

```shell
laravel schedule:clear-cache
```

<a name="running-on-one-runner"></a>
## 只在一个运行器上运行

当 `schedule:run` 在多台服务器上运行时，每台服务器都会运行每一个任务。例如，如果有三台服务器运行调度器，你的周五晚间报告就会被生成三次。`OnOneRunner` 让每分钟只有一台服务器运行该任务：

```go
s.Command("reports:generate").Fridays().At("17:00").OnOneRunner()
```

最先到达该任务的服务器会在缓存中为这一分钟获取一把锁，其他服务器则跳过该任务。所有服务器必须共享同一个缓存存储，所以请按照[避免重叠](#preventing-overlap)中的说明设置好存储。

`OnOneRunner` 并不能阻止耗时较长的任务与下一分钟的运行发生重叠，所以当一次运行可能超过一分钟时，请把它与 `WithoutOverlapping` 结合使用。

<a name="naming-tasks"></a>
### 为任务命名

服务器通过任务的名称、调度以及它运行的命令来识别任务。job 对应的任务以该 job 的类型命名，所以如果你用不同的值多次调度同一种 job 类型，请用 `Name` 给每个任务起一个独立的名称。否则，服务器无法区分这些任务，其中只有一个会运行：

```go
s.Job(jobs.SendDigest{Plan: "pro"}).Name("pro-digest").Daily().OnOneRunner()
s.Job(jobs.SendDigest{Plan: "free"}).Name("free-digest").Daily().OnOneRunner()
```

<a name="running-tasks-in-order"></a>
## 按顺序运行任务

到期的任务按你定义的顺序启动，但它们是同时运行的，所以完成的先后顺序并不确定。有时后面的任务需要前面任务的结果，例如只有在账目核对完成之后才发送对账单。把前面的任务标记为 `Blocking`，在它之后定义的任务就会等它完成：

```go
s.Command("reports:generate").Hourly()
s.Command("accounts:reconcile").Hourly().Blocking()
s.Command("statements:send").Hourly()
```

这里，`statements:send` 会等待 `accounts:reconcile` 完成，但 `accounts:reconcile` 不会等待在它之前启动的 `reports:generate`。如果若干步骤必须始终一起运行，请把它们放进同一个函数或命令中。

<a name="sub-minute-tasks"></a>
## 亚分钟级任务

cron 最多每分钟启动一次 `schedule:run`，但被调度的任务最频繁可以每秒运行一次：

```go
s.Command("orders:sync").EveryTenSeconds()
```

当亚分钟级任务到期时，`schedule:run` 会在这一分钟的剩余时间内保持运行，并在其间重复执行该任务。其他频率方法仍然决定在哪些分钟运行，所以 `EveryTenSeconds().Weekdays()` 只在工作日重复执行。如果某次重复到期时上一次运行仍在进行，调度器会跳过这次重复。对于较长的工作，请[调度一个队列任务](#scheduling-queued-jobs)，以保持亚分钟级任务简短；当多台服务器运行调度器时，请使用 [`OnOneRunner`](#running-on-one-runner)。

对于需要在每个服务器进程内部重复执行的工作（比如刷出缓冲在内存中的计数），请改用 [tick](/go/docs/tasks#ticks)。tick 运行在 `serve` 内部，不需要 cron 条目。

<a name="interrupting-sub-minute-tasks"></a>
### 中断亚分钟级任务

由于亚分钟级任务到期时 `schedule:run` 会在这一分钟的剩余时间内保持运行，所以在你部署之前启动的那次运行会继续用旧的构建重复执行任务，直到这一分钟结束。要让它更早停止，请在部署脚本中、新的二进制文件就位之后，加入 `schedule:interrupt` 命令：

```shell
./app schedule:interrupt
```

每台服务器上每个正在进行的 `schedule:run` 都会在一秒内注意到这个信号。它不再启动新的重复执行，等待已经在运行的任务完成，然后退出。下一分钟的 `schedule:run` 会使用你的新二进制文件。这个信号通过与调度器的[重叠锁](#preventing-overlap)相同的缓存存储传递，所以该存储必须是所有进程共享的，例如 `database` 或 `redis`，而不能是 `memory`。

<a name="task-output"></a>
## 任务输出

调度器会丢弃命令、程序或 shell 命令打印的内容。要保留输出，请使用 `SendOutputTo`（用输出替换文件的内容）或 `AppendOutputTo`（把输出追加到文件末尾）。相对路径从应用的基础目录算起，并且文件所在的目录必须已经存在：

```go
s.Command("emails:send").Daily().SendOutputTo("storage/logs/emails.log")

s.Command("emails:send").Daily().AppendOutputTo("storage/logs/emails.log")
```

函数或 job 没有可捕获的输出，所以请改为在其中写入[日志](/go/docs/logging)条目。

<a name="task-hooks"></a>
## 任务钩子

有时你需要知道任务的执行情况，例如在夜间导入失败时提醒某人。你可以用 `Before` 在任务之前运行代码，用 `After`、`OnSuccess` 和 `OnFailure` 在任务之后运行代码。任务返回错误、发生 panic 或以非 0 状态码退出时即为失败。如果 `Before` 钩子失败，任务就不会运行。其他钩子会收到一个 `schedule.Result`，其中包含任务的 `Err`、`ExitCode`、`Duration`，以及其 `Output` 文件的路径：

```go
s.Command("emails:send").Daily().
	Before(func(ctx context.Context) error {
		slog.InfoContext(ctx, "Sending the emails.")

		return nil
	}).
	OnSuccess(func(ctx context.Context, result schedule.Result) error {
		slog.InfoContext(ctx, "Sent the emails.", "duration", result.Duration)

		return nil
	}).
	OnFailure(func(ctx context.Context, result schedule.Result) error {
		slog.ErrorContext(ctx, "Couldn't send the emails.", "error", result.Err)

		return nil
	})
```

当任务通过 `SendOutputTo` 或 `AppendOutputTo` 把输出写入文件时，`result.Output` 保存的是该文件的路径（已与应用的基础目录拼接），因此钩子可以读取该文件。例如，下面这个钩子把报告的输出复制到[文件存储](/go/docs/filesystem)，并以流的方式传输文件，而不是把它整个读入内存：

```go
s.Command("reports:generate").Daily().
	SendOutputTo("storage/logs/report.log").
	OnSuccess(func(ctx context.Context, result schedule.Result) error {
		output, err := os.Open(result.Output)
		if err != nil {
			return err
		}
		defer output.Close()

		return storage.Use("s3").WriteStream(ctx, "logs/report.log", output)
	})
```

如果想把输出作为邮件附件，请把该路径传给 [`mail.AttachFile`](/go/docs/mail#attachments)。

`After` 钩子无论任务成功与否都会运行，在其中可以调用 `result.Succeeded()` 来检查任务是否顺利完成。与被调度的函数一样，每个钩子都会收到一个携带着应用的 `ctx`，所以它可以通过 `services.From(ctx)` 访问你的服务。

<a name="events"></a>
## 事件

钩子一次只处理一个任务。要在一个地方处理所有任务的失败（比如把它们全部报告到团队的聊天工具），请监听调度器在任务运行过程中从 `schedule` 包分发的[事件](/go/docs/events)：

| 事件 | 分发时机 |
| --- | --- |
| `TaskStarting` | 任务开始时。 |
| `TaskFinished` | 任务及其钩子执行完毕时，无论任务成功与否。 |
| `TaskSkipped` | 到期的任务由于 `When` 或 `Skip` 函数、其他运行器或重叠锁而没有运行时。 |
| `TaskFailed` | 任务、检查、锁或钩子失败时。 |

在你的 `listeners` 包中定义一个[监听器](/go/docs/events#defining-listeners)，以便在任何任务失败时提醒你：

```go
func ReportFailedTask(ctx context.Context, e schedule.TaskFailed) error {
	slog.ErrorContext(ctx, "A scheduled task failed.", "task", e.Result.Task.Name, "error", e.Result.Err)

	return nil
}
```

要注册该监听器，请把 `laravel.Listen(ReportFailedTask)` 添加到 `listeners.All`。要进一步了解监听器，请查阅[事件指南](/go/docs/events#registering-listeners)。

任务运行期间，Laravel 会把任务的名称作为 `task` 字段，添加到你使用该任务的 `ctx` 记录的每一行日志中，所以你无需自己记录任务名称，就能在日志中找到某个任务的日志行：

```text
level=INFO msg="Sent the emails." duration=1.204s task=emails:send
```

要进一步了解 Laravel 添加到日志行中的字段，请查阅日志指南中关于[命令、任务（job）和调度任务](/go/docs/logging#command-context)的部分。

<a name="scheduling-from-packages"></a>
## 在包中调度

包可以自带任务，比如每天早上生成的一份报告。包在其 `Register` 方法中通过 `app.Schedule` 调度这些任务，Laravel 会在应用自身的调度之前定义它们：

```go
func (Package) Register(app *laravel.Registrar) error {
	app.Commands(&GenerateReport{})
	app.Schedule(func(ctx context.Context, s *schedule.Schedule) {
		s.Command("reports:generate").DailyAt("06:00")
	})

	return nil
}
```

这里的 `GenerateReport` 是该包的命令。要进一步了解如何编写包，请查阅[包开发指南](/go/docs/packages)。

<a name="testing"></a>
## 测试

调度器只负责决定任务何时运行，所以你的测试不需要运行它。每个任务都是一个命令、一个 job 或一个函数，你可以用测试客户端直接测试它们。对于其中每一个，就按没有被调度时的方式编写测试即可。

内联写在 `Schedule` 中的函数无法从测试中调用，所以请给传入 `Call` 的函数起一个独立的名称，并通过该名称来调度它。例如，[定义调度](#defining-schedules)中的夜间清理可以移到 `commands/schedule.go` 的 `PruneRecentUsers` 函数中：

```go
package commands

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/schedule"
)

func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Call("prune-recent-users", PruneRecentUsers).Daily()
}

func PruneRecentUsers(ctx context.Context) error {
	_, err := db.Table("recent_users").Delete(ctx)

	return err
}
```

然后你的测试用测试客户端的上下文调用该函数，这个上下文携带着测试的应用和数据库：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/db"

	"app/commands"
	"app/tests"
)

func TestPruningRecentUsersEmptiesTheTable(t *testing.T) {
	client := tests.New(t)

	err := db.Table("recent_users").Insert(client.Context(), db.Values{"name": "Taylor"})
	if err != nil {
		t.Fatal(err)
	}

	if err := commands.PruneRecentUsers(client.Context()); err != nil {
		t.Fatal(err)
	}

	client.AssertDatabaseCount("recent_users", 0)
}
```

要测试被调度的命令，请用 `client.Command` 运行它的命令行，如控制台指南中[测试命令](/go/docs/console#testing-commands)一节所示。要测试被调度的 job，请用 `client.Attempt` 运行它的一次尝试，如队列指南中[测试任务](/go/docs/queues#testing-a-job)一节所示：

```go
client.Command("emails:send Taylor --force").AssertSuccessful()
client.Attempt(jobs.SendWeeklyDigest{}).AssertSucceeded()
```

如果任务的工作依赖于日期，例如一份涵盖上个月的报告，请在调用函数、命令或 job 之前先[进行时间旅行](/go/docs/testing#time-travel)到那个日期。要检查每个任务何时运行，请运行 [`schedule:list`](#listing-tasks)，它会显示每个任务的下次运行时间。
