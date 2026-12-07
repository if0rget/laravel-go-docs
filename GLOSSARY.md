# 术语表

Laravel for Go 文档简体中文翻译的统一译法。新增或修订译文时以本表为准。

## 通用约定

- 代码块、行内代码、链接地址、锚点原样保留，代码块里只翻译注释。
- 字符串字面量、框架实际输出的英文消息、第三方界面上的按钮文字保留英文。
- 中文与英文、数字、行内代码之间加一个半角空格；正文使用全角标点。
- "you" 译为"你"。
- 产品与专有名词保留英文：Laravel、Laravel Cloud、Laravel CLI、Go、Inertia、Vite、React、Vue、Svelte、Redis、PostgreSQL、MySQL、SQLite、Slack、WebSocket、OpenTelemetry、Node.js、Git。

## 保留英文不译

fake（名词）、mailer、mailable、worker、goroutine、channel（Go 语言）、span、Gate、Lottery、Session、Cookie、prop / props、tick、slug、webhook、panic、upsert、blueprint、facet、nonce、socket ID、hook（仅指 React / Vue 的 hook）、handler（仅指 `slog.Handler`）。

## 框架核心

| English | 中文 | 说明 |
|---|---|---|
| application | 应用 | |
| handler | 处理器 | 指 HTTP 处理器；`slog.Handler` 保留 handler |
| error handler | 错误处理程序 | 与"处理器"区分 |
| middleware | 中间件 | |
| route / routing | 路由 | |
| fallback route | 回退路由 | |
| health route | 健康检查路由 | |
| method spoofing | 方法伪造 | |
| request / response | 请求 / 响应 | |
| request body / response body | 请求体 / 响应体 | |
| header | 请求头 / 响应头 | 按语境二选一 |
| context | 上下文 | |
| service | 服务 | |
| request lifecycle | 请求生命周期 | |
| configuration | 配置 | |
| environment variable | 环境变量 | |
| deployment | 部署 | |
| staging | 预发布环境 | |
| dashboard | 控制面板 / 仪表盘 | Laravel Cloud 的后台译"控制面板"；应用里的页面译"仪表盘" |
| driver | 驱动 | |
| hook | 钩子 | 框架的钩子；前端的 hook 保留英文 |
| helper | 辅助函数 | |
| callback / closure | 回调 / 闭包 | |
| payload | 载荷 | |
| scope | 作用域 | |
| report（错误）| 上报 | |
| background work | 后台工作 | 与 task、job 的"任务"区分 |
| AI agent | AI 智能体 | cloud agent 译"云端智能体" |
| provider | 服务商 / 提供商 | 邮件、短信、支付等第三方服务译"服务商"；OAuth 与嵌入向量译"提供商" |
| struct / interface / method / function / field | 结构体 / 接口 / 方法 / 函数 / 字段 | |
| deprecated | 已弃用 | |
| beta | beta（测试版）| |

## 请求与前端

| English | 中文 | 说明 |
|---|---|---|
| validation / validator / rule | 验证 / 验证器 / 规则 | |
| error bag | 错误包 | named error bag 译"命名错误包" |
| flash / flash data | 闪存 / 闪存数据 | |
| old input | 旧输入 | |
| CSRF protection | CSRF 保护 | |
| token | 令牌 | AI 语境的 token 保留英文 |
| error handling | 错误处理 | |
| logging / log channel | 日志 / 日志通道 | |
| tracing / trace | 链路追踪 / 链路 | |
| view / template | 视图 / 模板 | |
| layout | 布局 | Go 时间格式的 layout 首次出现写"布局（layout）" |
| head metadata | Head 元数据 | |
| asset bundling | 资源打包 | |
| assets | 静态资源 | |
| partial reload | 局部重载 | |
| deferred / lazy / live props | 延迟 / 惰性 / 实时 prop | |

## 任务、队列与并发

| English | 中文 | 说明 |
|---|---|---|
| task | 任务 | |
| job | 任务（job）| 每页首次出现带括注；与 task 同段出现、容易混淆时直接保留 job |
| queued job / listener / notification | 队列任务 / 队列监听器 / 队列通知 | |
| scheduled task | 调度任务 | |
| task scheduling | 任务调度 | |
| queue | 队列 | |
| dispatch | 分发 | |
| job chain / job batch | 任务链 / 任务批次 | |
| release / attempt / reserve / lease | 释放 / 尝试 / 预留 / 租约 | |
| debounce | 防抖 | |
| concurrency | 并发 | |
| process | 进程 | |
| workflow / run | 工作流 / 运行 | |
| rate limiting / rate limiter | 限流 / 限流器 | |
| event / listener | 事件 / 监听器 | |
| console / command | 控制台 / 命令 | |
| feature flag | 功能开关 | |
| cache / cache store | 缓存 / 缓存存储 | |
| atomic lock | 原子锁 | |
| file storage / disk / bucket | 文件存储 / 磁盘 / 存储桶 | |
| HTTP client | HTTP 客户端 | |
| package | 包 | package development 译"包开发" |

## 广播与通信

| English | 中文 | 说明 |
|---|---|---|
| broadcasting | 广播 | |
| channel（广播、Slack、Redis）| 频道 | presence channel 译"presence 频道" |
| channel（通知）| 渠道 | notification channel 译"通知渠道" |
| private / public channel | 私有 / 公共频道 | |
| mail | 邮件 | |
| transport（邮件）| 传输器 | HTTP 客户端与 Inertia 的 transport 译"传输层" |
| notification / notifiable | 通知 / 可通知对象 | |
| SMS | 短信 | |

## 数据库与模型

| English | 中文 | 说明 |
|---|---|---|
| database / connection | 数据库 / 连接 | |
| read replica / primary | 只读副本 / 主库 | |
| query builder | 查询构造器 | |
| raw SQL / raw expression | 原生 SQL / 原生表达式 | |
| pagination / paginator | 分页 / 分页器 | cursor pagination 译"游标分页" |
| schema builder | Schema 构造器 | |
| migration | 迁移 | |
| seeding / seeder | 数据填充 / 填充器（seeder）| |
| model / relationship | 模型 / 关联 | |
| eager loading / lazy loading | 预加载 / 懒加载 | |
| join table | 中间表 | |
| polymorphic | 多态 | |
| attach / detach / sync / toggle | 附加 / 分离 / 同步 / 切换 | |
| factory | 工厂 | |
| search | 搜索 | |
| embedding | 嵌入向量 | |

## 安全

| English | 中文 | 说明 |
|---|---|---|
| authentication / authorization | 认证 / 授权 | |
| guard / policy | 守卫（guard）/ 策略（policy）| |
| ability | 能力 | |
| guest | 访客 | |
| email verification | 邮箱验证 | |
| encryption / hashing | 加密 / 哈希 | |
| resetting passwords | 重置密码 | |
| social login | 社交登录 | |

## 测试

| English | 中文 | 说明 |
|---|---|---|
| testing / assertion | 测试 / 断言 | |
| fake（名词）| fake | 如"队列 fake""邮件 fake" |
| fake（动词）| 模拟 | 如"模拟队列""模拟响应" |
| time travel | 时间旅行 | 作动词时可写"穿越到" |
