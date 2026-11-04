<div align="center">

<img src="docs/assets/banner.svg" alt="Grimoire banner" width="100%">

# Grimoire · 魔典

**一份文档解析一次，产出两件器物：类型化阅读笔记，以及该来源的技能包。**

Markdown 优先 · book/paper/document 混合分类 · 共享分段器 · 单一 agent 合同 · 技能仅候选态。

**简体中文** · [**English**](README.md)

<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3DA639?style=flat-square" alt="License: MIT"></a>
<a href="scripts/grimoire.sh"><img src="https://img.shields.io/badge/bash-3.2%2B-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white" alt="Bash 3.2+"></a>
<a href="https://mineru.net"><img src="https://img.shields.io/badge/parser-MinerU-2563EB?style=flat-square" alt="MinerU parser"></a>
<a href="https://obsidian.md"><img src="https://img.shields.io/badge/vault-Obsidian-7C3AED?style=flat-square" alt="Obsidian vault"></a>
<a href="tests/run.sh"><img src="https://img.shields.io/badge/tests-offline-0EA5E9?style=flat-square" alt="Offline test suite"></a>
<a href="scripts/lib/agent-targets.sh"><img src="https://img.shields.io/badge/agent_targets-9-8B5CF6?style=flat-square" alt="9 agent targets"></a>

</div>

> [!NOTE]
> **当前状态。** `grimoire.sh` 是主入口：用 MinerU 解析一份来源，判定它是 `book` / `paper` /
> `document`，再搭出一个同时容纳阅读笔记与技能包的 workspace。`forge.sh` 负责输入路由；
> `skill-install.sh` 与 `skill-manage.sh` 构成可选的跨 agent 层。`.github/` 只有 issue 与 PR
> 模板，没有 CI workflow，测试套件在本地运行。

## ✨ 特性

- **一次解析，两件产物。** 单个 `grimoires/<slug>/` workspace 同时存放类型化阅读笔记与该来源的
  技能包，两半由同一个 `scripts/lib/segment.sh` 切分。
- **管线不调用 LLM。** 所有管线 shell 脚本都是确定性的文本处理器；`GRIMOIRE.md.json` 记录
  `llm_invoked: false`。
- **脚本不写 vault。** 笔记脚手架只生成给 agent 用；最终笔记由 agent 在质量自检通过后写入，
  workspace 与 notes 的 manifest 记录 `writes_into_vault: false`。
- **技能只处于候选态。** 段级草稿留在 `chapter-skills/*/skills/`；安装必须显式执行
  `grimoire.sh --install` 或 `scripts/skill-install.sh`，并写入 manifest 的 `red_line_note`。
- **混合类型分类器。** `scripts/lib/reading-types.sh` 按标题、Markdown 结构与页数打分，归入
  `book`、`paper`、`document`；置信度低时生成 `AI_CLASSIFY.md`。
- **两段式合同。** `--only both` 时 `GRIMOIRE_TASK.md` 先写笔记，再从笔记里挖技能（重复学习）；
  `--only skills` 则直接从解析出的源文挖掘。
- **Markdown 优先续跑。** `--from-markdown` 与 `--from-text` 跳过 MinerU，已解析的 Markdown、
  字幕稿和 stdin 走同一条管线，不重新上传。
- **一条命令路由。** `scripts/forge.sh` 识别本地 PDF/DOC/PPT/图片、Markdown、文本、arXiv、
  YouTube/Vimeo 与 Bilibili 链接，自动选择取文本路径。
- **可续跑的 B站批量。** `kedou-bili-manifest.sh` 抓取空间视频清单，`kedou-bili-batch.sh` 依据
  `progress.jsonl` 续跑，配额停止记为 `quota_limited`。
- **跨 agent 管理。** 九个 agent 目标（`claude`、`codex`、`trae`、`hub`、`opencode`、`copilot`、
  `qwen`、`deepseek`、`stepfun`）按包处理，遇到差异先备份而不是覆盖。

## 🧠 架构

```mermaid
flowchart LR
    subgraph sources["来源"]
        S1["PDF / DOC / PPT / 图片"]
        S2["已有 Markdown"]
        S3["原始文本 / 字幕"]
        S4["视频链接"]
    end

    subgraph acquire["取文本 · 确定性，不调 LLM"]
        F["forge.sh 路由"]
        P["mineru-parse.sh / pdf2md"]
        V["yt-dlp / Kedou（OpenCLI）"]
    end

    subgraph core["grimoire.sh · 一次解析，一个 workspace"]
        G["grimoire.sh"]
        SEG["lib/segment.sh"]
        N["reading-notes-pack.sh"]
        K["source-skill-pack.sh"]
        T["GRIMOIRE_TASK.md"]
    end

    AG["Agent 执行合同"]
    VAULT[("Obsidian vault")]
    CAND[("候选技能包")]

    S1 --> F
    S2 --> F
    S3 --> F
    S4 --> F
    F -->|"文档"| P
    F -->|"视频"| V
    F -->|"Markdown / 文本"| G
    P --> G
    V --> G
    G --> SEG
    SEG --> N
    SEG --> K
    N --> T
    K --> T
    T --> AG
    AG -->|"质量自检通过后写入"| VAULT
    AG -->|"保持候选态"| CAND
```

