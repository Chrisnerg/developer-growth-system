# GitHub Copilot Agent Implementation Brief  
## Transform the Existing GitHub Project into a Colourful Developer Growth System

You are working on an **existing GitHub Project** named:

> **Developer Growth System**

Your job is to transform the existing project into a colourful, structured, motivating personal developer headquarters. It must support software projects, crash courses, skill refreshers, rebuild challenges, experiments, certifications, work-related growth, and career development.

The finished project must feel lively and visually organised. It must not be limited to a plain `Todo → In Progress → Done` board.

---

# 1. Non-Negotiable Safety Rules

Follow these rules before making any changes:

1. **Do not create another GitHub Project.**
2. **Do not create another repository.**
3. **Do not delete the existing project.**
4. **Do not archive, close, remove, or delete existing project items.**
5. **Do not delete existing fields until their data has been safely migrated.**
6. **Do not change the visibility of any repository or project.**
7. **Do not convert private project draft items into public repository issues without explicit approval.**
8. The existing `developer-growth-system` repository is public. Do not add confidential employer information, Tontrac code, customer information, internal stored procedures, credentials, infrastructure details, or proprietary architecture to public issues.
9. Keep new personal-development items as **project draft items by default**.
10. Only use repository issues when:
    - the repository is appropriate,
    - the content is safe to expose,
    - and the issue genuinely represents repository work.
11. Do not create duplicates.
12. Show all proposed commands before running them.
13. Use commands that work in **Windows PowerShell**. Do not rely on Bash-only syntax.
14. Prefer GitHub CLI and documented GitHub GraphQL functionality.
15. Do not use destructive workarounds when GitHub CLI or GraphQL cannot configure something.
16. When a requested view setting cannot be automated, preserve the project and provide exact manual GitHub UI steps.
17. Do not move any item to `🔥 Active` automatically.
18. Do not automatically archive completed items.
19. Do not automatically place every item into `This Week`.
20. Preserve all current task titles unless this specification explicitly asks for a new item.

Before changing anything, inspect the existing project and export its current structure and items to a local JSON backup file named:

```text
developer-growth-system-before-redesign.json
```

Report the backup path before continuing.

---

# 2. Project Identity

Confirm that the project is:

```text
Developer Growth System
```

Set the project description to:

```text
A colourful personal developer headquarters for managing cool builds, crash courses, skill refreshers, rebuild challenges, experiments, certifications, HaulSync portfolio development, work growth, and career progress.
```

Do not create a duplicate project.

---

# 3. Core Design Principle

The project must separate the following concepts:

1. **Activity Type** — what kind of developer activity this is.
2. **Status** — the execution state.
3. **Timeframe** — when it deserves attention.
4. **Focus Area** — the broad development area.
5. **Primary Technology** — the main technology involved.
6. **Challenge Level** — how difficult it is.
7. **Energy Required** — how much concentration it requires.
8. **Excitement Level** — how motivating or interesting it feels.
9. **Project** — which product, portfolio project, or practice area it belongs to.
10. **Certification** — which certification it supports.
11. **Outcome** — the visible result that must exist when complete.
12. **Target Date** — an actual deadline where appropriate.

The main project must use multiple saved views. Do not force every view to use the same columns.

---

# 4. Field Migration Strategy

Inspect the existing fields first.

The current project may contain fields such as:

- Status
- Stage
- Category
- Estimated Session
- Priority
- Target Date
- Weekly Outcome

Apply this migration safely:

## 4.1 Existing `Stage`

Rename:

```text
Stage
```

to:

```text
Timeframe
```

If a `Timeframe` field already exists, merge the values safely and do not create a duplicate field.

Map old values as follows:

| Old value | New value |
|---|---|
| Ideas | Someday |
| This Quarter | This Quarter |
| This Month | This Month |
| This Week | This Week |
| Today | Today |
| Doing | This Week |
| Done | This Month |

`Doing` and `Done` are execution states and must not remain Timeframe options after migration.

## 4.2 Existing `Category`

Rename:

```text
Category
```

to:

```text
Focus Area
```

Preserve all existing item assignments.

The Focus Area field is separate from Activity Type.

## 4.3 Existing `Weekly Outcome`

Rename:

```text
Weekly Outcome
```

to:

```text
Outcome
```

Preserve all existing values.

## 4.4 Existing `Estimated Session`

Rename:

```text
Estimated Session
```

to:

```text
Energy Required
```

Map values as follows:

| Existing value | Energy Required |
|---|---|
| 15 minutes | ⚡ Quick Win |
| 25 minutes | ⚡ Quick Win |
| 45 minutes | 🧠 Focus |
| 60 minutes | 🧠 Focus |
| 90 minutes | 🔥 Deep Work |
| Deep Work | 🔥 Deep Work |

## 4.5 Existing `Priority`

Keep the existing Priority field if present.

Use these options:

- Low
- Medium
- High

Use the closest available GitHub colours:

- Low — grey
- Medium — yellow
- High — red

## 4.6 Existing `Target Date`

Keep the existing date field.

Do not invent dates where no real deadline exists.

---

# 5. Required Fields and Exact Options

Create or update the following fields. Do not create duplicate fields.

---

## 5.1 Activity Type

Field type:

```text
Single select
```

Exact options:

| Option | Preferred colour | Purpose |
|---|---|---|
| 🚀 Cool Build | Pink or orange | Interesting applications and features being built |
| 🧠 Crash Course | Blue | Short structured introductions to a technology |
| 🔄 Refresher | Green | Revisiting an existing skill |
| 🔁 Rebuild Challenge | Purple | Rebuilding something in another technology |
| 🧪 Experiment | Yellow | Small proof of concept or curiosity investigation |
| ☁️ Certification | Blue | Certification study and exam preparation |
| 🏗 Portfolio Feature | Orange | A feature belonging to a serious portfolio project |
| 💼 Work Growth | Red or orange | Skills that improve professional performance |
| 🏆 Career Improvement | Pink or purple | CV, GitHub, portfolio, interviews, career planning |

