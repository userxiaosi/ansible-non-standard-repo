# AGENTS.md

本文件是 `ansible-non-standard-repo` 的项目说明与 AI Agent 工作规范集的唯一入口：先在此判定仓库分层与当前环境，再按索引阅读适用的规则文件。

## 项目说明：仓库分层结构

本仓库是**非标准 Ansible 代码仓库**：不采用 Ansible 官方默认布局（顶层统一 `playbooks/`、按 Galaxy 规范组织 collection），而是按「原子 → 组合 → 可执行」三层组织内容，且 L3 playbook 就近放在对应的 role 或 collection 内。

| 层级         | 目录                                                                          | 定位                                    | 适用范围与依赖                                                      |
| ---------- | --------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------ |
| **L1 原子层** | `roles/<role_name>/`                                                        | 单一原子能力的 Ansible 角色                    | 仅适用于单体或单项目集群；不直接作为跨项目复用单元，供上层组合调用                            |
| **L2 组合层** | `collections/<collection_name>/`                                            | 基于 L1 role 组合而成的通用配置方案                | 面向跨项目复用的场景，如「S3 + CloudFront」；依赖 L1，不依赖 L3                   |
| **L3 项目级** | `roles/<role_name>/playbooks/` 或 `collections/<collection_name>/playbooks/` | 可直接执行（`ansible-playbook`）的项目 playbook | 使用 L1 或 L2 完成具体项目交付；位于所依赖 role 或 collection 的 `playbooks/` 内 |

### 目录与依赖约定

- 顶层目录固定为 `roles/`（L1）与 `collections/`（L2）；L3 不作为顶层目录，而是放在每个 role 或 collection 的 `playbooks/` 中，目录名固定为 `playbooks`（小写复数）。
- 依赖方向自顶向下：`L3 → L2 / L1`、`L2 → L1`。禁止 L1 反向依赖 L2 或 L3，禁止环形依赖；L2 通过引用 L1 role 完成组合，不复制 L1 的实现。
- 新增内容的落位判断：
  - 单一原子能力、仅服务单体或单项目集群 → 建在 `roles/`（L1）；
  - 多个 L1 组合出的通用配置、可跨项目复用 → 建在 `collections/`（L2）；
  - 面向具体项目、需要直接执行的 playbook → 放进对应 role 或 collection 的 `playbooks/`（L3），按需引用 L1 或 L2。
- 除非明确要求迁移，不得按 Ansible Galaxy / `ansible_collections/<namespace>/<name>/` 等标准布局重排本仓库。

## 当前环境说明

- 当前为**开发环境**，宿主操作系统为 **Windows**，**未安装 Ansible**（无 `ansible-playbook`、`ansible-lint` 等运行环境）。
- 在此环境中**不要执行测试、语法检查或试运行**（如 `ansible-playbook --syntax-check`、`ansible-lint`）；按规范编写并人工核对内容即可，交付时如实标注「未在本机验证」。
- 本节属于目标项目自身明确约定，优先于编程基线中要求实际运行验证的条款；待具备 Ansible 运行环境或环境发生变化时，再同步更新本节并补充验证。

## 规则索引

按表格顺序阅读所有适用规则。

| 适用条件                                                                                  | 规则文件                                                                    |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| 涉及代码开发：语言无关的编程基线（设计、编码、测试、安全、交付）                                                      | [coding-guidelines.md](.agents/coding/coding-guidelines.md)             |
| 编写 Ansible 相关代码（playbook、role、collection、清单、变量、fact）：项目约定（环境确认、变量与 fact 机制、参数验证、交付清单） | [ansible-guidelines.md](.agents/ansible/ansible-guidelines.md)          |
| 项目处于 Git 工作树：分支、提交、合并与发布流程（git-flow）                                                  | [git-guidelines.md](.agents/git/git-guidelines.md)                      |
| 涉及 Go 代码：社区惯用法；含「API 方法签名」项目偏好                                                        | [golang-guidelines.md](.agents/golang/golang-guidelines.md)             |
| 开发 Go AWS Lambda：官方最佳实践；含「项目文档约定」                                                     | [aws-lambda-guidelines.md](.agents/aws-lambda/aws-lambda-guidelines.md) |
| 使用 Pulumi：官方最佳实践；含「项目约定」（Components、目录结构、资源标签）                                        | [pulumi-guidelines.md](.agents/pulumi/pulumi-guidelines.md)             |
