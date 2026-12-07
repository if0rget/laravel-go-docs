# 字符串与数字

- [简介](#introduction)
- [可用函数](#available-functions)
    - [大小写](#case)
    - [复数](#plurals)
    - [子字符串](#substrings)
    - [替换](#replacing)
    - [缩短与换行](#shortening-and-wrapping)
    - [填充、掩码与清理](#padding-masking-and-cleaning)
    - [匹配](#matching)
- [随机字符串与标识符](#random-strings-and-identifiers)
- [数字](#numbers)
    - [金额](#money)

<a name="introduction"></a>
## 简介

Laravel 在 `str` 包中提供了各种字符串辅助函数，用于生成 URL slug、格式化字段标签、截断预览文本等常见任务。与之配套的 `number` 包则把计数、文件大小和金额格式化成便于人阅读的形式。它们都是普通函数，因此你可以在应用的任何位置调用它们，例如在处理器、邮件和命令中：

```go
import (
	"go.laravel.com/number"
	"go.laravel.com/str"
)

slug := str.Slug("My First Post")                                      // my-first-post
label := str.Headline("first_name")                                    // First Name
table := str.Plural(str.Snake("BlogPost"))                             // blog_posts
preview := str.Limit("Thanks for the detailed write-up on queues", 20) // Thanks for the detai...
views := number.Abbreviate(1_250_000)                                  // 1.3M
```

所有长度、位置和宽度都按 Unicode 字符而不是字节计数，因此 `str.Take("这是一段中文", 2)` 返回 `"这是"`。

每个视图本身已经可以调用少量格式化函数，例如 `title` 和 `round`。要在视图中使用本页的其他函数，例如 `str.Limit` 或 `number.Cents`，请查看模板指南中关于[自定义函数](/go/docs/templates#functions-of-your-own)的章节。

<a name="available-functions"></a>
## 可用函数

下面的表格按类别列出了 `str` 包中的函数。

<a name="case"></a>
### 大小写

使用这些函数在不同命名约定之间转换标识符和标题：

| 函数 | 结果 |
| --- | --- |
| `str.Snake("BlogPost")` | `blog_post` |
| `str.Snake("UserID")` | `user_id` |
| `str.Kebab("BlogPost")` | `blog-post` |
| `str.Studly("blog_post")` | `BlogPost` |
| `str.Camel("blog_post")` | `blogPost` |
| `str.Title("a nice title uses the correct case")` | `A Nice Title Uses The Correct Case` |
| `str.Headline("EmailNotificationSent")` | `Email Notification Sent` |
| `str.UpperFirst("taylor otwell")` | `Taylor otwell` |
| `str.LowerFirst("Taylor")` | `taylor` |
| `str.SplitUpper("laravelFramework")` | `["laravel" "Framework"]` |
| `str.Slug("Hello World!")` | `hello-world` |
| `str.SlugWith("Hello World!", "_")` | `hello_world` |
| `str.ASCII("Ünïcödé")` | `Unicode` |

连续的大写字母会作为一个单词保持在一起，因此像 `UserID` 这样的 Go 字段会变成 `user_id`。slug 会保留带重音符号的字母，因此 `str.Slug("Café")` 的结果是 `café`。如果还想去掉重音符号，请先调用 `str.ASCII`，例如 `str.Slug(str.ASCII("Café"))`。

要转换为全大写或全小写，请使用标准库的 `strings.ToUpper` 和 `strings.ToLower`。

<a name="plurals"></a>
### 复数

| 函数 | 结果 |
| --- | --- |
| `str.Plural("photo")` | `photos` |
| `str.Plural("category")` | `categories` |
| `str.Plural("child")` | `children` |
| `str.Plural("BlogPost")` | `BlogPosts` |
| `str.Singular("blog_posts")` | `blog_post` |
| `str.Singular("people")` | `person` |

`str.Plural` 和 `str.Singular` 使用英语规则。对于 `BlogPost` 这样的名称，它们只改变最后一个单词，并保留其大小写。

当你要展示某样东西的数量时，例如一篇文章的评论数，可以把数量传给 `str.Plural`。数量为 1 时它原样返回该单词，其他数量则返回复数形式，因此你不需要为单数写 `if`：

```go
// 1 comment,或 3 comments
summary := fmt.Sprintf("%d %s", len(comments), str.Plural("comment", len(comments)))
```

<a name="substrings"></a>
### 子字符串

这些函数会在某个搜索字符串处或按字符数截取字符串：

| 函数 | 结果 |
| --- | --- |
| `str.After("app/Http/Kernel", "/")` | `Http/Kernel` |
| `str.AfterLast("app/Http/Kernel", "/")` | `Kernel` |
| `str.Before("app/Http/Kernel", "/")` | `app` |
| `str.BeforeLast("app/Http/Kernel", "/")` | `app/Http` |
| `str.Between("[a] and [b]", "[", "]")` | `a] and [b` |
| `str.BetweenFirst("[a] and [b]", "[", "]")` | `a` |
| `str.Take("Build something amazing!", 5)` | `Build` |

当字符串不包含搜索内容时，这些函数会返回整个字符串。如果你的代码需要知道搜索内容是否存在，例如从付款备注中读取发票号时，请使用标准库的 `strings.Cut`，它还会报告是否找到了搜索内容。

要一次性去掉前缀或后缀，例如 URL 中的 `https://`，请使用 `strings.TrimPrefix` 和 `strings.TrimSuffix`。

<a name="replacing"></a>
### 替换

| 函数 | 结果 |
| --- | --- |
| `str.Start("this/string", "/")` | `/this/string` |
| `str.Finish("this/string", "/")` | `this/string/` |
| `str.ReplaceLast("the fox the dog", "the", "a")` | `the fox a dog` |
| `str.ReplaceStart("Hello World", "Hello", "Laravel")` | `Laravel World` |
| `str.ReplaceEnd("Hello World", "World", "Laravel")` | `Hello Laravel` |
| `str.Swap("Tacos are great!", map[string]string{"Tacos": "Burritos", "great": "fantastic"})` | `Burritos are fantastic!` |

`str.Start` 和 `str.Finish` 确保字符串恰好以一份前缀开头或以一份后缀结尾，因此 `str.Start("//this/string", "/")` 的结果同样是 `/this/string`。`str.ReplaceStart` 和 `str.ReplaceEnd` 只有在字符串以搜索内容开头或结尾时才会修改文本。`str.Swap` 会在一次遍历中替换 map 的每个键，因此替换后的内容绝不会被再次替换。

要替换所有匹配项，请使用标准库的 `strings.ReplaceAll`。要只替换第一个，请使用 `strings.Replace(s, search, replace, 1)`。

<a name="shortening-and-wrapping"></a>
### 缩短与换行

当你在列表中展示一篇很长的文章或评论时，会需要一段长度合适的预览。`str.Limit` 按字符数截断，`str.Words` 按单词数截断：

| 函数 | 结果 |
| --- | --- |
| `str.Limit("The quick brown fox", 9)` | `The quick...` |
| `str.LimitWith("The quick brown fox", 9, " →")` | `The quick →` |
| `str.Words("Perfectly balanced, as all things should be.", 3)` | `Perfectly balanced, as...` |
| `str.WordsWith("Perfectly balanced, as all things should be.", 3, " >>>")` | `Perfectly balanced, as >>>` |
| `str.Excerpt("This is my name", "my", 3)` | `"...is my na..."`, `true` |
| `str.WordWrap("The quick brown fox", 10)` | `The quick\nbrown fox` |
| `str.WordCount("Hello   world")` | `2` |

`str.Limit` 和 `str.Words` 只有在截断了字符串时才会添加结尾，并且结尾不计入长度限制。`str.Excerpt` 返回短语的第一处匹配（忽略大小写），并在两侧各带上最多指定数量的字符。当短语不存在时它会报告 `false`，因此搜索结果页可以回退到预览：

```go
excerpt, ok := str.Excerpt(post.Body, query, 40)
if !ok {
	excerpt = str.Limit(post.Body, 80)
}
```

<a name="padding-masking-and-cleaning"></a>
### 填充、掩码与清理

| 函数 | 结果 |
| --- | --- |
| `str.PadStart("42", 5, '0')` | `00042` |
| `str.PadEnd("James", 10, '-')` | `James-----` |
| `str.PadBoth("James", 10, '_')` | `__James___` |
| `str.Mask("taylor@example.com", '*', 3)` | `tay***************` |
| `str.Mask("4242424242424242", '*', 0, -4)` | `************4242` |
| `str.Squish("  laravel    framework  ")` | `laravel framework` |
| `str.Deduplicate("/docs//strings///methods", '/')` | `/docs/strings/methods` |
| `str.Digits("(555) 123-4567")` | `5551234567` |

`str.Mask` 从某个字符位置开始掩码到字符串末尾。你还可以传入一个长度，负数长度会在末尾保留相应数量的字符不被掩码，因此要只显示卡号的最后四位，就从 `0` 开始、以 `-4` 为长度进行掩码。负数位置表示从末尾往回数。当字符串的宽度已经达到你传入的宽度时，填充函数会原样返回它。

<a name="matching"></a>
### 匹配

`str.Resembles` 按一个模式检查字符串，模式中的 `*` 匹配任意字符（包括零个字符）。匹配区分大小写，并且必须覆盖整个字符串，因此很适合用来对照一组模式检查路径：

```go
str.Resembles("posts/1/edit", "posts/*") // true
str.Resembles("posts/1/edit", "*/edit")  // true
str.Resembles("posts", "posts/*")        // false
```

对于普通的子字符串、前缀或后缀，请使用标准库的 `strings.Contains`、`strings.HasPrefix` 和 `strings.HasSuffix`。对于更复杂的模式，请使用标准库的 [`regexp`](https://pkg.go.dev/regexp) 包。

<a name="random-strings-and-identifiers"></a>
## 随机字符串与标识符

在生成邀请链接、API 令牌或唯一标识符时，请使用 `str` 包中的函数，它们从 `crypto/rand`（操作系统提供的密码学安全随机数生成器）中取值：

```go
token := str.Random(40)      // 40 个字母和数字
password := str.Password(16) // 字母、数字和符号
id := str.UUID()             // 版本 4 的 UUID
ordered := str.UUID7()       // 版本 7 的 UUID,按时间排序
ulid := str.ULID()           // 一个 ULID,例如 01ARZ3NDEKTSV4RRFFQ69G5FAV
```

由于 `str.UUID7` 和 `str.ULID` 在开头嵌入了创建时间戳，它们按时间顺序排序，并且可以整齐地追加到数据库索引的末尾，因此比随机的 `str.UUID` 值更适合用作主键。`uuid` 列请选择 `str.UUID7`，如果想要 26 个字符的较短键，请选择 `str.ULID`。

这些函数都返回 `string`。使用字符串[主键](/go/docs/models#primary-keys)的模型不会自动生成 ID，因此请在创建模型之前设置 ID：

```go
post := models.Post{ID: str.UUID7(), Title: "My first post"}
if err := model.Create(r, &post); err != nil {
	return web.Fail(err)
}
```

<a name="numbers"></a>
## 数字

当你展示计数、文件大小或名次时，会希望它按人们习惯阅读的方式格式化，例如 `1,234,567` 而不是 `1234567`。`number` 包负责处理这件事，它的每个函数都接收任意整数或浮点类型，因此你可以直接传入模型的 `int64` 计数或 `float64` 平均值而无需转换：

| 函数 | 结果 |
| --- | --- |
| `number.Format(1234567)` | `1,234,567` |
| `number.Format(1234.567, 2)` | `1,234.57` |
| `number.Abbreviate(1_250_000)` | `1.3M` |
| `number.FileSize(1536)` | `1.5 KB` |
| `number.Percentage(87.25, 1)` | `87.3%` |
| `number.Ordinal(22)` | `22nd` |

恰好一半时向远离零的方向舍入，因此 `number.Format(1234.5)` 的结果是 `1,235`。所有函数都使用英语格式，即千位之间用逗号分隔，小数之前用句点。

<a name="money"></a>
### 金额

金额需要精确的数值，这样总额才不会沾上浮点误差。应用通常把金额存储为以分为单位的整数，或者存储为 `decimal` 列中的 [`numeric.Decimal`](/go/docs/database#dates-times-and-decimals)。`number.Cents` 用于展示以分存储的金额，`number.Currency` 用于展示以主单位表示的金额：

```go
number.Cents(199950, "USD")    // $1,999.50
number.Currency(19.5, "EUR")   // €19.50
number.Currency(1999.5, "CHF") // 1,999.50 CHF
```

`USD`、`EUR`、`GBP`、`JPY`、`CAD` 和 `AUD` 会在金额之前显示货币符号。其他货币则在金额之后显示货币代码。没有辅币单位的货币（例如日元和韩元）不显示小数，并且由于它们的金额以主单位存储，`number.Cents` 不会对其做除法：

```go
number.Currency(1999, "JPY") // ¥1,999
number.Cents(1999, "JPY")    // ¥1,999
```

要展示一个 `numeric.Decimal`，请先把它舍入到该货币的小数位数（这一步是精确的），然后以 `float64` 传入：

```go
number.Currency(invoice.Total.Round(2).Float64(), "USD") // $1,883.55
```

> [!WARNING]
> 请在转换 `numeric.Decimal` 之前先舍入。`float64` 无法精确表示每一个半分，因此未舍入的 `1.005` 会显示为 `$1.00` 而不是 `$1.01`。
