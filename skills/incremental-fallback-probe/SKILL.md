---
name: incremental-fallback-probe
description: Probe skill for GitHub incremental sync full-listing fallbacks (compare untrusted).
---

# Incremental fallback probe

Use after testing Ocean `changed_paths_since` fallbacks on `noa-ocean-test/tree-403-test`.

## Log patterns to match

1. `History of … was rewritten or is unreadable`
2. `Branch tip of … at … is unknown`
3. `Compare of … may be cut off at … files`

See `sync-round-incremental-fallbacks/NOTES.md` for triggers.

Added 2026-11-29T10:50Z.