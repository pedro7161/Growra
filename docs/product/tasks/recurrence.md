# Personal recurrence and calendar days

- ID: GR-RECUR
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: None
- Related (optional): GR-WORK, GR-TASK
- Issues / PRs: #95

ONCE, DAILY, WEEKLY. Daily and weekly tasks become available at local midnight 1 or 7 calendar days after completion, respectively. Pending tasks remain pending; completed recurring tasks reset when due, including timer reset. Once tasks do not reset. This applies to Personal and List groups. Calendar arithmetic uses Date.setDate and local start-of-day; a DST day may be 23 or 25 hours. Calendar day difference rounds the difference between local midnights. No fixed 24-hour scheduling assumption.

Source and exact semantics: [taskSchedule.ts](../../../src/utils/taskSchedule.ts). Work repeat rules are a separate model (GR-WORK).
