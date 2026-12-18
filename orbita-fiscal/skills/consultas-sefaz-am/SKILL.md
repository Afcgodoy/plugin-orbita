---
name: consultas-sefaz-am
description: >-
  consultas da SEFAZ-AM: 903 Soluções de Consulta publicadas no Diário Oficial Eletrônico da SEFAZ (2014 a 2026; respondidas pela Auditoria Tributária e, depois, pelo DETRI), a interpretação da Fazenda do Amazonas para casos concretos, com ementa, processo, data, autor e texto, e 857 perguntas e respostas do Plantão Fiscal, a orientação geral do site. Use SEMPRE que perguntarem como a SEFAZ-AM interpreta a legislação do ICMS (Zona Franca de Manaus, incentivos da Lei 2.826/2003, crédito estímulo, diferimento, substituição tributária, antecipação, DIFAL, isenção), do IPVA, do ITCMD ou das taxas, pedirem solução de consulta da SEFAZ-AM ou citarem o número dela. Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Consultas da SEFAZ-AM

Base com as **consultas da SEFAZ-AM**: 1.760 documentos — 903 Soluções de Consulta (2014 a 2026; por órgão: Auditoria
Tributária (891), Departamento de Tributação — DETRI (11), GSER (1)) e 857 perguntas do Plantão Fiscal (96 assuntos,
sem data). Por ano (as soluções): 2014 (321), 2015 (225), 2016 (31), 2017 (14), 2018 (17), 2019 (52), 2020 (21), 2021
(12), 2022 (88), 2023 (44), 2024 (36), 2025 (28), 2026 (14). A base é atualizada no servidor do Órbita. Responda **a
partir desta base**, citando o número e o ano (`Solução de Consulta 026/2023 – AT`) e a data.

A fonte é a **SEFAZ-AM**: as Soluções de Consulta publicadas no Diário Oficial Eletrônico da SEFAZ (DOE-SEFAZ/AM,
online.sefaz.am.gov.br/doe; o sistema de normas da SEFAZ não tem área de consultas) e as perguntas e respostas do
Plantão Fiscal (sistemas.sefaz.am.gov.br/get/PlantaoInternet); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_am(base="consam", texto="credito estimulo")` |
| Só as soluções, as mais novas | `pesquisar_am(base="consam", texto="diferimento", tipo="Solução de Consulta", ordem="recente")` |
| O Plantão Fiscal de um assunto | `pesquisar_am(base="consam", tipo="Plantão Fiscal", assunto="substituicao")` |
| Uma solução pelo número | `obter_am(base="consam", documento="Solução de Consulta 026/2023 – AT")` (ou `"SC 26/2023"`) |
| O que a base cobre | `cobertura_am(base="consam")` |

## Limites

- **Só o que o DOE-SEFAZ publicou e já foi lido** (o sistema de normas da SEFAZ não tem área de consultas): a coleta das
  edições antigas do diário continua, e a base cresce com as cargas. 527 soluções vêm **só com a ementa** (em 2014 e
  2015, a consulta respondida no edital da Auditoria; a ficha avisa) e, nelas, a data é a da publicação.
- **O Plantão Fiscal** é o do site: o mesmo par em dois assuntos fica uma vez, no assunto mais específico.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
