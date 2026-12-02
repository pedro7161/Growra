# Work scheduling

- ID: GR-WORK
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: None
- Related (optional): GR-REWARD, GR-GROUP, GR-UI
- Issues / PRs: #95; PR #66, #67

Personal Work is free and local. Day/week views, remembered selection, time-ordered items, name, optional description/color, start/end; overnight shifts belong to start day. Repeat none, daily, weekly with weekdays, every X days/weeks, monthly; ends never, count or date. Exceptions replace or skip one occurrence; following edits split the pattern, ending old rule before the chosen day. Completion belongs to occurrence date, allowed from start until end of next day. Reward and activity counters use actual confirmation day; Work never qualifies for overdue perks. Companion encouragement during shifts. Personal uses separate recurrence model. Dashboard Work is optional; calendar merging later superseded by group picker.

Original [work design §§1–9](../../superpowers/specs/2026-10-28-work-schedule-design.md) retains exact design, builder calls and later ideas. [workSchedule.ts](../../../src/utils/workSchedule.ts) implements occurrences and exceptions; [gameplay.ts](../../../src/utils/gameplay.ts) implements completion.
