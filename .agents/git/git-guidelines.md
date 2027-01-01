# Git 工作规范（git-flow）

本规范规定 git-flow 分支模型、提交信息、合并、发布与修复流程。小步提交、提交前自审与变更可回滚要求见 [编程基线](../coding/coding-guidelines.md)。

## 分支模型

```text
main ─────────────────────●───────────────────────●─────────▶ 生产（只接收 release/*、hotfix/*）
  ▲                       │                       │
  │                       │                       │
develop ──●───●───●───●───●───●───●───●───●───●───●───●─────▶ 集成（只接收 feature/* 与回合并）
            ╲   ╱             ╲               ╱
             feature/*         release/* ─────┘

main ──●────────────────────────────●─────▶ 生产
        ╲                          ╱
         hotfix/* ─────────────────┘（同时回合并到 develop）
```

## 分支职责与命名

全部分支名使用小写 ASCII、连字符分隔，禁止空格、下划线、中文与无意义缩写；带工单号时以工单号开头便于追溯。

| 分支 | 角色与允许内容 | 来源 → 去向 | 命名示例 |
| --- | --- | --- | --- |
| `main` | 生产分支，任何时刻可部署、可发布；仅经 PR/MR 更新，禁止直接提交与 fast-forward 合并（兼容历史 `master`，规则不变） | 仅接收 `release/*`、`hotfix/*` | `main` |
| `develop` | 集成分支，下个版本的集成基线；仅经 PR/MR 更新，禁止直接提交 | 接收 `feature/*`，以及 `release/*`、`hotfix/*`、`main` 的回合并 | `develop` |
| `feature/*` | 功能开发；禁止合并到 `main` | `develop` → `develop` | `feature/<issue>-<简述>`，如 `feature/128-user-login` |
| `release/*` | 版本固化：版本号、CHANGELOG / 发布说明、发布阻塞缺陷修复；禁止新增功能 | `develop` → `main` + `develop` | `release/<MAJOR.MINOR.PATCH>`，如 `release/1.4.0` |
| `hotfix/*` | 生产阻断性缺陷修复，须附可复现的回归测试 | `main` → `main` + `develop` | `hotfix/<MAJOR.MINOR.PATCH>` 或 `hotfix/<issue>-<简述>`，如 `hotfix/1.4.1`、`hotfix/203-fix-token` |
| `support/*`（可选） | 旧版本维护：仅安全修复与向后兼容修复 | 从发布标签切出 → 修复后回合并到 `develop` | `support/<MAJOR.MINOR.x>`，如 `support/1.3.x` |

标签采用语义化版本并固定带 `v` 前缀：`v<MAJOR.MINOR.PATCH>`（如 `v1.4.0`），分支名不带 `v`；候选版本用 `v<MAJOR.MINOR.PATCH>-rc.<N>`。

## 硬约束

1. **受保护分支禁止直接写入**：`main`、`develop` 只能通过 PR/MR 更新；禁止直接 `push`、强推，禁止在受保护分支上 `rebase` 或 `commit --amend` 后推送。
2. **主干随时可发布**：`main` 上的每次合并必须通过完整 CI 且带有对应版本标签；禁止向 `main` 合入未通过验证的 `feature/*`。
3. **不得跨类型跳级合并**：分支来源与去向以上表为准。
4. **合并保留拓扑**：合入 `main` 必须使用 `--no-ff`（PR 中对应 Create a merge commit）；合入 `develop` 的 `feature/*` 统一使用 squash 或 `--no-ff`（PR 中对应 Squash and merge 或 Create a merge commit，默认 squash），同一仓库不得混用。
5. **双向同步不遗漏**：`release/*`、`hotfix/*` 合入 `main` 后，必须立即回合并到 `develop`（或等价回合并 `main` → `develop`），确保生产修复不丢失；冲突在 `develop` 解决，禁止为绕过冲突而改写 `main`。若发布分支的修复已先经 PR 并入 `develop`，须核对 `develop` 包含该分支全部提交，无需重复合并。
6. **标签只打在 `main`**：正式版本标签只打在 `main` 的合并提交上，格式 `v<MAJOR.MINOR.PATCH>`，不可移动、删除或复用；`release/*` 上可使用 `-rc.<N>` 候选标签。
7. **提交原子且不夹带**：一次提交只包含一个关注点；提交前自审 `git diff`，禁止 `git add .` / `git add -A` 无审暂存，不得夹带调试代码、敏感信息、构建产物、临时文件或无关格式化；行为变更须同步文档与配置样例。
8. **公共历史不可改写**：已推送到远端的分支禁止 `rebase` / `force push`；仅未被他人使用的私有 `feature/*` 可在合并前 `rebase` 到最新 `develop` 以清理提交历史。
9. **最小权限与可追溯**：禁止提交密钥、令牌、凭证与个人敏感数据；发现误提交不得仅用新提交覆盖，须立即轮换凭证并按仓库安全流程清理历史。
10. **Agent 本地自主、远端须确认**：AI Agent 可按分支职责表从规定基线自主创建或切换本地工作分支（`feature/*`、`release/*`、`hotfix/*`、`support/*`）并在其上提交；不得在 `main` / `develop` 上直接提交。推送、开 PR/MR、合并、打标签、删除分支或强推，均须先获得用户明确确认。

