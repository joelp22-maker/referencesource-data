# Marketplace health plan machine-readable data index (provider, formulary and plan files)

Where each marketplace health plan issuer publishes the machine-readable index file that lists its provider-directory, formulary and plan JSON files. Of 317 issuer records, 270 addresses answered an automated reader, 22 returned HTTP 403 and 25 sit on hosts whose robots.txt disallows the path. One record per issuer: the state, the HIOS issuer id, the address the issuer submitted to CMS, the host that serves it, whether that address answered on the date given, and whether the issuer's plans are dental-only. Answers 'where is issuer 21989's machine-readable index file' and 'which of the submitted addresses still answer'. The addresses come from CMS's machine-readable URL public use file for plan year 2027, whose data dictionary defines the submitted URL as 'The URL containing the issuer's machine-readable provider, formulary, and plan JSON URLs'. These are not Transparency in Coverage files: no in-network rate or allowed-amount file is indexed here. The contact email in the public use file's fourth column is not published. CMS does not publish whether these addresses answer.

**317 records.** Canonical, always-current version: [https://referencesource.org/health-plan-price-transparency-mrf-index/](https://referencesource.org/health-plan-price-transparency-mrf-index/)

| | |
|---|---|
| Last verified | 2026-12-23 |
| Re-check due | 2027-11-01 |
| Records | 317 |
| Machine-readable | [`data.json`](data.json) · [changes feed](https://referencesource.org/health-plan-price-transparency-mrf-index/changes.xml) |

Every record carries `source` (the page it came from) and `source_quote` (the exact line on that page which states it), so any value here can be checked without asking us. Where a source does not state something the row is omitted rather than guessed.

**Licence position for this dataset.** public domain (US federal government work)

---

Snapshot of [referencesource.org](https://referencesource.org/health-plan-price-transparency-mrf-index/), which is canonical and re-verified on a schedule. If a record here is wrong, that is worth more to us than one that is right — please open an issue.
