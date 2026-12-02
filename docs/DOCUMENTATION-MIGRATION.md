# AI-optimized documentation migration — DOC-D01–DOC-D06

Owner requested the Idle Maze documentation architecture be extended to this repository on 2026-12-02. This document records the migration standard and initial scope; it is not evidence that the full migration is complete.

## Shared standard

- DOC-D01: concise local README.md in each documentation directory; focused specification per mechanic, biome and individual unit where applicable. For non-game projects use feature/domain entities; for asset libraries use asset identities and production contracts. Split large specifications by responsibility, not arbitrary length.
- DOC-D02: hybrid navigation: root/local indexes for discovery, direct lookup by stable ID, issue link or targeted search when known. Do not require reading every ancestor.
- DOC-D03: canonical specifications carry stable IDs, title, authority, approval status, decision IDs, required_context, related, issues and supersession where applicable. Resolve required dependencies by ID; distinguish optional relationships. Avoid excessive transitive loading and cycles. Do not invent historical approvals.
- DOC-D04: distinguish current canonical design, original decision history, implementation evidence and unresolved proposals. GitHub issues remain the existing implementation tracking authority where applicable. Approval is not implementation.
- DOC-D05: lightweight domain registries point to canonical owners; prefer derived indexes, avoid duplicated rules. Propose validation for links, local indexes, identity uniqueness, dependencies, coverage, asset references and registry freshness. Scripts and CI changes require separate authorization.
- DOC-D06: review guidelines: indexes 100–400 tokens, small specs 300–1000, normal 1000–3000, complex 3000–6000; coherent exceptions permitted. Compare representative tasks by document reads, input tokens and dependency coverage; distinguish estimates from measurements.

## Agent workflow

Find targeted canonical specification via direct lookup or local indexes; read required dependencies; consult historical records only when necessary. Update the single authoritative owner of each rule; reference rather than duplicate. Preserve decision IDs, numerical parameters, formulas, historical records, references, asset pins, paths and concurrent edits. Record unresolved conflicts rather than inventing answers. Update CLAUDE.md and AGENTS.md concisely without deleting existing operating constraints.

## Migration acceptance criteria

1. Inventory source documents and pin baseline commit; identify canonical ownership, history and implementation references.
2. Propose repository-specific tree and stable IDs; retain existing useful structure and compatibility links where needed.
3. Migrate content losslessly with source-section to destination manifest; preserve machine consumers and external links. Keep existing documents until reconciliation succeeds.
4. Add local indexes and lightweight registries; validate link reachability, ID uniqueness, dependency integrity, numeric/decision coverage and asset pins.
5. Reconcile latest base changes, review representative context-loading tasks, record remaining blockers and audit evidence.
6. Prepare documentation-only PR for owner review. No automatic merging, gameplay/application code changes, Unity execution, asset generation, releases or tooling/CI changes without separate approval. Existing test and agent restrictions remain in force.

## Growra: repository-specific starting scope

Reconcile Documents/PROJECT_SPEC.md, GAME_REDESIGN.md, ROADMAP.md, IMAGE_REQUESTS.md, store documentation and docs/agent-orchestration.md. Organize by tasks, scheduling, rewards, companions, journey, persistence, UI and publishing; preserve local-only data handling and existing release disclosures. Do not assume case-sensitive paths Documents/ and docs/ are interchangeable.

Full migration, inventory, manifest, dependency audit and context benchmark remain pending. Existing specifications are unchanged by this initial policy commit.
