# Changelog

All notable changes to this project are recorded here.
This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.1] - 2026-12-27

### Fixed
- PDF reading failed wherever a strict content-security policy applied. pdf.js v4 is ESM-only and spawns a module worker, which such a policy refuses; the error surfaced as a misleading "vendor/ folder" message. Swapped to the pdf.js v3 legacy UMD build, which loads as a classic script with a classic worker, and added a blob-worker fallback.
- File-reading errors now distinguish a missing library from a blocked worker instead of blaming the folder layout.

## [1.4.0] - 2026-12-27

### Added
- Indicator history: records each indicator you export with the date, action, target platform and source advisory
- A *Seen before* total alongside the other counts, and a per-indicator new/previously-added marker in the Inspector
- History tab with filtering, JSON export, and import that merges rather than overwrites
- History is held in browser storage, capped at 20,000 indicators, and records indicators as listed rather than expanded

## [1.3.0] - 2026-12-27

### Added
- FortiGate threat feed target: external block list for Security Fabric, CIDR preserved, 131,072 entry cap

### Fixed
- The exclusion filter removed shared cloud hosts along with CDN and ISP addresses, contradicting the tool's own guidance that a single cloud address is safe to block. Only the critical tier is excluded now, so Google, AWS and Azure hosts stay in the output.

## [1.2.0] - 2026-12-27

### Added
- PDF input: text extracted page by page, with a clear message when a PDF has no text layer
- Excel input (`.xlsx`, `.xls`): every sheet converted to rows
- Word input (`.docx`): body text and table cells
- Parser libraries vendored under `vendor/` and loaded on demand, so the tool still makes no network request and runs offline

## [1.1.0] - 2026-12-27

### Added
- STIX 2.1 bundle and TAXII 2.1 envelope as input formats, detected automatically; indicator patterns and cyber-observable objects are both read
- STIX 2.1 bundle export as indicator SDOs
- TAXII 2.1 envelope export
- Microsoft Defender for Endpoint portal CSV, with CIDR expansion and the 500-row batch limit enforced
- Cortex XDR IOC CSV, with epoch-millisecond expiry and the 20,000 limit
- Check Point IoC feed CSV, converting CIDR ranges to native IP Range rows
- Splunk Enterprise Security `ip_intel` lookup CSV
- Autonomous system numbers on every entry in the ownership reference, surfaced in the Inspector, chips and exports
- Optional enrichment join from a CSV or JSON export, matched on an IP column
- Numeric sorting of output, for stable diffs in version control
- Optional provenance comment header for formats that allow comments
- Per-target import limits replacing the single 10,000 threshold

## [1.0.0] - 2026-12-27

First release.

### Added
- Indicator extraction for IPv4 addresses, CIDR ranges, domains, URLs and MD5/SHA1/SHA256 hashes
- Defanged notation handling for `[.]`, `(.)`, `{.}`, `hxxp://` and `[at]`
- Seven output targets: CrowdStrike Falcon, Falcon IOC API, Palo Alto EDL, firewall rule CSV, FortiGate CLI, generic JSON and generic CSV
- Selectable fields: date added, rule name, action, IP protocol, description, severity, expiration and source
- Containment detection for host addresses inside a listed CIDR range
- Ownership reference covering major cloud, CDN, hosting and consumer ISP ranges, with a per-indicator risk assessment
- Upload size warning past 10,000 entries
- Inspector view listing every indicator with registrant and assessment
- Light and dark themes
