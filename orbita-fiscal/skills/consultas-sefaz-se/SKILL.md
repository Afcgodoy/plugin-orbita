---
name: consultas-sefaz-se
description: >-
  consultas da SEFAZ-SE: 367 pareceres da Gerência de Orientação Tributária da Secretaria da Fazenda de Sergipe — 359 Pareceres Consultivos (a resposta à consulta de um contribuinte) e 8 Pareceres Normativos —, a interpretação da Fazenda para casos concretos, com assunto, ementa, data, autor e texto integral. Use SEMPRE que perguntarem como a SEFAZ-SE interpreta a legislação do ICMS (crédito fiscal, substituição tributária, DIFAL, isenção, PSDI, regime especial, Simples Nacional...), pedirem parecer ou consulta da SEFAZ-SE ou citarem o número dele. Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Consultas da SEFAZ-SE

Base com os **pareceres da SEFAZ-SE em consulta**: 367 documentos da Gerência de Orientação Tributária — 359 Pareceres
Consultivos e 8 Pareceres Normativos. Por ano: 2012 (4), 2013 (56), 2014 (27), 2015 (17), 2016 (12), 2017 (40), 2018
(41), 2019 (40), 2020 (10), 2021 (12), 2022 (5), 2023 (2), 2024 (19), 2025 (64), 2026 (15). Responda **a partir desta
base**, citando o número e o ano (`Parecer Consultivo 14/2025`) e a data. A base é atualizada no servidor do Órbita, que
confere as bibliotecas do legislacaoonline da SEFAZ-SE e carrega o que mudou.

A fonte é a **SEFAZ-SE**: os PDFs da biblioteca Pareceres Tributários do legislacaoonline (as consultas guardadas por
assunto e os pareceres normativos); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_se(base="consse", texto="diferencial aliquota")` |
| Os pareceres normativos | `pesquisar_se(base="consse", tipo="Parecer Normativo")` |
| Um assunto (a pasta do site) | `pesquisar_se(base="consse", assunto="Crédito fiscal", ordem="recente")` |
| Um pelo número | `obter_se(base="consse", documento="Parecer Consultivo 14/2025")` (ou `documento="14/2025"`) |
| Frase exata | `pesquisar_se(base="consse", texto='"energia eletrica"')` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, assuntos, última carga) | `cobertura_se(base="consse")` |

## Limites

- **Só o que a SEFAZ-SE publica** na biblioteca Pareceres Tributários: os pareceres de 2012 a 2026 (poucos de alguns
  anos), guardados por assunto; o mesmo parecer em dois assuntos vem uma vez, com os dois. A consulente vem sem nome no
  texto.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
