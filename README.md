<div align="center">

<img src="docs/assets/banner.svg" alt="Grimoire banner" width="100%">

# Grimoire · 魔典

**One parse of a document produces two artifacts: typed reading notes and a per-source skill pack.**

Markdown-first flow · hybrid book/paper/document classifier · shared segmenter · one agent contract · candidate-only skills.

[**简体中文**](README.zh-CN.md) · **English**

<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3DA639?style=flat-square" alt="License: MIT"></a>
<a href="scripts/grimoire.sh"><img src="https://img.shields.io/badge/bash-3.2%2B-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white" alt="Bash 3.2+"></a>
<a href="https://mineru.net"><img src="https://img.shields.io/badge/parser-MinerU-2563EB?style=flat-square" alt="MinerU parser"></a>
<a href="https://obsidian.md"><img src="https://img.shields.io/badge/vault-Obsidian-7C3AED?style=flat-square" alt="Obsidian vault"></a>
<a href="tests/run.sh"><img src="https://img.shields.io/badge/tests-offline-0EA5E9?style=flat-square" alt="Offline test suite"></a>
<a href="scripts/lib/agent-targets.sh"><img src="https://img.shields.io/badge/agent_targets-9-8B5CF6?style=flat-square" alt="9 agent targets"></a>

</div>

> [!NOTE]
> **Current state.** `grimoire.sh` is the primary entry point: it parses one source with MinerU,
> classifies it as `book` / `paper` / `document`, and scaffolds a single workspace holding both the
> reading notes and the skill pack. `forge.sh` adds input routing; `skill-install.sh` and
> `skill-manage.sh` add the opt-in cross-agent layer. `.github/` holds issue and PR templates only —
> there is no CI workflow, and the test suite runs locally.

## ✨ Features

- **One parse, two artifacts.** A single `grimoires/<slug>/` workspace holds type-specific reading
  notes and a per-source skill pack, both split by the same `scripts/lib/segment.sh`.
- **No LLM in the pipeline.** Every pipeline shell script is a deterministic text processor;
  `GRIMOIRE.md.json` records `llm_invoked: false`.
- **No vault writes from the scripts.** Note scaffolds are generated for the agent, which writes the
  final note after a quality self-check; the workspace and notes manifests record
  `writes_into_vault: false`.
- **Candidate-only skills.** Segment drafts stay under `chapter-skills/*/skills/`. Installing them
  requires `grimoire.sh --install` or an explicit `scripts/skill-install.sh` call, recorded as
  `red_line_note` in the pack manifest.
- **Hybrid type classifier.** `scripts/lib/reading-types.sh` scores title, Markdown structure, and
  page count into `book`, `paper`, or `document`, and emits `AI_CLASSIFY.md` when confidence is low.
- **Two-stage contract.** With `--only both`, `GRIMOIRE_TASK.md` writes the notes first and then
  mines skills from those notes (重复学习); `--only skills` mines from the parsed source instead.
- **Markdown-first continuation.** `--from-markdown` and `--from-text` skip MinerU, so parsed
  Markdown, transcripts, and stdin run through the same pipeline without a re-upload.
- **One-command routing.** `scripts/forge.sh` detects local PDF/DOC/PPT/images, Markdown, text,
  arXiv, YouTube/Vimeo, and Bilibili URLs, then selects the acquisition path.
- **Resumable Bilibili batches.** `kedou-bili-manifest.sh` captures a space's video list and
  `kedou-bili-batch.sh` resumes from `progress.jsonl`, recording quota stops as `quota_limited`.
- **Cross-agent management.** Nine agent targets (`claude`, `codex`, `trae`, `hub`, `opencode`,
  `copilot`, `qwen`, `deepseek`, `stepfun`) are handled per pack, with drift backups instead of
  overwrites.

## 🧠 Architecture

