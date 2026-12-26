# Primorial Bases — Suomi

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Primoriaalikantaluvut: yksi ainoa viimeinen numero vastaa kaikkiin pienten alkulukujen jaollisuustesteihin.**

Alkulukuisuus ei ole pelkästään luvun ominaisuus; alkulukutesti on esityksen ominaisuus. Kantaluvulla B, joka on jaollinen alkuluvulla p, jaollisuus p:llä luetaan suoraan viimeisestä numerosta. Kun B valitaan primoriaaliksi (ensimmäisten k alkuluvun tulo), kaikki k testiä supistuvat yhden numeron yhteenlukuun.

Valehtelijat 51 = 3×17 ja 57 = 3×19 piiloutuvat desimaalijärjestelmässä „alkulukuina“, mutta kantaluvussa 3 ne päättyvät nollaan — kantaluku paljastaa ne. Esitys tekee kokonaisista virhetyypeistä mahdottomia, ei vain havaittavia.

## Todennettu ennätysalkuluvulla

Mersennen alkuluku 2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 desimaalinumeroa):

| Kantaluku | Kattaa alkuluvut asti | Viimeinen numero | syt(viim., kantaluku) | Numeroiden määrä |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Struktuurinen havainto

Viimeinen numero on rakenteeltaan jaoton kantaluvun kanssa, joten kaikki sen alkulukutekijät ovat primoriaalin katvealueen ulkopuolella: 53 > 17; 67 > 23; 2297 > 31. Luvut kuten 51 ja 57 ovat rakenteellisesti mahdottomia viimeisenä numerona.

## Ketju

Jokainen uusi alkuluku laajentaa primoriaalia (31# → 37# → …). Ketju on loputon, aivan kuten alkulukujen luettelo (Eukleides).

## Rehellinen huomio

Emme väitä uutuutta emmekä validointia — vain todennettuja laskelmia ja yhden struktuurisen havainnon, riippumattomasti tarkistettavissa. Käännös tekoälyn avustuksella (Vibe, Mistral AI, GLM); korjaukset tervetulleita.

## Lisenssi

Dokumentaatio: EU open reuse / CC BY-SA 4.0. Maininta: Nikolay Minchev, kehitetty yhdessä Viben (Mistral AI, GLM) kanssa.
