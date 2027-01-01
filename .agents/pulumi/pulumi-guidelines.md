# Pulumi 最佳实践规范

本文件主体只收录 Pulumi 本身及其官方最佳实践（配置、秘密、Output、资源生命周期与状态管理）；仅「项目约定（Pulumi Components、目录结构与资源标签）」一节为本仓库项目约定（非 Pulumi 官方要求）。[编程基线](../coding/coding-guidelines.md) 与 [Go 社区最佳实践](../golang/golang-guidelines.md) 仍全面适用。

## 配置

- 配置与代码分离：环境差异值（区域、规格、数量、网段、镜像、集群名等）只能来自配置，禁止硬编码。
- `Pulumi.yaml` 定义项目元信息与项目级配置（共享默认值、类型规格）；`Pulumi.<stack>.yaml` 保存该堆栈的专属配置，同键时栈级覆盖项目级。栈配置通过 `pulumi config set` / `pulumi config get` 管理。
- 配置键格式为 `[<namespace>:]<key-name>`；未指定命名空间时默认使用项目名。自定义库或模块可使用独立命名空间（如 `config.New(ctx, "<namespace>")` 对应 `<namespace>:<key>`），避免键名冲突。
- Go SDK 通过 `config.New(ctx, "<namespace>")` 读取配置：必需值用 `Require` / `RequireInt` 等，可选值用 `Try*` / `Get*`，敏感值必须用 secret getter（见「秘密」）。程序执行期间只能读取配置，不能设置配置（程序化写入需使用 Automation API）。
- 新增配置读取时，同步在配置文件中声明含义与类型。

```yaml
# Pulumi.yaml —— 项目级共享默认值与类型规格
config:
  app:cidrBlock:
    type: string
    description: CIDR block
    default: 10.0.0.0/16
```

```yaml
# Pulumi.dev.yaml —— 该堆栈的专属配置
config:
  aws:region: us-east-1
  app:cidrBlock: 10.1.0.0/16
```

```go
cfg := config.New(ctx, "app")
cidr := cfg.Require("cidrBlock")
replicas, err := cfg.TryInt("replicas")
if err != nil {
	replicas = 1
}

password := config.New(ctx, "db").RequireSecret("password") // pulumi.StringOutput，保留 secret 标记
```

## 秘密

- Pulumi 只加密被标记为 secret 的值，不会自动判断内容是否敏感；敏感配置通过 `pulumi config set --secret <key>` 或 Pulumi ESC 写入，禁止明文提交，也不要依赖 Pulumi 的明文启发式检测。
- 读取敏感配置**必须**使用 `GetSecret` / `RequireSecret` / `RequireSecretObject` 等 secret getter，返回带 secret 标记的 `pulumi.Output`。用普通 getter 读取 secret 配置会返回明文且**不**带标记，一旦进入资源属性或 stack output 就会以明文写入状态文件。
- 派生的敏感值必须保持 secret 传播：`ApplyT` / `pulumi.All` 组合 secret Output 时结果自动保持 secret；需要把已有值包装成 secret 时使用 `pulumi.ToSecret`；provider 未标记为 secret 的敏感资源输出可用 `additionalSecretOutputs` 标记。注意 `ApplyT` 回调内拿到的是明文，不得打印、写文件或传给不可信代码。
- 禁止输出秘密值；不要依赖 CLI 的 `[secret]` 遮蔽机制，自定义落盘、上报或日志仍会泄露。`ctx.Export` 只在确实需要跨堆栈或外部消费时导出秘密。
- 资源物理 ID 始终明文存储且无法加密，避免把敏感生成值放在资源 ID 中；多个堆栈或团队共享同一秘密时优先使用 Pulumi ESC 集中管理。

## Output 与依赖

- 资源属性可能是 `Output`，禁止在 Go 层同步等待其解析，也不要用 goroutine / channel 去“等” Output。
- 用 `ApplyT` 转换单个 Output，用 `pulumi.All(...).ApplyT(...)` 组合多个 Output；`pulumi.Sprintf` 等辅助函数优先于手写转换。
- `ApplyT` 回调中不得创建资源或产生副作用，只做纯计算；资源必须在顶层按声明式方式构建。
- 使用 `pulumi.DependsOn` 只表达真正的非数据依赖（如 IAM 传播）；数据依赖应通过资源属性 / Output 传递来表达，避免不必要的串行化。

## 资源生命周期与 Provider

- 跨区域或自定义 Provider 通过 `pulumi.NewProvider` 创建，并以 `pulumi.Provider(provider)` 显式传给需要的资源，避免隐式依赖默认 Provider。
- 云厂商的公共标签（如 AWS `defaultTags`）应在 Provider 层统一配置，不要在每个资源里重复写。
- 重命名或改变资源类型/父级会导致 URN 变化并触发删除重建；需要保留身份时必须配置 `pulumi.Aliases`。
- 关键资源使用 `pulumi.Protect(true)` 防止误删；需要忽略抖动字段时用 `pulumi.IgnoreChanges`，需要强制替换时用 `pulumi.ReplaceOnChange`，级联删除用 `pulumi.DeletedWith`，保留云上资源用 `pulumi.RetainOnDelete`。

