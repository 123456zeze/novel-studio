# Novel Studio 整合记录（六仓库 → 统一 skill）

本文件是 `novel-studio` 的整合台账：记录来源仓库的能力、原安装/配置方式与依赖，重复功能的合并去向，冲突裁决理由，以及部署后的调用规则。日常创作**不要读本文件**，只读根目录 `SKILL.md`；本文件供维护、排障与二次扩展使用。

整合日期：2026-12-05。统一入口：`C:/Users/10842/.workbuddy/skills/novel-studio/SKILL.md`（用户级 skill，名称 `novel-studio`）。

---

## 1. 六仓库能力矩阵

| 仓库 | 定位与核心能力 | 原安装/配置 | 依赖 | 本版处置 |
|---|---|---|---|---|
| `Nanako0129/sepia` v0.13.0 | 去 AI 味：小说三 pass（叙事架构/篇章推进/措辞风格）、30 项 rubric、四种操作 write/review/refactor/recreate、模型指纹、voice/persona、中文校准、每篇只用 3–5 手法 | `npx skills add Nanako0129/sepia -g`；或 `claude plugin marketplace add` + `install`；手动复制 `skills/sepia/` 到 `.agents/skills/` | 主体纯 Markdown；Python 3 标准库（persona/版本校验）；无 API key | 复制主 skill 与 `references/` 到 `references/sepia/`，脚本一并保留。三 pass 并入 5.1；review/refactor/recreate 并入 1.2 与 5.1；模型指纹降级为先验，不宣称检测器能力 |
| `wgwtest/novel-writing` | 叙事工艺：规划/续写/审校三阶段；L0–L4 长文上下文分层；读者知识≠作者知识、重要角色不可裸登场、场景感知权限、认知改变选择与语言、视角不独占决策、对话经行为产生因果、每段须改变处境；稿件生命周期与作者反馈闭环 | `npx skills add https://github.com/wgwtest/novel-writing --skill novel-writing`；或 clone 后复制 `novel-writing/novel-writing/` 到 `~/.agents/skills/`；Windows 有 install-local-dev-link.ps1 | 宿主 Codex/兼容 agent；Node 仅安装需要；Python 3 标准库（文本检查脚本） | 因与旧 `references/novel-writing/WORKFLOW.md` 同名，部署为 `references/wgw-novel-writing/`。硬规则并入 3.1/4.1，LOD 并入 4.2 第 1 步，稿件生命周期映射到 2.1 |
| `kshanxs/book-writer-skill` v3.0.0 | Book Memory Bank（Core/Style/Production）跨会话记忆；continuity_ledger（死亡/秘密/承诺/事实/姓名）；Pacing Blueprint 与 Scene Card（Goal–Conflict–Outcome–Aftermath）；10 类世界设定表；冷读；按 Language→Emotion→Dialogue→Pacing→Continuity 评审；修订快照；`[NEED RESEARCH]` 门控；Word/EPUB 导出；多体裁 | `npx skills add https://github.com/kshanxs/book-writer-skill --skill book-writer`；初始化时复制 `assets/book-memory-bank/` 到项目根并建 Chapters/Outlines/Research/Revisions/Manuscript | Python 3.8+、Pandoc（docx/epub）；可选 Vale/Harper/EPUBCheck；配套 skill research-dojo/calligraph-sensei（不自动安装） | 部署为 `references/book-writer/`。记忆库字段映射到 `.novel/`（2.1）；五类连续性台账并入 3.2/5.2；导出作为可选交付（2.2），Pandoc 缺失降级 Markdown；不自动安装配套 skill |
| `Calliope-Editor/writing-skills` | 13 个"只增强、不代写"技能：4 编辑、2 人物、3 评审模拟、4 技法训练；lens 声明、位置+证据+风险输出契约、根因优先、置信度标注；可选 MCP 回写 Map/marginalia | `npx skills add calliope-editor/writing-skills`（或 `--skill line-editor` 单装）；也可单贴 `SKILL.md` | 纯 Markdown；Calliope MCP + 订阅为可选增强，无它也可用 | 部署为 `references/calliope/`。作为 4.5 评审子模式接入，铁律"绝不写或重写正文"；6.4 视角增强不改变三张评分表权重 |
| `waylean/plotrail` | 双 skill：plotrail 从零创作 + plotrail-intake 旧稿摄取；story proposal 门控；故事圣经；章节合同（must_happen/must_not_happen/reveals/secrets_preserved/foreshadowing/hook_out/continuity_risks）；连续性审稿；作者编辑画像；canon 不可静默更改；`continuation_brief` 减少上下文 | clone 后复制 `plotrail/plotrail/` 到 `~/.codex/skills/plotrail`（intake 同理），调用名 `$plotrail`；无 setup/环境变量 | Python 3 标准库（初始化脚本）；可选 web search 做趋势研究 | 部署为 `references/plotrail/`（含 `intake/` 与中文案例）。canon 门控并入 3.2；章节合同并入 4.1；旧稿摄取成为 4.6；原生 canon/ 目录默认不创建 |
| `ZanePoe/awesome_novel_writing` | 非 skill，awesome-list：59 个项目按创作流程分 7 类，14 个去重参考；Stars/活跃度/近期提交加权排名；含中文项目与多语言 README | 无需安装；`git clone` 或读 raw 文档；维护脚本才需要 `gh login`/`GH_TOKEN` | Python 3、GitHub REST API、GitHub Actions（仅维护） | 部署为 `references/awesome-novel-writing/`（README、中文 README、docs/、projects.json）。只在立项选型时参考；排名≠质量，链接项目许可证各自独立 |