Use the closest colour available in GitHub Projects.

---

## 5.2 Status

Use the existing GitHub Project Status field.

Replace the plain workflow with these exact options:

| Status | Preferred colour | Meaning |
|---|---|---|
| 💡 Idea | Purple | Interesting but not yet clearly planned |
| 🧭 Ready | Blue | Clearly defined and ready to start |
| 🔥 Active | Orange | Currently being worked on |
| 🧱 Blocked | Red | Cannot continue until something is resolved |
| 👀 Review | Yellow | Built or studied but requires review, testing, or improvement |
| ✅ Complete | Green | Finished and evidence exists |
| 🧊 Parked | Grey | Intentionally paused |

Migrate current Status values:

| Current value | New value |
|---|---|
| Todo | 🧭 Ready |
| In Progress | 🔥 Active |
| Done | ✅ Complete |

If an item is clearly an unscheduled idea rather than ready work, assign `💡 Idea` after inspecting its Timeframe and description.

Do not automatically put any item into `🔥 Active`.

---

## 5.3 Timeframe

Field type:

```text
Single select
```

Exact options:

| Option | Preferred colour |
|---|---|
| Someday | Grey |
| This Quarter | Purple |
| This Month | Blue |
| This Week | Yellow |
| Today | Red |

---

## 5.4 Focus Area

Field type:

```text
Single select
```

Preserve existing values and ensure these options exist:

- Work Skills
- React
- Backend
- AZ-900
- AWS Developer Associate
- HaulSync
- Curiosity
- Career
- General Programming
- System Design
- DevOps
- Databases

Use different available colours to make these badges visually distinct.

---

## 5.5 Primary Technology

Field type:

```text
Single select
```

Exact options:

| Option | Preferred colour |
|---|---|
| ⚛️ React | Blue |
| 🟢 Node.js | Green |
| 🐍 Python | Yellow |
| ☕ Java | Orange |
| 🔷 TypeScript | Blue |
| 🗄️ SQL Server | Purple |
| ☁️ Azure | Blue |
| 🟠 AWS | Orange |
| 🐳 Docker | Blue |
| 🔧 DevOps | Grey |
| 🤖 AI/ML | Pink |
| 🏛️ System Design | Purple |
| 🌐 General Web | Green |
| 🧩 Multiple Technologies | Grey |

A project field is not multi-select. Assign one main technology. Put secondary technologies in the item description or repository labels where appropriate.

---

## 5.6 Challenge Level

Field type:

```text
Single select
```

Exact options:

| Option | Preferred colour |
|---|---|
| 🟢 Comfortable | Green |
| 🟡 Stretch | Yellow |
| 🔴 Boss Fight | Red |

---

## 5.7 Energy Required

Field type:

```text
Single select
```

Exact options:

| Option | Preferred colour | Meaning |
|---|---|---|
| ⚡ Quick Win | Green | Approximately 15–25 minutes |
| 🧠 Focus | Blue | Approximately 45–60 minutes |
| 🔥 Deep Work | Orange | Approximately 90 minutes or more |

---

## 5.8 Excitement Level

Field type:

```text
Single select
```

Exact options:

| Option | Preferred colour |
|---|---|
| 🙂 Useful | Grey |
| 😄 Interesting | Blue |
| 🤩 Very Exciting | Pink |

---

## 5.9 Project

Field type:

```text
Single select
```

Exact options:

- HaulSync
- Developer Growth System
- Mini Projects
- Work Practice
- Future Project
- None

Use distinct colours.

---

## 5.10 Certification

Field type:

```text
Single select
```

Exact options:

- Microsoft AZ-900
- AWS Developer Associate
- Future Certification
- None

Preferred colours:

- Microsoft AZ-900 — blue
- AWS Developer Associate — orange
- Future Certification — purple
- None — grey

---

## 5.11 Outcome

Field type:

```text
Text
```

The Outcome must describe the visible result that will exist when the item is complete.

Good example:

```text
A working real-time truck progress component using WebSockets.
```

Bad example:

```text
Learn WebSockets.
```

---

## 5.12 Target Date

Field type:

```text
Date
```

Use only for actual deadlines or intended exam dates. Do not invent dates.

---

# 6. Required Saved Views

Create or rename views so that the project contains the following nine views.

If full view configuration cannot be completed through GitHub CLI or GraphQL, do not recreate the project. Complete the supported work and provide exact manual steps for the unsupported settings.

---

## View 1 — 🌌 Developer Universe

Purpose:

```text
The colourful main board showing every way I am growing as a developer.
```

Configuration:

- Layout: Board
- Columns: Activity Type
- Filter: Exclude `✅ Complete` by default
- Sort:
  1. Timeframe
  2. Priority
- Visible card fields:
  - Status
  - Timeframe
  - Focus Area
  - Primary Technology
  - Challenge Level
  - Energy Required
  - Excitement Level
  - Project

Exact columns:

1. 🚀 Cool Build
2. 🧠 Crash Course
3. 🔄 Refresher
4. 🔁 Rebuild Challenge
5. 🧪 Experiment
6. ☁️ Certification
7. 🏗 Portfolio Feature
8. 💼 Work Growth
9. 🏆 Career Improvement

This view answers:

```text
What kinds of interesting things am I doing to grow?
```

---

## View 2 — 🎯 Focus Deck

Purpose:

```text
The board used every day to decide what must be worked on now.
```

Configuration:

- Layout: Board
- Columns: Status
- Filter:
  - Timeframe is `Today` or `This Week`
  - Status is not `🧊 Parked`
- Sort:
  1. Priority
  2. Target Date
- Visible card fields:
  - Activity Type
  - Timeframe
  - Primary Technology
  - Challenge Level
  - Energy Required
  - Project

