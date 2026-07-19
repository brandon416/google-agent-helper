# Awesome Lists, Indexes & Libraries

## Primary meta-index

**Google Apps Script awesome-list** (actively maintained, ~2.1k stars):  
https://github.com/oshliaer/google-apps-script-awesome-list

(Historical/alias traffic also hits `contributorpw/google-apps-script-awesome-list` → same project lineage.)

### What to mine from it

- Communities
- Useful sites & blogs
- Starter kits
- Libraries (DB/ORM/util/OAuth/AI/parsing)
- Open-source add-ons
- Testing / logging / benchmarking tools
- Spreadsheet & Gmail snippet collections

## Other indexes

| Index | URL |
|---|---|
| labnol learning gist | https://gist.github.com/labnol/0b67f812a827fd9babc5 |
| GitHub topic: google-apps-script | https://github.com/topics/google-apps-script |
| SO tag wiki traffic | https://stackoverflow.com/questions/tagged/google-apps-script |
| Pulse community tutorials | https://pulse.appsscript.info/ |
| Baz Roberts people/resources list | https://bazroberts.com/apps-script-resources/ |

## Starter / local-dev related (verify current stars/maintenance before adopting)

Browse under awesome-list **Development → Starter Kits**. Typical ecosystem names you’ll see repeatedly:

- clasp (official local tool)
- Various webpack/gas bundler starters
- TypeScript GAS templates

Always confirm last commit date before basing a production system on a starter.

## Library adoption rules (expert hygiene)

1. Prefer official services first.
2. Add a library only for repeated non-trivial gaps (OAuth helpers, parsing, test harness).
3. Pin library versions; record script IDs in repo docs.
4. For agent-maintained systems, prefer copy-in small utilities over opaque heavy libraries when possible.

## Snippet sources worth bookmarking

- Awesome-list snippet sections (Spreadsheets / Gmail / JSON / XML)
- Tanaike posts
- Ben Collins examples index on benlcollins.com
- Official samples gallery: https://developers.google.com/apps-script/samples
