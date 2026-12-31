<div align="center">

<h1>create-workbench</h1>

<p><strong>An AI agent skill:</strong> the agent generates, validates and modifies an interactive personal workbench homepage, accompanied by a single-file template in a warm, clean style.</p>

<p><a href="README.zh-CN.md">简体中文</a> | <strong>English</strong></p>

</div>

## Table of contents

- [Introduction](#introduction)
- [What it can do](#what-it-can-do)
- [Features](#features)
- [Directory structure](#directory-structure)
- [Usage](#usage)
- [Design philosophy](#design-philosophy)
- [License](#license)

---

## Introduction

`create-workbench` is a skill for AI agents. When a user wants an interactive personal workbench homepage — a kanban board, a record-keeping tool, a small app that needs external data and scheduled tasks — the agent follows this skill's trigger conditions, hard constraints and design specs to generate, validate or modify the corresponding homepage file in the user's personal space, then honestly reports which capabilities remain unverified.

The repository provides two parts: the skill itself and a ready-to-use minimal template. The template is not decorative reference material — when creating a new workbench, the agent reads the template first and starts from its block structure, changing only the title, business fields and context source, never rearranging the structure. In addition, `create-workbench/references/` provides advanced reference material for a multi-department workbench (department cards + task kanban + overview stats): the reference doc `multi-department.md` and the finished example `department-workbench.html`. For complex requirements, read the reference first, then start from the example's block structure.

---

## What it can do

| Scenario | Form | Description |
|---|---|---|
| ⏰ Check-in / reminders | Scheduled tasks | Create scheduled tasks via `schedule`: either agent tasks run on a schedule, or reminders (e.g. "log today's page count at 20:00 daily"), created by a user click and confirmed by the host; tasks run server-side |
| 🗂️ Multi-department board | Department cards + task kanban + overview stats | Advanced reference mode: department cards, tasks flowing across to-do / doing / done columns, department filtering and overdue marking, and an overview showing department count, total tasks, completion rate and overdue count; see `references/multi-department.md` |
| 📝 Record-keeping tool | Minimal template | The starting form built into the minimal template: record-list add/remove (`load` / `save` persistence, up to 64 KiB per save), an agent analysis area (run / poll every 2 seconds / stop / 5-minute timeout), and a status bar (ok / error / conflict) |

---

## Features

| Feature | Description |
|---|---|
| 🛠️ **Generate, validate, modify** | Covers the full homepage lifecycle — start from the template when creating, read back and check key interactions after a single write, and preserve existing functionality, record structures and user edits when modifying |
| 🔌 **Host interface abstraction** | The page interacts with the outside world through the host-injected `window.suiseek` — `agent` (run agent tasks), `load` / `save` (data persistence), `connector` (read-only connectors), `schedule` (scheduled tasks) |
| 📡 **Connector support** | Read-only connectors (github_repos, github_issues, drive_list, calendar_list, gmail_search), requested only after the user actively clicks and confirmed per-invocation by the host; tokens and passwords are never touched |
| ⏱️ **Polling timeout rule** | Agent tasks are polled every 2 seconds, waiting at most 5 minutes; on timeout polling stops but the task id is kept, the stop call remains available, and nothing is auto-cleared or auto-retried |
| 🧬 **Data migration rules** | When the structure evolves, read the old shape first and write the new one after; missing fields get default values, unknown legacy fields are kept as-is, and users are never asked to wipe their data |
| 🛡️ **Approval and security** | The page depends on no external links, network, popups or local storage; external text is always injected via `textContent`; no fabricated "connected", "executed", "saved" states or fake business data; on save conflicts the user is asked to refresh instead of being overwritten |
| 📄 **Single-file output** | Inline CSS and vanilla JavaScript, output as a single UTF-8 HTML file (up to 200000 bytes), operable on both phone and wide screens |

---

## Directory structure

```text
opensource/
├── LICENSE                          # MIT license
├── README.md
└── create-workbench/
    ├── SKILL.md                     # the skill itself
    ├── workbench-template.html      # warm, clean single-file template
    └── references/
        ├── multi-department.md      # multi-department reference doc
        └── department-workbench.html # finished multi-department example
```

### What SKILL.md contains

- Trigger conditions and hard constraints (read/write only this round's designated files, single-file output, read-back verification)
- Host runtime interface `window.suiseek`: `agent.run` / `agent.status` / `agent.stop` / `agent.list`, `load` / `save`, `connector`, `schedule`
- Connector list, parameters and example return structures (rendering must be fault-tolerant)
- Polling timeout rules and data migration rules
- Design specs (warm clean style: colors, cards, spacing, fonts, responsive layout, empty states, error feedback)
- Minimal template skeleton: HTML structure, CSS variables (the only thing to change when re-theming), JS block layout

### The minimal template

`create-workbench/workbench-template.html` is a ready-to-use single-file template with: record list (`load` / `save` persistence), agent analysis area (run / poll every 2 seconds / stop / 5-minute timeout / recovery after permission denial), and status bar (ok / error / conflict). No external links, no localStorage, all external text injected via `textContent`; each block carries a "for the model" comment.

### Advanced reference

`create-workbench/references/` is the advanced reference material for a multi-department workbench: `multi-department.md` explains when to use the multi-department mode (department cards + task kanban + overview stats), the data structures (depts / tasks / analysis), how per-department agent analysis is invoked, the filter and overdue rules, the boundaries of simulating multiple departments as one person, and the steps to adapt the example's names and fields; `department-workbench.html` is the matching finished example. For complex requirements, read the reference first, then start from its block structure.

---

## Usage

1. **Drop it into your skills directory**: put the `create-workbench/` directory into your agent's skills directory.

2. **Host injects the interface**: the host must inject the `window.suiseek` interface into the page; see the "Runtime interface" section of `create-workbench/SKILL.md` for each interface's behavior, parameters and error conventions.

   ```js
   window.suiseek = {
     load,      // read this workbench's server-side JSON (null on first use)
     save,      // save the whole JSON (up to 64 KiB)
     agent,     // agent.run / agent.status / agent.stop / agent.list
     connector, // read-only connectors
     schedule,  // scheduled tasks
   };
   ```

3. **Switching hosts**: only rename the interface (point `window.suiseek` at the object the new host injects); the design specs and template structure can be reused as-is.

---

## Design philosophy

> [!NOTE]
> **Warm and clean**: default warm palette (warm background, warm-brown text, warm-orange accent), each functional block is an independent card, and the single-column centered layout adapts naturally to both phone and wide screens. To re-theme, change only the `:root` CSS variables and all other styles follow automatically.

> [!NOTE]
> **Single file**: one workbench is one standalone HTML file with all styles and scripts inlined, depending on no external links, network, local storage or other files — easy to publish, roll back, and keep read/write isolated within a personal space.

> [!NOTE]
> **Approval and security**: all user-visible states go through a unified status bar; agent tasks, connector calls, and scheduled-task creation/changes must all be triggered by a user click and confirmed by the host; persistence checks size first and defers to the user on conflicts; at the template level external text is injected via `textContent` to avoid injection risks.

---

## License

MIT, see [LICENSE](LICENSE).
