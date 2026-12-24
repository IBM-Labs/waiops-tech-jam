# Risk acceptance: `domutils` vulnerabilities (no upstream fix)

| Field | Value |
|---|---|
| Component | `domutils` (transitive dependency) |
| Affected versions in repo | 3.2.2 (`node_modules/domutils`), 2.8.0 (`node_modules/renderkid/node_modules/domutils`) |
| Affected range | `<=4.0.2` (fixed in 4.1.0+) |
| Severity (npm audit) | High |
| Date identified | 2026-12-24 |
| Remediation deadline | 2027-01-23 |
| Status | Accepted temporarily, pending upstream release |
| Owner | _TBD (fill in)_ |

## Advisories

- [GHSA-42h4-gpjh-8xhf](https://github.com/advisories/GHSA-42h4-gpjh-8xhf): excessive CPU use in `removeSubsets()` on large or deeply nested documents
- [GHSA-qx47-vpjg-465w](https://github.com/advisories/GHSA-qx47-vpjg-465w): quadratic time in `find()` / `findAll()` on deeply nested documents
- [GHSA-f3vc-4w2g-4762](https://github.com/advisories/GHSA-f3vc-4w2g-4762): call stack overflow during text extraction on deeply nested documents
- [GHSA-5pwf-qwq7-cwxj](https://github.com/advisories/GHSA-5pwf-qwq7-cwxj): call stack overflow in `findOne()`, `existsOne()`, `getElementById()`
- [GHSA-pvqx-4ghw-x6gp](https://github.com/advisories/GHSA-pvqx-4ghw-x6gp): quadratic time when comparing positions of deeply nested nodes
- [GHSA-67qx-9g9r-35qr](https://github.com/advisories/GHSA-67qx-9g9r-35qr): nested feed items multiply media objects in `getFeed()`

All six are denial-of-service issues (CPU exhaustion or stack overflow). None allow code execution or data disclosure.

## Why it cannot be fixed now

`domutils` is not a direct dependency. It is pulled in by:

- `@docusaurus/core` → `html-webpack-plugin` → `pretty-error` → `renderkid` → `css-select` 4 / `htmlparser2` 6 (domutils 2.8.0)
- `@docusaurus/preset-classic` → `@docusaurus/plugin-content-blog` → `cheerio` 1.0.0-rc.12 (domutils 3.2.2)
- `@easyops-cn/docusaurus-search-local` → `cheerio` 1.2.0 → `cheerio-select` 2.1.0 / `css-select` 5 / `htmlparser2` 10 (domutils 3.2.2)

The fixed line (`domutils` 4.1.x) is ESM-only and uses domhandler 6. The latest `cheerio` (1.2.0) and `cheerio-select` (2.1.0) still depend on `domutils` ^3, so `npm audit` reports no fix available.

**Override tested and rejected.** Forcing `"overrides": { "domutils": "^4.1.2" }` clears `npm audit` but breaks `npm run build` with `TypeError: adapter.isTag is not a function` (raised in `css-select` 5 when called from `cheerio-select`, during the search plugin's document scan). The override is therefore not applied.

## Exposure assessment

- **Build-time only.** `domutils` is used by Docusaurus static generation and the local search indexer. It is not shipped to or executed in visitors' browsers.
- **Trusted input.** The documents parsed are this repository's own content (`docs`, `blog`, `labs`, `best-practice`), reviewed through normal PR flow. No user-supplied or remote HTML is parsed.
- **Required trigger is unusual.** Exploitation needs extremely deeply nested or very wide HTML/XML, which this site's content does not contain.
- **Impact if triggered.** A slow or failed build. No impact on the deployed site's confidentiality or integrity.

Residual risk: **Low**.

## Compensating controls

- Content changes go through PR review.
- Dependabot is active on this repository and will propose updates when upstream releases a fix.
- `npm audit` is re-run on each dependency update.

## Plan

1. Periodically run `npm outdated`, `npm update` and `npm audit`.
2. Watch for releases of `cheerio`, `cheerio-select`, `css-select`/`renderkid`, `@docusaurus/*` and `@easyops-cn/docusaurus-search-local` that depend on `domutils` >=4.1.0.
3. When available, upgrade, run `npm run build`, confirm `npm audit` is clean, and delete this note.
4. Review date: **2027-01-16**. If still unfixed, reassess and either extend this acceptance with approval or remove the search plugin to reduce the affected paths.

## Approval

| Role | Name | Date |
|---|---|---|
| Owner | | |
| Approver | | |
