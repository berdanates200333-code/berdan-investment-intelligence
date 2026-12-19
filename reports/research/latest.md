# Research-Monitor – 19.12.2026 17:08 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 141.22 USD | – | – | – | – | 0/1/31 |
| [AMD](../../research/db/companies/AMD.md) | 512.84 USD | – | – | – | – | 0/0/6 |
| [MSFT](../../research/db/companies/MSFT.md) | 452.15 USD | – | – | – | – | 0/0/13 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-17: [Nvidia’s stock books its biggest gain since the day of Jensen Huang’s return as CEO](https://news.google.com/rss/articles/CBMixgFBVV95cUxOSm1HaW5GRVNtS25BckNKdG5zRk1xU1hwMzEtYlRlUjc1Qm9Bb2czTEI3WTFTWV9yY3lxQlNLbTA1UzluUURBa1BWTHJHS0Rzb084VXNUVHVHUWFsNDZjLTFPbG9XaTJQbU5lb081NFZuSmtVLTJON25TNWpwQWZCNl9jMkctSS04VDl2ODdFMjV4TGd5bElvY3pGTnVXUDdHcmNVSVRjSzBBdDRKRHVWdm55dlFLZXNtREZUNWtsU2xsUUQ1aHc?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['ceo'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 120 abgerufen, 32 neu, 46 Dubletten verworfen
- AMD: 90 abgerufen, 6 neu, 20 Dubletten verworfen
- MSFT: 111 abgerufen, 13 neu, 23 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 135 Läufen)
