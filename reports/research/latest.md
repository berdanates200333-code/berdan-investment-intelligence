# Research-Monitor – 08.12.2026 07:16 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 130.87 USD | – | – | – | – | 0/1/62 |
| [AMD](../../research/db/companies/AMD.md) | 428.69 USD | – | – | – | – | 0/0/32 |
| [MSFT](../../research/db/companies/MSFT.md) | 458.57 USD | – | – | – | – | 0/0/52 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-07: [Stocks Decline, Tesla Shares Slide After SpaceX Merger Talks End](https://news.google.com/rss/articles/CBMiqgFBVV95cUxQNmZpWjFUdmN1RWdVeHhkdFpJVFVhZVdUQVZIaXNPUjRDNEhkZGM1MUJuVWtqYnlrcHpndzNsbTROWGhxclpIblVPcGdNczNVNXRXOHZCRExoYnh5SHlHSGFNeG1USlA3aktxT0Zydzc2R1h5VlpOUlJQU1MyYzV0RzVINkRienVYLXM2b09WUEZzQXlPSzh2VzZFQ1h0dnByREZJVFY1Zktxdw?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['merger'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 117 abgerufen, 61 neu, 31 Dubletten verworfen
- AMD: 68 abgerufen, 32 neu, 19 Dubletten verworfen
- MSFT: 119 abgerufen, 52 neu, 13 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 109 Läufen)
