# 验证

- [简介](#introduction)
- [验证快速入门](#validation-quickstart)
    - [定义输入](#defining-the-input)
    - [处理请求](#handling-the-request)
    - [可选字段](#optional-fields)
    - [请求可以省略的字段](#fields-a-request-may-leave-out)
    - [转换输入字段](#transforming-input-fields)
    - [在字段首次失败时停止](#bail)
    - [验证响应](#validation-responses)
- [显示错误与旧输入](#errors-and-old-input)
    - [包含多个表单的页面](#pages-with-several-forms)
- [基于请求的授权与规则](#request-hooks)
    - [授权请求](#authorizing-the-request)
    - [根据请求添加规则](#adding-rules-from-the-request)
- [在处理器中验证](#validating-in-a-handler)
    - [在处理器中添加规则](#adding-rules-in-the-handler)
    - [在验证之后添加错误](#adding-errors-after-validation)
- [可用规则](#rules)
    - [文本与选项](#text-and-choices)
    - [大小与数字](#sizes-and-numbers)
    - [日期与时间](#dates-and-times)
    - [格式](#formats)
    - [存在性与接受](#presence-and-acceptance)
    - [数据库记录](#database-records)
    - [密码](#passwords)
    - [当前密码](#current-password)
    - [文件](#files)
- [条件规则](#conditional-rules)
- [嵌套对象](#nested-objects)
- [验证列表](#validating-lists)
    - [包含与去重](#contains-and-distinct)
- [自定义消息与标签](#custom-messages-and-labels)
- [自定义规则](#custom-rules)
    - [查询数据库](#querying-the-database)
- [在没有请求的情况下验证数据](#validating-data-without-a-request)
- [测试](#testing)

<a name="introduction"></a>
## 简介

验证让你可以在使用应用收到的输入之前先对其进行检查。例如，注册表单提交时应当带有邮箱地址，API 客户端也不应该能够订购 `-3` 件商品。在 Laravel 中，你把期望的输入描述为一个 Go 结构体，并为它的字段指定规则。处理器只需一次调用就能用请求填充该结构体，并且只有在输入通过所有规则之后才会继续执行。如果没有通过，Laravel 会把用户重定向回表单，并向他们展示需要修正的地方。API 客户端则会收到一个列出各项错误的 JSON 响应。

Laravel 自带了针对文本、数字、日期、邮箱地址等格式、文件以及数据库记录的规则，你也可以编写自己的规则。为了了解各个部分如何配合，让我们来看一个验证表单的完整示例。

<a name="validation-quickstart"></a>
## 验证快速入门

举个例子，假设你的应用允许用户撰写博客文章。在 `routes/web.go` 中，一条路由展示新建文章的表单，另一条路由在用户提交表单后保存文章：

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/posts"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/posts/create", posts.Create).Name("posts.create")
	route.Post("/posts", posts.Store).Name("posts.store")
}
```

<a name="defining-the-input"></a>
### 定义输入

接下来，在存放文章处理器的包中，像使用 [`r.Bind`](/go/docs/requests#retrieving-input) 时那样，把表单的输入描述为一个带 `json` 标签的结构体。然后给该结构体添加一个 `Rules` 方法，用 `validation.For` 和 `rule.Field` 为它的字段附加规则：

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"

	"app/models"
)

type StorePost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255), model.Unique[models.Post]()),
		rule.Field(&f.Body, rule.Required),
	)
}
```

Laravel 按你书写的顺序检查每个字段的规则，并在读取输入和报告错误时把每个字段指针对应到它的 `json` 标签名。由于每个字段都是通过结构体指针（`&f.Title`）引用的，拼错的字段名无法通过编译。想进一步了解可以使用的规则，请查阅[可用规则](#rules)。

你不需要为字段的 Go 类型编写规则，因为 Laravel 会替你检查类型。`string` 字段只接受文本，`int` 字段只接受整数。例如，`age=abc` 会以 "The age field must be an integer." 失败，并且该字段的其他规则不会运行。

<a name="handling-the-request"></a>
### 处理请求

现在，在 `Store` 处理器中以该结构体的类型调用 `r.Validate`。`Validate` 用请求填充结构体，并根据规则检查输入。如果输入未通过，`Validate` 会返回一个错误，你把它原样传给 `web.Fail` 即可：

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{Title: form.Title, Body: form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", "post", post.ID)
}
```

只有当输入符合结构体并通过所有规则时，`Store` 处理器的其余部分才会运行。否则，`web.Fail` 会带着错误信息把用户送回表单，处理器也就不会创建文章。

请像这个处理器对 `Title` 和 `Body` 所做的那样，自己把每个允许的字段复制到模型中。你写下的结构体字面量列出了请求唯一可以设置的列，所以用户无法往表单里添加 `is_admin=1` 来修改一个你从未向他们展示过的列。不要把输入直接验证到模型结构体本身，因为那样请求就可以设置模型的每一个字段。想了解更多，请查阅模型指南中关于[从表单获取值](/go/docs/models#taking-values-from-a-form)的章节。

<a name="optional-fields"></a>
### 可选字段

如果用户可以把某个字段留空（比如文章的摘要），就不要加 `rule.Required`。Laravel 默认的 `TrimStrings` 和 `ConvertEmptyStrings` [中间件](/go/docs/middleware#laravels-default-middleware)会在验证运行之前把空的文本输入转换为 `null`。如果用户确实填写了该字段，该字段的其他规则仍然会检查它的值：

```go
type StorePost struct {
	Title   string  `json:"title"`
	Excerpt *string `json:"excerpt"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Excerpt, rule.Max(500)),
	)
}
```

`Max` 和 `Date` 这样的普通规则会跳过缺失、空白或为 `null` 的字段。当空值应当导致失败时，请添加 `rule.Required`。如果处理器需要区分“用户留空的字段”和“空字符串”，请像 `Excerpt` 那样把字段声明为指针。当用户把字段留空时，该指针为 `nil`。

<a name="fields-a-request-may-leave-out"></a>
### 请求可以省略的字段

指针无法区分“请求省略的字段”和“请求发送了但为空的字段”。HTML 表单会发送每一个字段，所以通常这没什么问题。但 JSON `PATCH` 请求，或者只发送变更内容的 Inertia 表单，会省略用户没有动过的字段。在这种情况下，缺失的字段通常意味着“保留当前值”，而 `null` 意味着“清空它”。

请把这些字段声明为 `validation.Sometimes[T]`。当请求省略某个字段时，它的 `Present` 为 `false`，验证会跳过它的所有规则，包括 `rule.Required`。当请求发送了该字段时，`Present` 为 `true`，`Value` 保存请求发送的内容，它的规则照常运行：

```go
package profile

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type EditProfile struct {
	Name validation.Sometimes[string]  `json:"name"`
	Bio  validation.Sometimes[*string] `json:"bio"`
}

func (f *EditProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Bio, rule.Max(1000)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[EditProfile]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{
		"name": form.Name,
		"bio":  form.Bio,
	}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

| 请求 | `Name` | `Bio` |
| --- | --- | --- |
| 两个字段都省略 | 不存在 | 不存在 |
| 发送 `name` 为 `"Taylor"` | 存在，`"Taylor"` | 不存在 |
| 发送 `bio` 为 `null` 或空白 | 不存在 | 存在，`nil` |
| 发送 `name` 为 `null` 或空白 | 失败："The name field is required." | 不存在 |

因此，`Sometimes` 字段上的 `rule.Required` 表示“如果发送了，就不能为空”。对于无法保存 `null` 的字段（例如 `Sometimes[int]` 类型的数量），当请求发送 `null` 时会按必填规则失败，因为否则规则会跳过这个 `null`，而处理器会写入一个从未经过 `Min` 检查的 `0`。如果 `null` 应当清空字段，请像 `Bio` 那样把它声明为指针。你可以把 `Sometimes` 字段直接传入 [`db.Values`](/go/docs/models#updating-only-the-fields-a-request-sends)：Laravel 会写入请求发送了的字段，并略过没有发送的字段。当你需要自己检查某个字段时，`Get` 会返回它的值以及请求是否发送了它。当 `Sometimes` 字段保存的是一个结构体时，字段缺失也会跳过该结构体的规则，所以 `Address` 的规则只在请求发送了 `address` 时才适用。

<a name="transforming-input-fields"></a>
### 转换输入字段

有时你会想在验证或存储之前统一字段的大小写：把邮箱地址转换为小写，这样无论用户怎么输入，数据库的唯一索引都能匹配；或者把国家代码和优惠码转换为大写。你可以给输入结构体上的任意字符串字段添加 `transform:"lowercase"` 或 `transform:"uppercase"` 标签：

```go
package auth

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"

	"app/models"
)

type RegisterUser struct {
	Name    string `json:"name"`
	Email   string `json:"email" transform:"lowercase"`
	Country string `json:"country" transform:"uppercase"`
}

func (f *RegisterUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email, model.Unique[models.User]()),
		rule.Field(&f.Country, rule.Required, rule.Size(2)),
	)
}
```

Laravel 在把请求绑定到结构体的过程中执行 `transform` 标签，早于 `Rules`、验证规则和你的处理器看到该值。如果用户提交了 `Taylor@Example.com`，`model.Unique` 会用 `taylor@example.com` 查询数据库，你的处理器收到的也是 `taylor@example.com`。当浏览器表单验证失败时，旧输入保留的是用户最初输入的内容。

`transform` 标签支持 `string` 字段（以及自定义的字符串类型），也支持字符串的指针、`validation.Sometimes`、切片、数组和 map。它对 `r.Validate`、`r.Bind`、`r.Query` 以及它们的 `*Into` 变体都生效。如果要在每个请求上转换某个字段，而不管它由哪个结构体绑定，请改用带 [`r.Transform`](/go/docs/requests#transforming-input) 的中间件。

<a name="bail"></a>
### 在字段首次失败时停止

有时你会想在字段第一次失败之后就停止检查它，以便对一个已经过长的标题跳过数据库查询。为此，请把 `rule.Bail` 放在该字段规则的最前面。在这个示例中，如果标题超过 255 个字符，`Unique` 规则就不会查询数据库：

```go
rule.Field(&f.Title,
	rule.Bail,
	rule.Required,
	rule.Max(255),
	model.Unique[models.Post](),
)
```

`Bail` 只会停止它自己所在的字段。其他字段会继续验证，所以用户仍然能看到每一个需要修正的字段。当 `rule.Required` 这样的[存在性规则](#presence-and-acceptance)失败时，即使没有 `Bail`，Laravel 也会跳过该字段其余的规则。

<a name="validation-responses"></a>
### 验证响应

当验证失败并且你把错误传给 `web.Fail` 时，Laravel 会根据请求的种类作出响应：

- `web` 组路由上的浏览器表单会被重定向回上一个页面。错误和提交的输入会存入 Session，这样表单就可以[显示它们](#errors-and-old-input)。
- [Inertia](/go/docs/inertia#validation-errors) 表单会得到同样的重定向，页面则通过它的 `errors` prop 收到错误。
- [期望 JSON](/go/docs/requests#content-negotiation) 的请求，或 `api` 组中的路由，会得到 `422 Unprocessable Content`，其中的错误以 JSON 表示。
- 对没有 Session 的路由发起的浏览器请求无法通过重定向携带错误，所以它会得到 `422` 错误页面。

JSON 响应包含一个 `message`，其中是第一条错误以及其余错误的数量；还包含一个 `errors` 对象，其中是每个字段的消息。嵌套字段的键使用点号：

```json
{
    "message": "The title field is required. (and 1 more error)",
    "errors": {
        "title": ["The title field is required."],
        "author.name": ["The author.name field is required."]
    }
}
```

<a name="errors-and-old-input"></a>
## 显示错误与旧输入

当 Web 路由上的验证失败时，Laravel 会带着验证错误把用户重定向回去，这样你的页面就可以在每个字段旁边或表单上方的摘要中显示这些错误。

#### Inertia

如果你的应用使用 [Inertia](/go/docs/inertia#validation-errors)，Laravel 会自动填充页面的 `errors` prop，同时保持用户的输入不变。Inertia 的 `<Form>` 组件通过它的 render prop 暴露 `errors`，所以你可以显示单个字段的消息，或者遍历表单上的每一条错误：

```tsx
import { Form } from "@inertiajs/react";

export default function CreatePost() {
    return (
        <Form action="/posts" method="post">
            {({ errors }) => (
                <>
                    {Object.keys(errors).length > 0 && (
                        <ul className="errors">
                            {Object.entries(errors).map(([field, message]) => (
                                <li key={field}>{message}</li>
                            ))}
                        </ul>
                    )}

                    <label htmlFor="title">Title</label>
                    <input id="title" name="title" />
                    {errors.title && <p className="error">{errors.title}</p>}
                </>
            )}
        </Form>
    );
}
```

#### 模板

在渲染服务端[视图](/go/docs/views)时，Laravel 会把错误和提交的输入闪存到 Session 中，供下一个请求使用。使用 `error` 读取某个字段的第一条错误，使用 `old` 把用户输入的内容重新填回字段：

```html
<!-- resources/views/posts/create.html -->

<form method="POST" action="{{route "posts.store"}}">
    {{csrfField}}

    <label for="title">Title</label>
    <input id="title" name="title" value="{{old "title"}}">

    {{with error "title"}}<p class="error">{{.}}</p>{{end}}

    <button>Publish</button>
</form>
```

视图从 Session 中读取错误和旧输入，所以展示表单的处理器不需要把它们传给视图：

```go
func Create(r *web.Request) *web.Response {
	return web.View("posts.create", nil)
}
```

`old` 的第二个参数是默认值，编辑表单会用它来传入记录的当前值，例如 `{{old "title" .Post.Title}}`。在用户提交表单之前，字段显示的是这个值；提交失败之后，显示的是用户输入的内容。

你的视图也可以用 `errors` 读取所有错误，其顺序与表单结构体声明字段的顺序一致。要在表单上方列出每一条消息，请遍历各个字段及其消息：

```html
{{with errors}}
    <ul class="errors">
        {{range .}}{{range .Messages}}<li>{{.}}</li>{{end}}{{end}}
    </ul>
{{end}}
```

想查看一个能显示错误的完整表单（包括下拉菜单和复选框），请查阅模板指南中关于[验证错误与旧输入](/go/docs/templates#validation-errors-and-old-input)的章节。

如果你需要在处理器中获取错误或旧输入，`r.Session().Errors("")` 返回错误，`r.Session().OldInput("title")` 返回某个字段提交的值以及请求是否发送了它。

旧输入永远不会包含密码或上传的文件，所以用户需要重新输入这些内容。Laravel 会略去任何名为 `password`、`password_confirmation` 或 `current_password` 的字段。要让其他字段（比如卡号）也不进入 Session，请把它们列在 [`DontFlash`](/go/docs/errors#keeping-input-out-of-old-input) 中。

<a name="pages-with-several-forms"></a>
### 包含多个表单的页面

当一个页面上有两个表单拥有相同的字段时（例如登录表单和注册表单都有 `email` 字段），请给每个表单的错误分配各自的错误包（error bag），把它们区分开。使用 `r.ValidateIn` 并传入错误包的名称来进行验证：

```go
form, err := r.ValidateIn[Login]("login")
if err != nil {
	return web.Fail(err)
}
```

#### Inertia

Inertia 页面会在命名错误包的名称之下收到它的错误（例如 `errors.login.email`）。把 `errorBag` 传给 `<Form>`，它的 `errors` render prop 就会自动限定在该表单范围内：

```tsx
import { Form } from "@inertiajs/react";

export default function LoginForm() {
    return (
        <Form action="/login" method="post" errorBag="login">
            {({ errors }) => (
                <>
                    {Object.keys(errors).length > 0 && (
                        <ul className="errors">
                            {Object.entries(errors).map(([field, message]) => (
                                <li key={field}>{message}</li>
                            ))}
                        </ul>
                    )}

                    <label htmlFor="email">Email</label>
                    <input id="email" name="email" type="email" />
                    {errors.email && <p className="error">{errors.email}</p>}
                </>
            )}
        </Form>
    );
}
```

#### 模板

在模板中，把错误包的名称传给 `error` 或 `errors`，即可读取该表单的消息。不传名称时，它们读取的是默认错误包，也就是 `r.Validate` 存放错误的地方：

```html
{{with error "email" "login"}}<p class="error">{{.}}</p>{{end}}
```

要列出某个命名表单的每一条消息，请把错误包的名称传给 `errors`：

```html
{{with errors "login"}}
    <ul class="errors">
        {{range .}}{{range .Messages}}<li>{{.}}</li>{{end}}{{end}}
    </ul>
{{end}}
```

错误包区分的是消息，而不是旧输入，所以当同一页面上的两个表单都用 `old` 恢复它们的值时，请使用不同的字段名。

#### 限定处理器错误的范围

处理器在 `r.ValidateIn` 之后报告的额外错误会进入同一个错误包。例如，当 `auth.Attempt` 拒绝了登录表单的密码，或者[限流](/go/docs/rate-limiting)的 `On` 方法把过多的尝试转换为错误时，该消息会落在 `login` 错误包中，与表单的其他错误放在一起。

#### 动态表单名称

当页面为每个条目重复渲染一个表单时（例如每条评论各有一个内联编辑表单），请加入一个隐藏的 `_form` 输入，并给它一个 `comment-42` 这样的唯一名称。`r.Validate` 会自动把 `_form` 用作错误包，并且不把它放进旧输入。JSON 响应不会标出错误包的名称。

<a name="request-hooks"></a>
## 基于请求的授权与规则

有时表单需要的不只是固定的规则。例如，重命名团队的表单应当检查用户是否有权重命名它，某条规则也可能取决于发起请求的是谁。为了把这些逻辑放在表单规则旁边，而不是散落在每个验证该表单的处理器中，可以给表单类型添加一个 `Authorize` 方法、一个接收请求的 `Rules` 方法，或者两者都加。

`Validate` 会先调用 `Authorize`，此时还没有绑定输入；等输入绑定之后再调用 `Rules`。假设每个 `User` 都有一个 `IsAdmin` 标志和一个 `IsPremium` 套餐。只有管理员可以重命名他们的团队，而高级套餐的团队可以使用更长的名称：

```go
package teams

import (
	"go.laravel.com/auth"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateTeam struct {
	Name string `json:"name"`
}

func (UpdateTeam) Authorize(r *web.Request) error {
	user := r.User[models.User]()

	return auth.Allow(user != nil && user.IsAdmin)
}

func (f *UpdateTeam) Rules(r *web.Request) (validation.Rules, error) {
	limit := 50
	if user := r.User[models.User](); user != nil && user.IsPremium {
		limit = 255
	}

	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(limit)),
	), nil
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateTeam]()
	if err != nil {
		return web.Fail(err)
	}

	// 只有管理员能到达这里，并且名称符合其套餐的限制...

	return web.Back()
}
```

这两个方法都是可选的，一个表单只有一个 `Rules` 方法，它要么接收请求，要么不接收任何参数。当 `Rules` 无法构建规则时（例如某个查询失败），它返回该错误，`Validate` 也会返回这个错误。

<a name="authorizing-the-request"></a>
### 授权请求

`Authorize` 在验证之前运行。如果它返回一个错误，`Validate` 会直接返回该错误而不验证输入，所以提交表单的陌生人看到的是 `403`，而不是验证错误。`auth.Allow(false)` 会以 `403` 和消息 "This action is unauthorized." 失败。

要告诉用户你为什么拒绝了请求，请返回带有你自己消息的 `auth.Deny`。例如，下面这个表单只允许团队的所有者重命名团队，并通过路由的 `{team}` 参数查找团队：

```go
func (RenameTeam) Authorize(r *web.Request) error {
	team, err := model.FromRoute[models.Team](r, "team")
	if err != nil {
		return err
	}

	user := r.User[models.User]()
	if user == nil || user.ID != team.OwnerID {
		return auth.Deny("Only the team's owner can rename it.")
	}

	return nil
}
```

如果任何已登录用户都可以提交某个表单（比如评论表单），请返回 `auth.Authenticated(r)`。访客会得到与 [`auth.Authenticate` 中间件](/go/docs/authentication#redirecting-guests)相同的响应：重定向到登录页面，或者对期望 JSON 的请求返回 `401`：

```go
func (StoreComment) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}
```

<a name="authorizing-with-a-policy"></a>
#### 使用策略授权

当由[策略（policy）](/go/docs/authorization)决定谁可以提交表单时，请在 `Authorize` 中返回带有该策略能力的 `auth.Authorize`。在 `PUT /posts/{post}` 这样的路由上，先找到文章，再检查当前用户是否可以更新它：

```go
func (UpdatePost) Authorize(r *web.Request) error {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return err
	}

	return auth.Authorize(r, policies.UpdatePost(&post))
}
```

被拒绝时会得到该策略的响应，比如带有其消息的 `403`。想了解更多，请查阅授权指南中关于[授权表单](/go/docs/authorization#authorizing-a-form)的章节。

<a name="adding-rules-from-the-request"></a>
### 根据请求添加规则

有时规则需要 URL 所指定的某条记录。例如，假设顾客在 `POST /products/{product}/orders` 订购商品，而每个 `Product` 都有一个 `Stock` 字段。订单要求的数量不应超过该商品的库存。要在 `Rules` 方法中找到该商品，请用路由参数的名称调用 `model.FromRoute`：

```go
package orders

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StoreOrder struct {
	Quantity int `json:"quantity"`
}

func (f *StoreOrder) Rules(r *web.Request) (validation.Rules, error) {
	product, err := model.FromRoute[models.Product](r, "product")
	if err != nil {
		return validation.Rules{}, err
	}

	return validation.For(f,
		rule.Field(&f.Quantity, rule.Required, rule.Min(1), rule.Max(product.Stock)),
	), nil
}
```

如果没有商品拥有 URL 中的 ID，请求会得到 `404`。

`Rules` 也可以读取表单自身的字段，因为 `Validate` 在调用 `Rules` 之前就绑定了输入。例如，一个可用性监控器在监控类型为 HTTP 时把目标作为 URL 来检查，在类型为 ping 时则作为主机名来检查：

```go
type StoreMonitor struct {
	Kind   string `json:"kind"`
	Target string `json:"target"`
}

func (f *StoreMonitor) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Kind, rule.Required, rule.In("http", "ping")),
		rule.Field(&f.Target,
			rule.Required,
			rule.When(f.Kind == "http", rule.URL),
			rule.When(f.Kind != "http", rule.Regex(`^[A-Za-z0-9.-]+$`)),
		),
	)
}
```

<a name="validating-in-a-handler"></a>
## 在处理器中验证

大多数处理器会把验证错误传给 `web.Fail`。如果你想自己决定验证失败时发生什么，请用 `errors.AsType` 查找 `*web.InputError`。例如，页面侧边栏中的优惠券表单可能想把购物者送到购物车，而不是送回上一个页面。下面这个处理器闪存错误和输入，然后重定向到 `/cart`：

```go
package coupons

import (
	"errors"

	"go.laravel.com/web"
)

func Apply(r *web.Request) *web.Response {
	form, err := r.Validate[ApplyCoupon]()

	if invalid, ok := errors.AsType[*web.InputError](err); ok {
		return web.Redirect("/cart").WithErrors(invalid).WithInput()
	}
	if err != nil {
		return web.Fail(err)
	}

	// 使用 form 应用优惠券...

	return web.Redirect("/cart")
}
```

`InputError` 的 `Fields` 保存各字段的错误，它的 `Bag` 则是表单的[错误包](#pages-with-several-forms)名称。在重定向上链式调用 `WithErrors` 会把这些错误闪存到 Session 中，供下一个请求使用。任何其他错误都意味着验证没能完成（例如在执行 [`Unique` 规则](#database-records)时数据库宕机）。请把这种错误传给 `web.Fail`，以便 Laravel 上报它。

<a name="adding-rules-in-the-handler"></a>
### 在处理器中添加规则

有时规则需要一个只有处理器才拥有的值，比如处理器加载的团队；或者某个小端点并不需要一个包级别的表单结构体。你可以把 `rule.Field` 参数直接传给 `r.ValidateInto`，用捕获了处理器中的值的规则来验证一个内联结构体。例如，下面这个处理器在检查新名称是否唯一时，会忽略该团队自己所在的行：

```go
package teams

import (
	"go.laravel.com/model"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

func Rename(r *web.Request) *web.Response {
	team, err := model.FromRoute[models.Team](r, "team")
	if err != nil {
		return web.Fail(err)
	}

	var form struct {
		Name string `json:"name"`
	}
	err = r.ValidateInto(&form,
		rule.Field(&form.Name,
			rule.Required,
			rule.Max(255),
			model.Unique[models.Team]().Ignore(team),
		),
	)
	if err != nil {
		return web.Fail(err)
	}

	// 重命名团队...

	return web.Back()
}
```

如果你更喜欢使用带有自己的 `Rules` 和 `Authorize` 方法的具名表单结构体，可以为加载到的值添加一个未导出字段，在结构体上设置好它，然后不带额外参数地调用 `r.ValidateInto(&form)`。绑定过程不会触碰未导出字段，所以 `Authorize` 和 `Rules` 读到的就是你设置的值。（`ValidateInInto` 在指针之前接收一个错误包名称，用于[命名错误包](#pages-with-several-forms)；`r.QueryInto` 也以同样的方式接受内联的 `rule.Field` 参数。）

如果验证失败，Laravel 会带着错误信息和用户的输入把浏览器重定向回表单，并给 API 客户端返回一个列出各项错误的 `422` JSON 响应。

<a name="adding-errors-after-validation"></a>
### 在验证之后添加错误

规则一次只检查一个字段，所以它们无法表达应用的全部业务逻辑。例如，酒店房间是否空闲，既取决于客人选择的两个日期，也取决于数据库中已有的预订。

对于这样的检查，请先验证规则能够验证的部分，其余的在处理器中完成。如果输入没有通过你的检查，请返回带有字段及其消息的 `web.Invalid`。用户会得到与验证失败相同的响应：带着错误信息和用户输入重定向回表单，或者对 API 客户端返回 `422` JSON 响应：

```go
package bookings

import (
	"go.laravel.com/date"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StoreBooking struct {
	RoomID   int64     `json:"room_id"`
	StartsOn date.Date `json:"starts_on"`
	EndsOn   date.Date `json:"ends_on"`
}

func (f *StoreBooking) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.RoomID, rule.Required, model.Exists[models.Room]()),
		rule.Field(&f.StartsOn, rule.Required),
		rule.Field(&f.EndsOn, rule.Required, rule.After(&f.StartsOn)),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreBooking]()
	if err != nil {
		return web.Fail(err)
	}

	taken, err := model.Query[models.Booking]().
		WhereEq("room_id", form.RoomID).
		WhereLt("starts_on", form.EndsOn).
		WhereGt("ends_on", form.StartsOn).
		Exists(r)
	if err != nil {
		return web.Fail(err)
	}

	if taken {
		return web.Invalid("starts_on", "The room is already booked for some of those dates.")
	}

	// 保存预订...

	return web.RedirectRoute("bookings.index")
}
```

要给嵌套字段添加错误，请用以点号分隔的路径来指明该字段（例如 `items.0.quantity`）。

如果你想边检查边收集错误，请声明一个 `validation.Errors`，每发现一个问题就用字段路径和消息调用 `Add`。一个字段可以有多条消息。把收集到的错误传给 `web.InvalidErrors`，Laravel 就会带着你添加的所有错误把用户重定向回表单，或者给 API 客户端返回一个列出这些错误的 `422` JSON 响应。

例如，下面这个处理器根据商品的库存检查订单中的每一项：

```go
func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreOrder]()
	if err != nil {
		return web.Fail(err)
	}

	var invalid validation.Errors
	for i, item := range form.Items {
		product, err := model.Find[models.Product](r, item.ProductID)
		if err != nil {
			return web.Fail(err)
		}

		if item.Quantity > product.Stock {
			invalid.Add(
				fmt.Sprintf("items.%d.quantity", i),
				fmt.Sprintf("Only %d are left in stock.", product.Stock),
			)
		}
	}

	if len(invalid) > 0 {
		return web.InvalidErrors(invalid)
	}

	// 保存订单...

	return web.RedirectRoute("orders.index")
}
```

如果页面有[多个表单](#pages-with-several-forms)，请把错误的 `Bag` 设置为该表单的错误包：`&web.InputError{Bag: "booking", Fields: invalid}`。

要验证查询字符串参数（比如会丢弃无效值的搜索筛选条件，或必需的 OAuth 回调参数），请使用 [`r.Query`](/go/docs/requests#query-string-input)。

<a name="rules"></a>
## 可用规则

以下各节列出了 Laravel 自带的所有规则，按每条规则所检查的值的种类分组。这些规则位于 `go.laravel.com/validation/rule` 包中。带设置的规则以函数形式调用（`rule.Max(100)`），不带设置的规则则作为值使用（`rule.Required`）：

```go
func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(100)),
		rule.Field(&f.Status, rule.Required, rule.In("draft", "published")),
	)
}
```

大多数规则会跳过缺失、空白或为 `null` 的字段，所以请给必须有值的字段添加 `rule.Required`。

<a name="text-and-choices"></a>
### 文本与选项

| 规则 | 当值满足以下条件时通过 |
| --- | --- |
| `Min(3)` | 至少 3 个字符的文本，用于 `string` 字段 |
| `Max(255)` | 至多 255 个字符的文本，用于 `string` 字段 |
| `In("draft", "published")` | 是这些选项之一。对于列表，每一项都是选项之一时通过 |
| `NotIn("admin", "root")` | 不是这些选项中的任何一个 |
| `Confirmed` | 与 `<name>_confirmation` 字段相同（例如 `password_confirmation`）|
| `Same(&f.Email)` | 与另一个字段相同 |
| `Different(&f.Username)` | 与另一个字段不同 |
| `Alpha` | 只包含字母，可以是任何语言的字母（例如 `José`）|
| `AlphaNum` | 任何语言的字母以及数字 |
| `AlphaDash` | 任何语言的字母、数字、短横线和下划线 |
| `ASCII` | 只包含 ASCII 字符。与 `AlphaDash` 搭配可用于 `jane_doe` 这样的用户名 |
| `Lowercase` | 已经是小写 |
| `Uppercase` | 已经是大写 |
| `StartsWith("+1", "+44")` | 以其中某个前缀开头 |
| `EndsWith(".jpg", ".png")` | 以其中某个后缀结尾 |
| `DoesntStartWith("_")` | 不以其中任何前缀开头 |
| `DoesntEndWith(".exe")` | 不以其中任何后缀结尾 |
| `Digits(4)` | 恰好 4 位数字 |
| `DigitsBetween(4, 6)` | 4 到 6 位数字 |
| `MinDigits(4)` | 至少 4 位数字 |
| `MaxDigits(6)` | 至多 6 位数字 |
| `String` | 文本，用于 `any` 类型的字段。`string` 字段已自带这条规则 |

长度按字符而不是字节计算，并且限制值包含边界。

`In` 和 `NotIn` 也接受枚举类型的常量：`rule.In(StatusDraft, StatusPublished)`。这些规则按请求发送每个常量时的形式进行比较，所以没有 `MarshalText` 方法的 `int` 枚举接受 `0` 和 `1`。如果你的选项保存在一个 `[]string` 中，请用 `rule.In(kinds...)` 把切片展开传给 `In`。

<a name="sizes-and-numbers"></a>
### 大小与数字

| 规则 | 当值满足以下条件时通过 |
| --- | --- |
| `Min(1)` | 至少为 1 |
| `Max(100)` | 至多为 100 |
| `Between(1, 99)` | 从 1 到 99，包含边界 |
| `Size(12)` | 恰好为 12 |
| `GT(&f.Minimum)` | 大于另一个字段 |
| `GTE(&f.Minimum)` | 大于或等于另一个字段 |
| `LT(&f.Price)` | 小于另一个字段 |
| `LTE(&f.Price)` | 小于或等于另一个字段 |
| `Decimal(2)` | 恰好有 2 位小数的数字 |
| `DecimalBetween(2, 4)` | 有 2 到 4 位小数的数字 |
| `MultipleOf(12)` | 12 的倍数 |
| `Numeric`、`Integer`、`Boolean` | 数字、整数或布尔值，用于 `any` 或 `string` 类型的字段 |

大小类规则（`Min`、`Max`、`Between`、`Size` 以及各比较规则）按字段的 Go 类型来度量：`string` 按字符数，数字按数值，切片或 map 按元素个数，上传文件按千字节数。所以 `rule.Max(100)` 用在标题上表示允许 100 个字符，用在 `int` 上则表示最大允许 100。它们接受以文本形式发送的数字，比如表单中的 `"12"`。例如，下面这个表单接受 1 到 100 件商品的订单，以及一个可选的 0 到 5 的评分：

```go
type StoreOrder struct {
	Quantity int      `json:"quantity"`
	Rating   *float64 `json:"rating"`
}

func (f *StoreOrder) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Quantity, rule.Required, rule.Min(1), rule.Max(100)),
		rule.Field(&f.Rating, rule.Between(0, 5)),
	)
}
```

<a name="comparing-numeric-fields"></a>
`GT`、`GTE`、`LT` 和 `LTE` 始终接收指向另一个字段的指针，而不是字面量数字。固定的限制请使用 `Min`、`Max` 或 `Between`。当另一个字段缺失时，比较会失败，所以如果客户端必须发送那个字段，请给它添加 `rule.Required`：

```go
type PriceRange struct {
	Minimum int `json:"minimum"`
	Maximum int `json:"maximum"`
}

func (f *PriceRange) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Minimum, rule.Required, rule.Min(0)),
		rule.Field(&f.Maximum, rule.Required, rule.GTE(&f.Minimum)),
	)
}
```

<a name="decimal-places-and-multiples"></a>
#### 小数位数与倍数

`Decimal` 统计的是用户写下的小数位数。使用 `rule.Decimal(2)` 时，`"12.50"` 通过，而 `"12"`、`"12.5"` 和 `"12.500"` 都失败。`MultipleOf` 进行的是精确除法，没有浮点数的舍入误差，所以 `rule.MultipleOf(0.01)` 会让 `"19.99"` 通过。如果价格不能为负，请添加 `rule.Min(0)`：

```go
package products

import (
	"go.laravel.com/numeric"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type StoreProduct struct {
	Price    numeric.Decimal `json:"price"`
	Quantity int             `json:"quantity"`
}

func (f *StoreProduct) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Price, rule.Required, rule.Decimal(2), rule.Min(0)),
		rule.Field(&f.Quantity, rule.Required, rule.MultipleOf(12)),
	)
}
```

对于金额和其他需要精确表示的数量，请把字段声明为 `numeric.Decimal` 而不是 `float64`。`Validate` 会把表单文本和 JSON 数字读入 `numeric.Decimal` 而不做舍入，而 `float64` 字段收到的是一个近似值。

<a name="dates-and-times"></a>
### 日期与时间

| 规则 | 当值满足以下条件时通过 |
| --- | --- |
| `Date` | 一个真实存在的日历日期（例如 `2024-02-29`）|
| `DateTime` | 一个带秒和 UTC 偏移量的时间戳（例如 `2024-02-29T09:30:00Z`）|
| `DateFormat("02/01/2006")` | 符合其中某种布局的文本 |
| `Timezone` | 一个时区名称（例如 `America/Chicago`）|
| `After(&f.StartsOn)` | 晚于另一个字段的日期或时间，或晚于一个固定的 `date.Date` 或 `time.Time` |
| `AfterOrEqual(&f.StartsOn)` | 不早于另一个字段的日期或时间，或不早于一个固定的 `date.Date` 或 `time.Time` |
| `Before(&f.EndsOn)` | 早于另一个字段的日期或时间，或早于一个固定的 `date.Date` 或 `time.Time` |
| `BeforeOrEqual(&f.EndsOn)` | 不晚于另一个字段的日期或时间，或不晚于一个固定的 `date.Date` 或 `time.Time` |
| `DateEquals(&f.StartsOn)` | 与另一个字段的日期或时间相同，或与一个固定的 `date.Date` 或 `time.Time` 相同 |
| `AfterToday` | 今天之后的日期 |
| `TodayOrAfter` | 今天或之后的日期 |
| `BeforeToday` | 今天之前的日期 |
| `TodayOrBefore` | 今天或之前的日期 |

HTML 的 `<input type="date">` 提交的是 `2024-02-29` 这样的日期。把字段声明为 `go.laravel.com/date` 中的 [`date.Date`](/go/docs/time#calendar-dates)，Laravel 就会像 `Date` 规则那样检查该值是否是一个真实存在的日历日期。之后你的处理器会收到一个带类型的日期：

```go
package bookings

import (
	"go.laravel.com/date"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type StoreBooking struct {
	StartsOn date.Date `json:"starts_on"`
	EndsOn   date.Date `json:"ends_on"`
}

func (f *StoreBooking) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.StartsOn, rule.Required, rule.TodayOrAfter),
		rule.Field(&f.EndsOn, rule.Required, rule.AfterOrEqual(&f.StartsOn)),
	)
}
```

在这个示例中，客人可以预订从今天或之后开始、并在开始当天或之后结束的住宿。Laravel 把日期与 UTC 下的今天进行比较，今天的日期取自应用的时钟，所以对于身处世界另一端的用户来说，今天可能已经是明天了。测试可以用测试客户端的 [`TravelTo`](/go/docs/testing#time-travel) 来移动“今天”。

`Timezone` 接受 IANA 时区数据库中的名称，比如 `America/Chicago` 或 `UTC`。请把字段声明为 `string`，当你想以用户的时区显示时间时，把它传给 `time.LoadLocation`。例如，`date.TodayIn(r, loc)` 返回该时区的当前日期。想了解更多，请查阅日期与时间指南中关于[时区](/go/docs/time#timezones)的章节。

<a name="date-times"></a>
#### 日期时间

`DateTime` 要求一个带秒和 UTC 偏移量的 RFC 3339 时间戳（`2024-02-29T09:30:00Z` 或 `2024-02-29T09:30:00-05:00`）。`time.Time` 字段自身就会像 `DateTime` 规则那样检查这种格式，你的处理器收到的是该值所描述的时间点。当 `After` 这样的规则比较两个时间戳时，它比较的是它们所描述的时间点，而不是字面上的钟表时间。例如，`2024-02-29T09:30:00-05:00` 晚于 `2024-02-29T10:00:00Z`，因为纽约的 9:30 是 UTC 的 14:30：

```go
type StoreAppointment struct {
	StartsAt time.Time `json:"starts_at"`
	EndsAt   time.Time `json:"ends_at"`
}

func (f *StoreAppointment) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.StartsAt, rule.Required),
		rule.Field(&f.EndsAt, rule.Required, rule.After(&f.StartsAt)),
	)
}
```

> [!NOTE]
> HTML 的 `<input type="datetime-local">` 提交的是不带偏移量的时间（比如 `2024-02-29T09:30`），所以 `time.Time` 字段无法读取它。请把字段声明为 `string` 并加上 `rule.DateFormat("2006-01-02T15:04")`，然后在处理器中用 `time.ParseInLocation` 和你选择的时区来解析它。

<a name="date-formats"></a>
#### 日期格式

`Date` 和 `DateTime` 规则只接受浏览器的日期输入框和大多数 API 所发送的标准格式（`2024-02-29`）。有时日期会以其他格式到达，比如用户在普通文本输入框中以 `29/02/2024` 的形式输入的生日。对于这些字段，请改用 `DateFormat`，并传入你期望的布局，布局按 [`time.Parse`](https://pkg.go.dev/time#pkg-constants) 的写法书写（例如 `02/01/2006`）。文本必须是一个完全符合该布局的真实日期，所以 `02/01/2006` 会同时拒绝 `29/02/2023` 和 `1/02/2024`。

由于文本不是标准格式，请把字段声明为 `string`，并在验证之后把它解析为日期：

```go
package profile

import (
	"time"

	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type UpdateProfile struct {
	Birthday string `json:"birthday"`
}

func (f *UpdateProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Birthday, rule.Required, rule.DateFormat("02/01/2006")),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateProfile]()
	if err != nil {
		return web.Fail(err)
	}

	birthday, err := time.Parse("02/01/2006", form.Birthday)
	if err != nil {
		return web.Fail(err)
	}

	// 保存生日...

	return web.Back()
}
```

包括 `After` 和 `TodayOrAfter` 在内的日期比较规则只理解标准格式。所以要比较一个以其他格式到达的日期，请在处理器中解析它并在那里进行比较。

<a name="formats"></a>
### 格式

| 规则 | 当值满足以下条件时通过 |
| --- | --- |
| `Email` | 一个邮箱地址 |
| `URL` | 一个 `http` 或 `https` URL |
| `URLSchemes("https", "wss")` | 一个使用其中某种协议的 URL |
| `UUID` | 一个带连字符形式的 UUID |
| `UUIDVersion(7)` | 一个版本 7 的 UUID |
| `ULID` | 一个 ULID |
| `IP` | 一个 IPv4 或 IPv6 地址 |
| `IPv4` | 一个 IPv4 地址 |
| `IPv6` | 一个 IPv6 地址 |
| `MACAddress` | 一个 MAC 地址 |
| `HexColor` | 一个 `#1e90ff` 这样的颜色值 |
| `JSON` | JSON 文本 |
| `Base64` | 带填充的 Base64 文本 |
| `Regex("^[A-Z]{3}$")` | 匹配该模式的文本 |
| `NotRegex("(?i)admin")` | 不匹配该模式的文本 |

例如，下面这个表单检查联系人的邮箱地址、一个可选的网站，以及一个必须使用 HTTPS 的回调 URL：

```go
type UpdateContact struct {
	Email    string `json:"email"`
	Website  string `json:"website"`
	Callback string `json:"callback"`
}

func (f *UpdateContact) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Website, rule.URL),
		rule.Field(&f.Callback, rule.URLSchemes("https")),
	)
}
```

对于 IP 地址，你可以把字段声明为 `netip.Addr`，而不使用 `IP` 规则。Laravel 会像该规则那样检查值的格式，并在格式错误时显示该规则的错误消息。之后你的处理器会收到解析好的地址。

<a name="regular-expressions"></a>
#### 正则表达式

模式使用 Go 的 [`regexp` 语法](https://pkg.go.dev/regexp/syntax)，不带 `/` 分隔符。模式可以匹配文本中的任意位置，所以要匹配整个值，请用 `^` 和 `$` 锚定它：

```go
rule.Field(&f.SKU, rule.Required, rule.Regex(`^[A-Z]{3}-[0-9]{4}$`))
```

Go 的 `regexp` 语法不支持环视（look-around）和反向引用。

<a name="presence-and-acceptance"></a>
### 存在性与接受

| 规则 | 当字段满足以下条件时通过 |
| --- | --- |
| `Required` | 存在且不为空。`0` 和 `false` 可以通过 |
| `Filled` | 如果存在，则不为空 |
| `Present` | 存在，即使为空 |
| `Missing` | 不存在。即使是 `null` 也会失败 |
| `Prohibited` | 不存在或为空 |
| `Accepted` | `"yes"`、`"on"`、`"1"`、`1`、`true` 或 `"true"` |
| `Declined` | `"no"`、`"off"`、`"0"`、`0`、`false` 或 `"false"` |

空值指的是 `null`、空白文本或空列表。与其他规则不同，这些规则会检查缺失或为空的字段。当其中某条规则失败时，Laravel 会跳过该字段后面的规则。唯一不这样做的规则是 `Prohibited`：如果一个用户本不该发送的字段同时格式也有误，用户会看到两条错误。想进一步了解只在某个条件成立时才适用的规则，请查阅[条件规则](#conditional-rules)。

对于用户必须勾选的复选框（比如接受你的服务条款），请使用 `Accepted`。浏览器根本不会提交未勾选的复选框，所以可选的复选框不需要规则：复选框未勾选时，它的 `bool` 字段为 `false`：

```go
package auth

import (
	"go.laravel.com/hash"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type Register struct {
	Email      string `json:"email"`
	Password   string `json:"password"`
	Terms      bool   `json:"terms"`
	Newsletter bool   `json:"newsletter"`
}

func (f *Register) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
		rule.Field(&f.Terms, rule.Accepted),
	)
}
```

<a name="database-records"></a>
### 数据库记录

`model.Unique` 检查[模型](/go/docs/models)对应的表中没有任何行已经拥有所提交的值（例如已被占用的 slug 或邮箱地址）。`model.Exists` 检查模型对应的表中有某一行拥有所提交的值（比如用户所选分类的 ID）：

```go
type StorePost struct {
	Slug       string  `json:"slug"`
	CategoryID int64   `json:"category_id"`
	TagIDs     []int64 `json:"tag_ids"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Slug, rule.Required, rule.Max(255), model.Unique[models.Post]()),
		rule.Field(&f.CategoryID, rule.Required, model.Exists[models.Category]()),
		rule.Field(&f.TagIDs, rule.Max(20), rule.Each(model.Exists[models.Tag]())),
	)
}
```

当你省略列名时，`model.Unique` 检查的是与被验证字段同名的列（`Slug` 对应 `slug`），`model.Exists` 检查的是模型的 `ID` 列（`id`）。如果表单字段和列的名称不同，请显式传入列名：

```go
rule.Field(&f.NewEmail, rule.Required, rule.Email, model.Unique[models.User]("email")),
rule.Field(&f.CategorySlug, rule.Required, model.Exists[models.Category]("slug")),
```

这两条规则都会对照模型的结构体字段检查列名，所以拼错的列名会立刻引发 panic。

对于没有模型的表，请把表名和列名传给 `rule.Unique` 或 `rule.Exists`：

```go
rule.Field(&f.Slug, rule.Required, rule.Max(255), rule.Unique("posts", "slug")),
rule.Field(&f.CategoryID, rule.Required, rule.Exists("categories", "id")),
```

这两组规则查询的都是请求的[数据库](/go/docs/database)，如果请求有事务，则在该事务内查询。当它们失败时，用户会看到 "The slug has already been taken." 和 "The selected category id is invalid." 这样的消息。

每条规则检查一个值。要检查列表中的每个 ID，请像这个示例中的 `TagIDs` 那样，把 `model.Exists` 放进 `rule.Each`。这会为每一项执行一次查询，所以请用 `rule.Max` 限制列表可以包含的项数。

比较遵循列的排序规则（collation）。使用不区分大小写排序规则的 MySQL 列，在行中存有 `taylor@example.com` 时能匹配到 `Taylor@example.com`，而 PostgreSQL 和 SQLite 对文本进行精确比较。对于想在验证和存储之前统一大小写的字段（比如邮箱地址），请按[转换输入字段](#transforming-input-fields)所述添加 `transform:"lowercase"`。如果你想保留用户原始的大小写（例如用户名或显示名称），同时又要在所有数据库上拒绝仅大小写不同的重复值，请在 `model.Unique` 或 `rule.Unique` 上调用 `IgnoreCase()`：

```go
rule.Field(&f.Username, rule.Required, model.Unique[models.User]().IgnoreCase())
```

<a name="ignoring-a-row"></a>
#### 忽略某一行

当用户更新个人资料时，他们当前的邮箱地址已经在 `users` 表中，所以普通的 `Unique` 规则会报告它已被占用。使用 `Ignore` 可以让检查跳过指定的模型或 ID。在这个示例中，路由受 [`auth.Authenticate` 中间件](/go/docs/authentication#protecting-routes)保护，所以 `Rules` 从请求中读取已登录用户，并忽略他们所在的行：

```go
package profile

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateEmail struct {
	Email string `json:"email"`
}

func (f *UpdateEmail) Rules(r *web.Request) (validation.Rules, error) {
	user := r.User[models.User]()

	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required,
			rule.Email,
			model.Unique[models.User]().Ignore(user),
		),
	), nil
}
```

`model.Unique` 的 `Ignore` 既接受模型（值或指针），也接受它的原始 ID，并跳过与模型 ID 列匹配的行。在 `rule.Unique` 上，`Ignore` 接收 ID，并跳过 `id` 列与之匹配的行。编辑其他记录的页面也有同样的问题：在 `PUT /teams/{team}` 上，团队自己所在的行已经保存着它当前的名称，所以要改为传入该团队，就像 [`RenameTeam` 表单](#adding-rules-in-the-handler)所做的那样。

<a name="filtering-rows"></a>
#### 筛选行

有时只有部分行应当被计入，比如尚未归档的分类。`Where` 把 `Unique` 或 `Exists` 规则限定在某一列保存着指定值的行上；当该值为 `nil` 时，则限定在该列为 null 的行上。例如，下面这条规则只接受未归档的分类：

```go
rule.Field(&f.CategoryID,
	rule.Required,
	model.Exists[models.Category]().Where("archived_at", nil),
)
```

对于 `Where` 无法表达的条件，`WhereGroup` 接收一个函数，由它把这些条件添加到[模型查询](/go/docs/models#filtering-models)上（在 `rule.Unique` 和 `rule.Exists` 上则是 `*db.Query`）。Laravel 会把这些条件放在括号里，所以 `OrWhere` 会留在括号之内。例如，在一个接收请求的 `Rules` 方法中，下面这条规则接受公开的分类或用户自己拥有的分类：

```go
user := r.User[models.User]()

categories := model.Exists[models.Category]().WhereGroup(
	func(q *model.Builder[models.Category]) *model.Builder[models.Category] {
		return q.WhereEq("visibility", "public").OrWhereEq("owner_id", user.ID)
	},
)
```

当条件需要用到路由参数时，请根据请求构建规则。在下面的示例中，邀请的邮箱必须在路由所指定的团队内唯一，而不是在所有团队中唯一：

```go
package invitations

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StoreInvitation struct {
	Email string `json:"email"`
}

func (f *StoreInvitation) Rules(r *web.Request) (validation.Rules, error) {
	team, err := r.PathInt("team")
	if err != nil {
		return validation.Rules{}, err
	}

	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required,
			rule.Email,
			model.Unique[models.Member]().Where("team_id", team),
		),
	), nil
}

// POST /teams/{team}/invitations
func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreInvitation]()
	if err != nil {
		return web.Fail(err)
	}

	// 把邀请发送到 form.Email...

	return web.Back()
}
```

<a name="passwords"></a>
### 密码

在接受新密码的表单（比如注册或密码重置）上使用 `rule.Password`：

```go
package auth

