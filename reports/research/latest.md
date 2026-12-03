# Research-Monitor – 03.12.2026 05:05 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 151.72 USD | – | – | – | – | 0/0/67 |
| [AMD](../../research/db/companies/AMD.md) | 457.75 USD | – | – | – | – | 0/0/23 |
| [MSFT](../../research/db/companies/MSFT.md) | 476.54 USD | – | – | – | – | 0/1/47 |

## Neue wichtige Ereignisse
- **mittel** MSFT 2026-12-02: [Snowflake lifts annual product revenue forecast, deepens Microsoft partnership](https://news.google.com/rss/articles/CBMioAFBVV95cUxONUQ2WThUUG0zblZMX2ZlT0k4WWFPWHpqMWVWQUNlZXpIVWs3bXZIUW5Mb0NkMF9PYjRPcVV2aENJUGFfV2NXTGljZ0MyZ1NBTThYUnVXVFZTWHdONW1Bc1VVNUpwSGFaem1pakRHbm96TmFFd0pzYnZkczhVYjdjMFJlaGRVLW5DMzIwRkREMHRRR2FkdEw2THBEN0oxMTBL?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['forecast', 'partnership'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 114 abgerufen, 65 neu, 17 Dubletten verworfen
- AMD: 80 abgerufen, 23 neu, 14 Dubletten verworfen
- MSFT: 118 abgerufen, 48 neu, 22 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 98 Läufen)
