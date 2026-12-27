# Changelog

All notable changes to this project are recorded here.
This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2026-12-27

### Fixed
- Target cards and field checkboxes were never drawn on load, so neither could be
  selected until a target changed. Both renderers now run at first paint.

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