许可证：六个仓库均为 MIT（Calliope 版权归 Rhymenoceros s. r. o.，book-writer 有第三方改编声明见其 `THIRD_PARTY_NOTICES.md`）。分发时保留各自 LICENSE 与声明；外部工具（Pandoc GPL-2.0+ 等）按各自许可。

---

## 2. 重复功能合并表

| 能力 | 来源 | 合并去向 | 处理原则 |
|---|---|---|---|
| 去 AI 味 / 活人感 | 本地 human-writing、humanizer-zh、fanqie 去味 + sepia + book-writer humanizing_prose + plotrail anti-ai-prose | SKILL.md 5.1 + 0.2 硬禁令 | 本地严格模式为默认；sepia 提供分层诊断与两阶段改写流程；其余只作补充，不放宽禁令 |
| 角色设定 | 本地 novel-character + book-writer 角色表 + plotrail canon + Calliope 人物卡 | 3.1 统一角色卡 + 深化字段 | 本地字段为主，补 desire/fear/wound/mask/private self 等；反推卡只作候选，须作者确认 |
| 世界观与设定锁 | 本地 worldbuilding + book-writer world_gita + plotrail canon-schemas | 3.2 + 2.1 映射 | 一份 `.novel/` 档案；变更请求统一走设定锁流程 |
| 大纲与场景 | 本地 outline/细纲 + wgw planning/scene-and-structure + book-writer Scene Card + plotrail 章节合同 | 4.1 固定字段 + 合同强化字段 | 固定字段不可增删；强化字段按需添加 |
| 上下文/长文加载 | 本地前 10 章切片 + wgw L0–L4 + plotrail 最近 3–5 章摘要 | 4.2 第 1 步 L0–L4 统一策略 | 近场读全文、远场读摘要、冷区排除；禁止全本加载 |
| 审稿/评审 | 本地四维审稿 + Calliope 13 技能 + sepia rubric + book-writer cold reader | 6.4 主表 + 4.5 评审子模式 | 主表权重不变；Calliope 只出意见；sepia 命中项并入去系统化与 P1/P2 |
| 记忆/状态 | 本地 progress + tracking + book-writer Memory Bank + plotrail state_ledger | 2.1 字段映射 | 唯一真相源 `.novel/`，不并行维护第二套 |
| 续写 | 本地十步流程 + wgw Drafting + plotrail chapter workflow + chinese-novelist 批量 | 4.2（精工）/ 4.4（批量） | 用户明确"批量/别问"才切自驱模式 |
| Word/EPUB 导出 | book-writer 独有 | 2.2 可选交付 | 不默认启用，缺依赖降级 Markdown |
| 工具选型 | awesome 列表 + fanqie 平台资料 | 1.3/1.4 立项路由 | 只作为资料，不进入正文流程 |

