# v2fly

L1 原子角色：以 Docker Compose v2 方式部署 `v2fly/v2fly-core:v5.41.0`。

> 当前仅完成角色框架：`config.json` 内容由调用方通过 `v2fly_config_template` 模板传入。容器启动命令为镜像默认的 `run -c /etc/v2ray/config.json`，因此在 `{{ v2fly_data_dir }}/config.json` 准备好之前，容器无法正常启动。

## 依赖与前置条件

- 角色**不安装 Docker**：默认目标主机已安装 Docker Engine 且守护进程正常运行，Docker CLI 带 Compose v2 插件（≥ 2.18.0，`community.docker.docker_compose_v2` 要求）。
- `install` 前冲突预检需要目标主机提供 `ss`（iproute2，CentOS/RHEL 9 默认包含）并可访问 Docker 守护进程。
- 控制节点需安装合集：

```bash
ansible-galaxy collection install community.docker
```

## 目录与端口

宿主机数据目录默认为 `/data/container/<v2fly_container_name>`（容器名默认为 `v2fly`，即 `/data/container/v2fly`），其中：

- `docker-compose.yml`：由角色模板渲染生成；
- `config.json`：由 `v2fly_config_template` 渲染生成，单文件挂载到容器内 `/etc/v2ray/config.json`（镜像默认配置路径，日志已软链到 stdout/stderr）；未传模板时不生成该文件；
- `tls/`：由角色创建，挂载到容器内 `/etc/v2ray/tls`；指定 `v2fly_tls_src_dir` 时，将该控制节点目录下文件递归传送到 `tls/`。

默认端口映射：宿主机 `v2fly_listen_port` → 容器 `v2fly_listen_port`（TCP，默认 `10086`）；`config.json` 中入站监听端口需与 `v2fly_listen_port` 保持一致。

## 变量

| 变量                     | 来源 / 默认值                                                | 说明                                                      |
| ---------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `ap_action`            | 必填                                                      | 动作：`install` / `update` / `remove` / `delete`           |
| `ap_fact_path`         | 未设置时按 `/etc/ansible/facts.d`                            | 本地 JSON fact 写入目录；如需自定义，须与 play 的 `fact_path` 关键字设为同一路径 |
| `v2fly_fact_name`      | 必填，无默认值                                                 | 本地 fact 名称（不含 `.fact` 后缀）                               |
| `v2fly_action`         | `{{ ap_action }}`                                       | 角色动作，默认取自 `ap_action`                                   |
| `v2fly_fact_path`      | `{{ ap_fact_path \| default('/etc/ansible/facts.d') }}` | fact 写入目录                                               |
| `v2fly_image`          | `v2fly/v2fly-core:v5.41.0`                              | 容器镜像                                                    |
| `v2fly_container_name` | `v2fly`                                                 | 容器名                                                     |
| `v2fly_data_dir`       | `/data/container/{{ v2fly_container_name }}`            | 宿主机数据目录，随容器名变化                                          |
| `v2fly_project_name`   | `{{ v2fly_container_name }}`                            | Compose 项目名，随容器名变化                                      |
| `v2fly_listen_port`    | `10086`                                                 | v2fly 监听端口，宿主机与容器 1:1 映射（TCP）                            |
| `v2fly_config_template` | `""`                                                   | `config.json` 的 Jinja2 模板路径（绝对路径或剧本 `templates/` 下文件名）；为空时不渲染配置文件 |
| `v2fly_tls_src_dir`    | `""`                                                    | 控制节点 TLS 源目录（绝对路径或剧本 `files/` 下目录名），目录内文件递归传送到 `{{ v2fly_data_dir }}/tls/`；为空时仅创建空 `tls/` 目录 |
| `v2fly_labels`         | `[]`                                                    | 用户自定义/覆盖标签（数组，`[{key, value}]`）                         |

角色内部变量定义在 `roles/v2fly/vars/main.yml`（优先级高于 play vars，调用方不可覆盖），其中 `v2fly_uuid` 取值为 `{{ (inventory_hostname ~ v2fly_container_name ) | to_uuid }}`，由目标主机名与容器名确定性生成，可在 `v2fly_config_template` 传入的模板中直接引用（如作为 VLESS UUID），并写入本地 fact 的 `RunInfo.UUID`。

## 容器标签

标签数组元素结构为 `{key: <标签名>, value: <标签值>}`，渲染到 Compose 文件的 `services.v2fly.labels`。