Expected columns:

1. 💡 Idea
2. 🧭 Ready
3. 🔥 Active
4. 🧱 Blocked
5. 👀 Review
6. ✅ Complete
7. 🧊 Parked

Do not place more than one item in `🔥 Active`.

---

## View 3 — 🚀 Cool Stuff Lab

Purpose:

```text
A dedicated place for exciting builds and technical experiments.
```

Configuration:

- Layout: Board
- Columns: Status
- Filter:
  - Activity Type is `🚀 Cool Build` or `🧪 Experiment`
  - Status is not `✅ Complete`, unless GitHub supports an easy completed toggle
- Visible card fields:
  - Activity Type
  - Primary Technology
  - Challenge Level
  - Energy Required
  - Excitement Level
  - Project
  - Timeframe

---

## View 4 — 🧠 Crash Course Academy

Purpose:

```text
A dedicated learning academy for crash courses and skill refreshers.
```

Configuration:

- Preferred layout: Board
- Filter:
  - Activity Type is `🧠 Crash Course` or `🔄 Refresher`
- Preferred columns: Primary Technology
- Show Status as a visible badge
- Sort by:
  1. Timeframe
  2. Status
- Visible card fields:
  - Activity Type
  - Status
  - Focus Area
  - Challenge Level
  - Energy Required
  - Excitement Level

If a board cannot use the required configuration, use a table grouped by Primary Technology.

---

## View 5 — 🔁 Rebuild Arena

Purpose:

```text
A dedicated place for rebuilding previously completed work in a different stack.
```

Configuration:

- Layout: Board
- Columns: Status
- Filter:
  - Activity Type equals `🔁 Rebuild Challenge`
- Group by Primary Technology if supported
- Visible card fields:
  - Primary Technology
  - Challenge Level
  - Energy Required
  - Excitement Level
  - Timeframe
  - Project

Every rebuild challenge must rebuild a small feature slice, not an entire application.

---

## View 6 — 🏗 HaulSync Command Centre

Purpose:

```text
A focused delivery board for the HaulSync portfolio project.
```

Configuration:

- Layout: Board
- Columns: Status
- Filter:
  - Project equals `HaulSync`
- Sort:
  1. Priority
  2. Target Date
- Visible card fields:
  - Activity Type
  - Timeframe
  - Focus Area
  - Primary Technology
  - Challenge Level
  - Energy Required
  - Outcome

---

## View 7 — ☁️ Certification Centre

Purpose:

```text
A dedicated command centre for AZ-900, AWS Developer Associate, and future certifications.
```

Configuration:

- Preferred layout: Board
- Filter:
  - Activity Type equals `☁️ Certification`
- Preferred columns: Certification
- Show Status as a badge
- Sort by:
  1. Timeframe
  2. Target Date
- Visible card fields:
  - Status
  - Focus Area
  - Energy Required
  - Challenge Level
  - Outcome

If board columns by Certification are unsupported, use a table grouped by Certification.

---

## View 8 — ⚡ Quick Wins

Purpose:

```text
A low-energy board that always gives me something useful to do.
```

Configuration:

- Layout: Board
- Columns: Status
- Filter:
  - Energy Required equals `⚡ Quick Win`
  - Status is not `✅ Complete`
  - Status is not `🧊 Parked`
- Visible card fields:
  - Activity Type
  - Timeframe
  - Primary Technology
  - Focus Area
  - Excitement Level

---

## View 9 — 🏆 Wins Gallery

Purpose:

```text
A visual history of completed work and evidence of progress.
```

Configuration:

- Layout: Board
- Columns: Activity Type
- Filter:
  - Status equals `✅ Complete`
- Visible card fields:
  - Primary Technology
  - Project
  - Certification
  - Challenge Level
  - Outcome
  - Target Date

This view must never be automatically archived.

---

# 7. Existing Item Classification

Inspect the existing project items and preserve them.

Apply the following field values to matching items.

Do not create duplicates when the item already exists.

---

## Complete the next Scrimba backend lesson

- Activity Type: 🧠 Crash Course
- Status: 🧭 Ready
- Timeframe: Today
- Focus Area: Backend
- Primary Technology: 🟢 Node.js
- Challenge Level: 🟢 Comfortable
- Energy Required: 🧠 Focus
- Excitement Level: 😄 Interesting
- Project: Developer Growth System
- Certification: None
- Priority: High
- Outcome: Complete the lesson, produce notes, rebuild the example, and identify one HaulSync application.

---

## Rebuild one React form from scratch

- Activity Type: 🔄 Refresher
- Status: 🧭 Ready
- Timeframe: This Week
- Focus Area: React
- Primary Technology: ⚛️ React
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 😄 Interesting
- Project: HaulSync
- Certification: None
- Priority: High
- Outcome: A functioning typed React form with controlled inputs, validation, submission, and clean component structure.

---

## Study one AZ-900 cloud concepts section

- Activity Type: ☁️ Certification
- Status: 🧭 Ready
- Timeframe: This Week
- Focus Area: AZ-900
- Primary Technology: ☁️ Azure
- Challenge Level: 🟢 Comfortable
- Energy Required: 🧠 Focus
- Excitement Level: 🙂 Useful
- Project: Developer Growth System
- Certification: Microsoft AZ-900
- Priority: High
- Outcome: Understand one AZ-900 topic well enough to explain it without notes.

---

## Answer 20 AZ-900 practice questions

- Activity Type: ☁️ Certification
- Status: 🧭 Ready
- Timeframe: This Week
- Focus Area: AZ-900
- Primary Technology: ☁️ Azure
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 🙂 Useful
- Project: Developer Growth System
- Certification: Microsoft AZ-900
- Priority: Medium
- Outcome: Complete 20 questions and understand every incorrect answer.

---

## Define the next small HaulSync feature

