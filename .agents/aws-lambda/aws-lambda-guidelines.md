# AWS Lambda 官方最佳实践（Go）

本文件主体只收录 AWS 官方文档中的 Lambda 与 Go Lambda 最佳实践，仅「项目文档约定」一节为本仓库项目约定（非 AWS 官方要求）；[编程基线](../coding/coding-guidelines.md) 与 [Go 社区最佳实践](../golang/golang-guidelines.md) 仍全面适用。

## 运行时、依赖与部署

- Go 编译为原生二进制，使用仅限操作系统的 `provided` 运行时系列；`go1.x` 托管运行时已弃用，新函数使用 `provided.al2023`（Amazon Linux 2023）。Amazon Linux 2 已于 2026-06-30 停止支持，`provided.al2` 已进入弃用期，不再用于新函数。
- 所有受支持的 Lambda 运行时均支持 `arm64`（AWS Graviton）与 `x86_64`；按性能与成本实测选择架构。跟踪运行时弃用时间表、Health Dashboard 与 Trusted Advisor，在弃用前迁移。
- 二进制必须包含 `github.com/aws/aws-lambda-go/lambda`（实现 Runtime API 与 Go 编程模型）；访问 AWS 服务使用 **AWS SDK for Go v2**（v1 已于 2025-07-31 停止支持）。
- `.zip` 部署：可执行文件必须命名为 `bootstrap` 且位于归档根目录；使用可选构建标签 `lambda.norpc` 排除旧版 `go1.x` 所需的 RPC 组件以减小包体；`CGO_ENABLED=0` 可避免依赖目标环境的 `libc` 版本；随包上传项目 `docs/` 文档（见「项目文档约定」）：

```bash
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -tags lambda.norpc -o bootstrap .
zip -r function.zip bootstrap docs
```

- 容器镜像部署：多阶段构建，最终镜像基于 `public.ecr.aws/lambda/provided:al2023`，`ENTRYPOINT` 指向二进制；`docker buildx build --provenance=false --platform linux/arm64` 保证镜像与 Lambda 执行环境兼容。Lambda 会自动定义具备最小权限的默认 Linux 用户，无需在 Dockerfile 中指定 `USER`。
- 最小化部署包至运行时必需内容，减少调用前下载与解压耗时。**Go/Rust 官方不建议使用 Lambda 层**：依赖应编入单一可执行文件，放到层中会迫使初始化阶段额外加载，增加冷启动时间。
- 使用函数版本（version）与别名（alias）进行安全发布与回滚；删除不再使用的函数。

## 代码与执行环境复用

- 分离 Lambda handler 与核心业务逻辑，便于单元测试；最小化依赖复杂度，优先选择启动时加载快的简单框架。
- Go handler 合法签名：必须是函数，0–2 个参数（若有 2 个，首参必须实现 `context.Context`），0–2 个返回值（单返回值必须实现 `error`；双返回值第二个必须实现 `error`）；`TIn` / `TOut` 需与 `encoding/json` 兼容。
- 利用执行环境复用：在 handler 之外初始化 SDK 客户端与数据库连接（包级变量或 `init()`），在 `/tmp` 缓存静态资产；使用 keep-alive 维持持久连接，Lambda 会清理空闲连接，复用前须检测并重建失效连接。初始化阶段无入参 `ctx`，仅此处可用 `context.TODO()` 加载 SDK 配置；实际服务调用必须传入 handler 的 `ctx`。
- 不得用执行环境存储用户数据、事件或其他有安全影响的信息以防跨调用泄露；`/tmp` 仅作可重建的临时缓存，不依赖执行环境持久状态。
- 用环境变量传递运行参数（如 S3 桶名），不硬编码。键以字母开头、至少 2 个字符，仅含字母数字与下划线，总大小不超过 4 KB，且不可覆盖 Lambda 保留变量；值为字面量，不做展开。
- **编写幂等代码**：事件源映射保证至少一次投递，重复事件需校验并安全处理。避免递归调用（函数直接或间接调用自身），失控时立即将保留并发设为 `0` 止血。不使用未文档化的非公开 API。

## 配置、并发与事件源

- 内存与 CPU 按比例增长：结合 CloudWatch `REPORT` 中的 `Max Memory Used` 与开源 **AWS Lambda Power Tuning** 确定最优内存；通过负载测试确定超时，并评估下游依赖能否承受 Lambda 的扩缩容。
- 使用 SQS 作为事件源时，函数预期执行时间不得超过队列的 Visibility Timeout，否则 `CreateFunction` 会失败、`UpdateFunctionConfiguration` 可能引发重复调用。
- 关注上下游吞吐约束，用保留并发（reserved concurrency）限制扩缩上限；同步调用抗限流采用超时、带抖动的退避重试与预置并发（provisioned concurrency）；异步调用配置重试次数、最大事件时长，以及死信队列（DLQ）或失败目标（on-failure destination）。
- 流处理：调优 `BatchSize` 与批处理窗口（最多缓冲 5 分钟或达到 6 MB 负载上限）；启用部分批次响应（partial batch response）仅重试失败记录；Kinesis 通过增加 shard 提升读取并发；监控 `IteratorAge`（例如设置 30000 ms 告警）。

