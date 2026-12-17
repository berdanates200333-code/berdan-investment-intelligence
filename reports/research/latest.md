# Research-Monitor – 17.12.2026 11:42 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 123.28 USD | – | – | – | – | 0/0/47 |
| [AMD](../../research/db/companies/AMD.md) | 454.45 USD | – | – | – | – | 0/1/19 |
| [MSFT](../../research/db/companies/MSFT.md) | 422.29 USD | – | – | – | – | 0/0/28 |

## Neue wichtige Ereignisse
- **mittel** AMD 2026-12-16: [Kursbewegung +9.3 % am 2026-12-16](https://finance.yahoo.com/quote/AMD) – Marktdaten, inoffiziell, ohne Zweitquelle; Regel: Tagesbewegung ≥ 8 %

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 117 abgerufen, 47 neu, 22 Dubletten verworfen
- AMD: 106 abgerufen, 19 neu, 19 Dubletten verworfen
- MSFT: 119 abgerufen, 28 neu, 26 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 128 Läufen)
