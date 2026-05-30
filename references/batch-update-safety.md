# Batch update safety pattern

Use this pattern when revising existing Ghost posts or pages.

## Steps

1. Build a manifest of target Ghost IDs/slugs.
2. Fetch and store a JSON backup for every target before mutation.
3. Preserve slugs unless the user explicitly approves redirects.
4. Revise locally and write exact HTML to `drafts/<slug>.html`.
5. Verify local drafts structurally.
6. Update Ghost in an auditable pass.
7. Fetch each updated ID and write a publish report.
8. Spot-check representative public URLs if content is published.

## Metadata pass

If titles or social cards remain stale after HTML updates, run a second metadata pass for:

- `meta_title`
- `og_title`
- `twitter_title`
- `custom_excerpt`

## Failure handling

- Record failed IDs and error messages.
- Do not keep retrying destructive operations blindly.
- If optimistic locking fails, refetch the post, compare changes, and ask before overwriting.
