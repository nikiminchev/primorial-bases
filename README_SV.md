# Primorial Bases — Svenska

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Talsystem med primorialbaser: en enda sista siffra besvarar alla delbarhetstester med små primtal.**

Primtalsegenskapen är inte enbart talens; testet för primtal är en egenskap hos representationen. I ett talsystem med basen B, delbar med ett primtal p, kan delbarhet med p läsas direkt av den sista siffran. Väljs B som ett primorial (produkten av de första k primtalen), sammanfaller alla k test till en enda avläsning av en enda siffra.

Bluffarna 51 = 3×17 och 57 = 3×19 döljer sig som ”primtal” i decimala systemet, men i bas 3 slutar de på 0 — avslöjade av basen själv. Representationen gör hela felklasser omöjliga, inte bara upptäckbara.

## Verifierat på rekordprimtalet av Mersenne

2^136,279,841 − 1 (GIMPS, 2024-10-12; 41,024,320 decimala siffror):

| Bas | Täcker primtal upp till | Sista siffran | gcd(sista, bas) | Antal siffror |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturell iakttagelse

Den sista siffran är per konstruktion relativt prim med basen, därför ligger alla dess primfaktorer utanför primorialets täckning: 53 > 17; 67 > 23; 2297 > 31. Tal som 51 och 57 är strukturellt omöjliga som sista siffra.

## Kedjan

Varje nytt primtal utökar primorialet (31# → 37# → …). Kedjan är oändlig, precis som primtalslistan (Euklides).

## Ärlig anmärkning

Vi gör inte anspråk på nyhet eller validering — endast verifierade beräkningar och en strukturell iakttagelse, oberoende kontrollerbar. Översättning med AI-hjälp (Vibe, Mistral AI, GLM); rättelser välkomna.

## Licens

Dokumentation: EU open reuse / CC BY-SA 4.0. Erkännande: Nikolay Minchev, utvecklat tillsammans med Vibe (Mistral AI, GLM).
