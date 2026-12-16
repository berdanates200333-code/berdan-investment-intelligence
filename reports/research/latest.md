# Research-Monitor – 16.12.2026 01:15 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 123.62 USD | – | – | – | – | 0/0/57 |
| [AMD](../../research/db/companies/AMD.md) | 408.50 USD | – | – | – | – | 0/0/28 |
| [MSFT](../../research/db/companies/MSFT.md) | 428.19 USD | – | – | – | – | 0/0/18 |

## Neue wichtige Ereignisse
- keine

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 114 abgerufen, 57 neu, 27 Dubletten verworfen
- AMD: 82 abgerufen, 28 neu, 16 Dubletten verworfen
- MSFT: 20 abgerufen, 18 neu, 2 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 124 Läufen)
- `news_google:MSFT`: HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=Microsoft+stock+OR+MSFT+OR+%22Microsoft+earnings%22+OR+Azure+when:2d&hl=en-US&gl=US&ceid=US:en (seit 1 Läufen)
