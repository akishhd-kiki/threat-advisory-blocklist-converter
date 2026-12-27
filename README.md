# Advisory to blocklist

Turn a threat advisory into the exact blocklist file your EDR or firewall will accept.

Paste the advisory text, pick a target platform, and get a file you can import. No build step, no dependencies, no server.

![The tool with a sample advisory loaded](docs/screenshot.png)

## Why

Advisories arrive as prose, PDFs and email tables, often with defanged indicators. Getting those into a security platform usually means hand-editing a spreadsheet, and every platform wants a different shape. CrowdStrike Falcon rejects CIDR notation entirely and takes bare addresses one per line. Palo Alto EDLs want CIDR preserved. FortiGate wants CLI. This does the conversion and catches the mistakes that cost you an outage.

## Supported targets

| Target | Output | Notes |
| --- | --- | --- |
| CrowdStrike Falcon | Bare addresses, one per line | CIDR auto-expanded; Falcon rejects subnet notation |
| Falcon IOC API | JSON | Body for `POST /iocs/entities/indicators/v1` |
| Microsoft Defender | CSV | Portal import; CIDR unsupported so ranges expand, 500 rows per batch |
| Cortex XDR | CSV | Expiry as epoch milliseconds, 20,000 per file |
| Palo Alto EDL | Plain text | CIDR preserved, ready for an External Dynamic List |
| Firewall rule CSV | CSV | One row per rule, columns you choose |
| FortiGate CLI | Text | `config firewall address` block |
| FortiGate threat feed | Plain text | External block list for External Connectors; CIDR kept, 131,072 entry cap |
| Check Point IoC feed | CSV | Check Point format for `ioc_feeds`; CIDR becomes an IP Range row |
| Splunk ES lookup | CSV | Lookup for the `ip_intel` KV Store collection |
| STIX 2.1 bundle | JSON | Indicator SDOs for a TIP or a sharing partner |
| TAXII 2.1 envelope | JSON | Envelope to POST to a collection yourself |
| Generic JSON | JSON | For a SIEM or TIP |
| Generic CSV | CSV | Spreadsheet review with registrant, ASN and enrichment |

Optional fields — date added, rule name, action, IP protocol, description, severity, expiration, source — grey out when the selected format does not support them.

## Input formats

Paste text, or open a file:

| Input | Handled by |
| --- | --- |
| PDF | Text layer extracted page by page |
| Excel (`.xlsx`, `.xls`) | Every sheet converted to rows |
| Word (`.docx`) | Body text and tables |
| CSV, TSV, TXT, LOG, MD, XML | Read directly |
| STIX 2.1 bundle | Indicator patterns and cyber-observable objects |
| TAXII 2.1 envelope | Same, unwrapped from the envelope |

STIX and TAXII input is detected automatically and the source type is shown above the output. A scanned PDF with no text layer is reported as such rather than silently returning nothing — run OCR on it first.

Parsing happens in the browser using libraries bundled under `vendor/`, loaded only when a file of that type is opened. Nothing is uploaded.

## What it checks

**Defanged input.** `1[.]2[.]3[.]4`, `(.)`, `{.}`, `hxxp://` and `[at]` are read correctly, so you can paste straight from an advisory without cleaning it up.

**Containment.** Host addresses that already fall inside a listed CIDR are identified and dropped. Advisories routinely list both, and importing both wastes indicator quota.

**Ownership and ASN.** Addresses are checked against a reference of major cloud, CDN, hosting and consumer ISP ranges, each carrying its autonomous system number, and sorted into three assessments:

- *Budget hosting* (Contabo, Vultr, Hetzner, DigitalOcean) — range-level blocking is usually safe
- *Shared cloud* (Google, AWS, Azure) — block the single address, never the range
- *Reverse proxy and ISP pools* (Cloudflare, Akamai, Fastly, Comcast, AT&T, Verizon, Charter, BT, Virgin Media, Sky, TalkTalk) — blocking affects unrelated services or your own remote users

Only the critical tier — reverse proxies and ISP pools — is excluded by default. Cloud hosts stay in the output, since blocking a single cloud address is safe; it is widening it to a range that causes damage. The Inspector tab shows every indicator with its registrant, ASN and assessment.

