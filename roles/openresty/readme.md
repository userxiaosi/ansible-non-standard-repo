# openresty

L1 原子角色：以 Docker Compose v2 方式部署 `yuhais/openresty:1.31`（带 nginx-module-vts，Prometheus 指标端口 9980）。

## 依赖与前置条件

- 角色**不安装 Docker**：默认目标主机已安装 Docker Engine 且守护进程正常运行，Docker CLI 带 Compose v2 插件（≥ 2.18.0，`community.docker.docker_compose_v2` 要求）。
- `install` 前冲突预检需要目标主机提供 `ss`（iproute2，CentOS/RHEL 9 默认包含）并可访问 Docker 守护进程。
- 控制节点需安装合集：

```bash
ansible-galaxy collection install community.docker
```

## 目录与端口

宿主机数据目录默认为 `/data/container/<openresty_container_name>`（容器名默认为 `openresty`，即 `/data/container/openresty`），其中：

- `docker-compose.yml`：由角色模板渲染生成；
- `websites/`：以**可读写**方式挂载到容器内 `/usr/local/openresty/nginx/websites`，由镜像 `nginx.conf` 通过 `include /usr/local/openresty/nginx/websites/*/conf.d/*.nginx.conf;` 加载站点配置。可读写是为了支持 website 实例执行 Lua 脚本、写入访问/错误日志等场景；宿主机上对应目录与文件的属主/权限仍需允许容器内 OpenResty 进程写入；
- 默认 website 实例完整放置在角色 `files/websites/` 下（当前含 `default_server/conf.d/default_server.nginx.conf`），由角色整目录复制到 `openresty_data_dir/websites/`（`install` 时已存在文件不覆盖，`update` 时覆盖）。默认站点：443 端口 `ssl_reject_handshake on` 拒绝 TLS 握手、不暴露证书；80 端口通过 OpenResty Lua 动态返回展开的 JSON 对象（`client_ip`、`request_line` 原始请求行字符串、`request_headers` 全部请求头、`response_headers` 全部实际响应头，键按字典序排列）。头列表由 `ngx.req.get_headers(200, true)` / `ngx.resp.get_headers(200, true)` 动态遍历生成（上限 200 个头、保留原始头名，同名多头输出为数组），并通过 `cjson.encode_escape_forward_slash(false)` 避免 `/` 被转义为 `\/`；响应体在 `body_filter` 阶段生成，因此响应头包含 nginx 生成的 `Date` / `Server` / `Transfer-Encoding` 等头，且采用 chunked 传输（清除了 `Content-Length`）。该默认站点含 IPv6 `listen [::]:...`，需要宿主机与容器支持 IPv6（或在自定义配置中按需调整）。

默认端口映射：宿主机 `80 → 80`、`443 → 443`、`9980 → 9980`（VTS `/metrics`）。

## 变量

| 变量 | 来源 / 默认值 | 说明 |
| --- | --- | --- |
| `ap_action` | 必填 | 动作：`install` / `update` / `remove` / `delete` |
| `ap_fact_path` | 未设置时按 `/etc/ansible/facts.d` | 本地 JSON fact 写入目录；如需自定义，须与 play 的 `fact_path` 关键字设为同一路径 |
| `openresty_fact_name` | 必填，无默认值 | 本地 fact 名称（不含 `.fact` 后缀） |
| `openresty_action` | `{{ ap_action }}` | 角色动作，默认取自 `ap_action` |
| `openresty_fact_path` | `{{ ap_fact_path \| default('/etc/ansible/facts.d') }}` | fact 写入目录 |
| `openresty_image` | `yuhais/openresty:1.31` | 容器镜像 |
| `openresty_container_name` | `openresty` | 容器名 |
| `openresty_data_dir` | `/data/container/{{ openresty_container_name }}` | 宿主机数据目录，随容器名变化 |
| `openresty_project_name` | `{{ openresty_container_name }}` | Compose 项目名，随容器名变化 |
| `openresty_http_port` | `80` | HTTP 宿主机端口 |
| `openresty_https_port` | `443` | HTTPS 宿主机端口 |
| `openresty_metrics_port` | `9980` | VTS 指标宿主机端口 |
| `openresty_labels` | `[]` | 用户自定义/覆盖标签（数组，`[{key, value}]`） |

## 容器标签

标签数组元素结构为 `{key: <标签名>, value: <标签值>}`，渲染到 Compose 文件的 `services.openresty.labels`。

内置默认标签 `openresty_default_labels` 定义在 `roles/openresty/vars/main.yml`（角色 vars，优先级高于 play vars / playbook vars / inventory vars，不会被剧本级变量覆盖，也不作为对外参数暴露）：

| Key | 默认值 | 用途 |
| --- | --- | --- |
| `Team` | `""` | 资源责任团队 |
| `Environment` | `Development` | 资源所处 SDLC 阶段 |
| `Project` | `""` | 归属项目 |
| `Application` | `""` | 项目中的应用组件 |
| `CostCenter` | `""` | 成本归集 |
| `ManagedBy` | `ansible` | 固定值，不可修改 |

