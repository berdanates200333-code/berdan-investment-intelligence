# Research-Monitor – 18.12.2026 11:22 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 137.77 USD | – | – | – | – | 0/0/38 |
| [AMD](../../research/db/companies/AMD.md) | 507.18 USD | – | – | – | – | 0/0/17 |
| [MSFT](../../research/db/companies/MSFT.md) | 439.20 USD | – | – | – | – | 0/0/6 |

## Neue wichtige Ereignisse
- keine

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 119 abgerufen, 38 neu, 31 Dubletten verworfen
- AMD: 117 abgerufen, 17 neu, 26 Dubletten verworfen
- MSFT: 20 abgerufen, 6 neu, 2 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 131 Läufen)
- `news_google:MSFT`: HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=Microsoft+stock+OR+MSFT+OR+%22Microsoft+earnings%22+OR+Azure+when:2d&hl=en-US&gl=US&ceid=US:en (seit 1 Läufen)
