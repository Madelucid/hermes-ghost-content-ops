# Hermes Ghost Content Operations Skill

A Hermes Agent skill for safe Ghost CMS publishing operations.

It teaches Hermes to create and revise Ghost posts with a production-safe workflow: local audit packs, source-grounded drafts, default draft status, backups before updates, and ID-based verification after Ghost MCP/Admin API calls.

## Why this exists

Ghost automation is easy to make dangerous: an agent can overwrite slugs, publish unverified drafts, invent product claims, or lose the original content. This skill turns Ghost work into an auditable operator workflow.

## Use cases

- Create one Ghost draft per GitHub project/product.
- Revise a batch of Ghost posts from local notes.
- Migrate Markdown/HTML drafts into Ghost.
- Prepare distribution snippets beside each article.
- Update Ghost metadata with backups and verification.

## Install in Hermes

Once this repository is public:

```bash
hermes skills install https://raw.githubusercontent.com/madelucid/hermes-ghost-content-ops/main/SKILL.md
```

Or clone and install from a local file:

```bash
git clone https://github.com/madelucid/hermes-ghost-content-ops.git
hermes skills install ./hermes-ghost-content-ops/SKILL.md
```

## Requirements

For actual Ghost mutations, configure Ghost MCP or equivalent Ghost Admin API tooling in Hermes. The skill itself contains the operating procedure; credentials are not included.

Useful MCP tools when available:

- `ghost_site_info`
- `ghost_posts_list`
- `ghost_post_get`
- `ghost_post_create`
- `ghost_post_update`
- `ghost_newsletters_list`
- `ghost_email_settings`

## Safety defaults

- Creates drafts by default.
- Requires explicit approval before live publication.
- Stores local manifests and verification reports.
- Backs up existing posts before updates.
- Verifies Ghost mutations by returned post IDs.
- Never prints Ghost Admin keys or API tokens.

## Suggested Awesome Hermes Agent entry

```md
- **[beta]** [hermes-ghost-content-ops](https://github.com/madelucid/hermes-ghost-content-ops) by [madelucid](https://github.com/madelucid) - Ghost CMS publishing operations skill for Hermes. Creates source-grounded drafts, builds local audit packs, defaults to draft status, backs up existing posts before updates, gates live mutations, and verifies Ghost MCP/Admin API results by returned post IDs. Useful for operators turning repositories, notes, or product updates into Ghost content without unsafe autopublish.
```

## License

MIT
