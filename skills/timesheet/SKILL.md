---
name: timesheet
description: Extract a summary of the work carried out from a logseq journal. Use when asked to generate a daily, weekly or monthly summary of work carried out.
---

This skill generates a summary of the work carried out for a given day, week or month using the entries in the Logseq journal. The summary is then added to the logseq journal.


## Invocation

The user invokes this skill by typing `/timesheet` optionally followed by a scope:

| Invocation | Action |
|---|---|
| `/timesheet` or `/timesheet daily` | Generate or update today's daily summary |
| `/timesheet weekly` | Generate or update this week's weekly summary |
| `/timesheet monthly` | Generate or update this month's monthly summary |
| `/timesheet daily for <date>` | Daily summary for a specific past date |
| `/timesheet weekly for <date>` | Weekly summary for the week containing that date |
| `/timesheet monthly for <month>` | Monthly summary for the named month |

If no scope is given, default to **daily**.


## Journal Page

### Page naming

Journal pages follow the format `Mmm Dth, YYYY` — e.g. `Apr 10th, 2026`. Use the correct ordinal suffix:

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

Derive the date from the `currentDate` context — do not guess.

### Page Structure

```
- [[Timesheet]]
  - HH:MM - HH:MM - <Client / Project>
    - [[Ticket, Task or Project Page]]
      - Task: what was done.
        Ticket: https://github.com/org/repo/issues/NNN
        Pull Request: https://github.com/org/repo/pull/NNN (created)
  - HH:MM - HH:MM - personal
  - HH:MM - HH:MM - <Client / Project>
    - [[Another Ticket]]
      - ...
  - Summary
    - **<Client>** — <time logged>
      - Ticket, Task or Project Page Name — summary of work done.
        Ticket: https://github.com/org/repo/issues/NNN
        Pull Request: https://github.com/org/repo/pull/NNN (created)
    - **Total time:** H:MM
- Notes
```

Key rules:
- `[[Timesheet]]` anchors all time-blocks and the `Summary` as its children.
- A top-level `Notes` block may appear as a sibling of `[[Timesheet]]` — leave it untouched.
- Time ranges use 24-hour `HH:MM - HH:MM` format; totals use `H:MM`.
- Time blocks labelled `personal` are non-work entries and are excluded from summaries. The same client may appear in multiple time blocks in a day — sum their durations and merge their tickets.
- Work item bullets may be labelled `Task:`, `Idea:`, or `Note:`.
- Only `Task:` bullets are included in generated summaries.
- Task bullets may span multiple lines. Lines beginning with `Ticket:` or `Pull Request:` are link annotations and should be carried into the summary verbatim; other lines are part of the task description.
- Strip `[[ ]]` from wiki-linked page names when writing ticket names in the summary.
- `[[page links]]` on work items are navigation aids for Logseq — do not fetch those pages. All information needed for summaries (task description, `Ticket:` and `Pull Request:` URLs) is contained directly in the bullet content beneath the link.
- Work item bullets without a label are ignored.
- The `Summary` block is a child of `[[Timesheet]]`, appended after all time-slot children.

#### Task bullet link format

Within a `Task:` bullet, links are annotated on separate lines using these exact labels:

| Label | Use for |
|---|---|
| `Ticket: <url>` | GitHub issue or external ticket |
| `Pull Request: <url> (status)` | GitHub pull request |

Pull request status values: `created`, `updated`, `merged`, `reviewed`, `draft`. Omit the `Ticket:` or `Pull Request:` line if there is no associated link. The summary carries these lines through verbatim — preserve the exact label capitalization (`Ticket:`, `Pull Request:`) with no changes.

## Workflows

### Daily Summary Workflow

1. Derive the journal page name from today's date.
2. Fetch the journal page to check if the page exists.
   - **Exists:** read content, then add or update the `Summary` block (step 4).
   - **Does not exist:** create the page from scratch (step 3).
3. **Creating from scratch:** Create journal page with the Summary block included.
4. **Updating existing page:**
   - When fetching a page the output includes block UUIDs in the `blocks` array.
   - If a `Summary` block exists, update the block using the UUID to set the contents.
   - If no `Summary` block exists, find the UUID of the `[[Timesheet]]` block, then insert the block to add it as a child.

#### Summary block content

- One child bullet per client: `**Client** — H:MM`
- Under each client, one block per ticket (single multi-line block, not separate child blocks):
  ```
  Ticket, Task or Project Page Name — one-sentence past-tense summary.
  Ticket: https://github.com/org/repo/issues/NNN
  Pull Request: https://github.com/org/repo/pull/NNN (status)
  ```
  - Strip `[[ ]]` from the page name.
  - Omit `Ticket:` line if no associated issue.
  - Omit `Pull Request:` line if no associated PR.
  - Use actual newline characters within the block content string (not `\n` escape sequences).
- Final sibling bullet: `**Total time:** H:MM`

### Weekly Summary Workflow

Target page: the **Friday** of the week being summarised.

1. Identify the Friday journal page name.
2. For each day Monday–Friday, read that day's `Summary` block. If missing, fall back to reading the raw `[[Timesheet]]` block.
3. Aggregate by client, then by ticket. Merge duplicate tickets and sum time.
4. On the Friday page, add or update a `Weekly Summary` block as a **sibling** of `[[Timesheet]]` (top-level block): find the `[[Timesheet]]` block UUID, then run `~/.claude/skills/timesheet/scripts/insert-block "<uuid>" "<Weekly Summary content>" --sibling`.

#### Weekly Summary format

```
- Weekly Summary
  - **<Client>** — <total time for week>
    - Ticket, Task or Project Page Name — aggregated summary.
      Ticket: https://github.com/org/repo/issues/NNN
      Pull Request: https://github.com/org/repo/pull/NNN (status)
  - **Total time:** H:MM
```

## Monthly Summary Workflow

Target page: the **last working day** of the month.

1. Identify the last working day (Friday or last weekday) of the month.
2. For each week in the month, read the `Weekly Summary` block from the Friday page. If missing, fall back to each day's `Summary` block.
3. Aggregate by client, then by ticket. Merge duplicates and sum time.
4. On the last working day's page, add or update a `Monthly Summary` block as a **sibling** of `[[Timesheet]]`: find the `[[Timesheet]]` block UUID, then run `~/.claude/skills/timesheet/scripts/insert-block "<uuid>" "<Monthly Summary content>" --sibling`.

### Monthly Summary format

```
- Monthly Summary
  - **<Client>** — <total time for month>
    - Ticket, Task or Project Page Name — aggregated summary.
      Ticket: https://github.com/org/repo/issues/NNN
      Pull Request: https://github.com/org/repo/pull/NNN (status)
  - **Total time:** H:MM
```

