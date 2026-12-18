---
name: consultas-sefaz-rn
description: >-
  consultas da SEFAZ-RN: 252 respostas da Fazenda do Rio Grande do Norte a consultas de contribuintes — 194 decisões da COJUP em consulta (2011 a 2017) e 58 Respostas à Consulta (2023 e 2024) —, a interpretação da Fazenda para casos concretos, com assunto, ementa, data e texto integral. Use SEMPRE que perguntarem como a SEFAZ-RN interpreta a legislação do ICMS (DIFAL, isenção, redução de base de cálculo, substituição tributária, antecipação, crédito fiscal...), pedirem consulta ou resposta da SEFAZ-RN ou citarem o número dela. Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Consultas da SEFAZ-RN

Base com as **respostas da SEFAZ-RN a consultas de contribuintes**: 252 documentos — 194 decisões da COJUP em consulta
(até 2017) e 58 Respostas à Consulta (2023 e 2024). Por ano: 2011 (45), 2012 (1), 2013 (60), 2014 (39), 2015 (15), 2017
(28), 2023 (34), 2024 (24). Responda **a partir desta base**, citando o número e o ano (`Resposta à Consulta 3/2023`,
`Consulta — Decisão 11/2013-COJUP`) e a data. A base é atualizada no servidor do Órbita, que confere as pastas do site
de documentos da SEFAZ-RN e carrega o que mudou.

A fonte é a **SEFAZ-RN**: as decisões da COJUP em consulta (pasta PAT/Decisões COJUP/Consulta, 2011 a 2017) e as
Respostas à Consulta (pasta PAT/Respostas de Consultas, 2023 e 2024) do site de documentos; cada ficha traz o link do
original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_rn(base="consrn", texto="diferencial aliquota")` |
| Só as Respostas à Consulta | `pesquisar_rn(base="consrn", orgao="SEFAZ-RN", ordem="recente")` |
| Só as decisões da COJUP | `pesquisar_rn(base="consrn", texto="substituicao tributaria", orgao="COJUP")` |
| Uma pelo número | `obter_rn(base="consrn", documento="Resposta à Consulta 3/2023")` (ou `documento="3/2023"`) |
| Frase exata | `pesquisar_rn(base="consrn", texto='"garantia estendida"')` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, filtros, última carga) | `cobertura_rn(base="consrn")` |

## Limites

- **Só o que a SEFAZ-RN publicou**: as decisões da COJUP de 2011, 2013 a 2015 e 2017 e as Respostas à Consulta de 2023
  e 2024. **Não há nada de 2018 a 2022 nem de 2025 em diante** no site.
- As decisões da COJUP são PDFs digitalizados: o texto veio por OCR (o campo `avisos` da ficha diz).

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
