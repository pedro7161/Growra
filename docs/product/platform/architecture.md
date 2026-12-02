# Application architecture

- ID: GR-ARCH
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: None
- Related (optional): GR-SAVE, GR-UI
- Issues / PRs: #95

Expo 54 / React Native 0.81 / TypeScript, Expo Router root rendering src/App.tsx, AsyncStorage. Strict typed, modular utility/service/UI boundaries; avoid unnecessary abstraction and defensive checks except actual external input validation. Root README is the runnable code map. Existing orchestration constraints, development checks and owner release authorization remain binding. No code, tooling or CI changes in this migration.

Sources: [root README](../../../README.md), [MVP §§3,10,11](../../../Documents/PROJECT_SPEC.md), [agent workflow](../../agent-orchestration.md).