- Activity Type: 🏗 Portfolio Feature
- Status: 🧭 Ready
- Timeframe: This Week
- Focus Area: HaulSync
- Primary Technology: 🧩 Multiple Technologies
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 😄 Interesting
- Project: HaulSync
- Certification: None
- Priority: High
- Outcome: One clearly scoped HaulSync feature with a user story, acceptance criteria, implementation tasks, and explicit exclusions.

---

## Improve the HaulSync dashboard layout

- Activity Type: 🏗 Portfolio Feature
- Status: 💡 Idea
- Timeframe: This Month
- Focus Area: HaulSync
- Primary Technology: ⚛️ React
- Challenge Level: 🟡 Stretch
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: HaulSync
- Certification: None
- Priority: Medium
- Outcome: A professional enterprise-style operational dashboard suitable for portfolio screenshots.

---

## Add backend validation to HaulSync

- Activity Type: 🏗 Portfolio Feature
- Status: 💡 Idea
- Timeframe: This Month
- Focus Area: HaulSync
- Primary Technology: 🟢 Node.js
- Challenge Level: 🟡 Stretch
- Energy Required: 🔥 Deep Work
- Excitement Level: 😄 Interesting
- Project: HaulSync
- Certification: None
- Priority: High
- Outcome: One HaulSync endpoint with reliable validation, consistent errors, tests, and documentation.

---

## Practise one SQL stored procedure

- Activity Type: 🔄 Refresher
- Status: 💡 Idea
- Timeframe: This Month
- Focus Area: Databases
- Primary Technology: 🗄️ SQL Server
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 🙂 Useful
- Project: Work Practice
- Certification: None
- Priority: Medium
- Outcome: A working stored procedure with validation, error handling, transactions, and test cases.

---

## Choose one Friday curiosity experiment

- Activity Type: 🧪 Experiment
- Status: 💡 Idea
- Timeframe: Someday
- Focus Area: Curiosity
- Primary Technology: 🧩 Multiple Technologies
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 🤩 Very Exciting
- Project: Mini Projects
- Certification: None
- Priority: Low
- Outcome: One time-boxed proof of concept and a written decision on whether it deserves further work.

---

## Complete the weekly progress review

- Activity Type: 🏆 Career Improvement
- Status: 🧭 Ready
- Timeframe: This Week
- Focus Area: Career
- Primary Technology: 🌐 General Web
- Challenge Level: 🟢 Comfortable
- Energy Required: ⚡ Quick Win
- Excitement Level: 🙂 Useful
- Project: Developer Growth System
- Certification: None
- Priority: High
- Outcome: A completed weekly scorecard and a clear plan for the next week.

---

## Review one existing React component at work

- Activity Type: 💼 Work Growth
- Status: 💡 Idea
- Timeframe: Someday
- Focus Area: Work Skills
- Primary Technology: ⚛️ React
- Challenge Level: 🟡 Stretch
- Energy Required: ⚡ Quick Win
- Excitement Level: 😄 Interesting
- Project: Work Practice
- Certification: None
- Priority: Medium
- Outcome: A safe architecture note explaining one component, its data flow, permissions, states, and one possible improvement.

---

## Trace one request from frontend to database

- Activity Type: 💼 Work Growth
- Status: 💡 Idea
- Timeframe: Someday
- Focus Area: Work Skills
- Primary Technology: 🧩 Multiple Technologies
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 😄 Interesting
- Project: Work Practice
- Certification: None
- Priority: Medium
- Outcome: A clear diagram or note tracing one request from UI to database and back.

---

## Build a React Query data-fetching example

- Activity Type: 🔄 Refresher
- Status: 💡 Idea
- Timeframe: This Month
- Focus Area: React
- Primary Technology: ⚛️ React
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 😄 Interesting
- Project: HaulSync
- Certification: None
- Priority: Medium
- Outcome: A working example covering query keys, loading, errors, empty state, mutation, cache behaviour, and invalidation.

---

## Create the HaulSync database schema

- Activity Type: 🏗 Portfolio Feature
- Status: 💡 Idea
- Timeframe: This Month
- Focus Area: HaulSync
- Primary Technology: 🗄️ SQL Server
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: HaulSync
- Certification: None
- Priority: High
- Outcome: A documented ERD with entities, relationships, constraints, and initial migration scripts.

---

## Add role-based access control to HaulSync

- Activity Type: 🏗 Portfolio Feature
- Status: 💡 Idea
- Timeframe: This Quarter
- Focus Area: HaulSync
- Primary Technology: 🧩 Multiple Technologies
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: HaulSync
- Certification: None
- Priority: High
- Outcome: Frontend and backend permission enforcement for clearly defined HaulSync roles.

---

## Add automated testing to HaulSync

- Activity Type: 🏗 Portfolio Feature
- Status: 💡 Idea
- Timeframe: This Quarter
- Focus Area: HaulSync
- Primary Technology: 🧩 Multiple Technologies
- Challenge Level: 🟡 Stretch
- Energy Required: 🔥 Deep Work
- Excitement Level: 😄 Interesting
- Project: HaulSync
- Certification: None
- Priority: High
- Outcome: A repeatable test foundation covering business rules, APIs, components, validation, and permissions.

---

## Create a HaulSync architecture diagram

- Activity Type: 🏗 Portfolio Feature
- Status: 💡 Idea
- Timeframe: This Month
- Focus Area: System Design
- Primary Technology: 🏛️ System Design
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 😄 Interesting
- Project: HaulSync
- Certification: None
- Priority: Medium
- Outcome: A professional diagram showing the frontend, backend, database, authentication, files, notifications, audit logging, and deployment.

---

## Create a professional HaulSync README

- Activity Type: 🏆 Career Improvement
- Status: 💡 Idea
- Timeframe: This Quarter
- Focus Area: Career
- Primary Technology: 🌐 General Web
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 🙂 Useful
- Project: HaulSync
- Certification: None
- Priority: Medium
- Outcome: A portfolio-ready README with screenshots, architecture, setup, features, testing, deployment, roadmap, and technical decisions.

