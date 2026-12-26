# Primorial Bases — Slovenščina

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Osnove številskih sestavov kot primoriali: ena sama zadnja številka odgovarja na vse preizkuse deljivosti z majhnimi praštevili.**

Praštevilska lastnost ni samo lastnost števila; preverjanje praštevilskosti je lastnost predstavitve. V številskem sestavu z osnovo B, ki je deljiva s praštevilom p, se deljivost s p prebere neposredno iz zadnje številke. Če izberemo B kot primorial (zmnožek prvih k praštevil), se k preizkusov strne v eno samo prebiranje ene same številke.

Prevaranta 51 = 3×17 in 57 = 3×19 se v desetiškem sestavu izdajata za „praštevili“, toda v osnovi 3 se končata z 0 — razkrinkana že s sama osnova. Predstavitev naredi cele razrede napak nemogočih, ne le odkritih.

## Preverjeno na rekordnem Mersennovem praštevilu

2^136,279,841 − 1 (GIMPS, 12. 10. 2024; 41,024,320 desetiških mest):

| Osnova | Pokriva praštevila do | Zadnja številka | gcd(zadnja, osnova) | Število mest |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturno opažanje

Zadnja številka je po konstrukciji tuja osnovi, zato ležijo vsi njeni prafaktorji onkraj pokritja primoriala: 53 > 17; 67 > 23; 2297 > 31. Števili, kot sta 51 in 57, sta strukturno nemogoči kot zadnja številka.

## Veriga

Vsako novo praštevilo razširi primorial (31# → 37# → …). Veriga je neskončna, prav tako kot seznam praštevil (Evklid).

## Iskrena opomba

Ne zahtevamo novosti ne potrditve — samo preverjene izračune in eno strukturno opažanje, neodvisno preverljivo. Prevod s pomočjo AI (Vibe, Mistral AI, GLM); popravki dobrodošli.

## Licenca

Dokumentacija: EU open reuse / CC BY-SA 4.0. Pripis: Nikolay Minchev, sorazvito z Vibe (Mistral AI, GLM).
