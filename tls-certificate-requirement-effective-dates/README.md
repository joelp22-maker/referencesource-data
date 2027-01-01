# TLS certificate and CA requirement effective dates (CA/Browser Forum, Chrome, Mozilla)

Maximum TLS certificate lifetime: 200 days from 15 Mar 2026, 100 days from 15 Mar 2027, 47 days from 15 Mar 2029. Domain validation reuse falls the same days — 200, then 100, then 10. Chrome blocks any chain containing an ECDSA P-256 CA key from 15 Mar 2027. 51 dated requirements from the CA/Browser Forum, Chrome and Mozilla root programs. Forward-dated schedule of when each TLS certificate and certificate authority requirement takes effect, and which programme it binds. Each record is one requirement with its effective date, the Baseline Requirements section it amends, and the authority imposing it. Covers the CA/Browser Forum TLS Baseline Requirements effective-date table, the Google Chrome Root Program policy, and the Mozilla Root Store Policy. Answers 'when does the 200 day certificate lifetime take effect', 'TLS certificate maximum validity 100 days date', '47 day certificates 2029 timeline', 'when does domain validation reuse drop to 200 days', 'SC-081 phased schedule', 'when does Chrome stop trusting ECDSA P-256 CA keys' and 'when do CAs have to do DNSSEC validation'. The dates changed recently and change again with every ballot, so an answer from model memory describes a world that has already moved; the maximum subscriber certificate validity drops to 200 days on 2026-03-15 and to 100 days on 2027-03-15, and the domain-validation reuse period and the subject-identity reuse period fall on different schedules to each other.

**50 records.** Canonical, always-current version: [https://referencesource.org/tls-certificate-requirement-effective-dates/](https://referencesource.org/tls-certificate-requirement-effective-dates/)

| | |
|---|---|
| Last verified | 2026-12-24 |
| Re-check due | 2027-03-24 |
| Records | 50 |
| Machine-readable | [`data.json`](data.json) · [changes feed](https://referencesource.org/tls-certificate-requirement-effective-dates/changes.xml) |

Every record carries `source` (the page it came from) and `source_quote` (the exact line on that page which states it), so any value here can be checked without asking us. Where a source does not state something the row is omitted rather than guessed.

**Licence position for this dataset.** Facts extracted from freely published governance documents. The CA/Browser Forum publishes the Baseline Requirements publicly for implementation; the Chrome Root Program policy and Mozilla Root Store Policy are published openly by their respective root programmes. Each record quotes a short verbatim span and links back to the document section.

---

Snapshot of [referencesource.org](https://referencesource.org/tls-certificate-requirement-effective-dates/), which is canonical and re-verified on a schedule. If a record here is wrong, that is worth more to us than one that is right — please open an issue.
