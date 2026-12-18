---
name: decisoes-tate-pe
description: >-
  decisões de 1ª instância do TATE de Pernambuco (julgadores singulares do Tribunal Administrativo Tributário, "Decisão JT"): 6.171 decisões sobre impugnações de autos de infração e notificações de débito — 5.027 com inteiro teor (2021–2024) e 1.144 pela ementa (2019–2020) —, com número, processo, auto, interessado, julgador, data e o resultado do lançamento. Use SEMPRE que perguntarem como a 1ª instância do TATE decide um tema de ICMS de Pernambuco, pedirem uma "Decisão JT", citarem o número dela ou do processo, ou quiserem o histórico de um auto antes do recurso. Responda A PARTIR DESTA BASE, citando número, data e julgador.
---

# Decisões de 1ª instância do TATE de Pernambuco

Base com as **decisões de 1ª instância do Tribunal Administrativo Tributário do Estado (TATE) de Pernambuco** — 6.171
decisões dos julgadores singulares ("Decisão JT"), que julgam a impugnação do auto de infração ou da notificação de
débito. A base é atualizada toda semana no servidor do Órbita (as bibliotecas do TATE no site da SEFAZ-PE):
`cobertura_pe(base="jtpe")` dá os números do dia. Responda **a partir desta base**. Cite o número (`Decisão JT
617/2023`), a data e o julgador.

A fonte é a **SEFAZ-PE**: os PDFs da biblioteca "Decisões de Primeira Instância" do TATE (inteiro teor de 2021 a 2024)
e o ementário da 1ª instância (2019–2024); cada ficha traz o link do original (`url`).

**Duas fontes, marcadas no campo `fonte`:** `inteiro teor` (5.027, 2020 a 2024) e `ementário` (1.144, 2019 a 2020: só
a ementa e a decisão). 9 PDFs eram imagem e o texto veio por OCR (a ficha avisa).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_pe(base="jtpe", texto="credito indevido")` |
| Frase exata | `pesquisar_pe(base="jtpe", texto='"defesa intempestiva"')` |
| Pelo resultado do lançamento | `pesquisar_pe(base="jtpe", texto="antecipacao", lancamento="improcedente")` |
| Um processo (e o recurso dele em `orbita-fiscal:acordaos-tate-pe`) | `pesquisar_pe(base="jtpe", processo="00.417/22-0")` |
| Um auto de infração | `pesquisar_pe(base="jtpe", auto="2021.000001856001-10")` |
| Uma parte | `pesquisar_pe(base="jtpe", parte="Magazine Luiza")` |
| Um julgador | `pesquisar_pe(base="jtpe", texto="prodepe", relator="Gustavo Gesteira")` |
| Uma decisão pelo número | `obter_pe(base="jtpe", documento="Decisão JT 617/2023")` ou `pesquisar_pe(base="jtpe", numero="617", ano="2023")` |
| Só o inteiro teor | `pesquisar_pe(base="jtpe", texto="nulidade", fonte="inteiro teor")` |
| Os mais novos primeiro | `pesquisar_pe(base="jtpe", texto="decadencia", ordem="recente")` |
| O que a base cobre | `cobertura_pe(base="jtpe")` |

## Hierarquia

- O julgador singular julga a **impugnação**; a decisão contrária à Fazenda sobe por **reexame necessário** e a do
  contribuinte vencido por **recurso ordinário** às Turmas Julgadoras (`orbita-fiscal:acordaos-tate-pe`). **Antes de citar, procure o
  acórdão no mesmo processo** (`pesquisar_pe` com `base="tatepe"` e `processo=`).
- **Não vincula as Turmas nem o Judiciário.**

## Limites

- **Inteiro teor de 2021 a 2024**; 2019–2020 só pela ementa; 2025 não está publicado.
- **LGPD:** as decisões citam contribuintes (empresas e pessoas físicas): pseudonimize pessoas físicas em texto que
  circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
