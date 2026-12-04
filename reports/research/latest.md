# Research-Monitor – 04.12.2026 20:54 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 138.18 USD | – | – | – | – | 0/1/77 |
| [AMD](../../research/db/companies/AMD.md) | 452.39 USD | – | – | – | – | 0/0/38 |
| [MSFT](../../research/db/companies/MSFT.md) | 449.61 USD | – | – | – | – | 0/0/44 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-04: [Kursbewegung -8.2 % am 2026-12-04](https://finance.yahoo.com/quote/NVDA) – Marktdaten, inoffiziell, ohne Zweitquelle; Regel: Tagesbewegung ≥ 8 %

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 117 abgerufen, 77 neu, 15 Dubletten verworfen
- AMD: 73 abgerufen, 38 neu, 13 Dubletten verworfen
- MSFT: 113 abgerufen, 44 neu, 25 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 102 Läufen)
