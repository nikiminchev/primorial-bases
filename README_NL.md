# Primorial Bases — Nederlands

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Talstelsels met primoriaal-grondtallen: één enkel laatste cijfer beantwoordt alle deelbaarheidstests met kleine priemgetallen.**

Priem-zijn is niet alleen een eigenschap van het getal; de toets op priem-zijn is een eigenschap van de voorstelling. In een talstelsel met grondtal B, deelbaar door een priemgetal p, is de deelbaarheid door p rechtstreeks af te lezen uit het laatste cijfer. Kies B als een primoriaal (product van de eerste k priemgetallen), dan vallen alle k toetsen samen tot één enkele lezing van één cijfer.

De indringers 51 = 3×17 en 57 = 3×19 verschuilen zich als „priemgetallen“ in het decimale stelsel, maar in grondtal 3 eindigen ze op 0 — ontmaskerd door het grondtal zelf. De voorstelling maakt hele klassen fouten onmogelijk, niet alleen aantoonbaar.

## Geverifieerd op het record-Mersennepriemgetal

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 decimale cijfers):

| Grondtal | Dekkt priemgetallen tot | Laatste cijfer | ggdn(laatste, grondtal) | Aantal cijfers |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Structurele waarneming

Het laatste cijfer is per constructie copriem met het grondtal, dus al zijn priemfactoren liggen buiten het bereik van het primoriaal: 53 > 17; 67 > 23; 2297 > 31. Getallen als 51 en 57 zijn structureel onmogelijk als laatste cijfer.

## De keten

Elk nieuw priemgetal breidt het primoriaal uit (31# → 37# → …). De keten is eindeloos, precies zoals de lijst van priemgetallen (Euclides).

## Eerlijke noot

Wij claimen geen nieuwheid en geen validatie — alleen gecontroleerde berekeningen en één structurele waarneming, onafhankelijk verifieerbaar. Vertaling met AI-hulp (Vibe, Mistral AI, GLM); correcties welkom.

## Licentie

Documentatie: EU open hergebruik / CC BY-SA 4.0. Naamsvermelding: Nikolay Minchev, mede-ontwikkeld met Vibe (Mistral AI, GLM).
