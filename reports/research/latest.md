# Research-Monitor – 30.11.2026 22:42 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 152.55 USD | – | – | – | – | 0/1/80 |
| [AMD](../../research/db/companies/AMD.md) | 427.78 USD | – | – | – | – | 0/0/39 |
| [MSFT](../../research/db/companies/MSFT.md) | 487.20 USD | – | – | – | – | 0/0/52 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-11-30: [NVIDIA Announces Expanded National Security and Export Controls Compliance Programs](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) – offiziell (Unternehmensmitteilung, Primärquelle); Regel: offizielle Mitteilung mit wesentlichem Schlüsselwort

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 117 abgerufen, 79 neu, 12 Dubletten verworfen
- AMD: 59 abgerufen, 39 neu, 8 Dubletten verworfen
- MSFT: 104 abgerufen, 52 neu, 11 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 95 Läufen)
