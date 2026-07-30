# Developer Growth System — Redesign Verification Report

Generated after executing `copilot-developer-growth-system-implementation.md` against the
existing project. No project or repository was created, deleted, archived, or made
public/private. No item was archived, closed, removed, or converted from draft to issue.

---

## Backup

| Item | Value |
|---|---|
| Backup file | `c:\personal\developer-growth-system\developer-growth-system-before-redesign.json` (38,631 bytes) |
| Post-change export | `c:\personal\developer-growth-system\developer-growth-system-after-redesign.json` |
| Project number | **2** |
| Project URL | https://github.com/users/Chrisnerg/projects/2 |
| Project visibility | Private (unchanged) |
| Items at backup time | 19 (10 repository issues, 9 draft items), 19 fields, 2 views |

The only other project on the account is `#1 Rock paper Scissors game`, which is closed and
unrelated. It was not touched. No second "Developer Growth System" project exists.

---

## Completed automatically

### Fields created (6)

| Field | Type | Options |
|---|---|---|
| Activity Type | Single select | 9 |
| Primary Technology | Single select | 14 |
| Challenge Level | Single select | 3 |
| Excitement Level | Single select | 3 |
| Project | Single select | 6 |
| Certification | Single select | 4 |

### Fields renamed (4)

| Before | After | Notes |
|---|---|---|
| `Stage` | `Timeframe` | Same field, no duplicate created |
| `Category` | `Focus Area` | Same field, all 7 original options kept by option ID |
| `Weekly Outcome` | `Outcome` | Text field, all 19 values untouched |
| `Estimated Session` | `Energy Required` | Two-phase migration, see below |

### Values migrated

Renames were done by **reusing option IDs**, so item assignments migrated with zero writes
and zero data loss (verified: 0 of 19 items lost a value).

| Field | Old value | New value | Method |
|---|---|---|---|
| Status | `Todo` | `🧭 Ready` | option ID reused |
| Status | `In Progress` | `🔥 Active` | option ID reused |
| Status | `Done` | `✅ Complete` | option ID reused |
| Timeframe | `Ideas` | `Someday` | option ID reused |
| Timeframe | `Doing` | — | option deleted; **0 items used it** (verified against backup) |
| Timeframe | `Done` | — | option deleted; **0 items used it** (verified against backup) |
| Energy Required | `15 minutes` | `⚡ Quick Win` | option ID reused |
| Energy Required | `45 minutes` | `🧠 Focus` | option ID reused |
| Energy Required | `90 minutes` | `🔥 Deep Work` | option ID reused |
| Energy Required | `25 minutes` | `⚡ Quick Win` | item values rewritten, then option deleted |
| Energy Required | `60 minutes` | `🧠 Focus` | item values rewritten, then option deleted |
| Energy Required | `Deep Work` | `🔥 Deep Work` | item values rewritten, then option deleted |

`25 minutes`, `60 minutes` and `Deep Work` collapse onto options that already existed, so they
could not be renamed 1:1. They were kept as temporary options while every item was reassigned,
and only deleted after an automated safety gate confirmed **0 items still referenced them**.
`Doing` and `Done` were removed from Timeframe as the brief requires.

### Colours assigned

All 8 GitHub colours are in use (`GRAY, BLUE, GREEN, YELLOW, ORANGE, RED, PINK, PURPLE`) — that
is the complete palette GitHub Projects offers. Where the brief asked for a colour that would
collide, the closest distinct colour was used:

- `🚀 Cool Build` → **PINK** (brief: "pink or orange"; orange is taken by `🏗 Portfolio Feature`)
- `💼 Work Growth` → **RED** (brief: "red or orange")
- `🏆 Career Improvement` → **PURPLE** (brief: "pink or purple"; pink is taken by `🚀 Cool Build`)
- Activity Type has 9 options and only 8 colours exist, so `PURPLE` is shared by
  `🔁 Rebuild Challenge` and `🏆 Career Improvement`. Primary Technology (14) and Focus Area (12)
  necessarily reuse colours for the same reason.

