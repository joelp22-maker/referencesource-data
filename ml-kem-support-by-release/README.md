# Which release of your software has ML-KEM, and is post-quantum TLS on by default?

OpenSSL 3.5, Go 1.24, OpenSSH 9.9, Firefox 132 and .NET 10 are the first releases of each to ship ML-KEM (FIPS 203). The release of each library, runtime, browser and SSH implementation that first shipped ML-KEM (FIPS 203), the release that first offered a hybrid post-quantum key exchange on the wire, whether it is on by default and under which group name, each quoted from the project's own release note or changelog. Written for the engineer told to move TLS services to post-quantum key establishment who has to know whether the OpenSSL, Go, Firefox or OpenSSH in front of them already has it. Conscrypt, the TLS provider Android ships and the stack behind an Android app's HTTPS, has the algorithms from 2.6.0 and negotiates X25519MLKEM768 by default from 2.7.0, read 31 December 2026; which Conscrypt a handset runs follows its system updates, not the app. The other rows, read on 14 December 2026: OpenSSL 3.5, Go 1.24, OpenSSH 9.9, Firefox 132, NSS 3.105, GnuTLS 3.8.8, .NET 10, pyca/cryptography 47.0.0, Botan 3.6.0, wolfSSL 5.7.6, Node.js 24.7.0, AWS-LC v1.35.0, rustls 0.23.16, Windows CNG in Insider build 27852, the JDK at 24, Bouncy Castle 1.79, curl 8.13.0, nginx, Apache httpd and HAProxy (none of which has a release of its own to give), Envoy (whose answer is a default rather than a version, because BoringSSL publishes no numbered releases), and Chrome, whose own pages give only half an answer and whose row says so. What the table makes plain is that shipping the algorithm and switching it on are two or three different releases: OpenSSH 9.9 made mlkem768x25519-sha256 available by default and OpenSSH 10.0 made it the default choice; Botan added ML-KEM in 3.6.0, turned the hybrid on by default in 3.7.0 and put it ahead of every classical curve in 3.15.0; wolfSSL carried it behind --enable-experimental until 5.9.1; Firefox did TLS 1.3 in 132 and HTTP/3 in 135. Others depend on what is underneath them: .NET 10's ML-KEM types need OpenSSL 3.5 or newer or Windows CNG with post-quantum support, pyca/cryptography needed AWS-LC or BoringSSL until 48.0.0, and what Node.js offers in a handshake comes from the OpenSSL it was built against rather than from its own changelog. The group name on the wire is X25519MLKEM768 in TLS 1.3 and mlkem768x25519-sha256 in SSH, which is why a search for one finds nothing about the other. One product a reader will look for is deliberately absent rather than guessed: Safari, whose WebKit release notes for the versions in question say nothing about ML-KEM in the text an automated reader is served. The JDK is the row where secondary sources disagree most, and it is answered here from the JDK's own code rather than from anybody's summary: java.security.spec.NamedParameterSpec tags ML_KEM_512, ML_KEM_768 and ML_KEM_1024 "@since 24", while Oracle's and OpenJDK's release-note pages, and even the Internet Archive's copy of JEP 496, all return 403 to an automated reader.

**25 records.** Canonical, always-current version: [https://referencesource.org/ml-kem-support-by-release/](https://referencesource.org/ml-kem-support-by-release/)

| | |
|---|---|
| Last verified | 2026-12-31 |
| Re-check due | 2027-03-14 |
| Records | 25 |
| Machine-readable | [`data.json`](data.json) · [changes feed](https://referencesource.org/ml-kem-support-by-release/changes.xml) |

Every record carries `source` (the page it came from) and `source_quote` (the exact line on that page which states it), so any value here can be checked without asking us. Where a source does not state something the row is omitted rather than guessed.

**Licence position for this dataset.** quoted from each project's own release notes

---

Snapshot of [referencesource.org](https://referencesource.org/ml-kem-support-by-release/), which is canonical and re-verified on a schedule. If a record here is wrong, that is worth more to us than one that is right — please open an issue.
