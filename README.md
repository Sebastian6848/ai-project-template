# ai-project-template

> 开箱即用的通用 **AI Coding 规范与 Spec-Driven Development（SDD）** GitHub 模板仓库。
> 告别每次新建项目都写一堆规范文件的繁琐流程——点击 **Use this template** 即可直接开工，兼容 Codex、Claude Code、Cursor、Gemini CLI 等主流编程智能体。

---

## 为什么要做这个模板？

用 AI 写代码时，最常见的四个痛点是：

1. **换工具就得维护多份规范**：`AGENTS.md`、`CLAUDE.md` 各自写一套，改着改着就漂移。
2. **上下文爆炸与规范腐烂**：把所有规则、架构、流程塞进一个超大文件，不仅浪费 Token、稀释真正关键的红线，而且文档写完很快失真。
3. **流程一刀切**：修一行 Bug 也走重型流程，或者做跨模块大改却直接闷头写代码、没有边界与验收契约，最后越改越偏、自己给自己打满分。
4. **只靠自然语言提醒底线**：每次都得反复叮嘱“别提交 `.env`”“别直推 `main`”“按格式写 PR 描述”，既累又不可靠。

本模板用一套精简、分层、可落地的结构解决这四个问题。

---

## 设计思路

### 1. 单一事实源，跨工具通用

- 根目录 [AGENTS.md](AGENTS.md) 是**唯一** AI 工作规范与文档导航入口，严格控制在 **200 行以内**。
- 根目录 [CLAUDE.md](CLAUDE.md) 正文**只有一行**：`请严格遵循仓库根目录的 AGENTS.md。`（使用普通文件而非软链接，确保 Windows / macOS / Linux 均开箱即用）。
- 无论你或团队使用 Codex、Cursor、Gemini CLI 还是 Claude Code，永远只维护一份 `AGENTS.md`。

### 2. 渐进式披露（Progressive Disclosure）

根 `AGENTS.md` 只放**所有任务都用得到**的全局信息：项目简介、文档导航、单文件级验证命令、分级工作流与核心红线。其余长规范按领域拆分，Agent 按需取用：

| 文档 | 回答的核心问题 | 什么时候读 |
| :--- | :--- | :--- |
| [AGENTS.md](AGENTS.md) | 工作规则、常用命令与文档索引 | 每个会话入口 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 技术栈、模块边界、数据流与架构不变量 | 跨模块改动或架构设计前 |
| [docs/MISSION.md](docs/MISSION.md) | 产品定位、原则取舍与 Out of Scope（中小项目可并入 `ROADMAP.md` 后删除） | 规划、需求分歧或开新模块时 |
| [docs/ROADMAP.md](docs/ROADMAP.md) | 阶段规划与 Backlog（中小项目可合并承载 Mission） | 规划阶段任务或更新进度时 |
| [docs/GIT.md](docs/GIT.md) | Git 红线、分支、提交、PR 与并行 worktree 规范 | 涉及分支、提交、PR 或多 Agent 协作时 |
| [docs/SPEC.md](docs/SPEC.md) | 任务分级标准、单文件模板与 SDD 三件套模板 | 写 Spec 或开启大改时 |
| [docs/DESIGN.md](docs/DESIGN.md) | 前端视觉风格与 Design Tokens（纯后端/CLI 可删） | 涉及界面或组件开发时 |
| [docs/TECH_DEBT.md](docs/TECH_DEBT.md) | 已知问题与技术债跟踪 | 探索老模块、评审或重构时 |
| [docs/decisions/0000-template.md](docs/decisions/0000-template.md) | ADR 极简模板，沉淀关键技术取舍 | 做出或查阅重要架构决策时 |

### 3. 慢变量与快变量分离

- **慢变量**（半年到一年很少大改）：`ARCHITECTURE.md` 中的顶层依赖方向与不变量、`docs/MISSION.md` 中的产品定位与 `Out of Scope`（中小项目也可合并至 `docs/ROADMAP.md` 顶部）。少写易过时的完整目录树和带行号的代码链接，保持高信噪比。
- **快变量**（随迭代持续变化）：阶段进度放 `docs/ROADMAP.md` 下半部分，具体功能契约放 `docs/specs/`；遇到重复踩坑再按目录就近补充子目录 `AGENTS.md`。

