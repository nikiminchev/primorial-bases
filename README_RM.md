# Primorial Bases — Rumantsch

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Sistems numerics cun basas da primorials: in sulet ultim cifre respunda a tut ils tests da divisibilitad cun numers prim pitschens.**

La primariadad n'è betg ina caracteristica dal sulet numer; il test da primariadad è ina caracteristica da la representaziun. En ina basa B divisibla cun in numer prim p, sa legegia la divisibilitad cun p directamain or dal ultim cifre. Sch'ins tschern B sco primorial (il product dals emprims k numers prims), sa reduceschan tut ils k tests sin ina suletta lectura d'in sulet cifre.

Ils imposturs 51 = 3×17 e 57 = 3×19 sa zuppan sco «numers prims» en il sistem decimal, ma en la basa 3 finchan els cun 0 — demascrad da la basa sezza. La representaziun renda impussablas entiras classas da sbagls, betg mo scuvrivlas.

## Verifitgà sin il numer prim da Mersenne da record

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 cifras decimalas):

| Basa | Cuver numers prims enfin | Ultim cifre | gcd(ultim, basa) | Dumber da cifras |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Observaziun structurala

L'ultim cifre è tenor construcziun coprim cun la basa, perquai che tut ses facturs prims sa chattan davart la cuverture dal primorial: 53 > 17; 67 > 23; 2297 > 31. Numers sco 51 e 57 èn structuralmain impussabels sco ultim cifre.

## La catena

Mintga nov numer prim extenda il primorial (31# → 37# → …). La catena è senza fin, exactamain sco la glista dals numers prims (Euclid).

## Remartga sincera

Nus pretendain nagina novaziun e nagina validaziun — mo calculs verifitgads ed ina observaziun structurala, verifitgabla independentamain. Translaziun cun agid dad AI (Vibe, Mistral AI, GLM); correcturas bainvegnidas.

## Licenza

Documentaziun: EU open reuse / CC BY-SA 4.0. Attribuziun: Nikolay Minchev, sviluppà ensemen cun Vibe (Mistral AI, GLM).
