# Context-loading comparison (first pass)

Estimates only: approximately one token per four JavaScript string characters for new pages. Old estimates use baseline GitHub blob sizes / 4 (bytes, not characters); this is not tokenizer measurement. Direct lookup excludes the registry read when path/ID already known; add registry if needed. No claim of full dependency coverage where exact implementation details are not extracted.

| Task | Old broad document route (reads; estimated tokens) | New required closure (reads; estimated tokens) |
|---|---|---|
| Reward change | MVP + redesign + work (3; ~9,365) | 4; ~1217 (GR-REWARD, GR-STREAK, GR-RECUR, GR-BOND) |
| Personal recurrence | MVP (1; ~1,859) | 1; ~262 (GR-RECUR) |
| Nova unlock | redesign (1; ~4,598) | 2; ~577 (GR-C-NOVA, GR-BOND) |
| Group scheduling | work + groups (2; ~5,970) | 3; ~1084 (GR-GROUP, GR-RECUR, GR-WORK) |
| Save migration | MVP + redesign (2; ~6,457) | 1; ~347 (GR-SAVE) |

These are navigation estimates, not equal-information benchmarks. Exact implementation or historical rationale may still require code or original source. Final benchmark must include actual read set, dependencies and omitted-information review.
