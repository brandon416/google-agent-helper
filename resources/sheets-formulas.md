# Google Sheets Formulas — Expert Resource Map

## Canonical

- Function list (official): https://support.google.com/docs/table/25273
- Sheets Help Center: https://support.google.com/docs/#topic=2005555
- Named functions: https://support.google.com/docs/answer/12504534

## Must-master function families

### Logic & errors
`IF`, `IFS`, `SWITCH`, `IFERROR`, `IFNA`, `AND`, `OR`, `NOT`, `LET`

### Lookups
Prefer `XLOOKUP` / `FILTER` over legacy `VLOOKUP` when possible.  
Also: `INDEX`, `MATCH`, `XMATCH`, `CHOOSECOLS`, `CHOOSEROWS`

### Arrays & dynamic spill
`ARRAYFORMULA`, `FILTER`, `SORT`, `SORTN`, `UNIQUE`, `SEQUENCE`, `FLATTEN`/`TOCOL`/`TOROW`, `HSTACK`, `VSTACK`, `WRAPROWS`, `WRAPCOLS`

### QUERY (treat as a mini SQL dialect)
Docs/community patterns heavily center on:
```text
=QUERY(range, "select Col1, Col2 where Col3 = 'x' order by Col1 label Col1 'Name'", 1)
```
With `IMPORTRANGE`, prefer `ColN` references after import.

Guides:
- https://blog.coupler.io/query-importrange/
- https://www.owox.com/blog/articles/query-with-importrange-google-sheets
- https://coefficient.io/google-sheets-tutorials/how-to-use-query-importrange-in-google-sheets
- https://www.sheetgo.com/blog/google-sheets-formulas/combine-query-with-importrange-in-google-sheets/

### Regex
`REGEXMATCH`, `REGEXEXTRACT`, `REGEXREPLACE` — RE2 flavor (not full PCRE).

### LAMBDA ecosystem (modern Sheets superpower)
`LAMBDA`, `MAP`, `REDUCE`, `BYROW`, `BYCOL`, `SCAN`, `MAKEARRAY`, named functions

### Import / external
`IMPORTRANGE`, `IMPORTXML`, `IMPORTHTML`, `IMPORTDATA`, `IMPORTFEED`  
Know auth prompts, volatility, and “too many imports” performance failure modes.

### Text / dates / math worth fluency
`TEXT`, `VALUE`, `SPLIT`, `JOIN`/`TEXTJOIN`, `LEFT`/`MID`/`RIGHT`, `DATE`, `EDATE`, `EOMONTH`, `NETWORKDAYS`, `SUMPRODUCT`

## High-value patterns

1. **Spill-first design** — one formula in a header cell feeds a whole column.
2. **LET for readability** — name intermediate ranges inside one formula.
3. **QUERY for reshape** — pivot-ish summaries without pivot UI fragility.
4. **FILTER + SORT as readable ETL** — often clearer than nested IFs.
5. **Named functions** — package LAMBDA logic for reuse across workbook.
6. **IMPORTRANGE hygiene** — authorize each source once; limit ranges; cache static extracts as values when live sync isn’t required.

## Performance / reliability rules

- Prefer closed ranges over whole-column refs in heavy workbooks when possible.
- Volatile imports (`IMPORTRANGE`, `IMPORTXML`) are expensive — minimize count.
- Circular dependency and iterative calculation are last resorts.
- Don’t fight the spreadsheet: if you need multi-step procedural logic, transactional writes, or external APIs on a schedule → Apps Script.

## Best teachers for formulas

- Ben Collins site: https://www.benlcollins.com/
- Ben Collins YouTube: https://www.youtube.com/c/benlcollins
- Advanced Formulas Course Bundle: https://courses.benlcollins.com/p/advanced-formulas-course-bundle
- Modern Google Sheets (AI-era course): https://moderngooglesheets.benlcollins.com/

## Practice prompts

1. Build a unique client list with last-visit and status using `QUERY` only.
2. Parse messy phone/email strings with `REGEXEXTRACT`.
3. Create a BYROW LAMBDA that scores each row and spills results.
4. Merge 3 identical-layout sheets via braced arrays + QUERY.
5. Replace a 200-row drag-copy formula with one spill formula.
