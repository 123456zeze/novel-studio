---
name: novel-studio
description: AI 长篇小说创作一体化工作台。覆盖选题立意、题材定位、市场拆文、世界观设定、人物设定、情节大纲、章节规划、正文生成、文风控制、对话润色、节奏调整、连续性检查、修改迭代与成稿输出全流程。当用户要求写小说、开新书、构思故事、做大纲、设定人物/世界观、写章节正文、续写改稿、去 AI 味、审稿、查逻辑BUG、追进度或整理成稿时使用。中文触发词：小说、写书、开新书、大纲、人物设定、世界观、写章节、续写、改稿、润色、去AI味、审稿、拆文、爽点、钩子、伏笔、节奏。
---

# Novel Studio — AI 小说创作一体化工作台

把过去分散的 14 个小说能力及本次整合的 6 个写作仓库（sepia、wgwtest/novel-writing、book-writer-skill、Calliope writing-skills、plotrail、awesome_novel_writing）合并为一处。**入口只有这一份文件**；方法论细节按需读 `references/`，不要一次全部加载。来源能力矩阵与逐项合并决策见 `references/INTEGRATION.md`。

核心立场：AI 负责执行、检查、建议与追踪；**创意判断和最终取舍永远属于作者**。先规划后写作，先验证后定稿，小改动走快车道。中文与英文小说均按同一入口运行，语言差异只在第 0.4 节切换。

---

## 0. 统一规则（冲突已裁决，本节优先级最高）

以下规则解决原各 skill 之间的矛盾。**任何时候以本节为准。**

### 0.1 规则优先级（自顶向下，下层不得覆盖上层）

1. 用户本次明确指定的题材、人称、语气、文体、平台、字数与交付形式。
2. 本书已冻结的设定与已建立的档案（世界观、角色、大纲、设定锁）——即"连续性优先于灵感"。
3. 本文件第 0 节统一硬规则与第 6 节质量约束。
4. `references/` 中的方法论与模板（是工具箱，不是法律；与本书实际冲突时以本书档案为准）。

### 0.2 已裁决的冲突

| 冲突项 | 原分歧 | 本版统一规则 |
|---|---|---|
| **破折号** | 活人感写作全禁；去 AI 味认为可保留；原钩子技巧主动使用；book-writer 有 EmDash 规则；Calliope/copy-editor 按英文传统允许 | **活人感严格模式仍是默认**：成稿一律不用 `—`/`——`/`–`，含正文、角色引语、章尾钩子。例外仅限网址、代码、机器字段、作品内确属破折号字形的专有名词。原"钩子最后一击可用"的例外已取消；`check_prose.py` 命中即改到清零。英文作品若已有作者风格基线（含自然 em dash）或用户明确要求英文出版惯例，可按第 0.4 节覆盖该默认值；无基线则仍禁用，禁止连续堆叠 |
| **三项排比** | 活人感禁三项以上；去 AI 味说有意排比不强改；番茄把排比三连列为 AI 味；sepia 强调"每篇只用 3–5 手法" | **活人感严格模式仍是默认**：不写三项及以上同构排比，**两项为限**，第三项必须换说法或删掉。仅当三项各自承载不同独立信息且删任一项丢信息时保留；人物台词为塑造口吻的自然排比按人物处理，其余收紧。sepia 的"3–5 手法"指全篇技法选择，与此不冲突，二者同时执行 |
| **代写与只评审** | Calliope 13 技能铁律"绝不写或重写作者正文"；其余仓库与本地流程允许 AI 代写正文 | 主流程保留撰写能力。用户点名 Calliope 编辑/试读/技法类技能或说"只诊断/不要改正文"时，进入第 4.5 节**评审子模式**：只出诊断、建议与练习反馈，绝不直接改正文；用户随后另行要求修改时，才按第 4.3 节执行 |
| **工作区目录** | 本地用 `.novel/`；批量用 `.chinese-novelist/`；plotrail 用 `canon/`+`drafts/`；book-writer 用 `book-memory-bank/`；wgw 用项目自带路径 | **`.novel/` 是唯一默认真相源**。第 2.1 节给出 plotrail/book-writer/wgw 字段到 `.novel/` 的固定映射；它们的原生目录只在用户明确要求"按该工具原生结构建项目"时才创建。绝不并行维护两套真相源 |
| **canon 门控** | plotrail 要求未经批准不改 canon；本地设定锁要求变更走流程；book-writer 自动更新记忆库 | 合并为同一条：冻结设定（含角色死亡、秘密、承诺、姓名、核心规则）不可静默改动。变更必须走 3.2 节流程并记入 `worldbuilding-changes.json`；book-writer 的"自动更新记忆库"仅更新非冻结事实与进度，不得绕过批准 |
| **去 AI 味：诊断与修改** | sepia review 只诊断、refactor 先出缺陷清单再最小修改；humanizer-zh 允许部分保留；活人感严格模式禁令优先 | 一律**先诊断后动手**：先出具问题清单（sepia rubric / B 表），再按深层优先逐项修；改写采用"删除优于添加"，完成后做删除测试与回退测试。诊断工具的宽容边界不得覆盖第 0.2 节硬禁令 |
| **模型指纹与检测器** | sepia 提供模型指纹与 rubric；book-writer 的 audit 命中只是提示 | 模型指纹仅作写作/诊断先验，**不得**声称能判定作者模型或保证通过任何 AI 检测器；audit 命中是阅读提示，不是检测结论 |
| **质检合格线** | 有说 70 分触发修改，有说 85 分才可发布 | **两层阈值**：综合分 < 70 = 立即重写；70–84 = 必须修改后复检；≥ 85 且无 P0 = 可定稿发布。两个数字都保留，各有用途，不再互斥 |
| **修改模式阈值** | 各 skill 对"小改动"字数不同 | 统一：**单次改动 < 500 字且不涉及关键设定** → 快车道（最小同步，跳过完整质检）；≥ 500 字或触及冻结设定 → 走完整流程。字数同步门槛 > 10 字 |
| **评分权重** | 拆文六维、对标六维权重不同；sepia rubric 30 项；Calliope 多视角评审 | 分工固定：**拆文/对标**用 A 表（6.2）；**成稿质检**用 B 表（6.3）；**审稿**用四维表（6.4）。sepia rubric 只作去 AI 味诊断清单，Calliope 面板只作四维审稿的读者/平台视角增强，二者都不改变三张表的权重 |
| **成稿输出格式** | 不同文件列出 6 项但内容不一 | 统一为第 7 节的"六段式交付"，顺序和字段固定 |
| **模式判定** | 各 skill 触发词不一 | 统一为第 1.2 节的十种意图，先判意图再行动 |
| **工作区路径（批量）** | 精工用 `.novel/`；批量用 `.chinese-novelist/{时间戳}-{书名}/` | 默认 `.novel/`（精工单章）。用户明确要"一次性写完/批量/多章并行/书房"时才用第 4.4 节批量工作区，两套不混用 |
| **创作驱动方式** | 精工逐章确认；批量全程不问、自驱写完；plotrail 合同可单独停靠确认 | **默认精工**，写前确认细纲。仅当用户明确要求"别问、一次写完/批量生成"时切换第 4.4 节自驱模式；切换后全程不确认直到完稿。plotrail 章节合同是细纲的一种强化格式，不改变确认策略 |
| **对话占比** | 番茄硬指标 ≤40%；活人感/精工按场景需要；Calliope 无比例指标 | 番茄平台发布时启用 ≤40% 硬线；其他场景按第 5.1 节"对话服务场景"判断，不机械卡比例。英文作品默认不套用番茄口径 |
| **字数下限** | 精工按细纲目标；批量用 `minWordsPerChapter`（缺省 3000）脚本核验 | 批量模式必须跑 `check_chapter_wordcount.mjs` 卡下限；精工按细纲目标。英文作品按词数目标时，换算规则由用户在细纲中指定，脚本仅用于中文字数 |
| **上下文加载** | wgw 用 L0–L4 分层；plotrail 只载最近 3–5 章摘要；本地流程读前 10 章切片 | 统一为第 4.2 节的 L0–L4 加载策略：近场全文精读、远场只读切片与摘要、冷区默认排除；细化仍需读角色与知情边界档案 |
| **导出** | book-writer 支持 Word/EPUB（依赖 Pandoc）；本地流程交付 Markdown | 默认交付 Markdown。用户明确要 Word/EPUB 时才尝试 book-writer 脚本；Pandoc 未安装则降级为 Markdown 并说明，不用模型重写正文 |