### 4. 三级分流 + 垂直切片 SDD

按任务体量选择最轻量的流程，不给小改动徒增仪式感：

| 任务类型 | 判定标准 | 流程 |
| :--- | :--- | :--- |
| **修 Bug / 小微调** | 缺陷修复、文案或配置微调、无新增业务规则 | 不新建 Spec；优先复现测试驱动，必要时同步更新既有 Spec |
| **局部重构 / 中小改动** | 单模块、单会话可闭环、不涉 Schema 或跨模块契约 | 在 `docs/specs/` 建单文件（**≤ 30 行**），走「范围与验收 → 开发自测 → 提 PR」3 步，合并后移入 `docs/specs/archive/` 或删除 |
| **新模块 / 跨模块大改** | 多模块联动、涉数据库迁移/公共 API、需多会话推进 | 在 `docs/specs/<编号>-<模块名>/` 建 `requirements.md`、`plan.md`、`validation.md` 三件套，按**垂直切片**推进完整 SDD 流程 |

### 5. 独立盲测 + 人类把关合并

- **防作弊验收**：大改实现完成后，交由**新会话或独立 Subagent** 仅读取 `validation.md` 与 `git diff` 执行验收，避免写代码的 Agent 自己给自己打满分。
- **统一合并策略**：所有 PR 均须在 **CI 全绿、无合并冲突后等待人类开发者确认合并**；Agent 严禁自行合并或绕过检查。

### 6. 能用工具强制的，不靠自然语言赌

- [.gitignore](.gitignore)：预置 `.worktrees/`、`.env` / `.env.*`（保留 `.env.example`）、私钥、日志与常见语言构建产物，避免误提交。
- [.github/pull_request_template.md](.github/pull_request_template.md)：使用 `gh pr create` 或网页提 PR 时自动预填「内容与目的 / 验证证据 / 风险与回滚说明 / 自查清单」。
- [.github/workflows/guardrails.yml](.github/workflows/guardrails.yml)：开箱即用的确定性门禁，包含：
  - 禁用文件检查（拦截误追踪的 `.env*`、`.worktrees/`、私钥文件）
  - 核心规范文件存在性检查
  - 开源 MIT 版 Gitleaks CLI `v8.30.1` 敏感信息扫描（SHA256 校验、`--redact` 脱敏，无需 `GITLEAKS_LICENSE`，个人与组织仓库均可免费使用）
  - 默认通过的 `verify` 占位任务（内置 Node.js/pnpm、Python/uv、Go、Rust 注释模板，初始化时取消注释即可启用真实 CI）

---

## 目录结构

```text
.
├── AGENTS.md                        # AI 唯一规范入口（< 200 行）
├── CLAUDE.md                        # 单行转发至 AGENTS.md（兼容 Claude Code）
├── ARCHITECTURE.md                  # 系统架构、技术栈与核心不变量
├── README.md                        # 当前模板介绍（新项目初始化时由 Agent 重写为项目说明）
├── .gitignore                       # 预置 .worktrees/、.env* 等忽略项
├── docs/
│   ├── MISSION.md                   # 产品定位、取舍与 Out of Scope（中小项目可并入 ROADMAP.md）
│   ├── ROADMAP.md                   # 阶段规划与 Backlog（中小项目可合并承载 Mission）
│   ├── GIT.md                       # Git 红线、分支、提交、PR 与 worktree 规范
│   ├── SPEC.md                      # 三级分流表、精简模板、SDD 三件套与 archive 约定
│   ├── DESIGN.md                    # 前端视觉与 Design Token 模板（非前端项目可删）
│   ├── TECH_DEBT.md                 # 已知问题与技术债
│   ├── specs/
│   │   ├── .gitkeep                 # 保持空目录被 Git 追踪
│   │   ├── archive/                 # 已合并单文件 Spec 归档目录（含 .gitkeep）
│   │   ├── 01-feature-name.md       # 功能实现过程
│   │   └── 02-feature-name/            
|	│       ├── plan.md              # 包含一系列编号的任务组
|	│       ├── requirements.md      # 说明项目范围、决策依据及背景信息
|	│       └── validation.md        # 定义如何验证实现是否成功，以及是否满足合并条件
│   └── decisions/
│       └── 0000-template.md         # ADR 极简模板
└── .github/
    ├── pull_request_template.md     # 自动预填 PR 描述格式
    └── workflows/
        └── guardrails.yml           # 确定性门禁与占位 Lint/Test 流水线
```

