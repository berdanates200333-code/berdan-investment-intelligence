# Research-Monitor – 11.12.2026 22:00 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 127.53 USD | – | – | – | – | 0/1/71 |
| [AMD](../../research/db/companies/AMD.md) | 420.28 USD | – | – | – | – | 0/0/34 |
| [MSFT](../../research/db/companies/MSFT.md) | 439.91 USD | – | – | – | – | 0/0/52 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-11: [What Past CEO Scandals Say About Nvidia’s Future](https://news.google.com/rss/articles/CBMilgFBVV95cUxPanB3MERlSFo0V0ktRDh5SDd1OFdzUm4zcFpCVVpzUldlaFdpWFVsN3BaQkdscFVUZC1aMlpFSGVpTWtfT0hZX3BBVnJwMG40YW5mOUluMG1CbVczOVRERjVmTnF4Yk9pX1ZHM0VnNURldzJycEw1UW5OejJhTTZoVFQ5ZzFPQllhTzY1OS1LQnJscHVmeVE?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['ceo'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 117 abgerufen, 72 neu, 20 Dubletten verworfen
- AMD: 81 abgerufen, 34 neu, 15 Dubletten verworfen
- MSFT: 119 abgerufen, 52 neu, 16 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 116 Läufen)
