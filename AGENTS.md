# AGENTS.md

> 本仓库的唯一 AI 工作规范与文档导航入口。局部模块规则可按需就近放入对应子目录的 `AGENTS.md`（离编辑文件越近优先级越高）。

## 1. 项目概述

- **项目名称**：`[项目名称]`
- **一句话定位**：`[用 1-3 句话说明项目解决什么问题、最终目标是什么、最核心的约束是什么]`
- **当前阶段**：`[例如：MVP 开发中 / 维护期]`

## 2. 文档导航

采用渐进式披露原则，请按当前任务需要阅读对应文档：

- 项目启动与环境配置：[README.md](README.md)
- 系统架构、技术栈与核心不变量（跨模块改动前必读）：[ARCHITECTURE.md](ARCHITECTURE.md)
- 产品定位、原则取舍与 Out of Scope（中小项目可并入 `ROADMAP.md` 后删除）：[docs/MISSION.md](docs/MISSION.md)
- 阶段规划与 Backlog（中小项目可合并承载 Mission 章节）：[docs/ROADMAP.md](docs/ROADMAP.md)
- Git 红线、分支、提交、PR 与 worktree 规范：[docs/GIT.md](docs/GIT.md)
- Spec 分级标准、单文件模板与 SDD 三件套模板：[docs/SPEC.md](docs/SPEC.md)
- 前端视觉风格与 Design Tokens（纯后端/CLI 项目可删除）：[docs/DESIGN.md](docs/DESIGN.md)
- 功能需求与实施记录：`docs/specs/`（已合并单文件归档至 `docs/specs/archive/`）
- 历史架构决策记录（ADR）：`docs/decisions/`（模板见 [docs/decisions/0000-template.md](docs/decisions/0000-template.md)）
- 已知问题与技术债：[docs/TECH_DEBT.md](docs/TECH_DEBT.md)

## 3. 常用命令

> 初始化项目时替换为实际命令；优先提供单文件/单测命令以缩短自检闭环。

- **包管理 / 安装依赖**：`[例如：pnpm install | uv sync | go mod download]`
- **单文件类型检查**：`[例如：pnpm tsc --noEmit <file> | uv run mypy <file>]`
- **单文件 Lint 与格式化**：`[例如：pnpm eslint --fix <file> | uv run ruff check --fix <file>]`
- **运行单个测试**：`[例如：pnpm vitest run <test-file> | uv run pytest <test-file> | go test ./pkg/foo]`
- **全量校验（提交前必过）**：`[例如：pnpm lint && pnpm tsc --noEmit && pnpm test]`
- **本地构建 / 启动**：`[例如：pnpm build / pnpm dev]`

## 4. 开发工作流

默认采用 Spec-Driven Development（SDD）。收到开发任务后，在授权范围内主动推进闭环，无需用户逐步提醒或重复确认常规操作。

### 4.1 任务判断与分级流程

- **只读任务**：直接调查、分析与回答，不修改文件。
- **修 Bug / 小微调**（缺陷修复、文案或配置微调、无新增业务规则）：跳过 SDD；优先编写复现失败情况的测试，在不削弱测试的前提下修复并验证。若改变了已有 Spec 描述的行为，同步更新对应文档。
- **局部重构 / 中小改动**（单模块内、单次会话可闭环、不涉及数据库 Schema 或跨模块公共接口变更）：跳过 9 步完整流程；在 `docs/specs/` 下参考 [docs/SPEC.md](docs/SPEC.md) 的精简模板新建单文件 `[编号]-[功能名称].md`，按「写清范围与验收 → 开发与自测 → 按 `docs/GIT.md` 提交 PR」3 步完成，PR 合并后移入 `docs/specs/archive/` 或删除。
- **新模块 / 跨模块大改**（跨多模块联动、涉及数据库迁移/公共 API 契约变更、或需拆成多会话推进）：执行 4.2 完整 SDD 流程，在 `docs/specs/` 下建立模块级目录与三件套。
- **重大架构、数据及兼容性变更**：动手前必须先向人类开发者确认关键决策与实现方案。

### 4.2 SDD 标准流程（仅大改 / 新模块启用）

1. **Understand**：阅读 [ARCHITECTURE.md](ARCHITECTURE.md)、[README.md](README.md)、[docs/MISSION.md](docs/MISSION.md)（若已并入 `ROADMAP.md` 则跳过）、[docs/ROADMAP.md](docs/ROADMAP.md) 及相关代码与已有 Spec，恢复上下文。
2. **Clarify**：自行查证可从代码库获取的事实；涉及通用基础设施或复杂技术选型时，优先调研成熟开源库与现有依赖。仅关键需求与顶层架构向人类确认，实现细节自行决策。
3. **Setup**：按 [docs/GIT.md](docs/GIT.md) 基于最新基准创建独立任务分支与开发环境（并行写入时使用隔离 worktree）。
4. **Specify**：依据 [docs/ROADMAP.md](docs/ROADMAP.md) 在 `docs/specs/<编号>-<模块名>/` 下创建或更新 `requirements.md`、`plan.md`、`validation.md`（规范见 [docs/SPEC.md](docs/SPEC.md)），按垂直切片拆解任务组。
5. **Implement**：每次聚焦完成 `plan.md` 中的一个任务组（涉及前端时先阅读 [docs/DESIGN.md](docs/DESIGN.md)）；优先测试驱动，验证通过后更新进度并按规范提交。大模块建议按任务组拆分独立分支与 PR。
6. **Validate**：由独立的 Subagent 或新会话仅依据 `validation.md` 与 `git diff` 执行盲测验收，避免上下文污染。
7. **Deliver**：按授权与 [docs/GIT.md](docs/GIT.md) 推送分支、创建 PR（自动套用 `.github/pull_request_template.md`），跟踪 CI 并处理审查反馈。
8. **Replan**：同步更新相关文档、[docs/ROADMAP.md](docs/ROADMAP.md) 状态与 [docs/TECH_DEBT.md](docs/TECH_DEBT.md)，重要架构取舍记入 `docs/decisions/`。
9. **Report**：汇报实际改动、验证证据、Git 状态与剩余风险；**CI 全绿且无合并冲突后等待人类开发者确认合并**。

### 4.3 自主执行原则

- 需求明确且风险可控时连续推进，不等待例行批准。
- 需求变化时同步更新 Spec 与实现。
- 只有实际验证通过后，才能将任务标记为完成。
- 不得通过削弱测试、跳过验证、使用 `--no-verify` 或降低验收标准换取通过。
- 同一错误连续修复 3 次仍未解决、缺少必要权限、发生不可恢复的环境问题或需要关键决策时，保留现场并请求人类介入。
- 不得超出用户授权范围或擅自扩大任务目标。
- 未满足合并条件时不得合并，未实际完成时不得声称完成。

## 5. 项目约束与红线

- **目录整洁**：按模块职责分级存放，不在单个目录下堆放大量孤立文件。
- **优先复用**：保持最小必要改动；实现前先检索仓库已有实现，避免同一功能出现多套写法。
- **易维护与配置外置**：严禁硬编码链接、IP、API Endpoint 或环境差异配置，统一通过配置模块/环境变量注入；模块保持高内聚、低耦合（Deep Modules）。
- **安全与生成产物**：严禁写入或提交任何 API Key、密码、私钥或个人敏感数据；不要手动修改自动生成文件（如有，请在初始化时补充路径与重新生成命令）。
- **规则演进**：仅在 AI 重复犯错或工具链变更时补充本文件，严格控制根 `AGENTS.md` 在 200 行以内。