## 提交信息规范

采用 Conventional Commits，格式为 `<type>(<scope>)!: <subject>`，其中 `scope` 与 `!` 可选。

```text
<type>(<scope>)!: <subject>

<body>

<footer>
```

- **type**：`feat`（新功能）、`fix`（修复）、`docs`（文档）、`style`（仅格式，不改行为）、`refactor`（重构，不改行为）、`perf`（性能）、`build`（构建/依赖）、`ci`（CI 配置）、`test`（测试）、`chore`（其它杂务）、`revert`（回滚）。
- **scope**：受影响模块或组件的简短名词，如 `git`、`lambda`、`pulumi`；跨模块或全局时可省略。
- **subject**：祈使句、首字母小写、不加句号，不超过 72 字符，直接说明「做了什么」。
- **body**：可选，用空行与 subject 分隔，说明「为什么改、有什么影响」，每行不超过 72 字符。
- **footer**：可选；破坏性变更用 subject 中的 `!` 或 `BREAKING CHANGE: <说明>`（二者可并用）；关联工单用 `Closes #<issue>` / `Refs #<issue>`。
- **revert**：`revert: <被回滚的完整 subject>`，正文注明被回滚提交的 hash，优先用回滚提交而非改写历史。

示例：

```text
feat(git): add git-flow branch and commit rules

Define long-lived and temporary branches, merge policy and release
checklist so contributors and agents follow the same workflow.

Refs #42
```

```text
fix!: align version tag format with semver

BREAKING CHANGE: release tags must include the leading v (e.g. v1.4.0).
```

## 标准流程与命令

以下命令以 `origin` 为远端；执行前先 `git status` 确认工作区干净，且始终从最新基线切出分支。受保护分支只经 PR/MR 合并，本地命令仅准备并推送分支到 `origin`，不直接推送到 `main` / `develop`。

### 1. 功能开发（feature）

```bash
git checkout develop && git pull --ff-only origin develop
git checkout -b feature/128-user-login

# 小步提交：每完成一个可验证的关注点即提交
git add <具体文件>            # 禁止 git add . / git add -A 无审暂存
git commit -m "feat(auth): add user login"

# 合并前同步最新 develop（仅未被他人使用的私有分支可 rebase）
git fetch origin && git rebase origin/develop
git push -u origin feature/128-user-login

# 跑完本地格式、静态检查、测试与构建后开 PR：feature/* → develop
# 合并策略：squash（默认）或 --no-ff；合并后删除远端与本地分支
```

### 2. 发布准备（release）

```bash
git checkout develop && git pull --ff-only origin develop
git checkout -b release/1.4.0

# 仅做：版本号更新、CHANGELOG / 发布说明、发布阻塞缺陷修复
# 修复的缺陷先开 PR 同步到 develop，避免发布分支偏离过多
git commit -m "chore(release): bump version to 1.4.0"
git push -u origin release/1.4.0

# CI 与验收通过后开 PR：release/1.4.0 → main（--no-ff，Create a merge commit）
# 合并到 main 后在合并提交上打正式标签
git checkout main && git pull --ff-only origin main
git tag -a v1.4.0 -m "Release v1.4.0"
git push origin v1.4.0

# 立即将 release/1.4.0 回合并到 develop（开 PR，或以 main → develop 的 PR 等效回合并；
# 若缺陷修复已先行同步，核对 develop 含发布分支全部提交即可）
# 冲突在 develop 解决；合并后删除发布分支
```