### Views created (7) and renamed (2)

All nine are Board layout. Names, layouts and filters were set through the API.

| # | Name | Action | Filter set |
|---|---|---|---|
| 1 | 🌌 Developer Universe | renamed from `View 1`, layout changed Table → Board | `-status:"✅ Complete"` |
| 2 | 🎯 Focus Deck | renamed from `View 2` | `timeframe:"Today","This Week" -status:"🧊 Parked"` |
| 3 | 🚀 Cool Stuff Lab | created | `activity-type:"🚀 Cool Build","🧪 Experiment" -status:"✅ Complete"` |
| 4 | 🧠 Crash Course Academy | created | `activity-type:"🧠 Crash Course","🔄 Refresher"` |
| 5 | 🔁 Rebuild Arena | created | `activity-type:"🔁 Rebuild Challenge"` |
| 6 | 🏗 HaulSync Command Centre | created | `project:"HaulSync"` |
| 7 | ☁️ Certification Centre | created | `activity-type:"☁️ Certification"` |
| 8 | ⚡ Quick Wins | created | `energy-required:"⚡ Quick Win" -status:"✅ Complete","🧊 Parked"` |
| 9 | 🏆 Wins Gallery | created | `status:"✅ Complete"` |

### Items updated

- **19** existing items classified with all 12 specified field values (240 field writes).
- **9** placeholder descriptions replaced (8 public repository issues + 1 draft item).
- Board column *order* needed no manual work: GitHub orders board columns by single-select
  option order, and every field's options were created in the exact order the brief lists.

### New items created (53)

| Source section | Count |
|---|---|
| §7 — `Choose one Friday curiosity experiment` (only §7 item that did not exist) | 1 |
| §8 — 4 track parents + 21 session children | 25 |
| §9 — Rebuild Arena backlog | 6 |
| §10 — Cool Stuff Lab backlog | 7 |
| §11 — AZ-900 (8 new; the 9th already existed) + AWS parked roadmap (5) | 13 |
| §13 — `Developer Growth System Rules` | 1 |

All 53 are **private project draft items**. None was created as a repository issue.

### Descriptions improved

- 8 public issues and 1 draft had the placeholder `Draft item created via GitHub CLI` replaced
  with the matching §12 template.
- The 10 items that already had meaningful descriptions were **not** overwritten.
- All 53 new items received a real description: the matching §12 template, the exact §9 Rebuild
  Challenge template, or (for track parents) the template plus a session checklist.

### Workflows configured

**None — the GitHub API provides no create or update mutation for project workflows.** Only
`deleteProjectV2Workflow` exists, and deleting was not appropriate. See *Requires manual
configuration* below.

---

## Existing data preserved

| Measure | Count |
|---|---|
| Original items preserved | **19 / 19** |
| Original repository issues preserved | **10 / 10** (still open, still issues) |
| Original draft items preserved | **9 / 9** (still drafts) |
| Original field values lost | **0** (every one of the 19 items retained Status, Timeframe, Focus Area, Energy Required, Priority and Outcome) |
| Duplicate items avoided | **19** brief-specified titles matched existing items and were updated in place instead of recreated. One of these (`Complete an AZ-900 full practice exam`) appears in both §7 and §11 and was created only once. Live duplicate-title count: **0**. |
| Fields deleted | **0** |
| Items archived / closed / deleted / converted | **0** |

Two §7-directed reclassifications changed an original value (this is what the brief asks for,
not data loss):

- `Practise one SQL stored procedure` — Focus Area `Work Skills` → `Databases`
- `Create a HaulSync architecture diagram` — Focus Area `HaulSync` → `System Design`
- `Plan the AWS Developer Associate roadmap` — Focus Area `Career` → `AWS Developer Associate`

