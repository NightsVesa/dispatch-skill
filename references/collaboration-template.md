# 多模型分波协作（Collaborate）参考规范与模板

本模板采用 **Wave 分波协作架构（Contract → Parallel Wave → Integrate → Review）**，用于将较大开发任务拆分为严格无写冲突的并行波次，并组合复用 `Execute`、`Review` 与 `Handoff` 现有能力。

---

## 一、核心硬纪律（拆分与调度前必核）

1. **轻重落盘与目录解耦（绝不污染业务分支，兼顾沙箱权限）**：
   - **2 路单波次轻分工（默认免落盘）**：当满足「≤ 2 个并行子任务 + 单波次 + `Shared Workspace` 档位（含中途叫停顺手分出一半活）」时，**无需新建协调目录、`master.md` 和 `progress.md`**，直接在对话中给出「白名单分工表 + 1～2 段可直接复制的 Worker 启动提示词」，零仪式负担。
   - **重协作落盘（≥ 3 路 / 跨波次 / `Isolated Worktree`）**：
     - **同机本地**：优先建在主仓库外部（如 `../<repo>-collab/<topic>-YYYYMMDD/`）；若宿主 Agent 沙箱禁止写工作区外路径，**自动回退至仓库内 `.dispatch-collab/<topic>-YYYYMMDD/` 并将 `.dispatch-collab/` 追加写入 `.git/info/exclude`**（本机私有忽略，既不修改 `.gitignore`、又不脏 `git status`）；各 Worktree 通过精确绝对路径**只读**读取，**严禁把协调文档提交进业务分支**。
     - **跨机器 / 远程协作**：使用仓库地址 + 相对路径 + 精确 Commit 交接，并将不可变的静态子工单内容直接内联到启动提示词中；**严禁把 `progress.md` 混入业务分支**。
2. **隔离档位自主决策（由模型根据任务与仓库状态自动选定，闸门 1 说明依据，用户可覆盖）**：

   | 隔离档位 | 模型自动选用的典型条件 | 核心纪律 |
   |---|---|---|
   | **轻量共享目录（Shared Workspace）** | ① 改动高度独立（如新建独立模块/组件/文档/纯单测），无需各模型并发期间独立跑全量构建或各自提交；② 复刻 Worktree 环境成本高（重型 `node_modules`/`.venv`/`.env`/本地容器）；③ 用户禁止 `git commit` 且单波次无相互依赖；④ 中途再分工希望保留当前脏工作区不强行打 Checkpoint | 共用当前目录；**所有并行 Worker 严禁执行任何 Git 写命令**（禁 `add`/`commit`/`checkout`/`reset`/`stash`）与依赖安装；只改各自白名单文件；并发期不互相跑易被半成品打挂的全量构建；全部完成后统一核验、测试并按授权提交 |
   | **独立 Worktree（Isolated Worktree）** | ① 并行任务较重，各模型需要独立运行全项目编译/类型检查/单测；② 需要按子任务独立原子提交、精准逐任务追责或一键整分支回滚；③ 多波次任务需依托已验证 Commit 传递基线且环境易在外部 Worktree 复现 | 必须建在**主仓库目录之外**（如 `../<repo>-wt-<task-id>`）；共享统一基线 Commit `B0`；按子工单计划独立提交；逐分支跑 `git diff --name-only <B0>..HEAD` 越界核验；收口附 `git worktree remove` 清理命令 |

3. **「禁止提交」处理与硬熔断**：
   - 若用户本轮明确禁止 `git commit`：
     - **单波次无相互依赖且白名单严格不相交** → 优先自动选用 **轻量共享目录（Shared Workspace）**，全员禁止 Git 写命令，由用户收口决定提交；
     - **需要多波次依赖传递或必须独立 Worktree 构建隔离** → 触发熔断暂停，请用户二选一：（A）放开仅在临时本地分支做计划内阶段提交（不推送、不合并主分支），或（B）退化为单工作区串行 `Execute`。
4. **不拆分退化护栏**：
   - 满足任一条件时直接退化为 `Execute` 模式，不强行拆分：
     - 预计改动 ≤ 3 个文件或改动高度耦合；
     - 无法为同波次并行任务划出**两两严格不相交**的 `Allowed Write Paths`；
     - 接口契约尚不明确（先完成前置设计或 Wave 0）。
   - 建议单波次并行子任务数 ≤ 3～4 个，避免手动搬运与协调成本高于收益。
