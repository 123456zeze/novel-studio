# Novel Studio

AI 长篇小说创作一体化工作台。把 6 个开源写作仓库与既有能力整合为**单一入口 Skill**，同时支持中文与英文小说写作，覆盖选题构思、世界观与角色设定、情节大纲、章节撰写、续写、改写润色和风格一致性控制。

在 WorkBuddy 中通过 `@skill:novel-studio` 调用，或直接用自然语言触发（写小说、开新书、设定人物、写章节、续写、改稿、去 AI 味、审稿等）。加载后只阅读 `SKILL.md`，方法论细节按意图从 `references/` 按需取用。

- 仓库：https://github.com/123456zeze/novel-studio
- 许可证：MIT（顶层 LICENSE 覆盖整合工作；各来源组件保留各自 LICENSE 与第三方声明）
- 整合说明：详见 `references/INTEGRATION.md`

---

## 项目文件

### 顶层

| 文件 | 说明 |
|---|---|
| `SKILL.md` | **唯一统一入口**。含 10 种意图判定、冲突裁决（第 0.2 节）、中英文双语模式（0.4）、六阶段主流程、十步正文流程、质量约束、六段式交付格式与能力路由表。所有来源能力的调用规则都以本文件为准 |
| `README.md` | 本文件，介绍项目文件结构与使用方式 |
| `LICENSE` | 顶层 MIT 许可，并列出各 vendored 组件的许可归属 |
| `references/INTEGRATION.md` | 整合台账：六仓库能力矩阵、原安装/配置方式与依赖、重复功能合并表、冲突裁决、部署结构、调用规则与已知边界 |

### `references/` — 方法论与来源资产

| 目录 | 内容与来源 |
|---|---|
| `sepia/` | 去 AI 味三 pass（叙事架构 / 篇章推进 / 措辞风格）、30 项 rubric、模型指纹、中文校准、voice 与 persona 模板及校验脚本（MIT） |
| `wgw-novel-writing/` | 长文 L0–L4 上下文分层、场景因果与认知层、对话与行为、风格保真、稿件生命周期，含教学案例与纯文本稿件检查脚本（MIT）。因与旧 `novel-writing/` 重名而独立命名 |
| `book-writer/` | Book Memory Bank 协议、18 篇方法论、人物与世界观设定表、Scene Card / Pacing Blueprint 模板、连续性台账与 Word/EPUB 导出脚本（MIT，附 THIRD_PARTY_NOTICES.md） |
| `calliope/` | 13 个只读编辑 / 试读 / 技法训练技能与 PRINCIPLES.md。铁律：只诊断、不代写作者正文（MIT） |
| `plotrail/` | canon 门控、章节合同字段、人改循环、初始化脚本，以及 `intake/` 旧稿摄取 8 篇参考与中文案例（MIT） |
| `awesome-novel-writing/` | 按创作流程分类的工具索引、选型方法论与中文 README。资源合集，非可运行 Skill（MIT） |
| `novel-analyze/`、`novel-character/`、`novel-worldbuilding/`、`novel-logic/` | 既有能力：拆文与文风学习、人物设计方法论、世界观模板与地图构建、微逻辑卡与四问模板 |
| `fanqie-novel-skill/`、`human-writing/`、`humanizer-zh/` | 平台规则与去味、活人感成稿硬禁令、31 条 AI 味模式分类 |
| `novel-writing/`、`ai-fiction-writer/`、`chinese-novelist/` | 原十步流程详细版、体系设计 PRD、批量创作流程与写作书房指南 |

### `scripts/` — 可执行工具

| 文件 | 用途 |
|---|---|
| `check_prose.py` | 中文成稿文风硬禁令扫描（破折号、同构排比、翻案腔、路标词等） |
| `generate_logic_matrix.py` | 从正文逻辑注释生成时间线 / 地点 / 在场 / 信息状态矩阵 |
| `generate_map.py` | 由地图 JSON 生成 SVG / HTML，支持迷雾层级可视化 |
| `node/visual/` | 小说书房：只读可视化看板与自动刷新（Node ≥16，批量模式用） |
| `node/writing/` | 单章字数核验、全书校验、章节摘要预建与章节状态机（Node ≥16） |

各来源仓库自带的脚本保留在对应 `references/` 子目录中，例如 sepia 的 persona 校验、wgw 的稿件文本检查、plotrail 的项目初始化、book-writer 的审计与导出工具。

---

## 能力覆盖

| 阶段 | 主要内容 |
|---|---|
| 立项 | 四维立意检查、题材定位、市场拆文、立项卡 |
| 设计 | 世界观与设定锁、统一角色卡与知情边界、金手指规则、连续性台账 |
| 规划 | 卷章拆分、细纲、章节合同、爽点与钩子、伏笔台账 |
| 生产 | L0–L4 上下文加载、场景微逻辑卡、十步正文流程、逻辑扫描 |
| 打磨 | 文风控制、对话润色、节奏调整、sepia 三 pass 去 AI 味、四维审稿与只读评审面板 |
| 交付 | 修改迭代、连续性终检、六段式交付、进度与档案同步 |

---

## 关键约定

- `.novel/` 是唯一默认工作区；plotrail、book-writer、wgw 的原生目录字段按 `SKILL.md` 第 2.1 节固定映射，不并行维护第二套真相源。
- 活人感严格模式默认开启：中文成稿禁用破折号、三项同构排比以两项为限；英文作品存在作者风格基线或用户明确指定时可覆盖。
- Calliope 系技能只在「评审子模式」输出诊断与建议，不直接改正文；用户明确要求后再落笔。
- 三张评分表（拆文 A 表 / 成稿 B 表 / 四维审稿）权重固定，sepia rubric 与试读面板只作诊断增强。
- 冻结设定（含角色死亡、秘密、承诺、姓名、核心规则）不可静默改动，变更须走设定锁流程。
- 中英文判定顺序：用户本次指定 > 作品现有语言 > 默认中文；语言差异只在第 0.4 节切换。

---

## 环境与依赖

- `scripts/` 下的 Python 工具及来源仓库脚本仅依赖 Python 3 标准库。
- `scripts/node/` 需 Node ≥16，免安装第三方包，仅批量创作模式使用。
- Word / EPUB 导出为可选功能，需 Pandoc；环境缺失时降级为 Markdown 交付，不会用模型重写正文。
- Calliope 的 MCP 回写为可选增强，无连接器时 13 个技能仍完整可用。

---

## 来源

整合自以下 6 个开源仓库，均为 MIT 许可，原 LICENSE 随各自资产保留：

`Nanako0129/sepia` · `wgwtest/novel-writing` · `kshanxs/book-writer-skill` · `Calliope-Editor/writing-skills` · `waylean/plotrail` · `ZanePoe/awesome_novel_writing`

冲突裁决、重复功能合并与逐仓库依赖清单见 `references/INTEGRATION.md`。
