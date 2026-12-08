# Research-Monitor – 08.12.2026 16:46 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 129.32 USD | – | – | – | – | 0/1/65 |
| [AMD](../../research/db/companies/AMD.md) | 416.82 USD | – | – | – | – | 0/0/27 |
| [MSFT](../../research/db/companies/MSFT.md) | 468.59 USD | – | – | – | – | 0/1/77 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-08: [Nvidia is scrambling to beat an SEC filing deadline. History says late filers see their stocks struggle.](https://news.google.com/rss/articles/CBMi3gFBVV95cUxPSi1yeDlRYjhHRkMwSUJvay1sOUdaT0U1dWF6X3hMU1d3ck43UFhweURCeDd0b0dhNEFFTmJxMUJXSlNfQ18xMmFqQ0tOVTlqRnZleFl5ZTJBRnpRZFQxVW1NM1pMX195U1J4ZVB4YlpWRXdpbkdlZEVYRzYwRjdSdFhJTUEzUDRJNWNKN2pDMGl3bmxNSksyellsaWN6c1pCZDhqY09fQXBQMms2OEg0R2xReWxKNXZ0RUNFRUc0VGhobTE0Yld5cUdRR29hNTVVTmtKSExKdGFGYUFDenc?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['sec'] in etabliertem Medium
- **mittel** MSFT 2026-12-08: [Amazon, Microsoft ordered to comply with EU’s Big Tech gatekeeper rules](https://news.google.com/rss/articles/CBMirAFBVV95cUxNa25VNVRiQ25vMXkzUjBYMVZXZTBXZ3RVdzlUMVJJWU41anljSExhSlpvWlk2bEstcjFHNWM2STFqVV81Y1hnUzRJVnpTWDlDcDVCNmpma1dGLW81MjhIbmVXYUxaTUJmRzV0clpWQW5QQUVGX0Frem16WXg3Y0ZrbG1NcGRqYThIMXNpRmJCN0xrbUxhakdNZE1IZHpwLURCUHBwSDhYN0Q2a1JT?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['order'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 119 abgerufen, 65 neu, 20 Dubletten verworfen
- AMD: 82 abgerufen, 27 neu, 22 Dubletten verworfen
- MSFT: 118 abgerufen, 78 neu, 18 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 110 Läufen)