### 3. 生产热修（hotfix）

```bash
git checkout main && git pull --ff-only origin main
git checkout -b hotfix/1.4.1

# 只修阻断性缺陷，附可复现的回归测试
git commit -m "fix(auth): reject expired tokens"
git push -u origin hotfix/1.4.1

# 验证通过后开 PR：hotfix/1.4.1 → main（--no-ff）
# 合并到 main 后打补丁版本标签
git checkout main && git pull --ff-only origin main
git tag -a v1.4.1 -m "Hotfix v1.4.1"
git push origin v1.4.1

# 立即开 PR 将 hotfix/1.4.1 回合并到 develop；合并后删除热修分支
```

### 4. 冲突与回滚

- 合并冲突必须在分支或 PR 中完整解决并跑通验证后提交，禁止整体覆盖或提交带冲突标记的合并结果。
- 已发布到 `main` 的错误版本：优先新建 `hotfix/*` 修复或 `git revert <merge-commit>` 生成回滚提交；禁止移动标签、强推 `main` 或删除远端标签。
- 未发布的 `feature/*`：关闭 PR 并删除分支，不污染 `develop`。

## 评审与门禁

- PR/MR 描述须包含：变更目的、涉及分支类型、验证命令与结果、回滚方式、关联工单。
- 评审人数：默认合入 `develop` ≥1 人、合入 `main` ≥2 人；团队人数不足时可在仓库保护规则中将 `main` 显式降为 1 人并保留评审记录。
- CI 门禁：格式化检查、静态分析、自动化测试、构建/打包，与本地检查命令一致；`main` 合并后须核对标签与版本号一致。
- 分支保护：对 `main`、`develop` 开启「禁止直接推送、禁止强推、要求 PR、要求状态检查通过、要求评审通过」。
- 临时分支生命周期：合并后及时删除；长期滞留的 `feature/*` 应定期同步 `develop`，超过两周未更新的由分支创建者清理或说明原因。

## Agent 工作流

- **读**：查看 `git status`、`git branch -a`、`git log --oneline -10` 与当前分支，确认所处流程阶段与既有提交风格。
- **判**：涉及受保护分支写入、跨类型合并或需确认的远端动作（推送、开 PR/MR、合并、打标签、删除分支、强推）时，先向用户确认。
- **改**：从规定基线切出工作分支后小步修改、一次一个关注点；可自主切分支与提交，不主动推送、开 PR/MR、合并、打标签或删除分支。
- **验**：实际运行项目要求的格式、静态分析、测试与构建命令，并检查 `git diff` 无敏感信息与无关产物。
- **报**：交付说明当前分支、改动文件、验证结果与遗留风险。

## 交付清单

- [ ] 当前分支符合流程阶段与命名约定，工作区无未解释的残留变更
- [ ] `main` / `develop` 无直接提交、强推或 fast-forward 合并；PR/MR 合并策略符合约定
- [ ] 分支来源与去向符合分支职责表；`release/*`、`hotfix/*` 已同步到 `main` 与 `develop`
- [ ] 正式标签只打在 `main` 且格式为 `v<MAJOR.MINOR.PATCH>`
- [ ] 提交符合 Conventional Commits，提交原子、无敏感信息与构建产物
- [ ] 本地格式、静态分析、测试、构建与 CI 门禁已实际执行并通过；PR 描述与评审人数满足要求
- [ ] 已合并临时分支已删除；交付说明列出分支、改动与遗留风险

## 参考

- Vincent Driessen, *A successful Git branching model*：<https://nvie.com/posts/a-successful-git-branching-model/>
- Conventional Commits：<https://www.conventionalcommits.org/>
- Semantic Versioning：<https://semver.org/>
