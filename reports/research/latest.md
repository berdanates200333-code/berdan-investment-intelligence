# Research-Monitor – 21.12.2026 13:02 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 141.22 USD | – | – | – | – | 0/2/59 |
| [AMD](../../research/db/companies/AMD.md) | 512.84 USD | – | – | – | – | 0/0/13 |
| [MSFT](../../research/db/companies/MSFT.md) | 452.15 USD | – | – | – | – | 0/0/18 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-21: [Why Nvidia Stock Is Rising After Senate Passes Chip Export Curbs](https://news.google.com/rss/articles/CBMiigFBVV95cUxNNE1oNnhDdTdNSHltcVZJTzVZNFYyNkhwc2t4NkNWRUxkeTFvVk0ycW5HR0Q4QUVkdFpic2pKTnUxWUpfTWJrbF9Rb2FjS2s2TERKbk9DX29WLXh5MWRuMFZFaDdMS3BuQk5iRmhoemppM1VWeEhNOS1VOGJoekhUYzBzSFYwZ0sycEE?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['export'] in etabliertem Medium
- **mittel** NVDA 2026-12-20: [Senate approves AI chip export control bills amid Nvidia scandal, sends to House](https://news.google.com/rss/articles/CBMingFBVV95cUxNSlBMeVdRTERMd1AtVnJTMEFlSHJ3Z0JwOFo2bGhMby11V0xtUWtzSzZ3UGxiT0pBVVlfc045d19sakEtaVZXb2RKNDIwcmFIVVpZZE9XRjFuVXo0QzJzaDZPUzRnMzdQaThyeHAwUFRncUZNNWkycjJXT0x6dkxhQ21QYVU1ZFlPaTR5ckFvRWlWNkkydEt1a01HRmphZ9IBowFBVV95cUxORGNHUkhkZXl1aWZzYW9WNFlIdlF0bGwtMFQwT1Q2OUp5R3RLQjk1WUtxck9fcG85enA1UFpPRUJYM2pSOW9fSzdpbDhYWU5tQ0lQc08xVzEwOEF6eDZLTHQzekJoZXE4a0RhOFZSZWNHTEN1RGFQVXNYUXphQzJxRHFRbmx2eGZHTFhybE84YmhadHlPWGZkSEZJemVPUDFxRjVn?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['export'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 118 abgerufen, 61 neu, 36 Dubletten verworfen
- AMD: 42 abgerufen, 13 neu, 7 Dubletten verworfen
- MSFT: 18 abgerufen, 18 neu, 0 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 140 Läufen)
- `news_google:MSFT`: HTTPError: 429 Client Error: Too Many Requests for url: https://news.google.com/rss/search?q=Microsoft+stock+OR+MSFT+OR+%22Microsoft+earnings%22+OR+Azure+when:2d&hl=en-US&gl=US&ceid=US:en (seit 1 Läufen)