## 声明式与确定性

- Pulumi 程序会被多次重放（preview、up、refresh），相同配置必须得到相同的资源声明。禁止在程序中依赖 `time.Now()`、`rand`、`os.Getenv`、本地文件状态、网络请求或随机生成的 UUID 来决定资源。
- 需要随机名称时使用云厂商或 `random` provider 的资源（如 `random.RandomPet` / `random.RandomPassword`），并配置 keepers 保证稳定。
- 读文件等外部输入必须显式化（配置、Pulumi Asset/Archive 或 provider 数据源），不得依赖执行机器上的隐含环境。
- 所有返回 `error` 的调用必须显式处理并向上传递，禁止吞掉错误（包括 `defer` 中的 error）。

## 状态与版本控制

- 基础设施的创建、变更、销毁与状态全部由 Pulumi 管理，禁止手工修改云上资源或引入绕过 Pulumi 的部署脚本。
- `.Pulumi/` 状态文件与 `pulumi.*.log` 等本地状态不得提交；明文秘密不得入库。加密后的 `Pulumi.<stack>.yaml`（`secure:` 密文）可提交以与代码一起版本化，前提是状态后端与 secrets provider 的密钥及权限受控。
- 状态后端（local、S3、GCS、Pulumi Cloud 等）与 secrets provider 的选择是仓库级决策，变更需团队评审。
- 依赖版本锁定具体版本，不使用浮动标签；主版本升级（如 Pulumi SDK `v3` → `v4` 或 Provider 大版本升级）属于破坏性变更，须先 `pulumi preview --diff` 并评审通过。

## 项目约定（Pulumi Components、目录结构与资源标签）

> 本节为本仓库项目约定，非 Pulumi 官方要求；组件本身的实现仍遵循 Pulumi 官方 ComponentResource 实践（见「参考」）。

- **所有资源必须归属一个 Pulumi Component**：禁止在程序入口或其他非组件位置直接创建云资源。组件结构体嵌入 `pulumi.ResourceState`，通过 `ctx.RegisterComponentResource` 注册；子资源创建时必须传 `pulumi.Parent(component)`，以继承组件的资源选项与 provider 配置，并在 CLI 资源树中归属该组件。组件 `Args` 字段与输出字段分别使用 `pulumi.*Input` / `pulumi.*Output` 类型，输出在全部子资源创建完成后赋值；组件类型名部署后保持稳定，变更需配 `pulumi.Aliases`。
- **每个资源组独占 `/components/<component>/` 独立目录**，目录名与组件职责一致（小写、简短），按职责拆分文件以控制单文件长度：

```text
/components/<component>/
├── <component>.go   # 组件定义与构造编排：注册组件、调用各资源服务文件、汇总输出
├── defaults.go      # 默认值文件：很少修改的配置参数，用常量或函数构建
├── <service>.go     # 资源服务文件：按服务拆分，如 s3.go、lambda.go
└── outputs.go       # 输出信息文件：注册组件输出，执行后通过 ctx.Export 导出信息
```

- **默认值文件**：只放本组件很少修改的默认值，可用常量或函数构建；环境差异值（区域、规格、数量等）仍按「配置」节来自 `Pulumi.yaml` / `Pulumi.<stack>.yaml`，禁止硬编码在此。默认值函数必须确定性，不得依赖时钟、随机数或执行环境（见「声明式与确定性」）。
- **资源服务文件**：不同服务的资源独立一个文件（如 `s3.go`、`lambda.go`），每个文件只负责该类资源的创建；同一服务存在多个实例时按业务负载/用途区分逻辑名与参数（如部署多个 Lambda 时按用途命名），避免同名冲突。子资源逻辑名以组件 `name` 参数为模板生成，保证同一堆栈内唯一且可读。
- **输出信息文件**：集中注册组件输出（设置 `pulumi.*Output` 字段，必要时调用 `ctx.RegisterResourceOutputs`），并在命令行执行后通过 `ctx.Export` 导出需要对外提供的信息；终端信息使用 `ctx.Log.Info` 输出，禁止使用 `fmt.Println`。秘密值不得写入终端日志，非必要不导出；确需导出时须保持 secret 标记（见「秘密」）。
- **程序入口**：只引用并实例化各组件、按依赖顺序传递组件间 Output，不负责构建具体资源、不读取配置、不调用 `ctx.Export`。

### 资源标签规范

所有创建的云资源必须带有以下标签（项目约定，非 Pulumi 官方要求）：

| 标签键               | 含义            | 取值约束                                                         |
| ----------------- | ------------- | ------------------------------------------------------------ |
| `Team`            | 资源责任团队或负责联系人  | 必填，明确归属                                                      |
| `ManagedBy`       | 资源管理工具        | **强制为 `"pulumi"`**，不得改为其它值                                   |
| `CostCenter`      | 成本归集          | 必填，与财务成本中心一致                                                 |
| `Project`         | 归属业务应用 / 工作负载 | 必填                                                           |
| `PulumiComponent` | 所属资源组件        | 必填，取资源所在 `/components/<component>/` 的 `<component>` 名，由该组件注入 |

