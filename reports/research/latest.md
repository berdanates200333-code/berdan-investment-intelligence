# Research-Monitor – 02.12.2026 17:00 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 151.61 USD | – | – | – | – | 0/1/89 |
| [AMD](../../research/db/companies/AMD.md) | 458.57 USD | – | – | – | – | 0/0/33 |
| [MSFT](../../research/db/companies/MSFT.md) | 471.99 USD | – | – | – | – | 0/1/57 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-01: [Nvidia CEO statement ahead of congressional testimony](https://news.google.com/rss/articles/CBMimwFBVV95cUxQblNnM2pXdmdUdEprdVZ5UHd1ZkJHVU5GZ2FlRkp3UW1zeHk3LTA5WlR3ckdCZERYajR6WHZuOEFWZkFqRHp6S3B1R0Q5MEZMOU5SUGhOMlg0bXByOTFtOHE5YjJKMG1VeVp0M293WjRCNlBfNExyYnJGeWwtUkZiTVV1QkdtQXl2UUpycHpsVjNPN0xPSjg5bTZLMA?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['ceo'] in etabliertem Medium
- **mittel** MSFT 2026-12-01: [Microsoft Outlook outage could cost nearly $500 million in lost revenue, exec says](https://news.google.com/rss/articles/CBMiggFBVV95cUxNcm8tTjk0dm96cmh0bDZjd05fRGRCLTJmQmlCc2FRMFVlaEN5dGIyVWNmZUpTSWdyMlFPQWIzUXlwWkdXbFRIOW1LcEZjTWFPbllScWtPOUF2YkYyLThLUDJESU85bWFvRlh0bmd0YVJvR0xhTC1qZm96Q0NzVkdOdDZn0gGHAUFVX3lxTE90d1h1clM0bGp1UzM5djZjRXRaYVB2WGlJMU1fbHh4NnVzNS1VQXU5TnRwenBrMWFLVkJQbTRqbDR0Vm5fWURKQWRXaUhsNlpKaVJtY3RmajNkRmRydkRkUG44dm1La29CVThDZFIzd014WG55ZWtEdlRLV1J4Y1Y5ajlkdGpUaw?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['outlook'] in etabliertem Medium

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 119 abgerufen, 89 neu, 15 Dubletten verworfen
- AMD: 84 abgerufen, 32 neu, 13 Dubletten verworfen
- MSFT: 118 abgerufen, 58 neu, 18 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 97 Läufen)