---

## 如何使用

### 方式一：新建项目（推荐）

1. **用模板创建仓库**：点击本页右上角 **Use this template → Create a new repository**，然后 `git clone` 到本地。
2. **用 AI Agent 一键初始化**：打开新仓库，把下方「通用初始化提示词」直接复制发给你的 Agent（Codex / Claude Code / Cursor / Gemini CLI 等），只需对齐顶层设计与功能需求，技术选型与文档裁剪由 Agent 自行决策。
3. **配置 GitHub 分支保护**：按下方 [如何保护 `main` 分支](#protect-main) 逐项勾选即可（禁止直推与强推、要求 `Guardrails` 检查全绿、默认 Squash Merge）。

#### 通用初始化提示词（直接复制粘贴）

```text
这是一个基于 ai-project-template 创建的新项目仓库，请先通读 AGENTS.md、ARCHITECTURE.md、docs/MISSION.md、docs/ROADMAP.md、docs/GIT.md、docs/DESIGN.md 和 .github/workflows/guardrails.yml，然后帮我完成项目初始化。

请严格按职责分工执行（我只负责顶层设计与功能需求，技术与文档组织细节由你自行决策）：
1. 【仅向我确认顶层设计与功能需求】（若我已提前给出则跳过对应项）：
   - 项目名称、一句话定位、目标用户与核心使用场景
   - 核心原则取舍（Trade-offs）与明确不做（Out of Scope）
   - 核心功能需求与首期 MVP 闭环期望（以及任何硬性外部约束，如部署环境、合规要求、既有系统对接）
   - 目标 GitHub 仓库 owner/repo（仅在我需要修改 docs/GIT.md 默认归属 Sebastian6848 时说明）
2. 【由你自行决策并直接落盘】：
   - 技术栈与工具链：基于上述需求自主选定成熟稳定的运行时、框架、包管理器、测试/Lint/类型检查工具（优先主流方案、克制依赖），写入 AGENTS.md（优先单文件/单测级命令，严控 200 行以内）与 ARCHITECTURE.md（鸟瞰图、技术栈、核心数据流、代码地图与架构不变量）
   - 文档裁剪：根据项目规模与演进预期自行决定是否独立保留 docs/MISSION.md（中大型/长期演进项目独立保留并删去 docs/ROADMAP.md 中重复的 Mission 章节；中小项目并入 docs/ROADMAP.md 顶部后删除 docs/MISSION.md 并同步清理引用）；根据需求是否包含前端 UI 自行决定保留或删除 docs/DESIGN.md（同步更新引用）
   - 填写 Mission 与 docs/ROADMAP.md 的 Milestone 1 初始阶段规划；若目标仓库 owner 变更，同步更新 docs/GIT.md
   - 在 .github/workflows/guardrails.yml 的 verify 任务中启用真实校验命令，并按所选技术栈精简 .gitignore
   - 将根目录 README.md 重写为本项目面向人类的正式说明（项目简介、核心特性、环境要求、快速启动与文档导航），移除原模板介绍内容
3. 【校验与汇报】：
   - 检查所有 Markdown 相对链接与 YAML 语法
   - 简要汇报你的技术选型、文档裁剪理由及改动摘要（若有重要权衡请标注供我复核），并提醒我需要在 GitHub Settings 中手动开启的分支保护项
```

### 方式二：存量老项目渐进接入

老项目不需要推倒重来，也不必提前为所有历史模块补写 Spec——坚持“先搭骨架，动哪块、补哪块”：

1. 将 `AGENTS.md`、`CLAUDE.md`、`ARCHITECTURE.md`（以及按需选择 `docs/GIT.md`、`docs/SPEC.md`、`docs/TECH_DEBT.md`、`docs/decisions/0000-template.md`、`.github/`）复制到老仓库。
2. 把下方提示词复制给 Agent，让它基于现有代码生成精简初稿（不改动任何业务代码）。

#### 存量项目接入提示词（直接复制粘贴）

```text
我刚把 AI Coding 规范模板接入当前存量仓库。请先只读扫描仓库结构、依赖配置、CI 脚本与现有测试/Lint 命令，严禁修改任何业务代码。

然后帮我完成最小化初始化：
1. 依据仓库真实工具链更新 AGENTS.md（项目概述、文档导航、单文件级验证命令与明确红线，严控在 200 行以内；不适用或尚未引入的文档链接请清理或标注）
2. 基于现有代码生成精简版 ARCHITECTURE.md（只写稳定模块职责、依赖方向、一条核心数据流、架构不变量与横切关注点，不要贴完整目录树）
3. 检查 .gitignore 是否已包含 .worktrees/ 与 .env*，缺失则补充建议
4. 不要提前为未改动的老模块批量补写 docs/specs/；若发现明显坑点可记录到 docs/TECH_DEBT.md
5. 完成后列出你基于代码推断出的事实与需要我人工确认的事项
```

---

<a id="protect-main"></a>
### 附：如何保护 `main` 分支（GitHub Rulesets 逐项步骤）

> **前置提醒**：
> - 请先让仓库的 **Actions** 至少成功跑完一次 `Guardrails` 工作流，否则下面搜索必需检查项时会找不到名字。
> - GitHub Free 账号下，**公开仓库**可免费启用分支保护；**私有仓库**需要 GitHub Pro / Team / Enterprise 才强制生效。

1. **打开规则页面**：进入你的 GitHub 仓库 → **Settings** → 左侧菜单 **Rules** → **Rulesets** → 点击右上角 **New ruleset** → 选择 **New branch ruleset**。
2. **填写基本信息**：
   - **Ruleset Name**：填 `protect-main`
   - **Enforcement status**：选 **Active**（务必选 Active，选 Disabled 不会生效）
   - **Bypass list**：**留空**（确保所有直推/强推都被拦截，包括使用你账号 token 的 Agent）
3. **指定目标分支**：在 **Target branches** 栏点击 **Add target** → 选择 **Include default branch**（默认即 `main`；也可以选 **Include by pattern** 填入 `main`）。
4. **勾选分支保护规则（Branch rules）**：
   - [x] **Restrict deletions**：禁止删除 `main` 分支。
   - [x] **Block force pushes**：禁止 `git push --force`。
   - [x] **Require a pull request before merging**：强制所有改动通过 PR 合入：
     - **Required approvals**：**单人仓库填 `0`**（GitHub 不允许自己审批自己的 PR，填 `1` 会导致你自己也无法合并！）；**2 人及以上团队填 `1`**。
     - **Allowed merge methods**（若该项可见）：仅勾选 **Squash**。
   - [x] **Require status checks to pass**：点击 **Add checks**，搜索并勾选以下两项：
     - `Repo Guardrails & Secret Scan`
     - `Lint, Typecheck & Test (Placeholder)`（如果初始化时 Agent 修改了 `.github/workflows/guardrails.yml` 中的 `verify` 任务名，请搜新名称）
     - *可选*：`Require branches to be up to date before merging`（多人协作建议勾选，单人嫌麻烦可不勾）。
5. **点击页面底部 Create** 保存规则。
6. **顺手设置 Squash Merge 与自动删分支**（推荐）：回到 **Settings → General**，下拉到 **Pull Requests** 区块：
   - 只勾选 **Allow squash merging**（取消勾选 `Allow merge commits` 与 `Allow rebase merging`）
   - 勾选 **Automatically delete head branches**（PR 合并后自动清理远程任务分支）

> **老版本界面说明**：如果你更习惯旧版入口，也可以在 **Settings → Branches → Add branch protection rule** 中配置，Branch name pattern 填 `main`，勾选的选项含义完全一致。

> **关于模板仓库本身**：如果你是基于本仓库二次维护自己的模板仓库，还需在 **Settings → General** 最上方勾选 **Template repository**（子项目仓库不要勾选）。
