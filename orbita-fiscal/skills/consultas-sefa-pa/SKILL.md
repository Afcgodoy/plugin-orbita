---
name: consultas-sefa-pa
description: >-
  consultas da SEFA-PA: 930 manifestações da Diretoria de Tributação da Secretaria da Fazenda do Pará — 125 Soluções de Consulta, 189 Declarações de Ineficácia e 616 Pareceres Técnicos —, a interpretação da Fazenda para casos concretos, com ementa, data, tributo, quem assina e aprova e texto integral. Use SEMPRE que perguntarem como a SEFA-PA interpreta a legislação do ICMS (antecipação especial, substituição tributária, MVA, diferimento, crédito presumido, isenção, SEMEAR...), do ITCD ou do IPVA, pedirem solução de consulta ou parecer técnico da SEFA-PA ou citarem o número dele. Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Consultas da SEFA-PA

Base com as **manifestações da SEFA-PA em consulta**: 930 documentos da Diretoria de Tributação — 125 Soluções de
Consulta (2016–2026), 189 Declarações de Ineficácia (2017–2025) e 616 Pareceres Técnicos (2011–2024). Por ano: 2011
(72), 2012 (56), 2013 (43), 2014 (69), 2015 (51), 2016 (54), 2017 (85), 2018 (83), 2019 (128), 2020 (35), 2021 (58), 2022
(47), 2023 (51), 2024 (28), 2025 (7), 2026 (6); 57 sem data no texto. Responda **a partir desta base**, citando o número
e o ano (`Solução de Consulta nº 002/2024`, `Parecer Técnico nº pr010/2014`) e a data. A base é atualizada no servidor
do Órbita, que confere o índice de legislação do site da SEFA-PA e carrega o que mudou.

A fonte é a **SEFA-PA**: os PDFs das Soluções de Consulta e das Declarações de Ineficácia listadas no índice de
legislação do site e os dos Pareceres Técnicos listados no sumário em PDF (por seção: ICMS, MVA, SEMEAR, ITCD, IPVA);
cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_pa(base="conspa", texto="antecipacao especial")` |
| As soluções mais novas | `pesquisar_pa(base="conspa", tipo="Solução de Consulta", ordem="recente")` |
| Sem as consultas ineficazes | `pesquisar_pa(base="conspa", texto="diferimento", resultado="respondida")` |
| Uma pelo número | `obter_pa(base="conspa", documento="Solução de Consulta nº 002/2024")` |
| Frase exata | `pesquisar_pa(base="conspa", texto='"energia eletrica"')` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, tipos, última carga) | `cobertura_pa(base="conspa")` |

## Limites

- **Só o que a SEFA-PA publica** no índice de legislação e no sumário dos pareceres técnicos; as respostas anteriores a
  2011 não estão publicadas. A consulente vem sem nome no texto.
- 57 manifestações vêm sem data no texto (assinadas sem data): ficam fora do `ano` e da ordem por data; a busca por
  palavra as alcança.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
