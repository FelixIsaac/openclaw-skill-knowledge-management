---
name: knowledge-management
description: Organize and classify OpenClaw knowledge entries into local folders by content type (Research, Decision, Insight, Lesson, Pattern, Project, Reference, Tutorial).
homepage: https://github.com/your-repo/knowledge-management-skill
metadata:
  {
    "openclaw": {
      "emoji": "📚",
      "tools": ["sync", "classify", "list_types", "summarize", "cleanup"]
    }
  }
---

# Knowledge Management Skill (Local Storage)

Organize your OpenClaw memory files into a structured local knowledge base. Automatically parses `MEMORY.md` and daily memory files, classifies entries by content type, and stores each as a timestamped markdown file in the appropriate folder.

## Setup

No API keys needed! Just ensure your workspace structure exists:

```bash
mkdir -p ~/.openclaw/workspace/{Research,Decision,Insight,Lesson,Pattern,Project,Reference,Tutorial}
```

The skill will create folders automatically if missing.

## Tools

### `km sync`
Extract and store knowledge entries as markdown files.

**Parameters:**
- `--days_back <num>` (default: 7) — Include N days of daily files
- `--dry_run` — Preview without creating files
- `--limit <num>` — Max entries to process
- `--cleanup` — Delete orphan files (files in folders but not tracked in state)
- `--verbose` — Detailed logs

**Example:**
```bash
km sync --days_back 14 --dry_run
km sync --days_back 7 --cleanup
```

### `km classify`
Parse and classify entries without storing. Outputs JSON with full metadata.

**Parameters:**
- `--days_back <num>` (default: 0) — 0 = only MEMORY.md, otherwise include daily files

**Example:**
```bash
km classify --days_back 3 > entries.json
```

### `km list_types`
List all available content types and their descriptions.

**Example:**
```bash
km list_types
```

### `km summarize`
Create index files listing all entries in each content type folder.

**Parameters:**
- `--output_dir <path>` — Where to write index files (default: workspace root)

**Example:**
```bash
km summarize --output_dir ~/.openclaw/workspace
```

### `km cleanup`
Remove orphaned files (files in content folders that are not tracked in the sync state).

**Parameters:**
- `--dry_run` — Preview what would be deleted

**Example:**
```bash
km cleanup --dry_run
km cleanup
```

## Storage Structure

```
~/.openclaw/workspace/
├── Research/
│   ├── 20260215T1438_OpenClaw_Optimization_Findings.md
│   └── 20260215T1030_Benchmark_Results.md
├── Decision/
│   └── 20260214T1200_Multi_Agent_Architecture_Choice.md
├── Insight/
│   └── 20260213T0930_Cost_Savings_Realization.md
├── Lesson/
│   └── 20260212T1600_Security_Misconfiguration_Fix.md
├── Pattern/
│   └── 20260211T1400_Workflow_Automation_Trend.md
├── Project/
│   └── 20260210T1100_NFT_Liquidity_Skill_Plan.md
├── Reference/
│   └── 20260209T1300_OpenClaw_API_Cheatsheet.md
├── Tutorial/
│   └── 20260208T1500_Setup_Automated_Backups_Guide.md
├── MEMORY.md
├── memory/
│   ├── 2026-02-15.md
│   ├── 2026-02-14.md
│   └── notion-sync-state.json  (deprecated, replaced by local-sync-state.json)
└── memory/
    └── local-sync-state.json   (tracks file paths for each content_hash)
```

### File Naming

Each entry gets a timestamp prefix: `YYYYMMDDTHHMM_Title_With_Underscores.md`

- Timestamp format: `20260215T1438` (compact, sortable)
- Title is sanitized (invalid filesystem chars replaced with `_`, spaces become `_`)
- Ensures chronological sorting in file explorers

### File Content

Each `.md` file uses YAML frontmatter for metadata:

```markdown
---
title: "GitHub Documentation Standardization Protocol"
content_type: "Research"
domain: "OpenClaw"
certainty: "Verified"
impact: "Medium"
confidence_score: 8
tags: ["AI", "Benchmark", "Automation"]
source: "MEMORY.md"
source_file: "MEMORY.md"
date: "2026-02-11"
content_hash: "e4b30e75d0f5a662"
---

Body content starts here...
```