**History.** Record what you exported and the tool tells you, next time, whether an indicator has been seen before — when it was first and last added, how many times, under which action, to which platform, and from which advisory. A *Seen before* count appears beside the other totals as soon as a new advisory is parsed, and the Inspector marks each indicator as new or previously added.

History lives in the browser's own storage, so it works in every deployment and no indicator leaves the machine. Export it to JSON to back it up, move it between machines or keep it in version control; importing merges rather than overwrites, so two analysts can combine their records.

**Upload size.** Expanding a `/17` produces 32,768 indicators. Each target carries its own documented import limit — 500 for Defender, 20,000 for Cortex XDR — and the tool warns when the generated file exceeds it.

**Enrichment join (optional).** Load a CSV or JSON export from VirusTotal, AbuseIPDB, GreyNoise or your own TIP. Rows are matched on an IP column and merged into the description field and the Inspector. The tool does not call those services itself; see Limitations.

## Privacy

Everything runs in the browser. No indicator is uploaded, logged or sent anywhere, and the page makes no network request except for the web font. Document parsing is no exception: the PDF, Excel and Word readers are bundled under `vendor/` rather than loaded from a CDN, precisely so that opening a confidential advisory never reaches the network.

Clone the repository, open `index.html` from disk, and it works fully offline — which is usually what you want when handling live indicators.

## Install

Clone the repository and open `index.html`. That is the whole installation.

Keep `vendor/` beside `index.html`. Without it the tool still works for pasted text, CSV and JSON, but the PDF, Excel and Word buttons will report that the reader is missing.

To host it, enable GitHub Pages under **Settings → Pages → Source: main / (root)**. The single file at the repository root is the site.

## Limitations

- IPv4 only. IPv6 indicators are not extracted.
- A scanned PDF has no text layer, so nothing can be extracted from it. OCR it first.
- pdf.js is pinned to the v3 legacy UMD build deliberately. v4 is ESM-only and spawns a module worker, which strict content-security policies refuse. Do not upgrade it without testing in a sandboxed page.
- Legacy `.xls` support depends on the bundled SheetJS build; `.xlsx` is the reliable path.
- History is per browser and per profile, not shared between users. Clearing site data erases it, so export if it matters. Only the indicators as listed are recorded, never an expansion, and the store is capped at 20,000.
- **No live TAXII client and no live enrichment.** The page makes no outbound requests, so it cannot poll a TAXII server or query a reputation API. Both are handled as files instead: feed it a TAXII envelope, get one back, and join an enrichment export you fetched yourself. This is deliberate — a browser-side tool cannot hold an API key safely, and most TAXII and TI endpoints refuse cross-origin requests anyway.
- The ownership reference is a static table, not a live RDAP lookup — the page makes no outbound calls by design. It catches the common cases; confirm anything unfamiliar against RDAP before blocking. Addresses not in the table are marked as such rather than guessed.
- Cloud providers reassign addresses frequently, so an ownership result reflects the allocation, not who was using the address when the advisory was written.
- Falcon IOC indicators for IPv4 support `detect` and `no_action` only. There is no `prevent` action for an IP indicator, so that layer gives endpoint attribution rather than blocking. Enforce at the network.

## Verification

Each release is checked against real inputs rather than assumed:

- A PDF, an `.xlsx` and a `.docx` advisory, each built with the same indicator set, run through the actual reader code — including defanged indicators inside a Word table
- A 15-page production threat advisory from a financial regulator, driven through the page in a real browser: 13 ranges, 109 hosts, 21 redundant entries, reconciled against a manual count
- Every exporter's output inspected against the vendor's documented column set
- The ownership reference checked for overlapping ranges, which would make classification order-dependent
- History driven in a browser: recorded from one advisory, then a second advisory loaded, and the overlap between them counted correctly

## Contributing

Ranges in the ownership table go out of date. Pull requests that correct or extend them are welcome — include the RDAP record or the provider's published list as justification.

## License

MIT. See [LICENSE](LICENSE).
