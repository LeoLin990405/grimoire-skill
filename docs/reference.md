# Grimoire reference: CLI, workspace layout, and MinerU notes

This file holds the detail behind the [README](../README.md): the full option tables, the generated
workspace layout, the classifier bands, the Obsidian landing flow, and the MinerU settings the
scripts depend on. It describes the repository at commit `9c3aa91` and does not add claims beyond
the code, [`SKILL.md`](../SKILL.md), and the workflow docs in this directory.

## `grimoire.sh` options

Primary entry point. It parses one source with MinerU (or skips the parse with
`--from-markdown` / `--from-text`), classifies the source, and writes one workspace with both
artifacts and one agent contract.

| Option | Meaning |
|---|---|
| `--title <title>` | Source title. Defaults to the filename or URL basename. |
| `--slug <slug>` | Workspace slug (and the default vault note slug). |
| `--type <type>` | `auto` (default), `book`, `paper`, or `document`. |
| `--only <what>` | `both` (default), `notes`, or `skills`. |
| `--model <m>` | MinerU model: `vlm` (default), `pipeline`, or `MinerU-HTML`. |
| `--ocr` | Enable OCR. |
| `--pages <range>` | Page ranges, e.g. `"1-50,80-120"`. |
| `--agent <name>` | Agent name written into the contract. |
| `--vault <path>` | Obsidian vault root. Default: `$MINERU_OBSIDIAN_VAULT` or `~/Documents/Obsidian-Vaults/Knowledge-Hub`. |
| `--output <dir>` | Workspace root. Default: `./grimoires`. |
| `--cloud-ok` | Confirm the upload of a local file to the MinerU cloud API. |
| `--from-markdown <p>` | Skip MinerU and continue from a converted Markdown file or directory. Alias: `--md`. |
| `--from-text <p\|->` | Skip MinerU and treat a `.txt` file or stdin as the source. |
| `--install` | Append the opt-in cross-agent install stage to the contract. No effect with `--only notes`. |
| `--force` | Replace an existing grimoire workspace. |
| `-h`, `--help` | Print the usage block. |

Defaults: `--only both`, `--type auto`, `--model vlm`, `--output ./grimoires`. `--from-text` and
`--from-markdown` are mutually exclusive.

## `forge.sh` options

`forge.sh` classifies the input, performs the deterministic acquisition step, then calls
`grimoire.sh`. It never calls an LLM. Extra options are passed through to `grimoire.sh`.

| Option | Meaning |
|---|---|
| `--only <both\|notes\|skills>` | Forwarded scope. Default: `both`. |
| `--title`, `--slug`, `--type`, `--output`, `--vault`, `--agent`, `--model`, `--pages` | Forwarded verbatim to `grimoire.sh`. |
| `--install` | Opt-in cross-agent install via `grimoire.sh`. |
| `--cloud-ok` | Allow MinerU cloud upload for local files. |
| `--force` | Replace an existing grimoire. |
| `--ocr` | Enable OCR. |
| `--lang <csv>` | Subtitle languages for video input. Default: `zh.*,en.*,en`. |
| `--bili-via <auto\|kedou\|ytdlp>` | Bilibili subtitle route. `auto` uses Kedou when `opencli` is installed, otherwise `yt-dlp`. |
| `--skip-doctor` | Skip the host-config preflight. |
| `--dry-run` | Print the detected route and commands, then exit without executing. |

Routing rules:

| Input | Route |
|---|---|
| `*.pdf`, `*.doc`, `*.docx`, `*.ppt`, `*.pptx`, `*.png`, `*.jpg`, `*.jpeg`, `*.tif`, `*.tiff`, `*.bmp`; PDF and arXiv URLs | `pdf2md` when available, then `--from-markdown`; otherwise native MinerU via `grimoire.sh` |
| `*.md`, `*.markdown` | `--from-markdown` |
| `*.txt`, `*.text`, `*.srt`, `*.vtt` | `--from-text` |
| YouTube, Vimeo, TikTok, Douyin, Twitter/X, and `.mp4`/`.webm`/`.mkv` URLs | `yt-dlp` subtitles, then `--from-text` |
| Bilibili URLs | `kedou-bili-subs.sh` when `opencli` is present and `--bili-via` allows it; otherwise `yt-dlp` |

An unrecognized URL is rejected with a pointer to the `kedou-media-workflow` skill.

## Generated workspace layout