import (
	"go.laravel.com/hash"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type Register struct {
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *Register) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Password, hash.Password, rule.Confirmed),
	)
}
```

默认情况下，`rule.Password` 要求至少 8 个字符。要在一处统一配置应用的密码要求，请在 `bootstrap/app.go` 中设置 `laravel.Options` 的 `Password`：

```go
return laravel.Options{
	// ...
	Password: rule.Password.Min(8).Letters().MixedCase().Numbers(),
}
```

| 方法 | 要求 |
| --- | --- |
| `Min(8)` | 至少 8 个字符 |
| `Max(64)` | 至多 64 个字符 |
| `Letters()` | 至少一个字母 |
| `MixedCase()` | 至少一个大写字母和一个小写字母 |
| `Numbers()` | 至少一个数字 |
| `Symbols()` | 至少一个符号、标点字符或空格 |

如果某个特定表单需要与应用默认值不同的要求（例如管理员密码要求 12 个字符和一个符号），请在该字段上直接对 `rule.Password` 链式调用这些方法：

```go
rule.Field(&f.Password, rule.Required, rule.Password.Min(12).Symbols(), hash.Password, rule.Confirmed)
```

不满足多项要求的密码会为每一项各报告一条消息。调用 `Message` 可以用单条消息替换它们。

<a name="current-password"></a>
### 当前密码

`auth.CurrentPassword` 检查该字段是否与已登录用户的密码一致。请在修改用户密码或邮箱地址的表单上使用它：

```go
package profile

