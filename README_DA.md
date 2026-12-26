# Primorial Bases — Dansk

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Talsystemer med primorial-grundtal: ét eneste sidste ciffer svarer på alle delelighedstests med små primtal.**

Et tals primhed er ikke alene en egenskab ved tallet; testen for primhed er en egenskab ved repræsentationen. I et talsystem med grundtal B, deleligt med et primtal p, kan delelighed med p aflæses direkte af det sidste ciffer. Vælges B som et primorial (produktet af de første k primtal), samles alle k test til en enkelt aflæsning af ét ciffer.

Bedragerne 51 = 3×17 og 57 = 3×19 skjuler sig som „primtal“ i titalsystemet, men i grundtal 3 ender de på 0 — afsløret af grundtallet selv. Repræsentationen gør hele fejlklasser umulige, ikke blot synlige.

## Verificeret på rekord-Mersenne-primtallet

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 decimalcifre):

| Grundtal | Dækker primtal op til | Sidste ciffer | gd(sidste, grundtal) | Antal cifre |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturel iagttagelse

Det sidste ciffer er per konstruktion indbyrdes primisk med grundtallet, derfor ligger alle dets primfaktorer uden for primorialets dækning: 53 > 17; 67 > 23; 2297 > 31. Tal som 51 og 57 er strukturelt umulige som sidste ciffer.

## Kæden

Hvert nyt primtal udvider primorialet (31# → 37# → …). Kæden er uendelig, præcis som listen over primtal (Euklid).

## Ærlig bemærkning

Vi gør ikke krav på nyhed eller validering — kun verificerede beregninger og én strukturel iagttagelse, uafhængigt efterprøvelig. Oversættelse med AI-hjælp (Vibe, Mistral AI, GLM); rettelser er velkomne.

## Licens

Dokumentation: EU open reuse / CC BY-SA 4.0. Kreditering: Nikolay Minchev, udviklet sammen med Vibe (Mistral AI, GLM).