---

## 3. 冲突裁决摘要（完整版见 SKILL.md 第 0.2 节）

1. **代写边界**：Calliope 的"绝不代写"与主流程的 AI 撰写能力不可同时无条件成立。裁决：默认可代写；用户点名 Calliope 技能或说"只诊断"时进入 4.5 只读评审模式；用户再明确要求才落笔。
2. **工作区唯一性**：三套原生目录（`.novel/`、plotrail `canon/`、book-writer `book-memory-bank/`）并列会造成分裂。裁决：`.novel/` 为唯一默认真相源，2.1 给出固定映射。
3. **破折号**：本地严格全禁 vs 英文出版惯例/sepia 的保留边界。裁决：默认全禁；英文作品存在作者风格基线或用户明确指定时可覆盖；禁止连续堆叠；不宣称可绕过检测器。
4. **三项排比**：本地两项为限 vs sepia "3–5 手法"节制。裁决：两者不冲突，同时执行；后者约束全篇技法种类，前者约束同构句式。
5. **canon 变更**：plotrail 门控 vs book-writer 自动更新记忆库。裁决：冻结项必须批准；自动更新只覆盖非冻结事实与进度。
6. **诊断与修改**：sepia review 只诊断 vs 打磨型直接改。裁决：所有去 AI 味与风格化改写先出缺陷清单，再深层优先逐项修；小改动仍走 4.3 快车道。
7. **评分权重**：三张表（A/B/四维）保持固定权重，sepia rubric 与 Calliope 面板只作诊断/视角增强。

---

## 4. 部署结构与调用规则

```
novel-studio/
├── SKILL.md                       # 唯一入口，name: novel-studio
├── references/
│   ├── INTEGRATION.md             # 本文件
│   ├── sepia/                     # 三 pass、rubric、中文校准、voice/persona、persona 校验脚本
│   ├── wgw-novel-writing/         # 规划/认知/场景/对话/风格保真/生命周期 + 例子 + 文本检查脚本
│   ├── book-writer/               # 记忆库协议、18 篇方法论、模板与导出脚本
│   ├── calliope/                  # 13 个只读评审与训练技能
│   ├── plotrail/                  # canon/章节工作流/人改循环 + intake/ + 中文案例
│   ├── awesome-novel-writing/     # 工具索引与选型资料
│   └── [原有 10 个参考目录]
└── scripts/                       # 原有 Python/Node 工具
```

**调用入口**：用户通过 `@skill:novel-studio` 或自然语言触发（小说、写书、写章节、续写、改稿、去 AI 味、审稿、大纲等）。加载后只读 `SKILL.md`，按 1.2 判意图、按 1.4 取参考文件。

**中文/英文切换**：按 0.4 判定作品语言；英文作品的方法论主线改为 wgw + Calliope + sepia，仍执行十步流程与质量约束。

**一键定位**（维护用）：

```bash
SK="C:/Users/10842/.workbuddy/skills/novel-studio"
ls "$SK/references"                         # 确认六来源目录存在
python "$SK/scripts/generate_logic_matrix.py" --help
python "$SK/scripts/check_prose.py" --help
python "$SK/references/wgw-novel-writing/scripts/check_manuscript_text.py" --help
python "$SK/references/sepia/scripts/check_persona.py" --help
```

---

## 5. 已知边界

- Calliope 的 MCP 回写能力未接入；无连接器时 13 个技能仍完整可用（其设计原则第 8 条）。
- book-writer 的 Word/EPUB 导出依赖 Pandoc 与可选 linter；未安装时不得用模型重写正文冒充导出。
- sepia 的研究结论来自公开论文/预印本与编辑启发式；检测分数不是本 skill 的性能承诺。
- awesome 列表的项目排名是维护指标，引用项目需各自核对许可证与可用性。
- 所有来源技能文档保持原文（英文居多），统一口径以 `SKILL.md` 第 0 节为准；参考文档与统一规则冲突时，以统一规则为准。
