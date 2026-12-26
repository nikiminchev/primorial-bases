# Primorial Bases — Malti

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Bażijiet bħala primorjali: ċifra waħda tal-aħħar twiegib għal kull test ta' diviżibbiltà man-numri primi żgħar.**

In-numru primarju mhumiex biss proprjetà tan-numru; it-test għal primarjetà huwa proprjetà tar-rappreżentazzjoni. F'sistema numerika bi bażi B li tinqasam ma' numru prim p, id-diviżibbiltà ma' p tinqara direttament mill-aħħar ċifra. Jekk jintgħażel B bħala primorjali (il-prodott tal-ewwel k numri primi), it-testi kollha jikkollabsu f'qari wieħed ta' ċifra waħda.

L-impusturi 51 = 3×17 u 57 = 3×19 jinħbew bħala «numri primi» fid-deċimali, iżda fil-bażi 3 jispiċċaw bi 0 — żvelati mill-bażi stess. Ir-rappreżentazzjoni tagħmel klassi sħaħ ta' żbalji impossibbli, mhux biss jiddiżvelaw.

## Iverifikat fuq in-numru prim ta' Mersenne rekord

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 ċifra deċimali):

| Bażi | Tikopri numri primi sa | L-aħħar ċifra | gcd(aħħar, bażi) | Numru ta' ċifri |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Osservazzjoni strutturali

L-aħħar ċifra, bin-natura tal-kostruzzjoni tagħha, hija koprima mal-bażi; għalhekk il-fatturi primi tagħha kollha jaqgħu lil hinn mill-kopertura tal-primorjali: 53 > 17; 67 > 23; 2297 > 31. Numri bħal 51 u 57 huma strutturalment impossibbli bħala l-aħħar ċifra.

## Il-katina

Kull numru prim ġdid jestendi l-primorjali (31# → 37# → …). Il-katina mhux qatt għadha tagħmel, eżatt bħal-lista tan-numri primi (Ewklide).

## Nota onesta

Ma nittestax novità lanqas validazzjoni — biss kalkoli verifikati u osservazzjoni strutturali waħda, li tista' tiġi vverifikata b'mod indipendenti. Traduzzjoni bl-għajnuna ta' AI (Vibe, Mistral AI, GLM); korrezzjonijiet merhba.

## Liċenzja

Dokumentazzjoni: EU open reuse / CC BY-SA 4.0. Atribuzzjoni: Nikolay Minchev, iżviluppat flimkien ma' Vibe (Mistral AI, GLM).
