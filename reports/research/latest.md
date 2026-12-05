# Research-Monitor – 05.12.2026 14:25 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 138.81 USD | – | – | – | – | 0/1/41 |
| [AMD](../../research/db/companies/AMD.md) | 451.14 USD | – | – | – | – | 0/0/8 |
| [MSFT](../../research/db/companies/MSFT.md) | 450.00 USD | – | – | – | – | 0/0/25 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-04: [Nvidia’s stock falls further as 10-Q filing is delayed due to ‘material weaknesses’ in its protocols](https://news.google.com/rss/articles/CBMiwgFBVV95cUxObHhUVGM5TExmaWp6VWJGSG8zdDdpc0FkS0xHaDRVSUgyWE02bVNfLXJtVkhhb094T3BmYzV1Q0FidFJ4R1JQSW9iNHp1LTRGNURpT0NaOThTczU0MHBFMlJKNC1ZZ3NwYmEzdzR6TG5uOHVFUGszbjBQR3gtTW5aNkhOUDBib2JRSXliRFZySndBeFpmcTBtYmVvWXozODdfbVZzRW9SZ3prSmUxOVNLQThWSVVLa2F4QjBSUFI2d0x4UQ?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['delay'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 120 abgerufen, 42 neu, 18 Dubletten verworfen
- AMD: 85 abgerufen, 8 neu, 20 Dubletten verworfen
- MSFT: 120 abgerufen, 25 neu, 21 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 104 Läufen)
