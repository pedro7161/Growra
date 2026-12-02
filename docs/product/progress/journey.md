# Journey, camps and regions

- ID: GR-JOURNEY
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: None
- Related (optional): GR-DECOR, GR-FOCUS, GR-STREAK
- Issues / PRs: #95

One tile per active day, never removed by inactivity. Derived from day records; 7 tiles per camp, 4 camps per region (28 active days), 8 regions then next season. 3 camp decoration spots. Features: lantern, flowers (recurring), crystal (timer, max 3), stone (custom), flag (high priority), signpost (scheduled ahead), tree (5+ tasks). No bench in current original implementation. Completion logs capped at 30 in current journey utility. Every third timer completion with equipped companion yields a find. Region IDs in order: sunlit-coast, mossway-grove, amber-dunes, cloudbreak-ridge, moonpool-marsh, glasswind-expanse, cinder-hollow, skyheart-summit. Look-back card is optional and nonjudgmental; missed days wait rather than reset.

Exact region colors, decoration mappings, log behavior: [journey.ts](../../../src/utils/journey.ts); [art map](../../../src/constants/journeyImages.ts); [redesign §5](../../../Documents/GAME_REDESIGN.md).
