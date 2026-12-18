---
name: decisoes-primeira-instancia-am
description: >-
  decisões de 1ª instância da SEFAZ-AM: 133.413 ementas publicadas no Diário Oficial Eletrônico da SEFAZ — 133.145 decisões singulares da Auditoria Tributária e 268 acórdãos das Turmas de Julgamento —, com interessado, processo, AINF, julgador, desfecho e a marca do recurso de ofício. Use SEMPRE que perguntarem como a 1ª instância do Amazonas decide uma impugnação de AINF ou um pedido de restituição de ICMS, IPVA ou ITCMD (decadência, prescrição, nulidade, revelia, multa), pedirem decisão da Auditoria Tributária ou de Turma de Julgamento, ou citarem o número dela (1158/2021-AT, 000.042/2026-3ªT), o processo ou o AINF. Responda A PARTIR DESTA BASE, citando número, data e julgador.
---

# Decisões de 1ª instância da SEFAZ-AM

Base com as **decisões de 1ª instância do contencioso tributário do Amazonas**, como o DOE-SEFAZ as publica (**só a
ementa**): 133.413 documentos — 133.145 decisões singulares da Auditoria Tributária (`Decisão 1158/2021-AT`) e 268
acórdãos das Turmas de Julgamento (08/2026 a 11/2026, `Acórdão 000.042/2026-3ªT`). Por ano: 2013 (216), 2014 (1.214),
2015 (52.869), 2016 (15.534), 2017 (3.243), 2018 (1.976), 2019 (9.111), 2020 (17.642), 2021 (3.516), 2022 (857), 2023
(1.488), 2024 (21.392), 2025 (1.512), 2026 (2.842). A base é atualizada no servidor do Órbita. Responda **a partir desta
base**, citando o número, a data e o julgador.

A fonte é a **SEFAZ-AM**: o Diário Oficial Eletrônico da SEFAZ (DOE-SEFAZ/AM, online.sefaz.am.gov.br/doe), que publica
nos editais da Auditoria Tributária as ementas das decisões de 1ª instância; cada ficha traz o link do PDF da edição
(`url`) e o número dela (`edicao`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_am(base="primam", texto="decadencia icms")` |
| Os acórdãos das Turmas, os mais novos primeiro | `pesquisar_am(base="primam", tipo="Acórdão de Turma", ordem="recente")` |
| Pelo tributo e o desfecho | `pesquisar_am(base="primam", texto="prescricao", tributo="IPVA", lancamento="improcedente")` |
| Um processo (e o recurso no CRF) | `pesquisar_am(base="primam", processo="01.01.014101.075002/1952")` |
| Um interessado | `pesquisar_am(base="primam", parte="Mercantil Nova Era", ordem="recente")` |
| Uma decisão pelo número | `obter_am(base="primam", documento="Decisão 1158/2021-AT")` (ou `"1158/2021"`) |
| Todas as decisões de um processo ou AINF, nas duas instâncias | `obter_am(base="primam", documento="01.01.014101.046374/2017-57")` |
| O que a base cobre | `cobertura_am(base="primam")` |

## Limites

- **Só o que o DOE-SEFAZ publicou** (as edições do diário lidas, de 2013 em diante): a ausência de resultado não prova
  que a decisão não existe.
- **LGPD:** as decisões de IPVA trazem nomes de pessoas físicas. Pseudonimize em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
