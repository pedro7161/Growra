# Companion rooms and offline copying

- ID: GR-ROOM
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: GR-DECOR
- Related (optional): GR-PLUS, GR-PRIVACY
- Issues / PRs: #95; #41; PR #26

Rooms are cosmetic and cannot alter Bond, XP, streak or progress. Per-companion rooms, editor move/resize/flip/layer/undo, shop and Plus sets; share a picture, or copy layout via versioned offline code/QR with ghost items for missing ownership. Original design records 1080×1350 share picture target. Never introduce server sync or personal data into room codes. Exact catalog and code behavior owned by implementation; original phase 1/2 boundaries are evidence, not proof of present release status.

Sources: [room design](../../superpowers/specs/2026-10-01-companion-rooms-design.md), [roomCode.ts](../../../src/utils/roomCode.ts), [roomQr.ts](../../../src/utils/roomQr.ts), [roomShare.ts](../../../src/utils/roomShare.ts), [rooms.ts](../../../src/utils/rooms.ts).
