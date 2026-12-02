# Groups and linked items

- ID: GR-GROUP
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: GR-RECUR, GR-WORK
- Related (optional): GR-PRIVACY, GR-UI
- Issues / PRs: #95

Personal and Work are fixed built-ins; up to 10 free custom groups, List or Schedule, fixed kind, editable name/color, confirmed deletion. Custom items live in their own arrays, invisible to game counters, rewards, Bond, streak, Journey, reminders and tutorial; can be completed normally. Dashboard shows next pending item, hides all-done groups, remembers collapse. Calendar picker always includes originating group. Schedule completion follows GR-WORK. UI terminology Groups/Grupos; code Group/GameState.groups/groupId, not task category tags.

Offline copy codes share name/color/type/items, never completion, reward state or cross-device linkId. Built-ins can be shared after a privacy preview; imported copies are always custom groups. Invalid/newer code must leave data untouched; stable source ID can prompt update versus new copy, retaining local collapse/calendar settings. Linked items use linkId; creation can also add to matching groups. Edit/delete prompts for copies and recurrence scope; unlinking makes independent; deleting group removes only its copies. The owner amendments §§8–11 supersede original categoryId and no-sharing design.

Sources: [groups design](../../superpowers/specs/2026-10-28-groups-design.md), [groups.ts](../../../src/utils/groups.ts), [groupCode.ts](../../../src/utils/groupCode.ts), [groupLinks.ts](../../../src/utils/groupLinks.ts), [linkedEdits.ts](../../../src/utils/linkedEdits.ts).
