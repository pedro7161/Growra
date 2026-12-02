# Migration manifest and first-pass audit

Baseline main: 13b4a2ecfb657415e8be09488dc831e10ed3d45a. Initial migration head: c152e7361918ebc9ff532a8f4ececb5093f57733. Comparison before writing: ahead 1, behind 0. All original files and paths retained; no old source is deleted or overwritten. Original history and numeric values therefore remain recoverable. This is not proof every historical rule has been extracted or reconciled.

| Source / section | Destination IDs | Disposition |
|---|---|---|
| Documents/PROJECT_SPEC.md §§1–4, 10–14 | GR-PRODUCT, GR-ARCH, GR-SAVE | current summary; legacy plan retained |
| PROJECT_SPEC §§5.1, 5.2, 5.5 | GR-TASK, GR-RECUR, GR-REWARD, GR-STREAK | reward base/cap superseded |
| PROJECT_SPEC §§5.3–5.4 | GR-BOND, GR-JOURNEY | newer roster and growth verified |
| PROJECT_SPEC §§6–9 | GR-UI, GR-SAVE | locale/theme list needs reconciliation |
| GAME_REDESIGN §§1–3,10–11 | GR-PRODUCT, GR-TASK | history/proposals retained |
| GAME_REDESIGN §4 | GR-BOND, individual GR-C-* | current acquisition/perks from code |
| GAME_REDESIGN §§5–7 | GR-JOURNEY, GR-DECOR, GR-REWARD, GR-UI | historical cap superseded |
| GAME_REDESIGN §§8–9,12 | GR-DECOR, GR-SAVE, GR-PLUS | art/model/monetization originals retained |
| IMAGE_REQUESTS.md | GR-DECOR, GR-C-* | exact paths, delivery checklist retained |
| PLAY_CONSOLE_FORMS.md and Documents/store | GR-PRIVACY, GR-RELEASE | dated records preserved |
| Documents/ROADMAP.md; root ROADMAP.md | docs/README.md; GR-RELEASE | design history vs tracking |
| Work design §§1–9 | GR-WORK, GR-RECUR, GR-TASK, GR-REWARD, GR-UI | later builder calls take precedence; source retained |
| Groups design §§1–11 | GR-GROUP | later owner amendments supersede original category schema/no-sharing |
| Rooms design | GR-ROOM, GR-DECOR | original full design retained; exact editor details pending |
| Plus design | GR-PLUS, GR-PRIVACY | original full design retained; current perks/limits pending |
| Five superpowers/plans files | superpowers/plans/README.md | original implementation plans unchanged |
| docs/agent-orchestration.md and .claude/agents | root AGENTS.md / CLAUDE.md | original instructions retained by reference |
| root README, store/README, asset READMEs, graphify report | existing paths | unchanged except root README navigation if separately updated |

## Checks and unresolved coverage

- 33 new IDs, 15 companion files. Registry generated from the same metadata as pages. Required dependencies resolve and are acyclic in this pass; related links are optional.
- Current code verified for rewards, Bond thresholds, roster, seasonal windows, task recurrence, Journey constants and save version. Original paths remain intact; no assets or machine contracts modified.
- Remaining: full plans review, exact room/Plus/notification rules, newer weekly goals/reactions/welcome/history features, all tests and source-to-section coverage, exact link and asset-reference validation, approval/implementation evidence reconciliation, final main comparison after commit. Do not mark #95 complete on this first pass.
- Proposed future read-only validation (not implemented): check Markdown paths/anchors, index coverage, unique IDs, required dependency DAG, registry freshness, source-section coverage, numeric/asset parity and docs-only diff. Tooling/CI needs separate authorization.
