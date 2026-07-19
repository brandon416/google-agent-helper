# Resources — Google Sheets + Apps Script Expert Pack

Ranked starting set if the goal is **practical expertise** (not just tutorials).

## Top tier (use these first)

| Priority | Resource | Why |
|---|---|---|
| 1 | [Apps Script docs hub](https://developers.google.com/apps-script) | Canonical platform, guides, samples, release notes |
| 2 | [Spreadsheet service reference](https://developers.google.com/apps-script/reference/spreadsheet) | Exact method signatures for Sheets automation |
| 3 | [Sheets function list](https://support.google.com/docs/table/25273) | Official function catalog |
| 4 | [oshliaer awesome-list](https://github.com/oshliaer/google-apps-script-awesome-list) (~2.1k★) | Best meta-index of blogs, libs, snippets, tooling |
| 5 | [Ben Collins](https://www.benlcollins.com/) + [Apps Script Blastoff (free)](https://courses.benlcollins.com/p/apps-script-blastoff) | Best structured human teaching for Sheets→Script |
| 6 | [Custom functions guide](https://developers.google.com/apps-script/guides/sheets/functions) | Bridge between formula world and script world |

## Secondary tier (depth)

| Resource | Use for |
|---|---|
| [Desktop Liberation / Bruce McPherson](http://ramblings.mcpher.com/) | Advanced patterns, Office↔GAS, architecture |
| [Amit Agarwal / Digital Inspiration](https://www.labnol.org/topic/google-apps-script) | Practical recipes, Gmail/Drive/Sheets glue |
| [Martin Hawksey](https://mashe.hawksey.info/category/google/google-apps-script) | Education/automation case studies, OAuth notes |
| [Tanaike](https://tanaikech.github.io/tags/google-apps-script/) | High-skill snippets, performance tricks |
| [Yagisanatode](https://yagisanatode.com/) | Tutorials + templates |
| [Google Workspace Developers blog](https://cloud.google.com/blog/topics/g-suite-developers) | Platform changes |

## Community / debugging

| Venue | When |
|---|---|
| [Stack Overflow `google-apps-script`](https://stackoverflow.com/questions/tagged/google-apps-script) | Specific error / API behavior |
| [Stack Overflow `google-sheets`](https://stackoverflow.com/questions/tagged/google-sheets) | Formula behavior |
| [r/GoogleAppsScript](https://www.reddit.com/r/GoogleAppsScript) | Learning path advice, tooling |
| [r/googlesheets](https://www.reddit.com/r/googlesheets) | Formula patterns |
| [Apps Script Community (Google Group)](https://groups.google.com/g/google-apps-script-community) | Official community channel |

## Files in this folder

- [`learning-path.md`](learning-path.md) — sequenced curriculum
- [`sheets-formulas.md`](sheets-formulas.md) — formula expertise map
- [`apps-script.md`](apps-script.md) — script expertise map
- [`official-docs.md`](official-docs.md) — doc URL map
- [`courses-and-teachers.md`](courses-and-teachers.md) — courses/instructors
- [`awesome-lists.md`](awesome-lists.md) — indexes & libraries
- [`communities.md`](communities.md) — support venues

## Agent note

When automating Sheets from outside Apps Script (CLI/API/MCP), still learn **in-sheet formulas + Apps Script** first — most production systems mix all three:
1. formulas for reactive compute
2. Apps Script for evented Workspace automation
3. external agents/APIs for orchestration
