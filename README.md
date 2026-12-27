## Screenshot

![Threat Advisory to Blocklist Converter](docs/screenshot.png)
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
| Palo Alto EDL | Plain text | CIDR preserved, ready for an External Dynamic List |
| Firewall rule CSV | CSV | One row per rule, columns you choose |
| FortiGate CLI | Text | `config firewall address` block |
| Generic JSON | JSON | For a SIEM or TIP |
| Generic CSV | CSV | Spreadsheet review, includes a registrant column |

Optional fields — date added, rule name, action, IP protocol, description, severity, expiration, source — grey out when the selected format does not support them.

## What it checks

**Defanged input.** `1[.]2[.]3[.]4`, `(.)`, `{.}`, `hxxp://` and `[at]` are read correctly, so you can paste straight from an advisory without cleaning it up.

**Containment.** Host addresses that already fall inside a listed CIDR are identified and dropped. Advisories routinely list both, and importing both wastes indicator quota.

**Ownership.** Addresses are checked against a reference of major cloud, CDN, hosting and consumer ISP ranges, and sorted into three assessments:

- *Budget hosting* (Contabo, Vultr, Hetzner, DigitalOcean) — range-level blocking is usually safe
- *Shared cloud* (Google, AWS, Azure) — block the single address, never the range
- *Reverse proxy and ISP pools* (Cloudflare, Akamai, Fastly, Comcast, AT&T, Verizon, Charter, BT, Virgin Media, Sky, TalkTalk) — blocking affects unrelated services or your own remote users

Flagged addresses are excluded by default. The Inspector tab shows every indicator with its registrant and assessment.

**Upload size.** Expanding a `/17` produces 32,768 indicators. Past 10,000 entries the tool warns, because most consoles ingest around 1,000 per minute and reject very large files.

## Privacy

Everything runs in the browser. No indicator is uploaded, logged or sent anywhere, and the page makes no network requests except for the web font. Download the HTML file and open it directly from disk and it works offline with no network at all, which is usually what you want when handling live indicators.

## Install

Clone the repository and open `index.html`. That is the whole installation.

To host it, enable GitHub Pages under **Settings → Pages → Source: main / (root)**. The single file at the repository root is the site.

## Limitations

- IPv4 only. IPv6 indicators are not extracted.
- The ownership reference is a static table, not a live RDAP lookup — the page makes no outbound calls by design. It catches the common cases; confirm anything unfamiliar against RDAP before blocking. Addresses not in the table are marked as such rather than guessed.
- Cloud providers reassign addresses frequently, so an ownership result reflects the allocation, not who was using the address when the advisory was written.
- Falcon IOC indicators for IPv4 support `detect` and `no_action` only. There is no `prevent` action for an IP indicator, so that layer gives endpoint attribution rather than blocking. Enforce at the network.

## Contributing

Ranges in the ownership table go out of date. Pull requests that correct or extend them are welcome — include the RDAP record or the provider's published list as justification.

## License

MIT. See [LICENSE](LICENSE).
