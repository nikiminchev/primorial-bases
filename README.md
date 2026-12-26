# Primorial Bases

**Numeral bases as primorials: one last digit answers all small-prime divisibility tests.**

Co-developed by Nikolay Minchev with Vibe (Mistral AI, GLM), 2026-12-26.

> **Disclaimer (honesty):** We do not claim novelty — primorial-related constructions are classical. We do not claim validation. What we claim is exactly what is written: verified computations and one structural observation, independently checkable with a few lines of code.

## The principle

Primality is not a property of a number alone; the *check* for primality is a property of the representation. In a numeral base B divisible by a prime p, divisibility by p is read directly from the last digit. Choose B as a **primorial** (the product of the first k primes), and all k small-prime divisibility tests collapse into **a single read of one digit**.

The impostor test case: 51 = 3×17 and 57 = 3×19 hide as "primes" in decimal, but in base 3 they end in 0 — unmasked by the base itself. Representation makes whole classes of errors impossible, not merely detectable.

## Verified on the record Mersenne prime

2^136,279,841 − 1 (GIMPS, 2024-10-12; 41,024,320 decimal digits):

| Base | Covers primes up to | Last digit | gcd(last, base) | Digit count |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

Last digits are exact (modular exponentiation, independently checkable). Digit counts are log-approximations.

## Structural observation

The last digit is coprime to the base **by construction**, hence all its prime factors lie beyond the primorial's coverage:

- 409,531 = 53 × 7727 (53 > 17)
- 45,334,411 = 67² × 10099 (67 > 23)
- 59,611,130,701 = 2297 × 25,951,733 (2297 > 31)

Impostors like 51, 57 (multiples of covered primes) are structurally impossible as last digits.

## Chain

Every new prime extends the primorial (31# → add 37 → 37# → …). The chain is endless exactly as the list of primes is (Euclid). The gain shrinks logarithmically: the record shrinks 41.0M → 7.19M → 4.91M → 3.63M digits while the base grows exponentially.

## Repository note (rules)

This repository was created as a SHA-1 Git repository and, per the author's convention (2026-12-26), all new repositories created from that point onward as SHA-1 are developed directly in place — no migration to a native SHA-256 repository, no "*-sha256" continuation.

See [RESEARCH.md](RESEARCH.md) and [PRINCIPLES.md](PRINCIPLES.md).

## License

Documentation: EU open reuse licence / CC BY-SA 4.0. Attribution required: Nikolay Minchev, co-developed with Vibe (Mistral AI, GLM).

---

# Български (BG)

**Основи на бройните системи като примориали: една-единствена последна цифра отговаря на всички тестове за делимост с малки прости числа.**

Простотата не е свойство само на числото; *проверката* за простота е свойство на репрезентацията. В основа B, кратна на просто p, делимостта по p се чете от последната цифра. Ако B е **примориал** (произведение на първите k прости), k-те теста се свеждат до **едно четене на една цифра**.

Самозванците 51 = 3×17 и 57 = 3×19 се крият в десетична система, но в основа 3 завършват на 0 — разобличени от самата основа.

Проверено върху рекордното мерсеновo просто 2^136,279,841 − 1: в основа 7# = 510 510 последната му цифра е 409 531; в 23# = 223 092 870 — 45 334 411; в 31# = 200 560 490 130 — 59 611 130 701. НОД с основата е 1 във всички случаи: едно число, седем/девет/единадесет доказателства.

Структурно следствие: последната цифра е по конструкция взаимно проста с основата, така че всички и прости делители лежат отвъд обхвата на примориала (53 > 17, 67 > 23, 2297 > 31).

## Лиценз

Документация: EU open reuse / CC BY-SA 4.0. Авторство: Nikolay Minchev, съразработено с Vibe (Mistral AI, GLM).

---

# Français (FR)

**Bases de numération en primorielles : un seul dernier chiffre répond à tous les tests de divisibilité par les petits nombres premiers.**

Dans une base B divisible par un nombre premier p, la divisibilité par p se lit directement sur le dernier chiffre. En choisissant B comme une **primorielle** (produit des k premiers nombres premiers), les k tests se réduisent à **une seule lecture d'un seul chiffre**.

Vérifié sur le nombre premier de Mersenne record 2^136 279 841 − 1 : en base 7# = 510 510, le dernier chiffre est 409 531 (pgcd avec la base = 1) ; en base 23# = 223 092 870, c'est 45 334 411 ; en base 31# = 200 560 490 130, c'est 59 611 130 701.

Licence : réutilisation ouverte UE / CC BY-SA 4.0. Attribution : Nikolay Minchev, co-développé avec Vibe (Mistral AI, GLM).

---

# Deutsch (DE)

**Primorial-Basen: eine einzige letzte Ziffer beantwortet alle Teilbarkeitstests durch kleine Primzahlen.**

In einer Basis B, die durch eine Primzahl p teilbar ist, liest sich die Teilbarkeit durch p direkt an der letzten Ziffer. Wählt man B als **Primorial** (Produkt der ersten k Primzahlen), fallen k Tests auf **eine einzige Ziffer** zusammen.

Geprüft an der rekordhaltigen Mersenne-Primzahl 2^136.279.841 − 1: in Basis 7# = 510.510 ist die letzte Ziffer 409.531 (ggT mit der Basis = 1); in Basis 23# = 223.092.870: 45.334.411; in Basis 31# = 200.560.490.130: 59.611.130.701.

Lizenz: EU open reuse / CC BY-SA 4.0. Namensnennung: Nikolay Minchev, mitentwickelt mit Vibe (Mistral AI, GLM).
