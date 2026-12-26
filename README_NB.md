# Primorial Bases — Norsk bokmål

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Tallsystemer med primorial-baser: ett eneste siste siffer svarer på alle delelighetstestene med små primtall.**

Primtallsegenskapen er ikke bare tallenes; testen for primtall er en egenskap ved fremstillingen. I et tallsystem med basen B, delelig med et primtall p, kan delelighet med p leses direkte av siste siffer. Velges B som et primorial (produktet av de første k primtallene), faller alle k testene sammen til én eneste avlesning av ett siffer.

Bløffene 51 = 3×17 og 57 = 3×19 skjuler seg som «primtall» i titallssystemet, men i basen 3 ender de på 0 — avslørt av basen selv. Fremstillingen gjør hele feilklasser umulige, ikke bare synlige.

## Verifisert på rekordprimtallet til Mersenne

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 desimalsiffer):

| Base | Dekker primtall opp til | Siste siffer | gcd(siste, base) | Antall siffer |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturell iakttagelse

Siste siffer er per konstruksjon relativt primtall med basen, derfor ligger alle dens primfaktorer utenfor primorialets dekning: 53 > 17; 67 > 23; 2297 > 31. Tall som 51 og 57 er strukturelt umulige som siste siffer.

## Kjeden

Hvert nye primtall utvider primorialet (31# → 37# → …). Kjeden er endeløs, akkurat som listen over primtall (Euklid).

## Ærlig merknad

Vi gjør ikke krav på nyhet eller validering — kun verifiserte beregninger og en strukturell iakttagelse, uavhengig kontrollerbar. Oversettelse med AI-hjelp (Vibe, Mistral AI, GLM); rettelser velkommen.

## Lisens

Dokumentasjon: EU open reuse / CC BY-SA 4.0. Navnetrekk: Nikolay Minchev, utviklet sammen med Vibe (Mistral AI, GLM).