---

## Complete an AZ-900 full practice exam

- Activity Type: ☁️ Certification
- Status: 💡 Idea
- Timeframe: This Month
- Focus Area: AZ-900
- Primary Technology: ☁️ Azure
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🔥 Deep Work
- Excitement Level: 🙂 Useful
- Project: Developer Growth System
- Certification: Microsoft AZ-900
- Priority: High
- Outcome: A timed exam result with weak domains, reviewed mistakes, and a readiness decision.

---

## Plan the AWS Developer Associate roadmap

- Activity Type: ☁️ Certification
- Status: 🧊 Parked
- Timeframe: This Quarter
- Focus Area: AWS Developer Associate
- Primary Technology: 🟠 AWS
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🧠 Focus
- Excitement Level: 🤩 Very Exciting
- Project: Developer Growth System
- Certification: AWS Developer Associate
- Priority: Medium
- Outcome: A future study roadmap covering exam domains, resources, hands-on projects, practice exams, and estimated timing.

Do not move this item out of `🧊 Parked` until AZ-900 is completed or nearly completed.

---

# 8. Create the Dedicated Crash Course and Refresher Backlog

Create the following items only if they do not already exist.

Keep them as project draft items by default.

Use the naming convention exactly as shown.

---

## Python Crash Course Track

Create a parent draft item:

```text
🧠 Python Crash Course — 5 Session Track
```

Fields:

- Activity Type: 🧠 Crash Course
- Status: 💡 Idea
- Timeframe: This Quarter
- Focus Area: General Programming
- Primary Technology: 🐍 Python
- Challenge Level: 🟡 Stretch
- Energy Required: 🔥 Deep Work
- Excitement Level: 😄 Interesting
- Project: Mini Projects
- Certification: None
- Priority: Medium
- Outcome: Complete a five-session Python crash course and produce one small working API or command-line project.

Create these child or linked items:

1. `[Python Crash Course 1/5] Syntax, collections, and control flow`
2. `[Python Crash Course 2/5] Functions, modules, and packages`
3. `[Python Crash Course 3/5] Object-oriented Python`
4. `[Python Crash Course 4/5] Error handling, testing, and virtual environments`
5. `[Python Crash Course 5/5] Build a small FastAPI endpoint`

Use sub-issues only if they can remain private or the repository is suitable. Otherwise, keep them as draft items and link them from the parent description with a checklist.

---

## Java Refresher Track

Create a parent draft item:

```text
🔄 Java Refresher — 5 Session Track
```

Fields:

- Activity Type: 🔄 Refresher
- Status: 💡 Idea
- Timeframe: This Quarter
- Focus Area: General Programming
- Primary Technology: ☕ Java
- Challenge Level: 🟡 Stretch
- Energy Required: 🔥 Deep Work
- Excitement Level: 😄 Interesting
- Project: Mini Projects
- Certification: None
- Priority: Medium
- Outcome: Restore practical Java fluency and build one small tested API or console feature.

Create these child or linked items:

1. `[Java Refresher 1/5] Syntax, classes, and object-oriented design`
2. `[Java Refresher 2/5] Collections, generics, and streams`
3. `[Java Refresher 3/5] Exceptions, files, and clean error handling`
4. `[Java Refresher 4/5] Unit testing with JUnit`
5. `[Java Refresher 5/5] Build a small Spring Boot endpoint`

---

## React Refresher Track

Create a parent draft item:

```text
🔄 React Refresher — 6 Session Track
```

Fields:

- Activity Type: 🔄 Refresher
- Status: 🧭 Ready
- Timeframe: This Month
- Focus Area: React
- Primary Technology: ⚛️ React
- Challenge Level: 🟡 Stretch
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: HaulSync
- Certification: None
- Priority: High
- Outcome: Restore React fluency through six practical sessions applied to HaulSync.

Create these child or linked items:

1. `[React Refresher 1/6] State, props, and component composition`
2. `[React Refresher 2/6] Controlled forms and validation`
3. `[React Refresher 3/6] Effects, custom hooks, and async behaviour`
4. `[React Refresher 4/6] React Query loading, errors, mutations, and caching`
5. `[React Refresher 5/6] TypeScript component patterns`
6. `[React Refresher 6/6] Build one polished HaulSync feature`

---

## SQL Server Refresher Track

Create a parent draft item:

```text
🔄 SQL Server Refresher — 5 Session Track
```

Fields:

- Activity Type: 🔄 Refresher
- Status: 💡 Idea
- Timeframe: This Quarter
- Focus Area: Databases
- Primary Technology: 🗄️ SQL Server
- Challenge Level: 🟡 Stretch
- Energy Required: 🔥 Deep Work
- Excitement Level: 😄 Interesting
- Project: Work Practice
- Certification: None
- Priority: Medium
- Outcome: Refresh practical SQL Server skills through queries, procedures, transactions, indexing, and optimisation.

Create these child or linked items:

1. `[SQL Refresher 1/5] Joins, subqueries, CTEs, and window functions`
2. `[SQL Refresher 2/5] Stored procedures and parameter validation`
3. `[SQL Refresher 3/5] Transactions, TRY/CATCH, and error handling`
4. `[SQL Refresher 4/5] Indexing and execution plans`
5. `[SQL Refresher 5/5] Build and optimise one HaulSync reporting query`

---

# 9. Create the Rebuild Arena Backlog

Create these draft items only if they do not already exist.

Assign all of them:

- Activity Type: 🔁 Rebuild Challenge
- Status: 💡 Idea
- Timeframe: Someday
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: Mini Projects
- Priority: Medium

Items:

1. `Rebuild one Node.js API endpoint using Python and FastAPI`
   - Focus Area: Backend
   - Primary Technology: 🐍 Python
   - Outcome: Two working versions of the same endpoint with documented architectural and developer-experience differences.

