# NIST cryptographic algorithm deprecation schedule: what is approved, deprecated, and disallowed, and when

The status NIST gives a cryptographic algorithm, key length or use, in NIST's own words (Acceptable, Deprecated, Disallowed, Legacy use, or for DSA 'No longer approved'), the date the status changes, and what NIST names as the replacement. The records follow the rows of the nine tables of SP 800-131A Rev. 2 (March 2019, the transition guidance in force) and the transition tables of NIST IR 8547 (final, October 2026), with FIPS 186-5 for DSA and EdDSA, and the security-strength tables of SP 800-57 Part 1 Rev. 5, SP 800-56A, SP 800-56B and SP 800-186; each is quoted from the NIST publication itself. What the SP 800-131A Rev. 3 draft of October 2024 would change is given only as 'the draft proposes'. The dates most asked about: RSA, ECDSA, EdDSA, Diffie-Hellman and ECDH are deprecated after 2030 and disallowed after 2035, with earlier deadlines for federal high value assets and high impact systems (key establishment by December 31, 2030, signatures by December 31, 2031); three-key TDEA (Triple DES, 3DES) has been disallowed for encryption since the end of 2023 unless other NIST guidance specifically allows it; SHA-1 is deprecated and will be disallowed in FIPS-validated modules after 2030; AES-128, AES-192 and AES-256 are acceptable with no change scheduled. Answers 'is RSA deprecated?', 'when is RSA-2048 end of life?', 'is AES-128 deprecated?', 'is SHA-256 deprecated?', 'is 3DES still allowed?', 'when is SHA-1 disallowed?' and 'what replaces ECDSA?'. Key sizes, curves and groups have records of their own with the security strength NIST prints for each (RSA-1024 is 80 bits or less and disallowed; RSA-2048 is 112 bits; RSA-3072 128; RSA-4096 152; P-256 and Ed25519 128; Diffie-Hellman group 14 112): a larger RSA key or curve does not get a later date than 2030 and 2035. DES was withdrawn as an approved algorithm in 2005 (SP 800-175B Rev. 1) and MD5 is not a NIST-approved algorithm (SP 800-52 Rev. 2). RC4 is not in any of these publications, so it has no record here.

**100 records.** Canonical, always-current version: [https://referencesource.org/nist-cryptographic-algorithm-deprecation-schedule/](https://referencesource.org/nist-cryptographic-algorithm-deprecation-schedule/)

| | |
|---|---|
| Last verified | 2026-12-07 |
| Re-check due | 2027-06-05 |
| Records | 100 |
| Machine-readable | [`data.json`](data.json) · [changes feed](https://referencesource.org/nist-cryptographic-algorithm-deprecation-schedule/changes.xml) |

Every record carries `source` (the page it came from) and `source_quote` (the exact line on that page which states it), so any value here can be checked without asking us. Where a source does not state something the row is omitted rather than guessed.

**Licence position for this dataset.** US government publication — public domain

---

Snapshot of [referencesource.org](https://referencesource.org/nist-cryptographic-algorithm-deprecation-schedule/), which is canonical and re-verified on a schedule. If a record here is wrong, that is worth more to us than one that is right — please open an issue.
