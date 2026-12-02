# Coins and experience

- ID: GR-REWARD
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: GR-STREAK, GR-BOND
- Related (optional): GR-TASK, GR-WORK, GR-GROUP, GR-DECOR
- Issues / PRs: #95

Current observed completion formula: scale = 1 + (2/3) × min((minutes or 0)/60, 12). Minutes = explicit durationMinutes, else enabled timer milliseconds / 60000, else null. Base coins 15, player XP 8. Coins = round(15 × scale × rewardMultiplier) + perk coins; player XP = round(8 × scale × rewardMultiplier). Multiplier is calculated by getRewardMultiplier using updated streak bonus plus active style bonus and equipped pet taskMultiplier. No daily coin cap; todayCoinTasks remains for save compatibility. Same reward pipeline for eligible Personal/Work, never custom groups. Bond has separate cap. Historical base 10, pet XP 6 and cap 15 are not current rules. Coin balances and already bought items preserved through economy change. Exact shop catalog lives in GR-DECOR.

Source: [gameplay.ts](../../../src/utils/gameplay.ts), [work design §4/8](../../superpowers/specs/2026-10-28-work-schedule-design.md).
