# sftp

L1 原子角色：基于 OpenSSH 内置 `internal-sftp` 在 Linux 服务器上创建**仅限 SFTP** 的专用用户，用于在指定目录上传与下载文件。

每个 SFTP 用户对应一份独立部署：专用 Linux 账户（shell 为 `nologin`）、独立的上传/下载目录、独立的 sshd drop-in 配置 `/etc/ssh/sshd_config.d/sftp-<username>.conf` 与独立的 JSON fact。需求中的配置文件名写作 `sftp-<username>-.conf`，本角色按常规文件命名实现为 `sftp-<username>.conf`（无尾部连字符）。

## 依赖与前置条件

- 目标主机已安装并运行 `openssh-server`（CentOS/RHEL 9 默认包含）。
- `/etc/ssh/sshd_config` 必须包含 `Include /etc/ssh/sshd_config.d/*.conf`（RHEL 9 默认已有）；`install` 前预检该行，缺失时直接报错，避免写入了配置却不生效。
- 全部任务使用 `ansible.builtin` 内置模块，无需额外 collection。
- 连接用户需具备 root 权限（创建用户、写 `/etc/ssh`、`sshd -t`、重载 sshd），由调用方 inventory / `become` 决定。

## 目录与权限

`sftp_ftp_dir` 是用户的**上传/下载目录**（属主为该用户，整目录可读写），默认 `/home/<sftp_username>/sftp/shared`；它的**上级目录**作为 sshd 的 `ChrootDirectory`（chroot 固定开启，调用方不可关闭）：

- 路径归一化：结尾的 `/` 会先被去掉再拆分，`/a/b/c/d` 与 `/a/b/c/d/` 视为同一目录；归一化后取 `dirname` 得到 chroot 目录（内部变量 `sftp_chroot_dir`），取 `basename` 得到目录名；
- `sftp_ftp_dir`（上传/下载目录）：属主 `用户:用户`、`0755`，用户登录后直接落在该目录（sshd `ForceCommand internal-sftp -d /<目录名>`，路径相对 chroot）；
- chroot 目录（上级）：属主 `root:root`、`0755`，用户可只读浏览（能 `cd ..` 上去看，但不能写），其自身路径组件满足 `ChrootDirectory` 硬性要求；
- chroot 目录不存在时由角色创建；用户 home 目录若在 chroot 路径上（默认路径即如此），会被强制改为 `root:root` `0755`（chroot 组件要求；用户 shell 为 `nologin`，home 不再由用户自由使用，不受影响）；
- `install` / `update` 时对 chroot 路径的每一级组件逐一 `stat` 校验（root 属主、非组/其他可写），不满足即报错，不写配置；
- 用户 shell 固定为 `/usr/sbin/nologin`：禁止远程 shell 登录；sshd Match 块同时禁用 TCP / X11 / agent 转发与隧道。

例：`sftp_ftp_dir: /data/container/v2fly1/tls/`（结尾斜杠会被去掉）→ chroot 为 `/data/container/v2fly1`（root 属主），上传/下载目录为 `/data/container/v2fly1/tls`（用户属主），certd 等客户端直接向 `/tls/` 写文件。

## 变量

| 变量 | 来源 / 默认值 | 说明 |
| --- | --- | --- |
| `ap_action` | 必填 | 动作：`install` / `update` / `remove` / `delete` |
| `ap_fact_path` | 未设置时按 `/etc/ansible/facts.d` | 本地 JSON fact 写入目录；如需自定义，须与 play 的 `fact_path` 关键字设为同一路径 |
| `sftp_fact_name` | 必填，无默认值 | 本地 fact 名称（不含 `.fact` 后缀），**同时即 SFTP 用户名**，须匹配 `^[a-z_][a-z0-9_-]*$`；在 play vars / extra vars / inventory 中显式指定 |
| `sftp_action` | `{{ ap_action }}` | 角色动作，默认取自 `ap_action` |
| `sftp_fact_path` | `{{ ap_fact_path \| default('/etc/ansible/facts.d') }}` | fact 写入目录 |
| `sftp_ftp_dir` | `/home/{{ sftp_username }}/sftp/shared` | 上传/下载目录（用户可写）；其上级目录为 chroot 目录，结尾 `/` 会被归一化去掉 |
| `sftp_enable_password` | `false` | 是否启用密码认证 |
| `sftp_password` | `""` | 登录密码；仅 `sftp_enable_password: true` 时生效，空值生成随机密码（见「认证方式」） |
| `sftp_enable_key` | `true` | 是否启用公钥认证 |
| `sftp_public_key_file` | `""` | 控制节点上的 OpenSSH 公钥文件路径（建议绝对路径）；`sftp_enable_key: true` 时必填，否则报错 |

