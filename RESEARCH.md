# RESEARCH

## Thread of the experiment (2026-12-26)

1. **The impostor puzzle.** A list presented as "primes up to 59" contained two planted composites: 51 = 3×17 and 57 = 3×19. A consistency rule (every input typed as consequence / refutation / empirical extension) catches them only by element-wise verification, never by pattern continuation.
2. **A declared rule with no reason.** A step rule was revealed empirically (valid because declared, not derived, per the empirical-extension clause): take the rightmost digit of the current number as the step size, move forward cyclically through the 19-element list. Verified: it generates the observed chains exactly (7 →+7→ 31 →+1→ 37 →+7→ 59 →+9→ 23 →+3→ 37; 5 →+5→ 19 →+9→ 53 →+3→ 2; 2 →+2→ 5).
3. **The impostors are load-bearing.** The steps pass through 51 and 57 as ordinary elements; remove them and every chain breaks. The "fake primes" were structurally necessary.
4. **The seed.** 11 is "the first composite prime": structurally, the first prime composed of parts (two 1s) where the step rule selects a part of the number instead of the whole; axiomatically, a deliberate contradiction marking the underived entry point. Both readings confirmed.
5. **Representation insights.** In unary, no number has hidden composite structure; in binary the Mersenne record prime is exactly 136,279,841 ones; in base 3 the impostors 51, 57 end in 0, unmasked by the base.
6. **Primorial bases.** The final construction: choose the base as a primorial; all small-prime divisibility tests become one last-digit read. Verified on 2^136,279,841 − 1 (table in README). Structural observation: the last digit's prime factors always lie beyond the primorial's coverage.

## Verified computations

- Last digits (exact, modular exponentiation):
  - (2^136279841 − 1) mod 510510 = 409531
  - (2^136279841 − 1) mod 223092870 = 45334411
  - (2^136279841 − 1) mod 200560490130 = 59611130701
- gcd(last digit, base) = 1 in all three cases.
- Factorizations (trial division):
  - 409531 = 53 × 7727
  - 45334411 = 67² × 10099
  - 59611130701 = 2297 × 25951733
- Digit counts (log-approximation): 7,187,157 / 4,913,984 / 3,629,750 in bases 7#, 23#, 31#.

## Honest limitations

- Digit counts are approximations from log2(base); last digits are exact.
- The structural observation (factors beyond coverage) is a direct consequence of coprimality by construction, trivially provable; no novelty claimed.
- Gains shrink logarithmically; at some point the base's own digit storage costs exceed the savings. Where that point lies is an open empirical question.
- The primorial chain cannot terminate: a "final base covering all primes" would require all primes, contradicting Euclid.

## Open questions

- Optimal base for a given computation budget (how far to extend the primorial).
- Does a primorial base offer practical value in trial-division sieving pipelines, or is it purely representational?