`grimoire.sh` writes `<output>/grimoires/<slug>/`:

```text
grimoires/<slug>/
├── GRIMOIRE.md              # status panel: type, pages, vault target, boundaries
├── GRIMOIRE.md.json         # machine-readable schema: grimoire.workspace.v1
├── GRIMOIRE_TASK.md         # the agent contract (Stage 1 notes → Stage 2 skills)
├── README.md                # human-readable summary
├── source/                  # original file, or source_url.txt
├── mineru/
│   ├── parse_manifest.json  # extract_dir, page_count
│   └── <extracted>.md       # MinerU Markdown output (parsed once)
├── notes/                   # reading-notes pack
│   ├── manifest.json        # type, confidence, vault_target, llm_invoked: false
│   ├── classification.json  # scoring signals
│   ├── AI_CLASSIFY.md       # only when confidence is low
│   ├── AI_READING_TASK.md   # notes contract
│   ├── OBSIDIAN_PLAN.md     # vault target and house-style rules
│   ├── source-markdown/     # copy of the MinerU Markdown
│   ├── segments/            # chapter/section split (book and document; paper stays whole)
│   └── notes/<slug>.md      # scaffold from the type template
└── skills/                  # source-skill pack
    ├── manifest.json        # schema: mineru.longform-skill-pack.v2
    ├── LLM_EXTRACTION_PROMPT.md
    ├── BOOK_SKILL_INDEX.md
    ├── MANAGE_SKILLS.md
    ├── MINDMAP.md
    ├── SKILL_DISCOVERY_COVERAGE.md
    ├── source-markdown/
    ├── segments/
    ├── chapter-skills/<seg>/CHAPTER_SKILL_INDEX.md + skills/_skill-template.md
    ├── whole-book/WHOLE_BOOK_SUMMARY.md
    └── skills/              # reviewed cross-segment candidates only
```

`notes/segments/` and `skills/segments/` are two views of the same Markdown produced by
[`../scripts/lib/segment.sh`](../scripts/lib/segment.sh). Use `skills/segments/manifest.json` as the
canonical order; the notes segments line up one-to-one. Paper sources are read whole and are not
segmented.

## The two-stage agent contract

`--only both` produces a single `GRIMOIRE_TASK.md` with two sequential stages:

1. **Stage 1 — notes.** Read the source segment by segment, fill the type-specific note template,
   pass the quality self-check, then write the note to the vault path in `OBSIDIAN_PLAN.md`.
2. **Stage 2 — skills from the notes.** Re-read the notes just written and mine candidate skills
   from their knowledge points; `source-markdown/` is then only for evidence anchors. This is the
   重复学习 pass.

`--only notes` produces a one-stage notes contract. `--only skills` mines directly from the parsed
source (`skill_substrate: source`) and writes no notes. Adding `--install` appends Stage 3: inventory
agents, ask the user which ones to configure, dry-run, then install only the reviewed candidates in
`skills/skills/`.

Every generated workspace states its boundaries in `GRIMOIRE.md`:

- skills are candidates and must not be installed or enabled during the run;
- the note reaches the vault only after its quality self-check passes;
- the run stops only when every unit has a note, the pack is merged, and the note exists at the
  vault target.

## Reading types and confidence

`classify_reading_type` in [`../scripts/lib/reading-types.sh`](../scripts/lib/reading-types.sh)
scores the lower-cased title plus a Markdown sample (first 220 and last 80 lines) and an optional
page count. It returns `<type>\t<confidence>\t<method>\t<signals>`.

| Bucket | Signals used by the scorer |
|---|---|
| `paper` | `abstract` (+3), DOI/arXiv (+3), references (+2), related work (+2), paper voice (`we propose`, `in this paper`, `本文提出`) (+2), venue markers (+2) |
| `book` | chapter headings (`第N章`, `Chapter N`): ≥5 (+4), ≥2 (+2); table of contents (+2); ISBN (+3); preface/foreword/acknowledgements (+1); parts (+1); page count ≥120 (+2) or ≥60 (+1) |
| `document` | manual markers (API reference, installation, configuration, quick start, troubleshooting, changelog) (+3); guide markers (user guide, specification, runbook, playbook, SOP) (+3); report markers (+2); slide/deck/presentation (+1); short document (≤25 pages with no book/paper score) (+2) |

Confidence bands:

