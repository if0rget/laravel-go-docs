# 开发

- [简介](#introduction)
- [在本地运行应用](#running-your-application-locally)
    - [WebSockets](#websockets)
    - [验证命令](#verification-commands)
- [使用 AI 智能体进行开发](#developing-with-ai-agents)
    - [项目指令与技能](#project-instructions-and-skills)
    - [与版本匹配的框架文档](#version-matched-framework-documentation)
    - [使用云端智能体进行开发](#developing-with-cloud-agents)

<a name="introduction"></a>
## 简介

Laravel for Go 应用的日常开发围绕着几样工具展开：用于同时运行服务器、队列 worker 和 Vite 的 `laravel dev`，用于构建和测试后端的 Go 工具链，以及能够与你一起实现并验证功能的 AI 编码智能体。

本指南介绍本地开发的工作流程，以及如何充分利用每个新应用中自带的智能体指令、技能和云端智能体工作流。

<a name="running-your-application-locally"></a>
## 在本地运行应用

在本地开发应用时，你通常希望 Web 服务器、队列 worker 和 Vite 的资源服务器同时运行。使用 `laravel dev` 可以一次启动这三者：

```shell
laravel dev
```

在 `laravel dev` 运行期间，保存 `.go` 文件、`go.mod`、`go.sum` 或 `.env` 都会重新构建并重启你的服务器和队列 worker，并在服务器就绪后刷新浏览器。`resources/` 中的前端修改会通过 Vite 热重载，而 `resources/views/` 中的模板修改会自动重新加载页面。

如果你想单独运行某一个进程，例如让 Vite 保持运行而手动重启服务器，可以使用 `package.json` 中的各个独立脚本：

```shell
npm run dev:server
npm run dev:queue
npm run dev:vite
```

你可以在项目内的任意目录下通过 `laravel` CLI 运行应用的[控制台命令](/go/docs/console)，例如 `laravel migrate` 或 `laravel route:list`。在没有安装 `laravel` CLI 的环境中，可以改为通过 Go 运行命令：

```shell
go run . route:list
```

<a name="websockets"></a>
### WebSockets

如果你的应用通过 WebSocket 广播事件，请在另一个终端中与 `laravel dev` 一起运行本地的 Reverb 服务器：

```shell
laravel reverb:start
```

要进一步了解如何配置本地服务器，请查阅 [WebSockets 指南](/go/docs/websockets)。

<a name="verification-commands"></a>
### 验证命令

在发起拉取请求或交付某项改动之前，请运行测试套件、Go 检查和前端检查，以便尽早发现错误：

```shell
go test ./...
gofmt -w .
go vet ./...
npm run types:check
npm run check
```

在迭代过程中，如果只想关注某个包或某个测试，可以向 Go 传入包路径和 `-run` 过滤条件，例如 `go test ./tests/feature -run TestPosts`。当 Go 文件没有变化时，Go 会缓存已通过的测试运行结果，所以在修改了 `.env`、环境变量或外部状态之后，如果想强制重新运行所有测试，请传入 `-count=1`：

```shell
go test -count=1 ./...
```

要自动修复前端的 lint 和格式问题，请运行 `npm run check:fix`。要进一步了解如何编写功能测试以及配置测试数据库，请查阅[测试指南](/go/docs/testing)。

<a name="developing-with-ai-agents"></a>
## 使用 AI 智能体进行开发

Laravel 可预测的包布局、显式的装配方式以及快速的测试反馈循环，为 AI 编码智能体提供了编写地道代码所需的上下文。每个新的 Laravel 应用都包含项目指令和有针对性的智能体技能，它们会告诉智能体各个包应该放在哪里、应用是如何测试的，以及到哪里去阅读与你所安装的框架版本完全对应的文档。

<a name="project-instructions-and-skills"></a>
### 项目指令与技能

在每个新应用的根目录下，你会看到两个指令文件和一个 `.agents/skills/` 目录：

- `AGENTS.md` 为编码智能体提供了一份简明的概览，涵盖应用的布局、验证命令和约定，包括面向资源的处理器包、测试实践，以及新包应该放在哪里。
- `CLAUDE.md` 导入了 `@AGENTS.md`，因此无论工具查找的是哪个文件，读到的都是同一份指令。
- `.agents/skills/` 中存放着八个 [Agent Skills](https://agentskills.io)，智能体在处理应用的特定领域时会按需加载它们：
    - `writing-laravel-go-apps` 帮助智能体定位已安装的框架文档、按领域组织包、编写精简的 CRUD 处理器包和子资源、在 `actions/` 中提取可复用的 action 函数，并遵循 Laravel for Go 的惯用写法。
    - `database-and-models` 涵盖模型结构体、关联标签与预加载、注册在 `migrations.All` 中的只进（forward-only）迁移、框架的表辅助函数，以及 `database/factories/` 中的工厂。
    - `validation-and-input` 涵盖带类型的请求体验证（`r.Validate` 和 `r.Bind`）、查询结构体（`r.Query` 和 `r.QueryInto`）、配合 `rule.Field` 使用的 `validation.For`、`model.Unique`/`model.Exists`，以及自定义规则。
    - `auth-and-authorization` 涵盖 `auth.Session[models.User]`、`models.CurrentUser`、命名的认证路由、`auth.Ability` 策略函数，以及 `auth.Authorize` 检查。
    - `queues-and-workflows` 涵盖如何在后台任务、队列任务（job）、持久化工作流以及事件/监听器之间做出选择，在 `jobs.All`/`workflows.All`/`listeners.All` 中进行显式注册，确定性的工作流步骤，以及保持精简的调度回调。
    - `testing-laravel-go-apps` 指导智能体在 `tests/feature/` 下编写 HTTP 功能测试、使用 `laraveltest.RefreshDatabase` 和工厂、模拟（fake）各个子系统，以及借助 `client.Context()` 直接测试任务（job）、监听器和调度逻辑。
    - `inertia-frontend` 指导智能体构建基于 Inertia v3、React、TypeScript 和 Tailwind CSS v4 的页面、表单、共享 props 以及 Vite Plus 资源。
    - `upgrading-laravel-go` 指导智能体升级 `go.laravel.com`、阅读新版本随附的 `docs/upgrade.md`、应用适用的破坏性变更迁移步骤，并验证测试。

随着应用的成长，请及时更新 `AGENTS.md` 和 `.agents/skills/`。把你的领域术语、`services/services.go` 中的自定义服务以及内部约定都记录进去，这样每一次智能体会话都会遵循你团队的模式。

<a name="version-matched-framework-documentation"></a>
### 与版本匹配的框架文档

由于 Laravel for Go 发展迅速，依赖训练数据记忆或网络搜索的 AI 智能体可能会猜出过时的函数签名，或者混淆其他框架的 API。为了避免这种情况，`go.laravel.com` 模块随附了与你的应用所依赖的确切版本相对应的完整 Markdown 指南。

`writing-laravel-go-apps` 技能中包含一个小型辅助脚本，它会根据你当前的 `go.mod` 打印出已安装文档目录的路径：

```shell
.agents/skills/writing-laravel-go-apps/scripts/docs-path.sh
```

智能体会运行这个脚本来读取 `<docs>/documentation.md`，并在编写代码之前打开与其正在处理的功能完全对应的指南。当你想搜索或浏览与应用已安装版本相匹配的离线指南时，也可以随时自己运行这个脚本。

<a name="developing-with-cloud-agents"></a>
### 使用云端智能体进行开发

除了本地开发之外，Laravel for Go 与 [Amp](https://ampcode.com)、[Cursor](https://cursor.com) 和 [Devin](https://devin.ai) 等云端编码智能体也能很好地配合。并行运行多个云端智能体，可以让你推进功能开发、重构和缺陷修复的速度远远快于在单个分支上串行工作：

- **多项功能并行推进。** 你可以同时把相互独立的任务分配给不同的云端智能体，例如添加一个资源端点、编写一个后台任务（job）和更新一个 Inertia 页面，然后在它们完成时逐一审查拉取请求。
- **在你审查之前快速完成验证。** Go 的快速编译、`go vet`、TypeScript 的类型检查器以及 Laravel 的隔离数据库功能测试，为远程智能体提供了清晰、客观的反馈。配合 `AGENTS.md`、`.agents/skills/` 和随附的版本匹配文档，云端智能体可以实现一项功能、运行 `go test ./...` 和 `npm run check`、自行修复所有问题，并发起一个可供直接审查的拉取请求。
- **每个拉取请求都可在线审查。** 当你把应用托管在 [Laravel Cloud](/go/docs/deployment#deploying-to-laravel-cloud) 上时，预览环境会自动构建并部署每一个拉取请求。你可以在合并之前，通过在线预览 URL 在真实的浏览器中测试智能体的工作成果，甚至无需在本地检出该分支。

要充分发挥并行云端智能体的作用，请使用 [`RefreshDatabase`](/go/docs/testing#refreshing-the-database) 和子系统模拟（fake）来保持测试快速且自包含，随着架构的演进及时更新 `AGENTS.md`，并把功能拆分为清晰、独立、智能体能够端到端验证的任务。
