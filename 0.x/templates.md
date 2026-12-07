# 模板

- [简介](#introduction)
- [显示数据](#displaying-data)
    - [转义](#escaping)
    - [缺失的数据](#missing-data)
    - [向脚本传递数据](#passing-data-to-scripts)
    - [字面量花括号](#literal-braces)
    - [注释](#comments)
- [表达式](#expressions)
    - [值、字段与条目](#values-fields-and-items)
    - [运算符](#operators)
- [控制结构](#control-structures)
    - [If 语句](#if-statements)
    - [检查值](#checking-values)
    - [循环](#loops)
    - [循环索引](#the-loop-index)
    - [设置变量](#setting-variables)
- [布局](#layouts)
    - [引入视图](#including-views)
- [组件](#components)
    - [组件属性](#component-attributes)
- [Laravel 辅助函数](#laravels-helpers)
    - [使用 Vite 加载资源](#assets-with-vite)
    - [URL](#urls)
    - [Head 元数据](#head-metadata)
    - [表单与 CSRF](#forms-and-csrf)
    - [验证错误与旧输入](#validation-errors-and-old-input)
    - [用户与能力](#users-and-abilities)
    - [功能开关](#feature-flags)
    - [Session 数据](#session-data)
- [格式化值](#formatting-values)
    - [处理列表](#working-with-lists)
    - [自定义函数](#functions-of-your-own)
- [空白控制](#whitespace-control)
- [调试模板](#debugging-templates)

<a name="introduction"></a>
## 简介

大多数页面需要的不只是固定的 HTML。例如，订单页面要列出已登录用户的订单，注册表单要显示上次提交产生的错误，而每个页面都共用同样的页眉和页脚。Laravel 的[视图](/go/docs/views)使用 Go 的 [`html/template`](https://pkg.go.dev/html/template) 包编写，它为你提供条件、循环、布局和组件，并根据每个值出现的位置对其进行转义。Laravel 还为大多数页面共有的工作添加了函数，例如链接到路由、保护表单和加载资源。

> [!NOTE]
> 要了解视图文件放在哪里，以及处理器如何向它们传递数据，请查阅[视图指南](/go/docs/views)。要查看完整的模板语言参考，请查阅 [`text/template`](https://pkg.go.dev/text/template) 包的文档，`html/template` 与它共用同一套语法。

<a name="displaying-data"></a>
## 显示数据

要显示传给视图的数据，请用双花括号把它包起来。视图从它的处理器接收一个值，在视图中用 `.` 表示，而 `.Title` 读取该值的 `Title` 字段。例如，如果处理器返回 `web.View("posts.show", post)`，你的模板可以这样显示这篇文章：

```html
<!-- resources/views/posts/show.html -->

<article>
    <h1>{{.Title}}</h1>
    <p>{{.Votes}} votes</p>
</article>
```

花括号内可以使用任何[表达式](#expressions)，包括传给[格式化函数](#formatting-values)的值：

```html
Hello, {{.User.Name | upper}}. You have {{len .Orders}} orders.
```

你也可以在 HTML 属性中显示值，比如图片的 URL 或它的 alt 文本。像在普通 HTML 中那样给属性值加上引号：

```html
<img src="{{.User.AvatarURL}}" alt="{{.User.Name}}">
```

每个视图还可以用 `config` 读取你应用的名称、URL 和其他设置（例如 `{{config.App.Name}}`）。

<a name="escaping"></a>
### 转义

每个值都会根据它出现的位置进行转义，所以包含 `<script>` 标签的用户输入会显示为文本，绝不会被执行。用户输入的 `javascript:` 链接会渲染为 `#ZgotmplZ`，它不会跳转到任何地方；而 `style` 属性中的值也无法添加用户任意指定的背景图片。布尔值显示为 `true` 或 `false`：`aria-expanded="{{.Open}}"`。

切片会以 Go 自身的格式显示（比如 `[go web]`）。要把列表显示为可读的文本，请用 `join` 连接它的各项：`{{.Tags | join ", "}}`。

要原样显示你信任的 HTML（例如你自己的 Markdown 渲染器的输出），请在处理器中以 `template.HTML` 的形式传入它。要了解更多，请查阅视图指南中关于[传递标记](/go/docs/views#passing-markup)的章节。

<a name="missing-data"></a>
### 缺失的数据

当视图读取了其数据中没有的字段时（比如拼错的 `{{.Titel}}`），渲染会失败。通过 nil 指针读取字段时也会失败（例如在访客页面上读取 `{{.User.Name}}`，而此时 `User` 为 nil）。要只在某个值存在时才显示内容，请使用 `with`。当值为空或为 nil 时它会跳过主体；在主体内部，`.` 就是这个值：

```html
{{with .User}}
    Hello, {{.Name}}
{{else}}
    Hello, guest
{{end}}
```

map 则宽容得多，它没有的键什么都不渲染。单独显示的 nil 指针会渲染为 `<nil>`，所以请用 `default` 给可为空的列提供一个后备值：

```html
<p>{{.Bio | default "No bio yet."}}</p>
```

<a name="passing-data-to-scripts"></a>
### 向脚本传递数据

有时页面上的脚本需要用到处理器的数据，比如图表的数据点。在 `<script>` 元素内部，值会被写成 JavaScript 值，所以切片会变成数组，字符串会被加上引号：

```html
<script>
    const points = {{.Points}};
</script>
```

对于存放 JavaScript 的属性（比如 Alpine 的 `x-data`），请用 `json` 把值编码为 JSON。务必给该属性加上引号：

```html
<div x-data="{{json .Chart}}"></div>
```

> [!WARNING]
> 不要在 `<script>` 元素内部使用 `json`。视图在那里已经把值写成了 JavaScript，所以 `json` 的输出最终会是一个带引号的字符串，而不是对象。

<a name="literal-braces"></a>
### 字面量花括号

一些前端库（比如 Vue）也在标记中使用 `{{ ... }}`。要把这些花括号原样写入页面，而不是让视图去解析它们，请把它们作为字符串输出。反引号中的字符串会原样保留其中的所有内容，所以你可以在里面书写较长的标记，而不必逐个转义花括号：

```html
<div id="app">{{`{{ message }} from {{ sender }}`}}</div>
```

<a name="comments"></a>
### 注释

`html/template` 会移除视图中的每一条 HTML 注释，所以 `<!-- ... -->` 永远不会到达浏览器。当你想给下一位编辑这个视图的人留个说明时，请改写模板注释：

```html
{{/* 一篇已发布文章的公开页面。 */}}
<h1>{{.Title}}</h1>
```

如果邮件视图需要 Outlook 的条件注释，请用 [`mso`](/go/docs/mail#outlook) 函数来书写。

<a name="expressions"></a>
## 表达式

<a name="values-fields-and-items"></a>
### 值、字段与条目

字符串使用双引号；若要书写原样保留反斜杠的原始字符串，则使用反引号。数字以及布尔值 `true` 和 `false` 的写法与 Go 中相同。模板没有列表和 map 的字面量语法，所以请用 `list` 和 `dict` 构建它们：

```html
{{"Hello"}} {{`C:\Reports`}} {{42}} {{3.14}} {{true}}

{{$zones := list "UTC" "America/Chicago"}}
{{$sizes := dict "small" 12 "large" 18}}
```

用点号读取字段或 map 的键。当键不是合法的名称时（比如 `first-name`），或者当你想按位置获取列表中的某一项时，请使用 `index`。位置从 0 开始，`last` 返回列表的最后一项。`slice` 截取列表的一部分，`len` 统计它的项数：

```html
{{.User.Name}}
{{.Settings.theme}}
{{index .Settings "first-name"}}
{{(index .Orders 0).Number}}
{{(last .Orders).Number}}
{{slice .Items 1 3 | join ", "}}
{{len .Orders}}
```

字段也可以是方法。没有参数的方法读起来就像字段；带参数的方法则把参数写在方法名之后，以空格分隔，例如 `{{.CreatedAt.Format "January 2, 2006"}}`。如果方法返回一个值和一个 error，当 error 不为 nil 时渲染会失败。

<a name="operators"></a>
### 运算符

模板没有 `==` 或 `+` 这样的运算符。比较和逻辑运算都是函数，并且和所有函数一样，参数写在函数名之后：

| 函数 | 含义 |
| --- | --- |
| `eq` `ne` `lt` `le` `gt` `ge` | 比较：`eq .Status "paid"`。`eq` 也可以接收多个值，只要第一个值与其余任意一个相等就通过：`eq .Status "paid" "refunded"`。 |
| `and` `or` `not` | 布尔逻辑。`and` 会在遇到第一个空值时停止，所以 `and .User .User.Verified` 对访客是安全的。 |
| `print`、`printf` | 把多个值拼接成文本：`print "Order #" .ID`，或者像 `fmt.Sprintf` 那样格式化它们：`printf "%.2f" .Average`。 |
| `x \| function` | 管道，它把 `x` 作为函数的最后一个参数传入：`.Name \| upper`。 |
| `(...)` | 把一个调用括起来，放在另一个调用内部：`len (index .Orders 0).Items`。 |

比较不同类型的值（例如数字 `1` 与文本 `"1"`）会让渲染失败，并报错 "incompatible types for comparison"。模板没有算术运算，所以请用[列表函数](#working-with-lists)中的 `sum` 对值求和，或者在处理器中算好。要在两个值之间做行内选择，请写一个简短的 `if`：`{{if .Active}}Active{{else}}Inactive{{end}}`。

<a name="control-structures"></a>
## 控制结构

<a name="if-statements"></a>
### If 语句

大多数页面会根据数据显示不同的内容，比如给还没有下过单的客户显示一条消息。使用 `if`、`else if` 和 `else` 来选择要渲染的内容：

```html
{{if eq (len .Orders) 1}}
    <p>You have one order.</p>
{{else if .Orders}}
    <p>You have {{len .Orders}} orders.</p>
{{else}}
    <p>You haven't ordered anything yet.</p>
{{end}}
```

用 `not` 对条件取反：`{{if not .User.Verified}}`。

要只在某个环境中渲染某些内容（例如生产环境中的统计分析脚本），请比较 `config` 中应用的[环境](/go/docs/configuration#determining-the-current-environment)：

```html
{{if eq config.App.Env "production"}}
    <script defer src="/js/analytics.js"></script>
{{end}}
```

<a name="checking-values"></a>
### 检查值

当条件的值不为空时，条件就通过，所以 `{{if .Orders}}` 检查是否有订单，`{{if .Coupon}}` 检查是否设置了 `*Coupon`。以下这些值被视为空：

| 值 | 何时为空 |
| --- | --- |
| 布尔值 | `false`。 |
| 数字 | `0`。 |
| 字符串 | `""`。 |
| 切片或 map | 没有任何项，或为 nil。 |
| 指针或接口 | nil。 |

结构体永远不为空，即使是零值的 `time.Time` 也不例外。要检查某个时间是否已设置，请调用它的 `IsZero` 方法（`{{if not .ShippedAt.IsZero}}`），或者把可为空的列存为 `*time.Time`，当该列为 `NULL` 时它就是 nil。

<a name="loops"></a>
### 循环

要渲染一个列表，请用 `range` 遍历切片、map 或数字。在循环内部，`.` 是当前项，而 `$` 仍然是视图的数据。你可以给当前项命名，比如 `$user`，还可以添加一个 `else`，在没有可遍历的内容时渲染：

```html
<ul>
    {{range $user := .Users}}
        <li>{{$user.Name}} of {{$.Team.Name}}</li>
    {{else}}
        <li>No users yet.</li>
    {{end}}
</ul>
```

要同时遍历 map 的键和值，请给两者都命名。map 按键的顺序遍历，所以每次渲染得到的列表都相同：

```html
{{range $name, $score := .Scores}}
    {{$name}}: {{$score}}
{{end}}
```

你可以用 `{{continue}}` 跳过某一项，或用 `{{break}}` 提前结束循环：

```html
{{range .Users}}
    {{if not .Active}}{{continue}}{{end}}
    {{if gt .Rank 10}}{{break}}{{end}}

    <li>{{.Name}}</li>
{{end}}
```

<a name="the-loop-index"></a>
### 循环索引

当你为切片命名两个变量时，第一个是当前项的索引，从 0 开始。只有第一项的索引为空，所以 `{{if $i}}` 会在除第一项之外的每一项前面写上分隔符：

```html
{{range $i, $tag := .Tags}}{{if $i}}, {{end}}{{$tag}}{{end}}
```

要标记第一项，请把它的索引与 `0` 比较：`<li class="{{if eq $i 0}}first{{end}}">`。

<a name="setting-variables"></a>
### 设置变量

当你不止一次用到某个值时，比如订单总额，请用 `:=` 把它赋给一个变量：

```html
{{$total := sum "Total" .Orders}}
<p>Total: {{$total}}</p>
```

要在之后修改变量，请用 `=` 赋值。在循环内部修改的变量，会在下一项以及循环结束之后保持新的值，所以循环可以记住上一项。例如，下面这个按状态排序的订单列表，会在每次状态变化时显示一个标题：

```html
{{$status := ""}}
{{range .Orders}}
    {{if ne .Status $status}}
        <h2>{{title .Status}}</h2>
        {{$status = .Status}}
    {{end}}

    <p>#{{.Number}}</p>
{{end}}
```

`with` 则是在它的主体中把 `.` 设为某个值，并在该值为空时跳过主体：

```html
{{with .Coupon}}<p>Coupon {{.Code}} applied.</p>{{end}}
```

如果逻辑稍微多一些，请编写一个[自定义函数](#functions-of-your-own)，或者在处理器中把值算好再传进来。

<a name="layouts"></a>
## 布局

应用中的大多数页面共用同样的外层结构，比如页眉、导航栏和页脚。在布局中把这个共用结构定义一次，并用 `block` 标出每个由页面填充的位置。区块内部的标记是它的默认内容：

```html
<!-- resources/views/layout.html -->

<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        {{head}}
        {{vite "resources/css/app.css"}}
    </head>
    <body>
        {{block "sidebar" .}}
            <nav><a href="/users">Users</a></nav>
        {{end}}

        <main>
            {{block "content" .}}{{end}}
        </main>
    </body>
</html>
```

之后每个页面用 `template` 渲染布局，并用 `define` 填充它需要的区块：

```html
<!-- resources/views/users/index.html -->

{{template "layout" .}}

{{define "content"}}
<ul>
    {{range .Users}}
        <li>{{.Name}}</li>
    {{end}}
</ul>
{{end}}
```

页面没有定义的区块会保留布局的默认内容（比如上面的侧边栏）。Laravel 会把每个视图与它引入的文件放在一起解析，所以 `users.index` 定义的 `content` 永远不会出现在其他页面中。要在某个页面上替换侧边栏，把那个区块也定义一下即可：

```html
{{define "sidebar"}}<p>Filter users by role.</p>{{end}}
```

页面的区块会完全替换布局的默认内容。要保留默认的导航并在其基础上追加内容，请把导航移到一个独立的视图中，并在布局和页面中都[引入它](#including-views)。

`head` 会通过你应用的标题模板渲染页面的 `<title>`（例如 `Users · Laravel`），并渲染页面的 [Head 元数据](/go/docs/head)所设置的描述和社交标签。页面也可以通过向 `head` 传入标题来设置自己的标题：`{{head "Users"}}`。`head` 会在你调用它的位置写出标签，所以在页面的 `content` 区块内调用它会把标签放进 `<body>`。要让页面可以设置标题，请把布局中的 `head` 调用包在一个单独的区块里：

```html
{{block "head" .}}{{head}}{{end}}
```

然后页面定义 `head` 区块，并可以根据自己的数据构建标题：

```html
{{define "head"}}{{head (print "Orders for " .Customer.Name)}}{{end}}
```

布局可以继承另一个布局。例如，`resources/views/admin/layout.html` 可以渲染 `layout`，并把 `content` 定义为管理菜单，后面跟着 `{{block "admin" .}}{{end}}`。之后每个管理页面渲染 `admin.layout` 并填充 `admin` 区块。任何区块也都可以作为[片段](/go/docs/views#rendering-fragments)单独渲染，比如 htmx 就地替换的表单。

<a name="including-views"></a>
### 引入视图

有些标记会在页面中重复出现，比如列表中每篇文章的卡片。要在一个视图中引入另一个视图，请用 `template` 指定该视图的名称，并把它需要的数据传给它：

```html
{{range .Posts}}
    {{template "posts.card" .}}
{{end}}
```

`template` 只传递一个值。要传递多个值，请用 `dict` 构建一个 map，它接收成对的名称和值：

```html
{{template "posts.card" (dict "Post" . "Compact" true)}}
```

`template` 接收的是直接写在视图中的视图名称，而不是来自你数据的值。要在运行时选择视图（例如为某些套餐使用专属页面），请在处理器中选择名称。要了解具体做法，请查阅视图指南中关于[判断视图是否存在](/go/docs/views#determining-if-a-view-exists)的章节。

<a name="components"></a>
## 组件

大多数应用会在许多页面上重复使用小段的标记，比如按钮和卡片。把每一段作为 `resources/views/components` 中的一个视图只写一次，然后在需要的地方引入它。包裹其他标记的组件（例如包在内容外面的卡片）会把那段标记作为它的值之一接收：

```html
<!-- resources/views/components/card.html -->

<section class="card">
    <h2>{{.Title}}</h2>
    {{.Content}}
</section>
```

视图无法把卡片的内容写在 `template` 调用内部。取而代之的是，页面把每张卡片的内容写成一个单独的区块，再由 `render` 把这个区块转换为 HTML 供卡片显示。区块读取的是你传给 `render` 的数据，在这个例子中就是页面自己的数据：

```html
{{template "components.card" (dict "Title" "Orders" "Content" (render "orders" .))}}
{{template "components.card" (dict "Title" "Invoices" "Content" (render "invoices" .))}}

{{define "orders"}}<p>{{len .Orders}} this week</p>{{end}}
{{define "invoices"}}<p>{{len .Invoices}} unpaid</p>{{end}}
```

`render` 在渲染区块时会转义区块中的值，所以卡片会直接显示 `render` 返回的 HTML，而不会再次转义。

<a name="component-attributes"></a>
### 组件属性

可复用的组件常常需要接受额外的 HTML 属性，比如 class 或 `data-` 属性。请以 map 的形式接收这些属性，并用 `merge` 把它们写到组件的元素上，`merge` 会补上组件的默认值。页面传入的 `class` 或 `style` 会追加到默认值上，而页面传入的其他属性则会替换默认值：

```html
<!-- resources/views/components/button.html -->

<button {{merge .Attrs (dict "type" "button" "class" "btn")}}>{{.Label}}</button>
```

```html
{{template "components.button" (dict
    "Label" "Ship order"
    "Attrs" (dict "type" "submit" "class" "mr-2" "data-order" .ID "disabled" (not .CanShip))
)}}
```

```html
<button class="btn mr-2" data-order="42" disabled type="submit">Ship order</button>
```

像 `disabled` 这样的布尔属性，为 `true` 时渲染为不带值的属性，为 `false` 时则被省略。

`merge` 会按照 Go 的 `html/template` 针对各属性的规则转义每个属性值。如果你需要通过 `merge` 传入可信的 URL、脚本或样式，请在处理器中用 `template.URL`、`template.JS` 或 `template.CSS` 包装它：

```go
return web.View("orders.show", map[string]any{
	"PhoneURL": template.URL("tel:+15550100"),
})
```

```html
{{template "components.link" (dict "Label" "Call support" "Attrs" (dict "href" .PhoneURL))}}
```

<a name="laravels-helpers"></a>
## Laravel 辅助函数

Laravel 为每个视图提供了处理大多数页面共有工作的函数，例如加载资源、生成 URL、渲染 Head 元数据、保护表单和读取 Session 数据。每个辅助函数都会从本次渲染中读取它需要的东西（比如当前请求），所以你不必自己把请求传来传去。

每个辅助函数在 `web.View` 渲染的视图中都可用，在 [`view.Render`](/go/docs/views#rendering-a-view-to-a-string) 带着请求渲染的视图中也可用。[邮件视图](/go/docs/mail#mail-views)，或者由任务或命令渲染的视图，则没有请求。在这些地方，读取请求的辅助函数会让渲染失败：`csrfField`、`csrfToken`、`old`、`selected`、`checked`、`error`、`errors`、`session`、`auth`、`guest`、`can`、`cannot` 和 `head`。其他辅助函数仍然可用：`user` 什么都不返回；`feature` 可用于应用级的开关，或者在你传入作用域时可用；`route` 和 `url` 构建以 `APP_URL` 开头的 URL；而 `vite`、`viteAsset` 和 `vendorAsset` 只需要应用本身。

<a name="assets-with-vite"></a>
### 使用 Vite 加载资源

你的布局通过 [Vite](/go/docs/vite) 加载脚本和样式。`vite` 为你的入口文件写出 `<script>` 和 `<link>` 标签，在 Vite 开发服务器运行时指向开发服务器，否则指向你的生产构建。对于 React 入口文件，请在 `vite` 之前调用 `viteReactRefresh`。`viteAsset` 返回经 Vite 添加版本标识的图片或字体的 URL：

```html
<head>
    {{viteReactRefresh}}
    {{vite "resources/css/app.css" "resources/js/app.tsx"}}
</head>
<img src="{{viteAsset "resources/images/logo.png"}}" alt="Acme">
```

要了解如何运行 Vite、列出入口文件，以及如何给你自己的脚本加上请求的 `cspNonce`，请查阅[资源打包指南](/go/docs/vite)。

<a name="urls"></a>
### URL

手写 URL 意味着路由的路径一变，就要修改每一个视图。更好的做法是用 `route` 构建指向[命名路由](/go/docs/routing#named-routes)的 URL，它会使用请求到达时的主机名。路由参数以成对的名称和值给出。不在路由路径中的参数会放进查询字符串：

```html
<a href="{{route "posts.show" "post" .ID}}">{{.Title}}</a>
<a href="{{route "posts.index" "page" 2}}">Next page</a>
```

如果路由不存在，或者缺少某个参数，渲染就会失败，所以坏掉的链接会在你的测试中表现为错误，而不是在你的站点上成为死链。要了解如何编写这些测试，请查阅视图指南中关于[测试视图](/go/docs/views#testing-views)的章节。

对于没有路由名称的路径（比如 `route.View` 注册的页面），`url` 会构建完整的 URL：`{{url "/about"}}`。要链接到[包](/go/docs/packages#assets)自带的资源，请调用 `vendorAsset`（`{{vendorAsset "inspire" "inspire.css"}}`）。要渲染分页器的页码链接，请引入 Laravel 的 `pagination::links` 视图（`{{template "pagination::links" .Posts}}`）。要了解更多，请查阅分页指南中关于[在视图中渲染链接](/go/docs/pagination#rendering-links-in-views)的章节。

<a name="head-metadata"></a>
### Head 元数据

`head` 函数根据页面的 [Head 元数据](/go/docs/head)渲染页面的标题、描述和社交标签。请在布局的 `<head>` 元素内调用它：

```html
<head>
    <meta charset="utf-8">
    {{head}}
</head>
```

处理器在返回视图之前用 `head.Merge` 自定义页面的元数据：`head.Merge(r, head.Head{Title: "Users"})`。要让页面从布局内部设置自己的标题，请查阅[布局](#layouts)一节。

<a name="forms-and-csrf"></a>
### 表单与 CSRF

每个向你的应用提交数据的表单都必须包含 [CSRF](/go/docs/csrf) token，`csrfField` 会写出存放它的隐藏字段 `_token`。HTML 表单只能发送 `GET` 和 `POST`，所以用于更新或删除记录的表单还要加上 `methodField`，并传入路由期望的方法：

```html
<form method="POST" action="{{route "posts.update" "post" .ID}}">
    {{csrfField}}
    {{methodField "PUT"}}

    <!-- ... -->
</form>
```

`csrfToken` 返回 CSRF token 本身，供 JavaScript 放在 `X-CSRF-TOKEN` 请求头中发送。要进一步了解如何从 JavaScript 发送 CSRF token，请查阅 CSRF 保护指南中关于 [JavaScript 与 Inertia](/go/docs/csrf#javascript-and-inertia) 的章节。

<a name="validation-errors-and-old-input"></a>
### 验证错误与旧输入

表单未通过[验证](/go/docs/validation)之后，Laravel 会把用户重定向回表单。`error` 返回某个字段的第一条消息，该字段没有错误时返回 `""`；`old` 返回用户输入过的内容。这样页面就能把两者都显示出来：

```html
<label for="title">Title</label>
<input id="title" name="title" value="{{old "title"}}">

{{with error "title"}}<p class="error">{{.}}</p>{{end}}
```

用点号命名嵌套字段，例如 `{{old "address.city"}}`。`old` 永远不会返回密码字段。

编辑表单一开始显示的是记录的当前值。把当前值作为默认值传给 `old`，无论它是什么类型，字段都会显示这个值，直到用户提交表单。数字会显示为文本，`nil` 指针则什么都不显示。提交失败之后，字段显示的是用户输入的内容，而被用户清空的字段会保持为空：

```html
<input name="title" value="{{old "title" .Book.Title}}">
<input name="pages" value="{{old "pages" .Book.Pages}}">
<textarea name="notes">{{old "notes" .Book.Notes}}</textarea>
```

下拉菜单和复选框需要多做一点工作，因为每个选项要各自判断自己是否被选中。对于下拉菜单，`selected` 报告某个选项是否为该字段的选择，依据是用户提交的内容，没有提交内容时则依据当前值。对于复选框和单选按钮，`checked` 报告该选框是否被勾选，依据同样来自这两处。只要两个值显示为相同的文本就算匹配，所以数字 `3` 与提交的文本 `"3"` 匹配，而列表（比如文章的标签）与它的任意一项匹配：

```html
<select name="rating">
    {{range $rating := seq 5}}
        <option
            value="{{$rating}}"{{if selected "rating" $rating $.Book.Rating}} selected{{end}}
        >{{$rating}}</option>
    {{end}}
</select>

{{range .AllTags}}
    <input type="checkbox" name="tags[]" value="{{.}}"{{if checked "tags" . $.Post.Tags}} checked{{end}}>
{{end}}
```

单个复选框可以接收一个 `bool` 作为当前值，或者在新建表单中传入 `false`，让选框一开始处于未勾选状态。对于未勾选的选框，浏览器什么都不会发送，所以请在选框之前放一个同名的隐藏字段。这样在提交失败之后，如果用户取消了勾选，选框会保持未勾选：

```html
<input type="hidden" name="published" value="0">
<input
    type="checkbox"
    name="published"
    value="1"{{if checked "published" 1 .Post.Published}} checked{{end}}
>
```

要在表单上方列出所有消息，请遍历 `errors`。它按照表单结构体声明字段的顺序列出各字段，所以这个列表读起来和表单一样是从上到下的：

```html
{{with errors}}
    <ul class="errors">
        {{range .}}{{range .Messages}}<li>{{.}}</li>{{end}}{{end}}
    </ul>
{{end}}
```

如果一个页面有[多个表单](/go/docs/validation#pages-with-several-forms)，它们的错误放在各自的命名错误包（bag）中，请把错误包的名称作为最后一个参数传入：`{{error "email" "login"}}` 和 `{{errors "login"}}`。要了解如何在不重定向的情况下显示表单的错误（例如 htmx 就地替换的表单），请查阅视图指南中关于[渲染片段](/go/docs/views#rendering-fragments)的章节。

<a name="users-and-abilities"></a>
### 用户与能力

大多数布局会给已登录用户显示不同的内容，比如用他们的名字取代 **Log in** 链接。`auth` 报告是否有用户已登录，`guest` 报告访问者是否为访客。`user` 返回已登录用户，对访客则什么都不返回，所以 `with` 只会在有用户时显示用户的名字：

```html
<nav>
    {{with user}}
        <span>{{.Name}}</span>
    {{else}}
        <a href="{{route "login"}}">Log in</a>
    {{end}}
</nav>
```

有些链接只对有权使用它们的用户才有意义，比如作者在阅读自己的文章时看到的 **Edit**。要只向这些用户显示链接，请把一个[能力（ability）](/go/docs/authorization)传给 `can`，而 `cannot` 的作用正好相反。视图只能调用你提供给它的函数，所以请把你的策略添加到 `bootstrap/app.go` 的 `ViewFuncs` 中，如[自定义函数](#functions-of-your-own)一节所示。视图中的值不是指针，所以请以值的形式接收文章，再把它的地址传给策略：

```go
"updatePost": func(post models.Post) auth.Ability[models.User] { return policies.UpdatePost(&post) },
```

```html
{{range .Posts}}
    <article>
        <h2>{{.Title}}</h2>
        {{if can (updatePost .)}}<a href="{{route "posts.edit" "post" .ID}}">Edit</a>{{end}}
    </article>
{{end}}
```

`can` 检查能力的方式与处理器中的 `auth.Can` 相同，所以你的处理器不需要事先算出用户可以编辑哪些文章。

> [!WARNING]
> 隐藏链接并不能保护它背后的操作。该操作的处理器仍然必须调用 [`auth.Authorize`](/go/docs/authorization#checking-abilities)。

<a name="feature-flags"></a>
### 功能开关

要把页面的某一部分放在[功能开关](/go/docs/feature-flags)之后显示或隐藏，请用开关的存储名称调用 `feature`。它会针对已登录用户检查该开关（对于应用级的开关则是全局检查），开关未激活时返回其类型的零值（`false` 或 `""`），激活时返回开关的值。对于作用域为其他模型（比如团队）的开关，请把作用域作为第二个参数传入：

```html
{{if feature "new_api"}}
	<a href="/api/docs">Try the new API</a>
{{end}}

{{if feature "billing_v2" .Team}}
	<a href="/billing">Manage billing</a>
{{end}}
```

<a name="session-data"></a>
### Session 数据

表单保存之后，你常常要显示一条由重定向[闪存](/go/docs/responses#redirecting-with-flashed-session-data)到 Session 的状态消息。`session` 从 Session 中读取一个值，当 Session 中没有这个值时什么都不返回，于是 `with` 会跳过它的主体：

```html
{{with session "status"}}<div class="alert">{{.}}</div>{{end}}
```

`shared` 读取由中间件与每个视图共享的值（例如用户当前所在的团队）：`{{with shared "team"}}{{.Name}}{{end}}`。要了解如何共享这样的值，请查阅视图指南中关于[与所有视图共享数据](/go/docs/views#sharing-data-with-all-views)的章节。

`csrfField`、`csrfToken`、`old`、`selected`、`checked`、`error` 和 `session` 需要 Session。在 `web` 中间件组之外的路由上，它们什么都不渲染，或什么都不返回。

<a name="formatting-values"></a>
## 格式化值

值在到达页面之前常常需要格式化，比如按客户习惯的格式显示日期，或把名称转为首字母大写。Laravel 为每个视图提供了大多数页面需要的格式化函数。带选项的函数把值放在最后一个参数，所以你也可以用 `|` 通过管道传入值，并从左到右把多个管道串联起来：

```html
<tr>
    <td>{{title .CustomerName}}</td>
    <td>{{.Status | upper}}</td>
    <td>{{date "Jan 2, 15:04" .PlacedAt}}</td>
    <td>{{forHumans .CreatedAt}}</td>
    <td>{{.Notes | default "No notes"}}</td>
    <td>{{pluck "Email" .Users | join ", "}}</td>
</tr>
```

| 函数 | 结果 |
| --- | --- |
| `upper`、`lower` | 值的文本转为大写或小写。 |
| `title` | 每个单词首字母大写：`{{title "a nice title"}}` 的结果是 `A Nice Title`。 |
| `date` | 按某个[布局（layout）](https://pkg.go.dev/time#pkg-constants)显示的 `time.Time`，不指定时为 `January 2, 2006`：`{{date "Jan 2, 15:04" .PlacedAt}}`。在格式之后给出一个时区位置（location），即可按该地的时间显示：`{{date "Jan 2, 15:04" "America/Chicago" .PlacedAt}}`。对于 `date` 列请省略 location，因为它保存的是某一天，而不是某个时刻。 |
| `forHumans` | 某个时间距今已过去多久，或还有多久：`3 minutes ago` 或 `in 2 hours`。 |
| `compactForHumans` | 某个时间距今已过去多久，或还有多久，单位使用缩写：`{{compactForHumans .CreatedAt}}` 渲染为 `3m ago`，而不是 `3 minutes ago`。 |
| `now` | 应用时钟上的当前时间，测试中的[时间旅行](/go/docs/testing#time-travel)会移动它：`{{date "2006" now}}`。 |
| `default` | 空值的后备值，空值包括 `""`、`0`、`nil` 或零值的 `time.Time`：`{{.Bio \| default "No bio yet."}}`。 |
| `round` | 把数字四舍五入为整数，或保留你指定的小数位数：`{{round 2 .Average}}`。[`numeric.Decimal`](/go/docs/database#dates-times-and-decimals) 会精确舍入并保留这些小数位，所以 `19.5` 经 `{{round 2 .Price}}` 的结果是 `19.50`。 |

`date`、`forHumans` 和 `compactForHumans` 也接受 [`date.Date`](/go/docs/time#calendar-dates)。对于今天的日期，两种相对格式都显示 `today`。对于 nil 或零值的 `time.Time` 或 `date.Date`，这三个函数都什么都不渲染，所以可为空的列或新建表单中的空模型不需要在外面包一层 `if`。

<a name="working-with-lists"></a>
### 处理列表

页面需要的列表形态，常常与处理器加载出来的不同（例如按状态分组的订单）。Laravel 为每个视图添加了以下列表函数：

| 函数 | 结果 |
| --- | --- |
| `list` | 由你给出的值组成的列表，比如固定的选项：`{{range list "UTC" "America/Chicago"}}`。 |
| `join` | 把各项用分隔符连接成文本：`{{.Tags \| join ", "}}`。 |
| `first`、`last` | 第一项或最后一项，列表为空时什么都不返回。 |
| `sort` | 排好序的各项，或按某个字段排序：`{{range sort "Name" .Users}}`。 |
| `reverse`、`unique` | 顺序相反的各项，或去重后的各项。 |
| `pluck` | 每一项的某个字段：`{{pluck "Email" .Users \| join ", "}}`。 |
| `groupBy` | 按某个字段的值分组后的各项，每组带有它的 `Key` 和 `Items`。 |
| `batch` | 按指定大小分成多行的各项，用于网格：`{{range batch 3 .Products}}`。 |
| `sum`、`min`、`max` | 一组数字或某个字段的总和、最小值或最大值：`{{sum "Total" .Orders}}`。 |
| `seq` | 从 1 到某个终值的数字，或从某个起始值到某个终值的数字：`{{range seq 1 5}}`。 |

字段可以指定嵌套字段（比如 `Author.Name`）或 map 的键。以 [`numeric.Decimal`](/go/docs/database#dates-times-and-decimals) 保存的金额可以用于每个函数，所以 `sum` 会精确地对金额求和，而 `sort`、`min` 和 `max` 会把它们作为数字来比较。对空列表调用 `min` 和 `max` 什么都不返回，所以请把它们与 `default` 或 `with` 搭配使用。

例如，下面这个订单页面按状态对订单分组，并显示每组的总额：

```html
{{range groupBy "Status" .Orders}}
    <h2>{{title .Key}} ({{len .Items}})</h2>
    <p>Total: {{sum "Total" .Items | round 2}}</p>
    <ul>
        {{range .Items}}<li>#{{.Number}}</li>{{end}}
    </ul>
{{end}}
```

<a name="functions-of-your-own"></a>
### 自定义函数

当内置函数无法满足你的需要时（例如用面向客户的措辞来称呼订单状态），请在 `bootstrap/app.go` 的 `ViewFuncs` 选项中添加你自己的函数。每个函数都是一个普通的 Go 函数。`ViewFuncs` 会收到 `ctx`，即每次渲染的上下文，所以需要请求或应用的函数可以从 `ctx` 中读取它们，就像 Laravel 的辅助函数那样：

```go
// bootstrap/app.go
ViewFuncs: func(ctx context.Context) template.FuncMap {
	return template.FuncMap{
		"statusLabel": orders.StatusLabel,
		"daysLeft": func(end time.Time) int {
			return int(end.Sub(date.Now(ctx)).Hours() / 24)
		},
	}
},
```

```html
<p>{{statusLabel .Status}}</p>
<p>{{daysLeft .Trial.EndsAt}} days left in your trial.</p>
```

`daysLeft` 用 `date.Now(ctx)` 从应用的时钟读取时间，所以测试中的[时间旅行](/go/docs/testing#time-travel)也会移动它。

`str`、`number` 和 `date` 包中的函数比每个视图默认拥有的更多，比如用于截短描述的 `str.Limit`，以及用于显示金额的 `number.Cents`。你也可以把其中任何一个添加到 `ViewFuncs`。泛型函数需要在方括号中写明它的类型（`number.Cents[int64]`）：

```go
ViewFuncs: func(ctx context.Context) template.FuncMap {
	return template.FuncMap{
		"limit":  str.Limit,
		"plural": str.Plural,
		"cents":  number.Cents[int64],
	}
},
```

```html
<td>{{limit .Description 60}}</td>
<td>{{len .Items}} {{plural "item" (len .Items)}}</td>
<td>{{cents .TotalCents "USD"}}</td>
```

要查找其他可以添加的函数（包括 `str.Excerpt`、`number.FileSize` 和 `date.ForHumans`），请查阅[字符串与数字指南](/go/docs/strings)和[日期与时间指南](/go/docs/time)。

视图会把每个值原样传给函数，不做任何转换。所以接收 `string` 的函数遇到具名字符串类型（比如 `type Status string`）时会失败，渲染会中止并报错 "wrong type for value; expected string"。要接受这样的值，请接收 `any` 并用 `fmt.Sprint` 格式化该值，或者直接接收你自己的类型：

```go
"headline": func(value any) string { return str.Headline(fmt.Sprint(value)) },
```

如果你的函数与 Laravel 的某个辅助函数同名，你的视图会改用你的函数。包可以用 `app.ViewFuncs` 为每个视图添加函数。要了解更多，请查阅包开发指南中关于[包可以添加什么](/go/docs/packages#what-a-package-can-add)的章节。

<a name="whitespace-control"></a>
## 空白控制

在标签的花括号内加上 `-`，会移除标签那一侧的空白，包括换行符。请在 `-` 与标签的其余部分之间留一个空格，因为 `{{-3}}` 表示的是数字 -3：

```html
<ul>
    {{- range .Items}}
    <li>{{.}}</li>
    {{- end}}
</ul>
```

<a name="debugging-templates"></a>
## 调试模板

Laravel 会在应用启动时解析每一个视图。无法解析的视图，或者调用了未定义函数的视图，会让应用停止启动，并给出指明该文件的错误。

拼错的字段名或视图名（`{{.Titel}}`）可以正常解析，只有在渲染到那一行时才会失败。此时请求会得到 `500` 响应，错误信息会指出视图和所在的行。出现在很少执行的分支中的错误（例如在 `{{if .Refunded}}` 内部）可能要过很久才会暴露。要及早发现它，请给每个视图写一个渲染其所有分支的[测试](/go/docs/views#testing-views)。

当视图没有显示你期望的内容时，请看看它拥有的数据。`dump` 会在 `<pre>` 元素中以 Go 语法渲染一个值，并把每个字段单独放在一行。对于指针，`dump` 显示的是它指向的值，所以可为空的列会显示为 `&"Pays by ACH"`，而 `{{dump user}}` 会显示已登录用户的各个字段：

```html
{{dump .Invoice.LineItems}}
```

```text
[]models.LineItem{
  models.LineItem{
    ID: 8,
    Description: "Design sprint",
    Notes: &"Workshop with the founders",
    Quantity: numeric.MustParse("1.50"),
  },
}
```

`dump` 只在[调试模式](/go/docs/errors#debug-mode)下渲染，所以遗忘在视图中的 `dump` 调用永远不会在生产环境中显示出来。