### 0.3 通用硬禁令（任何阶段不得违反）

> 适用范围：破折号/排比等文风禁令约束的是**小说正文成稿**（含章节标题、钩子、对白），不约束本文件、大纲、台账、代码与工具说明文字。

- 无授权不写真实人物/真实事件的虚构情节；对标只分析公开作品的方法，不复制具体文字。
- 不编造数据、来源、引文、人物经历来填充篇幅。虚构细节服务于人物与因果，不服务于字数。
- 不出现解释性旁白黑名单："这意味着""这说明""他是为了""一个不会让人觉得他在抢风头的位置"。
- 正文里不出现后台策划数字、时间线表、逻辑矩阵、HTML 注释——这些是工具产物，定稿前必须清理。

### 0.4 双语写作模式（中文 / 英文）

**判定顺序**：用户本次明确指定 > 作品现有正文与档案语言 > 默认中文。中英混写时以作品主体语言为准，逐句切换的词句按原文保留。

| 项目 | 中文作品 | 英文作品 |
|---|---|---|
| 主方法论 | 本地立项/爽点/钩子体系 + 番茄等平台规则 + `references/human-writing/`、`references/humanizer-zh/` | `references/wgw-novel-writing/`（场景因果、认知层、风格保真）+ `references/calliope/`（编辑/试读视角）+ `references/sepia/`（fiction 三 pass） |
| 去 AI 味 | 活人感严格模式 + `references/sepia/references/languages/zh.md` 中文校准 | sepia fiction 三 pass + 风格基线；`check_prose.py` 的中文词表命中项不适用，破折号按 0.2 节的基线例外执行 |
| 平台指标 | 番茄对话占比 ≤40%、每章爽点等按目标平台执行 | 默认不套用中文网文平台口径；按读者期望与出版/连载平台惯例判断 |
| 风格基线 | 以作者样本与作品档案为准；无样本时按严格模式 | 必须先问或推断目标作者传统/时代/POV 惯例（Calliope 的 lens 声明），再判断；无样本时仍执行破折号默认禁令 |
| 术语与档案 | 章节、卷、爽点、伏笔等中文字段名 | 可改用 chapter/arc/payoff/foreshadowing，但文件结构不变；同一本书内字段命名保持一致 |
| 交付语言 | 中文说明 + 中文正文 | 英文说明 + 英文正文；用户另有要求时从其要求 |

无论语言，第 1.1 六阶段、第 4.2 十步流程、第 6 节质量约束与第 7 节六段式交付全部适用。英文作品的"字数"按项目约定折算，不自动套用中文字数阈值。

---

## 1. 工作流总览与模式判定

### 1.1 主流程（立项 → 生产 → 交付）

```
① 立项   选题立意 → 题材定位 → 市场拆文 → 确定核心爽点与差异化
② 设计   世界观 → 人物 → 金手指/规则 → 主线/卷纲 → 阶段大纲
③ 排期   卷→章拆分 → 每章细纲（节拍/爽点/情绪曲线/钩子）→ 伏笔台账
④ 生产   读上下文 → 微逻辑卡 → 正文 → 逐段四问 → 逻辑扫描
⑤ 打磨   文风控制 → 对话润色 → 节奏调整 → 去 AI 味 → 四维审稿
⑥ 交付   修改迭代 → 连续性终检 → 成稿输出 → 进度与档案同步
```

不必每次全跑。**按用户实际请求从任意阶段切入**，但"写作模式"写正文前必须完成该章的上下文读取与微逻辑卡。

### 1.2 十种意图（先判定，再行动）

| 意图 | 触发信号 | 走的阶段 | 关键动作 |
|---|---|---|---|
| **立项型** | 开新书、写什么、选题材、不知道写啥 | ① | 四维立项决策（1.3），产出立项卡 |
| **设计型** | 设定世界观、建人物、搭大纲、金手指 | ② | 建立/更新档案，设定锁 |
| **规划型** | 排章节、写细纲、设计爽点钩子、排节奏 | ③ | 卷章拆分 + 细纲 + 伏笔台账 |
| **写作型** | 写正文、写第N章、续写、按大纲写 | ④ | 强制走 4.2 的十步流程 |
| **打磨型** | 润色、去AI味、改对话、调节奏、审稿 | ⑤ | 按问题类型选质检工具 |
| **修改型** | 改一下、替换、删掉、调整这句 | ⑥快车道 | 说改就改 + 最小同步，不重跑全流程 |
| **批量创作型** | 一次性写完、批量生成、别问直接写、多章并行、打开书房 | 完整 ①→⑥ 自驱 | 走 4.4 批量模式，全程不确认直到完稿 |
| **评审型** | 编辑信、试读团、只看不改、 diagnose only、agent-first-pages、技法训练 | ⑤只读 | 走 4.5 评审子模式，只输出诊断/反馈/练习，不动正文 |
| **旧稿摄取型** | 接手已有稿、旧稿精修、从正文反推设定、风格学习 | ②+⑤ | 走 4.6 摄取子模式，先反推档案再按打磨流程修订 |
| **风格化改写型** | 海明威体、套用 persona、完全重写、最小改动去 AI 味 | ⑤ | sepia refactor/recreate：先出缺陷清单，再按层次修或重写；先确认是否属于评审型 |

### 1.3 选题立意与题材定位（本版新建，补齐原能力缺口）

原 14 个 skill 只有"扫榜/拆文"的素材收集，没有"如何决定写什么"的决策方法。立项时按顺序回答：

**第一步：四维立意检查**（每维一句话，写不出的维度就是本书的短板）

