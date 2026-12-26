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

**Languages:** [English](README.md) · [Български](README_BG.md) · [Hrvatski](README_HR.md) · [Čeština](README_CS.md) · [Dansk](README_DA.md) · [Nederlands](README_NL.md) · [Eesti](README_ET.md) · [Suomi](README_FI.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Ελληνικά](README_EL.md) · [Magyar](README_HU.md) · [Gaeilge](README_GA.md) · [Italiano](README_IT.md) · [Latviešu](README_LV.md) · [Lietuvių](README_LT.md) · [Malti](README_MT.md) · [Polski](README_PL.md) · [Português](README_PT.md) · [Română](README_RO.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Español](README_ES.md) · [Svenska](README_SV.md) — all 24 official EU languages.

**Beyond the EU — Council of Europe state languages:** [Shqip](README_SQ.md) · [Català](README_CA.md) · [Հայերեն](README_HY.md) · [Azərbaycan dili](README_AZ.md) · [Bosanski](README_BS.md) · [Српски](README_SR.md) · [Türkçe](README_TR.md) · [ქართული](README_KA.md) · [Íslenska](README_IS.md) · [Lëtzebuergesch](README_LB.md) · [Crnogorski](README_CNR.md) · [Македонски](README_MK.md) · [Norsk bokmål](README_NB.md) · [Norsk nynorsk](README_NN.md) · [Rumantsch](README_RM.md) · [Українська](README_UK.md) — the 16 additional state languages of the Council of Europe's 46 member states (40 versions in total).

All 24 EU-language versions are in the files linked above. Translations are AI-assisted (Vibe, Mistral AI, GLM); corrections welcome.
