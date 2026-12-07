# Laravel for Go 中文文档

[Laravel for Go](https://laravel.com/go/docs) 官方文档的简体中文翻译，非官方项目。

> [!WARNING]
> Laravel for Go 目前处于 beta（测试版）阶段，官方文档仍在频繁变动。译文可能落后于原文，如有出入请以[官方英文文档](https://laravel.com/go/docs)为准。

## 开始阅读

从目录页进入：[0.x/documentation.md](0.x/documentation.md)

常用入口：

- [安装](0.x/installation.md)
- [目录结构](0.x/structure.md)
- [路由](0.x/routing.md)
- [数据库](0.x/database.md)
- [测试](0.x/testing.md)

## 版本

| 目录 | 对应版本 | 译文基于的原文 |
|---|---|---|
| [`0.x/`](0.x/documentation.md) | Laravel for Go 0.x | 2026-12-07 的官方文档 |

## 仓库结构

```text
0.x/                 0.x 版本的译文，文件名与官方文档的页面地址一致
  documentation.md   目录页
  installation.md    对应 https://laravel.com/go/docs/installation
  ...
GLOSSARY.md          术语表
```

每个页面的英文原文可以在页面地址后加 `.md` 获取，例如 <https://laravel.com/go/docs/routing.md>。

## 翻译约定

完整的术语和约定见[术语表](GLOSSARY.md)，要点如下：

- 代码块、行内代码、链接地址和 `<a name="...">` 锚点原样保留，代码块里只翻译注释。
- 字符串字面量和框架实际输出的英文消息保留英文。
- 中文与英文、数字、行内代码之间加一个半角空格，正文使用全角标点。
- 译文与原文保持相同的行数和段落结构，方便逐行对照和跟进原文更新。
- 页面之间的链接沿用官方的 `/go/docs/...` 路径，在 GitHub 上直接点击不会跳到本仓库的对应文件，请从目录页进入。

## 参与贡献

欢迎提交 Issue 或 Pull Request 指出错译、漏译和术语不一致的地方。

- 修改译文前请先查阅[术语表](GLOSSARY.md)；需要新增或调整术语时，请一并更新术语表。
- 跟进原文更新时，请只改动原文变化的部分，并保持锚点和链接不变。

## 说明

本仓库的译文为机器翻译后经结构校验的版本，尚未逐页人工审校。

## 许可证

译文以 [MIT 许可证](LICENSE.md)发布，与 [Laravel for Go 框架](https://github.com/laravel/go)保持一致。文档原文版权归 Laravel Holdings Inc. 所有。