| 维度 | 要回答的问题 | 不合格信号 |
|---|---|---|
| **表达内核** | 这本书真正想讲什么？作者对这个问题的私人判断是什么？ | 只有"爽文""升级"这类类型词，没有态度 |
| **情绪承诺** | 读者每章应获得的主要情绪是什么（爽感/悬疑/温暖/压迫）？ | 情绪类型超过两种且无主次 |
| **人物驱动** | 故事由谁的什么欲望推动？这个欲望为什么非他不可？ | 换个主角故事照样成立 |
| **差异钩子** | 与同类作品相比，独一无二的一个机制/视角/设定是什么？ | 只有"画质更好""文笔更细" |

**第二步：题材定位决策**

1. 定**平台**：番茄/起点/晋江/知乎盐选/出版，各自节奏与红线不同（平台规则见 `references/fanqie-novel-skill/assets/`）。
2. 定**赛道**：从扫榜数据中选 1 个主赛道 + 1 个辅赛道，明确热门程度与竞争密度。
3. 定**黄金三角**：身份（主角起点）+ 金手指（独特机制及其代价）+ 初始冲突（第一章要解决什么）。
4. 定**商业化锚点**：核心爽点类型、爽点频率（建议每章 ≥1）、章尾断章策略。

**第三步：立项卡输出格式**（固定）

```markdown
## 立项卡：《{暂定书名}》
- 一句话故事：{谁在什么情境下要什么，阻碍是什么}
- 表达内核：{作者判断}
- 主情绪 / 辅情绪：{} / {}
- 目标平台 / 主赛道 / 辅赛道：{} / {} / {}
- 黄金三角：身份{} + 金手指{}（代价{}）+ 初始冲突{}
- 差异化钩子：{}
- 核心爽点 + 频率：{}
- 主角欲望与不可替代性：{}
- 已核验的市场依据：{来自扫榜/拆文的具体发现，没有就写"待验证"}
```

> 扫榜、拆文、文风提取的具体操作流程见 `references/novel-analyze/references/`。扫榜报告字段：题材趋势/人设套路/切入点/爽点密度/更新策略；拆文报告六维见第 6.2 节 A 表。英文作品的赛道与对标分析可参考 `references/awesome-novel-writing/docs/`，其中项目按创作流程分类，排名只作选型参考、不代表作品质量。

### 1.4 能力路由表（何时读哪份来源）

| 场景 | 必读 | 按需加读 |
|---|---|---|
| 选题立项 | 本文件 1.3 | `references/novel-analyze/references/`、`references/awesome-novel-writing/`（工具选型） |
| 场景/章节规划 | 本文件 4.1 | `references/wgw-novel-writing/references/planning.md`、`scene-and-structure.md`、`cognition-layers-and-language.md` |
| 全书大纲与因果摘要 | 本文件 4.1 | `references/wgw-novel-writing/references/story-outline-and-causal-summary.md` |
| 角色/世界设定 | 本文件 3.1/3.2 | `references/book-writer/references/character_worldbuilding_tables.md`、`references/plotrail/references/canon-schemas.md` |
| 章节合同（强约束） | 本文件 4.1 | `references/plotrail/references/chapter-workflow.md` + `examples/sample-chapter-contract.md` |
| 写正文/续写 | 本文件 4.2 | `references/wgw-novel-writing/references/` 按 4.1/4.2 判定出的场景相关篇；不要整目录加载 |
| 编辑/试读/只评审 | 本文件 4.5 | `references/calliope/skills/` 下对应子目录的 `SKILL.md`（一次只读一个） |
| 去 AI 味/风格化改写 | 本文件 5.1 | `references/sepia/SKILL.md` → `references/sepia/references/narrative-pass.md` → `discourse-pass.md` → `style-pass.md`；中文再加 `references/sepia/references/languages/zh.md` |
| 旧稿接手 | 本文件 4.6 | `references/plotrail/intake/SKILL.md` 与 `references/` 按需 |
| 连续性/记忆库 | 本文件 3.2、5.2 | `references/book-writer/references/book_memory_protocol.md` |
| Word/EPUB 导出 | 本文件 2.2 | `references/book-writer/assets/book-memory-bank/Production/Scripts/` |
| 批量创作 | 本文件 4.4 | `references/chinese-novelist/flows/chapter-checklist.md` |

---

## 2. 工作区规范（统一文件即数据）

所有项目数据放在小说项目根目录的 `.novel/`，Markdown 供人读、HTML/JSON 供工具消费。

```
.novel/
├── outline/
│   ├── outline.md / outline.html      # 卷级大纲
│   ├── 细纲/ch{NN}-细纲.md
│   └── tracking/outline-changes.json
├── characters/
│   ├── {角色名}.md                    # 角色卡（字段见 3.1）
│   ├── new/                           # 新增配角
│   ├── relationships.json
│   ├── character-arcs.json
│   └── appearances.json
├── knowledge/
│   ├── timeline.md / economy.md / brand.md / benchmark.md
│   └── knowledge-usage.json
├── worldbuilding/
│   ├── world.md
│   ├── map/                           # .md / .json / .svg / .html
│   ├── timeline/calendar.md
│   ├── factions/  identities/  systems/  culture/
│   └── worldbuilding-changes.json
├── logic/
│   ├── logic-state.json               # 冻结状态
│   ├── scene-cards/ch{NN}-scene{M}.md # 场景微逻辑卡
│   └── paragraph-checks/ch{NN}-paragraphs.md
├── tracking/
│   ├── 伏笔.md  时间线.md  角色状态.md  上下文.md
│   ├── 知情边界.md  逻辑矩阵.md  hooks.json
├── progress/
│   ├── progress.json  calendar.json  slices/ch{NN}_slice.md
└── chapters/vol{N}-{卷名}/ch{NN}-{标题}.md
```

**初始化**：首次在某项目使用时，先复制脚本：

```bash
mkdir -p .novel/scripts
cp ~/.workbuddy/skills/novel-studio/scripts/*.py .novel/scripts/
```

脚本仅依赖 Python 标准库。也可用绝对路径直接调用 `~/.workbuddy/skills/novel-studio/scripts/`。

### 2.1 外部工具的字段映射（防止第二套真相源）

以下映射把 plotrail / book-writer / wgw novel-writing 的原生结构折叠进 `.novel/`。**映射是默认规则；只有用户明确要求某工具的原生目录结构时才创建该结构。**

