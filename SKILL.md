---
name: ghost-content-operations
description: Safe Ghost CMS content operations for Hermes Agent: draft/revise/publish posts through Ghost MCP/Admin API with local audit packs, backups, verification, and non-invention gates.
version: 1.0.0
author: Made Lucid
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [ghost, cms, publishing, content-operations, mcp, admin-api, editorial-workflow]
    related_skills: []
---

# Ghost Content Operations

Use this skill when a Hermes Agent user asks to create, revise, migrate, package, verify, or publish Ghost CMS posts/pages. It is designed for operators who want content automation without losing editorial control or accidentally mutating production content.

## What this skill is good for

- Creating one Ghost draft per project, repository, product, or case study.
- Turning local notes or public source material into Ghost-ready HTML drafts.
- Batch-revising Ghost posts while preserving slugs and audit trails.
- Publishing only after local verification, backup, and explicit mutation approval.
- Producing distribution assets separately from the calm article body.

## Default safety posture

1. **Draft first.** Unless the user explicitly says publish, create posts with `status="draft"`.
2. **Work locally before touching Ghost.** Build an audit pack under `/tmp/<task>-ghost/` with source facts, HTML drafts, manifests, and verification reports.
3. **Do not invent.** Ground claims in provided notes, public pages, repository metadata, README content, or Ghost Admin data.
4. **Back up before mutation.** Before updating existing Ghost content, fetch the current Admin representation and save JSON backups.
5. **Verify by ID.** After a Ghost create/update call, fetch returned IDs directly and record the status, slug, URL, and verification result.
6. **Never print secrets.** Ghost Admin keys, Mailgun keys, and API tokens must never be echoed back to the user.

## Core workflow

### 1. Establish source of truth

Identify where content comes from:

- public URLs
- repository metadata and README files
- local Markdown/HTML drafts
- Ghost Admin API
- Obsidian or another note vault
- a previous work pack

Record source URLs and non-invention rules in `BRIEF.md`.

### 2. Create a local audit pack

Recommended layout:

```text
/tmp/<task>-ghost/
├── BRIEF.md
├── manifest.json
├── drafts/
│   └── <slug>.html
├── social/
│   └── <slug>.md
├── backups/
│   └── <ghost-id>.json
└── reports/
    ├── VERIFY.json
    └── PUBLISH_REPORT.json
```

### 3. Write Ghost-ready HTML

Prefer clean, portable HTML:

- `<p>`, `<h2>`, `<h3>`, `<ul>`, `<ol>`, `<blockquote>`, `<pre><code>`
- no inline scripts
- no invented images unless the user asked for generated media
- preserve source links
- include a factual closer or next step

### 4. Verify before Ghost mutation

At minimum, check:

- each manifest entry has title, slug, source, tags, draft path, and intended status
- each draft file exists and is non-empty
- draft has an `<h1>` or Ghost title supplied separately
- no placeholder text remains: `TODO`, `TBD`, `lorem`, `TK`
- claims with numbers have a source or are removed

### 5. Create or update through Ghost MCP/Admin API

For MCP-backed Hermes sessions, use Ghost MCP tools when available:

- `ghost_site_info`
- `ghost_posts_list`
- `ghost_post_get`
- `ghost_post_create`
- `ghost_post_update`
- `ghost_newsletters_list`
- `ghost_email_settings`

Default create call:

```text
ghost_post_create(title=<title>, html=<draft_html>, tags=<tags>, status="draft", apply=true)
```

Only use `status="published"` or `status="scheduled"` if the user explicitly asks for live publication.

### 6. Verify returned IDs

After mutation, fetch each returned post ID with `ghost_post_get` and write `reports/PUBLISH_REPORT.json` with:

- ID
- title
- slug
- status
- published date, if any
- URL
- tags
- verification result
- errors or notes

If `ghost_posts_list` fails, do not repeatedly retry the same list call. ID-based verification is enough if direct fetch succeeds.

## Batch rewrite workflow

When updating existing posts:

1. List or fetch target posts.
2. Save backups under `backups/` before any update.
3. Preserve slugs unless the user approves redirects.
4. Use Ghost `updated_at` optimistic locking if using Admin API directly.
5. Update content and metadata in auditable passes.
6. Spot-check public URLs after publishing.

## Distribution layer

When distribution matters, keep article and promotional copy separate:

- `drafts/<slug>.html` — calm publishable Ghost content
- `social/<slug>.md` — LinkedIn post, X thread, pull quotes, founder/operator angle, CTA

This prevents the Ghost article from becoming a launch thread.

## Output contract

Finish with:

- workdir path
- archive path if packaged
- verification report path
- publish report path if Ghost was mutated
- backup path if existing posts were touched
- count created / updated / failed
- returned Ghost IDs and draft URLs when available

## References

- `references/project-draft-pattern.md`
- `references/batch-update-safety.md`
- `templates/brief.md`
