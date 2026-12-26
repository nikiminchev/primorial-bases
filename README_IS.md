# Primorial Bases — Íslenska

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Tölukerfi með frumfeldisgrunntölum: ein einasta síðasta tala svara öllum deilanleikaprófum með litlum frumtölum.**

Frumtölueiginleiki er ekki aðeins eiginleiki tölunnar sjálfrar; prufan á frumtölueiginleika er eiginleiki framsetningarinnar. Í tölukerfi með grunntölu B sem deilanleg er með frumtölu p, er deilanleiki með p lesinn beint úr síðustu tölustafnum. Ef B er valin sem frumfeldi (margfeldi fyrstu k frumtalna), falla allar k prufanir saman í eitt aflestur af einum tölustaf.

Svikaranir 51 = 3×17 og 57 = 3×19 fela sig sem „frumtölur“ í tuguforminu, en í grunntölu 3 enda þeir á 0 — uppvaktnir af grunntölunni sjálfri. Framsetning gerir heila villuflokka ómögulega, ekki einungis greinanlega.

## Sannreynt á metafrumtölu Mersenne

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 tölustafir í tugakerfi):

| Grunntala | Þekur frumtölur upp í | Síðasti tölustafur | gcd(síðasti, grunntala) | Fjöldi tölustafa |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Kerfisleg athugun

Síðasti tölustafurinn er eftir smíði ólíkur í deilingu við grunntöluna; þess vegna liggja allir frumþættir hans fyrir utan þekju frumfeldisins: 53 > 17; 67 > 23; 2297 > 31. Tölur eins og 51 og 57 eru ómögulegar sem síðasti tölustafur.

## Keðjan

Hver ný frumtala lengir frumfeldið (31# → 37# → …). Keðjan er endalaus, nákvæmlega eins og listi frumtaltalnanna (Evklíð).

## Staðráðandi athugasemd

Við gerum ekki tilkall til nýjunga né staðfestingar — aðeins sannreyndar útreikninga og eina kerfislega athugun, sem hægt er að sannreyna sjálfstætt. Þýðing með aðstoð gervigreindar (Vibe, Mistral AI, GLM); leiðréttingar velkomnar.

## Notkunarleyfi

Skjölun: EU open reuse / CC BY-SA 4.0. Höfundarmerking: Nikolay Minchev, þróað með Vibe (Mistral AI, GLM).
