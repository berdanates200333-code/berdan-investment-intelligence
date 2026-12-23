# Research-Monitor – 23.12.2026 12:22 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 141.44 USD | – | – | – | – | 0/0/20 |
| [AMD](../../research/db/companies/AMD.md) | 504.94 USD | – | – | – | – | 0/0/20 |
| [MSFT](../../research/db/companies/MSFT.md) | 458.76 USD | – | – | – | – | 0/0/22 |

## Neue wichtige Ereignisse
- keine

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 20 abgerufen, 20 neu, 0 Dubletten verworfen
- AMD: 103 abgerufen, 20 neu, 15 Dubletten verworfen
- MSFT: 120 abgerufen, 22 neu, 19 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 144 Läufen)
- `news_google:NVDA`: HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=NVIDIA+OR+NVDA+stock+when:2d&hl=en-US&gl=US&ceid=US:en (seit 1 Läufen)
