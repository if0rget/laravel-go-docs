# 哈希

- [简介](#introduction)
- [配置](#configuration)
- [基本用法](#basic-usage)
    - [哈希密码](#hashing-passwords)
    - [保存哈希](#storing-hashes)
    - [验证密码与哈希是否匹配](#verifying-that-a-password-matches-a-hash)
    - [判断密码是否需要重新哈希](#determining-if-a-password-needs-to-be-rehashed)

<a name="introduction"></a>
## 简介

`hash` 包使用 bcrypt 对用户的密码进行哈希。bcrypt 非常适合用于密码，因为你可以调节一次哈希所需的时间，并随着硬件变快而调高它。哈希密码时，慢是好事：每次猜测花的时间越长，攻击者破解一个被盗哈希所需的时间就越长。

在大多数应用中，你不需要经常调用 `hash` 包。[认证](/go/docs/authentication)会在用户登录时检查密码哈希、自动升级它们，并在用户修改密码时对新密码进行哈希。当你创建用户时（比如在注册处理器或填充器（seeder）中），请自行调用 `hash.Make`。

<a name="configuration"></a>
## 配置

默认情况下，Laravel 使用 12 轮 bcrypt 对密码进行哈希，这对大多数应用来说已经足够。你可以通过 `BCRYPT_ROUNDS` 更改工作因子。每增加一轮，一次哈希所需的时间就会翻倍：

```ini
BCRYPT_ROUNDS=12
```

使用 [`laraveltest.New`](/go/docs/testing#configuring-your-tests) 的测试（新应用中的测试即是如此）会自动使用 4 轮进行哈希，以保持快速。

<a name="basic-usage"></a>
## 基本用法

<a name="hashing-passwords"></a>
### 哈希密码

你可以用上下文和密码调用 `hash.Make` 来哈希密码。它使用 `BCRYPT_ROUNDS` 设置的轮数进行哈希，并返回要保存到用户表中的哈希。下面这个注册处理器对表单中的密码进行哈希并创建用户：

```go
package registrations

import (
	"go.laravel.com/hash"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type SignUp struct {
	Name     string `json:"name"`
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *SignUp) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[SignUp]()
	if err != nil {
		return web.Fail(err)
	}

	hashed, err := hash.Make(r, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	user := models.User{Name: form.Name, Email: form.Email, Password: hashed}
	if err := model.Create(r, &user); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/login")
}
```

处理器传入 `r`。[填充器（seeder）](/go/docs/seeding)、[命令](/go/docs/console)或[队列任务（job）](/go/docs/queues)则传入它收到的 `ctx`：`hash.Make(ctx, "password")`。

<a name="password-length"></a>
#### 密码长度

bcrypt 只使用密码的前 72 个字节，因此 `Make` 会以 `hash.ErrTooLong` 拒绝更长的密码，此时响应的是一个 `422` 错误页面，而不是把用户送回表单。请像上面的注册表单那样，为你的密码字段加上 `hash.Password` 规则。这样过长的密码会改为验证失败，用户会在密码字段上看到“The password field must not be greater than 72 bytes.”。

`rule.Max(72)` 并不够用，因为它统计的是字符数，而 ASCII 之外的字符会占用多个字节。例如，一个由 25 个日文字符组成的密码短语可以通过 `rule.Max(72)`，但它占 75 个字节。

<a name="storing-hashes"></a>
### 保存哈希

请把哈希保存在用户模型的一个 `string` 字段中，并给该字段加上 `json:"-"` 标签。新应用中位于 `models/user.go` 的 `User` 模型已经这样做了。下面是省略了其他字段后的样子：

```go
package models

type User struct {
	ID       int64  `json:"id"`
	Name     string `json:"name"`
	Email    string `json:"email"`
	Password string `json:"-"`
}
```

`json:"-"` 标签可以让哈希不出现在任何包含该用户的 Inertia 页面和 JSON 响应中。没有它的话，这些响应会把用户的密码哈希发送给浏览器，因此请在所有保存哈希的字段上保留这个标签。

<a name="verifying-that-a-password-matches-a-hash"></a>
### 验证密码与哈希是否匹配

`hash.Check` 用于验证明文密码（比如来自表单的密码）与用户已保存的哈希是否匹配。对于错误的密码，以及它无法读取的哈希，它都返回 `false`：

```go
import "go.laravel.com/hash"

if hash.Check(form.Password, user.Password) {
	// 密码匹配...
}
```

要让用户登录，请改用 [`auth.Attempt`](/go/docs/authentication#attempting-a-login)。它会替你检查密码，并且无论账号是否存在，失败所花的时间都一样长。

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### 判断密码是否需要重新哈希

当你调高 `BCRYPT_ROUNDS` 时，数据库中已有的哈希仍保持旧的轮数。对于轮数与当前设置不同的哈希，`hash.NeedsRehash` 返回 `true`。请在 `Check` 接受密码之后、明文还在手上时，立即重新哈希该密码：

```go
import (
	"go.laravel.com/db"
	"go.laravel.com/hash"
	"go.laravel.com/model"
	"go.laravel.com/web"
)

if hash.Check(form.Password, user.Password) {
	if hash.NeedsRehash(r, user.Password) {
		hashed, err := hash.Make(r, form.Password)
		if err != nil {
			return web.Fail(err)
		}

		if err := model.Update(r, &user, db.Values{"password": hashed}); err != nil {
			return web.Fail(err)
		}
	}

	// 让用户登录...
}
```

`auth.Attempt` 会替你完成这件事，因此在你调高 `BCRYPT_ROUNDS` 之后，每个用户的哈希都会在其下次登录时升级。新的哈希还会让用户在其[其他设备](/go/docs/authentication#changing-a-password)上退出登录，因此调高轮数会让每个用户在其他设备上被退出登录一次。
