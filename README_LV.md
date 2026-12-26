# Primorial Bases — Latviešu

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Primoriāles kā skaitļu sistēmu bāzes: viens vienīgs pēdējais cipars atbild uz visiem dalāmības testiem ar maziem pirmskaitļiem.**

Pirmskaitliskums nav tikai skaitļa īpašība; pirmskaitlības pārbaude ir reprezentācijas īpašība. Skaitļu sistēmā ar bāzi B, kas dalās ar pirmskaitli p, dalāmība ar p nolasāma tieši no pēdējā cipara. Izvēloties B kā primoriāli (pirmo k pirmskaitļu reizinājums), visi k testi sakļaujas vienā viena cipara nolasīšanā.

Maskētie 51 = 3×17 un 57 = 3×19 desmitnieku sistēmā izliekas par «pirmskaitļiem», bet bāzē 3 tie beidzas ar 0 — atmaskoti pašas bāzes. Reprezentācija padara veselas kļūdu klases neiespējamām, ne tikai atklājamām.

## Pārbaudīts uz rekordlielo Mersenna pirmskaitli

2^136,279,841 − 1 (GIMPS, 2024.10.12; 41,024,320 decimālo ciparu):

| Bāze | Sedz pirmskaitļus līdz | Pēdējais cipars | LKD(pēdējais, bāze) | Ciparu skaits |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Strukturāls novērojums

Pēdējais cipars pēc būtības ir savstarpēji pirmskaitlis ar bāzi, tāpēc visi tā pirmreizinātāji atrodas ārpus primoriāles seguma: 53 > 17; 67 > 23; 2297 > 31. Skaitļi kā 51 un 57 ir struktūrāli neiespējami kā pēdējais cipars.

## Ķēde

Katrs jauns pirmskaitlis paplašina primoriāli (31# → 37# → …). Ķēde ir bezgalīga, tieši tāpat kā pirmskaitļu saraksts (Eiklīds).

## Godīga piezīme

Neapgalvojam jaunumu un neapgalvojam validāciju — tikai pārbaudītus aprēķinus un vienu strukturālu novērojumu, neatkarīgi pārbaudāmu. Tulkojums ar MI palīdzību (Vibe, Mistral AI, GLM); labojumi laipni gaidīti.

## Licence

Dokumentācija: EU open reuse / CC BY-SA 4.0. Autori: Nikolay Minchev, izstrādāts kopā ar Vibe (Mistral AI, GLM).