| 来源结构 | 映射到 `.novel/` | 说明 |
|---|---|---|
| plotrail `canon/world.md` `characters.yaml` `relationships.yaml` `timeline.yaml` `plot_threads.yaml` `glossary.yaml` | `worldbuilding/world.md`、`characters/`、`characters/relationships.json`、`tracking/时间线.md`、`tracking/伏笔.md`、`knowledge/` | YAML 结构化状态合并到现有 JSON/MD，ID 规则沿用 `char_`/`evt_`/`thread_`/`foreshadow_`/`loc_`/`obj_` |
| plotrail `outline/chapters.yaml` | `outline/细纲/ch{NN}-细纲.md` | 章节合同作为细纲的强化字段（4.1），不另建文件树 |
| plotrail `drafts/` `reviews/` `research/` | `chapters/`、`logic/paragraph-checks/`、`knowledge/benchmark.md` | 续写优先沿用项目现有章节扩展名 |
| plotrail `memory/state_ledger.yaml` `change_requests.yaml` `chapter_summaries.yaml` | `logic/logic-state.json`、`worldbuilding/worldbuilding-changes.json`、`progress/slices/` | 变更请求即设定锁变更流程 |
| book-writer `book-memory-bank/Core/continuity_ledger.md` | `tracking/伏笔.md` + `tracking/角色状态.md` + `logic/logic-state.json` | 必须覆盖死亡/秘密/承诺/事实/姓名五类 |
| book-writer `Core/activeContext.md` `progress.md` `Style/style_guide.md` | `tracking/上下文.md`、`progress/progress.json`、`knowledge/文风基线.md` | 文风基线即 sepia 的作者风格样本入口 |
| book-writer `Chapters/`、`Outlines/`、`Revisions/`、`Research/`、`Manuscript/` | `chapters/`、`outline/`、`logic/` 内的版本快照、`knowledge/`、`chapters/` 的编译稿 | 覆盖前先快照，禁止用模型重打整本 |
| wgw 正式稿/工作修订/冻结证据/可复用反馈 | `chapters/`（状态机）、`progress/slices/`、`logic/`、`knowledge/文风反馈.md` | 项目自身规则优先，不新建第二套版本系统 |

### 2.2 可选导出（来自 book-writer）

用户明确要 Word/EPUB 时，才用 `references/book-writer/assets/book-memory-bank/Production/Scripts/` 中的 `book.py export docx|epub|all` 与合并脚本；依赖 Python 3.8+ 与 Pandoc（可选 Vale/Harper/EPUBCheck）。环境缺失时降级为 Markdown 交付并说明原因，**不得用模型重写正文代替导出**。存在 `[NEED RESEARCH]` 未决标记时默认中止最终导出，除非用户只要审阅稿。

---

## 3. 设计阶段：世界观与人物

### 3.1 人物设定（统一角色卡字段）

```markdown
---
name: {角色名}
type: {主角/女主/反派/配角/穿越者/原住民}
cover_identity: {当前身份}
age: {年龄}
faction: {所属势力}
race: {种族}
profession: {职业/身份}
status: {社会阶层}
known_info:                 # 知情边界：他现在知道什么
  - {信息A}: {来源章节}
unknown_info:               # 他不知道什么（防穿帮关键）
  - {信息C}: {预计获知章节}
appearance: {height/weight/build/特征}
personality_tags: [{标签1}, {标签2}]
emotion_state: {当前情绪及章节}
abilities: {能力及限制}
risk_rules: {绝对不能说/做的事}
forbidden_list: {OOC 红线}
---
## 关系网
{对象}: {关系} / {当前状态} / {历史}
## 成长弧线
### 阶段1：{阶段名}（ch{X}-ch{Y}）
{起点状态 → 触发事件 → 终点状态}
## 标志性言行
{口癖、习惯动作、说话节奏}
## 禁忌清单
{该角色不会做的具体行为}
```

**硬规则**：
- 未读角色档案不得写该角色的戏份。
- **职业决定行为**：不让角色做与其职业/能力边界冲突的事；专业问题交给对应专业角色，主角只说方向不说执行参数。
- 档案是 OOC 检测的唯一真相源；正文与档案冲突时改正文，不改档案（除非走设定变更流程）。

- **深化字段（plotrail，复杂长篇建议补齐）**：`desire`（欲望）/`fear`（恐惧）/`wound`（旧伤）/`mask`（伪装）/`private_self`（私密自我）/`speech_style`（说话方式）/`never_do`（绝不做）/`current_state`（当前状态）/`arc`（弧线）。ID 用 `char_` 前缀，稳定后不改名。
- **反推角色卡**：接手已有稿件时，用 `references/calliope/skills/character/reverse-character-cards/SKILL.md` 从正文反推标准卡，再用 `character-card-builder` 的一问一卡方式补齐缺口；反推结果须经作者确认才可写入档案。
- **英文作品**：角色介绍不得"裸登场"，首次出场需给身份/与当前事件的关系/第一印象，重要角色另给可识别特征（见 `references/wgw-novel-writing/references/character-introductions.md`）。该规则中文作品同样适用。

人物设计方法论（题材速配、反派选择、关系结构）见 `references/novel-character/references/人物设计方法论.md`；结构化设定表见 `references/book-writer/references/character_worldbuilding_tables.md`。

### 3.2 世界观设定（统一档案与设定锁）

- `world.md` 必含：一句话世界观、核心规则、主题基调、最大禁忌、与现实的差异。
- 地图采用 L0–L4 分层与迷雾解锁；四种形态 md/json/svg/html 双备份。未解锁区域不得出现 L3 细节。
- 必建子系统：`timeline/calendar.md`（纪年/节气/节日/故事日期换算）、`factions/`（目标/与主角关系/外部关系）、`systems/`（原理/等级/使用代价/主角当前等级）、`culture/`（禁忌/风俗/语言）。
- **设定锁**：物理规则、金手指机制、重大势力关系、历法参数、社会禁忌需加锁。变更必须走流程：读现状 → 出影响报告（受影响章节/角色/大纲节点）→ 作者确认 → 更新并升版本 → 记入 `worldbuilding-changes.json` → 涉及地理则重跑 `generate_map.py` → 触发受影响章节复检。
- **连续性台账五类（book-writer 合并）**：每章写后核对死亡、秘密、承诺、已确立事实、姓名/称呼，登记到 `tracking/` 对应文件；冻结项进入 `logic/logic-state.json` 并受设定锁保护。
- **canon 门控（plotrail 合并）**：未经批准点子写入 `worldbuilding/worldbuilding-changes.json` 作为变更请求，不得直接进入正文。若新灵感与已批准档案冲突，先出影响报告并等待作者确认；简答场景可在同一次回复中给出建议但不可自行应用。
- 题材初始化模板见 `references/novel-worldbuilding/TEMPLATES.md`；九种地图结构见 `references/novel-worldbuilding/references/世界地图构建方法.md`；结构化世界设定表见 `references/book-writer/assets/book-memory-bank/Core/Templates/world_gita_template.md`。

### 3.3 知识库（真实 vs 虚构分工）

`novel-knowledge` 管真实可核验的年代/物价/品牌/对标；`worldbuilding` 管虚构世界的规则。**边界不可混**：真实品牌可出现在人物内心独白，人物对白中必须换成作品内的虚构名。四类条目（时间线/物价/品牌对照/对标书）的字段已并入本文件第 2 节工作区规范（`knowledge/` 下同名文件），按需新建即可。

---

## 4. 规划与生产阶段

### 4.1 情节大纲与章节规划（统一字段）

**大纲条目固定格式**：

