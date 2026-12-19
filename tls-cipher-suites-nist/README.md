# TLS cipher suites NIST allows, and what each one needs

The 94 TLS cipher suites NIST lists in SP 800-52 Rev. 2, each with the certificate the server must hold, the TLS versions it may be used with, its IANA code point, and whether it gives perfect forward secrecy. Everything outside these lists is disallowed for a federal server: section 3.3.1 says 'Cipher suites that do not appear in this section, Appendix C, or Appendix D shall not be used.' 56 suites are for TLS 1.2 and earlier, grouped by the certificate the server holds (10 ECDSA, 16 RSA, 6 DSA, 12 static DH, 12 static ECDH), 4 are for TLS 1.3, 24 are for pre-shared key environments (Appendix C) and 10 are RSA key transport suites allowed only during a transition period (Appendix D). On 19 November 2026 NIST announced it will revise the publication, and said the revision will 'Deprecate or disallow TLS 1.2 cipher suites with SHA-1, DSA, static key exchange, and RSA KEX' and 'will not generally allow support for TLS 1.0 or TLS 1.1'; each suite with one of those traits says which. Answers 'is TLS_RSA_WITH_AES_128_CBC_SHA allowed by NIST', 'which cipher suites does SP 800-52 allow', 'what does NIST say about weak TLS ciphers', 'which TLS 1.2 cipher suites have forward secrecy' and 'what cipher suite is 0xC0,0x2F'. Every value carries the sentence or bullet it was read from in the publication, read by a parser, not a model.

**94 records.** Canonical, always-current version: [https://referencesource.org/tls-cipher-suites-nist/](https://referencesource.org/tls-cipher-suites-nist/)

| | |
|---|---|
| Last verified | 2026-12-18 |
| Re-check due | 2027-12-18 |
| Records | 94 |
| Machine-readable | [`data.json`](data.json) · [changes feed](https://referencesource.org/tls-cipher-suites-nist/changes.xml) |

Every record carries `source` (the page it came from) and `source_quote` (the exact line on that page which states it), so any value here can be checked without asking us. Where a source does not state something the row is omitted rather than guessed.

**Licence position for this dataset.** Facts, quoted from each source page with attribution and a link; no source compilation reproduced beyond the facts. We have not recorded each source's own terms for this dataset; every record names the page it was read from, so they can be read there.

---

Snapshot of [referencesource.org](https://referencesource.org/tls-cipher-suites-nist/), which is canonical and re-verified on a schedule. If a record here is wrong, that is worth more to us than one that is right — please open an issue.