import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type UpdatePassword struct {
	CurrentPassword string `json:"current_password"`
	Password        string `json:"password"`
}

func (f *UpdatePassword) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.CurrentPassword, rule.Required, auth.CurrentPassword),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}
```

对于错误的密码以及访客，这条规则都会以 "The password is incorrect." 失败。它从 Session 或[请求守卫（guard）](/go/docs/authentication#stateless-authentication)中读取用户。

请像这个表单那样，给每个新密码加上 [`hash.Password`](/go/docs/hashing#password-length) 规则。它确保密码不超过 bcrypt 所能哈希的 72 字节。

<a name="files"></a>
### 文件

要验证[上传的文件](/go/docs/requests#files)，请把它声明为一个 `*web.Upload` 字段，并给该字段指定文件规则。之后你的处理器会在验证过的结构体中收到该文件，因此可以存储它。例如，假设你的 `User` 模型有一个 `avatar_path` 列：

```go
package profile

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/storage"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateProfile struct {
	Name   string      `json:"name"`
	Avatar *web.Upload `json:"avatar"`
	Resume *web.Upload `json:"resume"`
}

func (f *UpdateProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Avatar, rule.Required, rule.Image, rule.Max(2048)),
		rule.Field(&f.Resume, rule.Mimes("pdf"), rule.Max(10240)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateProfile]()
	if err != nil {
		return web.Fail(err)
	}

	path, err := form.Avatar.Store(r, storage.Use("public"), "avatars")
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{"avatar_path": path}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

