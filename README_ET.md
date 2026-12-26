# Primorial Bases — Eesti

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Primoriaalsete aluste numbrisüsteemid: üksainus viimane number vastab kõigile väikeste algarvudega jaguvuse testidele.**

Algarvulisus ei ole ainult arvu omadus; algarvulisuse test on esituse omadus. Baasiga B, mis jagub algarvuga p, loetakse jaguvus p-ga otse viimasest numbrist. Kui valida B primoriaalina (esimeste k algarvu korrutis), taanduvad kõik k testi ühe numbri ühele lugemisele.

Petised 51 = 3×17 ja 57 = 3×19 peidavad end kümnendsüsteemis „algarvudena“, kuid baasis 3 lõppevad nad nulliga — paljastatud baasi enda poolt. Esitus teeb terve vigade klassi võimatuks, mitte ainult tuvastatavaks.

## Kontrollitud rekordi Mersenne'i algarvul

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 kümnendnumbrit):

| Baas | Katab algarvud kuni | Viimane number | sst(viimane, baas) | Numbrite arv |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Struktuurne tähelepanek

Viimane number on konstruktsiooni poolest baasiga ühisjagajata, seega asuvad kõik tema algarvulised jagajad väljaspool primoriaali katvust: 53 > 17; 67 > 23; 2297 > 31. Numbrid nagu 51 ja 57 on struktuurselt võimatud viimase numbrina.

## Ahel

Iga uus algarv laiendab primoriaali (31# → 37# → …). Ahel on lõpmatu, täpselt nagu algarvude loend (Eukleides).

## Aus märkus

Me ei väida uudsust ega valideerimist — ainult kontrollitud arvutusi ja ühte struktuurset tähelepanekut, sõltumatult kontrollitavad. Tõlge tehisintellekti abil (Vibe, Mistral AI, GLM); parandused on teretulnud.

## Litsents

Dokumentatsioon: EU open reuse / CC BY-SA 4.0. Autorlus: Nikolay Minchev, kaasarendatud Vibega (Mistral AI, GLM).
