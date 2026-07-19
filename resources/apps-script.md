# Google Apps Script — Expert Resource Map

## What it is

Cloud JavaScript platform for automating Google Workspace (Sheets, Docs, Gmail, Drive, Calendar, Chat, etc.). Ideal glue language for spreadsheet-centered ops systems.

Hub: https://developers.google.com/apps-script

## Core mental models

| Concept | Why it matters |
|---|---|
| Container-bound vs standalone | Bound scripts ride with a Doc/Sheet; standalone are reusable projects |
| Simple vs installable triggers | Installable needed for auth’d services / broader events |
| Authorization scopes | First-run consent; least privilege; “unverified app” is normal privately |
| Quotas & limitations | Hard ceilings on runtime, email, UrlFetch, triggers |
| Batch read/write | `getValues`/`setValues` once; never loop `getValue` |
| Services vs Advanced Services | Built-in easy APIs vs deeper REST wrappers |

## Official starting guides

- Overview: https://developers.google.com/apps-script/overview
- Sheets guide: https://developers.google.com/apps-script/guides/sheets
- Custom functions: https://developers.google.com/apps-script/guides/sheets/functions
- Menus/UI: https://developers.google.com/apps-script/guides/menus
- Triggers: https://developers.google.com/apps-script/guides/triggers
- Installable triggers: https://developers.google.com/apps-script/guides/triggers/installable
- Quotas: https://developers.google.com/apps-script/guides/services/quotas
- clasp (local dev): https://developers.google.com/apps-script/guides/clasp
- Samples: https://developers.google.com/apps-script/samples
- Release notes: https://developers.google.com/apps-script/releases

## Critical reference pages

- SpreadsheetApp: https://developers.google.com/apps-script/reference/spreadsheet/spreadsheet-app
- Spreadsheet service root: https://developers.google.com/apps-script/reference/spreadsheet
- Range class: https://developers.google.com/apps-script/reference/spreadsheet/range
- PropertiesService: https://developers.google.com/apps-script/reference/properties
- LockService: https://developers.google.com/apps-script/reference/lock
- UrlFetchApp: https://developers.google.com/apps-script/reference/url-fetch
- GmailApp: https://developers.google.com/apps-script/reference/gmail
- DriveApp: https://developers.google.com/apps-script/reference/drive
- Utilities: https://developers.google.com/apps-script/reference/utilities
- HTML Service: https://developers.google.com/apps-script/guides/html
- Apps Script API: https://developers.google.com/apps-script/api/concepts

## Best human teachers / blogs

| Source | Link | Strength |
|---|---|---|
| Ben Collins beginner guide | https://www.benlcollins.com/apps-script/google-apps-script-beginner-guide/ | On-ramps, menus, custom functions |
| Apps Script Blastoff (free) | https://courses.benlcollins.com/p/apps-script-blastoff | Structured intro course |
| Automation with Apps Script (paid) | https://courses.benlcollins.com/p/automation-with-apps-script | Deeper automation |
| Amit Agarwal | https://www.labnol.org/topic/google-apps-script | Practical recipes |
| Bruce McPherson / Desktop Liberation | http://ramblings.mcpher.com/ | Advanced architecture |
| Martin Hawksey | https://mashe.hawksey.info/category/google/google-apps-script | Real-world education/automation |
| Tanaike | https://tanaikech.github.io/tags/google-apps-script/ | Expert snippets / performance |
| Yagisanatode | https://yagisanatode.com/ | Tutorials + templates |
| googleappscripting.com | http://googleappscripting.com/ | Approachable tutorials |
| Pulse | https://pulse.appsscript.info/ | Community tutorials/news |
| script.gs | https://script.gs/ | Tips/discussions |
| York Uni practical guide | https://subjectguides.york.ac.uk/coding/apps-script | Clean academic on-ramp |

## Video on-ramps

- Ben Collins Apps Script IDE tour: https://www.youtube.com/watch?v=oqiL02ERyzY
- Analytics with Adam beginner: https://www.youtube.com/watch?v=8UmdqwY9AdA
- saperis beginner tutorial: https://www.youtube.com/watch?v=Nd3DV_heK2Q
- Create Apps Script in Workspace apps: https://www.youtube.com/watch?v=IGEqeMiAZv0

## Tooling worth installing

```bash
npm install -g @google/clasp
clasp login
clasp clone <scriptId>
clasp push
clasp open
```

Also track:
- Awesome-list starter kits & libraries: https://github.com/oshliaer/google-apps-script-awesome-list
- GitHub topic search: https://github.com/topics/google-apps-script

## Production patterns checklist

- [ ] Batch `getValues` / `setValues`
- [ ] Use `LockService` for trigger concurrency
- [ ] Store config in `PropertiesService`, not hard-coded
- [ ] Log failures to a sheet or Stackdriver-compatible logging
- [ ] Handle partial success (don’t fail whole job silently)
- [ ] Explicit timezone handling (`Session.getScriptTimeZone()`)
- [ ] Minimize OAuth scopes in `appsscript.json`
- [ ] Know cold-start + 6-minute runtime ceiling strategies
- [ ] Prefer installable triggers when simple triggers can’t authorize

## AI / modern platform samples

Google now publishes Vertex/Gemini-oriented Apps Script samples from the hub:
https://developers.google.com/apps-script (see “Power your scripts with AI” section)

## Common footguns

1. Cell-by-cell I/O inside loops (slow, quota death)
2. Assuming simple `onEdit` can call services needing auth
3. Storing API keys in sheet cells
4. Ignoring locale/timezone in date serials
5. Custom functions calling services they are not allowed to use
6. Too many IMPORTRANGE + script rewrites fighting each other