当请求没有发送文件时，`*web.Upload` 字段为 `nil`，所以可选的 `Resume` 字段不需要额外的规则。对于 `<input type="file" name="photos[]" multiple>`，请把字段声明为 `[]*web.Upload`。`rule.Each` 之外的规则统计文件数量，`rule.Each` 之内的规则检查每个文件：`rule.Field(&f.Photos, rule.Max(5), rule.Each(rule.Image, rule.Max(5120)))`。

| 规则 | 当字段满足以下条件时通过 |
| --- | --- |
| `File` | 一个上传的文件 |
| `Image` | 一张 JPEG、PNG、GIF、BMP 或 WebP 图片 |
| `Mimes("pdf", "video/*")` | 属于这些类型之一的文件，类型可以用扩展名（`pdf`）或 MIME 类型（`video/*` 表示任意视频）指定 |
| `Extensions("csv")` | 文件名带有这些扩展名之一的文件 |
| `Min(10)` | 至少 10 千字节的文件 |
| `Max(2048)` | 至多 2,048 千字节的文件 |

`Image` 和 `Mimes` 检查的是文件的内容，而不是用户给它起的名称或浏览器声称的类型，所以改了名的可执行文件无法通过 `Image`。SVG 无法通过 `Image`，因为 SVG 可以携带脚本。