## How It Works

1. **Parse** `MEMORY.md` and recent daily `memory/*.md` files
2. **Classify** each entry: content type, domain, certainty, impact, confidence score, tags
3. **Deduplicate** using content hash (MD5 of title+date+body_snippet)
4. **Check state** — skip already-synced entries
5. **Write file** to appropriate folder with timestamp prefix
6. **Update state** — record content_hash → filepath mapping
7. **Cleanup** (optional) — delete files no longer in sync state

## Classification Logic

- **Content Type:** Determined by keywords in title/body (Research, Lesson, Decision, Pattern, Tutorial, Reference, Insight)
- **Domain:** AI Models, OpenClaw, Cost Optimization, Trading, Learning, Process, General
- **Certainty:** Verified, Likely, Speculative, Opinion (based on phrasing)
- **Impact:** High, Medium, Low, Negligible (based on importance indicators)
- **Tags:** Auto-extracted from keyword map (AI, Automation, Cost, OpenRouter, etc.)
- **Confidence Score:** 1-10 based on source, length, data mentions

Customize these in the `EntryClassifier` class in `index-local.js`.

## State Management

The sync state (`memory/local-sync-state.json`) tracks which entries have been exported:

```json
{
  "e4b30e75d0f5a662": "/home/ubuntu/.openclaw/workspace/Research/20260215T1438_OpenClaw_Optimization_Findings.md",
  "a70f85d63fa7f842": "/home/ubuntu/.openclaw/workspace/Decision/20260214T1200_Multi_Agent_Architecture_Choice.md"
}
```

This enables:
- Idempotent syncs (no duplicates)
- Fast check before writing
- Easy cleanup of orphaned files

**Do not edit this file manually** unless you know what you're doing.

## Migration from Notion Sync

If you previously used the Notion-based sync:

1. Backup your Notion database if needed
2. Run `km sync --dry_run --days_back 30` to preview
3. Run `km sync --days_back 30` to create local files
4. (Optional) Use `km cleanup` to remove any orphans
5. Disable any cron jobs that called `notion-sync`

The old `notion-sync.py` script remains in `scripts/` for reference, but the `km` wrapper now uses local storage.

## Troubleshooting

**"Unknown tool" or "km: command not found"**
- Ensure `~/workspace/bin` is in your PATH, or call via full path: `/home/ubuntu/.openclaw/workspace/bin/km`
- Run `npm link` in the skill directory to register globally

**No entries found**
- Check your `MEMORY.md` structure: must have `##` section headers, then `###` entry titles under recognized sections
- Recognized sections: Research, Lesson, Decision, Pattern, Tutorial, Reference, Insight, etc.

**Files not created**
- Check write permissions on workspace folders
- Run with `--verbose` to see detailed logs
- Use `--dry_run` to see what would happen without writing

**Old entries not syncing**
- They may already be in sync state. Clear `memory/local-sync-state.json` to force full re-sync (will duplicate entries if files already exist)
- Better: Use `--dry_run` first to see skip messages

**Duplicate files**
- The state file prevents duplicates by content hash. If you manually rename/move files, the state still maps to the old path. Run `km cleanup` to remove orphans, then `km sync` to re-sync missing entries.

## Cron Integration

Automate regular syncs to keep your local knowledge base current.

**Via OpenClaw cron:**
```bash
openclaw cron add \
  --name "Local Knowledge Sync" \
  --expr "0 */6 * * *" \
  --sessionTarget isolated \
  --payload '{"kind":"agentTurn","message":"km sync --days_back 7 --cleanup"}'
```

**Via system crontab:**
```bash
0 */6 * * * export WORKSPACE=/home/ubuntu/.openclaw/workspace && /home/ubuntu/.openclaw/workspace/bin/km sync --days_back 7 --cleanup
```

---

**Version:** 2.0.0
**Changed:** 2026-02-15 — Switched from Notion to local file storage
**Author:** Claire (OpenClaw Agent)
**License:** MIT
