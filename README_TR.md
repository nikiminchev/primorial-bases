# Primorial Bases — Türkçe

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Sayı sistemlerinin tabanları primorial olarak: tek bir son basamak, küçük asal sayılarla bölünebilirlik testlerinin tümüne cevap verir.**

Asallık yalnızca sayının bir özelliği değildir; asallık testi gösterimin bir özelliğidir. Bir p asal sayısına bölünen B tabanında, p ile bölünebilirlik doğrudan son basamaktan okunur. B bir primorial (ilk k asal sayının çarpımı) olarak seçildiğinde, k testin tümü tek bir basamağın tek bir okunmasına indirgenir.

51 = 3×17 ve 57 = 3×19 sahtekârları onluk sistemde «asal» gibi gizlenir, ama 3 tabanında 0 ile biter — tabanın kendisi tarafından deşifre edilirler. Gösterim hata sınıflarının tamamını imkânsız kılar, yalnızca tespit edilebilir olmaz.

## Rekor Mersenne asal sayısı üzerinde doğrulandı

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 onluk basamak):

| Taban | Asalları şu kadar kapsar | Son basamak | ebob(son, taban) | Basamak sayısı |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Yapısal gözlem

Son basamak, yapısı gereği tabanla aralarında asaldır; bu nedenle tüm asal çarpanları primorialın kapsamının ötesindedir: 53 > 17; 67 > 23; 2297 > 31. 51 ve 57 gibi sayılar son basamak olarak yapısal olarak imkânsızdır.

## Zincir

Her yeni asal sayı primorialı genişletir (31# → 37# → …). Zincir, asal sayıların listesi gibi sonsuzdur (Öklid).

## Dürüst not

Yenilik veya doğrulama iddia etmiyoruz — yalnızca doğrulanmış hesaplar ve bağımsız olarak doğrulanabilir bir yapısal gözlem. Çeviri AI yardımıyla (Vibe, Mistral AI, GLM); düzeltmeler memnuniyetle karşılanır.

## Lisans

Dokümantasyon: EU open reuse / CC BY-SA 4.0. Atıf: Nikolay Minchev, Vibe (Mistral AI, GLM) ile birlikte geliştirilmiştir.
