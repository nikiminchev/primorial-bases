# Primorial Bases — Română

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Baze de numerație ca primoriale: o singură ultimă cifră răspunde la toate testele de divizibilitate cu numere prime mici.**

Primilitatea nu este doar o proprietate a numărului; testul de primilitate este o proprietate a reprezentării. Într-o bază B divizibilă cu un număr prim p, divizibilitatea cu p se citește direct din ultima cifră. Alegând B ca primorial (produsul primelor k numere prime), toate cele k teste se reduc la o singură citire a unei singure cifre.

Impostorii 51 = 3×17 și 57 = 3×19 se ascund ca „numere prime“ în zecimal, dar în baza 3 se termină cu 0 — deconspirați de însăși baza. Reprezentarea face imposibile clase întregi de erori, nu doar le face detectabile.

## Verificat pe numărul prim Mersenne record

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 de cifre zecimale):

| Baza | Acoperă prime până la | Ultima cifră | cmmdc(ultima, baza) | Număr de cifre |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Observație structurală

Ultima cifră este, prin construcție, coprimă cu baza, deci toți factorii săi primi se află dincolo de acoperirea primorialului: 53 > 17; 67 > 23; 2297 > 31. Numere precum 51 și 57 sunt structural imposibile ca ultimă cifră.

## Lanțul

Fiecare număr prim nou extinde primorialul (31# → 37# → …). Lanțul este infinit, exact ca lista numerelor prime (Euclid).

## Notă onestă

Nu pretindem noutate și nu pretindem validare — doar calcule verificate și o observație structurală, verificabilă independent. Traducere cu asistență AI (Vibe, Mistral AI, GLM); corecturi binevenite.

## Licență

Documentație: EU open reuse / CC BY-SA 4.0. Atribuire: Nikolay Minchev, dezvoltat împreună cu Vibe (Mistral AI, GLM).
