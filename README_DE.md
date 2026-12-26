# Primorial Bases — Deutsch

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Primorial-Basen: eine einzige letzte Ziffer beantwortet alle Teilbarkeitstests durch kleine Primzahlen.**

Primzahlhaftigkeit ist keine Eigenschaft der Zahl allein; der Primalitätstest ist eine Eigenschaft der Darstellung. In einer Basis B, die durch eine Primzahl p teilbar ist, lässt sich die Teilbarkeit durch p direkt an der letzten Ziffer ablesen. Wählt man B als Primorial (Produkt der ersten k Primzahlen), fallen alle k Tests auf eine einzige Ziffer zusammen.

Die Hochstapler 51 = 3×17 und 57 = 3×19 verstecken sich im Dezimalsystem als „Primzahlen“, enden aber in Basis 3 auf 0 — von der Basis selbst entlarvt. Die Darstellung macht ganze Fehlerklassen unmöglich, nicht nur erkennbar.

## Verifiziert an der rekordhaltigen Mersenne-Primzahl

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 Dezimalstellen):

| Basis | Deckt Primzahlen ab bis | Letzte Ziffer | ggT(letzte, Basis) | Ziffernanzahl |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturelle Beobachtung

Die letzte Ziffer ist per Konstruktion teilerfremd zur Basis, daher liegen alle ihre Primfaktoren jenseits der Abdeckung des Primorials: 53 > 17; 67 > 23; 2297 > 31. Zahlen wie 51 und 57 sind als letzte Ziffer strukturell unmöglich.

## Die Kette

Jede neue Primzahl erweitert das Primorial (31# → 37# → …). Die Kette ist endlos, genau wie die Liste der Primzahlen (Euklid).

## Ehrliche Anmerkung

Wir beanspruchen keine Neuartigkeit und keine Validierung — nur verifizierte Berechnungen und eine strukturelle Beobachtung, unabhängig überprüfbar. Übersetzung mit KI-Unterstützung (Vibe, Mistral AI, GLM); Korrekturen willkommen.

## Lizenz

Dokumentation: EU open reuse / CC BY-SA 4.0. Namensnennung: Nikolay Minchev, mitentwickelt mit Vibe (Mistral AI, GLM).