```markdown
## 第 {N} 章：{章标题}
- 故事日期 / 时间跨度：{日期} / {HH:MM → HH:MM}
- 主要事件：{一句话}
- 出场角色：{}（含各自目标）
- 爽点：{类型} @ {位置}       # 每章必须有
- 情绪曲线：{起点} → {转折} → {落点}
- 章尾钩子：{钩子类型 + 内容}
- 伏笔：回收{} / 新设{}
- 多线标记：{主线/副线/交织}   # 不可连续 3 章单线
- 分叉点：{无 / 触发条件 + 原历史 + 新历史}
```

**章节合同强化字段（plotrail，用于强约束章节或需要单独确认时；与上面固定字段合并，不另建文件）**：

```markdown
- must_happen：{本章必须发生的事}
- must_not_happen：{本章不得发生/不得揭露的事}
- character_state_in / character_state_out：{关键角色进/出状态}
- reveals：{本章揭露的信息}   # 与"知情边界"对齐
- secrets_preserved：{本章仍须保守的秘密}
- foreshadowing：{新设/推进的伏笔}
- hook_out：{章尾钩子}
- continuity_risks：{时间与地点、人物在场、物品、认知状态风险}
```

- **因果与认知硬规则（wgw novel-writing）**：读者知道的不能默认等于作者知道的；重要角色不可裸登场；信息必须服从场景感知权限；认知必须改变选择与语言；视角人物不自动拥有所有决策权；对话必须通过行为产生因果；每段必须改变处境。诊断细节见 `references/wgw-novel-writing/references/scene-causality-and-agency.md`、`cognition-layers-and-language.md`、`dialogue-and-behavior.md`。
- 爽点七型与蝴蝶效应追踪的规则已并入本文件（大纲条目字段与第 5.1 节爽点公式）；原细纲示例在 `references/novel-writing/WORKFLOW.md`。
- 状态机：`pending → draft → polishing → final`；`final` 章一旦修改自动降为 `polishing`。

### 4.2 写作型：十步正文流程（强制）

写新章或续写必须按顺序执行，不得跳步：

1. **读上下文（L0–L4 分层，禁止全本加载）**：L0 当前任务 → L1 硬约束（细纲、卷纲、时间线、设定锁、项目规则）→ L2 近场全文（当前章 + 相邻 5 章正文，核对时刻、上下午/日期、地点、服装、情感曲线；若涉及对话节奏、心理细节、暧昧或身体细节，必须读相关全文而非摘要）→ L3 远场（前 10 章切片、章节卡片、时间线切片）→ L4 冷区（远期章节与无关全文，默认排除）。再读角色、知识、追踪、进度。结构卡与权威正文冲突时以正文为准并标记差异，不得擅自改写卡片。用下方注入模板汇总。
2. **写场景微逻辑卡**：每个场景一张，只写动作链、因果链、信息变化，不写完整句子。
3. **确认微逻辑卡**：与用户确认（简单场景可默认通过，但仍需内部核对）。
4. **写细纲**：场景列表 / 对话要点 / 关键描写 / 爽点 / 钩子 / 情感曲线。
5. **确认细纲**：等用户确认后再写正文。
6. **写正文**：按细纲推进，每段前执行"动作前四问"，插入 `<!-- LOGIC: time= | loc= | present= | info= -->` 注释。
7. **逻辑扫描**：调用 `generate_logic_matrix.py`，检查时间线、地理移动、信息边界、冻结状态；出扫描报告（通过项/待修复项）。
8. **严格质检**：连续性复核 → 去 AI 味（第 5.1 节 + sepia rubric 诊断）→ B 表评分（6.3）→ 四维审稿（6.4）→ 判定是否达标。评审面板只出建议，不代替本步的判定。
9. **修改定稿**：P0 全改、P1 原则上全改、P2 记录；改动后复跑第 7、8 步；更新切片、档案、进度。
10. **成稿输出**：按第 7 节六段式交付。

**上下文注入模板**（内部使用，不交用户）：

```
[大纲] 章节/故事日期/时间跨度/上章结束时刻/节拍/爽点@位置/情绪曲线/章尾钩子
[角色] 每个出场角色：当前状态 / 性格标签 / 关系状态
[世界] 一句话世界观 / 当前地点及势力 / 纪年季节 / 规则限制 / 文化禁忌 / 地图状态
[逻辑] 冻结时间地点 / 各角色冻结状态 / 知情边界（谁不能表现出知道什么）/ 待解决问题
[知识] 时代设定 / 品牌对照 / 物价锚点 / 禁用词
[追踪] 活跃伏笔 / 本章需回收 / 本章需新设
[要求] 目标字数 / POV / 多线标记
```

**微逻辑卡格式**：

```markdown
---
scene: {scene-01}
chapter: {NN}
location: {精确地点}
start_time: {HH:MM}
end_time: {HH:MM}
characters_present:
  - {角色}: {位置}，{状态}，{知道什么}，{想要什么}
---
## 进入状态   {时间/地点/在场/各人状态与信息}
## 动作链     1→2→3（每步：谁做什么，导致什么）
## 退出状态   {时间/地点/变化了什么/新产生的信息}
```

**动作前四问**（写每段前内部自检）：①这段发生在何时何地？②谁在场、谁知道什么？③动作的物理因果成立吗？④与上一段的衔接有无跳步？

### 4.3 修改型：快车道（统一修改模式）

**触发**：改/调整/替换/删掉/润色这句。**原则**：说改就改，不空谈建议。

1. 确认用户指定的精确范围（段落/句子/词）。
2. 只改指定内容——不动细纲、不动大纲、不动冻结设定。
3. 不重写微逻辑卡、不重跑四问、不主动做完整质检。
4. 最小同步：改动 > 10 字时更新 `word_count` 与 `progress.json`；涉及逻辑信息变化时重跑逻辑矩阵；< 500 字且未触及关键设定可跳过脚本。
5. 状态从 `final` 降为 `polishing`，不自动触发复检。

### 4.4 批量创作模式（可选，来自 chinese-novelist）

仅当用户明确要求"一次性写完/批量/别问直接写/多章并行/打开书房"时启用。**一旦进入，全程不向用户确认，逐章写完才报告；不得中途提问或停下等确认。**

**工作区**（与默认 `.novel/` 不混用）：`./.chinese-novelist/{YYYYMMDD-HHmmss}-{书名}/`，内含 `00-人物档案.md`、`01-大纲.md`、`02-写作计划.json`、`03-文风基准.md`、`99-章节摘要.md`、`第{XX}章-{标题}.md`。

**四阶段流程**（详细指令见 `references/chinese-novelist/flows/`）：