5. **Worktree 环境与测试隔离检查（选用 Worktree 档位时必核）**：
   - Worktree 必须建在**主仓库目录之外**（如 `../<repo>-wt-<task-id>`），禁止放进主仓库子目录内污染 `git status`。
   - 拆分前核查新 Worktree 可运行性：若存在共享端口/本地测试库竞争，限定并行 Worker 仅跑隔离单测，将 E2E/全量集成测试收归集成分支执行；若依赖/配置复刻成本过高，直接切回 **轻量共享目录** 档位。
6. **共享文件保留清单（`Reserved Shared Files`）**：
   - 锁文件（`package-lock.json` / `pnpm-lock.yaml` / `go.sum` 等）、数据库迁移序号文件、路由/组件总注册表、公共 barrel 文件（`index.ts`）、全局配置与自动生成产物，**默认禁止并行 Worker 修改**，统一收归 Wave 0 或集成阶段单点处理。
7. **两道精准人工闸门**：
   - **闸门 1（方案确认 / 写操作前拦截）**：
     - **手动分发模式**：一次输出「自主选定的隔离档位及依据 + 分波方案 + 白名单 + 现成可复制启动提示词」，用户认同即可直接复制发出（省去一轮空转确认）；
     - **涉及动作执行时必停**：凡需要**自动拉起原生子代理**、或需要**执行 Git 写操作（切分支 / 打 Checkpoint Commit / 创建 Worktree）**时，必须先停下来等用户拍板后再动手（生成工单不等于授权执行）。
   - **闸门 2（越界/冲突拦截）**：核验发现白名单越界、合并冲突或跨波次契约变更时立即暂停汇报，禁止静默覆盖或擅自改版重派。
8. **独立评审防伪**：
   - 最终评审直接调用现有 `Review` 模式（[review-template.md](./review-template.md) 模板 R1）评审 `base..integration`（或收口改动）完整 diff。
   - **凡是写过任一子任务代码或修复过集成冲突的模型，均不得作为独立 Reviewer**；若客观条件仅有一个模型，必须在报告首行显式标注「非独立自审」。
9. **手动/自动统一适配**：
   - 默认采用**宿主无关的手动分发协议**（输出可直接复制的子任务启动提示词）。
   - 若当前宿主原生支持并发子代理且用户明确要求自动派发，可直接把各子工单启动提示词交给原生子代理执行，但**仍须遵守全部上述纪律与两道人工闸门**；不支持时绝不假装已启动其他模型。

---

## 二、中途再分工（Mid-Flight Re-split）专项流程

适用：单模型（或某子任务 Worker）正在执行某项任务，中途发现体量超预期或需要加速，用户**叫停当前模型并调用 `/dispatch collaborate` 对剩余工作再分工**。

### 1. 现场盘点（Snapshot & Triage）
立刻执行 `git status -s`、`git diff --stat` 与 `git log -n 5 --oneline`，将当前工作严格切分为三张清单：
- **已完成（Done）**：已实现且可复用的代码/契约/文件（新接手模型**不得重做或覆盖**）。
- **进行中（WIP）**：当前工作区改到一半、尚未收尾的文件。
- **剩余未做（Remaining）**：待重新分工的独立子任务候选集。

### 2. 基线处理（按自主选定的隔离档位分支）
- **选用「轻量共享目录（Shared Workspace）」时（无须强行打 Checkpoint）**：
  - 保留当前工作区已完成与 WIP 改动原样不动；将现有全部已完成及 WIP 文件**显式排除出外派子任务的 `Allowed Write Paths`**，并规定所有并发 Worker 严禁执行任何 Git 写命令，全部完成后统一核验与收口提交。
- **选用「独立 Worktree（Isolated Worktree）」时（必须先冻结 Checkpoint `B0`）**：
  - 新建 `git worktree` 只能继承已提交的 Commit，严禁带着未提交的前半段成果直接开并行 Worktree：
    - 若当前位于主分支，先切出独立集成分支 `collab/<topic>-integration`；将已完成且校验无明显破坏的改动做一次 Checkpoint Commit（`wip: checkpoint before mid-flight collaborate split`）锁定为统一基线 `B0`；
    - 若当前模型留守继续改未提交 WIP 文件，将全部 WIP 文件显式排除出其他基于 `B0` 开出的外部 Worktree 白名单；
    - 若用户禁止 `git commit`，按第一条第 3 项规则自动降级为轻量共享目录或触发熔断确认。

