---
name: consultas-sefaz-to
description: >-
  consultas da SEFAZ-TO — FONTE NÃO OFICIAL: 538 respostas da Diretoria de Tributação a consultas tributárias, de 2013 a 2025, das cópias que o Wayback Machine guardou do site de legislação da SEFAZ-TO (fora do ar) e da reprodução do NormasBrasil, com número, processo, consulente, assunto, ementa e texto. Use SEMPRE que perguntarem como a SEFAZ-TO interpretou a legislação do ICMS do Tocantins (substituição tributária, crédito presumido, TARE, isenção, diferimento, documentos fiscais, Simples Nacional...), do ITCD ou de taxa numa consulta, pedirem resposta a consulta do Tocantins ou citarem o número dela. Responda A PARTIR DESTA BASE, avisando que a fonte não é oficial e citando número, ano e data.
---

# Consultas da SEFAZ-TO

Base com as **respostas da Diretoria de Tributação (DTRI) da SEFAZ-TO a consultas tributárias**: 538 consultas de 2013
a 2025. Por ano: 2013 (11), 2014 (36), 2015 (64), 2016 (60), 2017 (48), 2018 (30), 2019 (35), 2020 (49), 2021 (62),
2022 (49), 2023 (57), 2024 (35), 2025 (2). A mais recente é a nº 057/2025, de 16/12/2025. Responda **a partir desta base**, citando o número e o ano (`Consulta SEFAZ-TO nº 028/2015`) e a data — e
**dizendo sempre que a fonte não é oficial**.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_to(base="consto", texto="substituicao tributaria")` |
| Um tributo | `pesquisar_to(base="consto", texto='"credito presumido"', tributo="ICMS")` |
| O consulente | `pesquisar_to(base="consto", interessado="Seara", ordem="recente")` |
| Pelo processo | `pesquisar_to(base="consto", processo="2015/6040/502773")` |
| Uma pelo número | `obter_to(base="consto", documento="Consulta SEFAZ-TO nº 028/2015")` (ou `"Consulta 28/2015"`) |
| Os mais novos primeiro | `ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_to(base="consto")` |

## Limites

- **Só o que as duas fontes guardaram**: 10 consultas vêm só com a linha da tabela de consultas do ano, sem o texto da
  resposta (a ficha avisa), 76 sem ementa e 12 sem data (ficam fora do `ano` e da ordem por data; a busca por palavra
  as alcança). De 2025 há só 2 respostas: o NormasBrasil ainda não reproduziu as demais.
- **O NormasBrasil às vezes cataloga errado**: a base filtra o que não é consulta da SEFAZ-TO, e a data vem da
  assinatura da resposta (o título do site pode errar o ano). Confira número e data no texto.
- **A ementa** é o trecho destacado antes da exposição; quando a resposta não o tem, vem a da tabela do ano (a ficha
  avisa) ou nada.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
