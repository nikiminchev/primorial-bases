# Primorial Bases — Hrvatski

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Baze brojevnih sustava kao primorijali: jedina zadnja znamenka odgovara na sve testove djeljivosti malim prostim brojevima.**

Prostost nije svojstvo samog broja; ispitivanje prostosti je svojstvo reprezentacije. U brojevnom sustavu s bazom B djeljivom s prostim brojem p, djeljivost s p očita se izravno iz zadnje znamenke. Ako se B izabere kao primorijal (umnožak prvih k prostih brojeva), svih k ispitivanja svodi se na jedno čitanje jedne znamenke.

Varalice 51 = 3×17 i 57 = 3×19 kriju se kao „prosti brojevi“ u decimalnom sustavu, ali u bazi 3 završavaju nulom — razotkriveni od same baze. Reprezentacija čini cijele razrede pogrešaka nemogućima, a ne samo uočljivima.

## Provjereno na rekordnom Mersennovu prostom broju

2^136,279,841 − 1 (GIMPS, 12. 10. 2024; 41,024,320 decimalnih znamenki):

| Baza | Pokriva proste brojeve do | Zadnja znamenka | nzd(zadnja, baza) | Broj znamenki |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturno opažanje

Zadnja znamenka je po konstrukciji relativno prosta s bazom, stoga svi njezini prosti djelitelji leže izvan pokrivenosti primorijala: 53 > 17; 67 > 23; 2297 > 31. Brojevi poput 51 i 57 strukturno su nemogući kao zadnja znamenka.

## Lanac

Svaki novi prosti broj proširuje primorijal (31# → 37# → …). Lanac je beskonačan, upravo kao i popis prostih brojeva (Euklid).

## Iskrena napomena

Ne tvrdimo novost ni validaciju — samo provjerene izračune i jedno strukturno opažanje, neovisno provjerljivo. Prijevod s pomoću AI (Vibe, Mistral AI, GLM); ispravke su dobrodošle.

## Licenca

Dokumentacija: EU open reuse / CC BY-SA 4.0. Autorstvo: Nikolay Minchev, razvijeno uz Vibe (Mistral AI, GLM).
