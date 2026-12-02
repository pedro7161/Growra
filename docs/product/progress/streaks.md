# Streaks and consistency

- ID: GR-STREAK
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: GR-RECUR
- Related (optional): GR-C-NOVA, GR-JOURNEY
- Issues / PRs: #95

Streak starts at level 1 / 5% on first completion. Same local day does not increment; adjacent active day increases level up to 20 (+100% base streak bonus). One or two missed days subtract their count, floor 1; three or more reset to 1. Streak is not Journey continuity; missed days do not remove tiles. Nova's additional bonus is defined in GR-C-NOVA. Weekly goals and milestone behavior are later additions; consult their implementation before changing them.

Sources: [gameplay.ts](../../../src/utils/gameplay.ts), [weeklyGoal.ts](../../../src/utils/weeklyGoal.ts), [streakMilestones.ts](../../../src/utils/streakMilestones.ts), [MVP §5.2](../../../Documents/PROJECT_SPEC.md).
