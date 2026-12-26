# Primorial Bases — Norsk nynorsk

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Talsystem med primorial-basar: eitt einaste siste siffer svarer på alle delelegheitstestar med små primtal.**

Primeigenskapen er ikkje berre talet si; testen for primtal er ein eigenskap ved framstillinga. I eit talsystem med basen B, deleleg med eit primtal p, kan delelegheit med p lesast direkte av siste siffer. Vel ein B som eit primorial (produktet av dei første k primtala), fell alle k testane saman til éi einaste avlesing av eitt siffer.

Bløffarane 51 = 3×17 og 57 = 3×19 gøymer seg som «primtal» i titalsystemet, men i basen 3 endar dei på 0 — avslørte av basen sjølv. Framstillinga gjer heile feilklassar umoglege, ikkje berre synlege.

## Verifisert på rekordprimtalet til Mersenne

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 desimalsiffer):

| Bas | Dekker primtal opp til | Siste siffer | gcd(siste, bas) | Talet på siffer |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturell iakktaking

Siste siffer er per konstruksjon relativt primtal med basen, derfor ligg alle primfaktorane utanfor primorialet si dekning: 53 > 17; 67 > 23; 2297 > 31. Tal som 51 og 57 er strukturelt umoglege som siste siffer.

## Kjeda

Kvart nye primtal utvidar primorialet (31# → 37# → …). Kjeda er endelaus, akkurat som lista over primtal (Euklid).

## Ærlig merknad

Vi gjer ikkje krav på nyheit eller validering — berre verifiserte rekningar og ei strukturell iakktaking, uavhengig kontrollerbar. Omsetjing med AI-hjelp (Vibe, Mistral AI, GLM); rettingar velkomne.

## Lisens

Dokumentasjon: EU open reuse / CC BY-SA 4.0. Namnetrekk: Nikolay Minchev, utvikla saman med Vibe (Mistral AI, GLM).
