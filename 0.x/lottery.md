# Lottery

- [简介](#introduction)
- [抽签](#drawing)
    - [Session 清理概率](#session-cleanup-odds)
- [测试](#testing)

<a name="introduction"></a>
## 简介

有时你希望某段代码只在一小部分请求中运行，例如每 100 个请求中为 1 个请求记录额外的诊断信息，或者每 20 位访客中向 1 位展示反馈问卷。Lottery 会根据你指定的概率决定某个操作是否执行。Laravel 内部就使用 Lottery，在每 100 个请求中的 2 个请求上清理过期的 [Session](/go/docs/session#the-database-session-table)。

<a name="drawing"></a>
## 抽签

使用 `lottery.Odds(wins, outOf)` 定义一个 Lottery，然后调用 `Draw`，抽中时它返回 `true`。`Draw` 接收一个上下文，例如请求 `r`，这样测试就可以决定抽签的结果。你可以在应用的任何位置抽签，例如在处理器或中间件中。例如，下面这个仪表盘处理器会在每 20 次访问中的 1 次展示问卷：

```go
package dashboard

import (
	"go.laravel.com/inertia"
	"go.laravel.com/lottery"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	return inertia.Render("Dashboard", inertia.Props{
		"survey": lottery.Odds(1, 20).Draw(r),
	})
}
```

每次调用 `Draw` 都是一次新的抽签，因此同一位用户在某些访问中会看到问卷，在另一些访问中则不会。如果每位用户应该只抽一次并保留其结果，例如向每 10 位用户中的 1 位灰度发布新功能，请改为在[功能开关](/go/docs/feature-flags#defining-features)中抽签。Laravel 会为每位用户存储该开关的结果。

<a name="session-cleanup-odds"></a>
### Session 清理概率

默认的 100 分之 2 的概率适用于大多数应用。如果你希望 Laravel 更频繁或更少地清理过期 Session，请在 `bootstrap/app.go` 中应用的 [`configure` 函数](/go/docs/configuration#changing-laravels-configuration)里设置 `cfg.Session.Lottery`：

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Session.Lottery = lottery.Odds(1, 50)
}
```

<a name="testing"></a>
## 测试

随机的结果会让测试变得不稳定，因此你可以在测试中决定每次抽签的结果。在构建测试客户端时传入 `laraveltest.Lottery`。下面这个测试让每次抽签都中签，因此仪表盘总是会征求反馈：

```go
package feature_test

import (
	"testing"

	"go.laravel.com/laraveltest"
	"go.laravel.com/lottery"

	"app/database/factories"
	"app/tests"
)

func TestTheDashboardAsksForFeedback(t *testing.T) {
	client := tests.New(t, laraveltest.Lottery(lottery.AlwaysWin))
	user := client.Create(factories.User)

	client.ActingAs(&user).
		Get("/dashboard").
		AssertInertia("Dashboard").
		AssertProp("survey", true)
}
```

`laraveltest.Lottery` 接收以下结果之一，它们会决定测试应用中的每一次抽签，包括 Session 清理的抽签以及功能开关中的抽签：

```go
// 无论概率如何，每次抽签都中签...
laraveltest.Lottery(lottery.AlwaysWin)

// 无论概率如何，每次抽签都不中...
laraveltest.Lottery(lottery.AlwaysLose)

// 下一次抽签中签，再下一次不中，之后的抽签恢复随机...
laraveltest.Lottery(lottery.Fix(true, false))
```

每个测试都会构建自己的应用，因此向某个测试传入 `AlwaysWin` 绝不会影响并行运行的其他测试中的抽签。

`lottery.Fix` 会按照抽签在整个应用中发生的顺序，依次提供预先确定的结果。在 HTTP 测试中，Session 中间件可能会在你的处理器运行之前为清理进行抽签，[与页面共享功能](/go/docs/feature-flags#sharing-features-with-pages)的 `share` 函数也可能会抽签。要可靠地控制处理器中的抽签，请使用 `AlwaysWin` 或 `AlwaysLose`，或者使用 [`feature.Fake`](/go/docs/feature-flags#testing) 来固定某个特定的功能开关。