2. `Rebuild an Express authentication flow using Spring Boot`
   - Focus Area: Backend
   - Primary Technology: ☕ Java
   - Outcome: A small authentication slice implemented in Spring Boot and compared with the original Express implementation.

3. `Rebuild one JavaScript component using strict TypeScript`
   - Focus Area: React
   - Primary Technology: 🔷 TypeScript
   - Challenge Level: 🟡 Stretch
   - Outcome: A strictly typed component with documented improvements in safety and maintainability.

4. `Rebuild a REST feature using GraphQL`
   - Focus Area: Backend
   - Primary Technology: 🟢 Node.js
   - Outcome: One small feature implemented through REST and GraphQL with a written comparison.

5. `Rebuild a polling feature using WebSockets`
   - Focus Area: System Design
   - Primary Technology: 🟢 Node.js
   - Outcome: A real-time version of a previously polling-based feature with documented trade-offs.

6. `Rebuild one Electron utility as a web application`
   - Focus Area: General Programming
   - Primary Technology: ⚛️ React
   - Outcome: One small Electron workflow recreated as a browser-based feature with a documented comparison.

Use this exact description template for every Rebuild Challenge:

```markdown
## Original implementation

Describe what was originally built and which stack was used.

## Target implementation

Describe which new stack will be used.

## Feature slice

Rebuild one small feature only. Do not rebuild an entire application.

## Concepts being compared

- Architecture
- Syntax
- Error handling
- Validation
- Testing
- Performance
- Security
- Developer experience

## Definition of done

- Both implementations work
- The feature scope stayed small
- Differences are documented
- Advantages and disadvantages are explained
- Code or evidence is committed
- A short conclusion states which implementation is preferred and why
```

---

# 10. Create the Cool Stuff Lab Backlog

Create these draft items only if they do not already exist.

---

## Build a real-time HaulSync progress dashboard with WebSockets

- Activity Type: 🚀 Cool Build
- Status: 💡 Idea
- Timeframe: This Quarter
- Focus Area: HaulSync
- Primary Technology: 🧩 Multiple Technologies
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: HaulSync
- Priority: High
- Outcome: A dashboard that receives live tonnage updates and recalculates order progress and estimated completion.

---

## Build a QR-code driver verification prototype

- Activity Type: 🚀 Cool Build
- Status: 💡 Idea
- Timeframe: Someday
- Focus Area: Curiosity
- Primary Technology: ⚛️ React
- Challenge Level: 🟡 Stretch
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: Mini Projects
- Priority: Medium
- Outcome: A working QR-code flow that retrieves and displays a mock driver verification record.

---

## Experiment with extracting document expiry dates using OCR

- Activity Type: 🧪 Experiment
- Status: 💡 Idea
- Timeframe: Someday
- Focus Area: Curiosity
- Primary Technology: 🤖 AI/ML
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: Mini Projects
- Priority: Medium
- Outcome: A proof of concept that extracts a date from a sample document and reports confidence and limitations.

---

## Build an interactive mine-site map prototype

- Activity Type: 🚀 Cool Build
- Status: 💡 Idea
- Timeframe: Someday
- Focus Area: Curiosity
- Primary Technology: ⚛️ React
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: Mini Projects
- Priority: Medium
- Outcome: An interactive map with mock checkpoints, routes, truck positions, and status indicators.

---

## Experiment with background jobs and notifications

- Activity Type: 🧪 Experiment
- Status: 💡 Idea
- Timeframe: Someday
- Focus Area: Backend
- Primary Technology: 🟢 Node.js
- Challenge Level: 🟡 Stretch
- Energy Required: 🧠 Focus
- Excitement Level: 😄 Interesting
- Project: Mini Projects
- Priority: Medium
- Outcome: A small background worker that schedules and sends a mock expiry notification.

---

## Experiment with offline-first data capture

- Activity Type: 🧪 Experiment
- Status: 💡 Idea
- Timeframe: Someday
- Focus Area: System Design
- Primary Technology: ⚛️ React
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: Mini Projects
- Priority: Medium
- Outcome: A proof of concept that saves an operation offline and synchronises it when connectivity returns.

---

## Build an event-driven audit timeline

- Activity Type: 🚀 Cool Build
- Status: 💡 Idea
- Timeframe: Someday
- Focus Area: System Design
- Primary Technology: 🧩 Multiple Technologies
- Challenge Level: 🔴 Boss Fight
- Energy Required: 🔥 Deep Work
- Excitement Level: 🤩 Very Exciting
- Project: HaulSync
- Priority: Medium
- Outcome: A visual timeline generated from mock domain events such as order created, driver added, tonnage captured, and order completed.

---

# 11. Certification Centre Structure

Keep AZ-900 as the current certification priority.

Create or verify these AZ-900 items:

1. `Study cloud concepts and the shared responsibility model`
2. `Study Azure architecture and core services`
3. `Study Azure management and governance`
4. `Answer 50 AZ-900 practice questions`
5. `Complete an AZ-900 full practice exam`
6. `Review weak AZ-900 domains`
7. `Schedule the AZ-900 exam`
8. `Pass the AZ-900 exam`
9. `Add AZ-900 to CV and LinkedIn`

All must use:

- Activity Type: ☁️ Certification
- Focus Area: AZ-900
- Primary Technology: ☁️ Azure
- Certification: Microsoft AZ-900
- Project: Developer Growth System

Use sensible Status, Timeframe, Energy Required, Challenge Level, Priority, and Outcome values.

Keep AWS Developer Associate work parked until AZ-900 is completed or nearly completed.

Create or verify these AWS roadmap items, but assign `🧊 Parked`:

1. `Review the AWS Developer Associate exam domains`
2. `Create the AWS hands-on project roadmap`
3. `Choose AWS Developer Associate study resources`
4. `Plan AWS practice exams and revision`
5. `Schedule the AWS Developer Associate exam`

