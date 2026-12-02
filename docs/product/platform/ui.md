# UI, accessibility and localization

- ID: GR-UI
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: None
- Related (optional): GR-TASK, GR-GROUP, GR-WORK
- Issues / PRs: #95

Android-first mobile layout; Home/Dashboard, Tasks, Journey, Companions and Settings; calendar, room and Work/group screens follow feature specs. Optional tools must not crowd users who do not use them. Tutorial can be skipped, stored completion prevents replay; during onboarding Tasks opens Personal. Theme and language choices persist; use appCopy.ts, appTheme.ts and languages.ts rather than assuming original en/pt-only list (additional locale files exist). Preserve 360px layout, legibility, touch targets, navigation, contrast and real device verification for UI changes; no new accessibility approvals implied.

Sources: [MVP §§6–9](../../../Documents/PROJECT_SPEC.md), [appCopy.ts](../../../src/constants/appCopy.ts), [appTheme.ts](../../../src/constants/appTheme.ts), [languages.ts](../../../src/constants/languages.ts), [colorContrast.ts](../../../src/utils/colorContrast.ts), [agent workflow](../../agent-orchestration.md).
