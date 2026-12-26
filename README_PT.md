# Primorial Bases — Português

Part of [primorial-bases](https://github.com/nikiminchev/primorial-bases) · [English](README.md)

**Bases de numeração como primoriais: um único último algarismo responde a todos os testes de divisibilidade por números primos pequenos.**

A primalidade não é uma propriedade apenas do número; o teste de primalidade é uma propriedade da representação. Numa base B divisível por um número primo p, a divisibilidade por p lê-se diretamente do último algarismo. Escolhendo B como um primorial (produto dos primeiros k números primos), todos os k testes reduzem-se a uma única leitura de um único algarismo.

Os impostores 51 = 3×17 e 57 = 3×19 escondem-se como «primos» no decimal, mas na base 3 terminam em 0 — desmascarados pela própria base. A representação torna classes inteiras de erros impossíveis, não apenas detetáveis.

## Verificado no recorde de primo de Mersenne

2^136,279,841 − 1 (GIMPS, 12.10.2024; 41,024,320 algarismos decimais):

| Base | Cobre primos até | Último algarismo | mdc(último, base) | Número de algarismos |
|---|---|---|---|---|
| 10 | 5 | — | — | 41,024,320 |
| 7# = 510,510 | 17 | 409,531 | 1 | ≈7,187,157 |
| 23# = 223,092,870 | 23 | 45,334,411 | 1 | ≈4,913,984 |
| 31# = 200,560,490,130 | 31 | 59,611,130,701 | 1 | ≈3,629,750 |

## Observação estrutural

O último algarismo é, por construção, coprimo com a base; portanto, todos os seus fatores primos ficam além da cobertura do primorial: 53 > 17; 67 > 23; 2297 > 31. Números como 51 e 57 são estruturalmente impossíveis como último algarismo.

## A cadeia

Cada novo primo estende o primorial (31# → 37# → …). A cadeia é infinita, exatamente como a lista dos primos (Euclides).

## Nota honesta

Não reivindicamos novidade nem validação — apenas cálculos verificados e uma observação estrutural, verificável de forma independente. Tradução com assistência de IA (Vibe, Mistral AI, GLM); correções bem-vindas.

## Licença

Documentação: EU open reuse / CC BY-SA 4.0. Atribuição: Nikolay Minchev, co-desenvolvido com Vibe (Mistral AI, GLM).