1. **三层递进问答**（phase1）：核心定位（题材/主角/冲突）→ 深度定制（世界观/视角/主题/章数/每章字数）→ 标题生成。与第 1.3 节立项卡合并使用：用立项卡固化结果，不重复问。
2. **规划+确认**（phase2）：生成上述项目文件与写作计划 JSON（`writingMode`、`minWordsPerChapter`、`batchSize`）。批量模式下这一次确认后不再打断。
3. **疯狂创作**（phase3）：按 `writingMode` 选一种——
   - `serial` 串行：主 Agent 逐章写，写完立即认领下一章。
   - `subagent-parallel` 并行：章节分成不重叠批次，各派子 Agent 串行写、批次间并行；共享文件只用 Edit 且改前重读，禁止 Bash 整体重写。
   - `agent-teams` 协作：宿主有多 Agent 团队能力时用共享任务认领，每章独占；无此能力时回退到并行模式。
   - 每章执行 `references/chinese-novelist/flows/chapter-checklist.md` 的阶段 A–D（唯一事实源，不得增删步骤）。**中断续写**：从 `02-写作计划.json` 中 `in_progress`/`failed` 的章节继续。
4. **自动校验修复**（phase4）：跑 `validate_project.mjs`，失败项派回原 worker，最多 3 轮；未通过标记 `needs_attention`，不谎称完稿。

**逐章清单 A–D 的精华（与 4.1 十步流程互补，批量模式必用）**：
- A 写前：读写作计划→大纲→设定/事实词典→人物档案与上章摘要→**上一章结尾原文 500–800 字**→文风基准。**动笔前最后读到的必须是正文语态文字，不是大纲表格**。
- B 撰写：章首引子七式、正文达标、结尾钩子十三式；数字事实先登记再写，禁止现场编造。
- C 优化：数字一致性 + **"自报数字实地数一遍"**（文中说"八个字"就数八个字）；信息边界；去 AI 味；跑 `check_chapter_wordcount.mjs` 卡字数下限，不足则按扩充指南定向扩充再复检。
- D 收尾：写 300–500 字章节摘要（区分已知/未知/误以为、公开表态/真实打算、未了事项）→更新设定词典→更新计划状态→第 1 章做文风校准段落。

**小说书房（可视化，Node ≥16 免安装）**：进入批量创作阶段时自动后台启动，无需用户提出：

```bash
node "{skillBaseDir}/scripts/node/visual/workbench.mjs" --workspace <作品集合目录> --detach
```

`{skillBaseDir}` = 本 skill 安装根目录的绝对路径（派生子 Agent 时必须替换）。`--detach` 必带，否则阻塞到超时。默认端口 5112，已运行自动复用，把打印的地址发用户即可，不要重复启动。**红线**：页面绝对只读，唯一可写是用户的设置偏好；停止时只终止本次启动的进程，不按名称杀所有 Node。用户主动要"看书房/打开书房"时同样直接启动，不进入创作问答。

### 4.5 评审子模式（Calliope，只诊断不代写）

**入口触发**：用户点名下列任一技能，或说"只看不改/只诊断/写编辑信/试读反馈/技法练习"。**铁律：本模式绝不写或重写作者正文，也不把建议直接落到章节文件里。** 用户随后明确要求"按建议改"时，退出本模式并走 4.3/4.2。

| 类别 | 技能（`references/calliope/skills/` 下） | 输出 |
|---|---|---|
| 编辑类 | `editorial/developmental-editor`、`line-editor`、`copy-editor`、`continuity-editor` | 结构/节奏/弧线编辑信；句子层问题定位（指出弱句但不重写）；语法标点一致性逐条标注；事实与时间线矛盾 |
| 人物类 | `character/reverse-character-cards`、`character-card-builder` | 从正文反推人物卡；一次一问的建卡访谈 |
| 评审模拟 | `critique/agent-first-pages`、`beta-reader-panel`、`workshop-critique` | 经纪人开篇判断；多读者人格逐章反应；Milford/Clarion 式多声部批评 |
| 技法训练 | `craft/dialogue-gym`、`scene-architecture`、`psychic-distance`、`prose-rhythm` | 理论 → 练习 → 作者写 → 排名反馈 → 下一练；不替作者完成练习 |

**输出契约（所有评审技能共用）**：
1. 先声明 lens：应用哪些原则、为本作品重释哪些、搁置哪些；只问无法推断的问题，并在开头声明可证伪的作品画像。
2. 每条意见包含位置（章/场景）+ 页面证据 + 为什么重要 + 面向作者的开放问题；通用于任何书的空话直接删掉。
3. 先给 2–3 个根因诊断，下游症状归入其下；区分"工艺共识缺陷"与"本编辑口味"，标注置信度。
4. 按作品自身目标评价，不拿它没追求的体裁目标扣分。
5. 可选 Calliope MCP 回写只作为增强；无连接器时技能必须完整可用。

**与四维审稿的关系**：评审子模式的读者面板结果填入 6.4 的"读者视角/平台视角"，但不改变权重，也不替代 P0/P1/P2 判定。

### 4.6 旧稿摄取子模式（plotrail intake）

**入口触发**：接手已有稿件、旧稿精修、从正文反推设定、学习作者风格。读 `references/plotrail/intake/SKILL.md`，按诊断 → 逐章精修 → 去 AI 味 → 风格学习 → 一致性审稿的顺序执行。

- 先诊断再改动；诊断报告写入 `tracking/`（映射见 2.1），不把来源稿整本加载。
- 从作者手改稿提取编辑画像时，只使用作者真实修改作为证据；AI 自己起草的文本不得当作作者风格样本。
- 反推得到的 canon 需作者确认后才进入 `.novel/` 冻结档案。
- 精修完成后仍按第 6 节评分与第 7 节交付；本子模式不改变"先诊断后修改"的总原则。

---

## 5. 打磨阶段：文风、对话、节奏、连续性

### 5.1 文风控制（统一写作规范）

**第一稿从具体说话者和材料出发**，像给一个不了解此事的人讲一件你确实知道的事：

- 开头尽快碰到事情，不预告全文结构；一段只完成一件事；新段落必须带来新事实/动作/区别/后果。
- 后一段接住前一段留下的问题，推进靠材料和因果，不靠"更深一层""真正的问题"这类路标。
- 先让主语和动作出现，再接时间、原因、条件；白话打底，古意从词序停顿里来，不靠生僻字和成语堆砌。
- 动作/细节/原话已经写出感情就停，不追在后面解释；允许来自眼前内容的重复、自我修正和岔话。
- 写完就停，不强装升华和首尾呼应。
- 五感描写要具体，比喻要新鲜；避免"时间保管细节""焦虑显出形状"这类抽象名词配具体动词。

**对话润色**：
- 对话要符合角色的职业、籍贯、方言、knowledge 边界；口语有省略和节奏，不写成说明书。
- 对话占比：≤25% 优、26–35% 良、36–40% 关注、>40% 必须压缩；连续 3 章占比上升要预警（番茄平台口径）。
- BOSS 级敌人禁止靠"说服/感化/理解"三句话解决（话疗禁令）；普通敌人对话解决每卷限 1 次，精英敌人需 3 章以上铺垫。战斗章至少有 3 次实质攻防、战术博弈与代价。

**节奏调整**：
- 每章至少一个爽点；爽点公式 = 铺垫 → 冲突 → 释放 → 副作用（四段式，不靠排比）。
- 情绪曲线有起点、转折、落点；连续 3 章不可走同一结构（循环模式检测：同模式 2 次 WARN、3 次 FAIL）。
- 高潮章必须是真高潮；每 5 章执行一次循环模式审计。

