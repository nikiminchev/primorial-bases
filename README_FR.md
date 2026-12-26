# Primorial Bases — Français

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Bases de numération en primorielles : un seul dernier chiffre répond à tous les tests de divisibilité par les petits nombres premiers.**

La primalité n'est pas une propriété du seul nombre ; le test de primalité est une propriété de la représentation. Dans une base B divisible par un nombre premier p, la divisibilité par p se lit directement sur le dernier chiffre. En choisissant B comme une primorielle (produit des k premiers nombres premiers), les k tests se réduisent à une seule lecture d'un seul chiffre.

Les imposteurs 51 = 3×17 et 57 = 3×19 se cachent comme « premiers » en décimal, mais en base 3 ils finissent par 0 — démasqués par la base elle-même. La représentation rend des classes entières d'erreurs impossibles, et pas seulement détectables.

## Vérifié sur le nombre premier de Mersenne record

2^136,279,841 − 1 (GIMPS, 12.10.2024 ; 41,024,320 chiffres décimaux) :

| Base | Couvre les nombres premiers jusqu'à | Dernier chiffre | pgcd(dernier, base) | Nombre de chiffres |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Observation structurelle

Le dernier chiffre est par construction premier avec la base ; tous ses facteurs premiers se trouvent donc au-delà de la couverture de la primorielle : 53 > 17 ; 67 > 23 ; 2297 > 31. Des nombres comme 51 et 57 sont structurellement impossibles comme dernier chiffre.

## La chaîne

Chaque nouveau nombre premier étend la primorielle (31# → 37# → …). La chaîne est infinie, exactement comme la liste des nombres premiers (Euclide).

## Note honnête

Nous ne prétendons ni nouveauté ni validation — uniquement des calculs vérifiés et une observation structurelle, vérifiables de façon indépendante. Traduction assistée par IA (Vibe, Mistral AI, GLM) ; corrections bienvenues.

## Licence

Documentation : réutilisation ouverte UE / CC BY-SA 4.0. Attribution : Nikolay Minchev, co-développé avec Vibe (Mistral AI, GLM).
