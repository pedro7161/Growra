# Decorations and cosmetic economy

- ID: GR-DECOR
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: GR-JOURNEY
- Related (optional): GR-ROOM, GR-PLUS
- Issues / PRs: #95

Coins buy cosmetics, never progress. Camp spots and companion rooms share eligible outdoor decoration types; room furniture is room-only. Focus finds are distinct from rewarded-ad explore-only finds. Catalog, prices, size, set membership and IDs are machine-owned in DECORATION_TYPES; do not duplicate or change the full numeric table in documentation. Original outdoor price proposals are superseded by the current catalog. Owned items and balances are preserved when prices change.

Sources: [journey.ts](../../../src/utils/journey.ts), [roomCatalog.ts](../../../src/utils/roomCatalog.ts), [roomShop.ts](../../../src/utils/roomShop.ts), [roomImages.ts](../../../src/constants/roomImages.ts), [art requirements](../../../Documents/IMAGE_REQUESTS.md).
