---
name: pareceres-pgfn
description: >-
  Pareceres da PGFN (Procuradoria-Geral da Fazenda Nacional): 220 pareceres de 2017 a 2026 — os tributários que a PGFN publica na Cidadania Tributária, com a tese que ela mesma resume, e os do Regime de Recuperação Fiscal dos estados —, com número, data, ementa, tese, conclusão, parecerista, processo SEI, consulente, normas citadas e os pareceres que citam e que os citam. Use SEMPRE que perguntarem qual o entendimento da PGFN, pedirem um Parecer SEI ou Parecer PGFN/CAT, ou tratarem de interpretação da legislação tributária federal pela Procuradoria (contribuições, IRPF, IRPJ, CSLL, PIS, Cofins, IPI, Simples Nacional, prescrição, repetição de indébito, dívida ativa, benefícios fiscais, IBS e CBS) ou do Regime de Recuperação Fiscal (LC 159/2017, LC 178/2021).
---

# Pareceres da PGFN

Base com os **pareceres da Procuradoria-Geral da Fazenda Nacional (PGFN)** que a própria PGFN e o Conselho de
Supervisão do RRF publicam: 220 pareceres de **04/2017 a 08/2026** — 185 **tributários** (Cidadania
Tributária) e 36 do **Regime de Recuperação Fiscal**. Espécies: Parecer SEI (169), Parecer PGFN/CAT (40), Parecer Conjunto SEI (5), Nota SEI (4), Despacho SEI (1), Parecer PGFN/CAT/CRJ (1). Por ano: 2017 (13), 2018 (34), 2019 (26), 2020 (15), 2021 (35), 2022 (19), 2023 (20), 2024 (16), 2025 (18), 2026 (11). Responda **a partir
desta base**, citando a espécie e o número como a ficha os escreve (`Parecer SEI nº 3098/2023/MF`, `Parecer PGFN/CAT nº
1563/2017`), a data, a **tese** e a **conclusão** — é o que permite ao usuário localizar o original.

As fontes são duas páginas oficiais (campo `colecao`):

- **Tributários** — as páginas por ano "Pareceres PGFN" da **Cidadania Tributária da PGFN** (gov.br/pgfn), 2017 em
  diante: cada parecer com o PDF e a **tese** que a própria PGFN resume ("A Procuradoria da Fazenda Nacional entende
  que: ...", campo `tese`);

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pareceres_pgfn(texto="salario-maternidade contribuicao")` |
| Frase exata | `pesquisar_pareceres_pgfn(texto='"repeticao de indebito"')` |
| Palavra composta | escreva como o texto, com o hífen (`salario-maternidade`) ou como duas palavras soltas (`salario maternidade`); entre aspas e sem o hífen (`'"salario maternidade"'`) não acha |
| Só os tributários / só os do RRF | `pesquisar_pareceres_pgfn(texto="prescricao", colecao="tributarios")` · `pesquisar_pareceres_pgfn(texto="vedacoes", colecao="recuperação fiscal")` |
| Um parecer pelo número | `obter_parecer_pgfn(parecer="3098/2023")` (aceita `Parecer SEI nº 3098/2023/MF`, `PGFN/CAT 1563/2017`, `13142` e o número do documento SEI) |
| Quem consultou | `pesquisar_pareceres_pgfn(texto="", consulente="Receita Federal")` (ou `"Tesouro"`, `"Conselho"`) |
| Uma norma citada | `pesquisar_pareceres_pgfn(texto="", norma="LC 214/2025")` (`"Lei Complementar 214"`, `"Lei 9.430/1996"`, `"LRF"` também servem) |
| Um estado (os do RRF) | `pesquisar_pareceres_pgfn(texto="vedacoes", estado="RJ")` |
| Um processo SEI (todos os pareceres dele) | `obter_parecer_pgfn(parecer="12105.100709/2021-58")` |
| Texto integral | `obter_parecer_pgfn(parecer="...")` com o identificador que a busca devolveu |
| Os mais novos primeiro | `pesquisar_pareceres_pgfn(texto="ibs cbs", ordem="recente")` |
| Uma ação no STF | `pesquisar_pareceres_pgfn(texto="6930")` — só o número, como o texto o escreve (o "nº" entre a sigla e o número impede a frase `"ADI 6930"`; com ou sem o ponto do milhar, tente as duas) |

## Hierarquia

- **É a manifestação jurídica da PGFN, órgão consultivo**: nos tributários, a interpretação da legislação em consulta da
  Receita Federal, de outro órgão ou interna — a **tese** é a forma que a própria PGFN dá ao entendimento; nos do RRF, a
  resposta ao Conselho de Supervisão ou à STN. O parecer aprovado orienta a administração; **não vincula o Judiciário**,
  e o contribuinte não está obrigado a ele.
- **Um parecer posterior pode rever o anterior**: antes de citar, veja `citado_por` (33 pareceres são
  citados por outro da base) e busque o tema com `ordem="recente"`.
- **1 é do próprio Conselho de Supervisão** (o 17782/2021), não da PGFN: a ficha avisa.

## Limites

- **Só os pareceres que a PGFN e o Conselho publicam** nessas páginas: não é o acervo inteiro de pareceres da PGFN, e a
  ausência de resultado não prova que a PGFN não se manifestou.
- **47 pareceres, quase todos de 2017–2018, foram lidos por OCR** (PDF digitalizado ou com camada de texto
  ruim; campo `ocr`): a ficha avisa e pode haver erro de leitura — confira no PDF (`url`). Nesses, quando o cabeçalho
  está ilegível, o número vem do título da página e a ementa é a tese.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
