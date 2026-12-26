# Primorial Bases — Lietuvių

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Primorialai kaip skaičiavimo sistemų pagrindai: vienintelis paskutinis skaitmuo atsako į visus dalumo iš mažųjų pirminių skaičių testus.**

Pirminumas nėra vien tik skaičiaus savybė; pirminumo patikra yra vaizdavimo savybė. Skaičių sistemoje su pagrindu B, kuris dalijasi iš pirminio skaičiaus p, dalumas iš p skaitomas tiesiogiai iš paskutinio skaitmens. Pasirinkus B kaip primorialą (pirmųjų k pirminių skaičių sandaugą), visi k testų susiveda į vieno skaitmens vieną skaitymą.

Apgavikai 51 = 3×17 ir 57 = 3×19 dešimtainėje sistemoje dedasi „pirminiais“, bet pagrindu 3 jie baigiasi 0 — atskleisti paties pagrindo. Vaizdavimas daro ištisas klasių klaidas neįmanomomis, o ne tik aptinkamomis.

## Patikrinta su rekordiniu Mersenne pirminiu

2^136,279,841 − 1 (GIMPS, 2024-10-12; 41,024,320 dešimtainių skaitmenų):

| Pagrindas | Dengia pirminius iki | Paskutinis skaitmuo | DBD(paskutinis, pagrindas) | Skaitmenų kiekis |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Struktūrinis stebėjimas

Paskutinis skaitmuo iš konstrukcijos yra tarpusavyje pirminis su pagrindu, todėl visi jo pirminiai dalikliai yra už primorialo aprėpties: 53 > 17; 67 > 23; 2297 > 31. Skaičiai kaip 51 ir 57 yra struktūriškai neįmanomi kaip paskutinis skaitmuo.

## Grandinė

Kiekvienas naujas pirminis skaičius plečia primorialą (31# → 37# → …). Grandinė be galo, lygiai kaip pirminių skaičių sąrašas (Euklidas).

## Sąžininga pastaba

Neteigiamėme naujumo ir neteigiamėme validacijos — tik patikrintus skaičiavimus ir vieną struktūrinį stebėjimą, nepriklausomai patikrinamą. Vertimas su DI pagalba (Vibe, Mistral AI, GLM); pataisymai laukiami.

## Licencija

Dokumentacija: EU open reuse / CC BY-SA 4.0. Autorystė: Nikolay Minchev, kartu su Vibe (Mistral AI, GLM).