**去 AI 味**：命中即改的表达动作——假对比（"不是X而是Y"式抬高）、无信息增量的单句收尾、格言式伪深度、强凑三项排比、万能破折号、限定词堆叠、AI 高频词（此外/值得注意的是/综上所述）、意义拔高、宣传语、借权威、装饰性粗体标题、客服腔、首句复读标题、套话收尾。逐条命中后回到原文核对：删掉是否丢信息？不丢才改。31 条完整分类与"保留边界"示例见 `references/humanizer-zh/SKILL.md`；活人感成稿硬禁令见 `references/human-writing/SKILL.md`。

**sepia 三 pass（合并自 sepia，按文本类型路由）**：小说/叙事走 `narrative-pass.md`（叙事架构）→ `discourse-pass.md`（篇章推进）→ `style-pass.md`（措辞风格），诊断用 `rubric.md`；拆成"架构 → 篇章 → 措辞"三层，先修深层再修表层。操作分四种：`write`（新写）、`review`（仅诊断）、`refactor`（最小原位修改）、`recreate`（完全重写）。**refactor/recreate 必须先出完整缺陷清单，再逐项修**，不得 paraphrase 了事。替换/删除优于插入（约 74/18/8）；结尾做删除测试与回退测试，删掉仍成立的补充段就删。中文文本在 style-pass 阶段加读 `references/sepia/references/languages/zh.md`。全篇只选 3–5 种手法并留白，不要堆满技巧。

**风格基线优先**：作者本人样本或作品 `knowledge/文风基线.md` 中的习惯优先于通用规则；不要删掉作者真实使用的口癖，也不要把 AI 起草的文本当样本。模型指纹只作写作/诊断先验，不据文本反推模型，不承诺通过任何检测器。

> **活人感严格模式（默认开启）**：第 0.2 节的破折号/三项排比规则已与 `references/human-writing/SKILL.md`「成稿绝对不能出现」对齐——全禁破折号、三项同构排比两项为限。去 AI 味时按该清单逐项核：`check_prose.py` 扫硬禁令（翻案腔/黑话/路标词/破折号/提示性冒号），命中即改到清零；humanizer-zh 的 31 条用于判断"是否真有问题"，其"有意的排比/破折号可保留"边界在本版**不适用**（严格模式已收紧）。用户本次明确要求宽松处理时，以用户指定为准（第 0.1 节第 1 条）。

### 5.2 连续性检查（写后必做）

| 检查对象 | 检查内容 | 工具/档案 |
|---|---|---|
| 时间线 | 本章起始时刻紧接上章结束；无时间倒流；上下午/日期标注清晰 | `tracking/时间线.md`、逻辑矩阵 |
| 地理 | 从 A 到 B 的时间/交通符合地图；同一人不同时两地；未解锁区域不出现细节 | `worldbuilding/map/`、`generate_map.py` |
| 人物 | 称呼、在场、职业行为、方言、情感状态与档案一致；新增配角已建档 | `characters/` |
| 信息边界 | 角色不表现出不知道的信息；知道的信息按性格反应 | `tracking/知情边界.md` |
| 世界规则 | 金手指/能力使用不超限制；势力立场一致；文化禁忌无误触 | `worldbuilding/systems/` |
| 伏笔钩子 | 前章钩子已回收；本章伏笔已登记；无超 10 章未回收的活跃伏笔 | `tracking/伏笔.md`、`hooks.json` |
| 段落逻辑 | 每段四问已过、HTML 注释完整（定稿前清除） | `logic/paragraph-checks/` |
| canon 五类 | 死亡、秘密、承诺、已确立事实、姓名/称呼与台账一致；未批准的变更请求不得潜入正文 | `tracking/`、`logic/logic-state.json` |
| 章节合同 | `must_happen` 全满足、`must_not_happen` 全避开、`secrets_preserved` 未泄露 | `outline/细纲/`、第 4.1 节合同字段 |

只诊断不改稿时，使用 `references/calliope/skills/editorial/continuity-editor/SKILL.md` 输出矛盾清单；修改仍按 4.3/4.2 执行。

---

## 6. 质量约束（统一评分体系）

### 6.1 三级处置

- **P0 致命**：无授权内容、时间倒流、角色严重 OOC、BOSS 被话疗解决、核心设定自相矛盾、抄袭原文 → 必须改，不改不交。
- **P1 严重**：爽点缺失、节奏塌陷、对话超标、情感直给、世界观细节冲突 → 原则上全改。
- **P2 一般**：比喻不够新、句式略单一、非关键描写冗余 → 酌情改并记录。

### 6.2 A 表：拆文/对标六维（用于立项与市场分析）

| 维度 | 权重 | 维度 | 权重 |
|---|---|---|---|
| 开篇力 | 18% | 世界观 | 12% |
| 节奏感 | 22% | 文学性 | 18% |
| 人物塑造 | 18% | 表达效率 | 12% |

### 6.3 B 表：成稿质检九维（用于章节定稿）

| 维度 | 权重 | 合格线 |
|---|---|---|
| 逻辑性 | 18% | 85 |
| 角色一致性 | 16% | 85 |
| 世界观一致性 | 8% | 85 |
| 时代适配度 | 14% | 80 |
| 对话自然度 | 11% | 80 |
| 文学性 | 10% | 75 |
| 情感表达 | 10% | 80 |
| 节奏感 | 9% | 75 |
| 去系统化 | 4% | 90 |

**判定**：综合 <70 立即重写；70–84 修改后复检；≥85 且无 P0 可定稿。单维度低于其合格线也要单独修复。

### 6.4 四维审稿（定稿前，权重固定）

编辑视角 22%（商业价值/开篇力/节奏）· 读者视角 28%（代入感/期待感/弃书风险）· 平台视角 20%（读完率/留存/推荐适配，按目标平台；英文作品按出版/连载平台惯例）· 作者视角 30%（设定一致性/伏笔/OOC/时间线）。评级 S/A/B/C/D；输出每维分数、总体评价、毒点清单（P0/P1/P2）、修改建议。

**视角增强（不改变权重）**：编辑视角可调用 `developmental-editor`/`line-editor`/`copy-editor`/`continuity-editor`；读者视角可调用 `beta-reader-panel`/`agent-first-pages`/`workshop-critique`；作者视角沿用本地档案核对。调用即进入 4.5 评审子模式，只出意见、不写正文。sepia 的 rubric 命中项并入"去系统化"与 P1/P2 清单，不并入 B 表权重。

---

## 7. 成稿输出（统一六段式，顺序固定）

每章定稿交付必须按此顺序、这些字段，不得增删主项：

