# Primorial Bases — Polski

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Podstawy jako primoriale: jedna ostatnia cyfra odpowiada na wszystkie testy podzielności przez małe liczby pierwsze.**

Pierwszość nie jest właściwością samej liczby; test pierwszości jest właściwością reprezentacji. W systemie liczbowym o podstawie B podzielnej przez liczbę pierwszą p, podzielność przez p odczytuje się wprost z ostatniej cyfry. Jeśli wybrać B jako primorial (iloczyn pierwszych k liczb pierwszych), wszystkie k testów sprowadzają się do jednego odczytu jednej cyfry.

Oszuści 51 = 3×17 i 57 = 3×19 ukrywają się jako „liczby pierwsze“ w systemie dziesiętnym, ale w podstawie 3 kończą się zerem — zdemaskowani przez samą podstawę. Reprezentacja czyni całe klasy błędów niemożliwymi, nie tylko wykrywalnymi.

## Zweryfikowano na rekordowej liczbie pierwszej Mersenne'a

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 cyfr dziesiętnych):

| Podstawa | Pokrywa liczby pierwsze do | Ostatnia cyfra | NWD(ostatnia, podstawa) | Liczba cyfr |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Obserwacja strukturalna

Ostatnia cyfra jest z konstrukcji względnie pierwsza z podstawą, więc wszystkie jej czynniki pierwsze leżą poza pokryciem primoriala: 53 > 17; 67 > 23; 2297 > 31. Liczby takie jak 51 i 57 są strukturalnie niemożliwe jako ostatnia cyfra.

## Łańcuch

Każda nowa liczba pierwsza rozszerza primorial (31# → 37# → …). Łańcuch jest nieskończony, dokładnie jak lista liczb pierwszych (Euklides).

## Uczciwa uwaga

Nie rościmy sobie nowości ani walidacji — tylko zweryfikowane obliczenia i jedną obserwację strukturalną, niezależnie sprawdzalną. Tłumaczenie z pomocą AI (Vibe, Mistral AI, GLM); poprawki mile widziane.

## Licencja

Dokumentacja: EU open reuse / CC BY-SA 4.0. Autorstwo: Nikolay Minchev, opracowane wraz z Vibe (Mistral AI, GLM).
