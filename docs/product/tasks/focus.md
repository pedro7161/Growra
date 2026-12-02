# Task timers and focus

- ID: GR-FOCUS
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: GR-TASK
- Related (optional): GR-JOURNEY, GR-REWARD
- Issues / PRs: #95

Timers are optional task tools, not passive progression. Timer lifecycle includes start, pause, reset, ready and finish. Personal completion checks ready state. Explicit task duration takes priority over enabled timer duration for reward scale. Every third finished timer task with an equipped companion brings a decoration find. Notifications and timer alerts must follow current notification plan, not the original MVP optional-feature wording.

Evidence: [taskTimer.ts](../../../src/utils/taskTimer.ts), [gameplay.ts](../../../src/utils/gameplay.ts), [notificationPlan.ts](../../../src/utils/notificationPlan.ts), [notification service](../../../src/services/notificationService.ts). Detailed timing and notification audit remains open.
