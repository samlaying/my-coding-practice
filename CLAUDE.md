# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## What This Is

Personal coding-practice archive: competitive research (`竞品调研/`) and open-source / GitHub project analysis (`github项目分析/`), plus reusable takeaways. Content is written in Simplified Chinese; this instruction file is in English.

The repo is mirrored across three locations, with **local as the source of truth**:

| Location | Role | Visibility |
|-|-|-|
| This repo (local working copy) | Source of truth — edit here | — |
| GitHub `samlaying/my-coding-practice` | Public backup, shareable | Public |
| Feishu cloud folder「我的coding 实践」 + Base「实践索引」 | Feishu-side archive + searchable index | Personal |

Source code referenced by these notes lives in `/Users/sam/03-Code`.

## Architecture

```
local markdown (source)  ──git push──▶  GitHub (public)
        │
        └──lark-cli drive +upload──▶  Feishu cloud folder (native .md)
                                        └─ Base「实践索引」 (index rows)
```

- The Feishu side is a **cloud folder, not a Wiki space**. Content is stored as native `.md` files (overwritable in place), not rendered docx.
- Sync direction is **local → Feishu** — the opposite of the other four repos under `wiki/`, which use `export.sh` to pull Feishu → local.

## Pushing (sync to all three locations)

The push task is captured in the `push-coding-practice` skill. Say **"推送"** to trigger it, or run the sync script directly:

```bash
bash ~/.claude/skills/push-coding-practice/scripts/sync.sh
```

What the push does, in order:

1. `git push` → GitHub.
2. Upload each content `.md` to its Feishu folder via `lark-cli drive +upload --as user`, **overwriting in place** (`--file-token`) if the file already exists, otherwise creating it.
3. (Only when a new analysis doc exists) insert a row into Base「实践索引」 via `lark-cli base +record-upsert`.

Only content files are pushed. **Never** use `lark-drive +push` on the whole directory — it ignores `.gitignore` and would upload the entire `.git/` tree. Always push files individually via `drive +upload`, and note `--file` must be a path relative to the current working directory (absolute paths are rejected).

## Feishu Integration

> ⚠️ Real tokens are in `/Users/sam/lark/.coding-practice-secrets/config.json` — **do not commit to public repos**.

| Resource | Description |
|-|-|
| Cloud folder「我的coding 实践」 | root folder — see `config.json: feishu.root_folder_token` |
| Subfolder `竞品调研` | see `config.json: feishu.subfolders.竞品调研` |
| Subfolder `github项目分析` | see `config.json: feishu.subfolders.github项目分析` |
| Base「实践索引」 | see `config.json: feishu.bitable` |

Base fields: 对象名 · 类型(竞品调研 \| github项目分析) · 标签(multi-select) · 日期 · 结论(✅采用 \| ⚠️备选 \| ❌放弃) · 状态(待开始 \| 进行中 \| 已完成) · 文档链接.

All Feishu operations use `--as user` (cloud resources are personal; a bot identity cannot see them). Writing an unknown value to a select field auto-creates the option — run `+field-list` first if you do not want new options.

## Content Conventions

- **Language**: Simplified Chinese for content; English for technical terms (GitHub, RAG, Agent, MCP, etc.).
- **Tone**: Direct, practical, evidence-based.
- **No fabrication**: anything not actually researched or tested stays blank or marked「待补」. Never invent findings.
- **File naming**: `_<name>_template.md` files are templates; name real docs after the subject (e.g. `yt2bb.md`).
- **Status markers**: ⬜ not started · 🔵 in progress · ✅ done · ⚠️ backup / 参考 · ❌ dropped.
- After finishing a doc, add a row to both `index.md` and the Feishu Base.
