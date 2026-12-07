# 授权

- [简介](#introduction)
- [编写策略](#writing-policies)
    - [策略响应](#denying-with-a-message)
    - [不涉及记录的能力](#abilities-without-a-record)
    - [访客](#guests)
    - [允许管理员执行一切操作](#allowing-administrators-everything)
    - [查询数据库的能力](#abilities-that-query-the-database)
- [检查能力](#checking-abilities)
    - [传递更多参数](#passing-more-arguments)
    - [为表单授权](#authorizing-a-form)
    - [检查用户以外的类型](#checking-types-other-than-users)
- [与前端共享能力](#sharing-abilities-with-the-frontend)
    - [在视图中](#sharing-abilities-in-views)
    - [使用 Inertia](#sharing-abilities-with-inertia)
- [测试](#testing)

<a name="introduction"></a>
## 简介

[认证](/go/docs/authentication)用于识别当前用户是谁，而授权则决定他们被允许执行哪些操作。例如，在一个博客应用中，任何用户都可以阅读已发布的文章，但只有作者才能编辑或删除它。

Laravel 把授权规则组织成策略（policy）。策略是一组函数，每个函数对应一项能力（例如更新或删除文章），每个函数都返回一个 `auth.Ability`，由它针对给定的用户做出决定。由于检查能力时调用的是策略函数本身，拼错的名称或类型不对的记录在应用编译时就会被发现：

```go
if err := auth.Authorize(r, policies.UpdatePost(&post)); err != nil {
	return web.Fail(err)
}
```

<a name="writing-policies"></a>
## 编写策略

把你的策略放在 `policies` 包中，并为每个模型单独建一个文件。每个函数接收做决定所需的记录，并返回一个 `auth.Ability`。能力是一个函数，它接收上下文和已登录的用户，返回 `nil` 表示允许该操作，返回一个拒绝则表示不允许。

例如，假设每个 `Post` 模型都保存了其作者的 `UserID`。下面这个位于 `policies/post.go` 的策略只允许作者更新或删除文章：

```go
package policies

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
)

func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}
```

`auth.Allow` 在参数为 true 时返回 `nil`，否则返回一个拒绝。无需注册任何东西：在需要检查能力的地方导入 `policies` 包即可。

请用函数所允许的操作及其所针对的模型来为每个函数命名。常用的名称有 `ViewAnyPost`、`ViewPost`、`CreatePost`、`UpdatePost`、`DeletePost`、`RestorePost` 和 `ForceDeletePost`，不过你可以添加应用所需的任何能力。

由于策略只是一组普通函数，做相同检查的能力可以共用同一文件中一个未导出的辅助函数：

```go
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(ownsPost(user, post))
	}
}

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(ownsPost(user, post))
	}
}

func ownsPost(user *models.User, post *models.Post) bool {
	return user.ID == post.UserID
}
```

<a name="denying-with-a-message"></a>
### 策略响应

当 `auth.Allow` 拒绝某个操作时，用户会收到 `403` 状态码和默认消息“This action is unauthorized.”。如果想返回自定义的拒绝消息，请返回带有该消息的 `auth.Deny`，或者返回 `nil` 以允许该操作：

```go
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		if user.ID != post.UserID {
			return auth.Deny("You do not own this post.")
		}

		return nil
	}
}
```

如果你想对未授权的用户隐藏某条记录是否存在（比如另一个团队的私有项目），请返回 `auth.DenyAsNotFound()`，它会以 `404` 状态码而不是 `403` 进行响应：

```go
func ViewProject(project *models.Project) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		if user.TeamID != project.TeamID {
			return auth.DenyAsNotFound()
		}

		return nil
	}
}
```

如果你需要一个完全不同的 HTTP 状态码，请调用 `auth.DenyWithStatus`，它会以该状态码及其标准文本（比如 `401` 对应的“Unauthorized”）进行响应：

```go
return auth.DenyWithStatus(401)
```

<a name="abilities-without-a-record"></a>
### 不涉及记录的能力

有些能力此时还不涉及任何记录，比如创建文章。它们的函数不接收参数。下面这个能力允许用户在验证邮箱地址之后创建文章：

```go
func CreatePost() auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.EmailVerifiedAt != nil)
	}
}
```

不涉及特定模型的能力（比如查看管理后台）应放在单独的文件中（例如 `policies/admin.go`）。例如，假设你的用户有一个 `IsAdmin` 字段：

```go
package policies

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
)

func ViewAdminDashboard() auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.IsAdmin)
	}
}
```

<a name="guests"></a>
### 访客

默认情况下，Laravel 会直接拒绝访客的 `auth.Ability` 而不运行它，因此能力总是能收到一个用户。如果想自己为访客做决定，请改为返回 `auth.GuestAbility`，对于未登录的访问者，它收到的是 `nil`。例如，假设文章有一个 `Published` 字段，任何人都可以查看已发布的文章，而草稿只有作者才能查看：

```go
func ViewPost(post *models.Post) auth.GuestAbility[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(post.Published || user != nil && user.ID == post.UserID)
	}
}
```

<a name="allowing-administrators-everything"></a>
### 允许管理员执行一切操作

有时你可能有一些管理员，他们被允许执行某个策略涵盖的所有操作。与其在每个能力中都检查 `IsAdmin`，不如在同一文件中编写一个函数，用这项检查把能力包装起来，然后包装管理员始终可以执行的每个能力：

```go
func orAdmin(ability auth.Ability[models.User]) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		if user.IsAdmin {
			return nil
		}

		return ability(ctx, user)
	}
}

func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return orAdmin(func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	})
}
```

包装函数在它所包装的能力之前运行，并通过以下三种方式之一做出决定：

- 返回 `nil` 会立即授予权限，不再运行被包装的能力。
- 返回一个拒绝（比如对被封禁的用户返回 `auth.Deny("Your account is suspended.")`）会立即拒绝权限。
- 调用被包装的能力，让它自己做决定。

由于 Laravel 会在 `auth.Ability` 运行之前拒绝访客，`orAdmin` 永远不会收到值为 `nil` 的用户。`auth.GuestAbility` 则需要一个自己的包装函数，先检查是否为 `nil`。

如果管理员可以执行除少数操作（比如永久删除文章）之外的一切操作，那么不要给这些能力加上 `orAdmin`：

```go
func ForceDeletePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}
```

<a name="abilities-that-query-the-database"></a>
### 查询数据库的能力

由于每个能力都会收到请求的 `context.Context`，策略可以查询数据库、读取时钟或调用应用的服务，而无需改变其构造函数的签名。例如，下面这个策略只允许作者在文章没有评论时删除它：

```go
package policies

import (
	"context"

	"go.laravel.com/auth"
	"go.laravel.com/model"

	"app/models"
)

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		if user.ID != post.UserID {
			return auth.Deny("You do not own this post.")
		}

		commented, err := model.Query[models.Comment]().Where("post_id", "=", post.ID).Exists(ctx)
		if err != nil {
			return err
		}

		if commented {
			return auth.Deny("You can't delete a post with comments.")
		}

		return nil
	}
}
```

调用方检查它的方式与其他任何策略相同，即 `auth.Authorize(r, policies.DeletePost(&post))`。如果能力返回的错误不是拒绝（比如数据库查询失败），Laravel 会以 `500` 服务器错误让请求失败，而不是把它当作一次授权拒绝。

<a name="checking-abilities"></a>
## 检查能力

策略写好之后，就可以在处理器中用 `auth.Authorize` 或 `auth.Can` 检查其能力，传入请求以及策略函数返回的能力。

在下面的示例中，处理器使用 [`model.FromRoute`](/go/docs/models#finding-a-model-from-a-route) 查找文章。只有可以更新该文章的用户才能看到它的编辑页面，而文章页面会告诉前端是否显示 **Delete** 按钮：

```go
package posts

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
	"app/policies"
)

func Edit(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.Authorize(r, policies.UpdatePost(&post)); err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Edit", inertia.Props{"post": post})
}

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	canDelete, err := auth.Can(r, policies.DeletePost(&post))
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post, "canDelete": canDelete})
}
```

`auth.Authorize` 在用户可以执行操作时返回 `nil`，否则返回拒绝，因此把它的错误传给 `web.Fail` 就会以[该拒绝的状态码和消息](#denying-with-a-message)进行响应。`auth.Can` 返回一个 `bool`，方便你自己据此分支处理，并且只在出现意外故障（比如查询失败）时才返回错误，绝不会因为拒绝而返回错误。

对于不接收记录的能力，比如 `CreatePost`，调用策略函数时不传参数：

```go
func Create(r *web.Request) *web.Response {
	if err := auth.Authorize(r, policies.CreatePost()); err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Create")
}
```

这两个函数都像 [`auth.User`](/go/docs/authentication#retrieving-the-logged-in-user) 一样从上下文中读取用户，因此它们在访客可以访问的路由上的行为也相同。除非能力是 [`GuestAbility`](#guests)，否则访客会从 `auth.Authorize` 得到 `403`，从 `auth.Can` 得到 `false`。处理器调用的函数也可以用它收到的 `ctx` 来检查能力：`auth.Authorize(ctx, policies.UpdatePost(&post))`。

<a name="passing-more-arguments"></a>
### 传递更多参数

策略函数可以接收做决定所需的任意多条记录。例如，假设作者只有在某个 `Category` 未被锁定时才能把文章移入该分类：

```go
func MovePost(post *models.Post, category *models.Category) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID && !category.Locked)
	}
}
```

检查该能力时，按函数的参数顺序传入这些记录：

```go
if err := auth.Authorize(r, policies.MovePost(&post, &category)); err != nil {
	return web.Fail(err)
}
```

<a name="authorizing-a-form"></a>
### 为表单授权

[表单类型](/go/docs/validation#authorizing-the-request)可以自行为传入的请求授权，这样每个验证该表单的处理器都会检查同一项能力，而不需要再调用 `auth.Authorize`。为表单类型添加一个 `Authorize` 方法即可。当能力需要一个模型时（比如 `/posts/{post}` 路由上的文章），请从路由中查找该模型并返回 `auth.Authorize` 的结果：

```go
package posts

import (
	"go.laravel.com/auth"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
	"app/policies"
)

type UpdatePost struct {
	Title string `json:"title"`
}

func (UpdatePost) Authorize(r *web.Request) error {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return err
	}

	return auth.Authorize(r, policies.UpdatePost(&post))
}

func (f *UpdatePost) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Title, rule.Required, rule.Max(255)))
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdatePost]()
	if err != nil {
		return web.Fail(err)
	}

	// 只有可以更新该文章的用户才会带着有效的 form.Title 到达这里...

	return web.Redirect("/posts/" + r.PathValue("post"))
}
```

`r.Validate` 会在验证输入之前为当前用户调用 `Authorize`。不能更新该文章的用户得到的是拒绝的响应，而不是验证错误。

<a name="checking-types-other-than-users"></a>
### 检查用户以外的类型

能力也可以针对用户以外的类型做决定，比如一个团队，其套餐限制了它能拥有的项目数量。编写能力时用该类型代替用户即可：

```go
func CreateProject() auth.Ability[models.Team] {
	return func(_ context.Context, team *models.Team) error {
		return auth.Allow(team.ProjectsCount < team.ProjectLimit)
	}
}
```

`auth.Authorize` 和 `auth.Can` 只检查已登录的用户，因此要检查团队，请把它传给 `auth.AuthorizeFor`。它返回该能力的拒绝（以 `403` 及其消息进行响应），并把值为 `nil` 的主体当作访客处理。下面是路由 `/teams/{team}/projects` 的处理器：

```go
func Store(r *web.Request) *web.Response {
	team, err := model.FromRoute[models.Team](r, "team")
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.AuthorizeFor(r, &team, policies.CreateProject()); err != nil {
		return web.Fail(err)
	}

	// ...
}
```

如果你更想得到一个 `bool`，请调用 `auth.Allows(r, &team, policies.CreateProject())`。这两个函数也可以用来检查已登录用户之外的其他用户，例如团队中的每个成员。

处理器之外的代码同样可以用 `auth.AuthorizeFor` 检查作为参数传入的用户。这样，这项检查在任务（job）或命令中就能和在处理器中一样工作：

```go
func Publish(ctx context.Context, author *models.User, post *models.Post) error {
	if err := auth.AuthorizeFor(ctx, author, policies.UpdatePost(post)); err != nil {
		return err
	}

	return model.Update(ctx, post, db.Values{"published_at": date.Now(ctx)})
}
```

<a name="sharing-abilities-with-the-frontend"></a>
## 与前端共享能力

你的页面常常需要知道用户可以做什么，这样才能对无权编辑的人隐藏 **Edit** 按钮。请在服务端检查能力，并把结果传给你的视图或 Inertia 页面。

<a name="sharing-abilities-in-views"></a>
### 在视图中

在服务端渲染的[视图](/go/docs/views)中，在按钮所在的位置把能力传给 `can` 函数。`cannot` 的作用则相反。视图只能调用你提供给它的函数，因此请把你的策略函数添加到 `bootstrap/app.go` 的 `ViewFuncs` 中，如模板指南中关于[用户与能力](/go/docs/templates#users-and-abilities)的章节所示。然后在模板中根据能力进行分支：

```html
{{if can (updatePost .Post)}}
    <a href="{{route "posts.edit" "post" .Post.ID}}">Edit</a>
{{end}}
```

<a name="sharing-abilities-with-inertia"></a>
### 使用 Inertia

使用 [Inertia](/go/docs/inertia) 时，在处理器中检查能力，并把结果作为 props 传递：

```go
func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r, "post")
	if err != nil {
		return web.Fail(err)
	}

	canUpdate, err := auth.Can(r, policies.UpdatePost(&post))
	if err != nil {
		return web.Fail(err)
	}

	canDelete, err := auth.Can(r, policies.DeletePost(&post))
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{
		"post": post,
		"can":  map[string]bool{"update": canUpdate, "delete": canDelete},
	})
}
```

对于每个页面都需要的能力（比如用户是否可以创建文章），请在 `bootstrap/app.go` 中 Inertia 中间件的 [`share`](/go/docs/inertia#shared-data) 函数里返回它们。带点号的键会添加到共享的 `auth` prop 中，与 `auth.user` 并列：

```go
func share(r *web.Request) (inertia.Props, error) {
	canCreatePosts, err := auth.Can(r, policies.CreatePost())
	if err != nil {
		return nil, err
	}

	return inertia.Props{
		"name":                         config.From(r).App.Name,
		"auth.user":                    models.CurrentUser(r),
		"auth.permissions.post.create": canCreatePosts,
	}, nil
}
```

隐藏按钮并不能保护端点，因此该操作的处理器仍然必须调用 `auth.Authorize`。

<a name="testing"></a>
## 测试

要测试处理器的授权，请用 [`ActingAs`](/go/docs/authentication#testing) 以不同用户的身份发送请求，并检查每个响应。下面这个测试针对的是[策略响应](#denying-with-a-message)中的 `UpdatePost` 能力：

```go
package feature_test

import (
	"strconv"
	"testing"

	"go.laravel.com/model"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestOnlyTheAuthorMayUpdateAPost(t *testing.T) {
	client := tests.New(t)
	author := client.Create(factories.User)
	other := client.Create(factories.User)

	post := models.Post{UserID: author.ID, Title: "Hello", Published: true}
	if err := model.Create(client.Context(), &post); err != nil {
		t.Fatal(err)
	}

	path := "/posts/" + strconv.FormatInt(post.ID, 10)

	client.ActingAs(&other).PutJSON(path, map[string]string{"title": "Goodbye"}).
		AssertForbidden().
		AssertJSONPath("message", "You do not own this post.")

	client.ActingAs(&author).PutJSON(path, map[string]string{"title": "Goodbye"}).
		AssertRedirect(path)
}
```

能力只是一个普通函数，因此单元测试也可以用你在测试中构造的记录直接调用它（`policies.UpdatePost(&post)(t.Context(), &user)`）。像 `orAdmin` 这样的包装函数在直接调用时同样会运行。
