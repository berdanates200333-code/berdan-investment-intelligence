# Research-Monitor – 05.12.2026 03:01 UTC
Regelbasierte Erfassung (Python). Analysen durch Claude stehen in `research/analyses/`.
Quellen: offizielle Newsrooms ✓ · Google News/Yahoo RSS ✓ · SEC EDGAR: inaktiv (Kontaktangabe fehlt)

## Überblick
| Unternehmen | Kurs | Umsatz TTM | Op. Marge | FCF-Marge | Eingepreistes Wachstum | Neue Ereignisse (hoch/mittel/niedrig) |
|---|---|---|---|---|---|---|
| [NVDA](../../research/db/companies/NVDA.md) | 138.81 USD | – | – | – | – | 0/3/34 |
| [AMD](../../research/db/companies/AMD.md) | 451.14 USD | – | – | – | – | 0/1/16 |
| [MSFT](../../research/db/companies/MSFT.md) | 450.00 USD | – | – | – | – | 0/0/27 |

## Neue wichtige Ereignisse
- **mittel** NVDA 2026-12-04: [Nvidia delays 10-Q report, investigates ex-sales chief for relationship with customer](https://news.google.com/rss/articles/CBMilAFBVV95cUxPWTJxWEtmWnludXRFRzQxSFEtVFZXVmN0clEzTkFVRWVUVWoyajJscHEtRVdqTmVkcDNULXdaMVJTUEV6QnNnM25oLUFlSFZucTRQS0ZvZGdaS0hGNEZWOExVMG5fNU1ZTUlDNnIybWZwYlRyMWZmVEoxYnBINk1Lem83aTllbXNMdmxSWnI2T0tudnAx0gGaAUFVX3lxTE50bkU0U2VPYkNaS2p0cWVSbnQyeWh0MW9LWnY0QlFKT0NkZGxiOXhITUhXUHNjMnpCRHNrLUhYd1FzTGxzSndrSjI5dDBQSFk0c1lRMzJORk1DTm1HcGJJNlV4dkV0TDJQVWVURDktbUl0RUMyNjY3TjNfVllzVGFIU1JLUlh1VVpWcjFZQ1NTQW1vOS1ON1Jldmc?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['delay'] in etabliertem Medium
- **mittel** NVDA 2026-12-05: [Nvidia Delays Quarterly Report Due to Material Weaknesses in Internal Controls](https://news.google.com/rss/articles/CBMixAFBVV95cUxPY0N3N25hVnk0SS1iNnNvYWdCbkdYeTRDTmt2M2Ewd1hOV1poXzNxcXdCU1NsQXRxTVdIQkJ6cm8xcVdMVl9WTjI4d2Q1dk0xQnFuRmc5dzM5ODgyZ1JlMi0zSU1aLXgzbkU4b2o4WTY5T055ay1TeVRIaW04WjVCMlZnQ2JSSlY0bW9mRm1MemE3SndkRG1KbUZrczhEQUlFeVNMMmFuTWpzR2FSSHBPQmlsaTFQODhaTVBtTkZ6NXZkZkww?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['delay'] in etabliertem Medium
- **mittel** NVDA 2026-12-04: [Nvidia Misses Key SEC Filing Deadline, Cites “Material Weakness” in Internal Controls](https://news.google.com/rss/articles/CBMikwFBVV95cUxNdWg3R0FzdXJhUFo3WFRFZjZWX2xzdmVpc29ZSWc1aGN5dnRFUWVpbm5hNmVqSm1NcGNPZTBHb2lBU1pWczVtNTBzbHNHVl9fWldxa3JYSkU5RXA1bzg0OExWTU5CRG0xT0JmSW1IOWhLTENsTEFWNVgwOTY3MVZTbXVqb0dTdEpLVVN6bzBDajBVbFU?oc=5) – Sekundärquelle, Stufe A (etabliertes Wirtschaftsmedium); Regel: Schlüsselwörter ['sec'] in etabliertem Medium
- **mittel** AMD 2026-12-04: [Kursbewegung -8.0 % am 2026-12-04](https://finance.yahoo.com/quote/AMD) – Marktdaten, inoffiziell, ohne Zweitquelle; Regel: Tagesbewegung ≥ 8 %

## Zur KI-Analyse vorgemerkt: 0

## Nachrichtenabruf (Google News RSS, Yahoo Finance RSS)
- NVDA: 112 abgerufen, 37 neu, 21 Dubletten verworfen
- AMD: 83 abgerufen, 16 neu, 18 Dubletten verworfen
- MSFT: 120 abgerufen, 27 neu, 21 Dubletten verworfen

## Datenfehler (dieser Lauf)
- `sec:alle|kontakt_fehlt`: SEC verlangt einen User-Agent mit echter Kontaktadresse: Repository-Variable SEC_USER_AGENT setzen (z. B. 'Vorname Nachname name@domain.de'). (seit 103 Läufen)