| Band | Rule | Effect |
|---|---|---|
| `high` | best score ≥ 5 and margin ≥ 3 | the pack proceeds for that type |
| `medium` | best score ≥ 3 and margin ≥ 2 | the pack proceeds |
| `low` | anything else | the pack also writes `AI_CLASSIFY.md`; the agent confirms or overrides the type in Step 0 |

A forced `--type` short-circuits the scorer with `confidence: high`, `method: forced`. A timestamp
slug triggers a warning because it produces unhelpful vault filenames.

## Obsidian landing flow

Vault target resolution:

| Type | Folder |
|---|---|
| `book` | `Books/` |
| `paper` | `Papers/` |
| `document` | `Documents/` |

Vault root priority: `--vault <path>` > `$MINERU_OBSIDIAN_VAULT` >
`~/Documents/Obsidian-Vaults/Knowledge-Hub`. `reading-notes-pack.sh --vault-slug` decouples the vault
filename from the workspace slug; `grimoire.sh` passes the per-source title slug, so two sources with
the same workspace slug no longer collide in the vault.

The agent performs the landing:

1. Open an existing sibling note in the target folder and mirror its frontmatter, heading style,
   and language.
2. Fill `notes/<slug>.md`, generated from
   [`../templates/reading-notes/`](../templates/reading-notes).
3. Pass the quality self-check: more than 2 KB of real synthesis (target 5 KB), evidence anchors
   (chapter/§/page), `[[wikilinks]]`, and no leftover `<placeholders>` or empty table rows.
4. Write the note to the vault target named in `OBSIDIAN_PLAN.md`.
5. Append one line to the vault `log.md`:
   `## [YYYY-MM-DD] ingest | <title> -> <folder>/<slug>.md`.

The workspace and notes manifests record `writes_into_vault: false`; scaffolding performs zero
vault writes.

## MinerU models and cloud limits

Models as documented in [`../SKILL.md`](../SKILL.md):

| Model | Status | Notes |
|---|---|---|
| `vlm` | Default | MinerU 2.5; highest accuracy on complex layouts; cloud-preferred, needs a GPU locally |
| `pipeline` | Available | General documents, CPU-capable, lower accuracy |
| `MinerU-HTML` | Available | Preserves HTML formatting, intended for web content |
| `hybrid` | Retired | Cloud API retired it in 2026-04; returns `code -10002 "version field invalid"` |

Cloud limits from the `SKILL.md` table:

| Item | Limit |
|---|---|
| Single file size | 200 MB |
| Single file pages | 600 pages |
| Daily priority pages | 2,000 pages per account |
| Batch upload | 200 files per request |
| Token validity | 90 days |

`skills/mineru-local/SKILL.md` documents a 200-page cloud cap for its own route, so the two tables
disagree. Treat mineru.net as the authority for current quotas.

Cloud API surface used by the scripts: `POST /extract/task`, `GET /extract/task/{task_id}`,
`POST /file-urls/batch`, `POST /extract/task/batch`, and `GET /extract-results/batch/{batch_id}`.
Task states are `pending` → `running` → `done` / `failed` / `converting`.

Common error codes:

| Code | Issue | Fix |
|---|---|---|
| `A0202` | Token invalid | Check the Bearer prefix and the token |
| `A0211` | Token expired | Recreate it at mineru.net |
| `-60002` | Unrecognized format | Check the file extension |
| `-60005` | File too large | 200 MB maximum |
| `-60006` | Too many pages | Split the document |
| `-60008` | URL timeout | Check that the URL is reachable |
| `-60012` | Task not found | Verify the `task_id` |

For self-hosted parsing, `SKILL.md` documents `mineru-api --host 0.0.0.0 --port 8000`, the Gradio
UI, and the OpenAI-compatible server, plus the `MINERU_MODEL_SOURCE`,
`MINERU_API_MAX_CONCURRENT_REQUESTS`, and `MINERU_API_ENABLE_FASTAPI_DOCS` variables.

## Environment variables

| Variable | Meaning | Default |
|---|---|---|
| `MINERU_OBSIDIAN_VAULT` | Obsidian vault root | `~/Documents/Obsidian-Vaults/Knowledge-Hub` |
| `GRIMOIRE_PARSER` | Replacement for the cloud parser (local MinerU, or a test stub) | `scripts/mineru-parse.sh` |
| `MINERU_TOKEN_FILE` | Token file path | `~/.config/mineru/token` |
| `MINERU_API_BASE` | API base URL | `https://mineru.net/api/v4` |
| `MINERU_LOCAL_URL` | Local MinerU service address used by `skills/mineru-local` | `http://127.0.0.1:8010` |

