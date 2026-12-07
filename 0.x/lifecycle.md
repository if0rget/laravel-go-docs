# 请求生命周期

- [简介](#introduction)
- [启动](#starting-up)
    - [创建应用](#creating-the-application)
    - [运行命令](#running-a-command)
- [处理请求](#handling-a-request)
    - [内核](#the-kernel)
    - [全局中间件与路由](#global-middleware-and-routing)
    - [路由](#the-route)
    - [发送响应](#sending-the-response)
- [关闭](#shutting-down)
- [启动代码应该放在哪里](#where-your-startup-code-goes)

<a name="introduction"></a>
## 简介

当你了解一个工具的工作原理时，使用起来会更有信心。本指南将带你从较高的层面浏览一遍 Laravel 应用：它如何启动，请求在到达你的处理器之前经历了什么，以及响应如何返回到浏览器。一路上，你会看到应该在哪里构建服务、添加中间件和处理错误。如果其中一些术语对你来说是陌生的，不必担心。每个术语都链接到了讲解它的指南，而且对整体有个大致的印象就足以开始了。

<a name="starting-up"></a>
## 启动

<a name="creating-the-application"></a>
### 创建应用

你在 `bootstrap/app.go` 中描述你的应用，其中的 `Options` 函数返回一个 `laravel.Options` 值。这些选项列出了你的路由、中间件、迁移、命令以及其他设置，但此时还没有任何东西运行。`main.go` 中的 `main` 函数把它们传给 `laravel.Run`：

```go
func main() {
	laravel.Run(bootstrap.Options())
}
```

你的测试通过 `tests/tests.go` 中的 `tests.New` 函数，使用同样的选项构建出同样的应用。

无论你的应用是在处理请求还是在运行测试，Laravel 都按以下顺序把它组装起来：

1. **配置。** Laravel 找到应用的根目录，从环境和 `.env` 文件中读取你的[配置](/go/docs/configuration)，并运行你的 [`Configure`](/go/docs/configuration#changing-laravels-configuration) 函数（如果有的话），以处理环境变量不便表达的设置，例如第二个数据库。
2. **包进行注册。** 你的每个[包](/go/docs/packages)都能看到最终的配置，并添加各自的路由、中间件、视图、迁移和命令。
3. **你的应用进行注册。** 如果你在 `bootstrap/app.go` 中提供了 `Register` 函数，Laravel 会在包注册之后调用它，这样你就可以借助 `app.Env()` 添加自定义的存储、mailer、队列连接或 OAuth 提供者。随后 Laravel 构建它的[默认中间件](/go/docs/middleware#laravels-default-middleware)，让你的包修改这些列表，再把它们传给你的 `Middleware` 函数，因此你的修改排在最后。`routes/` 中的路由文件会在包的路由之后运行。Laravel 还会准备好配置中描述的[数据库](/go/docs/database)、缓存、Session 和队列，不过直到第一次查询时它才会真正连接数据库。
4. **Laravel 检查结果。** 无效的环境变量或两个路由响应同一请求之类的错误会使应用停止。Laravel 会一次性列出所有问题，`laravel.Run` 会把它们打印出来并退出，此时应用还没有接受任何一个请求。

最后，Laravel 调用 `services.New`，由它构建应用自己的[服务](/go/docs/services)，例如应用所调用的各个 API 的客户端。这些服务只构建一次，此后每个请求、任务（job）和命令都共享它们。

Laravel 不会把应用的任何状态保存在全局变量中。相反，它把应用放进它所运行的每个请求、任务和命令的[上下文](/go/docs/context)中。正因如此，你的每个测试都可以构建一个属于自己的应用，拥有自己的路由、Session 和配置，并与其他测试并行运行。

<a name="running-a-command"></a>
### 运行命令

应用构建完成后，`laravel.Run` 会把应用的日志记录器设为默认的 `slog` 日志记录器，并把 `.env` 文件中的变量复制到进程的环境中，这样自行读取环境的库也能看到它们。然后它会从命令行读取命令名。

没有命令名时，`laravel.Run` 会运行 `serve`，它默认在 `127.0.0.1:8000` 上为你的应用提供服务。当你指定了某个[控制台命令](/go/docs/console)时，例如 `laravel route:list` 或你的应用自己定义的命令，`laravel.Run` 会改为运行该命令，并使用同样的配置、数据库和服务。

<a name="handling-a-request"></a>
## 处理请求

<a name="the-kernel"></a>
### 内核

每个请求首先进入 Laravel 的 HTTP 内核。Go 的 HTTP 服务器用一个标准的 `*http.Request` 调用你的应用，内核再把它包装成一个 [`web.Request`](/go/docs/requests)。只有当请求经由[受信任的代理](/go/docs/middleware#trusting-proxies)到达时，内核才会从 `X-Forwarded-*` 请求头中读取访问者的地址和协议。内核会为请求分配一个用于日志的[请求 ID](/go/docs/logging#request-ids)，并去掉路径末尾的斜杠，因此 `/users/` 会到达 `/users` 的路由。它还会把应用放进请求的[上下文](/go/docs/context#where-each-context-comes-from)中，这样你把 `r` 传给的那些代码就能访问你的配置、数据库和服务。

如果你的应用有[健康检查路由](/go/docs/routing#the-health-route)（例如 `/up`），内核会在此时、任何中间件运行之前就对它作出响应。

<a name="global-middleware-and-routing"></a>
### 全局中间件与路由

接下来，请求会经过全局[中间件](/go/docs/middleware)，它们在每个请求上都会运行。它们负责添加安全响应头、拒绝应用不提供服务的主机、响应 CORS 请求，以及去除表单输入中字符串两端的空白。它们在路由匹配之前运行，因此[方法伪造](/go/docs/routing#form-method-spoofing)可以把 HTML 表单的 `POST` 变成你的路由所期望的 `PUT` 或 `DELETE`。

然后路由器会找出与请求匹配的路由。如果有路由匹配该路径，但其中没有一个接受该请求的方法，响应就是 `405`。如果根本没有路由匹配，Laravel 会提供 `public/` 中匹配的文件。如果也没有匹配的文件，则由你的[回退路由](/go/docs/routing#fallback-routes)处理该请求，否则响应就是 `404`。

<a name="the-route"></a>
### 路由

Laravel 找到路由之后，该路由的[超时](/go/docs/routing#timeouts)开始计时，请求会依次经过路由的中间件，然后是它的处理器：

1. **路由文件的中间件组。** `routes/web.go` 中的路由会运行 `web` [中间件组](/go/docs/middleware#laravels-default-middleware)中的中间件，它们负责解密 Cookie、启动 Session 并检查 CSRF 令牌。你的应用还在 `bootstrap/app.go` 中为 `web` 组添加了 Session 认证和 Inertia 中间件。`routes/api.go` 中的路由则运行 `api` 中间件组，在你添加中间件之前这个组是空的，所以 API 路由没有 Session 或 Cookie。
2. **路由自身的中间件。** 也就是你[分配](/go/docs/middleware#assigning-middleware-to-routes)给该路由或包含它的路由组的中间件，例如 `auth.Authenticate`。
3. **处理器。** Laravel 会先读取请求体，因此格式错误或[过大](/go/docs/routing#request-limits)的请求体会在你的代码看到它之前就失败。然后你的[处理器](/go/docs/handlers)完成应用的工作并返回一个 `*web.Response`。

<a name="sending-the-response"></a>
### 发送响应

响应会以相反的顺序沿着路由的中间件向外返回，因此每个中间件都可以检查或修改它的状态码、响应头和 Cookie。当处理器返回 `web.Fail(err)` 或发生 panic 时，Laravel 会先把[错误渲染](/go/docs/errors)成一个响应。这样路由的中间件看到的就是一个普通的响应，例如 `404` 或 `500` 页面，与处理器成功时没有区别。

如果是某个中间件失败或发生了 panic,Laravel 同样会把它转换成错误响应。单个请求的失败绝不会拖垮整个服务器。

最外层的中间件返回之后，内核就会写出响应。此时 Session 已经保存完毕，所以[流式响应](/go/docs/responses#streamed-responses)或文件只有在这之后才开始发送。最后，内核会运行处理器通过 [`r.OnFinish`](/go/docs/context#running-work-after-the-response) 注册的函数，并记录该请求的状态码和耗时。

<a name="shutting-down"></a>
## 关闭

当服务器收到 `SIGTERM`，或者你按下 Ctrl+C 时，它会停止接受新的连接，关闭打开的[事件流](/go/docs/responses#event-streams)，并最多等待 `SERVER_SHUTDOWN_TIMEOUT`（默认 20 秒）让请求、[tick](/go/docs/tasks#ticks) 和[后台工作](/go/docs/context#background-work)完成，然后再运行标记了 `RunOnShutdown` 的 tick。要了解更多信息，请查阅部署指南中关于[优雅停止](/go/docs/deployment#stopping-gracefully)的章节。

<a name="where-your-startup-code-goes"></a>
## 启动代码应该放在哪里

包通过它们的 `Register` 方法参与上述每个步骤，该方法会添加包的路由、中间件、服务和命令，并且可以在应用启动时[检查自身的配置](/go/docs/packages#checks-at-startup)。你的应用不需要自己的包，因为 `bootstrap/app.go` 中的选项拥有同样的钩子，例如 `Configure`、`Register`、`Middleware` 和 `Services`，而且 Laravel 总是在所有包之后才应用它们。请把应用自己的启动代码放在那里。

如果你编写了一个想要发布并与社区分享的 Laravel 包，你需要实现 `Register`，用它从环境中读取包的设置，添加包的路由、中间件和命令，并完成你的应用会在 `bootstrap/app.go` 中做的其他任何事情。[包开发指南](/go/docs/packages)会告诉你具体做法。