除上述变量外，其余均为**内部固定变量**，定义在 `roles/sftp/vars/main.yml`（角色 vars 优先级高于 play vars / extra vars，调用方无法覆盖）：`sftp_username`（取 `{{ sftp_fact_name }}`，SFTP 用户名即 fact 名）、`sftp_user_home`（`/home/<sftp_username>`，处于 chroot 路径上时强制 root 属主）、`sftp_ftp_dir_normalized`（`sftp_ftp_dir` 去掉结尾 `/` 后的归一化路径）、`sftp_chroot_dir`（归一化路径的上级目录，即 sshd `ChrootDirectory`）、`sftp_ftp_dir_name`（归一化路径的目录名，登录后落在 `/<该目录名>`）、`sftp_user_shell`（`/usr/sbin/nologin`）、`sftp_sshd_service`（`sshd`）、`sftp_sshd_config_dir`（`/etc/ssh/sshd_config.d`），以及动作枚举 `sftp_valid_actions`。

## 认证方式

- **密码**（默认关闭）：开启后 Match 块允许 `PasswordAuthentication`。`sftp_password` 为空时在运行期生成 20 位随机密码——随机密码**不会打印、不会写入 fact 或任何日志**，仅作为「必须设置密码」的安全默认；需要真实可用的密码时，请显式指定 `sftp_password`（`install` / `update` 时设置）。密码散列时以用户名为盐，同一密码重复执行不产生无谓变更；`update` 时若开启了密码认证但未指定 `sftp_password`，密码会被重置为新的随机值。未开启密码认证时账户密码锁定为 `!`。
- **公钥**（默认开启）：`sftp_public_key_file` 指向控制节点上的公钥文件（可含多行），内容写入 `<sftp_user_home>/.ssh/authorized_keys`（属主该用户，`0700` / `0600`）。关闭密钥认证时删除 `authorized_keys` 并在 Match 块禁用 `PubkeyAuthentication`。
- **至少启用一种认证方式**：两者均为关闭时报错，避免创建一个无法登录的账户。
- 非法输入在任务前置断言中报错：用户名格式、上传/下载目录不可为文件系统根（必须存在上级目录作为 chroot）、认证组合、公钥文件缺失或为空等；不通过则不做任何写入。

## Install 前预检

仅在 `install` 且未被 fact 短路时执行，先于任何写入；任一项不通过即报错退出：

1. **sshd Include 预检**：`grep` 检查 `/etc/ssh/sshd_config` 是否包含 `Include /etc/ssh/sshd_config.d`；缺失时报错并提示先补充该行。
2. **chroot 组件校验**（`install` / `update`，在目录属主调整之后执行）：逐级 `stat` chroot 目录（`sftp_ftp_dir` 的上级）的所有路径组件，要求全部存在、root 属主、非组/其他可写；默认路径下 `/home/<username>` 已由角色调整为 root 属主，自定义路径需调用方保证父目录合规。

预检不修复冲突：需调整变量或目录权限后重试。

## 动作与 fact

本地 JSON fact 路径为 `{{ sftp_fact_path }}/{{ sftp_fact_name }}.fact`（权限 `0644`，不可执行），由 `templates/fact.json.j2` 渲染生成，供其它 playbook 通过 `ansible_local[sftp_fact_name]` 读取。字段名统一大驼峰：

| 字段 | 说明 |
| --- | --- |
| `Action` | 最近一次成功动作：`install` / `update` / `remove` |
| `RunInfo` | 运行信息：`Username`、`LoginShell`、`UserHome`、`ChrootDir`、`FtpDir`、`SshdConfigFile`、`SshdService`、`PasswordAuthEnabled`、`PublicKeyAuthEnabled` |
| `OutPut` | 资源返回值（抽象层，供其它项目直接获取）：`Username`、`ChrootDir`、`FtpDir`、`SshdConfigFile` |
| `Notify` | 该实例可用的 handler 注册名数组 `[{name, describe}]` |

示例（用户 `alice`，默认配置）：