---

## Requires manual configuration

The GitHub GraphQL API exposes only `name`, `layout` and `filter` for a project view.
`createProjectV2View` accepts **name and layout only**; `updateProjectV2View` accepts **name,
layout and filter only**. Board column field, sort and visible card fields are **read-only** on
`ProjectV2View` — there is no mutation for them. The steps below are therefore required.
Nothing was worked around destructively and the project was not recreated.

### A. Per-view column field, sort, and visible card fields

Do this once per view. The generic loop:

1. Open https://github.com/users/Chrisnerg/projects/2
2. Click the view's tab along the top (for example `🌌 Developer Universe`).
3. Click the **⌄ / ⋯** button on the active view tab to open the view menu.
4. Click **Column field** and pick the field named in the table below.
5. Click **Sort**, then **+ Add sort**, pick the first sort field; repeat **+ Add sort** for the
   second. Leave direction Ascending unless noted.
6. Click **Fields**. Tick exactly the fields listed in "Visible card fields" for that view and
   untick every other field.
7. Click **Save** on the view tab (or view menu → **Save changes**) so the configuration sticks
   for everyone, not just this browser session.

Per-view settings:

| View | Column field | Sort | Visible card fields |
|---|---|---|---|
| 1. 🌌 Developer Universe | Activity Type | 1. Timeframe 2. Priority | Status, Timeframe, Focus Area, Primary Technology, Challenge Level, Energy Required, Excitement Level, Project |
| 2. 🎯 Focus Deck | Status | 1. Priority 2. Target Date | Activity Type, Timeframe, Primary Technology, Challenge Level, Energy Required, Project |
| 3. 🚀 Cool Stuff Lab | Status | none specified | Activity Type, Primary Technology, Challenge Level, Energy Required, Excitement Level, Project, Timeframe |
| 4. 🧠 Crash Course Academy | Primary Technology | 1. Timeframe 2. Status | Activity Type, Status, Focus Area, Challenge Level, Energy Required, Excitement Level |
| 5. 🔁 Rebuild Arena | Status | none specified | Primary Technology, Challenge Level, Energy Required, Excitement Level, Timeframe, Project |
| 6. 🏗 HaulSync Command Centre | Status | 1. Priority 2. Target Date | Activity Type, Timeframe, Focus Area, Primary Technology, Challenge Level, Energy Required, Outcome |
| 7. ☁️ Certification Centre | Certification | 1. Timeframe 2. Target Date | Status, Focus Area, Energy Required, Challenge Level, Outcome |
| 8. ⚡ Quick Wins | Status | none specified | Activity Type, Timeframe, Primary Technology, Focus Area, Excitement Level |
| 9. 🏆 Wins Gallery | Activity Type | none specified | Primary Technology, Project, Certification, Challenge Level, Outcome, Target Date |

Views 4 and 7 satisfy the brief's "show Status as a badge" by including **Status** in the
visible card fields above.

### B. View 5 — group Rebuild Arena by Primary Technology

The brief says "group by Primary Technology if supported". Board layout uses **Slice by** for
this:

1. Open the `🔁 Rebuild Arena` view.
2. Open the view menu (**⌄ / ⋯**) and click **Slice by**.
3. Choose **Primary Technology**. A slice panel appears on the left, letting you filter the
   Status columns down to one technology at a time.
4. Click **Save**.

If your UI offers **Group** on a board layout, use that instead — it gives horizontal swimlanes
per technology while keeping Status as the columns.

### C. Fallbacks if a board keyed on Primary Technology or Certification is unusable

The brief permits a table fallback. For view 4 (`🧠 Crash Course Academy`):

1. Open the view, then the view menu (**⌄ / ⋯**).
2. Click **Layout** → **Table**.
3. Click **Group** → **Primary Technology**.
4. Click **Fields** and tick the visible fields from the table above.
5. Click **Save**.

