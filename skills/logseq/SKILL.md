---
name: logseq
description: Read and update pages in a logseq journal. Use whenever asked to access information from logseq.
---

# Logseq Journal Editor

Read and update pages in a logseq journal using scripts in `scripts/`, which POST directly to Logseq's local HTTP API at `http://localhost:12315`.

## Environment Variables

The following environment variables are required and must be set before running any script.

| Variable | Description |
|----------|-------------|
| `LOGSEQ_API_TOKEN` | Authorization token set in Logseq Settings → Developer → HTTP APIs |


## Scripts

All commands require `LOGSEQ_API_TOKEN` to be set. Scripts are in `scripts/`.

| Command | Effect |
|---|---|
| `scripts/get-page "<name>"` | Returns `{"page": {...}, "blocks": [...]}` or `null` |
| `scripts/get-block "<uuid>"` | Returns a single block and its children by UUID |
| `scripts/create-page "<name>" "<content>"` | Creates the page; inserts content as first block |
| `scripts/rename-page "<old-name>" "<new-name>"` | Renames a page, preserving all backlinks |
| `scripts/delete-page "<name>"` | Deletes a page and all its blocks |
| `scripts/insert-block "<uuid>" "<content>"` | Inserts as child of `uuid` |
| `scripts/insert-block "<uuid>" "<content>" --sibling` | Inserts as sibling after `uuid` |
| `scripts/update-block "<uuid>" "<content>"` | Replaces block content |
| `scripts/move-block "<uuid>" "<target-uuid>"` | Moves block to after `target-uuid` (sibling) |
| `scripts/move-block "<uuid>" "<target-uuid>" --before` | Moves block to before `target-uuid` |
| `scripts/delete-block "<uuid>"` | Removes the block |

## Page naming

### Journal pages

Journal pages are identified by a title that can be parsed as a date. The display name (used in API calls) follows the format `Mmm Dth, YYYY` with the correct ordinal suffix:

| Day ends in | Suffix | Example |
|---|---|---|
| 1 | st | Apr 1st, 2026 |
| 2 | nd | Apr 2nd, 2026 |
| 3 | rd | Apr 3rd, 2026 |
| 4–20 | th | Apr 10th, 2026 |
| 21 | st | Apr 21st, 2026 |
| 22 | nd | Apr 22nd, 2026 |
| 23 | rd | Apr 23rd, 2026 |
| 24–30/31 | th | Apr 24th, 2026 |

On disk, journal pages are stored as `journals/YYYY_MM_DD.md` (e.g. `journals/2026_04_24.md`). Always use the display name (e.g. `Apr 24th, 2026`) when calling scripts, not the filename.

### Regular pages

Regular (non-journal) pages use their title as-is for API calls. On disk they are stored as `pages/<Title>.md` (e.g. `pages/Meeting Notes.md`).

## Logseq content conventions

Logseq uses an extended markdown format. Key conventions for block content:

| Syntax | Meaning |
|---|---|
| `[[Page Name]]` | Wiki-link — links to another page (journal or regular) |
| `key:: value` | Block property — structured metadata on a block |
| `#tag` | Tag — shorthand for `[[tag]]` |
| `((uuid))` | Block reference — embeds another block by UUID |

The `-` bullet prefix is implicit in Logseq — block content is just the text; Logseq renders the bullet automatically. Do not include a leading `-` in content passed to scripts.

## get-page response structure

`scripts/get-page` returns `{"page": {...}, "blocks": [...]}` or `null` if the page does not exist.

Each block in `blocks` has the following key fields:

| Field | Description |
|---|---|
| `uuid` | Stable identifier — use this for `insert-block`, `update-block`, `delete-block` |
| `content` | The block's text content |
| `level` | Nesting depth (1 = direct child of the page) |
| `children` | Array of child blocks, each with the same structure (recursive) |
| `parent.id` | Numeric ID of the parent block or page |

Blocks are returned as a nested tree. To find a specific block (e.g. `Summary`), walk the `children` arrays recursively and match on `content`.

## Error Handling

- If the script exits with `error: LOGSEQ_API_TOKEN is not set`, tell the user to set the variable (`export LOGSEQ_API_TOKEN=...`).
- If the script exits with `error: cannot reach Logseq API`, tell the user to ensure Logseq is running with HTTP APIs enabled (Logseq Settings → Developer → HTTP APIs → Enable).
- If a UUID is stale, re-run `scripts/get-page` and retry once before reporting failure.


## Content formatting rules

- Wrap plain text as a bullet block (content is the block's text, the `-` bullet is implicit in Logseq).
- For multi-level content, insert the parent first, then call `insert-block` for each child using the parent's returned UUID (without `--sibling`).


