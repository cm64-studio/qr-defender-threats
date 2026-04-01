# QR Defender — Safe Domain Database

Open-source safe domain list for [QR Defender](https://github.com/cm64-studio) — the QR scanner that protects you.

## How it works

QR Defender flips the security model: instead of trying to list every dangerous site (impossible), we list what's **safe** (finite, knowable).

- Scan a QR code pointing to `instagram.com`? Instant green light.
- Scan one pointing to `mercadolibre.tywo.co`? That's not on the safe list — proceed with caution.
- Heuristics catch brand impersonation, IP addresses, suspicious TLDs, and more.

## Files

- `safelist.json` — verified safe domains (fetched by the app via CM64 bridge)
- `threats.json` — legacy threat patterns (community-reported)

## The safe list is the moat

Anyone can build a QR scanner. Nobody else has a community-curated safe list that grows with every user.

## Contributing

Know a legitimate domain that should be on the safe list? Open a PR adding it to `safelist.json`.

Report a dangerous QR? Use the **Report** button in the app — it goes to our review queue.

## License

Public domain. This database exists to protect people.
