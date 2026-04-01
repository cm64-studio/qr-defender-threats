# QR Defender Threats

Open-source threat database for [QR Defender](https://github.com/cm64-studio/qr-defender) — the QR scanner that protects you.

## How it works

Every QR Defender app fetches this database on startup. When you scan a QR code, it's checked against known threats and suspicious patterns **before** you open the link.

## Structure

- `threats.json` — the database (domains + regex patterns)
- Each threat has: `domain`, `risk` level, `reason`, date `reported`, and `reports` count

## Risk levels

| Level | Meaning |
|-------|---------|
| SAFE | No threats detected |
| LOW | Minor concerns (HTTP, shortened URLs) |
| MEDIUM | Proceed with caution |
| HIGH | High risk — scams, suspicious patterns |
| CRITICAL | Dangerous — blocked by the app |

## Report a threat

Found a dangerous QR code? Report it directly from the app — tap the **Report** button after scanning. Your report is reviewed and added to the database, protecting everyone.

## Contributing

PRs welcome. Add threats to `threats.json` following the existing format.

## License

Public domain. This database exists to protect people.
