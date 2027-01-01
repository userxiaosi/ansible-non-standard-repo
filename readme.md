# ansible-non-standard-repo

当前 Git 库是**非标准 Ansible 代码仓库**：不采用 Ansible 官方默认布局（顶层统一 `playbooks/`、按 Galaxy 规范组织 collection），而是按「原子 → 组合 → 可执行」三层组织内容，L3 playbook 就近放在对应 role 或 collection 的 `playbooks/` 内。

因此，引用本仓库中的角色（role）或合集（collection）时，不能直接在仓库内运行，需要先用工具将所需代码**下载到 Ansible 指定的目录**，再执行对应的 playbook。

## 仓库分层

| 层级 | 目录 | 定位 |
| --- | --- | --- |
| L1 原子层 | `roles/<role_name>/` | 单一原子能力的 Ansible 角色，供上层组合调用 |
| L2 组合层 | `collections/<collection_name>/` | 基于 L1 role 组合出的通用配置方案，面向跨项目复用 |
| L3 项目级 | `roles/<role_name>/playbooks/` 或 `collections/<collection_name>/playbooks/` | 可直接执行的项目 playbook |

依赖方向：`L3 → L2 / L1`、`L2 → L1`；禁止 L1 反向依赖 L2/L3 及环形依赖。

## 项目规范

1. 每个角色与合集的根目录都有 `readme.md` 文件。
2. 每个角色与合集的根目录都有 `playbooks/` 目录，提供一些可直接使用的示例。
3. Git 提交标签：
   - 角色：`roles/<role>/vx.x.x`（版本号通常与部署程序版本一致）
   - 合集：`collections/<collection>/vx.x.x`

## 使用示例

### 1. 安装 `gitsnip` 命令行工具

`gitsnip`（`dagimg-dot/gitsnip`）用于只下载 Git 仓库中的指定目录，无需克隆整个仓库：

```bash
go install github.com/dagimg-dot/gitsnip/cmd/gitsnip@latest
gitsnip --version
```

也可使用 `eget dagimg-dot/gitsnip`，或从 Releases 页面下载对应平台二进制并加入 `PATH`。

### 2. 安装 `ansible-navigator`

```bash
python3 -m pip install --user ansible-navigator
ansible-navigator --version
```

### 3. 安装并运行 Docker

安装 Docker Engine / Docker Desktop 并启动服务，确认当前用户可访问：

```bash
docker info
```

`ansible-navigator` 的执行环境（EE）需要 Docker（或 Podman）容器引擎，下文通过配置显式指定 `docker`。

### 4. 创建工作目录

```bash
mkdir -p my-ansible-work/{roles,collections/ansible_collections/xiaosi,inventory}
cd my-ansible-work
```

在工作目录创建 `ansible.cfg`，显式声明角色与合集的搜索路径：

```ini
[defaults]
roles_path = ./roles
collections_path = ./collections
```

创建 `ansible-navigator.yml`，使用 Docker 作为执行环境引擎：

```yaml
---
ansible-navigator:
  execution-environment:
    enabled: true
    container-engine: docker
    image: quay.io/ansible/creator-ee:latest
  mode: stdout
```

### 5. 将所需角色 / 合集下载到指定目录

按标签拉取对应版本（`REPO` 替换为本仓库地址，如 `xiaosi/ansible-non-standard-repo`；标签中的 `vx.x.x` 替换为实际版本）：

```bash
REPO=<owner>/<repo>

# 角色 → ./roles/<role>
ROLE=<role_name>
gitsnip "${REPO}" "roles/${ROLE}" \
  -b "roles/${ROLE}/v1.0.0" \
  -o "./roles/${ROLE}"

# 合集 → ./collections/ansible_collections/xiaosi/<collection>
COLLECTION=<collection_name>
gitsnip "${REPO}" "collections/${COLLECTION}" \
  -b "collections/${COLLECTION}/v1.0.0" \
  -o "./collections/ansible_collections/xiaosi/${COLLECTION}"
```

重复下载以更新已有文件时，追加 `--force`；下载合集及其依赖的 L1 角色时，需同时拉取对应版本的所有角色。

### 6. 运行示例 playbook

角色或合集自带的示例位于其 `playbooks/` 目录中，可直接在上述工作目录运行：

```bash
# 角色示例
ansible-navigator run ./roles/<role>/playbooks/<playbook>.yml -i inventory/hosts.ini

# 合集示例
ansible-navigator run ./collections/ansible_collections/xiaosi/<collection>/playbooks/<playbook>.yml -i inventory/hosts.ini
```

具体变量名、fact 配置与参数要求，参见所用角色或合集根目录下的 `readme.md`。