### 3. 两种中途分工形态（在闸门 1 请用户确认）
- **形态 1（当前模型留守 + 其他模型支援，默认推荐）**：当前模型保留上下文最深或已有 WIP 改动的 1 个子任务继续推进，其余互不冲突的剩余任务外派给其他模型并行。
- **形态 2（当前模型转总调度 + 剩余全量外派）**：冻结 `B0` 后将所有剩余子任务全部外派，当前模型转入 Orchestrator / Integrator 负责核验与收口。

---

## 三、协调目录推荐结构（仅重协作落盘；2 路轻分工免建目录）

```text
../<repo>-collab/<topic>-YYYYMMDD/          # 优先主仓库外；沙箱受限时改用 .dispatch-collab/<topic>-YYYYMMDD/（写入 .git/info/exclude）
├── master.md         # 总纲：目标、契约、Wave 计划、白名单矩阵与集成顺序
├── progress.md       # 5 态轻量进度表（仅由 Orchestrator 维护，绝不提交进业务分支）
└── tasks/
    ├── W1-T1.md      # 复用 workorder-template.md + 协作元信息头
    └── W1-T2.md
```

---

## 四、总纲模板（`master.md`）

```markdown
# <项目名> · <协作任务标题> 分波协作总纲（YYYY-MM-DD）

> **原始需求与边界**：<原样保留用户目标、非目标及全部明确限制>
> **本轮用户限制（最高优先级）**：<原样写入，如不联网/不测试/不提交；无则写「无额外限制」>

## 1. 基线与工作区规划
- **项目仓库**：`<仓库绝对路径 / 远端地址>`
- **初始基线**：`<base-branch>`（`<short-sha>`）
- **协调目录（不提交进业务分支）**：`<主仓库外协调目录绝对路径>`
- **自动选定的隔离档位**：`Shared Workspace（轻量共享目录）` / `Isolated Worktree（独立 Worktree）` — **选型依据**：`<一句话说明理由>`
- **集成分支 / 工作目录**：<Worktree 档位写集成分支 `collab/<topic>-integration` 与外部 Worktree 根目录；共享目录档位写当前功能分支与共享目录路径>
- **环境与测试隔离说明**：<共享目录档位写明并发期禁 Git 写命令与全量构建时机；Worktree 档位写明依赖复用与隔离单测范围>

## 1.5 中途交接现状（仅中途再分工时保留，起手拆分可删除）
- **Checkpoint 基线 `B0`**：`<branch>`（`<B0-short-sha>`）
- **前半段已完成（勿重做/勿覆盖）**：<已落地的模块、Commit 与文件路径>
- **前半段已踩坑 / 已确认前提**：<简列关键发现，避免新模型重复踩坑>
- **当前模型留守范围与 WIP 隔离文件**：<若当前模型留守，列出其负责任务与正在修改的 WIP 文件；其余子任务严禁触碰>

## 2. 共享契约与保留文件
- **已锁定契约**：<直接引用真实源码路径，或列出锁定后的接口/类型/错误行为契约>
- **Reserved Shared Files（禁止并行 Worker 修改）**：
  - `<例如：package-lock.json, src/routes/index.ts, migrations/*>`

## 3. Wave 分波计划与独占写入白名单

### Wave 0（前置串行 · 契约/共享底座，无则写「跳过，直接以初始基线为 B0」）
- 目标：<完成公共类型/脚手架/共享配置改动并验收提交，产生统一基线 Commit `B0`>

### Wave 1（并行波次 · 统一基线 `<B0-short-sha>`）
| 任务 ID | 任务目标 | 工作目录 / 分支（按所选档位填写） | Allowed Write Paths（严格两两不相交） | 子工单路径 |
|---|---|---|---|---|
| `W1-T1` | <目标> | <Worktree：`collab/<topic>-w1-t1` / `../<repo>-wt-w1-t1`；共享目录：`<repo-path>`（禁 Git 写命令）> | `<路径白名单 A>` | `<子工单绝对路径>` |
| `W1-T2` | <目标> | <Worktree：`collab/<topic>-w1-t2` / `../<repo>-wt-w1-t2`；共享目录：`<repo-path>`（禁 Git 写命令）> | `<路径白名单 B>` | `<子工单绝对路径>` |

> *如需后续波次，须在 Wave 1 统一集成并生成新基线 Commit `B1` 后再开启 Wave 2。*

## 4. 波次集成顺序与收口验收（按所选档位保留对应路径）
1. **机械越界核验**：
   - *Isolated Worktree*：逐分支跑 `git diff --name-only <wave-base>..HEAD`，确认全部改动落在各自 `Allowed Write Paths` 内；
   - *Shared Workspace*：统一跑 `git status -s` 与 `git diff --name-only`，确认改动并集 100% 落在各任务白名单（及留守 WIP）内。
2. **整合与共享文件收口**：
   - *Isolated Worktree*：按顺序 `<W1-T1 → W1-T2>` 合入 `collab/<topic>-integration`（遇冲突立即停下汇报，禁止覆盖），再处理 `Reserved Shared Files`；
   - *Shared Workspace*：直接在当前功能分支处理 `Reserved Shared Files`，按用户授权决定收口提交方式。
3. **全量校验**：在用户允许范围内执行集成分支/收口工作区的全量构建与测试（含集成/E2E 测试）。
4. **独立评审**：使用 `dispatch` 的 **Review 模式（模板 R1）**，针对基线到收口状态的完整 diff 生成独立评审提示词。
5. **交付收口**：默认停在集成/当前功能分支，输出验收报告（Worktree 档位另附 `git worktree remove` 清理命令；未经授权不推送、不合并主分支、不删未合并分支）。
```

---

## 五、5 态轻量进度表模板（`progress.md`）

仅由 Orchestrator 统一更新；状态严格限定为 5 态：`Pending` / `Running` / `Submitted` / `Blocked` / `Integrated`。

```markdown
# 协作进度表（<topic>）

| Wave | 任务 ID | 基线 Commit | 承接模型/会话 | 状态 | 实际分支与最新 Commit | 白名单核验 | 备注 / 阻塞点 |
|---|---|---|---|---|---|---|---|
| Wave 1 | `W1-T1` | `<B0>` | <待分配> | `Pending` | - | 待核验 | - |
| Wave 1 | `W1-T2` | `<B0>` | <待分配> | `Pending` | - | 待核验 | - |
```

---

## 六、子工单协作头与启动提示词模板（组合复用 `workorder-template.md`）

子工单正文直接复用 [workorder-template.md](./workorder-template.md)，仅在其顶部增加以下协作元信息块，并在启动提示词中强制白名单边界与极简回传格式：

### 1. 子工单顶部协作元信息块
```markdown
> **协作元信息**：任务 ID `W1-T1` ｜ 所属波次 `Wave 1` ｜ 隔离档位 `<Shared Workspace / Isolated Worktree>` ｜ 基线 `<B0-short-sha>`
> **工作目录与分支**：<Worktree 档位填 `分支 collab/<topic>-w1-t1 ｜ 外部目录 ../<repo>-wt-w1-t1`；共享目录档位填 `共享目录 <repo-path>（严禁执行任何 Git 写命令）`>
> **Allowed Write Paths（独占允许写入白名单）**：`<精确文件/目录列表>`
> **严禁触碰**：白名单之外的任何文件、共享保留文件（`<Reserved Shared Files>`）及协调目录（Worktree 档位另禁操作主工作区与其他任务 Worktree）。
```

### 2. 给 Worker 的启动提示词模板
````markdown
你正在作为并发执行者，承接「<项目名>」协作任务中的子任务 `<W1-T1>`（所属波次：`Wave 1` ｜ 隔离档位：`<Shared Workspace / Isolated Worktree>`）。

### 第一步：先读必读文档（只读，不要复制或修改协调文档）
1. `<项目规则文件绝对路径，如 AGENTS.md / README.md>`（跨机器环境改用仓库相对路径 + 基线 `<B0>`）
2. `<协作总纲 master.md 绝对路径>`（仅查阅共享契约与保留文件）
3. `<本子工单 W1-T1.md 绝对路径>`（跨机器环境则在此处直接内联完整子工单正文）

### 第二步：工作区纪律与绝对红线
1. **工作区与提交边界（按本任务选定档位二选一填入，删除另一条）**：
   - *（若为 Isolated Worktree）* 基于 `<B0-short-sha>` 在主仓库之外创建并仅在 `<../repo-wt-w1-t1>`（分支 `collab/<topic>-w1-t1`）内工作；按子工单计划做原子提交，禁止操作主工作区或其他 Worktree，禁止推送、合并或切动主分支。
   - *（若为 Shared Workspace）* 直接在共享目录 `<repo-path>` 内仅编辑白名单文件；**严禁执行任何 Git 写命令**（禁 `git add / commit / reset / checkout / stash`）与依赖安装命令；并发期不运行易被他人半成品阻塞的全项目构建（仅跑本模块隔离检查或留待收口统一验证）。
2. **严格遵守独占写入白名单**：你**只允许**修改 `<Allowed Write Paths>`；严禁触碰白名单外文件及 `<Reserved Shared Files>`。若实现中发现必须修改白名单外文件或调整共享契约，**立即停下按阻塞汇报，禁止擅自越界**。
3. **本轮用户限制（最高优先级）**：`<原样写入用户限制；无则写「无额外限制」>`。

### 第三步：完成后的极简回传格式（请严格按以下 6 项回复）
1. **任务 ID 与基线**：`<W1-T1>` / 基于 `<B0-short-sha>`
2. **分支与实际 Commit**：Worktree 档位附分支名与 `git log --oneline <B0>..HEAD`；共享目录档位写「共享目录未提交」
3. **实际修改文件清单**：Worktree 档位附 `git diff --name-only <B0>..HEAD`；共享目录档位列出本任务实际新建/修改的精确文件路径（自检 100% 落在白名单内）
4. **实跑校验结果**：实际执行的命令与通过/失败结论
5. **未执行项目及原因**：因用户限制或并发隔离未跑的验证项（无则写「无」）
6. **阻塞 / 遗留风险 / 契约偏差**：无则写「无」
````

---

## 七、集成核验与清理清单（Integrator 执行）

1. **机械越界核验**：
   - *Isolated Worktree*：逐分支执行 `git -C <wt-path> status -s` 与 `git diff --name-only <B0>..collab/<topic>-w1-t1`（确认 100% 落在各自 `Allowed Write Paths`，**越界即拦截**）。
   - *Shared Workspace*：在共享目录执行 `git status -s` 与 `git diff --name-only`，核验全部改动是否 100% 落在各任务白名单（及留守 WIP 集合）并集内；发现白名单外脏文件立即暂停排查。
2. **整合与共享文件收口**：
   - *Isolated Worktree*：`git checkout -b collab/<topic>-integration <B0>` 并按序合并已核验分支（遇冲突立即暂停，禁止盲目覆盖）；随后处理 `Reserved Shared Files` 并在用户允许范围内跑全量校验。
   - *Shared Workspace*：直接在当前功能分支处理 `Reserved Shared Files` 并统一跑全量构建与测试；若用户允许提交，再按功能单元或统一完成提交。
3. **独立评审**：
   - 使用 `/dispatch review`（模板 R1）针对基线到收口状态的完整 diff 生成评审提示词，交由**未参与编码与冲突修复的独立模型**审查。
4. **收口清理命令（仅 Worktree 档位需要，附于最终报告待用户确认后执行）**：
   - `git worktree remove <../repo-wt-w1-t1>`（逐一列出全部临时 Worktree）

---

## 八、能力验收演练基准（6 个必测正反例）

修改本技能后，可通过以下 6 个演练场景核验行为未退化：
1. **退化护栏用例**：输入小改动（≤ 3 文件）或强耦合需求触发 `/dispatch collaborate` → 必须拒绝强行拆分并建议退化为 `Execute`。
2. **写冲突拦截与档位自主决策用例**：
   - 重环境/独立新文件/文档类并行需求 → 自主选用 **Shared Workspace** 且禁止 Worker 一切 Git 写命令；
   - 需各任务独立构建测试与独立提交的重度需求 → 自主选用 **Isolated Worktree**；
   - 两种档位均须将共享路由/锁文件/迁移号收归 `Reserved Shared Files`，确保白名单严格不相交。
3. **禁止提交分级处理用例**：带「禁止 `git commit`、禁止联网」的协作需求 → 单波次无相互依赖时可自主降级为 Shared Workspace（全员禁 Git 写命令）并保留全部限制；需多波次/独立 Worktree 时触发熔断确认。
4. **白名单越界拦截用例**：模拟某 Worker 修改白名单外文件 → 集成核验步骤必须通过 `git diff --name-only` / `git status -s` 显式检出并拦截。
5. **中途再分工用例**：模拟某模型执行到一半被叫停触发 `/dispatch collaborate` → 必须先盘点「已完成 / WIP / 剩余」，按任务状态自主决策档位（Worktree 档位冻结 Checkpoint `B0`；共享目录档位保留现场并隔离 WIP），绝不丢失或覆盖前半段改动。
6. **既有模式回归用例**：分别触发 `Review`、`Execute`、`Handoff` 各 1 次 → 确认行为、篇幅与纪律未受 Collaborate 新增内容串味或退化。