内置默认标签 `v2fly_default_labels` 定义在 `roles/v2fly/vars/main.yml`（角色 vars，优先级高于 play vars / playbook vars / inventory vars，不会被剧本级变量覆盖，也不作为对外参数暴露）：

| Key           | 默认值           | 用途           |
| ------------- | ------------- | ------------ |
| `Team`        | `""`          | 资源责任团队       |
| `Environment` | `Development` | 资源所处 SDLC 阶段 |
| `Project`     | `""`          | 归属项目         |
| `Application` | `""`          | 项目中的应用组件     |
| `CostCenter`  | `""`          | 成本归集         |
| `ManagedBy`   | `ansible`     | 固定值，不可修改     |

合并规则：`v2fly_default_labels + v2fly_labels` 按 `key` 合并，**同名标签用户值优先于默认值**；`ManagedBy` 在合并后强制设为 `ansible`，用户即便指定该键也会被覆盖，无法修改。新 key 会追加到容器标签中。

## Install 前冲突预检

仅在 `install` 且未被 fact 短路时执行，先于任何目录/文件写入；不通过即报错退出，不写配置、不启动容器、不更新 fact：

1. **容器名冲突**：通过 `community.docker.docker_container_info` 检查名为 `v2fly_container_name` 的容器是否存在；若存在但 Docker 标签 `com.docker.compose.project` 不等于 `v2fly_project_name`，判定为外来容器冲突。属于本 Compose 项目的同名容器视为已有部署，不报错。
2. **端口冲突**：通过 `ss -H -lnt` 收集宿主机 TCP 监听端口，与 `v2fly_listen_port` 比对；其中由本 Compose 项目已有同名容器发布的宿主机端口（`NetworkSettings.Ports`）会被排除，避免 fact 丢失后重复安装误报。同时校验端口取值在 `1..65535`；被其它进程占用或超出范围均报错，并列出冲突端口。

预检不修复冲突：需调整 `v2fly_container_name` / `v2fly_listen_port`，或清理占用容器/进程后重试。

## 动作与 fact

本地 JSON fact 路径为 `{{ v2fly_fact_path }}/{{ v2fly_fact_name }}.fact`（权限 `0644`，不可执行），由 `templates/fact.json.j2` 渲染生成，作为资源暴露途径供其它 playbook 通过 `ansible_local[v2fly_fact_name]` 读取。字段名统一采用大驼峰：

| 字段              | 说明                                                                                                                                     |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `Action`        | 最近一次成功动作：`install` / `update` / `remove`                                                                                               |
| `DockerCompose` | `community.docker.docker_compose_v2` 部署返回值原样保存（`actions`、`containers`、`images` 等）                                                      |
| `ResourceTags`  | 生效的容器标签 map（默认标签与用户标签合并结果，`ManagedBy=ansible`）                                                                                         |
| `RunInfo`       | 运行信息：`DeploymentMode`、`ContainerName`、`ComposeProject`、`ComposeFile`、`Image`、`RestartPolicy`、`PortMappings`（含 `HostPort`/`ContainerPort`/`Protocol`）、`VolumeMappings`、`UUID`（取自 `v2fly_uuid`） |
| `OutPut`        | 资源返回值（抽象层，供其它项目直接获取）：`ListenPort`、`ConfigHostFile`、`ConfigContainerPath`、`TlsHostDir`、`TlsContainerPath`                                                |
| `Notify`        | 该实例可用的 handler 注册名数组 `[{name, describe}]`；`name` 随 `v2fly_container_name` 变化，`describe` 为用途说明                                          |



其它 playbook 读取示例：`ansible_local[v2fly_fact_name].OutPut.ConfigHostFile`、`ansible_local[v2fly_fact_name].OutPut.TlsHostDir`、`ansible_local[v2fly_fact_name].Notify`。

| 动作        | 行为                                                           | fact                                           |
| --------- | ------------------------------------------------------------ | ---------------------------------------------- |
| `install` | 冲突预检通过后拉取镜像并启动；若 fact 已为 `install` / `update` 则仅跳过本角色任务（含预检） | 写入 `Action: install`                           |
| `update`  | 拉取最新镜像并强制重建容器，覆盖 compose 文件；提供模板/源目录时覆盖 `config.json` 与 `tls/` 文件 | 强制覆盖为 `Action: update`（不校验旧 fact，可直接修复非法 fact） |
| `remove`  | `docker compose down`，保留 `v2fly_data_dir` 数据                 | 保留并更新为 `Action: remove`，其余资源字段沿用旧 fact         |
| `delete`  | `docker compose down` 并删除 `v2fly_data_dir` 全部数据              | 删除 fact 文件                                     |

