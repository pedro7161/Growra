# Privacy and data handling

- ID: GR-PRIVACY
- Authority: current product specification for the scope below; unresolved design is explicitly marked.
- Status: Existing design and/or observed implementation; no new approval implied
- Decision references: DOC-D01–DOC-D06 (documentation only); original sources below.
- Required context: None
- Related (optional): GR-SAVE, GR-GROUP, GR-PLUS, GR-RELEASE
- Issues / PRs: #95

Application tasks, progress and settings are local; no account or application backend. User-initiated backups, exports, group and room codes are not cloud sync. Google Mobile Ads SDK and Play Billing are distinct third-party flows. Do not equate local product storage with zero external data: recorded Play declarations include approximate location from IP, app interactions, diagnostics and device/advertising IDs for ads/analytics/fraud prevention; billing handled by Google Play. Recorded data safety guidance is dated 2026-10-02; recheck when SDK or data flow changes, before any submission. Target audience 13+ in recorded forms. No release or privacy declarations changed by this migration.

Sources: [Play forms](../../../Documents/PLAY_CONSOLE_FORMS.md), [ads service](../../../src/services/adsService.ts), [Plus service](../../../src/services/plusService.ts).
