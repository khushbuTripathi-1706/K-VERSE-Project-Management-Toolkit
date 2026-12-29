# Project Schedule and Gantt Chart

> K-VERSE Project Management Toolkit | Reusable template

**Purpose:** Plan work, dependencies and milestones.

**Project:** [Name]  
**Owner:** [Name]  
**Last updated:** [YYYY-MM-DD]

## Schedule baseline
| Task ID | WBS ID | Task | Owner | Planned start | Planned finish | Duration | Predecessor | Status |
|---|---|---|---|---|---|---|---|---|
| T01 | [ID] | [Task] | [Owner] | [Date] | [Date] | [Days] | None | Not started |
| T02 | [ID] | [Task] | [Owner] | [Date] | [Date] | [Days] | T01 | Not started |

## Editable Gantt example
The dates below are illustrative; replace them with your schedule.
```mermaid
gantt
    title Example Project Schedule
    dateFormat YYYY-MM-DD
    section Planning
    Define requirements :a1, 2027-01-04, 5d
    section Execution
    Build deliverable :a2, after a1, 10d
    section Review
    Validate deliverable :a3, after a2, 3d
    Acceptance :milestone, after a3, 0d
```

## Milestones and deviations
| Milestone | Baseline date | Forecast date | Actual date | Action |
|---|---|---|---|---|
| [Milestone] | [Date] | [Date] | [Date or pending] | [Action] |

Review critical dependencies and resource capacity before baselining dates.

---

**Usage:** Duplicate this file, replace bracketed placeholders, and review it with the relevant stakeholders.
