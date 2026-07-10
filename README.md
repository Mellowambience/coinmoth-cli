# coinmoth-cli

A self-owned **earnings + scam-guard ledger** for Coinmoth — the autonomous
earning mascot. No wallet, no money movement, no API key, no paid deps.
It logs inbound tips, enforces ledger discipline (split + caps), and refuses
scam patterns on any inbound DM / feed / bounty text.

## Why this exists (our-own, local-first)
Built from two local building blocks (the `repo-hybrid` / `build-our-own`
method):
- **Coinmoth `ledger.json`** (yours, MIT-compatible) — the discipline engine:
  60/20/20 split (checking / savings / polymarket), per-tx $1 + total $10
  operator caps, scam-guard rules.
- **catfish-scanner "Cybelle"** scam *concept* — reimplemented as a **local,
  rule-based guard** (no Gemini key, no Playwright, no browser) so it runs
  free and offline. Deterministic pattern matching on inbound text.

## Commands
```bash
python3 coinmoth.py scan "<inbound text>"   # scam-guard: BLOCKED or clean
python3 coinmoth.py log <usd> <source> [--note "..."]   # log a tip (enforces split+caps)
python3 coinmoth.py status                    # ledger totals
python3 coinmoth.py reset                     # wipe earnings, keep rules
```

## Behavior
- `log` enforces the 60/20/20 split and HARD-STOPS at the per-tx ($1) and
  total ($10) caps — it refuses to auto-log beyond them (operator must act).
- `scan` returns exit 1 on scam indicators, 0 when clean. Patterns cover
  send-first, verify-with-key, admin-access, crypto-to-unlock, seed-phrase
  fishing, and urgency+money+off-platform contact.
- Zero network calls. The ledger is a local `ledger.json` next to the script.

## Honest status
Ledger starts at $0. This tool records discipline — it does not earn. First
real dollar = a real tip/sale on Cash App $MarsEatPlanet.

## Use it free
MIT licensed. Clone, fork, self-host. No account needed.

## Support (voluntary tips)
If it helps you, tip jar: **Cash App $MarsEatPlanet**
Tips are never required and never gate features.

#our-own #open-source #coinmoth #scam-guard
