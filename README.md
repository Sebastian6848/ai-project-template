# [项目名称]

`[一句话说明项目定位、核心价值与适用场景]`

## 功能特性

- `[核心特性 1]`
- `[核心特性 2]`
- `[核心特性 3]`

## 环境要求

- `[运行时，例如：Node.js >= 22 / Python >= 3.12]`
- `[包管理器，例如：pnpm / uv]`
- `[其他依赖，如 Docker / 数据库；无则删除]`

## 快速启动

```bash
# 1. 克隆仓库
git clone <repo-url>
cd <repo-dir>

# 2. 复制环境变量模板（如有）
cp .env.example .env

# 3. 安装依赖
# [替换为实际安装命令，例如：pnpm install]

# 4. 启动开发 / 运行
# [替换为实际启动命令，例如：pnpm dev]

# 5. 运行验证
# [替换为实际校验命令，例如：pnpm lint && pnpm test]
```

## 项目文档

| 文档 | 说明 |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | AI Coding Agent 唯一入口规范与工作流（`CLAUDE.md` 单行转发至此） |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 系统架构、技术栈、核心数据流与架构不变量 |
| [docs/ROADMAP.md](docs/ROADMAP.md) | 产品 Mission（定位/取舍/Out of Scope）与阶段规划 |
| [docs/GIT.md](docs/GIT.md) | Git 红线、分支、提交、PR 与并行 worktree 规范 |
| [docs/SPEC.md](docs/SPEC.md) | 任务分级表、单文件精简模板与 SDD 三件套模板 |
| [docs/DESIGN.md](docs/DESIGN.md) | 前端视觉与 Design Token 规范（纯后端/CLI 项目可删除） |
| [docs/TECH_DEBT.md](docs/TECH_DEBT.md) | 已知问题与技术债跟踪 |
| `docs/decisions/` | 架构决策记录（ADR），模板见 [0000-template.md](docs/decisions/0000-template.md) |

## 目录结构

```text
.
├── AGENTS.md                        # AI 唯一规范入口
├── CLAUDE.md                        # 单行转发至 AGENTS.md（兼容 Claude Code）
├── ARCHITECTURE.md                  # 架构、技术栈与不变量
├── README.md                        # 项目说明与快速启动
├── .gitignore                       # 预置 .worktrees/、.env* 等忽略项
├── docs/
│   ├── ROADMAP.md                   # Mission + 阶段规划
│   ├── GIT.md                       # Git 红线、分支与 PR 规范
│   ├── SPEC.md                      # 三级分流与 Spec 模板
│   ├── DESIGN.md                    # 前端视觉与 Token 模板
│   ├── TECH_DEBT.md                 # 已知问题与技术债
│   ├── specs/
│   │   ├── .gitkeep
│   │   └── archive/                 # 已合并单文件 Spec 归档目录
│   └── decisions/
│       └── 0000-template.md         # ADR 极简模板
└── .github/
    ├── pull_request_template.md     # PR 描述自动预填模板
    └── workflows/
        └── guardrails.yml           # 敏感信息扫描与占位 CI 门禁
```

---

## 模板初始化清单（新项目初始化完成后删除本节）

使用 GitHub **Use this template** 创建新仓库后，按以下步骤完成初始化：

1. **填写项目信息**：替换 [README.md](README.md)、[AGENTS.md](AGENTS.md)、[ARCHITECTURE.md](ARCHITECTURE.md)、[docs/ROADMAP.md](docs/ROADMAP.md) 中的占位内容（可先对齐 Mission 的目标用户、取舍与 Out of Scope）。
2. **确认仓库归属规则**：检查 [docs/GIT.md](docs/GIT.md) 中的目标仓库 owner 限制（默认为 `Sebastian6848`，若新仓库归属其他组织请替换）。
3. **裁剪可选文档**：若是纯后端、脚本或 CLI 项目，直接删除 `docs/DESIGN.md` 并同步移除 [AGENTS.md](AGENTS.md) 和本文件中的对应链接。
4. **配置实际命令与 CI**：在 [AGENTS.md](AGENTS.md) 填写常用命令，并在 [.github/workflows/guardrails.yml](.github/workflows/guardrails.yml) 的 `verify` 任务中启用实际 Lint / 类型检查 / 测试命令。
5. **精简 `.gitignore`**：按项目技术栈移除用不到的语言忽略项；若使用手动 worktree 且需同步本地忽略文件，可在根目录新增 `.worktreeinclude`。
6. **配置 GitHub 分支保护**：在仓库 Settings → Rules / Branches 中保护 `main` 分支（禁止直推与强推、要求 `Guardrails` 检查全绿、要求人工审查、默认 Squash Merge）。
