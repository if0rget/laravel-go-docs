# 进程

- [简介](#introduction)
- [运行进程](#running-processes)
    - [失败的进程](#failed-processes)
    - [Shell 命令](#shell-commands)
- [进程选项](#process-options)
    - [工作目录](#working-directory)
    - [超时](#timeouts)
    - [环境变量](#environment-variables)
    - [输入](#input)
- [在进程运行时读取输出](#process-output)
- [启动进程](#starting-processes)
    - [在输出到达时读取](#reading-output-as-it-arrives)
    - [等待输出](#waiting-for-output)
    - [信号与停止](#signals-and-stopping)
- [并发进程](#concurrent-processes)
- [测试](#testing)
    - [模拟结果](#faking-results)
    - [模拟失败](#faking-failures)
    - [阻止漏网进程](#preventing-stray-processes)
    - [可用的断言](#available-assertions)

<a name="introduction"></a>
## 简介

Laravel 的 `process` 包用于运行外部程序（比如用 `ffmpeg` 生成视频缩略图，或在部署期间运行 `git`），并把它们的输出和退出码交给你。它会停止超过超时时间的程序，或所属请求已经结束的程序，并让你可以在测试中模拟进程，这样测试套件永远不会依赖宿主机上安装的二进制程序。

每个进程都接收一个上下文，上下文携带着你的应用。处理器传入 `r`，而任务（job）、监听器或命令则传入它收到的 `ctx`。由于每个进程都经由你的应用运行，测试中的[fake](#testing)可以应答其中的每一个。

<a name="running-processes"></a>
## 运行进程

要运行一个程序并等待它结束，请调用 `process.Run`，并传入上下文、程序及其参数。中间不会经过 shell，因此程序收到的每个参数都与你写的完全一致。例如，下面这个处理器显示服务器正在运行的提交：

```go
package deploys

import (
	"go.laravel.com/process"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	res, err := process.Run(r, "git", "log", "-1", "--format=%h %s")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Output)
}
```

`Run` 返回一个 `*process.Result`，它描述了进程是如何结束的以及输出了什么：

| 字段或方法 | 内容 |
| --- | --- |
| `Command` | 命令行，例如 `git log -1 '--format=%h %s'` |
| `ExitCode` | 退出码；进程被杀死时为 `-1` |
| `Output` | 标准输出 |
| `ErrorOutput` | 标准错误 |
| `Successful()` | 退出码是否为 `0` |
| `Failed()` | 进程是否以其他退出码退出，或被杀死 |
| `EnsureSuccessful()` | 除非进程成功，否则返回 `*process.ExitError` |

`Output` 和 `ErrorOutput` 都是字符串，而 Go 的字符串既可以保存文本，也可以保存二进制数据。对于输出图片的程序，请用 `[]byte(res.Output)` 转换输出。

<a name="failed-processes"></a>
### 失败的进程

非零的退出码本身并不是错误，因为有些程序在正常运行时也会使用它，比如 `grep` 在没有匹配行时以 `1` 退出。当非零退出码应该算作失败时，请以 `EnsureSuccessful` 开头，这样 `Run` 会返回 `*process.ExitError` 而不是 `*process.Result`：

```go
_, err := process.EnsureSuccessful().Run(ctx, "git", "pull")
```

你也可以在已有的结果上调用 `res.EnsureSuccessful()`。错误消息会指明命令及其退出码，后面跟着命令输出的末尾部分，这样你的日志就能显示进程失败的原因。在处理器中用 `web.Fail` 返回该错误，会给用户一个 `500` 响应。

`Run` 会返回以下错误：

| 错误 | 发生时机 |
| --- | --- |
| `*process.StartError` | 程序无法启动（例如没有安装）。`errors.Is(err, exec.ErrNotFound)` 可以判断程序是否缺失 |
| `*process.ExitError` | 使用了 `EnsureSuccessful`，且进程失败。其 `Result` 字段保存着 `*process.Result` |
| `*process.TimeoutError` | 进程运行超过了[超时](#timeouts)时间并被杀死 |
| 包装了上下文错误的错误 | 上下文先结束了（例如客户端断开了连接），进程被杀死。`errors.Is(err, context.Canceled)` 可以判断这种情况 |

要处理特定的失败，比如程序缺失，或程序无法读取某张图片，请用 `errors.Is` 和 `errors.As` 匹配错误：

```go
res, err := process.EnsureSuccessful().Run(r, "convert", path, "thumbnail.png")

var failed *process.ExitError
switch {
case errors.Is(err, exec.ErrNotFound):
	return web.Text("ImageMagick isn't installed.").WithStatus(http.StatusServiceUnavailable)
case errors.As(err, &failed) && failed.Result.ExitCode == 1:
	return web.Text("That image can't be converted.").WithStatus(http.StatusUnprocessableEntity)
case err != nil:
	return web.Fail(err)
}
```

<a name="shell-commands"></a>
### Shell 命令

有时你需要只有 shell 才具备的功能，比如管道、重定向或通配符。`Shell` 使用系统的 shell 运行一条命令行，在 Unix 上是 `sh -c`，在 Windows 上是 `cmd /C`：

```go
res, err := process.Shell(r, "cat storage/logs/*.log | grep -c ERROR")
```

> [!WARNING]
> 切勿用用户输入拼接 shell 命令。`Shell(ctx, "convert "+name+" thumbnail.png")` 会让精心构造的文件名执行它自己的命令。请改为把用户输入作为参数传给 `Run`，这样无论其内容是什么，它始终只是一个参数。

<a name="process-options"></a>
## 进程选项

要改变进程的运行方式（工作目录、时间限制、环境变量或标准输入），请在调用 `Run` 之前链式调用各个选项。每个选项都会返回一个新的运行器，而调用它的那个运行器保持不变，因此你可以把一个运行器留作模板并再次运行它。例如，下面这个导入器先为用户、再为文章运行同一个脚本：

```go
importer := process.Dir("scripts").
	Timeout(2*time.Minute).
	Env("IMPORT_PATH", "storage/imports")

users, err := importer.Run(ctx, "bash", "import.sh", "users")
posts, err := importer.Run(ctx, "bash", "import.sh", "posts")
```

<a name="working-directory"></a>
### 工作目录

进程在应用的[基础路径](/go/docs/configuration#the-base-path)下启动。要在其他位置运行进程，比如存放构建脚本的 `frontend` 目录，请把该目录传给 `Dir`。`Dir` 会相对于基础路径解析相对路径，你也可以给出绝对路径：

```go
res, err := process.Dir("frontend").Run(ctx, "npm", "run", "build")

res, err = process.Dir("/tmp/builds").Run(ctx, "git", "status")
```

<a name="timeouts"></a>
### 超时

Laravel 会杀死运行超过 60 秒的进程，此时 `Run` 返回 `*process.TimeoutError`。你可以用 `Timeout` 修改这个限制，或用 `Timeout(0)` 取消限制。你还可以设置 `IdleTimeout`，它会杀死过长时间没有任何输出的进程。即使你允许脚本运行很长时间，空闲超时也能发现卡在网络调用上的脚本：

```go
res, err := process.Timeout(10*time.Minute).
	IdleTimeout(30*time.Second).
	Run(ctx, "bash", "import.sh")
```

错误的 `Result` 保存着进程在被 Laravel 杀死之前输出的内容，当进程触发的是空闲超时时，错误的 `Idle` 字段为 `true`。

<a name="environment-variables"></a>
### 环境变量

进程会继承应用的环境，包括 `.env` 文件中的值。脚本可能需要它自己的变量，比如要从哪个目录导入。`Env` 设置一个变量，并替换继承而来的同名变量；`UnsetEnv` 则移除一个继承而来的变量：

```go
res, err := process.Env("IMPORT_PATH", "storage/imports").
	Env("BATCH_SIZE", "500").
	UnsetEnv("AWS_SECRET_ACCESS_KEY").
	Run(ctx, "bash", "import.sh")
```

当你运行一个并不完全信任的程序时，不要让它接触到 `APP_KEY` 这样的机密信息。`WithoutInheritingEnv` 只把你设置的变量交给进程。大多数程序需要 `PATH` 才能找到它们要调用的程序，因此也请设置 `PATH`：

```go
res, err := process.WithoutInheritingEnv().
	Env("NODE_ENV", "production").
	Env("PATH", "/usr/local/bin:/usr/bin:/bin").
	Run(ctx, "node", "render.js")
```

<a name="input"></a>
### 输入

有些程序从标准输入读取输入，比如统计行数的 `wc`。`Input` 会把你的文本写入进程的标准输入，然后关闭它。如果不使用 `Input`，标准输入为空，因此读取标准输入的程序会得不到任何输入，而不是一直等待输入：

```go
res, err := process.Input("Taylor\nAbigail\n").Run(r, "wc", "-l")
```

<a name="process-output"></a>
## 在进程运行时读取输出

耗时较长的构建或导入可能要花几分钟，你可能希望在它运行的过程中显示进度，例如在[控制台命令](/go/docs/console)中。给 `Stdout` 和 `Stderr` 传入一个 writer，运行器就会在进程输出内容的同时把输出复制到这个 writer。例如，下面这个命令在终端中显示构建的输出：

```go
func (*Build) Run(ctx context.Context, c *console.Console) error {
	_, err := process.Stdout(c.Stdout()).
		Stderr(c.Stderr()).
		Timeout(10*time.Minute).
		EnsureSuccessful().
		Run(ctx, "npm", "run", "build")

	return err
}
```

writer 可以是任何 `io.Writer`，比如一个文件。写入失败不会使进程停止，`Run` 会在进程结束后返回这次写入的错误。

当进程的输出量超出你愿意保存在内存中的大小时（比如你要写入文件的数据库转储），`Quietly` 会让输出不再出现在 `*process.Result` 中。writer 仍然会收到全部输出：

```go
dump, err := os.Create(config.From(ctx).App.StoragePath("backups", "database.sql"))
if err != nil {
	return err
}
defer dump.Close()

_, err = process.Stdout(dump).
	Quietly().
	Timeout(0).
	EnsureSuccessful().
	Run(ctx, "pg_dump", "forge")
```

<a name="starting-processes"></a>
## 启动进程

`Run` 会等待进程结束。当你的代码在此期间还有其他工作要做时，`Start` 会启动进程并立即返回一个 `*process.Running`。当你需要进程的 `*process.Result` 时，请调用 `Wait`：

```go
importing, err := process.Timeout(0).Start(ctx, "bash", "import.sh")
if err != nil {
	return err
}

// 在导入运行期间做其他工作...

res, err := importing.Wait()
```

当你传给 `Start` 的上下文结束时，进程会停止，因此处理器启动的进程会在请求结束时停止。`PID` 返回操作系统的进程 ID。`Done` 返回一个 channel，Laravel 会在进程结束后关闭它，因此你可以在 `select` 中等待进程。要启动的是 [shell 命令](#shell-commands)时，请使用 `StartShell`。

<a name="reading-output-as-it-arrives"></a>
### 在输出到达时读取

有时你希望在代码保持控制权的同时，对已启动进程的每一段输出做出处理，例如在每一行到达时把导入进度记录到数据库中。`Chunks` 返回一个遍历输出的迭代器，供你用 range 遍历。当进程关闭它的输出，或者你传给 `Chunks` 的上下文结束时，循环结束：

```go
importing, err := process.Timeout(0).Start(ctx, "bash", "import.sh")
if err != nil {
	return err
}

for chunk := range importing.Chunks(ctx) {
	// 记录 chunk 中的进度...
}

res, err := importing.Wait()
```

`Chunks` 会产出进程自启动以来写入标准输出和标准错误的内容，第二个循环会从第一个循环停下的地方继续。一个数据块就是进程一次写出的内容，可能是一行的一部分，也可能是好几行，因此当你需要完整的行时，请自行按换行符拆分文本。

<a name="waiting-for-output"></a>
### 等待输出

有些程序在准备就绪后会持续运行（比如服务器），而你需要在使用它之前知道服务器何时就绪。`WaitUntil` 会把每个输出数据块传给你的函数，直到函数返回 `true`，例如服务器打印出它的监听地址时。当某个数据块匹配时，`WaitUntil` 返回 `true`；当上下文先结束，或程序在就绪之前就退出时，返回 `false`：

```go
server, err := process.Timeout(0).Start(ctx, "node", "bootstrap/ssr/app.js")
if err != nil {
	return err
}

ready, cancel := context.WithTimeout(ctx, 10*time.Second)
defer cancel()

listening := func(chunk string) bool {
	return strings.Contains(chunk, "Listening")
}

if !server.WaitUntil(ready, listening) {
	_, err := server.Stop(time.Second)

	return errors.Join(errors.New("the SSR server didn't start"), err)
}
```

`WaitUntil` 读取的数据块与 [`Chunks`](#reading-output-as-it-arrives) 相同，从进程启动的那一刻算起，因此即使服务器在你调用 `WaitUntil` 之前就已经宣告开始监听，仍然能够匹配。请让要匹配的文本保持简短，因为较长的文本可能会被拆分到两个数据块中。

<a name="signals-and-stopping"></a>
### 信号与停止

当你不再需要一个持续运行的进程（比如上面的服务器）时，请用 `Stop` 并指定一个宽限期来停止它。在 Unix 上，`Stop` 会向进程发送 `SIGTERM` 以便它进行清理，如果宽限期结束时进程仍在运行，则杀死进程。在 Windows 上，`Stop` 会立即杀死进程。与 `Wait` 一样，`Stop` 返回进程的 `*process.Result`：

```go
res, err := server.Stop(10 * time.Second)
```

有些程序会响应其他信号，比如在收到 `SIGUSR2` 时重新加载配置的服务器。在 Unix 上，`Signal` 可以向进程发送任意信号：

```go
err := server.Signal(syscall.SIGUSR2)
```

在 Unix 上，信号、`Stop`、超时以及上下文的结束也会传达到该进程启动的子程序，包括由 shell 命令派生出的子程序。

<a name="concurrent-processes"></a>
## 并发进程

有时你有多个互不依赖的进程，比如两个导入脚本。逐个运行它们所花的时间是两者之和。更好的做法是为每个进程向 [`task.Run`](/go/docs/tasks#running-work-concurrently) 传入一个函数，它会同时运行这些函数，并在它们全部返回后返回。每个函数用它收到的 `ctx` 运行自己的进程：

```go
var users, posts *process.Result
err := task.Run(ctx,
	func(ctx context.Context) (err error) {
		users, err = process.EnsureSuccessful().Run(ctx, "bash", "import-users.sh")
		return err
	},
	func(ctx context.Context) (err error) {
		posts, err = process.EnsureSuccessful().Run(ctx, "bash", "import-posts.sh")
		return err
	},
)
if err != nil {
	return err
}
```

当其中一个进程失败时，`task.Run` 会结束另一个函数的上下文，因此 Laravel 会杀死另一个进程，而不是让它白白运行。随后 `task.Run` 返回失败进程的错误。

<a name="testing"></a>
## 测试

测试不应该依赖是否安装了 `ffmpeg`，也不应该改动你检出的 Git 仓库。`processtest.New` 会在测试的应用中安装一个 fake，它会记录应用的进程而不是真正运行它们。默认情况下，每个进程都会得到一个空的、成功的结果：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/processtest"

	"app/tests"
)

func TestImportingRunsTheScript(t *testing.T) {
	client := tests.New(t)
	processes := processtest.New(client)

	client.Post("/imports", nil).AssertOK()

	processes.AssertRan("bash import.sh")
}
```

每个测试的应用都有自己的 fake，因此并行运行的测试绝不会共享同一个 fake。fake 也会应答测试通过 `client.Context()` 运行的进程，例如测试直接调用某个任务（job）的 `Handle` 时。

> [!NOTE]
> [调度器](/go/docs/scheduling)运行它的 `Exec` 和 `Shell` 任务时不经过 `process` 包，因此进程fake不会覆盖它们。

<a name="faking-results"></a>
### 模拟结果

要模拟与某个模式匹配的命令，请把模式传给 `Respond`，其中 `*` 可以匹配任意内容。模式匹配的是整条命令行（例如，`Run(ctx, "git", "status")` 对应 `git status`），由第一个匹配的模式应答该命令。每个模式接收以下三种应答之一：

- `processtest.Result` 为命令指定输出和退出码。
- `processtest.NewSequence` 在命令每次运行时依次给出不同的结果。
- `processtest.AnswerFunc` 会用该命令调用你的函数，由函数返回应答。

下面这个fake三种都用到了：

```go
processes := processtest.New(client).
	Respond("git rev-parse *", processtest.Result{Output: "a1b2c3\n"}).
	Respond("bash import.sh", processtest.Result{
		Output:      "Importing...\n",
		ErrorOutput: "No such file\n",
		ExitCode:    1,
	}).
	Respond("ls *", processtest.NewSequence(
		processtest.Result{Output: "first\n"},
		processtest.Result{Output: "second\n"},
	)).
	Respond("wc -l", processtest.AnswerFunc(func(cmd *process.Command) processtest.Answer {
		lines := strings.Count(cmd.Input, "\n")

		return processtest.Result{Output: fmt.Sprintf("%d\n", lines)}
	}))
```

模拟的失败与真实的失败表现一致，因此对于上面 `bash import.sh` 的结果，`EnsureSuccessful` 会返回 `*process.ExitError`。序列用完之后，下一次运行会以 `process.ErrNotFaked` 失败，除非你用 `WhenEmpty` 给序列指定一个最终应答。当你的代码通过 `Stdout` 和 `Stderr` 的 writer、`Chunks` 或 `WaitUntil` 读取输出时，Laravel 会一次一行地交付模拟的输出。

<a name="faking-failures"></a>
### 模拟失败

你的代码还应该能处理永远不会结束或根本无法启动的进程。`processtest.TimedOut` 会让运行以 `*process.TimeoutError` 失败，其 `Result` 保存着你传给 `TimedOut` 的输出。`processtest.FailedToStart` 会让运行以 `*process.StartError` 失败，它包装了你传入的错误，比如用 `exec.ErrNotFound` 表示程序没有安装：

```go
processes := processtest.New(client).
	Respond("ffmpeg *", processtest.TimedOut(processtest.Result{Output: "frame=120\n"})).
	Respond("convert *", processtest.FailedToStart(exec.ErrNotFound)).
	Respond("rsync *", processtest.NewSequence(
		processtest.TimedOut(processtest.Result{}),
		processtest.Result{},
	))
```

像 `rsync` 模式那样，在序列中把失败放在成功之前，可以让你测试会重试的代码。

<a name="preventing-stray-processes"></a>
### 阻止漏网进程

没有任何模式匹配的进程会得到一个空的、成功的结果。要确保测试模拟了它预期的每一个进程，请调用 `PreventStrayProcesses`。之后，没有任何模式匹配的进程会以 `process.ErrNotFaked` 失败，错误中会指明该命令：

```go
processes := processtest.New(client).
	Respond("git *", processtest.Result{}).
	PreventStrayProcesses()
```

<a name="available-assertions"></a>
### 可用的断言

测试运行完你的代码之后，可以检查它运行了哪些进程。以下断言匹配的是完全一致的命令行：

```go
processes.AssertRan("git pull")
processes.AssertRanTimes("git pull", 1)
processes.AssertNotRan("git push")
processes.AssertRanInOrder("git pull", "bash import.sh")
processes.AssertNothingRan()
```

要检查命令行之外的内容（比如进程运行时使用的超时），请使用 `AssertRanWhere`。它的函数会收到每个 `*process.Command`，只要函数对至少一个命令返回 `true`，断言就通过。`*process.Command` 保存着进程的 `Program`、`Args`、shell 命令的 `Script`、`Dir`、`Timeout`、`IdleTimeout`、你设置的 `Env` 变量以及 `Input`。它的 `String` 方法返回命令行：

```go
processes.AssertRanWhere(func(cmd *process.Command) bool {
	return cmd.String() == "bash import.sh" && cmd.Timeout == 5*time.Minute
})
```

命令行会给包含空格的参数加上引号，比如 `convert 'my photo.png' thumbnail.png`。要按代码传入时的原样检查参数，请比较 `Program` 和 `Args`：

```go
processes.AssertRanWhere(func(cmd *process.Command) bool {
	return cmd.Program == "convert" &&
		slices.Equal(cmd.Args, []string{"my photo.png", "thumbnail.png"})
})
```

对于其他检查，`Ran()` 会按运行顺序返回所有运行过的命令。
