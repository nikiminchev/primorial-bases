# Primorial Bases — Azərbaycan dili

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Say sistemlərinin əsasları primorial kimi: yeganə son rəqəm bütün kiçik sadə ədədlərlə bölünmə testlərinə cavab verir.**

Sadəlik yalnız ədədin xüsusiyyəti deyil; sadəliyin yoxlanılması təqdimatın xüsusiyyətidir. Sadə p ədədinə bölünən B əsasında p-yə bölünmə son rəqəmdən birbaşa oxunur. B-ni primorial (ilk k sadə ədədin hasili) kimi seçsək, bütün k test bir rəqəmin bir oxunmasına yığılır.

51 = 3×17 və 57 = 3×19 saxtakarları onluq sistemdə «sadə» kimi gizlənir, lakin 3 əsasında 0 ilə bitir — əsasın özü ifşa edir. Təqdimat bütöv səhv siniflərini mümkünsüz edir, yalnız aşkarlanabilən etmir.

## Rekord Mersenne sadə ədədində yoxlanılmış

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 onluq rəqəm):

| Əsas | Sadə ədədləri qədər əhatə edir | Son rəqəm | EBK(son, əsas) | Rəqəmlərin sayı |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Struktur müşahidə

Son rəqəm konstruksiyaya görə əsasla qarşılıqlı sadədir, ona görə bütün sadə bölənləri primorialın əhatəsindən kənarda yerləşir: 53 > 17; 67 > 23; 2297 > 31. 51 və 57 kimi ədədlər son rəqəm kimi struktural mümkünsüzdür.

## Zəncir

Hər yeni sadə ədəd primorialı genişləndirir (31# → 37# → …). Zəncir sonsuzdur, sadə ədədlərin siyahısı kimi (Evklid).

## Düzgün qeyd

Yenilik və ya təsdiq iddia etmirik — yalnız yoxlanılmış hesablamalar və bir struktural müşahidə, müstəqil yoxlanilabilən. Tərcümə AI köməyi ilə (Vibe, Mistral AI, GLM); düzəlişlər xoşdur.

## Lisenziya

Sənədləşmə: EU open reuse / CC BY-SA 4.0. Müəlliflik: Nikolay Minchev, Vibe (Mistral AI, GLM) ilə birgə inkişaf etdirilmiş.
