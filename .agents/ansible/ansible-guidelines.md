# Ansible 规范（项目约定）

本文件全部为本仓库项目约定，非 Ansible 官方要求；[编程基线](../coding/coding-guidelines.md) 仍全面适用。

## 一、环境确认（前置硬约束）

1. 编写剧本、角色、清单、变量或 fact 相关代码前，上下文必须明确给出**开发环境**（控制节点 OS 与版本、ansible-core 与 Python 版本、本地目录与验证方式）与**部署环境**（目标主机 OS 与版本、架构、连接用户与权限、目标路径、`fact_path` 等）。
2. 未明确说明时**必须先向用户索取**，不得假设或按示例填写；仅部分缺失时只追问缺失项。
3. 所用版本相关能力须与已确认的 ansible-core 版本匹配，低于要求时按对应章节的替代方案执行。

## 二、变量

| 层级 | 命名前缀 | 说明 |
| --- | --- | --- |
| 剧本级 | `ap_` | 由 playbook 定义或传入，如 `ap_action` |
| 角色级 | `<role>_` | 由该角色消费，如 `nginx_action`、`nginx_fact_name` |

- 禁止无前缀或跨层混用；角色内 `set_fact` 与临时变量同样以 `<role>_` 开头。

### 动作变量 `<role>_action`

每个角色必须有 `<role>_action`，表示部署含义，取值仅限：

| 值 | 含义 | fact 处理 |
| --- | --- | --- |
| `install` | 安装，资源已存在则跳过 | 成功后写入 JSON fact，`action: install` |
| `update` | 更新，覆盖现有资源 | 成功后写入/覆盖 fact，`action: update` |
| `remove` | 移除业务负载，保留数据 | 保留 fact 文件，更新 `action: remove` |
| `delete` | 移除业务负载，同时删除所有数据 | 删除 fact 文件 |

- 默认值：未指定 `<role>_action` 时取自 `ap_action`，实现为角色 `defaults/main.yml` 中 `<role>_action: "{{ ap_action }}"`；角色 `meta/argument_specs.yml` 用 `choices` 约束四种取值，不在 `default` 字段写死该表达式（`default` 仅用于文档，实际默认值来自角色 defaults）。
- `ap_action` 在 `<playbook_name>.meta.yml` 中声明并限定 `choices`；剧本依赖其传递默认值时设为 `required: true`。非法取值在参数验证阶段报错，不得静默按 `install` 处理。

### 事实名变量 `<role>_fact_name`

- 每个角色必须有 `<role>_fact_name`，**无默认值**：禁止在角色 `defaults/main.yml`、`vars/main.yml` 或 `meta/argument_specs.yml` 的 `default` 中赋值。
- 必须在 playbook 的 play `vars` 中显式指定；缺失时由参数验证直接报错。

## 三、fact 机制

- fact 为 **JSON 格式**静态文件，默认以 `/etc/ansible/facts.d/<role>_fact_name.fact` 采集到目标主机的 `ansible_local` 变量中（可用 play 关键字 `fact_path` 或 `ap_fact_path` 覆盖），通过 `ansible_local[<role>_fact_name]` 读取；静态 `.fact` 文件不得有可执行权限，目录不存在时先创建。
- fact 顶层必须有 `action` 字段，取值为 `install` / `update` / `remove` / `delete`，记录最近一次执行的动作；可附带其它状态字段，不得省略或写入非法值。
- 前置短路（角色执行前检查）：`<role>_action == install` 且 `ansible_local[<role>_fact_name]` 已存在、其 `action` 为 `install` 或 `update` 时，视为已安装，**仅跳过该角色的任务**（用角色入口 `block` + `when` 实现），不得中断同剧本其它角色；`action == remove` 后再 `install` 应重新安装并写回 `action: install`；fact 存在但 `action` 非法时报错。
- 业务操作成功后才写入/删除 fact，禁止失败时提交状态；同一 play 内变更后需再次读取时，执行 `ansible.builtin.setup: filter: ansible_local` 刷新，否则新状态仅在下一个 play 生效。

## 四、参数验证

剧本与角色**必须**有参数验证，均在顶级 `argument_specs:` 中指定，字段名小写，格式遵循官方文档（见「参考」）。

- **剧本级**：与 `<playbook_name>.yml` 同目录的 `<playbook_name>.meta.yml` 中，以 play 的 `name`（或自定义规格名）为键，含 `description` 与 `options`（选项字段：`description`、`type`、`required`、`choices`、`elements`、`options`；不提供 `default`）；play 中设置 `validate_argspec: true` 或规格名字符串。该能力需 ansible-core ≥ 2.20（技术预览），低于 2.20 时须在 play 开头用 `ansible.builtin.assert` 做等价的必填与取值校验。至少校验 `ap_action`（四种 `choices`）与各角色的 `<role>_fact_name`（`required: true`）。
- **角色级**：`<role>/meta/argument_specs.yml` 中以入口名为键（默认 `main`），含 `short_description`、`description`、`options`；角色执行前自动插入验证任务（tag `always`），失败即终止角色执行。角色所有对外变量均在此声明，`<role>_fact_name` 为 `required: true` 且无 `default`。

## 五、交付清单

- [ ] 已向用户确认开发环境与部署环境，版本特性与已确认的 ansible-core 版本兼容
- [ ] 变量前缀符合要求；`<role>_action` 默认取自 `ap_action`、仅限四种取值且非法值报错；`<role>_fact_name` 无默认值且在 playbook 中强制指定
- [ ] fact 为 JSON 且顶层含合法 `action`；`install` 短路仅跳过该角色，`remove` 后重新安装正常；`remove` 保留 fact、`delete` 删除 fact，且仅在业务成功后提交
- [ ] 剧本与角色的 `argument_specs:` 已覆盖全部对外变量；版本不足时已用 `assert` 补足校验
- [ ] 已按已确认环境执行语法与静态检查（如 `ansible-playbook --syntax-check`、`ansible-lint`）并如实报告结果

## 参考

- [Play argument validation](https://docs.ansible.com/projects/ansible/devel/playbook_guide/playbooks_variables_validation.html)
- [Role argument validation](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html#role-argument-validation)
- [ansible_local facts / local facts.d](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_vars_facts.html)
