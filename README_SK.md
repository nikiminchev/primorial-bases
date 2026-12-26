# Primorial Bases — Slovenčina

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Základne číselných sústav ako primoriály: jediná posledná číslica odpovedá na všetky testy deliteľnosti malými prvočíslami.**

Prvočíselnosť nie je vlastnosťou samotného čísla; test prvočíselnosti je vlastnosťou reprezentácie. V číselnej sústave so základňou B, ktorá je deliteľná prvočíslom p, sa deliteľnosť číslom p číta priamo z poslednej číslice. Ak zvolíme B ako primoriál (súčin prvých k prvočísel), všetkých k testov sa zjednoduší na jediné čítanie jednej číslice.

Podvodníci 51 = 3×17 a 57 = 3×19 sa v desiatkovej sústave vydávajú za prvočísla, ale v základe 3 končia nulou — odhalení samotným základom. Reprezentácia robí celé triedy chýb nemožnými, nielen zistiteľnými.

## Overené na rekordnom Mersennovom prvočísle

2^136,279,841 − 1 (GIMPS, 12. 10. 2024; 41,024,320 desiatkových číslic):

| Základ | Pokrýva prvočísla po | Posledná číslica | nsd(posledná, základ) | Počet číslic |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Štruktúrne pozorovanie

Posledná číslica je konštrukčne nesúdeliteľná so základňou, preto všetky jej prvočíselné delitele ležia mimo pokrytia primoriálu: 53 > 17; 67 > 23; 2297 > 31. Čísla ako 51 a 57 sú štruktúrne nemožné ako posledná číslica.

## Reťazec

Každé nové prvočíslo rozširuje primoriál (31# → 37# → …). Reťazec je nekonečný, presne ako zoznam prvočísel (Euklides).

## Poctivá poznámka

Nenárokujeme si novátorskosť ani validáciu — len overené výpočty a jedno štruktúrne pozorovanie, nezávisle overiteľné. Preklad s pomocou AI (Vibe, Mistral AI, GLM); opravy vítané.

## Licencia

Dokumentácia: EU open reuse / CC BY-SA 4.0. Autorstvo: Nikolay Minchev, spoluvyvinuté s Vibe (Mistral AI, GLM).
