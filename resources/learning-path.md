# Learning Path — Sheets + Apps Script Expert

Estimated serious path: **4–8 weeks** part-time to strong intermediate; **3–6 months** to expert with real projects.

## Phase 0 — Prerequisites (1–3 days)

- Modern JavaScript enough to read/write: functions, objects, arrays, `const/let`, template strings, basic async mental model
- Comfortable in Google Sheets UI (ranges, named ranges, absolute refs `$A$1`)

Optional JS warmups (any one): freeCodeCamp JS, MDN JS guide, or a short modern JS crash course.

## Phase 1 — Sheets formula power user (1–2 weeks)

**Goal:** solve 80% of sheet problems without script.

Master in order:
1. References, arrays, spill behavior
2. `IF`, `IFS`, `SWITCH`, `IFERROR`
3. Lookup family: `XLOOKUP` (prefer), `INDEX/MATCH`, when VLOOKUP still appears
4. `FILTER`, `SORT`, `UNIQUE`, `SEQUENCE`
5. `ARRAYFORMULA` vs native array-enabled functions
6. `QUERY` (SQL-ish over ranges) — critical
7. `REGEXMATCH` / `REGEXEXTRACT` / `REGEXREPLACE`
8. `LAMBDA`, `MAP`, `REDUCE`, `BYROW`, `BYCOL`, `SCAN`, `MAKEARRAY`
9. `IMPORTRANGE` + `QUERY(IMPORTRANGE(...))` patterns and failure modes
10. Named functions (Data → Named functions)

**Practice projects**
- Multi-source ops dashboard (QUERY + FILTER)
- Cleaning messy CRM exports (REGEX + LAMBDA)
- Rolling KPIs without helper columns

**Primary resources**
- [Google Sheets function list](https://support.google.com/docs/table/25273)
- Ben Collins Sheets courses/blog: https://www.benlcollins.com/
- Advanced formula bundle (paid, optional): https://courses.benlcollins.com/p/advanced-formulas-course-bundle

## Phase 2 — Apps Script fundamentals (1–2 weeks)

**Goal:** bind scripts to Sheets; read/write ranges safely; run from menu/button.

1. Open editor: **Extensions → Apps Script**
2. Container-bound vs standalone projects
3. Authorization / “app isn’t verified” flow (expected for private scripts)
4. `SpreadsheetApp.getActiveSpreadsheet()`, sheets, ranges
5. `getValues()` / `setValues()` (batch; never cell-by-cell in loops)
6. `onOpen` custom menus
7. Buttons / drawings assigned to functions
8. Simple triggers vs installable triggers
9. Logger / executions transcript debugging
10. First custom function callable from a cell

**Primary resources**
- https://developers.google.com/apps-script/overview
- https://developers.google.com/apps-script/guides/sheets
- https://www.benlcollins.com/apps-script/google-apps-script-beginner-guide/
- Free course: https://courses.benlcollins.com/p/apps-script-blastoff
- York Essential Apps Script basics: https://subjectguides.york.ac.uk/apps-script/basics

**Practice projects**
- Snapshot log (“save daily values” pattern)
- Custom menu that formats + archives a tab
- Custom function wrapping Maps distance (classic Ben Collins example)

## Phase 3 — Real automation (2–3 weeks)

**Goal:** production-shaped scripts.

1. Time-driven triggers + failure monitoring
2. `PropertiesService` for config/state
3. `LockService` for concurrent edits
4. `UrlFetchApp` external APIs + payload limits
5. GmailApp / MailApp notification patterns
6. DriveApp file create/move from sheet rows
7. Installable `onEdit` / `onFormSubmit` workflows
8. Error handling, retries, partial failure logs
9. Quota awareness (time, URL fetch, email, trigger runtime)
10. clasp local dev (`npm i -g @google/clasp`) optional but recommended

**Primary resources**
- https://developers.google.com/apps-script/guides/triggers
- https://developers.google.com/apps-script/guides/services/quotas
- https://developers.google.com/apps-script/guides/clasp
- Awesome-list libraries section: https://github.com/oshliaer/google-apps-script-awesome-list
- Desktop Liberation advanced patterns: http://ramblings.mcpher.com/

**Practice projects**
- Form → Sheet → branded Docs/PDF → Drive folder → email
- Nightly reconciliation job with lock + summary email
- Webhook receiver (doPost) writing to a sheet

## Phase 4 — Expert edges (ongoing)

- Advanced Services (Sheets API v4 via Apps Script) for batchUpdate speed
- Card-based Workspace add-ons / Editor add-ons basics
- HTML Service UIs (when menus aren’t enough)
- Testing patterns (QUnitGAS / custom harnesses)
- Performance: minimize `getValues` boundary crossings; cache; avoid chatty API
- Security: OAuth scopes least-privilege; no secrets in sheet cells; Properties + Script properties
- AI-era: Vertex AI advanced service samples on developers.google.com/apps-script

**Primary resources**
- https://developers.google.com/apps-script/reference/spreadsheet
- https://developers.google.com/apps-script/api/concepts (Apps Script REST API)
- Tanaike blog tag: https://tanaikech.github.io/tags/google-apps-script/
- Release notes: https://developers.google.com/apps-script/releases

## Expert checklist

You are “dangerous/expert” when you can, without hunting basics:

- [ ] Choose formula vs script vs external API correctly
- [ ] Write non-fragile QUERY + array pipelines
- [ ] Batch all Sheet reads/writes
- [ ] Design trigger + lock + properties state machines
- [ ] Debug auth/scopes and quota failures quickly
- [ ] Use clasp or another repeatable deploy path
- [ ] Read official reference pages as primary truth over blog posts

## Suggested weekly rhythm

| Day | Focus |
|---|---|
| Mon | One official guide section + notes |
| Tue–Wed | Build / extend one practice project |
| Thu | Break it on purpose (auth, quotas, bad ranges) |
| Fri | Read 3 SO answers in tags you struggled with |
| Sat | Skim awesome-list or Tanaike for one advanced pattern |