实现按职责拆分：[`scripts/`](scripts) 是入口与打包器，[`scripts/lib/`](scripts/lib) 是共享 bash
库（分类器、分段器、来源类型、agent 拓扑、进度日志），[`skills/`](skills) 是取文本与管理技能，
[`templates/`](templates) 是笔记模板。完整管线、选项表与 workspace 布局见
[`docs/reference.md`](docs/reference.md)。

详细文档（docs/*）当前以英文为主。

## 🚀 快速开始

**要求：** `bash` 3.2+、`jq`、`awk`/`find`。云端解析需要 `~/.config/mineru/token` 里的 MinerU
token；`pdf2md`（本地 MinerU）、`yt-dlp` + `ffmpeg`、`opencli` 按输入类型可选。

```sh
# 作为 Claude Code skill 安装（目录名：grimoire）
git clone https://github.com/LeoLin990405/grimoire-skill.git ~/.claude/skills/grimoire

# MinerU 云端 token（https://mineru.net/apiManage/token）
mkdir -p ~/.config/mineru
printf '%s\n' 'YOUR_MINERU_TOKEN' > ~/.config/mineru/token
chmod 600 ~/.config/mineru/token
```

token 在 [mineru.net/apiManage/token](https://mineru.net/apiManage/token) 创建。

解析本地文档并搭出两件产物：

```sh
~/.claude/skills/grimoire/scripts/grimoire.sh ~/books/deep-work.pdf \
  --title "Deep Work" \
  --type auto \
  --only both \
  --cloud-ok
```

已经有 `pdf2md` 或 `mineru-local` 产出的 Markdown？从它续跑，不会重新上传：

```sh
~/.claude/skills/grimoire/scripts/grimoire.sh \
  --from-markdown ~/mineru-extracted/deep-work \
  --title "Deep Work" \
  --only both
```

然后把生成的合同交给 agent：

```sh
cat ./grimoires/deep-work/GRIMOIRE_TASK.md
```

Agent 先执行阶段 1（写类型化笔记、通过质量自检、落进 vault），再执行阶段 2（回读这些笔记，
挖出候选技能）。技能始终是候选态，需人工审阅并晋升到 `skills/skills/`。

> [!TIP]
> 先用 `scripts/forge.sh <input> --dry-run` 查看识别出的路由与将要执行的命令，再真正运行。
> `skill-install.sh --list` 与 `--dry-run` 不会向任何 agent 目录写入内容。

## 🗂️ 内置来源技能

[`skills/`](skills) 自带四个取文本技能，外加 `grimoire-manage` 配套技能：

| 技能 | 作用 | 如何喂给 Grimoire |
|---|---|---|
| [`skills/mineru-local`](skills/mineru-local/SKILL.md) | PDF/DOC/PPT/图片 → Markdown，走本地 MinerU 服务，可回落云端 | Markdown → `--from-markdown` |
| [`skills/mineru`](skills/mineru/SKILL.md) | 旧版 MinerU 云端 API helper 与参考（异步任务、ZIP 结果、示例）；保留以跟进上游更新 | Markdown → `--from-markdown` |
| [`skills/kedou-media-workflow`](skills/kedou-media-workflow/SKILL.md) | Kedou 网页流程：授权内容的视频、字幕与文本提取，含 [B站字幕→笔记 recipe](skills/kedou-media-workflow/references/bilibili-subtitle-to-note.md) | 字幕文本 → `--from-text` |
| [`skills/youtube-clipper`](skills/youtube-clipper/SKILL.md) | YouTube 下载、字幕、语义分章、双语字幕工具 | 字幕文本 → `--from-text` |

- `mineru-local` 已做脱敏：本地地址从 `MINERU_LOCAL_URL` 读取（默认
  `http://127.0.0.1:8010`），不再硬编码主机。
- `youtube-clipper` 只提交 `.env.example`；`.gitignore` 会挡住 `skills/` 下的 `.env`、token、
  cookie 与 profile 目录。
- `skills/grimoire-manage` 是可选安装/管理层的配套技能，不属于取文本技能。

## 🧩 阅读类型与笔记规程

`scripts/lib/reading-types.sh` 从不调用 LLM，始终返回一个最佳判断和置信度区间。

| 类型 | 触发信号 | 笔记规程 | Vault 目录 |
|---|---|---|---|
| `book` | 反复出现的 `第N章` / `Chapter N` 标题、目录、ISBN、较长页数 | 逐章完整笔记，最后做全书综合 | `Books/` |
| `paper` | abstract、DOI/arXiv、references、related work、会场标识 | 结构化精读与逐节摘录；整篇阅读，不分段 | `Papers/` |
| `document` | API 参考、安装/配置/troubleshooting、报告、spec、slides，或无书/论文信号的短文档 | 内容自适应结构化要点；手册→步骤与参数 | `Documents/` |

- **high** — 得分 ≥ 5 且领先 ≥ 3；按该类型继续。
- **medium** — 得分 ≥ 3 且领先 ≥ 2；按该类型继续。
- **low** — 额外生成 `notes/AI_CLASSIFY.md`；agent 在 Step 0 确认或推翻类型后再阅读。
  传 `--type book|paper|document` 可完全跳过分类。

笔记模板在 [`templates/reading-notes/`](templates/reading-notes)。分类规则与 vault 落地流程见
[`docs/reference.md`](docs/reference.md#reading-types-and-confidence) 与
[`docs/reading-notes-workflow.md`](docs/reading-notes-workflow.md)。

## 🤖 跨 agent 安装与管理

安装是可选项，且按包处理。`skill-install.sh` 先列出 agent 清单，由 agent 询问用户要配置哪些，
再在 manifest 的 `red_line_note` 记录这次边界跨越。agent 自有的非共享技能永远不会被枚举、
移动或删除。

| Agent id | 技能目录 | 机制 |
|---|---|---|
| `claude` | `~/.claude/skills` | copy（规范库） |
| `codex` | `~/.codex/skills` | symlink 到规范库 |
| `trae` | `~/.trae/builtin/trae/default/skills` | copy（应用托管） |
| `hub` | `~/.agents/skills` | copy（共享 hub） |
| `opencode` | `~/.config/opencode/skills` | symlink 到 hub |
| `copilot` | `~/.copilot/skills` | symlink 到 hub |
| `qwen` | `~/.qwen/skills` | symlink 到 hub |
| `deepseek` | `~/.deepseek/skills` | copy（应用托管） |
| `stepfun` | `~/.stepfun/skills` | copy（应用托管） |

```sh
# 审阅产出的技能包，预览后再安装到选定 agent
scripts/skill-install.sh --pack ./grimoires/deep-work --list
scripts/skill-install.sh --pack ./grimoires/deep-work --agents claude,codex --dry-run

# 事后管理
scripts/skill-manage.sh status --name <skill>
scripts/skill-manage.sh sync --pack ./grimoires/deep-work
scripts/skill-manage.sh uninstall --name <skill> --agents all
scripts/skill-manage.sh lint --pack ./grimoires/deep-work
```

`skill-manage.sh` 还提供 `scan`（本机清单）、`doctor`（宿主依赖）、`list`（各 agent 计数）、
`gate`（预检段落，绝不碰 `settings.json`）与 `lint`（库健康与晋升门）。拓扑定义在
[`scripts/lib/agent-targets.sh`](scripts/lib/agent-targets.sh)，配套技能见
[`skills/grimoire-manage/SKILL.md`](skills/grimoire-manage/SKILL.md)。

> [!WARNING]
> 本地文件会被上传到 MinerU 云端 API。没有 `--cloud-ok`，`grimoire.sh` 会拒绝本地文件。处理
> 私密或受版权保护的文档时，把 `GRIMOIRE_PARSER` 指向本地解析器（例如 `mineru-local`），让
> 文件留在本机。生成的 workspace 不得包含 token、auth header 或远程结果 URL。

## 📁 仓库结构

| 路径 | 内容 |
|---|---|
| `scripts/` | 入口与打包器：`forge.sh`、`grimoire.sh`、`reading-notes-pack.sh`、`source-skill-pack.sh`、`mineru-parse.sh`、`kedou-bili-*.sh`、`skill-install.sh`、`skill-manage.sh` |
| `scripts/lib/` | 共享 bash 库：通用工具、阅读类型分类器、来源类型分类器、分段器、agent 拓扑、B站进度助手，以及内置的 `skill_lint.py` |
| `skills/` | 四个取文本技能与 `grimoire-manage` 配套技能 |
| `templates/` | `reading-notes/{book,paper,document}-notes.md`、`subtitle-note-template.md` 与 Vivo 模板 |
| `docs/` | 阅读笔记流程、Vivo 流程、技能管理器参考，以及 CLI/workspace 参考 |
| `examples/` | 旗舰 `grimoire.sh`、仅笔记、仅技能、原始解析示例 |
| `tests/` | 离线测试套件（`run.sh`） |
| `SKILL.md` | Claude Code 元数据、触发词，以及底层 MinerU API 参考 |
| `CHANGELOG.md`、`CONTRIBUTING.md`、`LICENSE` | 变更历史、贡献指南、MIT 文本 |

## 🛠️ 开发

```sh
make test        # tests/run.sh —— 离线：无 token、无网络、不碰真实 vault
./tests/run.sh -v   # 逐条断言输出
make syntax      # 对 scripts/ 下所有脚本执行 bash -n
shellcheck scripts/grimoire.sh
```

`tests/run.sh` 覆盖分类器三类、vault slug 解耦、`skill_substrate` 的 source/notes 两种模式、
`--only both|notes|skills` 的两段式合同、错误路径、`forge.sh` 路由、Bilibili dry-run、
agent 安装/管理与每个脚本的 `bash -n`。在 macOS + bash 3.2 + jq 环境下实测
**161 条断言通过、0 条失败**。仓库没有 CI workflow，这套离线套件就是测试证据，提 PR 前请先运行。

## 🧭 范围与限制

项目只负责搭 workspace 和合同：它不替你阅读原文，不评判笔记质量，默认也不安装技能。已知边界：

- **云端上传。** 云端解析会把文档发到 mineru.net。直接运行 `grimoire.sh` 时，本地文件必须带
  `--cloud-ok`，脚本不会对内容做脱敏。
- **云端配额。** [`SKILL.md`](SKILL.md) 记录单文件 200 MB、单文件 600 页、每账号每天 2,000
  优先页、单次批量 200 文件、token 有效期 90 天。但
  [`skills/mineru-local/SKILL.md`](skills/mineru-local/SKILL.md) 给自己的通道写的是 200 页上限；
  两份表并不一致，请以 mineru.net 当前说明为准。
- **模型退役。** MinerU 云端已于 2026-04 下线 `model_version: hybrid`，请求返回
  `-10002 "version field invalid"`；脚本默认使用 `vlm`。
- **笔记需要 agent。** vault 写入与质量自检都是 agent 的工作；没有 agent 时流程停在脚手架。
- **B站依赖。** Kedou 字幕路径需要 `opencli`，缺失时回落到 `yt-dlp`。批量运行遇到配额响应会
  停止，并可从 `progress.jsonl` 续跑。
- **弃用封装。** `book-skill-pack.sh`、`mineru-book-to-skill.sh`、`vivo-agent-workspace.sh` 会
  打印 `[deprecated]` 后转发；请改用 `source-skill-pack.sh`、`mineru-source-to-skill.sh`、
  `vivo-workspace.sh`。

## 🤝 参与贡献

欢迎 Issue 与 PR，见 [`CONTRIBUTING.md`](CONTRIBUTING.md) 与 [`.github/`](.github) 模板。

1. 运行 `make test` 与 `make syntax`；行为变化请在 `tests/run.sh` 里补用例。
2. 守住红线：脚本不调用 LLM，也不写 vault。
3. 在 [`CHANGELOG.md`](CHANGELOG.md) 记录变更。
4. 不要提交 token、`.env`、cookie、私有端点或 vault 内容。

如果 Grimoire 帮你省了一次解析，欢迎点个 ⭐。

## 📄 许可证与署名

Grimoire 使用 [MIT License](LICENSE)，Copyright (c) 2026 LeoLin990405。

内置技能各自保留许可证文件：[`skills/mineru/LICENSE`](skills/mineru/LICENSE) 与
[`skills/youtube-clipper/LICENSE`](skills/youtube-clipper/LICENSE) 均为 MIT，其中 YouTube
Clipper 的版权归 op7418。`skills/mineru/` 作为上游 MinerU helper 保留，供 `mineru-parse.sh`
使用。仓库没有 `NOTICE` 文件。MinerU（[mineru.net](https://mineru.net)）与 Obsidian
（[obsidian.md](https://obsidian.md)）是外部服务，不随仓库分发。

## ⭐ Star 历史

<div align="center">

<a href="https://star-history.com/#LeoLin990405/grimoire-skill&Date">
  <img src="https://api.star-history.com/svg?repos=LeoLin990405/grimoire-skill&type=Date" alt="Star history" width="640">
</a>

</div>
