# 文件存储

- [简介](#introduction)
- [配置](#configuration)
    - [public 磁盘](#the-public-disk)
    - [Laravel Cloud 对象存储](#laravel-cloud-object-storage)
    - [兼容 S3 的磁盘](#s3-compatible-disks)
        - [AWS 凭证](#aws-credentials)
    - [读穿透磁盘](#read-through-disks)
- [获取磁盘实例](#obtaining-disk-instances)
    - [按需磁盘](#on-demand-disks)
- [读取文件](#retrieving-files)
    - [下载文件](#downloading-files)
    - [文件 URL](#file-urls)
    - [临时 URL](#temporary-urls)
    - [文件元数据](#file-metadata)
- [存储文件](#storing-files)
    - [流式处理大文件](#streaming-large-files)
    - [复制与移动文件](#copying-and-moving-files)
    - [文件上传](#file-uploads)
- [删除文件](#deleting-files)
- [目录](#directories)
- [测试](#testing)

<a name="introduction"></a>
## 简介

应用会存储各种各样的文件，比如用户上传的头像、你生成的发票，以及每晚报表的导出文件。`storage` 包为服务器磁盘上的文件、[Laravel Cloud 对象存储](#laravel-cloud-object-storage)中的文件以及兼容 S3 的对象存储中的文件提供了统一的 API，因此无论文件位于你的服务器上还是云端，读写文件的代码都保持不变。

<a name="configuration"></a>
## 配置

文件存放在具名磁盘上，每个磁盘要么是服务器上的一个目录，要么是兼容 S3 的存储中的一个存储桶。`FILESYSTEM_DISK` 环境变量指定默认磁盘，`storage` 包的函数使用的就是它。Laravel 为你定义了三个磁盘：

| 磁盘 | 位置 | 访问方式 |
| --- | --- | --- |
| `local` | `storage/app/private`（默认磁盘）。 | 你的处理器和[临时 URL](#temporary-urls)。 |
| `public` | `storage/app/public`。 | 任何人，通过 `/storage` 访问。 |
| `s3` | 设置 `AWS_BUCKET` 之后，由 `AWS_*` 变量配置的存储桶。 | 存储桶策略允许的任何人。 |

大多数应用只需要这几个磁盘。要添加其他磁盘（例如一个存放文档的目录），请在应用选项的 [`configure` 函数](/go/docs/configuration#changing-laravels-configuration)中把它添加到 `cfg.Filesystems.Disks`，Laravel 会为你的应用及其测试运行该函数。本地磁盘的根目录相对于应用的[基础路径](/go/docs/configuration#the-base-path)：

```go
// bootstrap/app.go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
)

func Options() laravel.Options {
	return laravel.Options{
		Configure: configure,
		// ...
	}
}

func configure(cfg *config.Config, env *config.Env) {
	cfg.Filesystems.Disks["documents"] = config.LocalDisk{Root: "storage/app/documents"}
}
```

<a name="the-public-disk"></a>
### public 磁盘

`public` 磁盘用于存储任何人都可以下载的文件，比如用户头像。Laravel 在 `/storage` 下提供其中的文件，因此存储在 `avatars/1.png` 的文件可通过 `https://example.com/storage/avatars/1.png` 访问。

你自行添加的本地磁盘不会通过 HTTP 提供访问，除非你为它指定 `Mount`，即提供该磁盘文件的 URL 路径。如果只设置了挂载路径，磁盘中的文件只能通过[临时 URL](#temporary-urls) 下载。设置 `Public` 可以让任何人直接下载这些文件：

```go
cfg.Filesystems.Disks["images"] = config.LocalDisk{
	Root:   "storage/app/images",
	Mount:  "/images",
	Public: true,
}

cfg.Filesystems.Disks["documents"] = config.LocalDisk{
	Root:  "storage/app/documents",
	Mount: "/documents",
}
```

使用这份配置，任何人都可以从 `https://example.com/images/banners/hero.png` 下载 `images` 磁盘上存储在 `banners/hero.png` 的文件，而 `documents` 磁盘上的文件只能通过临时 URL 从 `/documents` 下载。

如果应用的某个路由与磁盘的挂载路径匹配了相同的路径，则你的路由优先。

<a name="laravel-cloud-object-storage"></a>
### Laravel Cloud 对象存储

部署到 [Laravel Cloud](https://laravel.com/cloud) 时，请把上传的文件和生成的文件保存在 [Laravel Cloud 对象存储](https://laravel.com/cloud/docs/resources/object-storage)的存储桶中，而不是服务器的磁盘上，因为每次部署都会从一块全新的磁盘开始，而且你的各个实例之间并不共享磁盘。Laravel Cloud 对象存储开箱即用，无需安装 AWS SDK。

当你在 Laravel Cloud 控制面板中把存储桶挂接到某个环境时，Laravel 会以你选定的磁盘名称为该存储桶添加一个磁盘。该磁盘会替换同名的内置磁盘（例如 `local` 或 `public`），因此你的应用可以在开发环境使用本地磁盘、在生产环境使用 Cloud 存储桶，而无需修改代码。如果你在控制面板中把某个存储桶标记为该环境的默认磁盘，`storage` 包的函数就会使用这个存储桶。

存储桶的可见性适用于其中的所有文件。公开存储桶中的文件在该存储桶的公开域名上拥有[公开 URL](#file-urls)，而私有存储桶中的文件只能通过[临时 URL](#temporary-urls) 下载，临时 URL 的有效期最长为七天。如果你的应用同时存储公开文件和私有文件，请挂接一个私有存储桶作为默认磁盘，再挂接一个名为 `public` 的公开存储桶。

要在 Laravel Cloud 之外访问 Laravel Cloud 存储桶（例如在本地开发期间），请在 `configure` 函数中添加一个 `config.CloudDisk`，并填入控制面板中该存储桶的名称、端点和访问密钥。对于私有存储桶，请省略 `URL`：

```go
cfg.Filesystems.Disks["avatars"] = config.CloudDisk{
	Bucket:   "avatars",
	Endpoint: env.String("CLOUD_BUCKET_ENDPOINT", ""),
	URL:      "https://avatars.laravel.cloud",
	Credentials: config.AWSCredentials{
		AccessKeyID:     env.String("CLOUD_BUCKET_KEY", ""),
		SecretAccessKey: env.String("CLOUD_BUCKET_SECRET", ""),
	},
}
```

<a name="s3-compatible-disks"></a>
### 兼容 S3 的磁盘

要把文件存储到 Amazon S3 或其他兼容 S3 的对象存储中，请在 `.env` 文件中设置 `AWS_*` 变量。设置 `AWS_BUCKET` 会添加 `s3` 磁盘，并且 Laravel 会自行为发往 S3 的请求签名，因此无需安装 AWS SDK。如果你省略访问密钥和密钥凭据，Laravel 会按照 AWS 命令行工具的方式查找[凭证](#aws-credentials)，包括从 EC2 或 ECS 的 IAM 角色中获取：

```ini
FILESYSTEM_DISK=s3

AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=your-bucket
```

`s3` 磁盘适用于任何兼容 S3 的服务，包括 Cloudflare R2、DigitalOcean Spaces 和 MinIO。把 `AWS_ENDPOINT` 设置为服务商的端点；对于 MinIO 这类要求路径风格 URL 的服务商，还要启用 `AWS_USE_PATH_STYLE_ENDPOINT`。对于 Cloudflare R2，还需把 `AWS_DEFAULT_REGION` 设置为 `auto`：

```ini
AWS_ENDPOINT=https://objects.example.com
AWS_USE_PATH_STYLE_ENDPOINT=true
AWS_URL=https://cdn.example.com
```

`AWS_URL` 设置该磁盘[公开文件 URL](#file-urls) 的开头部分，比如你的 CDN 域名。存储桶中的文件是否可公开读取由存储桶策略控制。Laravel 从不修改文件的权限，因此指向私有存储桶中文件的公开 URL 不会暴露该文件。

要配置另一个 S3 存储桶，请在 `configure` 函数中添加一个 `config.S3Disk`。你还可以设置 `Credentials`、`Endpoint`、`PathStyle` 和 `URL` 来自定义该磁盘：

```go
cfg.Filesystems.Disks["documents"] = config.S3Disk{
	Bucket:    "acme-documents",
	Region:    "eu-west-1",
	Endpoint:  "https://objects.example.com",
	PathStyle: true,
	URL:       "https://documents.example.com",
	Credentials: config.AWSCredentials{
		AccessKeyID:     env.String("DOCS_AWS_ACCESS_KEY_ID", ""),
		SecretAccessKey: env.String("DOCS_AWS_SECRET_ACCESS_KEY", ""),
	},
}
```

<a name="aws-credentials"></a>
#### AWS 凭证

在 AWS 上，你通常会为服务器分配一个 IAM 角色，而不是把长期有效的密钥复制到 `.env` 中。当磁盘没有配置密钥时，Laravel 会依次在 `AWS_*` 环境变量、`AWS_PROFILE` 指定的 profile、EC2、ECS 或 EKS 赋予服务器的角色中查找凭证，并在角色的临时凭证过期之前刷新它们。如果没有设置 `AWS_DEFAULT_REGION`，Laravel 会在同样的位置查找区域，都没有设置时则使用 `us-east-1`。

在你自己的机器上，可以设置 `AWS_PROFILE`，以你在 AWS 命令行工具中已经使用的某个 profile 的身份工作，包括通过 `aws sso login` 登录的 profile：

```ini
AWS_PROFILE=acme-staging
AWS_BUCKET=acme-staging-uploads
```

<a name="read-through-disks"></a>
### 读穿透磁盘

当你把文件从一个磁盘迁移到另一个磁盘时（比如从本地存储迁移到 S3），读穿透磁盘可以让应用在迁移期间保持在线。读取时会先检查主磁盘，主磁盘上没有该文件时再回退到备用磁盘，而写入始终发往主磁盘：

```go
cfg.Filesystems.Disks["uploads"] = config.ReadThroughDisk{Primary: "s3", Fallback: "local"}
```

默认情况下，当读取操作在备用磁盘上找到文件时，Laravel 会把该文件复制到主磁盘，这样以后的读取就能在主磁盘上找到它。如果复制失败，Laravel 会记录这次失败，而读取仍然成功，除非你把 `Promotion` 设置为 `config.PromoteRequired`。要让文件保留在备用磁盘上，请把 `Promotion` 设置为 `config.PromoteNever`。

删除文件会把它从两个磁盘上都移除，因此过期的副本不会从备用磁盘上重新出现。

<a name="obtaining-disk-instances"></a>
## 获取磁盘实例

`storage` 包的函数作用于默认磁盘。每个函数的第一个参数都是上下文，在处理器中传入请求即可。例如，下面这个处理器把一份 CSV 报表写入默认磁盘：

```go
package reports

import (
	"go.laravel.com/storage"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	err := storage.Put(r, "reports/monthly.csv", []byte("name,total\nTaylor,42\n"))
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

要指定某个磁盘，请把它的名称传给 `storage.Use`，它会返回一个磁盘，包里的每个函数在这个磁盘上都有对应的方法。如果配置中没有该名称的磁盘，调用会 panic：

```go
err := storage.Use("s3").Put(r, "reports/monthly.csv", []byte("name,total\nTaylor,42\n"))
```

存储函数在应用运行的任何地方都可以使用，包括处理器、[控制台命令](/go/docs/console)和[队列任务（job）](/go/docs/queues)。在处理器之外，传入你收到的 `ctx`。路径相对于磁盘的根目录，因此 `local` 磁盘上的 `reports/monthly.csv` 对应 `storage/app/private/reports/monthly.csv`。以 `/` 开头或包含 `..` 段的路径会失败，返回的错误与 `fs.ErrInvalid` 匹配。

有少数函数接收的是磁盘而不是磁盘名称，比如 `web.DiskDownload`。传入 `storage.From(r)` 表示默认磁盘，传入 `storage.Use("public")` 表示具名磁盘。

<a name="on-demand-disks"></a>
### 按需磁盘

当你需要一个没有在配置中定义的磁盘时（例如传给控制台命令的某个目录），可以用 `storage.Build` 构建一个：

```go
import (
	"go.laravel.com/config"
	"go.laravel.com/storage"
)

imports, err := storage.Build(ctx, config.LocalDisk{Root: "/var/imports"})
if err != nil {
	return err
}

orders, err := imports.Get(ctx, "orders.csv")
```

Laravel 不会对外提供构建出来的本地磁盘，因此它没有挂载路径，也无法生成 URL，不过仍然可以发送[下载](#downloading-files)。构建出来的 S3 或 Laravel Cloud 磁盘则照常生成公开 URL 和临时 URL。

<a name="retrieving-files"></a>
## 读取文件

使用 `storage.Get` 读取文件的字节内容，或使用 `storage.JSON` 把 JSON 文件解码为你在方括号中指定的类型，比如一个设置结构体：

```go
import "go.laravel.com/storage"

type Settings struct {
	Theme         string `json:"theme"`
	Notifications bool   `json:"notifications"`
}

contents, err := storage.Get(r, "reports/monthly.csv")

settings, err := storage.JSON[Settings](r, "settings.json")
```

由于 `Get` 和 `JSON` 会把整个文件读入内存，它们会拒绝大于 8 MiB 的文件，并返回与 `storage.ErrTooLarge` 匹配的错误。对于更大的文件，可以用 `GetWithLimit` 提高上限，或者用 `ReadStream` 打开文件并边读边处理。`ReadStream` 返回的 `*storage.File` 是一个 `io.ReadSeekCloser`，因此你可以把它传给任何读取 `io.Reader` 的代码，比如 `csv.NewReader`。用完后请关闭文件：

```go
contents, err := storage.GetWithLimit(ctx, "exports/orders.csv", 32<<20)

file, err := storage.ReadStream(ctx, "exports/orders.csv")
if err != nil {
	return err
}
defer file.Close()

orders := csv.NewReader(file)

// 读取每个订单...
```

使用 `storage.Exists` 或 `storage.Missing` 检查文件是否存在：

```go
exists, err := storage.Exists(r, "reports/monthly.csv")
```

读取不存在的文件会失败，返回的错误与 `fs.ErrNotExist` 匹配。在处理器中用 `web.Fail` 返回该错误会产生 `500` 响应，因为内部文件缺失通常意味着存在 bug。如果文件是由请求指定的，则应改为返回 `404`：

```go
package reports

import (
	"errors"
	"io/fs"
	"net/http"

	"go.laravel.com/storage"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	contents, err := storage.Get(r, "reports/"+r.PathValue("name"))
	if errors.Is(err, fs.ErrNotExist) {
		return web.Abort(http.StatusNotFound)
	}
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(string(contents))
}
```

<a name="downloading-files"></a>
### 下载文件

在处理器中返回 `web.DiskDownload`，可以提示浏览器保存文件。浏览器会用你传入的名称保存文件，传入 `""` 时则使用路径中的文件名。如果想让文件直接在浏览器中显示（比如 PDF 或图片），请返回 `web.DiskFile`。文件不存在时，两者都会返回 `404`：

```go
package invoices

import (
	"go.laravel.com/storage"
	"go.laravel.com/web"
)

func Download(r *web.Request) *web.Response {
	// 验证用户是否有权查看这张发票...

	path := "invoices/" + r.PathValue("invoice") + ".pdf"

	return web.DiskDownload(storage.From(r), path, "Invoice.pdf")
}
```

由于下载会经过你的处理器，你可以对每个请求进行授权。对于发票这类私有文件，请使用 `web.DiskDownload`，而不是暴露一个公开 URL。

<a name="file-urls"></a>
### 文件 URL

调用 `URL` 可以获取文件的公开 URL，适用于 `public` 磁盘、设置了 `Public` 的本地磁盘、公开的 Laravel Cloud 存储桶或 S3 磁盘：

```go
link, err := storage.Use("public").URL(r, "avatars/1.png")
```

在 `public` 磁盘上，它返回 `https://example.com/storage/avatars/1.png`。在公开的 Laravel Cloud 存储桶上，它返回该存储桶公开域名上的 URL。在 S3 磁盘上，如果你设置了 `AWS_URL` 就使用它，否则使用存储桶自身的 URL。

<a name="temporary-urls"></a>
### 临时 URL

要为私有文件授予有时间限制的访问权限，可以生成一个签名的临时 URL：

```go
link, err := storage.TemporaryURL(r, "invoices/1.pdf", 5*time.Minute)
```

在本地磁盘上，Laravel 使用应用密钥为 URL 签名，并通过磁盘的[挂载路径](#the-public-disk)提供文件。在 S3 和 Laravel Cloud 上，签名 URL 会让浏览器直接访问你的存储桶。

你还可以让浏览器把文件直接上传到磁盘，这样在 S3 或 Laravel Cloud 上，视频这类大文件就不必经过你的应用。`TemporaryUploadURL` 返回签名 URL，以及浏览器必须发送的 HTTP 方法和请求头：

```go
upload, err := storage.TemporaryUploadURL(r, "incoming/video.mp4", 5*time.Minute)
if err != nil {
	return web.Fail(err)
}

return web.JSON(map[string]any{
	"url":     upload.URL,
	"method":  upload.Method,
	"headers": upload.Header,
})
```

<a name="file-metadata"></a>
### 文件元数据

使用 `Size`、`LastModified` 和 `MimeType` 读取文件的某一项信息，或使用 `Stat` 一次调用读取全部三项。`Stat` 返回一个 `storage.Metadata`，包含 `Size`、`ContentType` 和 `LastModified` 字段：

```go
size, err := storage.Size(r, "reports/monthly.csv")
modified, err := storage.LastModified(r, "reports/monthly.csv")
mimeType, err := storage.MimeType(r, "reports/monthly.csv")

metadata, err := storage.Stat(r, "reports/monthly.csv")
```

由于 MIME 类型来自文件名或存储服务，而不是文件的字节内容，请不要依赖 `MimeType` 做安全检查。

<a name="storing-files"></a>
## 存储文件

使用 `storage.Put` 写入文件，它会替换该路径上已有的文件。例如，下面的代码存储了一份 CSV 报表，以及一个用 [HTTP 客户端](/go/docs/http-client)获取的头像，响应的 `Body` 中保存着头像的字节内容：

```go
import (
	"go.laravel.com/httpclient"
	"go.laravel.com/storage"
)

err := storage.Put(r, "reports/monthly.csv", []byte("name,total\nTaylor,42\n"))

avatar, err := httpclient.EnsureSuccessful().Get(r, "https://example.com/avatars/taylor.png")
if err != nil {
	return web.Fail(err)
}

err = storage.Put(r, "avatars/1.png", avatar.Body)
```

<a name="streaming-large-files"></a>
### 流式处理大文件

`Put` 会把整个文件保存在内存中。对于视频或数据库导出这类大文件，请使用 `WriteStream`，它会在 `io.Reader` 的内容到达时就把它们写入存储。例如，下面这个来自导入命令的函数把合作伙伴的导出文件[流式传输](/go/docs/http-client#streaming-responses)到 S3：

```go
package commands

import (
	"context"
	"net/http"

	"go.laravel.com/httpclient"
	"go.laravel.com/storage"
)

func importOrders(ctx context.Context) error {
	export, err := httpclient.EnsureSuccessful().
		Stream(ctx, http.MethodGet, "https://partner.example.com/exports/orders.csv")
	if err != nil {
		return err
	}
	defer export.Body.Close()

	return storage.Use("s3").WriteStream(ctx, "exports/orders.csv", export.Body)
}
```

要从存储中流式读出文件，请用 [`ReadStream`](#retrieving-files) 打开它。它返回的文件是一个 `io.Reader`，因此你可以把它直接传给另一个磁盘的 `WriteStream`。

<a name="copying-and-moving-files"></a>
### 复制与移动文件

使用 `Copy` 和 `Move` 在同一个磁盘内复制或移动文件，或使用 `CopyToDisk` 和 `MoveToDisk` 把文件转移到另一个磁盘。`CopyToDisk` 和 `MoveToDisk` 的最后一个参数是目标磁盘上的路径，传入 `""` 则保持相同路径：

```go
err := storage.Copy(r, "reports/annual.pdf", "archive/annual.pdf")

local := storage.Use("local")
s3 := storage.Use("s3")

err = local.CopyToDisk(r, "reports/annual.pdf", s3, "")

err = local.MoveToDisk(r, "reports/annual.pdf", s3, "archive/annual.pdf")
```

把文件移动到另一个磁盘时，会先复制文件，只有复制成功后才删除原文件。

<a name="file-uploads"></a>
### 文件上传

头像、文档等用户上传的文件会以 `*web.Upload` 字段的形式出现在[已验证的结构体](/go/docs/validation#files)上。调用 `Store` 并传入磁盘和目录，即可用随机生成的名称保存文件，其扩展名与文件内容相符。`Store` 返回存储后的路径，方便你把它保存到数据库中：

```go
package avatars

import (
	"go.laravel.com/storage"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type UpdateAvatar struct {
	Avatar *web.Upload `json:"avatar"`
}

func (f *UpdateAvatar) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Avatar, rule.Required, rule.Image, rule.Max(2048)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateAvatar]()
	if err != nil {
		return web.Fail(err)
	}

	path, err := form.Avatar.Store(r, storage.Use("public"), "avatars")
	if err != nil {
		return web.Fail(err)
	}

	// 把路径保存到用户上...

	return web.Back()
}
```

要把文件存储到默认磁盘，请传入 `storage.From(r)`。要自行指定文件名，请使用 `StoreAs`。例如，下面这个处理器位于一个要求用户已登录的路由上，它用用户的 ID 为每个头像命名：

```go
import (
	"fmt"

	"go.laravel.com/storage"
	"go.laravel.com/web"

	"app/models"
)

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateAvatar]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	name := fmt.Sprintf("%d.%s", user.ID, form.Avatar.Extension())

	if _, err := form.Avatar.StoreAs(r, storage.Use("public"), "avatars", name); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`Extension` 检查的是文件的字节内容，而不是客户端发送的名称，因此只要 `Image` 规则通过，它返回的就一定是 `png` 或 `jpg` 这样的图片扩展名。

切勿把上传文件的 `Name` 传给 `StoreAs`，因为这个值由用户控制，可能会覆盖其他用户的文件。要进一步了解如何检查上传的文件，请查阅请求指南中关于[文件](/go/docs/requests#files)的部分。

<a name="deleting-files"></a>
## 删除文件

使用 `storage.Delete` 删除文件。删除不存在的路径会成功，不会报错：

```go
err := storage.Delete(r, "avatars/1.png")
```

<a name="directories"></a>
## 目录

使用 `Files` 列出目录中的文件，使用 `AllFiles` 则会把嵌套子目录中的文件也包含进来。类似地，`Directories` 和 `AllDirectories` 分别列出子目录和嵌套的子目录。它们都返回一个由路径和错误组成的迭代器，供你用 range 遍历：

```go
for path, err := range storage.Files(r, "reports") {
	if err != nil {
		return web.Fail(err)
	}

	// 使用该路径...
}
```

使用 `MakeDirectory` 创建目录以及所有缺失的父目录，使用 `DirectoryExists` 检查目录是否存在。使用 `DeleteDirectory` 删除目录及其全部内容：

```go
err := storage.MakeDirectory(r, "reports/2026")

exists, err := storage.DirectoryExists(r, "reports/2026")

err = storage.DeleteDirectory(r, "reports/2025")
```

<a name="testing"></a>
## 测试

构建测试的客户端时，把要模拟磁盘传给 `laraveltest.FakeDisk`，Laravel 会在测试期间把每个磁盘（包括 `s3`）替换为一个隔离的、空的临时目录。不带名称的 `laraveltest.FakeDisk()` 会模拟默认磁盘。之后，`client.Disk` 会返回带有文件断言的磁盘：

```go
package feature_test

import (
	"fmt"
	"os"
	"testing"

	"go.laravel.com/laraveltest"
	"go.laravel.com/webtest"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanUploadAnAvatar(t *testing.T) {
	client := tests.New(t, laraveltest.FakeDisk("public"))
	user := client.Create(factories.User)

	avatar, err := os.ReadFile("testdata/avatar.png")
	if err != nil {
		t.Fatal(err)
	}

	client.ActingAs(&user).Upload("/avatar", nil, webtest.File{
		Field:   "avatar",
		Name:    "avatar.png",
		Content: avatar,
	})

	client.Disk("public").AssertExists(fmt.Sprintf("avatars/%d.png", user.ID))
}
```

fake 磁盘还提供 `AssertMissing` 和 `AssertContents`，用于检查文件不存在或文件内容完全一致。fake 磁盘会保留它的挂载路径，因此它的 URL 仍然可用，而模拟的 S3 磁盘会在 `/<name>` 下提供其文件。每个测试的模拟磁盘都是一个独立的目录，因此同时运行的测试之间绝不会共享文件。要进一步了解如何在测试中发送文件，请查阅测试指南中关于[上传文件](/go/docs/testing#uploading-files)的部分。
