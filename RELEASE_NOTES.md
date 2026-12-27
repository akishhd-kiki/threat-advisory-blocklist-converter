# v1.4.1

## Fixed: PDF reading under a strict content-security policy

PDFs failed to open anywhere a strict CSP applies, reporting that the `vendor/` folder was missing when it was present and correctly served.

The cause was the pdf.js build. v4 is ESM-only and starts its worker as a module worker, which such a policy refuses; pdf.js then falls back to a dynamic import whose failure text the error handler misread as a missing file. The tool now uses the pdf.js v3 legacy UMD build — a classic script with a classic worker — and falls back to a blob worker where even that is refused.

Error messages now tell a missing library apart from a blocked worker.

---

# v1.4.0

## Indicator history

A converter forgets everything between advisories. This one no longer does.

Record what you exported, and the next advisory tells you what you have seen before: when an indicator was first and last added, how many times, under which action, to which platform, and from which advisory. A **Seen before** count sits beside the other totals, and the Inspector marks every indicator as new or previously added.

That answers the question that actually matters when a second advisory lands: which of these are already blocked, and did we block or only monitor them?

**Where it lives.** Browser storage, not a server and not a hosted database. That keeps it working identically in a hosted page, on GitHub Pages and offline from `file://`, and no indicator leaves the machine. Export to JSON to back it up, move it between machines or keep it in version control. Import merges rather than overwrites, so two analysts can combine records.

It stores indicators as listed, never expanded — a `/17` would otherwise fill the store with 32,768 rows — and caps at 20,000.

---

# v1.3.0

## New

**FortiGate threat feed.** The external block list format for Security Fabric → External Connectors, alongside the existing FortiGate CLI target. Subnets stay as CIDR and the 131,072 entry cap is enforced.

## Fixed

**Cloud hosts were being dropped.** The exclusion filter removed every non-hosting address, including Google, AWS and Azure hosts — while the Inspector told you a single cloud address was safe to block. It contradicted itself and silently discarded most indicators in a cloud-heavy advisory. Only reverse proxies and ISP pools are excluded now.

On a 15-page regulator advisory this was the difference between 82 addresses removed and 4.

---

# v1.2.0

Reads advisories as they actually arrive: PDF, Excel and Word.

## New in this release

**PDF, Excel and Word input.** Open the file directly instead of copying indicators out of it. PDFs are read page by page from the text layer, Excel workbooks sheet by sheet, Word documents including table cells. Defanged indicators inside a Word table or a PDF are refanged as normal.

**The readers are bundled, not fetched.** pdf.js, SheetJS and mammoth sit under `vendor/` and load only when you open a file of that type. The tool still makes no network request of any kind, which is the point — opening a confidential advisory should not touch the network. It continues to run fully offline from `file://`.

**A scanned PDF** is reported as having no text layer rather than silently producing nothing.

---

# v1.1.0

Adds threat-intelligence interchange and four more platform exporters.

## New in this release

**STIX 2.1 and TAXII 2.1, both directions.** Paste a STIX bundle or a TAXII envelope and it is detected and parsed automatically — indicator patterns and cyber-observable objects alike. Export either format to hand to a TIP or a sharing partner.

**Four new targets:** Microsoft Defender for Endpoint, Cortex XDR, Check Point IoC feed and Splunk Enterprise Security. Each follows its platform's documented format rather than a generic CSV — Defender expands CIDR because the portal rejects subnet notation and caps batches at 500, Cortex XDR takes epoch-millisecond expiry, and Check Point converts a CIDR into a native `first-last` IP Range row.

**ASN on every indicator**, shown in the Inspector and written into the exports.

**Enrichment join.** Load a CSV or JSON export from VirusTotal, AbuseIPDB, GreyNoise or your own TIP and it is matched on an IP column and merged into the descriptions and the Inspector.

**Numeric sorting** and an optional provenance comment header, so generated files diff cleanly in version control.

### A deliberate omission

There is no live TAXII polling and no live reputation lookup. The page makes no outbound requests at all, which is what lets it run offline from `file://` with live indicators. A browser-side tool cannot hold an API key safely, and most TAXII and TI endpoints refuse cross-origin requests regardless. Both are handled as files instead.

---

# v1.0.0

First release.

A single-page tool that turns a threat advisory into the blocklist file your EDR or firewall will actually accept. Paste the advisory, pick a target, copy or download the result. No build step, no dependencies, no server, and nothing leaves the browser.

## Why this exists

Advisories arrive as prose, PDFs and email tables, usually with defanged indicators. Every platform then wants a different shape. CrowdStrike Falcon rejects CIDR notation outright and takes bare addresses one per line. Palo Alto EDLs want CIDR preserved. FortiGate wants CLI. The gap between the advisory and the import is a spreadsheet and an hour, and the mistakes made there are the expensive kind.

## Targets

| Target | Output |
| --- | --- |
| CrowdStrike Falcon | Bare addresses, one per line, CIDR auto-expanded |
| Falcon IOC API | JSON body for `POST /iocs/entities/indicators/v1` |
| Palo Alto EDL | Plain list with CIDR intact |
| Firewall rule CSV | One row per rule, columns you choose |
| FortiGate CLI | `config firewall address` block |
| Generic JSON | Structured records for a SIEM or TIP |
| Generic CSV | Spreadsheet review with a registrant column |

Optional fields — date added, rule name, action, IP protocol, description, severity, expiration, source — grey out when the chosen format does not support them.

## Three checks before you import

**Containment.** Host addresses already inside a listed CIDR are found and dropped. Advisories routinely list both, and importing both wastes indicator quota for no coverage.

**Ownership.** Every address is checked against a reference of cloud, CDN, hosting and consumer ISP ranges, then sorted:

- Budget hosting such as Contabo, Vultr, Hetzner and DigitalOcean — range-level blocking is usually safe
- Shared cloud such as Google, AWS and Azure — block the host, never the range
- Reverse proxies and ISP pools such as Cloudflare, Akamai, Comcast, AT&T, Verizon, BT, Virgin Media and Sky — blocking hits unrelated services, or your own remote users

Flagged addresses are excluded by default. The Inspector lists every indicator with its registrant and assessment.

**Upload size.** A `/17` expands to 32,768 indicators. Past 10,000 the tool warns, because most consoles ingest around 1,000 a minute and reject very large files.

## Running it

Download `index.html` and open it. That is the installation.

It works from `file://` with no network, which is usually what you want when handling live indicators — no indicator is uploaded, logged or transmitted anywhere.

To host it, enable GitHub Pages with source `main` / root.

## Known limitations

- IPv4 only; IPv6 indicators are not extracted
- The ownership reference is a static table, not a live RDAP lookup, since the page makes no outbound calls by design. It catches common cases. Confirm anything unfamiliar against RDAP before blocking, and note that addresses outside the table are marked unknown rather than guessed
- Cloud providers reassign addresses often, so a result reflects the current allocation, not who held the address when the advisory was written
- Falcon IOC entries for IPv4 support `detect` and `no_action` only. There is no `prevent` action for an IP indicator, so that layer provides endpoint attribution, not blocking. Enforce at the network

## Contributing

Ownership ranges go stale. Pull requests correcting or extending them are welcome — please include the RDAP record or the provider's published list.