```mermaid
flowchart LR
    subgraph sources["Sources"]
        S1["PDF / DOC / PPT / images"]
        S2["Existing Markdown"]
        S3["Raw text / subtitles"]
        S4["Video URLs"]
    end

    subgraph acquire["Acquisition · deterministic, no LLM"]
        F["forge.sh router"]
        P["mineru-parse.sh / pdf2md"]
        V["yt-dlp / Kedou via OpenCLI"]
    end

    subgraph core["grimoire.sh · one parse, one workspace"]
        G["grimoire.sh"]
        SEG["lib/segment.sh"]
        N["reading-notes-pack.sh"]
        K["source-skill-pack.sh"]
        T["GRIMOIRE_TASK.md"]
    end

    AG["Agent executes the contract"]
    VAULT[("Obsidian vault")]
    CAND[("Candidate skill pack")]

    S1 --> F
    S2 --> F
    S3 --> F
    S4 --> F
    F -->|"docs"| P
    F -->|"video"| V
    F -->|"markdown / text"| G
    P --> G
    V --> G
    G --> SEG
    SEG --> N
    SEG --> K
    N --> T
    K --> T
    T --> AG
    AG -->|"after quality self-check"| VAULT
    AG -->|"stays candidate"| CAND
```

The implementation is split by role: [`scripts/`](scripts) holds the entry points and packers,
[`scripts/lib/`](scripts/lib) holds the shared bash libraries (classifier, segmenter, source types,
agent topology, progress log), [`skills/`](skills) holds the source-acquisition and management
skills, and [`templates/`](templates) holds the note templates. The full pipeline, option tables, and
workspace layout are documented in [`docs/reference.md`](docs/reference.md).

## 🚀 Quick start

**Requirements:** `bash` 3.2+, `jq`, and `awk`/`find`. Cloud parsing needs a MinerU token at
`~/.config/mineru/token`; `pdf2md` (local MinerU), `yt-dlp` + `ffmpeg`, and `opencli` are optional
depending on the input type.

```sh
# Install as a Claude Code skill (directory name: grimoire)
git clone https://github.com/LeoLin990405/grimoire-skill.git ~/.claude/skills/grimoire

# MinerU cloud token (https://mineru.net/apiManage/token)
mkdir -p ~/.config/mineru
printf '%s\n' 'YOUR_MINERU_TOKEN' > ~/.config/mineru/token
chmod 600 ~/.config/mineru/token
```

