## Published security advisories

| # | Project | Advisory | CVE | Vulnerability | Severity |
|---|---------|----------|-----|---------------|----------|
| 1 | pdfcpu | [GHSA-vwmc-mhq7-fqhc](https://github.com/pdfcpu/pdfcpu/security/advisories/GHSA-vwmc-mhq7-fqhc) | — | Exponential-time validation of shared resource graphs (`validate`) | Medium 6.5 (DoS) |
| 2 | pdfcpu | [GHSA-gx4m-7r76-vpww](https://github.com/pdfcpu/pdfcpu/security/advisories/GHSA-gx4m-7r76-vpww) | — | Unbounded page-slice allocation from attacker page number (`create`, `form fill`) | Medium 6.5 (DoS) |
| 3 | pdfcpu | [GHSA-2623-w998-vcr4](https://github.com/pdfcpu/pdfcpu/security/advisories/GHSA-2623-w998-vcr4) | — | Uncontrolled recursion walking object graphs (crash) | Medium 6.5 (DoS) |
| 4 | pdfcpu | [GHSA-pr6x-vqwr-4hj2](https://github.com/pdfcpu/pdfcpu/security/advisories/GHSA-pr6x-vqwr-4hj2) | — | Duplicate cross-reference offsets → repeated stream copies, memory exhaustion | Medium 6.5 (DoS) |
| 5 | pdfcpu | [GHSA-cphg-88q6-whwh](https://github.com/pdfcpu/pdfcpu/security/advisories/GHSA-cphg-88q6-whwh) | — | Unbounded CPU/memory from attacker-chosen table dimensions (`create`) | Medium 6.5 (DoS) |
| 6 | pdfcpu | [GHSA-p2r6-9jcq-fp7v](https://github.com/pdfcpu/pdfcpu/security/advisories/GHSA-p2r6-9jcq-fp7v) | — | Unbounded allocation from attacker-chosen bookmark page number (`split`) | Medium 6.5 (DoS) |
| 7 | pdfcpu | [GHSA-g5q6-53hx-f68j](https://github.com/pdfcpu/pdfcpu/security/advisories/GHSA-g5q6-53hx-f68j) | — | Unbounded CPU/memory from attacker-chosen page size (`poster`) | Medium 6.5 (DoS) |
| 8 | pdfcpu | [GHSA-8pv5-h3hv-xhc9](https://github.com/pdfcpu/pdfcpu/security/advisories/GHSA-8pv5-h3hv-xhc9) | — | Exponential-time object comparison of shared reference graphs (`optimize`) | Medium 6.5 (DoS) |
| 9 | rsyslog | [GHSA-f9hg-rj32-693x](https://github.com/rsyslog/rsyslog/security/advisories/GHSA-f9hg-rj32-693x) | CVE-2026-129833 | mmanon stack buffer overflow while anonymizing embedded IPv4-in-IPv6 text | High 7.5 (overflow) |
| 10 | rsyslog | [GHSA-5pc2-f2v7-5w5p](https://github.com/rsyslog/rsyslog/security/advisories/GHSA-5pc2-f2v7-5w5p) | CVE-2026-129837 | Out-of-bounds read crashes rsyslogd when a template formats a crafted low-year timestamp as a weekday name | High 7.5 (DoS) |
| 11 | rsyslog | [GHSA-cg8j-rwxh-vrg3](https://github.com/rsyslog/rsyslog/security/advisories/GHSA-cg8j-rwxh-vrg3) | CVE-2026-129839 | `option.json` templates emit malformed JSON for quote-only or backslash-only field values | Medium 5.3 (injection) |
| 12 | asyncssh | [GHSA-p2wr-q54c-hg2g](https://github.com/ronf/asyncssh/security/advisories/GHSA-p2wr-q54c-hg2g) | — | ASN.1 DER decoder crash and quadratic-time parsing on untrusted key / X.509 certificate import | High 7.5 (DoS) |
| 13 | asyncssh | [GHSA-8c74-72gh-pqwc](https://github.com/ronf/asyncssh/security/advisories/GHSA-8c74-72gh-pqwc) | — | Attacker-controlled PEM header compiled into a regex → catastrophic backtracking (ReDoS) on key import | High 7.5 (DoS) |
| 14 | LibreDWG | [GHSA-w5cw-g5gp-p6vf](https://github.com/LibreDWG/libredwg/security/advisories/GHSA-w5cw-g5gp-p6vf) | — | Quadratic-time page-map scan decoding a crafted R2007 DWG file | Medium 5.5 (DoS) |
| 15 | LibreDWG | [GHSA-qr3r-4gxg-wmf4](https://github.com/LibreDWG/libredwg/security/advisories/GHSA-qr3r-4gxg-wmf4) | — | Quadratic-time duplicate-handle scan converting a DWG with a large AcDs section | Medium 5.5 (DoS) |
| 16 | jint | [GHSA-7rgm-vqmm-jh8x](https://github.com/sebastienros/jint/security/advisories/GHSA-7rgm-vqmm-jh8x) | — | Uncatchable CLR exceptions from crafted script input crash the host engine | Medium 5.3 (DoS) |
| 17 | OpenImageIO | [GHSA-m4j3-vvxr-9jp7](https://github.com/AcademySoftwareFoundation/OpenImageIO/security/advisories/GHSA-m4j3-vvxr-9jp7) | — | Quadratic-time ICC profile parsing when opening a crafted image | Medium 6.5 (DoS) |
| 18 | OpenImageIO | [GHSA-rx95-hrww-cc3q](https://github.com/AcademySoftwareFoundation/OpenImageIO/security/advisories/GHSA-rx95-hrww-cc3q) | — | Out-of-bounds function-pointer table read and indirect call in `demosaic` on a crafted image | Medium 6.5 (OOB read) |
