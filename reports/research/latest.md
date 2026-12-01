# Research-Monitor – 01.12.2026 23:55 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 156.67 USD | – | – | – | – | 0/1/108 |
| [AMD](../../research/db/companies/AMD.md) | 463.70 USD | – | – | – | – | 0/1/71 |
| [MSFT](../../research/db/companies/MSFT.md) | 475.46 USD | – | – | – | – | 0/0/70 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-01: [NVIDIA and AWS Bring Vera Rubin to General Availability on Amazon EC2, Advancing Agentic and Physical AI](https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/) – offiziell (Unternehmensmitteilung, Primärquelle); Regel: offizielle Mitteilung mit wesentlichem Schlüsselwort
- **mittel** AMD 2026-12-01: [Kursbewegung +8.4 % am 2026-12-01](https://finance.yahoo.com/quote/AMD) – Marktdaten, inoffiziell, ohne Zweitquelle; Regel: Tagesbewegung ≥ 8 %

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 116 abgerufen, 90 neu, 20 Dubletten verworfen
- AMD: 105 abgerufen, 71 neu, 13 Dubletten verworfen
- MSFT: 118 abgerufen, 70 neu, 17 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 96 Läufen)
