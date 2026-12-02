# Local persistence and migrations

- ID: GR-SAVE
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: None
- Related (optional): GR-PRIVACY, GR-GROUP, GR-ROOM
- Issues / PRs: #95; #41; #64; #75; #78; #79; #80

AsyncStorage key growra_save_data; current SAVE_VERSION=26. Newer saves must be refused, not silently overwritten. Preserve tasks, work, groups, rewards, companions, rooms and user settings. Historical gacha migration converts distinct pets, duplicates, gear, pity and consumables and rebuilds day history; code has PITY_TO_COINS=5 and CONSUMABLE_TO_COINS=10. Corrupt-save retention max 2; snapshot and corrupt prefixes and backup prefix growra-backup are existing machine contracts. Version notes: 19 whatsNewHiddenFor (#64), 20 ghost rooms (#41), 21 Work, 22 groups, 23 dailyWelcome (#75), 24 reactions (#78), 25 weekly goal (#80), 26 holder history (#79). Do not alter versions as part of docs work.

Exact migration chain and backup encoding: [gameStateService.ts](../../../src/services/gameStateService.ts), [initialState.ts](../../../src/utils/initialState.ts). Original sketch: [redesign §9](../../../Documents/GAME_REDESIGN.md).
