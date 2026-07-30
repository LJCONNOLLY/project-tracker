# Submission Pipeline — conventions for future sessions

This is a static, offline, no-build tracker for academic writing submissions.
`projects.json` is the single source of truth; everything else is generated
or reads from it at runtime. Preserve that shape — do not introduce a bundler,
npm dependency, or CDN reference; the whole point is that it opens by
double-clicking `index.html` with no server and no internet.

## Data model (`projects.json`)

Top level:
- `source_updated`, `extracted_from` — provenance.
- `fall_crunch_note` — a global heads-up paragraph shown on `open-questions.html`.
- `month_strip_range` — `[start, end]` as `"YYYY-MM"`, controls the index page's
  month-at-a-glance strip.
- `projects` — array of project objects.

Per project:
- `id` — slug, used in URLs (`project.html?id=<id>`) and in `overlap_with`.
- `commitment_status` — one of `accepted`, `proposing`, `self_imposed_target`,
  `awaiting_confirmation`. This is the venue relationship, deliberately kept
  separate from urgency. Do not add a "due now" status — urgency is always
  computed from `next_deadline` against the current date, never stored.
- `deadline_type` — `hard_external`, `self_imposed`, or `null` if unconfirmed.
  Rendered with both an icon/label and a border-style difference (solid vs.
  dashed), never color alone.
- `next_deadline` — `"YYYY-MM-DD"`, `"YYYY-MM"` (resolves to last day of that
  month for sorting), or `null`.
- `next_deadline_label` — the human-readable string actually displayed
  (e.g. `"31 Jul 2026"`, `"To confirm"`).
- `conditional_chain` — array of `{label, date, note}` for speculative
  downstream dates (e.g. "if accepted, full paper due..."). Rendered in a
  visually distinct dashed/hatched box so speculative work never reads as
  committed.
- `overlap_with` — array of other project `id`s (kept bidirectional by hand).
- `open_questions` — array of strings; aggregated on `open-questions.html`.

When adding a new project, fill every field even if `null` — the render code
does not check for missing keys, only falsy values.

## Regeneration

`build.py` reads `projects.json` and writes `data.js`
(`window.TRACKER_DATA = {...}`). Run `python3 build.py` after any edit to
`projects.json`. `data.js` is generated — never hand-edit it, changes will be
overwritten on the next build.

`index.html`, `project.html`, and `open-questions.html` do not need
regeneration themselves; they contain the rendering logic and read
`data.js` at page-load time. Only `data.js` goes stale when the data changes.

## Why fetch() isn't used for the data

`data.js` is loaded via a plain `<script src="data.js">` tag, not
`fetch('projects.json')`. Chrome (and other browsers) block `fetch`/XHR
against `file://` URLs by default (CORS), which would break opening this
site by double-clicking `index.html` from the filesystem. A `<script>` tag
has no such restriction. Keep this pattern for any future data additions.

## Design rules to preserve

- Next action is always the most prominent text for a project — bold, above
  the fold on the index hero and at the top of the detail page — never buried
  in a paragraph.
- Hard external vs. self-imposed deadlines are distinguished by both a
  text/icon label and a border style, never by color alone.
- Speculative/conditional dates are visually separated (dashed border,
  hatched background, explicit "if this project moves forward" framing) from
  confirmed dates.
- Commitment status and deadline urgency stay as two separate fields/badges,
  never collapsed back into one "status" column — that collapse was the
  original problem with the source Word doc.