A `GRIMOIRE_PARSER` replacement must honor `mineru-parse.sh`'s `--output` / `--extract` /
`--manifest` contract and write a `parse_manifest.json` with a valid `extract_dir`.

`skill-manage.sh doctor [--skill <name>]` checks the host for the MinerU server/token, `ffmpeg`,
`yt-dlp`, and `opencli`. A missing required prerequisite exits non-zero; warnings do not fail the
check.

## Dependencies

| Tool | Purpose |
|---|---|
| `bash` 3.2+ | Runtime for every script (compatible with the macOS system bash) |
| `jq` | JSON handling for manifest generation and reads |
| `awk`, `find` | Markdown segmentation and file enumeration |
| MinerU token | Cloud fallback at `~/.config/mineru/token`, created at [mineru.net/apiManage/token](https://mineru.net/apiManage/token) |
| `pdf2md` *(optional)* | One-line local MinerU conversion in `skills/mineru-local`; `forge.sh` falls back to native cloud parsing when it is missing |
| `yt-dlp` + `ffmpeg` *(optional)* | `forge.sh` video-to-subtitle path |
| `opencli` *(optional)* | Bilibili Kedou subtitle route for single videos and space batches; falls back to `yt-dlp` |

`scripts/skill-manage.sh doctor [--skill <name>]` inspects these on the host and prints a
REQUIRED/optional verdict.

## Manifests and boundaries

| File | Records |
|---|---|
| `GRIMOIRE.md.json` | `schema: grimoire.workspace.v1`, `llm_invoked: false`, `writes_into_vault: false`, `stores_remote_result_url: false`, `installs_skills` |
| `notes/manifest.json` | detected type, confidence, `vault_target`, `vault_slug`, `note_file`, `llm_invoked: false` |
| `skills/manifest.json` | `schema: mineru.longform-skill-pack.v2`, `skill_substrate` (`source` or `notes`), `notes_source`, segment order |
| Pack manifest after install | `red_line_note`, `installed_to`, `installs_skills: true` |

`skill-install.sh` records the opt-in boundary crossing in `red_line_note` and `installed_to`. It
never picks agents itself: the agent inventories with `--list`, asks the user, then re-invokes with
`--agents`.

## Deprecated compatibility wrappers

These three wrappers print `[deprecated]` to stderr and forward unchanged output and exit codes.
They are scheduled for removal in a future major release.

| Deprecated wrapper | Forwarding target |
|---|---|
| `book-skill-pack.sh` | `source-skill-pack.sh` |
| `mineru-book-to-skill.sh` | `mineru-source-to-skill.sh` |
| `vivo-agent-workspace.sh` | `vivo-workspace.sh` |

`mineru-to-notes.sh` and `mineru-source-to-skill.sh` are not deprecated wrappers; they are
standalone compound scripts that parse and then scaffold notes or a skill pack.

## Trigger phrases

`SKILL.md` declares the skill triggers in its frontmatter, covering the English and Chinese entry
points: `grimoire`, `魔典`, `把这本书炼成魔典`, `pdf 转笔记`, `pdf to notes`, `帮我读这个 pdf`,
`读书笔记`, `论文笔记`, `文档笔记`, `reading notes`, `book to skill`, `从书中提炼 skill`,
`mineru`, `pdf解析`, `document parsing`, `text to skill`, `install skill across agents`, and the
cross-agent management phrases.

Example prompts that route to the skill in Claude Code:

```text
帮我读这个 PDF，写读书笔记并提炼 skill
把这本书炼成魔典
解析这篇论文，落进 Obsidian
这个文档帮我写笔记
从这本书里提炼 skill
```

## Related documents

- [Reading-notes workflow](reading-notes-workflow.md) — pipeline, classifier intent, note disciplines.
- [Vivo agent workflow](vivo-agent-workflow.md) — source-type confirmation and agent-operated capture.
- [Open-source skill manager references](open-source-skill-manager-references.md) — the promotion and
  management layers this project deliberately stays out of.
- [`../SKILL.md`](../SKILL.md) — Claude Code metadata, trigger phrases, and the MinerU API reference.
- [`../CHANGELOG.md`](../CHANGELOG.md) — feature history, including the vault-collision fix and the
  `hybrid` retirement.
