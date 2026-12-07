# 控制台

- [简介](#introduction)
- [编写命令](#writing-commands)
    - [参数与选项](#arguments-and-options)
    - [退出状态](#exit-status)
- [注册命令](#registering-commands)
- [输出内容](#writing-output)
    - [带样式的文本](#styled-text)
    - [静默与详细输出](#quiet-and-verbose-output)
- [提示输入](#prompting-for-input)
    - [验证回答](#validating-answers)
    - [菜单](#menus)
    - [建议与多行回答](#suggestions-and-multiline-answers)
    - [无人值守运行](#running-unattended)
- [显示进度](#showing-progress)
    - [处理集合](#processing-collections)
    - [带 spinner 执行工作](#running-work-with-a-spinner)
- [处理信号](#handling-signals)
    - [长时间运行的命令](#long-running-commands)
- [后台工作](#background-work)
- [测试命令](#testing-commands)

<a name="introduction"></a>
## 简介

应用中并非每项任务都始于 HTTP 请求。你可能需要每晚导入一个 CSV 文件、删除陈旧的草稿，或者在生产环境中修复几行数据。控制台命令通过应用自身的二进制文件来处理这些任务，并且可以完整访问你的配置、服务和模型。

不带任何命令运行应用的二进制文件会启动应用服务。传入命令名称则会改为运行该命令。在开发过程中，请通过 [Laravel CLI](/go/docs/installation#installing-the-laravel-cli) 运行命令，它会先构建你的应用，再运行你指定的命令：

```shell
laravel serve                 # 启动应用服务
laravel route:list            # 运行某个命令
laravel list                  # 列出所有命令
laravel help route:list       # 显示某个命令的帮助
```

在生产环境中，你用同样的参数运行构建好的二进制文件，例如 `./app migrate --force`。

每个命令都会接收到一个携带着应用的上下文，因此 `config.From(ctx)`、数据库查询以及你的[日志通道](/go/docs/logging)的工作方式都与在处理器中一样。由于没有传入的 HTTP 请求，命令没有 Session 或 Cookie。

<a name="writing-commands"></a>
## 编写命令

除了内置命令之外，你还可以编写自己的命令。新应用把每个命令放在 `commands` 包中各自的文件里。要创建一个新命令，请运行 `make:command`，并传入你运行该命令时要输入的名称：

```shell
laravel make:command posts:prune
```

`make:command` 会写入 `commands/prune_posts.go`，并把该命令添加到 `commands/commands.go` 的 `All` 列表中，你的应用会[注册](#registering-commands)这个列表。命令是一个类型，它有一个 `Name`（你输入它来运行命令）、一个 `Description`（由 `list` 和 `--help` 显示）以及一个完成实际工作的 `Run` 方法。例如，下面这个命令会删除已经有一段时间无人编辑的草稿：

```go
package commands

import (
	"context"
	"flag"

	"go.laravel.com/console"
	"go.laravel.com/date"
	"go.laravel.com/db"
)

// PrunePosts 删除陈旧的草稿。
type PrunePosts struct {
	days int
}

func (*PrunePosts) Name() string        { return "posts:prune" }
func (*PrunePosts) Description() string { return "Delete drafts that nobody has edited in a while" }

func (p *PrunePosts) Flags(flags *flag.FlagSet) {
	flags.IntVar(&p.days, "days", 30, "Delete drafts last edited more than this many `days` ago")
}

func (p *PrunePosts) Run(ctx context.Context, c *console.Console) error {
	cutoff := date.Now(ctx).AddDate(0, 0, -p.days)

	deleted, err := db.Table("posts").
		WhereNull("published_at").
		Where("updated_at", "<", cutoff).
		Delete(ctx)
	if err != nil {
		return err
	}

	c.Successf("Deleted %d drafts.", deleted)

	return nil
}
```

命令加入 `All` 列表之后，你就可以运行它并查看它的帮助：

```shell
laravel posts:prune --days=90
laravel posts:prune --help
```

`Run` 接收到的 `ctx` 携带着你的应用，就像处理器中的 `r` 一样，因此你用 `ctx` 运行的查询会使用应用的数据库。`services.From(ctx)` 会返回应用自己的[服务](/go/docs/services)，比如某个支付服务商的客户端。`*console.Console`（即 `c`）负责写出命令的[输出](#writing-output)并提出它的[问题](#prompting-for-input)。

<a name="arguments-and-options"></a>
### 参数与选项

`Flags` 方法在标准的 `flag.FlagSet` 上声明命令的选项，通常会把它们绑定到命令的字段上，就像上面把 `--days` 绑定到 `p.days` 一样。Laravel 会在调用 `Run` 之前解析这些选项，并在 `--help` 中列出它们。每次运行都从你声明的默认值开始，因此某次运行中设置的选项不会延续到下一次。如果命令没有选项，省略 `Flags` 即可。

有时命令需要一些并非选项的值，比如要发布的文章的 ID。Laravel 会把选项之后的参数放入 `c.Args`。请在 `Arguments` 方法中描述它们，这样 `--help` 就会列出它们，并且在缺少必需参数时 Laravel 会以状态 2 退出。下面这个命令会发布它接收到的 ID 所对应的文章，并接受一个 `--force` 开关，用于重新发布已经发布过的文章：

```go
package commands

import (
	"context"
	"flag"

	laravel "go.laravel.com"
	"go.laravel.com/console"
	"go.laravel.com/date"
	"go.laravel.com/db"
)

// PublishPosts 发布草稿文章。
type PublishPosts struct {
	force bool
}

func (*PublishPosts) Name() string        { return "posts:publish" }
func (*PublishPosts) Description() string { return "Publish draft posts" }

func (p *PublishPosts) Flags(flags *flag.FlagSet) {
	flags.BoolVar(&p.force, "force", false, "Publish posts that are already published again")
}

func (*PublishPosts) Arguments() []laravel.Argument {
	return []laravel.Argument{
		{Name: "ID", Description: "The IDs of the posts to publish", Required: true, Many: true},
	}
}

func (p *PublishPosts) Run(ctx context.Context, c *console.Console) error {
	posts := db.Table("posts").WhereIn("id", c.Args)
	if !p.force {
		posts = posts.WhereNull("published_at")
	}

	published, err := posts.Update(ctx, db.Values{"published_at": date.Now(ctx)})
	if err != nil {
		return err
	}

	c.Successf("Published %d posts.", published)

	return nil
}
```

```shell
laravel posts:publish 3 7 12 --force
```

如果没有 `Arguments` 方法，命令就不接受任何参数，Laravel 会拒绝它收到的任何参数。每个命令还都接受用于控制[输出](#quiet-and-verbose-output)的 `-q`、`-v`、`-vv` 和 `-vvv`，用于控制[提示](#running-unattended)的 `-n`，以及用于显示帮助的 `-h`，因此你的命令不能声明使用这些名称的选项。

<a name="exit-status"></a>
### 退出状态

`Run` 返回 `nil` 的命令会以状态 0 退出。如果 `Run` 返回错误或发生 panic,Laravel 会打印该错误，通过你的报告钩子[报告](/go/docs/errors#reporting-errors)它，并以状态 1 退出。因此，如果某个夜间导入任务无法连接到它要读取的服务器，该错误除了出现在 cron 日志中，还会到达你的错误追踪系统，你不需要在返回它之前自行报告。命令行上的错误（例如使用了命令没有的选项）会以状态 2 退出，并显示该命令的用法。

有时运行你命令的脚本需要一个特有的状态码，比如某项检查在发现问题时以 3 退出。返回带有该状态的 `console.Exit`，Laravel 就会以该状态退出，而不再打印或报告任何其他内容：

```go
if len(problems) > 0 {
	c.Errorf("%d posts have broken links.", len(problems))

	return console.Exit(3)
}
```

<a name="registering-commands"></a>
## 注册命令

应用在 `commands/commands.go` 中列出它的命令，`make:command` 会把每个新命令添加到列表末尾。手写命令时，请自行把它添加到 `All` 中：

```go
var All = []laravel.Command{
	&PrunePosts{},
	&PublishPosts{},
}
```

`bootstrap/app.go` 通过 `Commands` 选项注册该列表：

```go
func Options() laravel.Options {
	return laravel.Options{
		// ...
		Commands: commands.All,
	}
}
```

`list` 命令会把你的命令与 Laravel 的命令并列显示，并按冒号之前的前缀（如 `posts`）分组。如果你经常运行某个命令，还可以给它一个更短的名称以便输入。添加一个列出其他名称的 `Aliases` 方法，命令的帮助中就会显示它们：

```go
func (*PublishPosts) Aliases() []string { return []string{"publish"} }
```

[包](/go/docs/packages#commands)也可以添加命令。如果你的某个命令与包的命令同名，你的命令会替换包的命令。如果它与 Laravel 的某个命令或你自己的另一个命令的名称或别名相同，应用会拒绝启动，并在错误中指出重复的命令。

要按周期性计划运行控制台命令，请在[任务调度器](/go/docs/scheduling)中配置它们。

<a name="writing-output"></a>
## 输出内容

命令在工作时，会告诉运行它的人它正在做什么以及做了什么。每条消息都以一个带颜色的标记开头。消息会写入标准错误，而命令的结果（如 `Line` 和 `Table` 的输出）会写入标准输出，因此通过管道接收命令输出的脚本只会得到它的结果：

```go
c.Info("Importing users...")
c.Step("Reading users.csv...")
c.Success("Imported.")

c.Warn("Skipping a duplicate.")
c.Error("Could not read users.csv.")
```

使用 `Line` 写出一行纯文本，使用 `NewLine` 写出一个空行：

```go
c.Line("Import complete.")
c.NewLine()
c.Line("Next steps...")
```

`Table` 会把各行数据写在表头之下并输出到标准输出，同时对单元格进行换行以适应终端宽度。要根据单元格的值（如状态）为其着色，请用 `Paint` 并搭配一种色调来处理它：`console.Success`、`console.Warning`、`console.Error`、`console.Info`、`console.Accent` 或 `console.Muted`。各列仍会保持对齐：

```go
c.Table([]string{"Invoice", "Status"}, [][]string{
	{"1024", c.Paint(console.Success, "Paid")},
	{"1025", c.Paint(console.Warning, "Overdue")},
})
```

每个方法都有一个以 `f` 结尾的版本，它会像 `fmt.Sprintf` 那样格式化消息：

```go
c.Successf("Imported %d users.", imported)
c.Linef("%d rows skipped", skipped)
```

要显示一个带标题的消息块（例如安装之后的后续步骤），请使用 `Note`：

```go
c.Note("Next steps", "Review your configuration, then run the import.")
```

如果你使用的库会向 `io.Writer` 写入内容，比如 `encoding/csv` 的 writer，请把 `c.Stdout()` 传给它。

<a name="styled-text"></a>
### 带样式的文本

要为一行中的某些部分设置样式，请使用 `Markup`。标签接受以分号分隔的 `fg`、`bg` 和 `options`，并用 `</>` 关闭标签：

```go
c.Markup("<fg=black;bg=cyan> Notice </> <fg=emerald-400;options=bold>Ready</>")

name, err := c.Ask(ctx, "What is your name?")
if err != nil {
	return err
}

c.Markup("<fg=sky-400>Hello, " + console.Escape(name) + ".</>")
```

颜色可以使用 ANSI 名称（`red`）、[Tailwind CSS 颜色](https://tailwindcss.com/docs/colors)（`emerald-400`）或十六进制代码（`#ff8800`）。对于并非由你编写的文本，比如上面用户的回答，务必用 `console.Escape` 包裹，这样文本中的 `<` 就不会被当作标签读取。当输出不是终端时，`Markup` 会写出不带样式的文本。

<a name="quiet-and-verbose-output"></a>
### 静默与详细输出

每个命令都接受 `--quiet`（`-q`）和 `--verbose`（`-v`）选项。重复 `-v` 最多三次可以获得更多细节：

```shell
laravel users:import -v
laravel users:import -vvv
laravel users:import --quiet
```

使用 `Verbose`、`VeryVerbose` 和 `Debug`（或它们以 `f` 结尾的版本）写出只在更详细级别下才出现的行。只有当运行者传入了该级别或更高级别时，对应的行才会打印：

```go
c.Info("Importing users...")
c.Verbose("Reading users.csv")
c.VeryVerbose("Checking each user record")
c.Debug("Using the CSV importer")
```

| 选项 | 显示的输出 |
| --- | --- |
| `-q`、`--quiet` | 仅显示 `c.Error` 和命令失败信息。 |
| 无 | 标准消息、结果和进度。 |
| `-v` | 增加 `Verbose` 行。 |
| `-vv` | 增加 `VeryVerbose` 行。 |
| `-vvv` | 增加 `Debug` 行。 |

当获取某项细节的开销较大时（比如需要执行查询的计数），请先把 `c.Verbosity` 与相应级别进行比较，这样只有在该行会显示时才执行查询：

```go
if c.Verbosity >= console.Verbose {
	count, err := db.Table("users").Count(ctx)
	if err != nil {
		return err
	}

	c.Verbosef("%d users before the import", count)
}
```

<a name="prompting-for-input"></a>
## 提示输入

当命令需要运行者提供回答时（例如新用户的姓名和邮箱地址），你可以向他们提问。使用 `Ask` 获取文本，使用 `Secret` 获取输入时保持隐藏的内容（如密码），使用 `Confirm` 提出是非问题：

```go
package commands

import (
	"context"

	"go.laravel.com/console"
	"go.laravel.com/db"
	"go.laravel.com/hash"
)

// CreateUser 创建一个用户。
type CreateUser struct{}

func (*CreateUser) Name() string        { return "user:create" }
func (*CreateUser) Description() string { return "Create a user" }

func (*CreateUser) Run(ctx context.Context, c *console.Console) error {
	name, err := c.Ask(ctx, "What is the user's name?", console.Required())
	if err != nil {
		return err
	}

	email, err := c.Ask(ctx, "What is their email address?", console.Required())
	if err != nil {
		return err
	}

	password, err := c.Secret(ctx, "Choose a password", console.Required())
	if err != nil {
		return err
	}

	create, err := c.Confirm(ctx, "Create the user?", true)
	if err != nil || !create {
		return err
	}

	hashed, err := hash.Make(ctx, password)
	if err != nil {
		return err
	}

	err = db.Table("users").Insert(ctx, db.Values{"name": name, "email": email, "password": hashed})
	if err != nil {
		return err
	}

	c.Success("User created.")

	return nil
}
```

`Ask` 和 `Secret` 返回 `string`，而 `Confirm` 返回 `bool`。`Confirm` 的最后一个参数是运行者直接按 Enter 时得到的回答。要为 `Ask` 提供一个按 Enter 即可接受的默认值，请传入 `console.Default`：

```go
queue, err := c.Ask(ctx, "Which queue?", console.Default("default"))
```

每个提示都接收命令的上下文，因此如果运行者在提示期间按下 Ctrl+C，提示会返回该上下文的错误。返回这个错误会让命令以状态 130 退出，且不报告错误。

<a name="validating-answers"></a>
### 验证回答

传入 `console.Required()` 会拒绝空回答。对于你自己的规则，请传入 `console.Validate` 并附带一个在回答无效时返回错误的函数。提示会显示该错误的消息并再次提问，直到运行者给出有效的回答：

```go
email, err := c.Ask(ctx, "What is their email address?",
	console.Placeholder("you@example.com"),
	console.Required(),
	console.Validate(func(email string) error {
		if !strings.Contains(email, "@") {
			return errors.New("Enter an email address.")
		}

		return nil
	}),
)
```

`console.Placeholder` 会在空回答处显示变暗的示例文本，但不会把该示例当作回答。`console.Hint` 会在问题下方显示一行文字，说明该回答的用途：

```go
email, err := c.Ask(ctx, "What is their email address?",
	console.Hint("We'll send the welcome email here."),
)
```

<a name="menus"></a>
### 菜单

当回答必须是少数几个值之一（比如某个环境）时，请显示一个菜单。`Choice` 要求选择一项，运行者用方向键进行选择，然后返回该项。`MultiChoice` 允许运行者用空格键选择多项，并按你列出的顺序返回它们：

```go
env, err := c.Choice(ctx, "Which environment?", []string{"production", "staging"},
	console.Default("staging"),
)
if err != nil {
	return err
}

roles, err := c.MultiChoice(ctx, "Which roles?", []string{"admin", "editor", "viewer"},
	console.Defaults("editor"),
)
```

默认值必须是选项之一，而 `console.Defaults` 列出 `MultiChoice` 初始时已选中的选项。为任一菜单添加 `console.Searchable()` 可以让运行者通过输入来筛选选项，添加 `console.Required()` 则会让 `MultiChoice` 要求至少选择一项。

当你希望选项的标签与它返回的值不同时（比如你自己定义的环境常量，或显示在名称旁边的记录 ID），请把 `console.Item` 值传给 `c.Select`。每个条目都有 `Select` 返回的 `Value`、菜单显示的 `Label`，以及一个可选的、以变暗样式显示在标签旁边的 `Hint`：

```go
type Environment int

const (
	Production Environment = iota + 1
	Staging
)

env, err := c.Select(ctx, "Which environment?", []console.Item[Environment]{
	{Value: Production, Label: "Production", Hint: "Live customer traffic"},
	{Value: Staging, Label: "Staging", Hint: "Testing environment"},
}, console.Default(Staging))
```

`c.MultiSelect` 对多选做同样的事情，并返回它们的值。默认值和验证函数接收的是条目的值（如 `Staging`），而不是它们的标签。

<a name="suggestions-and-multiline-answers"></a>
### 建议与多行回答

`Ask` 可以在运行者输入时给出回答建议，建议既可以来自 `console.Suggest` 提供的固定列表，也可以来自 `console.SuggestFunc` 提供的、以当前已输入内容为参数的函数。按 Tab 会采用高亮的建议：

```go
language, err := c.Ask(ctx, "Which language?", console.Suggest("Go", "Python", "TypeScript"))
if err != nil {
	return err
}

emails, err := db.Table("users").Pluck[string](ctx, "email")
if err != nil {
	return err
}

email, err := c.Ask(ctx, "Which user?", console.SuggestFunc(func(input string) []string {
	var matches []string
	for _, email := range emails {
		if strings.HasPrefix(email, input) {
			matches = append(matches, email)
		}
	}

	return matches
}))
```

建议不会限制运行者可以输入的内容，因此如果回答必须匹配某个已知选项，请添加 `console.Validate`。该函数会在运行者每次按键时运行，因此请先加载它所需的内容（就像这个命令加载 `emails` 那样），而不是在函数内部查询数据库。

对于较长的回答，请添加 `console.Multiline()`。按 Enter 会另起一行，按 Escape 会显示完整的回答，此时再按 Enter 即可提交：

```go
description, err := c.Ask(ctx, "Describe your project", console.Multiline())
```

<a name="running-unattended"></a>
### 无人值守运行

当部署脚本或 cron 任务运行你的命令时，没有人在场回答它的提示。传入 `--no-interaction`（`-n`），每个提示就会采用其默认值。当标准输入不是终端时，Laravel 也会这样做。此时没有默认值的提示会失败，并且错误中会指出是哪个问题，因此对于可能无人值守运行的命令，请为它的每个提示提供默认值，或提供一个跳过该提示的选项，就像 `migrate --force` 跳过其确认一样。

由于 `--quiet` 本身不会关闭提示，要完全无人值守地运行，请同时传入这两个选项：

```shell
laravel user:create --quiet --no-interaction
```

<a name="showing-progress"></a>
## 显示进度

当命令要处理成千上万条记录时，进度条可以让运行者看到工作进行到了哪里。当你知道条目总数时使用进度条，不知道时则使用 spinner。例如，下面这个命令在删除未发布草稿的同时推进进度条：

```go
package commands

import (
	"context"

	"go.laravel.com/console"
	"go.laravel.com/model"

	"app/models"
)

// PrunePosts 删除未发布的草稿。
type PrunePosts struct{}

func (*PrunePosts) Name() string        { return "posts:prune" }
func (*PrunePosts) Description() string { return "Delete every unpublished draft" }

func (*PrunePosts) Run(ctx context.Context, c *console.Console) error {
	drafts, err := model.Query[models.Post]().WhereNull("published_at").Get(ctx)
	if err != nil {
		return err
	}

	bar := c.Progress(len(drafts), "Deleting drafts...")

	for _, draft := range drafts {
		if err := model.Delete(ctx, &draft); err != nil {
			bar.Fail("Couldn't delete the drafts.")

			return err
		}

		bar.Advance(1)
	}

	bar.Finish("Drafts deleted.")

	return nil
}
```

spinner 遵循同样的生命周期，只是没有总数：

```go
spinner := c.Spinner("Loading users...")

users, err := model.Query[models.User]().Get(ctx)
if err != nil {
	spinner.Fail("Couldn't load the users.")

	return err
}

spinner.Finish("Users loaded.")
```

调用 `Message` 可以更改显示的标签，调用 `Hint` 可以在其下方显示变暗的文本。每个进度条或 spinner 都要以 `Finish`、`Cancel` 或 `Fail` 结束。这些方法只会改变终端显示的内容，因此还需要从 `Run` 返回错误才能让命令失败。你可以同时从多个 goroutine 调用 `Advance`。

在进度条或 spinner 显示期间，命令写出的消息（如 `c.Warn`）会出现在它的上方。请在启动它之前先提出所有问题，并且一次只显示一个。当输出不是终端时（例如写入日志文件），进度条只会显示它结束时的那条消息。

<a name="processing-collections"></a>
### 处理集合

`c.ProgressEach` 会为切片中的每个条目运行一个函数，并在每个条目之后推进进度条。下面是用 `ProgressEach` 编写的 `posts:prune`：

```go
drafts, err := model.Query[models.Post]().WhereNull("published_at").Get(ctx)
if err != nil {
	return err
}

return c.ProgressEach(
	"Deleting drafts...",
	drafts,
	func(draft models.Post, bar *console.Progress) error {
		bar.Message("Deleting " + draft.Title + "...")

		return model.Delete(ctx, &draft)
	},
)
```

如果该函数返回错误，`ProgressEach` 会立即停止，把进度条标记为失败，并返回该错误。

<a name="running-work-with-a-spinner"></a>
### 带 spinner 执行工作

使用 `c.Spin` 可以在函数运行期间显示一个 spinner，并返回该函数的返回值：

```go
users, err := c.Spin("Loading users...", func() ([]models.User, error) {
	return model.Query[models.User]().Get(ctx)
})
```

如果该函数返回错误，spinner 会显示失败，`Spin` 会返回该错误。

要在一个标题之下同时显示多个进度条和 spinner（例如用于在各自 goroutine 中运行的工作），请从 `c.ProgressGroup` 返回的 `*console.ProgressGroup` 启动它们，然后用 `Finish` 结束该组。

<a name="handling-signals"></a>
## 处理信号

当有人按下 Ctrl+C，或进程管理器发送 `SIGTERM` 时，操作系统会向你的命令发送一个信号。默认情况下，Laravel 随后会结束 `Run` 接收到的上下文，因此进行中的查询会失败。如果你的命令返回了一个包装着该上下文错误的错误，它会以状态 130 退出且不再打印任何内容，而第二次 Ctrl+C 会立即终止进程。

有时命令不应该在某个步骤的中途停止。要在退出之前完成当前的工作单元，请捕获该信号。在 `Signals` 方法中列出这些信号，Laravel 就会把它们发送到 `c.Signals`，而不是结束命令的上下文，这样你就可以在一个安全的检查点停止。`console.ShutdownSignals()` 返回当前平台的标准关闭信号（Unix 上是 `os.Interrupt` 和 `SIGTERM`，Windows 上是 `os.Interrupt`）。例如，下面这个命令每次删除一百条草稿，并在处理完当前这一页之后停止：

```go
package commands

import (
	"context"
	"os"

	"go.laravel.com/console"
	"go.laravel.com/db"
)

// PrunePosts 删除未发布的草稿。
type PrunePosts struct{}

func (*PrunePosts) Name() string         { return "posts:prune" }
func (*PrunePosts) Description() string  { return "Delete every unpublished draft" }
func (*PrunePosts) Signals() []os.Signal { return console.ShutdownSignals() }

func (*PrunePosts) Run(ctx context.Context, c *console.Console) error {
	for {
		ids, err := db.Table("posts").
			WhereNull("published_at").
			OrderBy("id").
			Limit(100).
			Pluck[int64](ctx, "id")
		if err != nil || len(ids) == 0 {
			return err
		}

		if _, err := db.Table("posts").WhereIn("id", ids).Delete(ctx); err != nil {
			return err
		}

		select {
		case <-c.Signals:
			c.Info("Stopped. Run the command again to delete the rest.")

			return console.Exit(130)
		default:
		}
	}
}
```

捕获信号不会停止命令，也不会改变它的退出状态，第二次 Ctrl+C 同样不会终止进程。被中断时返回 `console.Exit(130)` 遵循了 shell 对 Ctrl+C 的标准约定，这样调用它的脚本就知道工作没有完成。如果信号在提示等待回答时到达，提示仍会停止，命令会以状态 130 退出。

`os.Interrupt` 在所有平台上都处理 Ctrl+C。在 Unix 上，你还可以捕获 `syscall.SIGTERM`、`syscall.SIGHUP`、`syscall.SIGQUIT`、`syscall.SIGUSR1` 和 `syscall.SIGUSR2`。

<a name="long-running-commands"></a>
### 长时间运行的命令

像 `serve`、`queue:work` 或你自己编写的 feed 轮询器这样的命令会一直运行，直到被停止。请用 `select` 等待上下文，并在上下文结束时返回。默认情况下，Laravel 会让每个命令在其整个生命周期内运行在一个[链路追踪](/go/docs/tracing) span 中。对于永不退出的命令，这个 span 会永远保持打开，并把该命令的所有工作归入同一个未完成的 trace。添加一个返回 `true` 的 `LongRunning` 方法，命令就会在没有该 span 的情况下运行：

```go
package commands

import (
	"context"
	"time"

	"go.laravel.com/console"

	"app/feeds"
)

// WatchFeeds 持续获取新文章，直到被停止。
type WatchFeeds struct{}

func (*WatchFeeds) Name() string        { return "feeds:watch" }
func (*WatchFeeds) Description() string { return "Fetch new posts from every feed until stopped" }
func (*WatchFeeds) LongRunning() bool   { return true }

func (*WatchFeeds) Run(ctx context.Context, c *console.Console) error {
	ticker := time.NewTicker(5 * time.Minute)
	defer ticker.Stop()

	for {
		if err := feeds.Refresh(ctx); err != nil {
			return err
		}

		select {
		case <-ctx.Done():
			return nil
		case <-ticker.C:
		}
	}
}
```

如果这项工作只需要按时间表进行，请改为对它进行[调度](/go/docs/scheduling)，这样你就不需要进程管理器来保持命令运行。

如果长时间运行的命令在内存中保存着需要定期维护的状态，比如要刷写到数据库的计数器，请添加一个返回 `true` 的 `WithTicks` 方法，为该命令启用应用的 [tick](/go/docs/tasks#ticks)：

```go
func (*WatchFeeds) LongRunning() bool { return true }
func (*WatchFeeds) WithTicks() bool   { return true }
```

在这些 tick 内部，`laravel.CurrentHost(ctx)` 会报告 `HostCommand`，其 `Command` 被设置为 `"feeds:watch"`，并且任何带有 `RunOnShutdown` 的 tick 都会在命令退出时最后再运行一次。

<a name="background-work"></a>
## 后台工作

控制台命令和[调度任务](/go/docs/scheduling)可以把它们的 `ctx` 传给 `laravel.Background` 来启动[后台工作](/go/docs/context#background-work)，就像处理器调用 `r.Background` 一样。命令返回时，Laravel 会等后台工作完成之后才让进程退出。例如，下面这个命令会在后台把一篇文章通告给某个 webhook：

```go
package commands

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/console"
	"go.laravel.com/httpclient"
	"go.laravel.com/model"

	"app/models"
)

// AnnouncePost 通告一篇已发布的文章。
type AnnouncePost struct{}

func (*AnnouncePost) Name() string        { return "posts:announce" }
func (*AnnouncePost) Description() string { return "Announce a post to the newsletter service" }

func (*AnnouncePost) Arguments() []laravel.Argument {
	return []laravel.Argument{
		{
			Name:        "ID",
			Description: "The ID of the post to announce",
			Required:    true,
		},
	}
}

func (*AnnouncePost) Run(ctx context.Context, c *console.Console) error {
	post, err := model.Find[models.Post](ctx, c.Args[0])
	if err != nil {
		return err
	}

	laravel.Background(ctx, func(ctx context.Context) error {
		_, err := httpclient.JSON(map[string]any{"post_id": post.ID, "title": post.Title}).
			EnsureSuccessful().
			Post(ctx, "https://example.com/webhooks/announcements")

		return err
	})

	c.Successf("Announcing %q.", post.Title)

	return nil
}
```

Laravel 最多等待 `SERVER_SHUTDOWN_TIMEOUT`（默认 20 秒），然后取消仍在运行的工作的上下文。后台工作的错误和 panic 会被记录到日志中，但不会改变命令的退出状态。

<a name="testing-commands"></a>
## 测试命令

要测试命令，请用 [`laraveltest.New`](/go/docs/testing#configuring-your-tests) 构建一个测试客户端，然后把命令行（`laravel` 之后的部分）传给它的 `Command` 方法：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/date"
	"go.laravel.com/db"

	"app/tests"
)

func TestPruningDeletesOnlyStaleDrafts(t *testing.T) {
	client := tests.New(t)
	now := date.Now(client.Context())

	err := db.Table("posts").Insert(client.Context(),
		db.Values{"title": "Old draft", "updated_at": now.AddDate(0, -2, 0)},
		db.Values{"title": "Older draft", "updated_at": now.AddDate(0, -3, 0)},
		db.Values{"title": "New draft", "updated_at": now},
	)
	if err != nil {
		t.Fatal(err)
	}

	client.Command("posts:prune --days=30").
		AssertSuccessful().
		AssertErrorOutputContains("Deleted 2 drafts.")

	client.AssertDatabaseMissing("posts", db.Values{"title": "Old draft"})
	client.AssertDatabaseHas("posts", db.Values{"title": "New draft"})
}
```

命令在测试的进程中运行，并使用测试客户端的数据库，因此它能看到测试创建的行。Laravel 会分别捕获标准输出和标准错误。`Line` 和 `Table` 的结果会写入标准输出（`AssertOutputContains`），而消息（来自 `Info`、`Success`、`Warn` 和 `Error`）以及 `Run` 返回的错误会写入标准错误（`AssertErrorOutputContains`）。使用 `AssertOutputMissing`、`AssertErrorOutputMissing` 和 `AssertNoOutput` 检查不应出现的输出，使用 `AssertExitCode` 或 `AssertFailed` 检查退出状态。

`Command` 会按空格拆分命令行，引号可以把多个单词组合成一个参数。要传入精确的参数字符串，请使用 `CommandArgs`：

```go
client.CommandArgs([]string{"posts:publish", "42", "--force"}).AssertSuccessful()
```

要测试提示，请按命令提问的顺序，为每个问题传入一个 `laraveltest.Answer`：

```go
client.Command("user:create",
	laraveltest.Answer("What is the user's name?", "Taylor"),
	laraveltest.Answer("What is their email address?", "taylor@laravel.com"),
	laraveltest.Answer("Choose a password", "secret-password"),
	laraveltest.Answer("Create the user?", "yes"),
).AssertSuccessful()
```

回答 `MultiChoice` 时用逗号分隔各个选项（如 `"admin, editor"`），回答 `Select` 或 `MultiSelect` 时使用条目的标签（如 `"Staging"`），回答多行提示时用 `\n` 连接各行。如果命令提出的问题与下一个回答不对应，或者从未提出你已回答的问题，测试就会失败。如果没有提供任何回答，每个提示都会采用其默认值，与使用 `-n` 时一样。

要测试信号捕获，请用 `laraveltest.Signal` 发送一个模拟信号：

```go
client.Command("posts:prune", laraveltest.Signal(os.Interrupt)).
	AssertExitCode(130).
	AssertErrorOutputContains("Stopped.")
```

> [!WARNING]
> 命令在测试中会执行真实的工作。例如，不带 `--show` 运行 `key:generate` 会写入你的 `.env` 文件。`serve` 在其上下文结束之前不会返回，因此请改用 [HTTP 测试](/go/docs/testing#making-requests)来测试你的路由。