```json
{
  "Action": "install",
  "RunInfo": {
    "Username": "alice",
    "LoginShell": "/usr/sbin/nologin",
    "UserHome": "/home/alice",
    "ChrootDir": "/home/alice/sftp",
    "FtpDir": "/home/alice/sftp/shared",
    "SshdConfigFile": "/etc/ssh/sshd_config.d/sftp-alice.conf",
    "SshdService": "sshd",
    "PasswordAuthEnabled": false,
    "PublicKeyAuthEnabled": true
  },
  "OutPut": {
    "Username": "alice",
    "ChrootDir": "/home/alice/sftp",
    "FtpDir": "/home/alice/sftp/shared",
    "SshdConfigFile": "/etc/ssh/sshd_config.d/sftp-alice.conf"
  },
  "Notify": [
    {
      "name": "Reload sshd service",
      "describe": "重载 sshd 以加载或移除 sftp-alice.conf"
    }
  ]
}
```

| 动作 | 行为 | fact |
| --- | --- | --- |
| `install` | 预检通过后创建用户/目录/公钥、写入 drop-in 配置并重载 sshd；若 fact 已为 `install` / `update` 则仅跳过本角色任务（含预检） | 写入 `Action: install` |
| `update` | 覆盖 drop-in 配置、重设密码/公钥、重建目录 | 覆盖为 `Action: update`（不校验旧 fact，可直接修复非法 fact） |
| `remove` | 删除 drop-in 配置并重载 sshd，**保留**用户账户、home 与 SFTP 目录数据 | 保留 fact 并更新 `Action: remove`，其余字段沿用旧 fact |
| `delete` | 删除 drop-in 配置、删除用户账户（含 home）、删除 `sftp_ftp_dir` 全部数据 | 删除 fact 文件 |

仅在业务任务成功后提交或删除 fact；`remove` 后再次 `install` 会正常重新安装。仅在 `install` 时校验已有 fact，顶层 `Action` 非法时报错。

## Handlers（供其它 playbook 使用）

`handlers/main.yml` 的注册名为 `Reload {{ sftp_sshd_service | default('sshd') }} service`（默认即 `Reload sshd service`），同一名称写入该实例 fact 的 `Notify` 数组。handler 通过 `tasks/reload.yml` 执行：先 `sshd -t` 校验整体配置合法性（失败则中止且不重载），再 `systemd` reload（不断开现有会话）。

其它 playbook 修改用户目录内容等场景如需重载 sshd（按 fact 中的注册名）：

```yaml
---
- name: Deploy SFTP user alice
  hosts: sim-2
  gather_facts: true
  validate_argspec: true
  vars:
    ap_action: install
    sftp_fact_name: alice
  roles:
    - role: sftp
  tasks:
    - name: Trigger sshd reload by registered name
      ansible.builtin.meta: flush_handlers
```

同一台主机部署多个 SFTP 用户时，请在各自的 play 中加载本角色，并提供各自的 `sftp_fact_name`，确保用户账户、配置文件、fact 与 handler 注册名互不冲突。

## 使用示例

示例 playbook 位于 `playbooks/deploy.yml`（同目录 `deploy.meta.yml` 为参数规格，要求 ansible-core ≥ 2.20）。调用时通过 `sftp_fact_name` 同时指定 fact 名与 SFTP 用户名：

```bash
ansible-playbook -i inventory/hosts.ini roles/sftp/playbooks/deploy.yml \
  -e '{"ap_action": "install", "sftp_fact_name": "alice", "sftp_public_key_file": "/abs/path/alice.pub"}'
```

指定目录 + 密码与公钥双开：

```bash
ansible-playbook -i inventory/hosts.ini roles/sftp/playbooks/deploy.yml \
  -e '{"ap_action": "install", "sftp_fact_name": "alice",
       "sftp_ftp_dir": "/data/sftp/alice", "sftp_enable_password": true,
       "sftp_password": "S3cret!", "sftp_enable_key": true,
       "sftp_public_key_file": "/abs/path/alice.pub"}'
```

按仓库非标准布局运行时，需先按根目录 `readme.md` 将本角色安装到 Ansible 的 `roles_path`。

## 环境说明

已确认部署环境为 CentOS/RHEL 9 x86_64、执行环境 ansible-core ≥ 2.20；当前为 Windows 开发环境且未安装 Ansible，未在本机执行语法检查、静态检查或试运行。