All must use:

- Activity Type: ☁️ Certification
- Focus Area: AWS Developer Associate
- Primary Technology: 🟠 AWS
- Certification: AWS Developer Associate
- Timeframe: This Quarter
- Status: 🧊 Parked

Do not set exam dates automatically.

---

# 12. Card Description Templates

Where existing descriptions only contain placeholder text such as:

```text
Draft item created via GitHub CLI
```

replace the placeholder with a useful description.

Do not overwrite a meaningful existing description.

Use the appropriate template below.

---

## Cool Build Template

```markdown
## Vision

Describe the interesting result being built.

## Why this is exciting

Explain what makes this worth exploring.

## Smallest useful version

Define the smallest working version.

## Main tasks

- Task 1
- Task 2
- Task 3

## Technologies

- Primary technology
- Secondary technologies

## Definition of done

- A working demonstration exists
- Important limitations are documented
- Code or evidence is committed
- The next decision is recorded
```

---

## Crash Course Template

```markdown
## Learning outcome

Describe what must be understood or built.

## Sessions

- Session 1
- Session 2
- Session 3

## Required evidence

- Notes written in my own words
- A working code example
- At least five revision questions
- One practical application

## Definition of done

- The planned sessions are completed
- The example runs
- The topic can be explained without copying notes
- A next step is recorded
```

---

## Refresher Template

```markdown
## Skill being refreshed

Describe the skill and why it needs refreshing.

## Practical exercises

- Exercise 1
- Exercise 2
- Exercise 3

## Evidence

- Working code
- Notes on forgotten concepts
- A short self-test
- One improvement applied to a real or portfolio project

## Definition of done

- The exercises are completed
- The code works
- Weak areas are recorded
- A follow-up task exists where necessary
```

---

## Experiment Template

```markdown
## Question

What technical question is this experiment trying to answer?

## Time box

State the maximum time allowed.

## Proof of concept

Describe the smallest test that can answer the question.

## Findings

Record:

- What worked
- What failed
- Limitations
- Unexpected discoveries

## Decision

Choose one:

- Continue
- Add to a project backlog
- Park
- Discard

## Definition of done

- The experiment was time-boxed
- Evidence exists
- Findings are written
- A decision was made
```

---

## Portfolio Feature Template

```markdown
## Problem

Describe the user or operational problem.

## User story

As a specific user, I want a specific capability so that I receive a specific benefit.

## Acceptance criteria

- Criterion 1
- Criterion 2
- Criterion 3

## Frontend work

- Components
- Forms
- Queries
- Loading states
- Error states
- Permissions

## Backend work

- Endpoint or server action
- Validation
- Services
- Permissions
- Error handling

## Database work

- Tables
- Columns
- Relationships
- Queries or stored procedures

## Testing

- Unit tests
- Integration tests
- Component tests
- Business-rule tests

## Out of scope

State what will not be implemented.

## Definition of done

- Acceptance criteria pass
- Tests pass
- Errors are handled
- Documentation is updated
- Evidence is committed
```

---

## Work Growth Template

```markdown
## Skill or system being studied

Describe the work-related skill or flow.

## Safe scope

Do not include confidential code, credentials, customer data, proprietary stored procedures, or internal architecture in a public issue.

## Investigation steps

- Step 1
- Step 2
- Step 3

## Evidence

Create a private note, approved documentation, or safe generic diagram.

## Definition of done

- The flow can be explained
- Important questions are recorded
- No confidential information was exposed
- One practical improvement or follow-up was identified
```

---

## Certification Template

```markdown
## Exam objective

Name the exam domain or learning objective.

## Study actions

- Study the relevant material
- Write notes in my own words
- Answer practice questions
- Review incorrect answers

## Evidence

- Notes
- Practice score
- Weak topics
- Revision plan

## Definition of done

- The section is completed
- Incorrect answers are understood
- Weak areas are recorded
- Readiness is reassessed
```

---

# 13. Developer Growth System Rules Item

Create or update one project draft item named:

```text
Developer Growth System Rules
```

Use:

- Activity Type: 🏆 Career Improvement
- Status: 🧭 Ready
- Timeframe: This Month
- Focus Area: Career
- Primary Technology: 🌐 General Web
- Challenge Level: 🟢 Comfortable
- Energy Required: ⚡ Quick Win
- Excitement Level: 🙂 Useful
- Project: Developer Growth System
- Certification: None
- Priority: High
- Outcome: A clear operating manual that prevents the board from becoming chaotic or ignored.

Use this exact body:

```markdown
# Developer Growth System Rules

## Purpose

This project exists to keep programming growth organised, visible, practical, and exciting.

## Daily rules

- Choose tomorrow's first task before ending today
- Keep only one item in `🔥 Active`
- Start with at least 15 minutes
- Record the exact next action before stopping
- Do not watch a lesson without producing notes, code, questions, or another visible result
- Do not start a new course because the current course becomes difficult
- Personal project work during company time must follow company policy and approval
- Work downtime should prioritise work-related learning, codebase understanding, approved documentation, testing, or safe technical practice

## Low-energy rule

Every task may have three versions.

### Full version

Work for 60 to 90 focused minutes.

### Reduced version

Work for 25 minutes.

### Minimum version

Do one useful action:

- Complete 15 minutes of a lesson
- Write ten meaningful lines of code
- Answer five practice questions
- Fix one small issue
- Read one documentation section
- Create one meaningful commit
- Write the exact next implementation step

## Consistency rule

Never miss twice.

One missed session is acceptable.

Two consecutive unplanned missed sessions require completing the minimum version during the next available session.

## Work-in-progress limits

- Maximum one item in `🔥 Active`
- Maximum five main items in `This Week`
- Maximum two active Cool Builds
- Maximum one active Rebuild Challenge
- Maximum one active Crash Course track
- One curiosity experiment per week or every second week
- Keep at least one mostly free evening for recovery

## Course rules

- A crash course must produce code, notes, questions, or a mini-project
- A refresher must include practical exercises
- Do not collect courses without applying them
- Finish or intentionally park a learning track before starting another large track

## Rebuild rules

- Rebuild one feature slice, not an entire application
- Compare architecture, validation, errors, tests, performance, and developer experience
- Record which implementation is preferred and why

## Cool Stuff rules

- Time-box experiments
- Record findings
- Decide whether to continue, backlog, park, or discard
- Do not allow experiments to replace the main roadmap

## Definition of visible output

A visible output can be:

- A functioning component
- An API endpoint
- A database schema
- A stored procedure
- A test
- An architecture diagram
- A deployment
- A technical note
- A recorded demonstration
- A meaningful GitHub commit
- A completed practice exam with reviewed mistakes

## Weekly review

Every week:

- Review completed work
- Review unfinished work
- Record what was learned
- Identify procrastination causes
- Move completed evidence to `✅ Complete`
- Select no more than five main tasks for the next week
- Select Monday's first task
- Ensure only one item is `🔥 Active`

## Wins Gallery rule

Completed work must remain visible in the Wins Gallery.

Do not automatically archive completed items.
```

