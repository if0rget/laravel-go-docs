# 资源打包（Vite）

- [简介](#introduction)
- [运行 Vite](#running-vite)
- [加载脚本与样式](#loading-your-scripts-and-styles)
- [处理静态资源](#processing-static-assets)
    - [在 JavaScript 和 CSS 中](#in-javascript-and-css)
    - [在视图中](#in-views)
- [环境变量](#environment-variables)
- [内容安全策略](#content-security-policy)
    - [子资源完整性](#subresource-integrity)
- [测试中的 Vite](#vite-in-tests)

<a name="introduction"></a>
## 简介

[Vite](https://vite.dev) 是一个前端构建工具。浏览器无法直接运行你编写的 TypeScript、JSX 或 Tailwind CSS，所以需要有工具把你的源文件转换成普通的 JavaScript 和 CSS。在你开发期间，Vite 会即时完成这项转换，并在你保存时更新已打开的页面。对于生产环境，Vite 会把你的资源打包成文件名随内容变化而变化的文件，这样访客的浏览器就永远不会留着一份过期的副本。

[新应用](/go/docs/installation)已经为 React、TypeScript、Tailwind CSS 和 [Inertia](/go/docs/inertia) 配置好了 Vite。你的脚本位于 `resources/js`，样式位于 `resources/css`，而 `vite.config.ts` 负责配置 Laravel 的 Vite 插件。Laravel 会读取 Vite 的构建产物，所以你的视图无需任何改动，就能在开发环境和生产环境中加载正确的文件。

<a name="running-vite"></a>
## 运行 Vite

在开发应用期间，请运行 `laravel dev`。它会在启动应用的同时启动 Vite 的开发服务器，Vite 会监视 `resources` 目录，所以你对脚本和样式的修改会立即出现在浏览器中。当你保存视图，或者应用带着新代码重启时，Laravel 也会刷新页面。要了解更多，请查阅安装指南中关于[运行应用](/go/docs/installation#running-the-application)的章节。如果你更想单独运行 Vite，请运行 `npm run dev:vite`。

在部署之前，请为生产环境构建你的资源：

```shell
npm run build
```

Vite 会把构建产物写入 `public/build`。构建产物中包含一份清单（manifest），它把每个源文件（比如 `resources/js/app.tsx`）映射到带版本标识的副本，Laravel 在视图加载资源时会读取这份清单。在[调试模式](/go/docs/errors#debug-mode)之外，Laravel 只读取一次清单，所以重新构建之后请重启应用。

<a name="loading-your-scripts-and-styles"></a>
## 加载脚本与样式

Vite 从入口文件开始构建你的资源，入口文件就是你的页面直接加载的那些文件。每个入口文件再导入其余的脚本和样式。新应用有两个入口文件，列在 `vite.config.ts` 中插件的 `input` 选项里：

```ts
laravel({
    input: ['resources/css/app.css', 'resources/js/app.tsx'],
}),
```

要在页面上加载入口文件，请在布局的 `<head>` 中调用 `vite`。当开发服务器在运行时，`vite` 会写出指向该服务器的 `<script>` 和 `<link>` 标签。否则，这些标签会指向你的构建产物，并且包含每个脚本导入的 CSS：

```html
<!-- resources/views/layout.html -->

<!DOCTYPE html>
<html lang="en">
    <head>
        {{head}}
        {{viteReactRefresh}}
        {{vite "resources/css/app.css" "resources/js/app.tsx"}}
    </head>
    <body>
        {{block "content" .}}{{end}}
    </body>
</html>
```

`viteReactRefresh` 会开启 React Fast Refresh，它能就地更新组件而不丢失组件的状态。它只在开发服务器运行时才写出脚本，并且必须放在 `vite` 之前。如果你不使用 React，请省略它。如果你的应用使用 Inertia，它的[根视图](/go/docs/inertia#the-root-view)也是用这两个辅助函数加载你的脚本的。

> [!NOTE]
> 在你运行 `npm run build` 或启动开发服务器之前，`vite` 会写出一条 HTML 注释来代替这些标签，并记录一条警告日志。如果某个页面显示出来没有任何样式，请检查你是否已经构建了资源。

<a name="processing-static-assets"></a>
## 处理静态资源

你的图片和字体也会不时变化，而带版本标识的文件名可以让浏览器永久缓存每一个版本。凡是你的脚本、样式或视图通过 Vite 引用的文件，Vite 都会为其添加版本标识。位于 `public` 中、你通过绝对路径链接的文件（比如 `/favicon.ico`）会绕过 Vite，由 Laravel 原样提供。

<a name="in-javascript-and-css"></a>
### 在 JavaScript 和 CSS 中

当你在脚本中导入图片，或者在 CSS 中通过相对路径引用图片时，Vite 会把一份带版本标识的副本放进构建产物。例如，某个页面组件可以从 `resources/images` 导入 Laravel 的 logo：

```tsx
import laravel from '../../images/laravel.svg';

export default function Welcome() {
    return <img src={laravel} alt="Laravel" />;
}
```

相对路径以包含它的文件为起点，所以 `resources/js/pages` 中某个文件里的 `../../images` 指向 `resources/images`。

<a name="in-views"></a>
### 在视图中

你的视图可能也需要带版本标识的文件，比如布局中的 logo。视图无法像脚本那样导入文件，所以请用插件的 `assets` 选项告诉 Vite 你的视图使用了哪些文件：

```ts
laravel({
    input: ['resources/css/app.css', 'resources/js/app.tsx'],
    assets: ['resources/images/**', 'resources/fonts/**'],
}),
```

下一次 `npm run build` 就会为这些文件添加版本标识。在视图中，给 `viteAsset` 传入文件在应用中的路径，它会返回该文件的 URL：

```html
<img src="{{viteAsset "resources/images/logo.png"}}" alt="Acme">
```

当开发服务器在运行时，`viteAsset` 返回的是该文件在开发服务器上的 URL。如果构建产物中没有这个文件，比如它不在 `assets` 的范围内，或者是你在上次构建之后才添加的，渲染就会失败，并给出指明该文件的错误。`viteAsset` 不需要请求，所以它在[邮件视图](/go/docs/mail#mail-views)和任务渲染的视图中同样可用。

<a name="environment-variables"></a>
## 环境变量

你的脚本有时需要用到环境中的某项设置，比如错误追踪服务的公钥。Vite 也会读取你的 `.env` 文件，并把名称以 `VITE_` 开头的变量传给你的脚本：

```ini
VITE_SENTRY_DSN=https://4f2a9c1b@o1.ingest.sentry.io/7
```

你的脚本从 `import.meta.env` 读取每个变量：

```ts
const dsn = import.meta.env.VITE_SENTRY_DSN;
```

> [!WARNING]
> 每个 `VITE_` 变量最终都会出现在浏览器下载的 JavaScript 中，所以绝不要把密钥等机密信息放进去。

<a name="content-security-policy"></a>
## 内容安全策略

[内容安全策略（Content Security Policy）](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)告诉浏览器页面可以运行哪些脚本。例如，如果攻击者把一个 `<script>` 标签塞进了评论或个人资料中，浏览器会拒绝运行它。严格的策略只允许带有本次响应 nonce 的标签，nonce 是一个随每次请求变化的随机值。

要给每个请求一个 nonce，请编写一个中间件：用 `crypto/rand` 的 `rand.Text` 生成 nonce，把它传给 `vite.WithCSPNonce`，并在响应的 `Content-Security-Policy` 响应头中放行同一个 nonce：

```go
package security

import (
	"crypto/rand"

	"go.laravel.com/vite"
	"go.laravel.com/web"
)

// ContentSecurityPolicy 让每个页面只运行带有
// 当前请求 nonce 的脚本。
type ContentSecurityPolicy struct{}

func (ContentSecurityPolicy) Handle(r *web.Request, next web.Next) *web.Response {
	nonce := rand.Text()

	res := next(r.WithContext(vite.WithCSPNonce(r.Context(), nonce)))

	return res.WithHeader(
		"Content-Security-Policy",
		"script-src 'nonce-"+nonce+"' 'strict-dynamic'; object-src 'none'; base-uri 'none'",
	)
}
```

然后在 `bootstrap/app.go` 的 `Middleware` 选项中，把 `security.ContentSecurityPolicy` 添加到你的[全局中间件](/go/docs/middleware#global-middleware)：

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Global.Append(security.ContentSecurityPolicy{})
},
```

现在 `vite` 和 `viteReactRefresh` 写出的标签都带有 nonce，例如 `<script type="module" src="/build/assets/app-4f2a.js" nonce="...">`，所以你的页面和 Inertia 根视图可以继续加载它们的脚本。有了 `'strict-dynamic'`，浏览器也会运行你的入口文件所导入的脚本。

你在视图中编写的脚本同样需要 nonce，比如布局中在页面绘制之前应用访客深色主题的脚本。在任何视图中，`cspNonce` 都会返回当前请求的 nonce：

```html
<script nonce="{{cspNonce}}">
    document.documentElement.classList.toggle('dark', localStorage.theme === 'dark');
</script>
```

在处理器或中间件中，`vite.CSPNonce(r)` 返回同一个 nonce。

<a name="subresource-integrity"></a>
### 子资源完整性

[子资源完整性（Subresource Integrity）](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity)让浏览器检查它加载的每个脚本和样式表是否就是你的构建所生成的文件。如果有人篡改了服务器上的文件副本，或者在文件传往浏览器的途中篡改了它，浏览器会拒绝运行它。Vite 的清单中不包含浏览器用来校验的哈希值，但 `vite-plugin-manifest-sri` 插件可以把它们加进去。安装该插件：

```shell
npm install --save-dev vite-plugin-manifest-sri
```

然后把该插件添加到 `vite.config.ts`：

```ts
import manifestSRI from 'vite-plugin-manifest-sri';

export default defineConfig({
    plugins: [
        laravel({
            // ...
        }),
        manifestSRI(),
    ],
});
```

在你下一次 `npm run build` 之后，`vite` 写出的每个标签都会带上对应文件的 `integrity` 属性，例如 `<script type="module" src="/build/assets/app-4f2a.js" integrity="sha384-...">`。当开发服务器在运行时，这些标签没有 `integrity` 属性，因为服务器上的文件会随着你的保存而变化。

<a name="vite-in-tests"></a>
## 测试中的 Vite

你的测试不需要资源的构建产物。没有构建产物时，`vite` 会写出它的 HTML 注释，`viteAsset` 会返回空 URL，所以你的页面仍然可以渲染，你的断言仍然能看到页面内容。出现这种情况时，这两个辅助函数都会记录一条警告日志。

如果你已经构建了资源，这些辅助函数的行为就和在生产环境中一样。所以当页面中 `viteAsset` 的路径不在构建产物中时，该页面在测试中同样会渲染失败，这样就能赶在访客看到破损的图片之前发现路径中的拼写错误。