仅在业务任务成功后提交或删除 fact；`remove` 后再次 `install` 会正常重新安装。仅在 `install` 时校验已有 fact，顶层 `Action` 非法时报错。

## Handlers（供其它 playbook 使用）

|                                                                    |                                                                                                                                                                                               |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `handlers/main.yml` 的注册名按容器名动态生成：\`Restart {{ v2fly_container_name | default('v2fly') }} container`（默认容器名时即 `Restart v2fly container`）。同一名称与用途说明一起写入该实例 fact 的 `Notify` 数组（`[{name, describe}]`），其它 playbook 可从 `ansible_local[v2fly_fact_name].Notify\` 读取，无需硬编码。 |

handler 通过 `tasks/restart.yml` 调用 `community.docker.docker_compose_v2`（`state: restarted`，等价于 `docker compose restart`）：只重启现有容器、不重建、不拉取镜像，重启后会重新加载 `config.json` 与 `tls/` 下的配置。该任务自带 `v2fly_data_dir` / `v2fly_project_name` 的回退默认值，也可被其它 playbook 直接 `include_tasks`。

其它 playbook 新增/修改 `config.json` 后触发重启（按 fact 中的注册名）：

```yaml
---
- name: Deploy example v2fly config
  hosts: sim-2
  gather_facts: true
  validate_argspec: true
  vars:
    ap_action: install
    v2fly_fact_name: proxy
  roles:
    - role: v2fly
  tasks:
    - name: Add config file
      ansible.builtin.copy:
        src: config.json
        dest: "{{ v2fly_data_dir }}/config.json"
        mode: "0644"
      notify: "{{ (ansible_local[v2fly_fact_name].Notify | first).name }}"
```

同一台主机部署多个容器时，通过各自的 fact 区分 notify 注册名，例如 `v2fly_fact_name: proxy` 对应 `Restart proxy container`（需同时指定不同的 `v2fly_container_name`）。

约定与 Ansible 限制：

- **每个实例使用独立 play**：Ansible 的 handler 名称在 play 加载早期模板化，且名称/listen 主题为 play 级全局命名空间；同一 play 中多次加载本 role 时同名 handler 会互相覆盖，只有最后加载的生效。因此多实例请在各自的 play 中加载本 role，并在 play vars / extra vars / inventory 中提供 `v2fly_container_name`、`v2fly_fact_name` 以及自定义的数据目录与项目名，确保 handler 名称唯一且解析正确。
- 触发该 handler 的 play 需加载 `v2fly` role，以获得 handler 定义及 `v2fly_data_dir` / `v2fly_project_name` 等变量，并满足角色参数要求（`v2fly_fact_name` 必填、`ap_action` 有效）。已部署主机传 `ap_action: install` 会由 fact 短路，仅注册 handler、不执行部署任务；若同一 play 自定义了 `v2fly_container_name` / `v2fly_data_dir` / `v2fly_project_name`，需与已部署实例保持一致。
- handler 默认在 play 结束时执行，多个任务 notify 同一 handler 只执行一次；需要立即生效时在任务后加 `- ansible.builtin.meta: flush_handlers`。
- 通过 handler 重启不会修改本角色的 fact `Action`；如需记录 v2fly 角色级的 `update` 动作，另行执行本角色的 `ap_action: update`。

## 使用示例

示例 playbook 位于 `playbooks/deploy.yml`（同目录 `deploy.meta.yml` 为参数规格，要求 ansible-core ≥ 2.20）。连接用户与提权方式由调用方 inventory 决定，需具备访问 Docker 守护进程、写入 `v2fly_data_dir` 与 `v2fly_fact_path` 的权限。

```bash
ansible-playbook -i inventory/hosts.ini roles/v2fly/playbooks/deploy.yml \
  -e '{"ap_action": "install", "v2fly_fact_name": "v2fly", "v2fly_config_template": "config.json.j2", "v2fly_tls_src_dir": "/path/to/tls"}'
```

按仓库非标准布局运行时，需先按根目录 `readme.md` 将本角色及依赖安装到 Ansible 的 `roles_path` / `collections_path`。

## 环境说明

沿用 `openresty` 角色已确认的部署环境：CentOS/RHEL 9 x86_64、执行环境 ansible-core ≥ 2.20；当前为 Windows 开发环境且未安装 Ansible，未在本机执行语法检查、静态检查或试运行。
