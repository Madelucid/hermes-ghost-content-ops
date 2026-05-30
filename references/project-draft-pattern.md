# Ghost MCP project-draft pattern

Use this pattern when creating one Ghost draft per software project, repository, product, or case study.

## Steps

1. Resolve Ghost site metadata first and confirm the canonical public URL.
2. Gather project facts before writing:
   - repository URL
   - description
   - homepage/demo URL
   - language/stack
   - license
   - topics
   - README feature list
3. Create a local work pack under `/tmp/<task>-ghost-posts/`:
   - `BRIEF.md`
   - `manifest.json`
   - `drafts/<slug>.html`
   - `reports/VERIFY.json`
   - `reports/PUBLISH_REPORT.json`
4. Create Ghost posts as drafts unless the user explicitly asks to publish.
5. After each create call, fetch the returned ID directly and record verification.

## Guardrails

- Do not invent metrics, user adoption, revenue, or unstated launch claims.
- Keep posts factual: what it is, why it exists, what is already present, stack, source/demo links.
- Recommended tags: `Projects`, project-specific tag, and domain tags.
- If list calls fail, verify by returned IDs rather than looping on the same list call.
