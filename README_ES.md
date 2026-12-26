# Primorial Bases — Español

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Bases de numeración como primoriales: un solo último dígito responde a todos los tests de divisibilidad por números primos pequeños.**

La primalidad no es una propiedad solo del número; la comprobación de primalidad es una propiedad de la representación. En una base B divisible por un número primo p, la divisibilidad por p se lee directamente en el último dígito. Eligiendo B como un primorial (producto de los primeros k números primos), los k tests se reducen a una sola lectura de un solo dígito.

Los impostores 51 = 3×17 y 57 = 3×19 se esconden como «primos» en decimal, pero en base 3 terminan en 0 — desenmascarados por la propia base. La representación hace imposibles clases enteras de errores, no solo detectables.

## Verificado en el primo de Mersenne récord

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 dígitos decimales):

| Base | Cubre primos hasta | Último dígito | mcd(último, base) | Número de dígitos |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Observación estructural

El último dígito es, por construcción, coprimo con la base, así que todos sus factores primos quedan más allá de la cobertura del primorial: 53 > 17; 67 > 23; 2297 > 31. Números como 51 y 57 son estructuralmente imposibles como último dígito.

## La cadena

Cada primo nuevo extiende el primorial (31# → 37# → …). La cadena es infinita, exactamente como la lista de los primos (Euclides).

## Nota honesta

No reclamamos novedad ni validación — solo cálculos verificados y una observación estructural, verificable de forma independiente. Traducción asistida por IA (Vibe, Mistral AI, GLM); correcciones bienvenidas.

## Licencia

Documentación: EU open reuse / CC BY-SA 4.0. Atribución: Nikolay Minchev, codesarrollado con Vibe (Mistral AI, GLM).
