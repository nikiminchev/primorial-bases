# Primorial Bases — Lëtzebuergesch

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Zuelenbasen als Primorialen: eng eenzeg lescht Ziffer äntwert op all Deelbarkeetstester mat klenge Primzuelen.**

Primzuel-Eegeschafte sinn net nëmmen eng Eegeschafte vun der Zuel selwer; de Primtest ass eng Eegeschafte vun der Representatioun. An enger Basis B, déi duerch eng Primzuel p dividéierbar ass, gëtt d'Deelbarkeet mam p direkt vun der leschter Ziffer ofgelesen. Wann B als Primorial (Produit vun de éischte k Primzuelen) gewielt gëtt, falen all k Tester op een eenzegen Ofleeë vun enger eenzeger Ziffer zesummen.

D'Betrüger 51 = 3×17 an 57 = 3×19 verstoppe sech als „Primzuelen“ am Dezimalsystem, ma an der Basis 3 enden se mat 0 — entlarv vun der Basis selwer. D'Representatioun mécht ganz Klasse vu Feeler onmoiglech, net nëmme entdeckbar.

## Verifizéiert op der Rekord-Mersenne-Primzuel

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 Dezimalzifferen):

| Basis | Deckt Primzuelen of bis | Lescht Ziffer | gcd(lescht, Basis) | Zuel vu Zifferen |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturell Observatioun

D'lescht Ziffer ass per Konstruktioun zur Basis relativ primzuel, dofir leien all hir Primfakteren baussent der Deckung vum Primorial: 53 > 17; 67 > 23; 2297 > 31. Zuelen wéi 51 a 57 sinn als lescht Ziffer strukturell onmoiglech.

## D'Kette

All nei Primzuel vergréissert de Primorial (31# → 37# → …). D'Kette ass endlos, genee wéi d'Lëscht vun de Primzuelen (Euklid).

## Eierlech Notiz

Mir maache kee Usproch op Neiegkeet nach op Validatioun — nëmmen verifizéiert Berechnungen an eng strukturell Observatioun, onofhängeg noodréckbar. Iwwersetzung mat AI-Hëllefe (Vibe, Mistral AI, GLM); Correcture wëllkomm.

## Lizenz

Dokumentatioun: EU open reuse / CC BY-SA 4.0. Autor: Nikolay Minchev, matentwéckelt mam Vibe (Mistral AI, GLM).
