# Primorial Bases — Magyar

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Primoriális alapú számrendszerek: egyetlen utolsó számjegy válaszol az összes kis prímmel való oszthatósági tesztre.**

A prímség nem csak a szám tulajdonsága; a prímteszt a reprezentáció tulajdonsága. Egy B alapú számrendszerben, ahol B osztható egy p prímmel, a p-vel való oszthatóság közvetlenül az utolsó számjegyből olvasható le. Ha B-t prímóriálként választjuk (az első k prím szorzata), mind a k teszt egyetlen számjegy egyetlen leolvasásává esik össze.

A csalók, 51 = 3×17 és 57 = 3×19, tízes számrendszerben „prímeknek“ adja ki magát, de 3-as alapban 0-ra végződnek — maga az alap leplezi le őket. A reprezentáció egész hibaosztályokat tesz lehetetlenné, nemcsak kimutathatóvá.

## Ellenőrizve a rekord Mersenne-prímen

2^136,279,841 − 1 (GIMPS, 2024.10.12.; 41,024,320 tizes számjegy):

| Alap | Prímeket lefed | Utolsó számjegy | lnko(utolsó, alap) | Számjegyek száma |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Szerkezeti megfigyelés

Az utolsó számjegy szerkezeti okból relatív prím az alaphoz, ezért minden prímosztója a prímóriál fedezetén túl fekszik: 53 > 17; 67 > 23; 2297 > 31. Az 51 és 57 számok utolsó számjegyként szerkezetileg lehetetlenek.

## A lánc

Minden új prím kiterjeszti a prímóriált (31# → 37# → …). A lánc végtelen, pontosan ahogy a prímek listája (Euklidész).

## Őszinte megjegyzés

Nem állítunk újat és nem állítunk validációt — csak ellenőrzött számításokat és egy szerkezeti megfigyelést, függetlenül ellenőrizhetően. Fordítás AI segítségével (Vibe, Mistral AI, GLM); javítások örömmel fogadva.

## Licenc

Dokumentáció: EU open reuse / CC BY-SA 4.0. Szerzőség: Nikolay Minchev, a Vibe-val (Mistral AI, GLM) közösen fejlesztve.
