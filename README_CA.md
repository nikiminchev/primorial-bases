# Primorial Bases — Català

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Bases de numeració com a primorials: un sol últim dígit respon a tots els tests de divisibilitat per nombres primers petits.**

La primalitat no és una propietat només del nombre; el test de primalitat és una propietat de la representació. En una base B divisible per un nombre primer p, la divisibilitat per p es llegeix directament de l'últim dígit. Si triem B com un primorial (producte dels primers k nombres primers), tots els k tests es redueixen a una sola lectura d'un sol dígit.

Els impostors 51 = 3×17 i 57 = 3×19 s'amaguen com a «primers» en decimal, però en base 3 acaben en 0 — desemmascarats per la mateixa base. La representació fa impossibles classes enteres d'errors, no només detectables.

## Verificat en el primer de Mersenne rècord

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 dígits decimals):

| Base | Cobreix primers fins a | Últim dígit | mcd(últim, base) | Nombre de dígits |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Observació estructural

L'últim dígit és per construcció coprimer amb la base, per tant tots els seus factors primers queden més enllà de la cobertura del primorial: 53 > 17; 67 > 23; 2297 > 31. Nombres com 51 i 57 són estructuralment impossibles com a últim dígit.

## La cadena

Cada primer nou estén el primorial (31# → 37# → …). La cadena és infinita, exactament com la llista dels primers (Euclides).

## Nota honesta

No reivindiquem novetat ni validació — només càlculs verificats i una observació estructural, verificable de manera independent. Traducció amb ajuda d'IA (Vibe, Mistral AI, GLM); correccions benvingudes.

## Llicència

Documentació: EU open reuse / CC BY-SA 4.0. Atribució: Nikolay Minchev, codesenvolupat amb Vibe (Mistral AI, GLM).
