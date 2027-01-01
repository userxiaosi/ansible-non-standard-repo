# Go 社区最佳实践与强共识

本文件只收录 Go 社区广泛共识的语言惯用法与约定，不重复编程基线：[编程基线](../coding/coding-guidelines.md) 仍全面适用；场景专属规则（aws-lambda、pulumi）优先于本文件。标注「项目偏好」的章节为本仓库约定，不属于社区强共识。

## 核心信条（Go Proverbs）

- **Simplicity is consequential / Clear is better than clever**：简单、显式、可读优先于技巧与抽象。
- **Don't communicate by sharing memory; share memory by communicating**：并发优先通过 channel 传递所有权，其次用锁保护小范围共享状态。
- **A little copying is better than a little dependency**：少量复制优于引入第三方依赖，标准库优先。
- **Make the zero value useful**：类型设计让零值可直接可用，减少强制初始化。
- **Gofmt's style is no one's favorite, yet gofmt is everyone's favorite**：格式不争论，交给工具。
- **Errors are values**：错误是普通值，显式处理，不靠 panic 驱动流程。

## 格式化与工具链

- 以 `gofmt` 为准，import 分组交给 `goimports`（标准库 → 第三方 → 本项目）。
- 固定门禁：`gofmt -l .`、`go vet ./...`、`go test -race ./...`，以及核对 `go.mod` / `go.sum` 与代码一致（`go mod tidy -diff`，或执行 `go mod tidy` 后确认无 diff）；`go.mod` / `go.sum` 入库，版本具体可复现。场景规则可追加门禁。
- 使用标准库新特性前确认 `go.mod` 的 `go` 版本支持。

## 惯用法

### 包与命名

- 包名短小、小写、单数，与目录末段一致；避免 `util`、`common`、`helper`、`base` 等无信息量包名；`main` 只做依赖装配与生命周期管理。
- 用 `internal/` 限制可见性；少用 `init()`，避免隐式副作用与初始化顺序依赖。
- 导出类型、函数、字段写 godoc 注释（说明用途与约束，而非复述签名）。

### 错误处理

- `if err != nil` 早返回；在边界包装一次并保留错误链：`fmt.Errorf("load user %q: %w", id, err)`，用 `errors.Is` / `errors.As` 判断，多个独立错误用 `errors.Join`。
- 错误文本小写、无结尾标点；预期错误不用 `panic` / `recover` 处理。

### Context

- `ctx context.Context` 作为首参沿调用链透传，不存入结构体，不用 `context.Background()` / `context.TODO()` 覆盖入参；派生后 `defer cancel()`。
- context 只用于取消、超时与请求作用域数据，不用来传递可选业务参数。

### 接口与类型

- **接受接口、返回具体类型**；接口由调用方定义且尽量小（方法越多，抽象越弱），不为单一实现预先定义接口。
- 区分「未提供」与「显式零值」：用指针、`, ok` 或显式选项表达；避免 typed-nil 接口陷阱。
- 用命名类型表达业务状态与单位，避免裸 `string` / `int` 到处传递。

### 并发

- 每个 goroutine 有明确的退出路径（context 取消或通道关闭），用 `sync.WaitGroup` 或 `golang.org/x/sync/errgroup` 等待；channel 由发送方关闭，禁止向已关闭 channel 发送。
- 无界并发须限流（worker 池或信号量）；并发代码通过 `go test -race ./...` 验证。
- 启动 goroutine 时显式传入循环变量与所需参数，不依赖闭包隐式捕获。

### 测试

- 表驱动测试 + `t.Run`，辅助函数用 `t.Helper()`，清理用 `t.Cleanup()`；优先外部测试包 `package foo_test` 验证公开契约。
- 用 `httptest`、`testing/fstest` 与接口替身隔离外部依赖；`Example*` 兼作可执行文档。

### API 方法签名（项目偏好，AWS SDK for Go v2 风格）

对外 API 操作统一采用以下签名；有输入/输出时按操作名成对定义 `<Operation>Input` / `<Operation>Output`：

```go
func (c *Client) DescribeServices(ctx context.Context, params *DescribeServicesInput, optFns ...func(*Options)) (*DescribeServicesOutput, error)
```

- `ctx` 首位；`params *<Operation>Input` 是固定位置参数，不用 `args`——`args` 留给对象/资源构造参数（如 Pulumi 的 `<Group>Args`），避免与请求参数混淆。
- `optFns ...func(*Options)` 是每次调用的可选功能选项，同一客户端共用 `Options` 类型，不为每个方法各定义一套选项函数。
- `Input` / `Output` 按需定义：无输出则不定义 `Output`；无输入时一般不定义 `Input`，但该操作未来可能增加输入时保留空 `*<Operation>Input`（可传 `nil`），以便后续增字段不破坏调用方兼容。
- 同一客户端所有 API 使用一致的指针接收者（如 `c *Client`）。

### 标准库的 Go 式落地

- 安全敏感随机用 `crypto/rand`；HTML 渲染用 `html/template`；SQL 参数化；外部命令用 `exec.Command` 传独立参数（不拼接命令行字符串、不调用 shell）；不关闭 TLS 校验。
- 结构化日志用 `log/slog` 或场景指定日志库，遵循编程基线的日志与脱敏要求。

## 常见陷阱

- `nil` map 写入会 panic；`nil` 切片与空切片的 JSON 序列化结果不同；含 `sync.Mutex` 的结构体禁止值拷贝。
- 循环内 `defer` 会累积到函数返回才执行；`defer` 参数立即求值，配合命名返回值时易被覆盖。
- slice 共享底层数组可能引发意外修改，必要时用完整切片表达式 `s[:i:i]` 或 `slices.Clone`。
- 带类型的 nil 指针赋给接口后接口值不为 `nil`（typed nil）。

## 参考

- Effective Go：<https://go.dev/doc/effective_go>
- Go Code Review Comments：<https://go.dev/wiki/CodeReviewComments>
- Go Proverbs：<https://go-proverbs.github.io/>
- Errors are values：<https://go.dev/blog/errors-are-values>
- Go Concurrency Patterns: Context：<https://go.dev/blog/context>
- Package names：<https://go.dev/blog/package-names>
