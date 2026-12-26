# Primorial Bases — Čeština

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Základy číselných soustav jako primoriály: jediná poslední číslice odpovídá na všechny testy dělitelnosti malými prvočísly.**

Prvočíselnost není vlastností samotného čísla; test na prvočíselnost je vlastností reprezentace. V číselné soustavě se základem B, dělitelným prvočíslem p, je dělitelnost p čitelná přímo z poslední číslice. Zvolíme-li B jako primoriál (součin prvních k prvočísel), všechny k testů se redukují na jediné přečtení jedné číslice.

Paděšatelé 51 = 3×17 a 57 = 3×19 se v desítkové soustavě vydávají za prvočísla, ale v soustavě se základem 3 končí nulou — odhaleni samotným základem. Reprezentace znemožňuje celé třídy chyb, nejen je činí zjistitelnými.

## Ověřeno na rekordním Mersennově prvočíslu

2^136,279,841 − 1 (GIMPS, 12. 10. 2024; 41,024,320 desítkových číslic):

| Základ | Pokrývá prvočísla do | Poslední číslice | nsd(poslední, základ) | Počet číslic |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturální pozorování

Poslední číslice je konstrukčně nesoudělná se základem, proto všechny její prvočíselné dělitele leží mimo pokrytí primoriálu: 53 > 17; 67 > 23; 2297 > 31. Čísla jako 51 a 57 jsou strukturálně nemožná jako poslední číslice.

## Řetězec

Každé nové prvočíslo rozšiřuje primoriál (31# → 37# → …). Řetězec je nekonečný přesně jako seznam prvočísel (Eukleidés).

## Poctivá poznámka

Nenárokujeme si novost ani validaci — pouze ověřené výpočty a jednu strukturální pozorování, nezávisle doverifikovatelné. Překlad s pomocí AI (Vibe, Mistral AI, GLM); opravy vítány.

## Licence

Dokumentace: EU open reuse / CC BY-SA 4.0. Autorství: Nikolay Minchev, spoluvyvinuto s Vibe (Mistral AI, GLM).
