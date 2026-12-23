# Research-Monitor – 23.12.2026 01:42 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 141.44 USD | – | – | – | – | 0/1/76 |
| [AMD](../../research/db/companies/AMD.md) | 504.94 USD | – | – | – | – | 0/0/53 |
| [MSFT](../../research/db/companies/MSFT.md) | 458.76 USD | – | – | – | – | 0/0/57 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-22: [Nvidia Downgrade, Chip-Trade Restrictions Weigh on Tech Stocks](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNNW1McVhOQTR4ZFJBWmVMeXJTNWxyanZlLUtYSEZpZm1oc1g4WF9ESFZ3SmpPMWEwMk9lUXo1QTVpZXEzNmFnY2FNU0ZfdUhYTFpJY096NlplU21xWDh0ODhrR3p4Wm9VZWczaXhCbG1haU1YdTdXRWdmRXhwdERiRGpweXFEejg1U3B2X0U2T3ptbEFodGhyeVdRbkF2SzlybFVqY0taZXVLdw?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['downgrade'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 120 abgerufen, 77 neu, 26 Dubletten verworfen
- AMD: 96 abgerufen, 53 neu, 13 Dubletten verworfen
- MSFT: 120 abgerufen, 57 neu, 18 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 143 Läufen)
