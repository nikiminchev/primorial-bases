# PRINCIPLES

1. **Simple is a property of the check.** A number is not "simply prime" in the abstract; each representation makes specific checks cheap or expensive.
2. **Choose representation to make errors impossible, not merely detectable.** A base divisible by p makes multiples of p structurally impossible as last digits — the impostor class is eliminated by construction.
3. **Empirical inputs are valid because declared, not because derived.** A rule entered without a reason (the rightmost-digit step) is legitimate input; the derivation regress must stop somewhere.
4. **Constructions may depend on their violations.** The chains work only through the impostors (51, 57) and the seed (11). Remove the anomaly and the system collapses. Do not clean anomalies before checking what they carry.
5. **No novelty claims. No validation claims.** Only verified computations and independently checkable observations.
6. **Independent verifiability.** Every number in RESEARCH.md is reproducible with a few lines of code (modular exponentiation, trial division).
