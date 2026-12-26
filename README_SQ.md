# Primorial Bases — Shqip

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Baza e sistemeve numerike si primorialë: një shifër e fundit e vetme përgjigjet të gjithë testeve të pjesëtueshmërisë me numrat e thjeshtë të vegjël.**

Thjeshtësia nuk është vetëm veti e numrit; kontrolli i thjeshtësisë është veti e paraqitjes. Në një bazë B të pjesëtueshme me një numër të thjeshtë p, pjesëtueshmëria me p lexohet drejtpërdrejt nga shifra e fundit. Kur zgjedhim B si primorial (prodhimi i k numrave të parë të thjeshtë), të gjitha k testet reduktohen në një lexim të vetëm të një shifre të vetme.

Falsifikuesit 51 = 3×17 dhe 57 = 3×19 fshihen si «të thjeshtë» në sistemin dhjetor, por në bazën 3 mbarojnë me 0 — zbuluar nga vetë baza. Paraqitja i bën klasa të tëra gabimesh të pamundura, jo vetëm të zbulueshme.

## Verifikuar te numri rekord i thjeshtë i Mersenne

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 shifra dhjetore):

| Baza | Mbulon numrat e thjeshtë deri në | Shifra e fundit | pmp(shifra, baza) | Numri i shifrave |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Vëzhgim strukturor

Shifra e fundit është nga konstruksioni koprimore me bazën, ndaj të gjithë faktorët e saj të thjeshtë qëndrojnë përtej mbulimit të primorialit: 53 > 17; 67 > 23; 2297 > 31. Numrat si 51 dhe 57 janë strukturalisht të pamundur si shifra e fundit.

## Zinxhiri

Çdo numër i thjeshtë i ri e zgjat primorialin (31# → 37# → …). Zinxhiri është i pafund, siç është dhe lista e numrave të thjeshtë (Euklidi).

## Shënim i sinqertë

Nuk pretendojmë risi as validim — vetëm llogaritje të verifikuara dhe një vëzhgim strukturor, të verifikueshëm në mënyrë të pavarur. Përkthimi me ndihmën e AI (Vibe, Mistral AI, GLM); korrigjimet janë të mirëseardhura.

## Licencë

Dokumentacioni: EU open reuse / CC BY-SA 4.0. Autorësia: Nikolay Minchev, bashkëzhvilluar me Vibe (Mistral AI, GLM).