`Extensions` 只查看文件名的结尾（`.csv`），所以它无法判断一个名为 `contacts.csv` 的文件是否真的是 CSV。当格式很重要时，请把 `Extensions` 与 `Mimes` 搭配使用。

默认情况下，一个请求最大可以是 16 MiB，最多可以上传 20 个文件，更大的表单会在验证读取它之前就被 Laravel 拒绝。要在某条路由上接受更大的文件，请查阅路由指南中关于[请求限制](/go/docs/routing#request-limits)的章节。

<a name="conditional-rules"></a>
## 条件规则

有些字段只在另一个字段取特定值时才有意义。当顾客选择配送时，收货地址是必填的，而此时自提说明就毫无意义。由于 `Validate` 在调用 `Rules` 之前就把请求绑定到了你的结构体中，你可以把任意 Go 条件传给 `rule.When`：

```go
type StoreShipment struct {
	Delivery    string `json:"delivery"`
	Address     string `json:"address"`
	PickupNotes string `json:"pickup_notes"`
}

func (f *StoreShipment) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Delivery, rule.Required, rule.In("ship", "pickup")),
		rule.Field(&f.Address, rule.When(f.Delivery == "ship", rule.Required)),
		rule.Field(&f.PickupNotes, rule.When(f.Delivery == "ship", rule.Prohibited)),
	)
}
```

`rule.When` 只在条件为 `true` 时应用它的规则，条件为 `false` 时则跳过。你可以给 `rule.When` 传入多条规则，包括 `rule.Bail` 或 `rule.Each`，条件也可以写成任意 Go 表达式。

由于 `r.Bind` 会把表单复选框（`"on"`、`"yes"`、`"1"`）和 JSON 布尔值解码到 `bool` 字段中，你可以用 `rule.When(f.Gift, rule.Required)` 直接检查复选框字段。要检查某个字段是否被发送，请把它声明为 [`validation.Sometimes`](#fields-a-request-may-leave-out) 并检查 `f.Email.Present`。要检查一个可选的嵌套结构体指针内部的字段，请先防范 `nil`：

```go
rule.Field(&f.Phone,
	rule.When(f.Billing != nil && f.Billing.Country == "US", rule.Required),
)
```

<a name="nested-objects"></a>
## 嵌套对象

有时请求会把相关字段嵌套在一个对象里，比如结账时的收货地址和账单地址。JSON 客户端把每个地址作为一个对象发送（`{"shipping": {"city": "Chicago"}}`），HTML 表单则用方括号命名地址的字段（`<input name="shipping[city]">`）。Laravel 会把两者读入同一个结构体。

要验证嵌套对象，请把它声明为独立的结构体，并给该结构体添加它自己的 `Rules` 方法。对于被验证的表单内的每个 `Address`，Laravel 都会用这些规则进行检查，同时也会执行表单自身的 `Rules` 方法：

```go
type Checkout struct {
	Email    string   `json:"email"`
	Shipping Address  `json:"shipping"`
	Billing  *Address `json:"billing"`
}

func (c *Checkout) Rules() validation.Rules {
	return validation.For(c,
		rule.Field(&c.Email, rule.Required, rule.Email),
	)
}

type Address struct {
	Street  string `json:"street"`
	City    string `json:"city"`
	Country string `json:"country"`
	State   string `json:"state"`
}

func (a *Address) Rules() validation.Rules {
	return validation.For(a,
		rule.Field(&a.Street, rule.Required, rule.Max(255)),
		rule.Field(&a.City, rule.Required),
		rule.Field(&a.Country, rule.Required, rule.Size(2)),
		rule.Field(&a.State, rule.When(a.Country == "US", rule.Required)),
	)
}
```

如果收货地址缺少城市，Laravel 会在 `shipping.city` 之下报告该错误，这样你的表单就可以把它显示在正确的输入框旁边。Laravel 会在每个绑定好的地址上运行 `Address` 的 `Rules` 方法，所以 `a.Country == "US"` 检查的是该地址自己的国家。`Billing` 是一个指针，所以顾客可以省略账单地址，按收货地址开具账单。当请求确实包含账单地址时，Laravel 会用同样的 `Address` 规则检查它。

<a name="validating-lists"></a>
## 验证列表

许多表单会发送列表，比如订单中的各项商品或文章的标签。如果切片的元素是带有自己 `Rules` 方法的结构体（比如 `[]OrderItem`），每一项都会用这些规则进行验证。对于由文本、数字或其他单个值组成的列表，请把针对每一项的规则放进 `rule.Each`：

```go
type StoreOrder struct {
	Items []OrderItem `json:"items"`
	Tags  []string    `json:"tags"`
}

func (f *StoreOrder) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Items, rule.Required, rule.Max(50)),
		rule.Field(&f.Tags,
			rule.Max(10),
			rule.Each(rule.Required, rule.Max(50), rule.Distinct),
		),
	)
}

type OrderItem struct {
	ProductID int64   `json:"product_id"`
	Quantity  int     `json:"quantity"`
	Price     float64 `json:"price"`
	Cost      float64 `json:"cost"`
}

func (i *OrderItem) Rules() validation.Rules {
	return validation.For(i,
		rule.Field(&i.ProductID, rule.Required, model.Exists[models.Product]()),
		rule.Field(&i.Quantity, rule.Required, rule.Between(1, 99)),
		rule.Field(&i.Price, rule.GT(&i.Cost)),
	)
}
```

`rule.Each` 之外的规则作用于列表本身，所以 `rule.Max(10)` 限制的是它可以包含多少个标签，而 `rule.Required` 会拒绝空列表。Laravel 用“点”表示法报告某一项的错误，其中带有该项在列表中的位置（`items.2.quantity` 表示第三项的数量，`tags.3` 表示第四个标签）。表单用方括号提交列表（`tags[]=go` 或 `items[0][quantity]=2`），JSON 客户端则发送数组。

`OrderItem` 规则中的 `GT(&i.Cost)` 把每一项的价格与该项自己的成本进行比较。

| 规则 | 当列表满足以下条件时通过 |
| --- | --- |
| `Min(1)` | 至少有 1 项 |
| `Max(10)` | 至多有 10 项 |
| `Distinct` | 没有重复项（在 `rule.Each` 内使用时）|
| `Contains("editor")` | 包含列出的每一个值 |
| `DoesntContain("admin")` | 不包含列出的任何值 |
| `List` | 键依次为 `0`、`1`、`2`，以此类推 |
| `AllowedKeys("theme", "locale")` | 是一个 map，且它的键全都在这些键之中 |
| `RequiredKeys("theme")` | 是一个 map，且拥有这些键中的每一个 |

例如，用户的偏好设置可能以一个设置项 map 的形式到达。你不想存储应用不认识的键，而且每个用户都需要一个主题。`AllowedKeys` 拒绝你没有预期的键，`RequiredKeys` 则要求某些键必须存在：

```go
type UpdatePreferences struct {
	Preferences map[string]string `json:"preferences"`
}

func (f *UpdatePreferences) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Preferences,
			rule.Required,
			rule.AllowedKeys("theme", "locale"),
			rule.RequiredKeys("theme"),
		),
	)
}
```

`{"preferences": {"theme": "dark"}}` 可以通过。带有 `admin` 键会无法通过 `AllowedKeys`，只发送 `locale` 则无法通过 `RequiredKeys`。要验证 map 中的每个值，请像对切片那样，在 map 字段上使用 `rule.Each`。

<a name="contains-and-distinct"></a>
### 包含与去重

`Contains`、`DoesntContain` 和 `Distinct` 对各项进行精确比较。文本区分大小写，`1` 和 `"1"` 是不同的，所以 `rule.Contains("1")` 不会让 JSON 数字 `1` 通过。`Distinct` 会报告每一个与其他项重复的项，所以 `["member", "owner", "member"]` 会在 `roles.0` 和 `roles.2` 之下各得到一条错误：

```go
type UpdateRoles struct {
	Roles []string `json:"roles"`
}

func (f *UpdateRoles) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Roles,
			rule.Required,
			rule.Contains("member"),
			rule.DoesntContain("owner"),
			rule.Each(rule.Distinct),
		),
	)
}
```

<a name="custom-messages-and-labels"></a>
## 自定义消息与标签

每条内置规则都有一条填入了字段名的英文消息，比如 "The email field is required."。要在消息中显示不同的名称（用 "email address" 代替 "email"），请在 `rule.Field` 上链式调用 `Label`。要替换某条规则的消息，请在该规则本身上链式调用 `Message`：

```go
type StoreUser struct {
	Email string `json:"email"`
}

func (f *StoreUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required.Message("Please enter your :attribute."),
			rule.Email,
		).Label("email address"),
	)
}
```

现在，缺少邮箱时的消息是 "Please enter your email address."，邮箱无效时的消息是 "The email address field must be a valid email address."。标签只改变消息，不改变字段在 `errors` 中的键。

当规则的消息提到另一个字段时，它也会使用那个字段的标签。例如，如果 `StartsOn` 带有 `Label("arrival date")`，`EndsOn` 带有 `Label("departure date")`，那么 `EndsOn` 上的 `After(&f.StartsOn)` 规则会以 "The departure date field must be a date after arrival date." 失败。

对于用 `rule.Each` 验证的列表，请在 `rule.Each` 上链式调用 `Label`，在每一项的规则上链式调用 `Message`：

```go
type StoreArticle struct {
	Tags []string `json:"tags"`
}

func (f *StoreArticle) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Tags,
			rule.Max(10).Message("Choose at most :max tags."),
			rule.Each(
				rule.Required.Message("Tag #:position can't be blank."),
				rule.Distinct.Message("Tag #:position is listed twice."),
			).Label("tag"),
		),
	)
}
```

消息中可以使用以下占位符：

| 占位符 | 值 |
| --- | --- |
| `:attribute` | 字段的标签 |
| `:Attribute`、`:ATTRIBUTE` | 首字母大写的标签，或全部大写的标签 |
| `:min`、`:max`、`:size`、`:value`、`:digits`、`:decimal` | 规则的限制值 |
| `:other`、`:date` | 规则所比较的那个字段的标签 |
| `:values` | 规则所比较的那些值 |
| `:format` | `DateFormat` 的布局 |
| `:unexpected` | 被 `AllowedKeys` 拒绝的键 |
| `:index`、`:position` | 列表项的索引（从 0 开始）或位置（从 1 开始）|

即使没有规则，字段的类型也会检查它的值。例如，`int` 字段会拒绝 `"two"`，`date.Date` 字段会拒绝不是有效日期的文本。要替换这项检查的消息，请在 `rule.Field` 上链式调用 `Invalid`（对于列表项，则在 `rule.Each` 上调用）：

```go
type StoreTickets struct {
	Quantity int `json:"quantity"`
}

func (f *StoreTickets) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Quantity).Invalid("Enter a whole number of tickets."),
	)
}
```

`Invalid` 只替换值不符合字段类型时的消息。你给字段指定的规则（比如 `Required` 或 `Max`）失败时，仍然使用它们自己的消息。

<a name="custom-rules"></a>
## 自定义规则

当内置规则无法覆盖某项检查时，你可以编写自己的规则。规则是任何带有 `Validate(ctx context.Context, field validation.Field) error` 方法的类型。返回 `nil` 表示接受该值，返回带有消息的 `field.Fail` 表示拒绝它。然后像使用内置规则那样，把这条规则添加到表单的规则中。你不需要在任何地方注册它：

```go
package rules

import (
	"context"
	"strings"

	"go.laravel.com/validation"
)

type Slug struct{}

func (Slug) Validate(ctx context.Context, field validation.Field) error {
	slug := field.String()
	if slug == "" || strings.Trim(slug, "abcdefghijklmnopqrstuvwxyz0123456789-") != "" {
		return field.Fail("The :attribute field must be a slug.")
	}

	return nil
}
```

```go
rule.Field(&f.Slug, rule.Required, rule.Max(100), rules.Slug{})
```

对于只有一个表单需要的检查，你可以改为内联编写。`rule.Func` 会把一个函数转换为规则：

```go
rule.Field(&f.Username, rule.Func(func(ctx context.Context, field validation.Field) error {
	if field.String() == "admin" {
		return field.Fail("The :attribute is reserved.")
	}

	return nil
}))
```

`validation.Field` 为规则提供了检查所需的内容：

- `Value` 是结构体上已绑定的 Go 值；对于上传文件是一个 `validation.File`；当字段缺失或为 `null` 时则是 `nil`。在编写能处理多种字段类型的规则时，你也可以用 `String`、`Number` 或 `File` 来读取它。
- `Path` 是字段的路径（例如 `items.7.slug`）。
- `Other("country")` 返回同一个结构体中的另一个字段。在[嵌套结构体的规则](#nested-objects)中，`Other("country")` 读取的是同一个地址的国家。使用“点”表示法可以深入嵌套对象，例如 `Other("shipping.country")`。
- `Input()` 返回整个请求的输入，用于读取当前结构体之外的字段（比如在订单项的规则内部读取顶层的 `currency`）。

`Fail` 的消息可以用 `:attribute` 表示字段的标签，用 `:index` 和 `:position` 表示列表中的某一项。要在某个特定字段上替换自定义规则的消息，请用 `rule.Message(rules.Slug{}, "Choose a valid :attribute.")` 包装该规则。要添加你自己的占位符，请返回一个 `*validation.Failure`，由它的 `Replace` 来填充这些占位符：

```go
return &validation.Failure{
	Rule:    "slug",
	Message: "The :attribute may only hold :allowed.",
	Replace: map[string]string{"allowed": "lowercase letters, numbers, and dashes"},
}
```

和内置规则一样，自定义规则会跳过缺失、空白或为 `null` 的字段。要让它也检查这些值，请给规则添加一个返回 `true` 的 `Implicit() bool` 方法。

<a name="querying-the-database"></a>
### 查询数据库

规则会收到请求的上下文，所以它可以查询数据库或调用其他服务。例如，下面这条规则会让存在且尚未过期的优惠码通过：

```go
package rules

import (
	"context"

	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/validation"
)

type ValidCoupon struct{}

func (ValidCoupon) Validate(ctx context.Context, field validation.Field) error {
	exists, err := db.Table("coupons").
		WhereEq("code", field.String()).
		WhereGt("expires_at", date.Now(ctx)).
		Exists(ctx)
	if err != nil {
		return err
	}

	if !exists {
		return field.Fail("The :attribute isn't a valid coupon.")
	}

	return nil
}
```

`db.Table` 查询的是请求的数据库，如果请求有事务，则在该事务内查询。请把开销小的规则放在前面并添加 `rule.Bail`，这样已经无效的输入就不会走到查询这一步。除 `field.Fail` 返回的错误之外的任何错误（例如查询失败），请原样返回。它会停止验证并到达你的错误处理程序，而不是表现为某个字段的错误。

<a name="validating-data-without-a-request"></a>
## 在没有请求的情况下验证数据

要验证并非来自 HTTP 请求的数据，比如由控制台命令导入的 CSV 文件中的每一行，请填充你的结构体，并把指向它的指针传给 `validation.Validate`。它会直接读取结构体的字段并运行其 `Rules` 方法，就像 `r.Validate` 对表单所做的那样。`Unique` 和 `Exists` 查询的是 `ctx` 所携带的数据库：

```go
package imports

import (
	"context"

	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"

	"app/models"
)

type ImportedUser struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

func (f *ImportedUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email, model.Unique[models.User]()),
	)
}

func checkRow(ctx context.Context, row []string) (ImportedUser, validation.Errors, error) {
	user := ImportedUser{
		Name:  row[0],
		Email: row[1],
	}

	failed, err := validation.Validate(ctx, &user)

	return user, failed, err
}
```

如果某个结构体没有定义 `Rules` 方法，或者你想改用一次性的规则来检查它，请把 `rule.Field` 参数直接传给 `validation.Validate`：

```go
failed, err := validation.Validate(ctx, &user,
	rule.Field(&user.Name, rule.Required, rule.Max(255)),
	rule.Field(&user.Email, rule.Required, rule.Email, model.Unique[models.User]()),
)
```

`Validate` 按结构体声明字段的顺序返回失败的字段，当该行通过时返回空列表。非 nil 的 `err` 表示某条规则没能完成（比如数据库查询失败），而不是数据无效。在没有请求数据的情况下，空字符串、`nil` 指针或切片、零值 `time.Time` 这样的零值，对 `rule.Required` 来说都算作缺失。

要在命令或后台任务（job）中查看失败情况，可以遍历 `failed.All`，按顺序访问每个字段及其消息，或者调用 `failed.Messages` 读取单个字段的消息：

```go
if err != nil {
	return err
}

for field, messages := range failed.All() {
	for _, message := range messages {
		fmt.Printf("%s: %s\n", field, message)
	}
}

emailErrors := failed.Messages("email")
```

如果你在 HTTP 处理器内部调用 `validation.Validate`，请把 `r` 作为上下文传入，并用 `web.InvalidErrors` 返回所有失败项。Laravel 会带着错误信息把浏览器重定向回表单，或者给 API 客户端返回一个列出这些错误的 `422` JSON 响应：

```go
func Import(r *web.Request) *web.Response {
	user := ImportedUser{
		Name:  "Taylor",
		Email: "not-an-email",
	}

	failed, err := validation.Validate(r, &user)
	if err != nil {
		return web.Fail(err)
	}

	if len(failed) > 0 {
		return web.InvalidErrors(failed)
	}

	// 保存用户...

	return web.RedirectRoute("users.index")
}
```

<a name="testing"></a>
## 测试

测试客户端的响应带有针对验证错误的断言。它们从 JSON 响应中读取错误，或者在重定向之后从 Session 中读取错误：

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestAPostNeedsATitle(t *testing.T) {
	client := tests.New(t)

	client.PostJSON("/posts", map[string]any{"title": "", "body": "Hello, world."}).
		AssertStatus(422).
		AssertInvalid("title").
		AssertInvalidMessage("title", "is required").
		AssertValid("body")
}
```

`AssertInvalidMessage` 检查该字段的某条消息是否包含指定文本。不带字段的 `AssertValid()` 检查是否完全没有错误。对于包含[多个表单](#pages-with-several-forms)的页面，请用 `AssertInvalidIn("login", "email")`、`AssertInvalidMessageIn` 和 `AssertValidIn` 检查命名错误包中的错误。

验证失败的浏览器表单会回到它来自的页面。所以要测试表单，请用 `From` 指定请求来自该页面，然后检查重定向、错误，以及 Laravel 闪存到 Session 的输入：

```go
import "net/url"

client.From("/posts/create").
	Post("/posts", url.Values{"title": {""}, "body": {"Hello, world."}}).
	AssertRedirectBackWithErrors("title").
	AssertSessionHasInput("body", "Hello, world.")
```

想了解更多，请查阅测试指南中关于[重定向返回](/go/docs/testing#redirecting-back)的章节。