- 标签集中放在项目命名空间的配置键 `<Project>:tags`（map 类型，`<Project>` 为 `Pulumi.yaml` 的 `name`）。`Team`、`Project`、`CostCenter`、`ManagedBy`、`PulumiComponent` 等公共默认值可写入 `Pulumi.yaml`，堆栈差异在 `Pulumi.<stack>.yaml` 中覆盖；按 Pulumi 官方项目级配置语法，`Pulumi.yaml` 中 key 不带项目名前缀且结构化值需用 `value:` 包装，而 `Pulumi.<stack>.yaml` 中用 `<Project>:tags` 直接嵌套，二者对应同一个配置键。
- **对象覆盖语义**：栈级一旦设置 `<Project>:tags`，会**整体替换**项目级同名对象，Pulumi 不会逐键合并（仅 ESC 环境与栈配置之间支持 JSON merge patch）。因此栈级覆盖时必须写全 5 个标签；若只需按堆栈调整个别标签，应改用独立标量配置键在代码中组装，避免其余标签丢失。

```yaml
# Pulumi.yaml —— 公共标签默认值（项目级配置）
config:
  tags:
    value:
      Team: platform
      ManagedBy: pulumi
      CostCenter: CC-1001
      Project: order-service
      PulumiComponent: ""   # 仅作占位，由所属组件按自身名称注入
```

```yaml
# Pulumi.dev.yaml —— 如需覆盖标签必须写全（栈级会整体替换项目级 tags）
config:
  <Project>:tags:
    Team: platform
    ManagedBy: pulumi
    CostCenter: CC-2002
    Project: order-service
    PulumiComponent: ""   # 由所属组件注入
```

```go
cfg := config.New(ctx, "") // 项目命名空间，对应 <Project>:tags
var tags map[string]string
cfg.RequireObject("tags", &tags)
tags["PulumiComponent"] = "<component>" // 由所属组件注入，覆盖公共占位值
```

- 公共标签在 Provider 层统一配置（见「资源生命周期与 Provider」）；`PulumiComponent` 的值取决于资源所属组件，由该组件在构造 Provider 或资源时注入并覆盖公共同名键，不得所有组件共用同一个静态值。
- 标签值不得包含秘密信息，且必须保持确定性（见「秘密」与「声明式与确定性」）。云厂商不支持标签的资源或 Provider 无法自动注入标签时，需显式补传标签并记录例外。

## 交付前验证清单

1. `pulumi preview --diff` 无意外替换或删除；diff 中无明文秘密、状态文件或绕过 Pulumi 的部署脚本。
2. 新增配置已在 `Pulumi.yaml` 声明含义与类型；敏感配置使用 secret getter 读取。
3. 入口无资源创建与配置读取；所有资源位于 `/components/<component>/` 内且已设置 `pulumi.Parent`；默认值文件无环境差异硬编码；`ctx.Export` 集中在输出信息文件。
4. 所有资源带齐 5 个必选标签，`ManagedBy` 为 `"pulumi"` 且 `PulumiComponent` 与所属组件一致。

## 反模式清单（必须避免）

```go
// ❌ 使用不存在的 Go API 读取配置
cfg := pulumi.NewConfig(ctx, "app") // 禁止！应为 config.New(ctx, "app")

// ❌ 硬编码环境相关常量
region := "us-east-1" // 禁止！必须从配置读取

// ❌ 用非 secret getter 读取 secret 配置，明文进入 state
password := cfg.Require("dbPassword") // 禁止！应为 cfg.RequireSecret("dbPassword")

// ❌ 用 fmt.Println 代替 Pulumi 日志
fmt.Println("vpc ready") // 禁止！应为 ctx.Log.Info(...)

// ❌ 试图同步等待 Output
id, _ := vpc.ID().Get(nil) // Go SDK 无此同步 API；改用 ApplyT / pulumi.All

// ❌ 依赖执行环境或不确定性输入
region := os.Getenv("AWS_REGION") // 禁止！应使用 pulumi config
```

## 参考

- Pulumi 组件指南：<https://www.pulumi.com/docs/iac/guides/building-extending/components/build-a-component/>
- Pulumi 组件资源：<https://www.pulumi.com/docs/iac/concepts/resources/components/>
- Pulumi 资源与选项：<https://pulumi.com/docs/concepts/resources/>
- Pulumi 秘密处理：<https://www.pulumi.com/docs/iac/concepts/secrets/>
- Pulumi 配置：<https://www.pulumi.com/docs/iac/concepts/config/>
- Pulumi 项目文件参考：<https://pulumi.com/docs/reference/pulumi-yaml/>
- Go SDK config 包：<https://pkg.go.dev/github.com/pulumi/pulumi/sdk/v3/go/pulumi/config>
- Pulumi Registry（查 Provider 版本）：<https://registry.pulumi.com>
- Pulumi 发布说明：<https://github.com/pulumi/pulumi/releases>