For view 7 (`☁️ Certification Centre`), do the same but group by **Certification**.

### D. Confirm the view filters read correctly

The API stores a filter as an opaque string and does not validate it, so the nine filters above
could not be machine-verified. Multi-word field names are written hyphen-lowercase
(`activity-type:`, `energy-required:`), matching GitHub's own convention for its multi-word
field `Parent issue` → `parent-issue:`.

1. Open each view in turn.
2. Look at the filter bar at the top — the text is shown there and is editable.
3. Compare the item count against the expected count below. These were computed from live field
   values, so a mismatch means the filter string did not parse.

   | View | Expected items |
   |---|---|
   | 1. 🌌 Developer Universe | 72 (all — nothing is Complete yet) |
   | 2. 🎯 Focus Deck | 5 |
   | 3. 🚀 Cool Stuff Lab | 8 |
   | 4. 🧠 Crash Course Academy | 29 |
   | 5. 🔁 Rebuild Arena | 6 |
   | 6. 🏗 HaulSync Command Centre | 19 |
   | 7. ☁️ Certification Centre | 17 |
   | 8. ⚡ Quick Wins | 5 |
   | 9. 🏆 Wins Gallery | 0 (correct — nothing is complete yet) |

4. If a view shows all 72 items when it should show fewer, the qualifier name was not recognised.
   Click into the filter bar, delete the text, and retype it using autocomplete — GitHub will
   suggest the exact field name as you type. Then click **Save**.
5. Pay particular attention to view 6 (`🏗 HaulSync Command Centre`, filter `project:"HaulSync"`)
   — `project` is also a built-in search qualifier, so if it misbehaves, retype it with
   autocomplete. It should show **19** items.
6. Views 1 and 9 cannot be told apart from a broken filter yet, because no item is `✅ Complete`.
   Re-check them the first time you complete something: it must vanish from view 1 and appear in
   view 9.

### E. §14 workflow automations

There is **no `createProjectV2Workflow` or `updateProjectV2Workflow` mutation** in the GitHub
GraphQL API — only `deleteProjectV2Workflow`. All of §14 must be set in the UI. The project
currently has 6 built-in workflows, all enabled: `Item added to project`, `Item closed`,
`Auto-close issue`, `Auto-add sub-issues to project`, `Pull request linked to issue`,
`Pull request merged`. Their configured values are not exposed by the API and were not read.

**E1. Default Status for newly added items → `💡 Idea`**

