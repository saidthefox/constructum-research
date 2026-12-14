# Systema research snapshots

Frozen exports from Systema Constructum, kept out of the application repository so that
23 MB of dated CSV and HTML does not ride in every release tree. `MANIFEST.md` names each
artifact, its cut date and what it holds; nothing here updates itself and nothing in the
application reads it.

The live equivalents are always `GET /api/graph`, `GET /api/laws`, and the published record
at `/log/`. The application repository's `research/` directory holds the schema for
reproducible snapshots tied to exact record cuts; a snapshot produced by
`tools/export-research-snapshot.ts` would belong here beside these (none has been added: no realm
publishes one today).

History: split from `systema-constructum` (`_analysis/` prefix, 8 commits) on 2026-09-25.
