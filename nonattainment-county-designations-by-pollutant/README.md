# Current EPA nonattainment county designations by pollutant

For 2008 8-hour ozone, Denver-Boulder-Greeley is Severe-15, Baltimore Moderate and the San Francisco Bay Area Marginal, across 463 county designations. Whether a US county is in 'nonattainment' for a given Clean Air Act pollutant (and if so, at what severity classification) drives real obligations for anyone building, permitting, or selling into that county: stricter new-source review, vehicle inspection and reformulated-fuel requirements, and federal highway-funding conditions all key off this status. EPA's Green Book is the single authoritative list, but it is a very long plain-text table with no per-county lookup and no API — a resident, contractor, or small manufacturer has to scan hundreds of rows by hand to find their county. Each record is one county x one pollutant NAAQS combination: whether it is designated nonattainment, the classification if the pollutant test has one (Marginal through Extreme for ozone; Moderate/Serious for PM), and the named nonattainment area it belongs to. Answers 'is [county] in nonattainment for ozone', 'what classification is [county] for PM-2.5', 'does building in [county] trigger nonattainment-area permitting'.

**463 records.** Canonical, always-current version: [https://referencesource.org/nonattainment-county-designations-by-pollutant/](https://referencesource.org/nonattainment-county-designations-by-pollutant/)

| | |
|---|---|
| Last verified | 2026-12-27 |
| Re-check due | 2027-06-25 |
| Records | 463 |
| Machine-readable | [`data.json`](data.json) · [changes feed](https://referencesource.org/nonattainment-county-designations-by-pollutant/changes.xml) |

Every record carries `source` (the page it came from) and `source_quote` (the exact line on that page which states it), so any value here can be checked without asking us. Where a source does not state something the row is omitted rather than guessed.

**Licence position for this dataset.** US federal government work, no copyright (17 USC 105)

---

Snapshot of [referencesource.org](https://referencesource.org/nonattainment-county-designations-by-pollutant/), which is canonical and re-verified on a schedule. If a record here is wrong, that is worth more to us than one that is right — please open an issue.
