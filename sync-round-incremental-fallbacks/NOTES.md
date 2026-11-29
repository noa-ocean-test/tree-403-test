# GitHub incremental sync — untrusted compare fallbacks

Ocean helper: `github/helpers/changed_paths.py` (`changed_paths_since`).

When the compare is untrusted, `changed_paths_since` returns `None` and file/folder/skill/mcp exporters **list the whole repository** (full listing), not only changed paths.

## Matrix

| Trigger | Log line (full pattern) | Exporter behavior |
|--------|-------------------------|-------------------|
| Non–fast-forward history (`compare.status` not `ahead` or `identical`) | `History of {org}/{repo}@{branch} was rewritten or is unreadable` | Full listing |
| Push activity does not reach the integration cursor (`since`) | `Branch tip of {org}/{repo}@{branch} at {since.isoformat()} is unknown` | Full listing |
| Compare returns ≥ 300 files (`COMMIT_COMPARE_MAX_FILES`) | `Compare of {org}/{repo}@{branch} may be cut off at {n} files` | Full listing |

Example values for this repo: `noa-ocean-test/tree-403-test@main`.

## 1. Rewritten / unreadable history

**Goal:** GitHub `compare/{base}...main` returns `diverged` (or empty / non–FF status).

**Steps:**

1. Run incremental sync so the integration has a cursor and Port recorded a push time.
2. Note `base` from repo **push activity** at the cursor (Ocean uses activity `after` SHA, not commit time).
3. Rewrite `main` so that SHA is **not** an ancestor of the current tip (e.g. `git reset --hard <other>` then new commits, or rebase that drops the base, then **`git push --force origin main`**).

**Expect in Ocean logs:** `History of noa-ocean-test/tree-403-test@main was rewritten or is unreadable`

## 2. Branch tip at cursor unknown

**Goal:** Activity API pages for `ref=main` never contain a push at or before `since`.

**Steps:**

1. Set the integration cursor / last successful sync to a time **before** the oldest push shown in  
   `GET /repos/noa-ocean-test/tree-403-test/activity?ref=main&direction=desc`  
   (or before the branch existed).
2. Push anything to `main` and run incremental sync.

**Expect:** `Branch tip of noa-ocean-test/tree-403-test@main at <ISO8601> is unknown`

## 3. Compare may be cut off (300+ files)

**Goal:** One FF compare from cursor base to tip with **≥ 300** changed files.

**Steps:**

1. Establish cursor with a normal push on `main`.
2. Apply commit **`bulk-compare-300`** (301 files under `bulk-compare-300/`) and push.
3. Run incremental sync.

**Expect:** `Compare of noa-ocean-test/tree-403-test@main may be cut off at 300 files`  
(GitHub caps the compare file list at 300; Ocean treats `len(files) >= 300` as untrusted.)

## Related

- Release notes: `integrations/github/.ocean-release/incremental-file-folder-skill-mcp-sync.yaml`
- Unit tests: `tests/github/helpers/test_changed_paths.py` (`rewritten-history`, `no-activity`, `may-be-cut-off`)

Created 2026-11-29T10:50Z.