Create the token at [mineru.net/apiManage/token](https://mineru.net/apiManage/token).

Parse a local document and scaffold both artifacts:

```sh
~/.claude/skills/grimoire/scripts/grimoire.sh ~/books/deep-work.pdf \
  --title "Deep Work" \
  --type auto \
  --only both \
  --cloud-ok
```

Already have Markdown from `pdf2md` or `mineru-local`? Continue from it — nothing is re-uploaded:

```sh
~/.claude/skills/grimoire/scripts/grimoire.sh \
  --from-markdown ~/mineru-extracted/deep-work \
  --title "Deep Work" \
  --only both
```

Then hand the produced contract to the agent:

```sh
cat ./grimoires/deep-work/GRIMOIRE_TASK.md
```

The agent follows Stage 1 (write the typed notes, pass the quality self-check, land them in the
vault) and Stage 2 (re-read those notes and mine candidate skills). Skills stay candidates until a
human reviews them and promotes them into `skills/skills/`.

> [!TIP]
> Run `scripts/forge.sh <input> --dry-run` to see the detected route and the exact command before
> anything executes. `skill-install.sh --list` and `--dry-run` write nothing to any agent directory.

## 🗂️ Bundled source skills

Four source-acquisition skills plus the `grimoire-manage` companion ship in [`skills/`](skills):

| Skill | What it does | How it feeds Grimoire |
|---|---|---|
| [`skills/mineru-local`](skills/mineru-local/SKILL.md) | PDF/DOC/PPT/image → Markdown through a local MinerU service, with a cloud fallback | Markdown → `--from-markdown` |
| [`skills/mineru`](skills/mineru/SKILL.md) | Legacy MinerU cloud API helper and reference (async tasks, ZIP results, examples); kept for upstream updates | Markdown → `--from-markdown` |
| [`skills/kedou-media-workflow`](skills/kedou-media-workflow/SKILL.md) | Kedou web workflows for authorized video, subtitle, and text extraction, including the [Bilibili subtitle-to-note recipe](skills/kedou-media-workflow/references/bilibili-subtitle-to-note.md) | Subtitle text → `--from-text` |
| [`skills/youtube-clipper`](skills/youtube-clipper/SKILL.md) | YouTube download, subtitles, semantic chapters, bilingual subtitle tooling | Subtitle text → `--from-text` |

- `mineru-local` was sanitized for redistribution: the local endpoint is read from
  `MINERU_LOCAL_URL` (default `http://127.0.0.1:8010`) instead of a hard-coded host.
- `youtube-clipper` ships `.env.example` only; `.gitignore` blocks `.env`, tokens, cookies, and
  profile directories under `skills/`.
- `skills/grimoire-manage` is the companion for the opt-in install/manage layer, not a source skill.

## 🧩 Reading types & note disciplines

`scripts/lib/reading-types.sh` never calls an LLM and always returns a best guess plus a confidence
band.

| Type | Trigger signals | Note discipline | Vault folder |
|---|---|---|---|
| `book` | repeated `第N章` / `Chapter N` headings, table of contents, ISBN, long page count | Chapter-by-chapter complete notes, then a whole-book synthesis | `Books/` |
| `paper` | abstract, DOI/arXiv, references, related work, venue markers | Structured close reading and per-section excerpts; read whole, no segmentation | `Papers/` |
| `document` | API reference, install/config/troubleshooting, report, spec, slides, or a short document without book/paper signals | Content-adaptive structured points; manual → steps and parameters | `Documents/` |

- **high** — score ≥ 5 and margin ≥ 3; the pack proceeds for that type.
- **medium** — score ≥ 3 and margin ≥ 2; the pack proceeds.
- **low** — the pack writes `notes/AI_CLASSIFY.md`; the agent confirms or overrides the type in
  Step 0 before reading. `--type book|paper|document` skips classification entirely.

The note templates are [`templates/reading-notes/`](templates/reading-notes). Classifier rules and
the vault landing flow are expanded in [`docs/reference.md`](docs/reference.md#reading-types-and-confidence)
and [`docs/reading-notes-workflow.md`](docs/reading-notes-workflow.md).

## 🤖 Cross-agent install & management

Installation is opt-in and per pack. `skill-install.sh` inventories agents, the agent asks the user
which ones to configure, and the manifest records the boundary crossing in `red_line_note`. An
agent's own non-shared skills are never enumerated, moved, or deleted.

| Agent id | Skills directory | Mechanism |
|---|---|---|
| `claude` | `~/.claude/skills` | copy (canonical store) |
| `codex` | `~/.codex/skills` | symlink to canonical |
| `trae` | `~/.trae/builtin/trae/default/skills` | copy (app-managed) |
| `hub` | `~/.agents/skills` | copy (shared hub) |
| `opencode` | `~/.config/opencode/skills` | symlink to hub |
| `copilot` | `~/.copilot/skills` | symlink to hub |
| `qwen` | `~/.qwen/skills` | symlink to hub |
| `deepseek` | `~/.deepseek/skills` | copy (app-managed) |
| `stepfun` | `~/.stepfun/skills` | copy (app-managed) |

```sh
# Review a produced pack, preview, then install into chosen agents
scripts/skill-install.sh --pack ./grimoires/deep-work --list
scripts/skill-install.sh --pack ./grimoires/deep-work --agents claude,codex --dry-run

# Manage afterwards
scripts/skill-manage.sh status --name <skill>
scripts/skill-manage.sh sync --pack ./grimoires/deep-work
scripts/skill-manage.sh uninstall --name <skill> --agents all
scripts/skill-manage.sh lint --pack ./grimoires/deep-work
```

`skill-manage.sh` also provides `scan` (machine inventory), `doctor` (host prerequisites),
`list` (per-agent counts), `gate` (preflight paragraph, never `settings.json`), and `lint`
(library health and promotion gate). Topology lives in
[`scripts/lib/agent-targets.sh`](scripts/lib/agent-targets.sh); the companion skill is
[`skills/grimoire-manage/SKILL.md`](skills/grimoire-manage/SKILL.md).

> [!WARNING]
> Local files are uploaded to the MinerU cloud API. `grimoire.sh` refuses local files without
> `--cloud-ok`. For private or copyrighted documents, point `GRIMOIRE_PARSER` at a local parser (for
> example the `mineru-local` helper) and keep the source on the machine. Generated workspaces must
> not contain tokens, auth headers, or remote result URLs.

## 📁 Repository layout

| Path | Contents |
|---|---|
| `scripts/` | Entry points and packers: `forge.sh`, `grimoire.sh`, `reading-notes-pack.sh`, `source-skill-pack.sh`, `mineru-parse.sh`, `kedou-bili-*.sh`, `skill-install.sh`, `skill-manage.sh` |
| `scripts/lib/` | Shared bash libraries: common helpers, reading-type classifier, source-type classifier, segmenter, agent topology, Bilibili progress helper; plus the vendored `skill_lint.py` |
| `skills/` | Four source skills and the `grimoire-manage` companion |
| `templates/` | `reading-notes/{book,paper,document}-notes.md`, `subtitle-note-template.md`, and the Vivo templates |
| `docs/` | Reading-notes workflow, Vivo workflow, skill-manager references, and the CLI/workspace reference |
| `examples/` | Flagship `grimoire.sh`, notes-only, skills-only, and raw parse examples |
| `tests/` | Offline test suite (`run.sh`) |
| `SKILL.md` | Claude Code metadata, trigger phrases, and the underlying MinerU API reference |
| `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE` | Change history, contribution guide, MIT text |

## 🛠️ Development

```sh
make test        # tests/run.sh — offline: no token, no network, no real vault
./tests/run.sh -v   # per-assertion output
make syntax      # bash -n over every script in scripts/
shellcheck scripts/grimoire.sh
```

`tests/run.sh` covers the classifier buckets, vault-slug decoupling, the source-vs-notes skill
substrate, the two-stage contract for `--only both|notes|skills`, error paths, `forge.sh` routing,
Bilibili dry-runs, agent install/management, and `bash -n` over every script. On a macOS host with
bash 3.2 and jq it reports **161 passing assertions and 0 failures**. The repository has no CI
workflow, so this suite is the test evidence; run it before opening a PR.

## 🧭 Scope & limits

The project scaffolds a workspace and a contract. It does not read the source for you, judge note
quality, or install skills by default. Known boundaries:

- **Cloud upload.** Cloud parsing sends the document to mineru.net. For direct `grimoire.sh` runs,
  `--cloud-ok` is mandatory for local files, and the scripts do not redact content.
- **Cloud quotas.** [`SKILL.md`](SKILL.md) documents 200 MB per file, 600 pages per file, 2,000
  priority pages per account per day, 200 files per batch request, and 90-day tokens.
  [`skills/mineru-local/SKILL.md`](skills/mineru-local/SKILL.md) states a 200-page cloud cap for its
  own route; the two tables disagree, so confirm the current limit at mineru.net.
- **Retired model.** MinerU retired `model_version: hybrid` on the cloud API in 2026-04; requests
  return `-10002 "version field invalid"`. The scripts default to `vlm`.
- **Notes need an agent.** The vault write and the quality self-check are agent work; a run without
  an agent stops at the scaffold.
- **Bilibili dependency.** The Kedou subtitle route needs `opencli`; without it the route falls back
  to `yt-dlp`. Batch runs stop on a quota response and can resume from `progress.jsonl`.
- **Deprecated wrappers.** `book-skill-pack.sh`, `mineru-book-to-skill.sh`, and
  `vivo-agent-workspace.sh` print `[deprecated]` and forward; use `source-skill-pack.sh`,
  `mineru-source-to-skill.sh`, and `vivo-workspace.sh`.

## 🤝 Contributing

Issues and pull requests are welcome; see [`CONTRIBUTING.md`](CONTRIBUTING.md) and the
[`.github/`](.github) templates.

1. Run `make test` and `make syntax`; add or extend a case in `tests/run.sh` for behavior changes.
2. Keep the red lines: scripts never call an LLM and never write into the vault.
3. Update [`CHANGELOG.md`](CHANGELOG.md) with the change.
4. Do not commit tokens, `.env` files, cookies, private endpoints, or vault content.

If Grimoire saves you a parse, consider leaving a ⭐.

## 📄 License & attribution

Grimoire is licensed under the [MITNC-1.0 (`LicenseRef-MITNC-1.0`)](LICENSE), Copyright (c) 2026 LeoLin990405.

Bundled skills keep their own license files: [`skills/mineru/LICENSE`](skills/mineru/LICENSE) and
[`skills/youtube-clipper/LICENSE`](skills/youtube-clipper/LICENSE) are both MIT, with the YouTube
Clipper copyright held by op7418. `skills/mineru/` is retained as the upstream MinerU helper for
`mineru-parse.sh`. No `NOTICE` file is included. MinerU ([mineru.net](https://mineru.net)) and
Obsidian ([obsidian.md](https://obsidian.md)) are external services, not bundled code.

## ⭐ Star history

<div align="center">

<a href="https://star-history.com/#LeoLin990405/grimoire-skill&Date">
  <img src="https://api.star-history.com/svg?repos=LeoLin990405/grimoire-skill&type=Date" alt="Star history" width="640">
</a>

</div>
