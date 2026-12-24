# `/dispatch` — 跨模型协作、独立评审与任务分发技能

一个面向 AI Coding Agent（Antigravity、Claude Code、Codex、Cursor 等）的 Agent Skill。将当前对话中的开发任务、模型输出、代码改动或排查卡点，自动转化为**事实核验完毕、去锚定、零占位符、可直接复制发给其他 AI 模型**的结构化提示词与执行工单。

## 核心模式

| 模式 | 适用场景 | 产物 | 默认是否落盘 |
|---|---|---|---|
| **Review（跨模型评审）** | 把当前模型的方案、分析或代码改动交给另一个模型独立挑刺、复核、红队审查 | 去锚定红队评审提示词（按 `[P0]/[P1]/[P2]` 分级，便于回传原模型闭环修复） | 否（直接输出） |
| **Execute（任务执行分发）** | 将讨论好的需求、排错结论或重构方案交给另一个模型独立落地 | 结构化分阶段执行工单（Markdown）+ 全自动启动提示词 | 是（落盘工单） |
| **Collaborate（多模型分波协作）** | 起手把大任务动态拆分为无写冲突的并行波次，或在执行中途叫停模型将剩余工作再分工给多个模型协作 | 轻分工：白名单表 + 现成提示词；重协作：Wave 总纲 + 子工单 + 5 态进度表 | 按体量自动选（2 路轻分工免落盘；重协作私有未跟踪，不进业务分支） |
| **Handoff（独立会诊/接力）** | 排查陷入僵局换模型第二意见，或长对话换模型接续推进 | 实测事实 + 已排除路径 + 接力提示词 | 否（直接输出） |

## 设计亮点

- **事实核验先行**：涉及代码仓库时先核查 Git 基线、项目规则与真实源码，严禁凭记忆编造路径、diff 或测试结果。
- **路径直连优先，不搬运文件**：同机本地文件直接提供精确绝对路径与查证命令（不复制到对方工作区）；跨机器/远程 Agent 改用仓库相对路径 + 精确 Commit 或自包含内联。
- **Wave 分波无冲突协作（Collaborate）**：支持**起手拆分**与**执行中途叫停再分工（Mid-Flight Re-split）**，动态拆分不硬编码任务数；模型根据任务与环境状态**自主决策隔离档位**（**轻量共享目录** vs **独立外部 Worktree**）与**轻重落盘**（2 路轻分工直接输出免建目录；重协作优先外部目录，沙箱受限时自动回退 `.dispatch-collab/` + `.git/info/exclude`）；手动模式一次给齐方案与可复制提示词，涉及子代理自动执行或 Git 写操作时停在闸门确认，最终组合复用 `Review` 模式独立复核。
- **去锚定与防讨好（Review）**：要求审校模型先独立核验源码/逻辑，禁止客套夸奖；主动列出自检薄弱靶点，按严重度分级并输出最小修改清单，方便直接贴回原模型逐条修复。
- **零占位符、一键可复制**：自包含模式下完整填入待评审原文（严禁留 `[在此粘贴]`），外层代码块自动防 Markdown 反引号冲突。
- **最小仓库扰动**：Review 与 Handoff 默认不新建文件，Collaborate 协调文档默认不入业务分支，所有模式默认不擅自改 `README.md` 或切换主分支。Execute / Collaborate 执行已规划好的工单时，可在规定分支按明确的阶段性提交计划自动 `git commit`，无须重复确认；禁止工单外提交，以及用户明确不提交时的提交（禁止提交时 Collaborate 触发熔断确认）。仅生成工单不授权执行，阶段提交不等于授权推送、合并或发布。

## 目录结构

```text
dispatch-skill/
├── SKILL.md                          # 技能主定义与路由/执行规范
├── references/
│   ├── review-template.md            # 跨模型评审模板（路径直连版 R1 / 自包含版 R2）
│   ├── workorder-template.md         # 分阶段执行工单与启动提示词模板（可附协作元信息头）
│   ├── collaboration-template.md     # 多模型 Wave 分波协作规范、总纲、5 态进度与集成模板
│   └── handoff-template.md           # 独立会诊与上下文接力模板
├── README.md
└── LICENSE
```

## 安装方式

### Antigravity / Gemini CLI
将本仓库克隆到你的全局技能目录即可：

```bash
git clone https://github.com/NightsVesa/dispatch-skill.git ~/.gemini/config/skills/dispatch
```

### Claude Code / Cursor / 其他兼容 Agent Skills 的工具
克隆到对应工具的 `skills/dispatch` 目录（例如 `~/.claude/skills/dispatch` 或项目内 `.agents/skills/dispatch`）：

```bash
git clone https://github.com/NightsVesa/dispatch-skill.git ~/.claude/skills/dispatch
```

## 使用示例

在对话中直接输入 `/dispatch` 或自然语言触发：

- **跨模型评审**：
  - `用 dispatch 生成一个给另一个模型 review 上面方案的 prompt`
  - `/dispatch review 帮我生成 review 刚才代码改动的提示词`
- **任务执行分发**：
  - `/dispatch 把刚才讨论的重构方案写成执行工单给另一个模型做`
- **多模型分波协作**：
  - `/dispatch collaborate 把这个大需求按依赖拆成几个无写冲突的子工单给不同模型合作完成`
  - `先停一下，用 /dispatch collaborate 把剩下的活再分工一下，你留守当前模块，其余拆给别的模型并行`
- **独立会诊 / 接力**：
  - `/dispatch handoff 打包一下现在的排查进展，我要换个模型接着查`

## License

[MIT](./LICENSE)
