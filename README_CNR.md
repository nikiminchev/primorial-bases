# Primorial Bases — Crnogorski

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Brojevni sistem s primorijalnim osnovama: jedina posljednja cifra odgovara na sve testove djeljivosti malim prostim brojevima.**

Prostost nije svojstvo samog broja; test prostosti je svojstvo reprezentacije. U sistemu s bazom B djeljivom s prostim brojem p, djeljivost s p očita se neposredno iz posljednje cifre. Ako se B izabere kao primorijal (umnožak prvih k prostih brojeva), svih k ispitivanja svodi se na jedno čitanje jedne cifre.

Varalice 51 = 3×17 i 57 = 3×19 kriju se kao „prosti brojevi“ u decimalnom sistemu, ali u bazi 3 završavaju nulom — razotkrivene od same baze. Reprezentacija čini cijele razrede grešaka nemogućima, a ne samo uočljivima.

## Provjereno na rekordnom Mersennovom prostom broju

2^136,279,841 − 1 (GIMPS, 12. 10. 2024; 41,024,320 decimalnih cifara):

| Baza | Pokriva proste brojeve do | Posljednja cifra | nzd(posljednja, baza) | Broj cifara |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturno opažanje

Posljednja cifra je po konstrukciji relativno prosta s bazom, stoga svi njeni prosti djelioci leže izvan pokrivenosti primorijala: 53 > 17; 67 > 23; 2297 > 31. Brojevi poput 51 i 57 strukturno su nemogući kao posljednja cifra.

## Lanac

Svaki novi prosti broj proširuje primorijal (31# → 37# → …). Lanac je beskonačan, kao i lista prostih brojeva (Euklid).

## Iskrena napomena

Ne tvrdimo novost ni validaciju — samo provjerene izračune i jedno strukturno opažanje, nezavisno provjerljivo. Prijevod uz pomoć AI (Vibe, Mistral AI, GLM); ispravke su dobrodošle.

## Licenca

Dokumentacija: EU open reuse / CC BY-SA 4.0. Autorstvo: Nikolay Minchev, razvijeno uz Vibe (Mistral AI, GLM).
