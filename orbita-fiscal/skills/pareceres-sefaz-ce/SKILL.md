---
name: pareceres-sefaz-ce
description: >-
  pareceres de consulta tributária da SEFAZ-CE (Secretaria da Fazenda do Ceará): 301 respostas da Célula de Consultoria e Normas (CECON) a consultas de contribuintes, os que a SEFAZ publicou no SefazLegis (2016 a 2026), com número, data, ementa, a consulta e a resposta. Use SEMPRE que perguntarem como a Fazenda do Ceará interpreta a legislação, qual a posição da SEFAZ-CE ou da CECON, pedirem parecer ou consulta tributária do Ceará, ou tratarem de ICMS, FDI, diferimento, substituição tributária, carga líquida, crédito, DIFAL, base de cálculo reduzida ou isenção no CE. A resposta vale para o caso concreto, sob a norma da época: confira a legislação vigente em legislacao-tributaria-ceara. Responda A PARTIR DESTA BASE, citando número e data do parecer.
---

# Pareceres da SEFAZ-CE

Base com os **pareceres de consulta tributária da SEFAZ-CE**: 301 respostas da Célula de Consultoria e Normas (CECON)
a consultas de contribuintes — ICMS (297), (não identificado) (2), FDI (1), FECOP (1). Por ano: 2016 (16), 2017 (11),
2018 (17), 2019 (15), 2020 (6), 2021 (9), 2022 (19), 2023 (58), 2024 (97), 2025 (39), 2026 (14). É a interpretação da
Fazenda do Ceará, em resposta à consulta de um contribuinte. Responda **a partir desta base**, citando o número do
parecer (`Parecer CECON 682/2023`) e a data. Os pareceres entram quando a busca no SefazLegis é refeita (o portal exige
verificação de captcha, e a atualização no servidor do Órbita não busca sozinha): o que está aqui é o que a SEFAZ
publicou até a última busca.

A fonte é o **SefazLegis** (sefazlegis.sefaz.ce.gov.br), o portal de legislação da SEFAZ-CE, que publica os pareceres
da Célula de Consultoria e Normas (CECON) com a consulente anonimizada; cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ce(base="consce", texto="diferimento importacao")` |
| Frase exata | `texto='"carga liquida"'` |
| Excluir termo | `texto="credito", sem=["energia"]` |
| Um tributo | `texto="isencao", tributo="ICMS"` |
| Um período | `texto="difal", ano="2023-2026"` |
| Um parecer pelo número | `pesquisar_ce(base="consce", numero="682", ano="2023")` ou `obter_ce(base="consce", documento="Parecer CECON 682/2023")` |
| Os mais novos primeiro | `texto="fdi", ordem="recente"` |
| O que a base cobre (por ano, tributo) | `cobertura_ce(base="consce")` |

## Hierarquia

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época. Os anteriores a 2020 (59) citam o
  RICMS antigo (Decreto 24.569/1997, substituído pelo Decreto 33.327/2019); os anteriores a 2024, a Lei 12.670/1996
  (sucedida pela Lei 18.665/2023). Confira o dispositivo em `orbita-fiscal:legislacao-tributaria-ceara` antes de aplicar e diga ao
  usuário a data do parecer. Entendimento novo da SEFAZ prevalece sobre o parecer antigo.
- **Não vincula o Judiciário nem o contencioso**: o CONAT pode decidir de outro modo (`orbita-fiscal:resolucoes-conat-ce`).

## Limites

- **Só os pareceres que a SEFAZ-CE publicou no SefazLegis**, com a consulente anonimizada ("XXX"): o que não foi
  publicado não está aqui, e a lista vem de buscas feitas no portal — pode faltar parecer.
- **Sem número**: 9 pareceres não trazem número no título nem no texto; a ficha os chama pelo código de autenticação do
  PDF (`Parecer CECON sem número (código 19C1383D)`), que se confere em www2.sefaz.ce.gov.br/ConsultaDoc/.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