合并规则：`openresty_default_labels + openresty_labels` 按 `key` 合并，**同名标签用户值优先于默认值**；`ManagedBy` 在合并后强制设为 `ansible`，用户即便指定该键也会被覆盖，无法修改。新 key 会追加到容器标签中。

示例：

```yaml
openresty_labels:
  - key: Environment
    value: Production
  - key: Project
    value: billing
  - key: Application
    value: api-gateway
  - key: CostCenter
    value: CC-1001
  - key: Team
    value: platform
```

对应生成的容器标签中 `Environment=Production`、`Project=billing`、`Application=api-gateway`、`CostCenter=CC-1001`、`Team=platform`、`ManagedBy=ansible`。

## Install 前冲突预检

仅在 `install` 且未被 fact 短路时执行，先于任何目录/文件写入；任一项不通过即报错退出，不写配置、不启动容器、不更新 fact：

1. **容器名冲突**：通过 `community.docker.docker_container_info` 检查名为 `openresty_container_name` 的容器是否存在；若存在但 Docker 标签 `com.docker.compose.project` 不等于 `openresty_project_name`，判定为外来容器冲突。属于本 Compose 项目的同名容器视为已有部署，不报错。
2. **端口冲突**：通过 `ss -H -lnt` 收集宿主机 TCP 监听端口，与 `openresty_http_port` / `openresty_https_port` / `openresty_metrics_port` 求交集；其中由本 Compose 项目已有同名容器发布的宿主机端口（`NetworkSettings.Ports`）会被排除，避免 fact 丢失后重复安装误报。其余被占用端口或三个请求端口自身重复均会报错，并列出冲突端口。

预检不修复冲突：需调整 `openresty_container_name` / 端口变量，或清理占用容器/进程后重试。

## 动作与 fact

本地 JSON fact 路径为 `{{ openresty_fact_path }}/{{ openresty_fact_name }}.fact`（权限 `0644`，不可执行），由 `templates/fact.json.j2` 渲染生成，作为资源暴露途径供其它 playbook 通过 `ansible_local[openresty_fact_name]` 读取。字段名统一采用大驼峰：

| 字段 | 说明 |
| --- | --- |
| `Action` | 最近一次成功动作：`install` / `update` / `remove` |
| `DockerCompose` | `community.docker.docker_compose_v2` 部署返回值原样保存（`actions`、`containers`、`images` 等） |
| `ResourceTags` | 生效的容器标签 map（默认标签与用户标签合并结果，`ManagedBy=ansible`） |
| `RunInfo` | 运行信息：`DeploymentMode`、`ContainerName`、`ComposeProject`、`ComposeFile`、`Image`、`RestartPolicy`、`PortMappings`、`VolumeMappings` |
| `OutPut` | 资源返回值（抽象层，供其它项目直接获取）：`HttpPort`、`HttpsPort`、`WebsitesHostDir`、`WebsitesContainerPath` |
| `Notify` | 该实例可用的 handler 注册名数组 `[{name, describe}]`；`name` 随 `openresty_container_name` 变化，`describe` 为用途说明 |

示例（默认配置）：

```json
{
  "Action": "install",
  "DockerCompose": { "actions": [], "containers": [], "images": [] },
  "ResourceTags": {
    "Team": "",
    "Environment": "Development",
    "Project": "",
    "Application": "",
    "CostCenter": "",
    "ManagedBy": "ansible"
  },
  "RunInfo": {
    "DeploymentMode": "docker_compose_v2",
    "ContainerName": "openresty",
    "ComposeProject": "openresty",
    "ComposeFile": "/data/container/openresty/docker-compose.yml",
    "Image": "yuhais/openresty:1.31",
    "RestartPolicy": "unless-stopped",
    "PortMappings": [
      { "HostPort": 80, "ContainerPort": 80, "Protocol": "tcp" },
      { "HostPort": 443, "ContainerPort": 443, "Protocol": "tcp" },
      { "HostPort": 9980, "ContainerPort": 9980, "Protocol": "tcp" }
    ],
    "VolumeMappings": [
      {
        "HostPath": "/data/container/openresty/websites",
        "ContainerPath": "/usr/local/openresty/nginx/websites",
        "ReadOnly": false
      }
    ]
  },
  "OutPut": {
    "HttpPort": 80,
    "HttpsPort": 443,
    "WebsitesHostDir": "/data/container/openresty/websites",
    "WebsitesContainerPath": "/usr/local/openresty/nginx/websites"
  },
  "Notify": [
    {
      "name": "Restart openresty container",
      "describe": "重启 openresty 容器以加载新增或变更的 website 实例"
    }
  ]
}
```

其它 playbook 读取示例：`ansible_local[openresty_fact_name].OutPut.WebsitesHostDir`、`ansible_local[openresty_fact_name].Notify`。

