# Research-Monitor – 04.12.2026 05:59 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 150.57 USD | – | – | – | – | 0/2/70 |
| [AMD](../../research/db/companies/AMD.md) | 490.43 USD | – | – | – | – | 0/0/6 |
| [MSFT](../../research/db/companies/MSFT.md) | 467.11 USD | – | – | – | – | 0/0/25 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-03: [U.S. Stocks Mixed After Nvidia CEO’s Senate Testimony](https://news.google.com/rss/articles/CBMimwFBVV95cUxQcy1LQWlvZGlyTkVOOF94VXFDSnhqcmtSSmhiUF93dkhGZU1xemg5OVRiZXhuRFgydjc0OXVVZndRSFAxeUtoSlMwdFJNWXpFUU5VRHlYQ2xaVzBPVmxPZTBXbVgyall0T04xSEJhRmhLVXpEOUVwZDZoWkE1U0F3NTJQZTl3TzlKOVlLd1JQb1luaHAtTl82c1dmZw?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['ceo'] in etabliertem Medium
- **mittel** NVDA 2026-12-04: [Live Updates: Nvidia CEO Jensen Huang Grilled in Senate Testimony](https://news.google.com/rss/articles/CBMigwFBVV95cUxNalZ6VWpwUm9vdWFOTjhYYTRzTFlFWEpubWczWmhJWnRIcXBsRUJKTDFacWpROHhxOGFIdkRzampST1N3QzFZTUJlQ3ZSblFLeU9MdU5DUzlhMjgxT2ZGQ05WSXZUWWNXdmx5OTBoLW1oYkNoTWJvTkxjblJjY3ByN2ZHcw?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['ceo'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 117 abgerufen, 70 neu, 16 Dubletten verworfen
- AMD: 56 abgerufen, 6 neu, 8 Dubletten verworfen
- MSFT: 116 abgerufen, 25 neu, 21 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 100 Läufen)
