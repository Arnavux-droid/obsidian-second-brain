# LLM Wiki

This vault has three layers:

- `raw/` — curated source documents. Never modify them.
- `wiki/` — LLM-maintained Markdown: summaries, entity pages, concept pages, analyses, and synthesis.
- This file — the schema and workflow for maintaining the wiki.

## Structure

- `wiki/index.md` is the content-oriented catalog. Keep every wiki page listed with a one-line description.
- `wiki/log.md` is an append-only chronological record. Start entries as `## [YYYY-MM-DD] operation | title`.
- `wiki/overview.md` is the evolving high-level synthesis.
- `wiki/conventions.md` records the user's preferences for this wiki.
- `wiki/sources/` holds one summary page for each raw source.
- `wiki/entities/`, `wiki/concepts/`, and `wiki/analyses/` hold pages created when the material warrants them.

## Ingest

When asked to ingest a source:

1. Read the raw source; do not edit it.
2. Create a summary in `wiki/sources/` with a link to the source and its key information.
3. Update relevant entity, concept, and analysis pages. Create them only when useful.
4. Flag contradictions or uncertainty in the relevant pages.
5. Update `wiki/index.md`, `wiki/overview.md` when needed, and append to `wiki/log.md`.

### YouTube sources

When a raw source is a YouTube video saved with Obsidian Web Clipper, add the creator's channel name to the source summary's YAML frontmatter:

```yaml
source_type: youtube
channel: "Channel name"
```

Use the channel value captured by Web Clipper when available. Otherwise, obtain it from the linked YouTube video page before writing the summary. Never guess the channel name; if it cannot be found, use `channel: unknown` and record the limitation in the source summary.

## Query

Read `wiki/index.md` first, then the relevant pages. Answer from the wiki with links to supporting source summaries. Save useful comparisons or syntheses in `wiki/analyses/`, then index and log them.

## Lint

Periodically check for contradictions, stale claims, orphan pages, missing links, concepts that deserve their own pages, and evidence gaps. Record the result in `wiki/log.md`.

Use clear Markdown and Obsidian wikilinks. Preserve sources, keep the wiki internally consistent, and distinguish evidence from inference.
