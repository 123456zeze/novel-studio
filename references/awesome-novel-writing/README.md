🌐 **English** · [简体中文](locales/zh/README.md) · [Español](locales/es/README.md) · [हिन्दी](locales/hi/README.md) · [Français](locales/fr/README.md)

# awesome_novel_writing

**A curated collection of AI novel-writing apps, long-form creation agents, writing skills, style-revision tools and screenplay-adaptation projects.**

Curated AI novel-writing apps, long-form fiction agents, writing skills, revision tools, and screenplay workflows — with evidence-linked descriptions and reproducible GitHub maintenance rankings.

Find tools by the actual creation workflow: from inspiration, settings and outlines to chapters, continuity checks, revision and adaptation. The focus is on projects whose implementation is inspectable on GitHub, while unverified licenses and additional license terms are labeled explicitly.

[Category index](#category-index) · [Project details](docs/projects.md) · [Ranking views](docs/rankings.md) · [Method](docs/methodology.md) · [Research log](docs/research.md) · [Contributing](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[Inspiration / worldbuilding / characters] --> B[Outline / chapter plan]
    B --> C[Chapter writing]
    C --> D[Facts / foreshadowing / continuity check]
    D --> E[Style revision / human review]
    E --> C
    E --> F[Screenplay adaptation / film narration]
```

The diagram is a selection path; individual projects cover different scopes. The first release is a curated starting point and does not claim to list every project; stars and development activity do not equal the quality of finished fiction.

## Jump to a category

[Novel-writing software and workbenches](#novel-writing-software-and-workbenches) · [Automated writing agents and creation engines](#automated-writing-agents-and-creation-engines) · [Long-form creation skills and method frameworks](#long-form-creation-skills-and-method-frameworks) · [Style extraction and voice modeling](#style-extraction-and-voice-modeling) · [Style revision, de-templating and quality checks](#style-revision-de-templating-and-quality-checks) · [Screenplays, short-drama adaptation and film narration](#screenplays-short-drama-adaptation-and-film-narration) · [Creative writing evaluation tools](#creative-writing-evaluation-tools)

## Current coverage

**59 projects, covering all 14 deduplicated reference projects.** Feature review: 2026-12-02; metrics snapshot: `2026-12-04T02:28:49+00:00` (UTC).

Within each category, projects are grouped by maintenance tier first, then ranked by a blend of stars (40%), 90-day commit activity (35%) and the most recent default-branch commit (25%); archived projects come last. **The maintenance score does not measure novel quality, literary level, or one-click book-completion success.**

## Category index

`★` marks a user-provided reference project. Each entry has exactly one primary category; software, Skills, method frameworks and evaluation tools are compared separately. Feature descriptions come from public documentation; no third-party project was installed or executed.

| Category | Count | Top-ranked projects |
| --- | --- | --- |
| Novel-writing software and workbenches | 18 | Biz Novel Studio, Pagekin, novelWriter |
| Automated writing agents and creation engines | 7 | InkOS, Openwrite, Fibb |
| Long-form creation skills and method frameworks | 10 | Oh Story, chinese-novelist, webnovel-writer-opencode |
| Style extraction and voice modeling | 6 | xin-skills Novel Style Lock, Writing Voice Skill, WriterDNA |
| Style revision, de-templating and quality checks | 10 | avoid-ai-writing, Humanizer, Sepia |
| Screenplays, short-drama adaptation and film narration | 7 | drama-skills, Story Architect (starc), shuohao-skills |
| Creative writing evaluation tools | 1 | Longform Writing Bench |

### Novel-writing software and workbenches

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Biz Novel Studio](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant) ★ · License caution | Organizes whole-novel production around worldbuilding, characters, chapter-by-chapter writing and checks. | Desktop / self-hosted workbench | 3,611 | 918 | 2026-12-03 | 88.3 | AGPL-3.0 + commercial addendum |
| [Pagekin](https://github.com/EthanYoQ/Pagekin) ★ | Long-form writing workbench covering settings, chapter blueprints, drafting, review and revision. | Desktop app | 3,050 | 6,055 | 2026-12-04 | 87.9 | GPL-3.0 |
| [novelWriter](https://github.com/saga-soft/novelWriter) | Plain-text novel editor using Markdown-like formatting and lightweight metadata tags for assembling multi-document long fiction and cross-references. | Desktop app (plain-text Markdown-style) | 3,268 | 546 | 2026-12-01 | 87.5 | GPL-3.0 |
| [StoryForge](https://github.com/yuanbw2025/storyforge) | Local-first storytelling tool covering novel creation, story adaptation and interactive experiences. | Creation workbench | 1,067 | 3,836 | 2026-12-03 | 84.1 | MIT |
| [NeuroBook](https://github.com/notnotype/neuro-book) | Organizes long-form writing with an editor, project files and extensible tools. | Creation IDE / preview | 820 | 10,410 | 2026-12-03 | 83.2 | AGPL-3.0 |
| [Denova](https://github.com/alfredxw/denova) ★ | Puts novels, interactive stories, a lore library and agent tools in one workspace. | Creation platform | 1,077 | 324 | 2026-12-04 | 81.8 | Apache-2.0 |
| [Reveric](https://github.com/looplj/reveric) ★ · License caution | Desktop creation workbench that connects long-form novels, screenplay adaptation, storyboarding, a 3D director's desk and editing through agents. | Local-first desktop creation workbench | 1,126 | 283 | 2026-12-01 | 80.5 | AGPL-3.0 + Section 7 attribution |
| [Goink](https://github.com/sigpanic/goink) | Writing system combining agent writing decisions, structured memory and post-writing state checks. | Desktop app | 561 | 405 | 2026-11-19 | 77.1 | AGPL-3.0 |
| [OpenFic](https://github.com/syrizelink/OpenFic) | Supports long-form co-creation with settings, characters and customizable Prompt/Agent workflows. | Cross-platform app | 1,323 | 105 | 2026-12-03 | 76.0 | Apache-2.0 |
| [Novel Studio](https://github.com/bbaz123/novel-studio) | Editor combined with story settings, character state, foreshadowing management and continuity checks. | Local web workbench | 9 | 180 | 2026-11-23 | 59.4 | MIT |
| [AI Novel Generator](https://github.com/YILING0013/AI_NovelGenerator) | Keeps characters, relationships, story plans and manuscripts in a project; candidate text is generated, then reviewed and saved by the author. | Local workbench | 6,588 | 5 | 2026-11-05 | 58.8 | AGPL-3.0 |
| [Easy Writing](https://github.com/yilujian/easy-writing) ★ | Local chapter editing, word-count statistics, AI-assisted creation and work management. | Desktop app | 1,012 | 16 | 2026-11-03 | 57.8 | AGPL-3.0 |
| [Vela](https://github.com/heider-x/vela) | Combines outlining, drafting, rewriting and review with a local RAG library. | Desktop IDE | 594 | 19 | 2026-10-19 | 54.1 | GPL-3.0 |
| [NovelClaw](https://github.com/iLearn-Lab/NovelClaw) | Organizes long-running creation with chapter drafts, inspectable runs, review and editable memory. | Self-hosted workbench | 376 | 3 | 2026-10-12 | 42.3 | MIT |
| [51mazi](https://github.com/xiaoshengxianjun/51mazi) | Novel editor and creation-assistance tool with AI writing and writing-material features. | Desktop app | 515 | 0 | 2026-08-31 | 30.4 | MIT |
| [QingZhu](https://github.com/FlickeringLamp/ai-novelist) | Explores AI text co-creation through tool calling and human-in-the-loop review. | Desktop creation tool | 228 | 0 | 2026-07-25 | 24.7 | MIT |
| [xnovelist](https://github.com/giapnguyen74/xnovelist) | Organizes manuscripts locally in the browser while you supply models for AI writing assistance. | Browser-local app | 13 | 0 | 2026-06-08 | 12.6 | MIT |
| [Agnes Creative OS](https://github.com/MXD706/agnes) · License caution | Novel workbench spanning worldbuilding, characters, plot, chapters, review and long-term memory. | Local workbench | 3 | 0 | 2026-05-27 | 7.8 | Unverified |

### Automated writing agents and creation engines

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [InkOS](https://github.com/Narcooo/inkos) ★ | Creation-agent system supporting story planning, writing, review and revision. | Creation agent / workbench | 11,580 | 102 | 2026-11-30 | 82.5 | AGPL-3.0 |
| [Openwrite](https://github.com/LiPu-jpg/Openwrite) | Organizes novel creation, style processing and content review through AI workflows. | Creation engine | 1,056 | 217 | 2026-11-27 | 77.7 | Apache-2.0 |
| [Fibb](https://github.com/Ckokoski/Fibb) | Local-first autonomous AI writing agent for fiction and nonfiction authors, orchestrating research, outlining, drafting, revision, formatting, and launch prep with user keys. | Local-first autonomous writing Agent | 139 | 73 | 2026-11-02 | 59.0 | MIT |
| [novel-harness / Storyteller](https://github.com/Dankular/Storyteller) · License caution | Supports chaptered long-form writing with story settings, plot points, a foreshadowing ledger and continuity records. | Writing harness | 0 | 7 | 2026-09-12 | 21.7 | Unverified |
| [Novelist Agent](https://github.com/AxolDad/novelist) · License caution | Maintains characters, plot and voice across a long novel using database memory and multi-reviewer mechanisms. | Agent system / alpha | 2 | 0 | 2026-01-06 | 4.5 | Unverified |
| [Long-Novel-GPT](https://github.com/MaoXiaoYuZ/Long-Novel-GPT) · License caution | Organizes long-novel generation through layered expansion of outlines, chapters and text. | Long-form generator / agent | 1,263 | 0 | 2025-11-05 | 25.1 | Unverified |
| [Kimi Writing Agent](https://github.com/Doriandarko/kimi-writer) · License caution | Uses a model to plan, write, manage files and recover long-form work from context summaries. | CLI / agent | 596 | 0 | 2025-11-08 | 22.5 | MIT + commercial attribution clause |

### Long-form creation skills and method frameworks

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Oh Story](https://github.com/zenstory-ai/oh-story-claudecode) | Skill workflows covering web-novel research, teardown, long- and short-form writing and revision. | Agent skill pack | 9,127 | 157 | 2026-11-29 | 83.8 | MIT |
| [chinese-novelist](https://github.com/PenglongHuang/chinese-novelist-skill) ★ | Assists Chinese-language novel creation through Q&A, creation memory and chapter constraints. | Agent Skill | 5,994 | 57 | 2026-11-25 | 75.8 | MIT |
| [webnovel-writer-opencode](https://github.com/lujih/webnovel-writer-opencode) | Adapts the long-form web-novel workflow to OpenCode and adds writing-management features. | OpenCode port / extension | 229 | 217 | 2026-12-03 | 74.1 | GPL-3.0 |
| [QianBi-Novel](https://github.com/GLFzr/QianBi-Novel) | BYOK local web-fiction co-writing workbench combining structured worldbooks, deterministic regex gate checks, and three-layer review to guard long-form continuity. | Gated co-writing workbench (Desktop) | 52 | 446 | 2026-11-23 | 70.4 | MIT |
| [Oh Story DSH](https://github.com/zenstory-ai/oh-story-dsh) | Story creation plugin for DeepSeek Harness integrating four visual workbenches for web fiction, short dramas, interactive story games, and video recaps. | Visual creation plugin (DeepSeek Harness) | 870 | 56 | 2026-11-28 | 69.8 | MIT |
| [webnovel-writer](https://github.com/lingfengQAQ/webnovel-writer) | Supports long serialized web-novel writing with layered planning, story state and retrieval. | Agent plugin / skill | 8,132 | 17 | 2026-11-19 | 68.8 | GPL-3.0 |
| [FuFu](https://github.com/usagifufu/FuFu-Novel-Writing) · License caution | Long-form writing flow organizing research, worldbuilding, outlines, foreshadowing, chapters and review. | WorkBuddy skill pack | 5 | 12 | 2026-10-19 | 35.7 | Unverified |
| [Novel Writer Skill](https://github.com/xin-yi33/-novel-writer-skill) | Web-novel creation Skill spanning outlines, long-form memory, writer's-block helper and publishing flows, featuring an 8-dimension Chinese fiction craft and quality guide. | Skill pack | 3 | 1 | 2026-09-18 | 19.4 | MIT |
| [novel-writing-framework](https://github.com/LAY-lgtm/novel-writing-framework) ★ | Turns outlining, chapter-by-chapter writing, self-checks and platform adaptation into an engineered writing method. | Methodology / agent skill | 284 | 0 | 2026-05-31 | 22.8 | MIT |
| [long-novel-writer](https://github.com/jiaw-Zh/long-novel-writer) · License caution | Organizes long serialization around layered summaries and story-fact management. | Long-form writing Skill | 96 | 0 | 2026-05-15 | 18.5 | Unverified |

### Style extraction and voice modeling

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [xin-skills Novel Style Lock](https://github.com/oscar-wang-xin/xin-skills) | Extracts ten-dimensional style specifications and statistical prose baselines into runnable Agent Skills, bundling 139 style packs across Chinese web fiction and wuxia authors. | Skill pack | 47 | 34 | 2026-11-27 | 56.7 | MIT |
| [Writing Voice Skill](https://github.com/shannhk/writing-voice-skill) · License caution | Extracts writing-voice DNA via a 6-layer cognitive archaeology framework (surface patterns, psychological architecture, rhythms, syntax) into JSON profiles and markdown reports. | Skill | 28 | 1 | 2026-11-20 | 37.1 | Unverified |
| [WriterDNA](https://github.com/liangjfblue/writer-dna) · License caution | Dual-track style distiller (persona track and craft track) that builds a traceable style wiki from samples and compiles a personal writing Skill with runtime feedback overrides. | Skill distiller | 119 | 0 | 2026-04-13 | 18.5 | Unverified |
| [Style Alchemy](https://github.com/snowmays/style-alchemy) | Normalizes writing samples and distills five universal dimensions plus channel increments into a readable report, machine-readable style_profile.yaml, and a generated write-as Skill. | Skill package | 50 | 0 | 2026-05-15 | 16.3 | MIT |
| [ai-novel-workspace](https://github.com/cminn10/ai-novel-workspace) | Platform-agnostic AI novel workspace that extracts style guides across 9 general and 7 Chinese-specific dimensions, pairing a 4-tier rule hierarchy with consistency verification. | Workspace and Skill | 12 | 0 | 2026-02-25 | 10.0 | MIT |
| [style-extract-skill](https://github.com/atifmanzoorali/style-extract-skill) · License caution | Sample-free writing-voice extractor using a 15-question, 5-block editorial interview to output behavioral tone rules, a writer portrait, and an explicit Never Do This ban list. | Skill | 0 | 0 | 2026-05-13 | 2.6 | Unverified |

### Style revision, de-templating and quality checks

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) ★ | Diagnoses and rewrites templated AI style, with detect-only and in-place edit modes. | Agent Skill / checker | 6,518 | 580 | 2026-12-04 | 90.5 | MIT |
| [Humanizer](https://github.com/blader/humanizer) | Checks and rewrites text against common AI writing features. | English polishing Skill | 76,747 | 69 | 2026-11-19 | 84.3 | MIT |
| [Sepia](https://github.com/Nanako0129/sepia) ★ | Repairs novel narrative structure before touching wording; rules for other genres apply by occasion. | Agent Skill | 4,020 | 272 | 2026-11-29 | 84.2 | MIT |
| [Humanize KR (im-not-ai)](https://github.com/epoko77-ai/im-not-ai) | Korean CLI skill that detects and rewrites translationese and mechanical parallelism across 10 categories and 85 sub-patterns without altering facts or numbers. | Korean humanizer CLI Skill | 6,912 | 108 | 2026-11-23 | 79.4 | MIT |
| [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) | An agent skill that makes LLMs write docs and replies in ASD-STE100 controlled English: short sentences, active voice, one meaning per word, plain by default and strict on request. | Controlled-English writing Skill | 4,779 | 13 | 2026-11-10 | 63.6 | MIT |
| [qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | Simplified Chinese humanizer skill that restructures phrasing to remove mechanical formulas and translationese while keeping facts, tone, and author voice intact. | Simplified-Chinese rewrite Skill | 817 | 14 | 2026-11-30 | 62.5 | MIT |
| [STE80 Humanizer](https://github.com/Dodaios/ste80-humanizer) | Two-pass rewrite: first strip the 26 AI tells from Wikipedia's Signs of AI writing list, then rebuild the sentences toward ASD-STE100 controlled English. | English rewrite Skill | 1,223 | 14 | 2026-11-24 | 62.5 | MIT |
| [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | Identifies and revises mechanical, vague AI expression patterns using Chinese-language rules. | Chinese polishing Skill | 24,320 | 1 | 2026-09-23 | 50.2 | MIT |
| [qifeng-writing](https://github.com/Yuriloll/qifeng-writing) ★ | Diagnoses factual, structural, narrative and language issues in Chinese posts and articles. | Chinese-writing Skill | 40 | 0 | 2026-08-31 | 21.6 | MIT |
| [llmlint](https://github.com/notnotype/llmlint) | Scans writing traces with rules, providing locatable issues for revision. | Text rule linter | 13 | 0 | 2026-08-15 | 16.5 | AGPL-3.0 |

### Screenplays, short-drama adaptation and film narration

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | Organizes creation around short-drama story development, scripts, assets and storyboards. | Short-drama skill pack | 5,365 | 185 | 2026-12-01 | 83.5 | MIT |
| [Story Architect (starc)](https://github.com/story-apps/starc) | Cross-platform C++/Qt screenwriting and story environment by the KIT Scenarist team, supporting scripts, novels, corkboard planning, Fountain, and Final Draft interchange. | Cross-platform screenwriting & story desktop app | 439 | 129 | 2026-12-02 | 73.1 | GPL-3.0 |
| [shuohao-skills](https://github.com/eternityspring/shuohao-skills) ★ | Seven short-drama production skills: novel-outline adaptation plans, novel-characters bibles, novel-art scene and prop bibles, novel-script screenplays, novel-staging opening blocking and novel-storyboard shot lists, plus standalone character-refs, which actually generates character reference images. | Short-drama production skill pack | 7,466 | 54 | 2026-11-09 | 72.6 | Apache-2.0 |
| [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | Collection of 27 agentskills.io-compatible skills for screenwriting, television writing, and dramaturgy usable from Claude Code and OpenAI Codex. | Screenwriting & dramaturgy Agent Skills | 2,255 | 31 | 2026-11-24 | 68.8 | MIT |
| [juben / ai-juben](https://github.com/VanGong1999/juben) ★ | Assists film planning, screenplay creation and evaluation through professional agent workflows. | Screenplay agent platform | 195 | 7 | 2026-11-22 | 52.0 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) ★ | Guides an agent to drive a CLI for film-narration production. | Companion CLI Skill | 3,383 | 0 | 2026-07-05 | 32.9 | MIT |
| [ai-short-drama](https://github.com/Hao0321/ai-short-drama) | Plot design and screenplay creation skills for AI short dramas. | Screenwriting Skill | 86 | 0 | 2026-08-13 | 22.7 | MIT |

### Creative writing evaluation tools

| Project | Purpose | Form | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Longform Writing Bench](https://github.com/EQ-bench/longform-writing-bench) · License caution | Evaluates model creative planning, revision and short-to-medium story generation. | Research / evaluation tool | 50 | 0 | 2025-10-26 | 13.9 | Unverified |

## How to choose

- Want to open a tool and start writing: look at the novel workbenches; compare editing and review experience, model configuration and backup options.
- Want chapter-by-chapter writing as a repeatable pipeline: look at the creation agents and long-form skills; check state, foreshadowing and revision mechanisms first.
- Already have a manuscript and need revision: look at revision tools such as Sepia and avoid-ai-writing; general article rules do not always fit fiction.
- Want to turn a novel into a short drama: look at the screenplay and adaptation category; film narration is not an original screenplay.

More specific boundaries and sources are in [project details](docs/projects.md); creation stages and categorization are in [scope and taxonomy](docs/taxonomy.md).

## Rankings, data and maintenance

- [Balanced / stars / activity / recent-commit rankings](docs/rankings.md)
- [Ranking formula and limitations](docs/methodology.md)
- [Search process, project renames and seed mapping](docs/research.md)
- [Projects JSON](data/projects.json) · [Metrics JSON](data/metrics.json) · [Rankings CSV](data/rankings.csv)
- [Contributing guide](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py   # requires gh login or GH_TOKEN
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

GitHub Actions refreshes the metrics and rankings of included repositories daily. New projects, categories, feature and license judgments are updated only after manual review. When API queries come back incomplete, the previous full snapshot is kept.

## Licenses and acknowledgements

Original curation and scripts in this catalogue use the [MIT](LICENSE) license; linked projects follow their own licenses. Public source code, open-source claims in READMEs and GitHub-detected licenses must be read together with each project's additional terms. Unverified licenses are never defaulted to MIT.

The ranking and update implementation follows [awesome_bot](https://github.com/ZanePoe/awesome_bot). Discovery leads referenced [Awesome Novel Tools](https://github.com/yutingzhao1991/awesome-novel-tools) and [Awesome Novel Skills](https://github.com/UnderleveledBuilder/awesome-novel-skills); final descriptions were verified against the original repositories.

[Change records](record/) keep the original text as written at verification time (Chinese), so the source and wording of every judgment stay auditable.