1. Open https://github.com/users/Chrisnerg/projects/2
2. Click the **⋯** menu at the top right of the project (not the view menu).
3. Click **Workflows**. (Direct link: https://github.com/users/Chrisnerg/projects/2/workflows)
4. In the left list, click **Item added to project**.
5. Click **Edit**.
6. Under *When*, leave `item is added to the project`.
7. Under *Set value*, open the field picker and choose **Status**, then choose **💡 Idea**.
   It is very likely currently set to the option that used to be called `Todo` and is now
   `🧭 Ready` — change it.
8. Click **Save and turn on workflow**.

**E2. Closed repository issues → Status `✅ Complete`**

1. On the same Workflows page, click **Item closed**.
2. Click **Edit**.
3. Under *When*, ensure `Issue` and `Pull request` are selected as appropriate.
4. Under *Set value*, choose **Status** → **✅ Complete**.
5. Click **Save and turn on workflow**.

Note: this one may already be correct. The old `Done` option was renamed in place, so a workflow
pointing at that option ID now resolves to `✅ Complete`. Confirm it visually — do not assume.

**E3. Reopened repository issues → Status `🧭 Ready`**

1. On the Workflows page, look for **Item reopened**.
2. If present, click it, click **Edit**, set *Set value* → **Status** → **🧭 Ready**, then
   **Save and turn on workflow**.
3. This workflow was **not** returned by the API for this project, so it may not be available on
   a user-owned project. If it is absent, there is no supported way to automate it; reopened
   issues must be moved to `🧭 Ready` by hand during the weekly review.

**E4. Defaults for Timeframe / Project / Certification on newly added items**

The built-in `Item added to project` workflow sets **one** field value. It therefore cannot also
default `Timeframe` to `Someday`, `Project` to `None` and `Certification` to `None`. Options:

- Accept Status-only defaulting (recommended) and set the other three when triaging, or
- Build a GitHub Actions workflow that calls `updateProjectV2ItemFieldValue` on the
  `project_card`/`projects_v2_item` event to set all four. This needs a PAT with `project`
  scope stored as a repository secret.

**E5. Confirm nothing auto-archives (brief rules 18 and §6 view 9)**

1. On the Workflows page, find **Auto-archive items**.
2. Confirm the toggle is **off**. The API reported no enabled auto-archive workflow, so it should
   already be off. Do not turn it on — it would empty the 🏆 Wins Gallery over time.

---

## Privacy review

**Public repository issues (10)** — all in the public repo `Chrisnerg/developer-growth-system`.
These already existed as public issues before this work; none was newly exposed.

| # | Title |
|---|---|
| 1 | Complete an AZ-900 full practice exam |
| 2 | Plan the AWS Developer Associate roadmap |
| 3 | Complete the next Scrimba backend lesson |
| 4 | Rebuild one React form from scratch |
| 5 | Study one AZ-900 cloud concepts section |
| 6 | Answer 20 AZ-900 practice questions |
| 7 | Define the next small HaulSync feature |
| 8 | Improve the HaulSync dashboard layout |
| 9 | Add backend validation to HaulSync |
| 10 | Practise one SQL stored procedure |

**Private project drafts (62)** — the 9 original drafts plus all 53 new items. Nothing was
converted from draft to issue, and no repository or project visibility was changed.

**Confidentiality risk assessment**

- Both `💼 Work Growth` items (`Review one existing React component at work`,
  `Trace one request from frontend to database`) are **private draft items**. Their existing
  descriptions were already meaningful and were left untouched. Neither names an employer,
  system, schema, table, procedure, credential, customer or hostname.
- Descriptions written into the 8 public issues are generic §12 templates. The one that touches
  work-adjacent skills, `#10 Practise one SQL stored procedure`, received the neutral Refresher
  template and mentions no employer schema or procedure.
- `🔄 SQL Server Refresher — 5 Session Track` (private draft) carries an explicit note: practise
  against a personal or sample database only; do not copy employer schemas, stored procedures or
  data into the public repository.
- **Residual risk to watch:** issues #7, #8, #9 and #10 are public and about HaulSync/SQL work.
  HaulSync is a personal portfolio project, so that is fine, but if you later paste real
  Tontrac schema, stored-procedure bodies, connection details or customer data into any of these
  public issues, it becomes exposed. Keep work-specific detail in the private draft items.

No visibility was changed anywhere.

---

## Field verification

| Field | Type | Options |
|---|---|---|
| Activity Type | Single select | 🚀 Cool Build (pink), 🧠 Crash Course (blue), 🔄 Refresher (green), 🔁 Rebuild Challenge (purple), 🧪 Experiment (yellow), ☁️ Certification (blue), 🏗 Portfolio Feature (orange), 💼 Work Growth (red), 🏆 Career Improvement (purple) |
| Status | Single select | 💡 Idea (purple), 🧭 Ready (blue), 🔥 Active (orange), 🧱 Blocked (red), 👀 Review (yellow), ✅ Complete (green), 🧊 Parked (grey) |
| Timeframe | Single select | Someday (grey), This Quarter (purple), This Month (blue), This Week (yellow), Today (red) |
| Focus Area | Single select | Work Skills (red), React (blue), Backend (green), AZ-900 (purple), AWS Developer Associate (orange), HaulSync (pink), Curiosity (yellow), Career (grey), General Programming (green), System Design (purple), DevOps (orange), Databases (blue) |
| Primary Technology | Single select | ⚛️ React (blue), 🟢 Node.js (green), 🐍 Python (yellow), ☕ Java (orange), 🔷 TypeScript (blue), 🗄️ SQL Server (purple), ☁️ Azure (blue), 🟠 AWS (orange), 🐳 Docker (blue), 🔧 DevOps (grey), 🤖 AI/ML (pink), 🏛️ System Design (purple), 🌐 General Web (green), 🧩 Multiple Technologies (grey) |
| Challenge Level | Single select | 🟢 Comfortable (green), 🟡 Stretch (yellow), 🔴 Boss Fight (red) |
| Energy Required | Single select | ⚡ Quick Win (green), 🧠 Focus (blue), 🔥 Deep Work (orange) |
| Excitement Level | Single select | 🙂 Useful (grey), 😄 Interesting (blue), 🤩 Very Exciting (pink) |
| Priority | Single select | Low (grey), Medium (yellow), High (red) |
| Project | Single select | HaulSync (pink), Developer Growth System (blue), Mini Projects (green), Work Practice (orange), Future Project (purple), None (grey) |
| Certification | Single select | Microsoft AZ-900 (blue), AWS Developer Associate (orange), Future Certification (purple), None (grey) |
| Outcome | Text | — |
| Target Date | Date | — |

All 72 items have a value for all 12 specified fields. **0** items are missing any value.
**0** items have a Target Date — no deadline was invented.

Built-in GitHub fields also present and untouched: Title, Assignees, Labels, Linked pull
requests, Milestone, Repository, Reviewers, Parent issue, Sub-issues progress, Created, Updated,
Closed.

---

## View verification

Layout and filter were verified by reading them back from the API. **Columns, sorting and
visible card fields cannot be read from the API** and are listed as *pending manual* — they are
not claimed as done.

| # | Name | Layout | Filter (verified) | Columns | Sorting | Visible card fields |
|---|---|---|---|---|---|---|
| 1 | 🌌 Developer Universe | Board ✅ | `-status:"✅ Complete"` ✅ | Activity Type — pending manual | Timeframe, Priority — pending manual | 8 fields — pending manual |
| 2 | 🎯 Focus Deck | Board ✅ | `timeframe:"Today","This Week" -status:"🧊 Parked"` ✅ | Status — pending manual | Priority, Target Date — pending manual | 6 fields — pending manual |
| 3 | 🚀 Cool Stuff Lab | Board ✅ | `activity-type:"🚀 Cool Build","🧪 Experiment" -status:"✅ Complete"` ✅ | Status — pending manual | n/a | 7 fields — pending manual |
| 4 | 🧠 Crash Course Academy | Board ✅ | `activity-type:"🧠 Crash Course","🔄 Refresher"` ✅ | Primary Technology — pending manual | Timeframe, Status — pending manual | 6 fields — pending manual |
| 5 | 🔁 Rebuild Arena | Board ✅ | `activity-type:"🔁 Rebuild Challenge"` ✅ | Status — pending manual | n/a | 6 fields — pending manual |
| 6 | 🏗 HaulSync Command Centre | Board ✅ | `project:"HaulSync"` ✅ | Status — pending manual | Priority, Target Date — pending manual | 7 fields — pending manual |
| 7 | ☁️ Certification Centre | Board ✅ | `activity-type:"☁️ Certification"` ✅ | Certification — pending manual | Timeframe, Target Date — pending manual | 5 fields — pending manual |
| 8 | ⚡ Quick Wins | Board ✅ | `energy-required:"⚡ Quick Win" -status:"✅ Complete","🧊 Parked"` ✅ | Status — pending manual | n/a | 5 fields — pending manual |
| 9 | 🏆 Wins Gallery | Board ✅ | `status:"✅ Complete"` ✅ | Activity Type — pending manual | n/a | 6 fields — pending manual |

Board column *order* will already match the brief, because GitHub orders board columns by
single-select option order and every field's options were created in the brief's exact order.

---

## Workload verification

| Measure | Count | Limit | Pass |
|---|---|---|---|
| Items in `Today` | **1** | 1 | ✅ |
| Items in `This Week` | **4** | 5 | ✅ |
| Items in `🔥 Active` | **0** | 0 or 1 | ✅ |
| Active Cool Builds | **0** | ≤ 2 | ✅ |
| Active Rebuild Challenges | **0** | ≤ 1 | ✅ |
| Active Crash Course tracks | **0** | ≤ 1 | ✅ |

**Today (1)** — `Complete the next Scrimba backend lesson` (`🧭 Ready`). Not moved to `🔥 Active`.

**This Week (4)** — `Rebuild one React form from scratch`, `Study one AZ-900 cloud concepts
section`, `Define the next small HaulSync feature`, `Complete the weekly progress review`.

Together with the `Today` item these are exactly the five main tasks §15 lists.
`Answer 20 AZ-900 practice questions` was moved to `This Month` as §15 directs, because leaving
it in `This Week` would have made six main tasks.

Status distribution: `💡 Idea` 56, `🧭 Ready` 10, `🧊 Parked` 6, everything else 0.
All 6 parked items are AWS Developer Associate work, as required.

---

## Errors and limitations

**Failed commands:** none. 750+ GraphQL mutations and 8 `gh issue edit` calls all returned
success; the scripted runs reported `failures: 0` throughout.

**Unavailable API operations**

1. `createProjectV2View` accepts only `projectId`, `name`, `layout`. `updateProjectV2View`
   accepts only `viewId`, `name`, `layout`, `filter`. Board column field, sort order and visible
   card fields are read-only fields on `ProjectV2View` with no corresponding mutation.
2. No `createProjectV2Workflow` or `updateProjectV2Workflow` mutation exists. Only
   `deleteProjectV2Workflow` is available, and deletion was not appropriate. All of §14 is
   manual.
3. Workflow *configuration* (which field and value a built-in workflow sets) is not exposed for
   reading, so the current defaults could not be inspected or reported.

**Unsupported / unverifiable settings**

4. View filter strings are stored opaquely and are not validated by the API, so the nine filters
   could not be machine-verified as parseable. They are written using GitHub's hyphen-lowercase
   convention for multi-word field names. Manual step **D** above covers confirming them.
5. Board layout has no "group by" in the API sense; §6 view 5's "group by Primary Technology" is
   met with **Slice by** (manual step **B**).

**Missing permissions:** none. The active `gh` account `Chrisnerg` holds `project`, `repo`,
`workflow`, `read:org`, `gist` scopes, which covered everything attempted.

**Items that could not be updated:** none. All 72 items carry all 12 specified field values.

**Judgement calls made, flagged rather than hidden**

6. `Answer 20 AZ-900 practice questions` is `This Month`, not the `This Week` in §7 — §15
   explicitly directs this move to keep the weekly limit at five main tasks.
7. §12 supplies no template for `🏆 Career Improvement`, and one placeholder item
   (`Complete the weekly progress review`) is that Activity Type. It received a purpose-built
   description covering review steps, board hygiene, evidence and definition of done, rather
   than a mismatched template.
8. §8 session items are **linked draft items with a parent checklist**, not GitHub sub-issues.
   §8 permits this, and it keeps every session private instead of publishing 21 new public
   issues to `Chrisnerg/developer-growth-system`.
9. §9 and §10 do not state a Certification value; those 13 items were set to `None`, matching
   the §14 default.
10. §11 field values for Status, Timeframe, Energy Required, Challenge Level, Priority and
    Outcome were chosen ("use sensible values" per the brief). No AZ-900 or AWS item is
    `🔥 Active`, and every AWS item is `🧊 Parked`.