```markdown
## 第 {N} 章交付：《{标题}》

1. **正文**：{章节正文文件路径} ｜ 字数 {N}
2. **质检摘要**：B 表综合 {N}/100（{可发布/需复检}）｜ 四维审稿 {S/A/B/C/D} ｜ P0 {N} / P1 {N} / P2 {N}
3. **爽点与钩子**：本章爽点 {类型@位置} ｜ 章尾钩子 {类型+内容} ｜ 回收伏笔 {} ｜ 新设伏笔 {}
4. **连续性摘要**：时间线 {起点→终点} ｜ 地理移动 {} ｜ 知情边界关键变化 {}
5. **设定与档案更新**：新增角色/地点/势力 {} ｜ 设定锁变更 {} ｜ profile/切片/矩阵已同步 {是/否}
6. **下章建议**：{承接钩子} ｜ 建议爽点/情绪走向 ｜ 需回收伏笔 ｜ 风险提示 {}
```

- 用户只要正文时，可以只交正文，但上述 2–6 项仍须在内部完成并存档。
- 不把内部提纲、规则检查、创作过程、HTML 注释、逻辑矩阵原文交给用户。
- 平台有特殊交接格式（如番茄 `handoff_current.md`）时，在六段式之外另附，不替代六段式。

---

## 8. 工具与资源索引

### 8.1 可执行脚本（`scripts/`）

| 脚本 | 用途 | 调用 |
|---|---|---|
| `generate_logic_matrix.py` | 扫描正文 `<!-- LOGIC -->` 注释生成逻辑矩阵 | `python scripts/generate_logic_matrix.py chapters/ -o .novel/tracking/逻辑矩阵.md` |
| `generate_map.py` | 地图 JSON → SVG/HTML，迷雾层级可视化 | `python scripts/generate_map.py .novel/worldbuilding/map/world.json -o .novel/worldbuilding/map/` |
| `check_prose.py` | 文风硬禁令扫描（破折号/冒号/翻案腔等） | `python scripts/check_prose.py {稿件路径}` |

**来源仓库脚本（按需调用，均为 Python 3 标准库）**：

| 脚本 | 用途 | 调用 |
|---|---|---|
| `references/wgw-novel-writing/scripts/check_manuscript_text.py` | 纯文本稿件结构检查（警告不等于文风缺陷） | `python references/wgw-novel-writing/scripts/check_manuscript_text.py {文件或目录}` |
| `references/sepia/scripts/check_persona.py` | 校验 sepia persona 文件格式 | `python references/sepia/scripts/check_persona.py {persona.md}` |
| `references/plotrail/scripts/init_novel_project.py` | 仅当用户要求 plotrail 原生结构时初始化 canon 骨架 | `python references/plotrail/scripts/init_novel_project.py {项目目录}` |
| `references/book-writer/assets/book-memory-bank/Production/Scripts/book.py` | 可选审计/连续性/Word/EPUB 导出（需 Pandoc） | `python .../book.py check|audit N|continuity|export all` |

**Node 脚本（`scripts/node/`，需 Node ≥16，免安装，仅批量模式用）**：

| 脚本 | 用途 | 调用 |
|---|---|---|
| `node/visual/workbench.mjs` | 小说书房：只读可视化 + SSE 自动刷新，端口 5112 | `node scripts/node/visual/workbench.mjs --workspace <目录> --detach` |
| `node/writing/check_chapter_wordcount.mjs` | 单章字数核验（退出码 0 达标/1 不足/2 错误） | `node scripts/node/writing/check_chapter_wordcount.mjs <章节> <下限> --json` |
| `node/writing/validate_project.mjs` | 全书校验，回填字数与状态 | `node scripts/node/writing/validate_project.mjs <项目目录> --json` |
| `node/writing/init_chapter_summaries.mjs` | 预建章节摘要小节 | 见 `references/chinese-novelist/flows/phase2-planning.md` |

### 8.2 参考资源（`references/`，按需加载）

| 目录 | 内容 |
|---|---|
| `references/novel-analyze/references/` | 拆文方法论、文风学习指南 |
| `references/novel-character/references/` | 人物设计方法论（题材速配决策表） |
| `references/novel-worldbuilding/` | TEMPLATES.md（三套题材模板）、references/世界地图构建方法.md、examples/ |
| `references/novel-logic/` | templates/（微逻辑卡/四问/逻辑矩阵）、examples/ |
| `references/fanqie-novel-skill/` | references/（平台规则/去味/战斗/对话/循环模式）、assets/project-template/（story_bible 等 9 份） |
| `references/human-writing/` | references/（fiction/reality/forum-prose/formats/revision）、dist/ 蒸馏版 |
| `references/humanizer-zh/SKILL.md` | 31 条 AI 味模式与保留边界 |
| `references/novel-writing/WORKFLOW.md` | 原十步流程详细版（本地旧流程，勿与 wgw 仓库混淆） |
| `references/ai-fiction-writer/` | PRD.md、写作工作流.md（体系设计背景） |
| `references/chinese-novelist/flows/` | 批量模式 10 份流程：phase0-4、chapter-checklist（逐章唯一事实源）、chapter-state |
| `references/chinese-novelist/guides/` | 11 份写作指南：标题/人物/情节结构/大纲/章节/对话/钩子/扩充/摘要模板 |
| `references/sepia/` | SKILL.md + references/（三 pass、rubric、模型指纹、中文校准、voice/persona）；MIT |
| `references/wgw-novel-writing/` | SKILL.md + 11 篇 references（规划/认知层/场景因果/对话与行为/风格保真/稿件生命周期）+ examples/ + 文本检查脚本；MIT |
| `references/book-writer/` | SKILL.md + 18 篇 references + book-memory-bank 模板与脚本；MIT，第三方声明见 `THIRD_PARTY_NOTICES.md` |
| `references/calliope/` | 13 个只读编辑/试读/技法技能 + PRINCIPLES.md；MIT，Core Rule：不代写正文 |
| `references/plotrail/` | SKILL.md + canon/chapter-workflow/human-edit-loop + `intake/`（旧稿摄取 8 篇）+ 中文案例；MIT |
| `references/awesome-novel-writing/` | 按创作流程分类的工具索引、选型方法论、中文 README；非可运行 skill，仅作资料 |

### 8.3 加载纪律

- 立项时：读本文件第 1.3 节 + `references/novel-analyze/references/` 按需。
- 设计时：读第 3 节 + 对应题材模板。
- 写作时：只读本文件主流程，不要加载全部 references。
- **批量模式**：只读第 4.4 节 + `references/chinese-novelist/flows/chapter-checklist.md`，按章型再取对应 guides；书房脚本用绝对路径 `{skillBaseDir}`。
- **评审模式**：只读第 4.5 节 + 用户点名的那一个 `references/calliope/skills/**/SKILL.md`；一次只读一个技能，不把 13 个全加载。
- **旧稿摄取**：只读第 4.6 节 + `references/plotrail/intake/SKILL.md`，其余按诊断结果取用。
- 打磨时：命中哪类问题读哪份（中文去 AI 味读 humanizer-zh + sepia 中文校准；英文读 sepia 三 pass；审稿读第 6.4 节）。
- 脚本按需调用，不为"保险"全部运行。`{skillBaseDir}` = 本 skill 安装根目录的绝对路径 `C:/Users/10842/.workbuddy/skills/novel-studio`；派生子 Agent 时必须替换该占位符。
