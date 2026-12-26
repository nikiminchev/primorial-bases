# Primorial Bases — Italiano

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Basi di numerazione in primoriali: un solo ultimo cifro? — un solo ultimo cifra risponde a tutti i test di divisibilità per i piccoli numeri primi.**

La primalità non è una proprietà del solo numero; il controllo di primalità è una proprietà della rappresentazione. In una base B divisibile per un numero primo p, la divisibilità per p si legge direttamente dall'ultima cifra. Scegliendo B come un primoriale (prodotto dei primi k numeri primi), tutti i k test si riducono a una sola lettura di una sola cifra.

Gli impostori 51 = 3×17 e 57 = 3×19 si nascondono come «primi» nel decimale, ma in base 3 terminano con 0 — smascherati dalla base stessa. La rappresentazione rende impossibili intere classi di errori, non solo individuabili.

## Verificato sul primo di Mersenne record

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 cifre decimali):

| Base | Copre primi fino a | Ultima cifra | MCD(ultima, base) | Numero di cifre |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Osservazione strutturale

L'ultima cifra è per costruzione coprima con la base, quindi tutti i suoi fattori primi cadono oltre la copertura del primoriale: 53 > 17; 67 > 23; 2297 > 31. Numeri come 51 e 57 sono strutturalmente impossibili come ultima cifra.

## La catena

Ogni nuovo primo estende il primoriale (31# → 37# → …). La catena è infinita, esattamente come la lista dei primi (Euclide).

## Nota onesta

Non rivendichiamo novità né validazione — solo calcoli verificati e un'osservazione strutturale, verificabile in modo indipendente. Traduzione assistita da IA (Vibe, Mistral AI, GLM); correzioni benvenute.

## Licenza

Documentazione: EU open reuse / CC BY-SA 4.0. Autore: Nikolay Minchev, co-sviluppato con Vibe (Mistral AI, GLM).