| 动作 | 行为 | fact |
| --- | --- | --- |
| `install` | 冲突预检通过后拉取镜像并启动；若 fact 已为 `install` / `update` 则仅跳过本角色任务（含预检） | 写入 `Action: install` |
| `update` | 拉取最新镜像并强制重建容器，覆盖 compose 文件与 `files/websites/` 默认实例文件 | 强制覆盖为 `Action: update`（不校验旧 fact，可直接修复非法 fact） |
| `remove` | `docker compose down`，保留 `openresty_data_dir` 数据 | 保留并更新为 `Action: remove`，其余资源字段沿用旧 fact |
| `delete` | `docker compose down` 并删除 `openresty_data_dir` 全部数据 | 删除 fact 文件 |

仅在业务任务成功后提交或删除 fact；`remove` 后再次 `install` 会正常重新安装。仅在 `install` 时校验已有 fact，顶层 `Action` 非法时报错；从旧版小写 `action` 字段的 fact 迁移时，执行一次 `ap_action: update` 覆盖即可。

## Handlers（供其它 playbook 使用）

`handlers/main.yml` 的注册名按容器名动态生成：`Restart {{ openresty_container_name | default('openresty') }} container`（默认容器名时即 `Restart openresty container`）。同一名称与用途说明一起写入该实例 fact 的 `Notify` 数组（`[{name, describe}]`），其它 playbook 可从 `ansible_local[openresty_fact_name].Notify` 读取，无需硬编码。

handler 通过 `tasks/restart.yml` 调用 `community.docker.docker_compose_v2`（`state: restarted`，等价于 `docker compose restart`）：只重启现有容器、不重建、不拉取镜像，重启后会重新加载 `websites/` 下全部站点配置。该任务自带 `openresty_data_dir` / `openresty_project_name` 的回退默认值，也可被其它 playbook 直接 `include_tasks`。

其它 playbook 新增/修改 website 实例后触发重启（按 fact 中的注册名）：

```yaml
---
- name: Deploy example website instance
  hosts: sim-2
  gather_facts: true
  validate_argspec: true
  vars:
    ap_action: install
    openresty_fact_name: loadbalancer
  roles:
    - role: openresty
  tasks:
    - name: Add website config
      ansible.builtin.copy:
        src: example.nginx.conf
        dest: "{{ openresty_data_dir }}/websites/example/conf.d/example.nginx.conf"
        mode: "0644"
      notify: "{{ (ansible_local[openresty_fact_name].Notify | first).name }}"
```

同一台主机部署多个容器时，通过各自的 fact 区分 notify 注册名，例如 `openresty_fact_name: loadbalancer` 对应 `Restart loadbalancer container`，`openresty_fact_name: gateway` 对应 `Restart gateway container`。

约定与 Ansible 限制：

- **每个实例使用独立 play**：Ansible 的 handler 名称在 play 加载早期模板化，且名称/listen 主题为 play 级全局命名空间；同一 play 中多次加载本 role 时同名 handler 会互相覆盖，只有最后加载的生效。因此多实例请在各自的 play 中加载本 role，并在 play vars / extra vars / inventory 中提供 `openresty_container_name`、`openresty_fact_name` 以及自定义的数据目录、项目名与端口，确保 handler 名称唯一且解析正确。
- 触发该 handler 的 play 需加载 `openresty` role，以获得 handler 定义及 `openresty_data_dir` / `openresty_project_name` 等变量，并满足角色参数要求（`openresty_fact_name` 必填、`ap_action` 有效）。已部署主机传 `ap_action: install` 会由 fact 短路，仅注册 handler、不执行部署任务；若同一 play 自定义了 `openresty_container_name` / `openresty_data_dir` / `openresty_project_name`，需与已部署实例保持一致。
- handler 默认在 play 结束时执行，多个任务 notify 同一 handler 只执行一次；需要立即生效时在任务后加 `- ansible.builtin.meta: flush_handlers`。
- 通过 handler 重启不会修改本角色的 fact `Action`；如需记录 openresty 角色级的 `update` 动作，另行执行本角色的 `ap_action: update`。

## 使用示例

示例 playbook 位于 `playbooks/deploy.yml`（同目录 `deploy.meta.yml` 为参数规格，要求 ansible-core ≥ 2.20）。连接用户与提权方式由调用方 inventory 决定，需具备访问 Docker 守护进程、写入 `openresty_data_dir` 与 `openresty_fact_path` 的权限。

```bash
ansible-playbook -i inventory/hosts.ini roles/openresty/playbooks/deploy.yml \
  -e '{"ap_action": "install", "openresty_fact_name": "openresty"}'
```

按仓库非标准布局运行时，需先按根目录 `readme.md` 将本角色及依赖安装到 Ansible 的 `roles_path` / `collections_path`。

## 环境说明

已确认部署环境为 CentOS/RHEL 9 x86_64、执行环境 ansible-core ≥ 2.20；当前为 Windows 开发环境且未安装 Ansible，未在本机执行语法检查、静态检查或试运行。
