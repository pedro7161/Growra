# Personal tasks and habits

- ID: GR-TASK
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: GR-RECUR
- Related (optional): GR-FOCUS, GR-REWARD, GR-GROUP
- Issues / PRs: #95

Predefined and custom tasks, descriptions, priorities LOW/MEDIUM/HIGH, calendar colors, detail edit/delete, quick add, search/filter, manual completion. Habits use recurring tasks; do not introduce a separate habit entity. Personal tasks can have optional durationMinutes for rewards only; it does not change order or lock completion. Pending tasks whose due date has arrived can be completed; timer-enabled tasks require ready state. Repeated completion calls must not pay twice. Tutorial opens Personal directly.

Sources: [MVP §5.1](../../../Documents/PROJECT_SPEC.md), [work design §4, §8](../../superpowers/specs/2026-10-28-work-schedule-design.md), [gameplay](../../../src/utils/gameplay.ts), [task factory](../../../src/utils/taskFactory.ts).