---

# 14. Workflow Automations

Configure these workflows only when GitHub Projects supports them safely.

1. Newly added project items:
   - Default Status: `💡 Idea`
   - Default Timeframe: `Someday`
   - Default Project: `None`
   - Default Certification: `None`

2. Closed repository issues:
   - Set Status to `✅ Complete`

3. Reopened repository issues:
   - Set Status to `🧭 Ready`

4. Do not automatically set:
   - `🔥 Active`
   - `Today`
   - `This Week`

5. Do not automatically:
   - archive completed items,
   - remove items,
   - delete items,
   - convert drafts into issues,
   - change repository visibility.

If these workflows cannot be configured through available tooling, provide exact manual instructions.

---

# 15. Initial Focus and Work-in-Progress Limits

After the redesign, organise the immediate workload as follows.

## Today

Only:

```text
Complete the next Scrimba backend lesson
```

Set:

- Status: 🧭 Ready
- Timeframe: Today

Do not automatically move it to `🔥 Active`.

## This Week

Use no more than these five main tasks:

1. Complete the next Scrimba backend lesson
2. Rebuild one React form from scratch
3. Study one AZ-900 cloud concepts section
4. Define the next small HaulSync feature
5. Complete the weekly progress review

Move `Answer 20 AZ-900 practice questions` to `This Month` if the weekly limit would otherwise exceed five main tasks.

## Active limits

At completion of the setup:

- Zero or one items may be `🔥 Active`
- No more than five main items may be `This Week`
- No more than two Cool Builds may be Active
- No more than one Rebuild Challenge may be Active
- No more than one Crash Course track may be Active

---

# 16. Visual Quality Requirements

The project must feel colourful and lively.

Use:

- emojis in field option names,
- different single-select colours,
- visible card badges,
- dedicated views,
- clear titles,
- meaningful outcomes,
- organised columns.

For each view, expose the most useful colourful fields on cards.

Do not overload every card with every field. Use the exact visible fields specified for each view.

Do not remove emojis from the specified field options or view names.

---

# 17. Final Verification

After completing the work, inspect the project and produce a report with these exact sections.

## Backup

Report:

- backup file path,
- project number,
- project URL.

## Completed automatically

List:

- fields created,
- fields renamed,
- values migrated,
- colours assigned,
- views created,
- views renamed,
- filters configured,
- items updated,
- new items created,
- descriptions improved,
- workflows configured.

## Existing data preserved

Report:

- number of original items preserved,
- number of original issues preserved,
- number of draft items preserved,
- number of duplicate items avoided.

## Requires manual configuration

For every unsupported setting, provide exact numbered GitHub UI steps.

Do not merely say that it must be done manually.

## Privacy review

Report:

- which items are public repository issues,
- which items remain private project drafts,
- whether any work-related item risks exposing confidential information.

Do not change visibility automatically.

## Field verification

List every field and all its options:

- Activity Type
- Status
- Timeframe
- Focus Area
- Primary Technology
- Challenge Level
- Energy Required
- Excitement Level
- Priority
- Project
- Certification
- Outcome
- Target Date

## View verification

For each view, report:

- name,
- layout,
- columns,
- filters,
- sorting,
- visible card fields.

Views:

1. 🌌 Developer Universe
2. 🎯 Focus Deck
3. 🚀 Cool Stuff Lab
4. 🧠 Crash Course Academy
5. 🔁 Rebuild Arena
6. 🏗 HaulSync Command Centre
7. ☁️ Certification Centre
8. ⚡ Quick Wins
9. 🏆 Wins Gallery

## Workload verification

Report:

- items assigned to Today,
- items assigned to This Week,
- number of items in `🔥 Active`,
- number of active Cool Builds,
- number of active Rebuild Challenges,
- number of active Crash Course tracks.

## Errors and limitations

List:

- failed commands,
- unavailable API operations,
- unsupported view settings,
- missing permissions,
- any item that could not be updated.

Do not claim success for anything that was not verified.

---

# 18. Final Success Criteria

The implementation is complete only when:

- the existing project is preserved,
- the project contains the required colourful fields,
- the plain three-column workflow has been replaced by the richer Status options,
- Activity Type is the main identity of the Developer Universe,
- dedicated Crash Course, Refresher, Rebuild, Cool Stuff, HaulSync, Certification, Quick Wins, and Wins views exist,
- existing tasks have been classified,
- the new learning tracks and idea backlogs exist without duplicates,
- placeholders have been replaced by meaningful descriptions,
- the immediate workload remains limited,
- confidential work information has not been exposed,
- unsupported actions have exact manual instructions,
- and every completed change has been verified.

Do not create a second Developer Growth System project.