## 可观测性

- Lambda 自动将 `START` / `END` / `REPORT` 等平台日志发送至 CloudWatch Logs（默认日志组 `/aws/lambda/<function-name>`）；执行角色需 `logs:CreateLogGroup`、`logs:CreateLogStream`、`logs:PutLogEvents`（`AWSLambdaBasicExecutionRole`）。
- 官方建议将日志格式设为 `JSON`（`LoggingConfig.LogFormat=JSON`），便于搜索、过滤与自动分析。注意：Go 的 `provided.al2023` 下该配置仅格式化系统日志，应用日志需由代码自行以结构化 JSON 输出（如标准库 `log/slog` 的 `JSONHandler`）；AWS 官方 Powertools for AWS Lambda 不提供 Go 版本（社区移植非官方支持）。记录外部输入时应校验与转义，且不得记录敏感信息。
- 结合 CloudWatch 指标与维度捕获 `ERR` / `ERROR` / `WARNING`，对 `Errors`、`Duration`、`Throttles`、`IteratorAge`、`ConcurrentExecutions` 等关键指标设置告警；使用 AWS Cost Anomaly Detection 识别异常成本。
- 启用主动追踪（`TracingConfig.Mode=Active` / `--tracing-config Mode=Active`），Go 函数可选 **AWS Distro for OpenTelemetry (ADOT) Go 层**或 **AWS X-Ray SDK for Go**，执行角色需 `AWSXRayDaemonWriteAccess`。

## 安全

- 执行角色仅授予函数所需的最小权限，信任策略主体为 `lambda.amazonaws.com`；开发期宽权限在发布生产前必须收紧，可用 IAM Access Analyzer 依据 CloudTrail 活动生成最小权限策略。不要在函数代码中手动调用 `sts:AssumeRole` 扮演自身执行角色。
- 数据库凭证、API 密钥、授权令牌等敏感信息使用 **AWS Secrets Manager** 而非环境变量存储；需要时对环境变量启用 KMS 加密。凭证由执行角色的临时凭证提供，不写入代码、日志或错误信息。
- 仅在需要访问 VPC 私有资源时附加 VPC，并连接私有子网；附加后默认只能访问 VPC 内资源，公网访问需额外配置 NAT Gateway 或 VPC 端点，连接到公有子网不会自动获得公网 IP。多个函数复用相同的子网与安全组组合可共享 Hyperplane ENI；不要设计依赖 ENI 持久性的架构（空闲 14 天后 ENI 可能被回收，下次调用会失败并进入 `Pending`）。
- 附加 VPC 时执行角色获得的 EC2 网络接口管理权限会隐式授予函数代码，应通过 `lambda:SourceFunctionArn` 条件的 Deny 策略限制函数代码调用这些 EC2 API；可用 `lambda:VpcIds`、`lambda:SubnetIds`、`lambda:SecurityGroupIds` 条件键治理 VPC 配置。访问控制以安全组为主。
- 使用 AWS Security Hub CSPM（Lambda controls）持续检查配置合规性，使用 Amazon GuardDuty Lambda Protection 监测网络活动威胁；必要时使用代码签名（Code Signing）验证部署包完整性。

## 项目文档约定（随部署包上传）

以下为本项目约定，非 AWS 官方要求。每个 Lambda 项目在 `docs/` 下维护并随部署包一起上传以下文档，仅作说明用途，不参与运行时逻辑；不得写入敏感数据，并计入部署包解压后 250 MB 上限。代码行为变更须同步更新对应文档。

- `docs/README.md`（必选）：项目说明——用途与定位、版本结构定义、功能实现方式（能力、所用 AWS API/SDK/库）、正常运行前置条件、Lambda 配置（架构/内存/超时/运行时/日志格式及各自理由）、最小权限角色策略与每条权限的用途。
- `docs/lambda_input.md`（如有）：传递给 Lambda 的事件、变量与字段结构、示例，以及环境变量清单。
- `docs/lambda_output.md`（如有）：程序执行后产出的文件说明（路径、格式、字段与生成条件）。

`lambda_input.md` / `lambda_output.md` 仅在项目存在对应输入事件或文件产出时提供；打包时只包含实际存在的文档。

## 官方参考

- [Best practices for working with AWS Lambda Event Functions](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Lambda Event Function runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
- [Building Lambda Event Functions with Go](https://docs.aws.amazon.com/lambda/latest/dg/lambda-golang.html) / [Go handler best practices](https://docs.aws.amazon.com/lambda/latest/dg/golang-handler.html)
- [Deploying Go Lambda functions with .zip file archives](https://docs.aws.amazon.com/lambda/latest/dg/golang-package.html) / [Container images](https://docs.aws.amazon.com/lambda/latest/dg/go-image.html) / [Working with layers](https://docs.aws.amazon.com/lambda/latest/dg/chapter-layers.html)
- [Environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html) / [Execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) / [VPC configuration](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)
- [CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) / [JSON log format](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-logformat.html) / [Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics.html) / [Instrumenting Go code](https://docs.aws.amazon.com/lambda/latest/dg/golang-tracing.html)
- [Asynchronous invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html) / [Security in AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-security.html)
