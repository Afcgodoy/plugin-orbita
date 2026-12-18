---
name: decisoes-jupaf-ap
description: >-
  decisões da JUPAF/AP (Junta de Julgamento do Processo Administrativo Fiscal da SEFAZ-AP), a 1ª instância do contencioso administrativo tributário amapaense: 342 decisões de 2021 a 2026, com número, processo, auto de infração, autuado, relator, data do julgamento, ementa e o resultado da ação fiscal (procedente, parcialmente procedente, improcedente, nula). Use SEMPRE que perguntarem como a JUPAF decide a impugnação de um auto de infração de ICMS no Amapá, pedirem decisão de 1ª instância da SEFAZ-AP, citarem número de decisão (20/2021), de processo ou de auto, ou tratarem de intempestividade, nulidade do lançamento, substituição tributária, antecipação, DIFAL ou multa no Amapá. Responda A PARTIR DESTA BASE, citando número, data e relator.
---

# Decisões da JUPAF/AP

Base com as **decisões de 1ª instância da Junta de Julgamento do Processo Administrativo Fiscal (JUPAF) da SEFAZ-AP**:
342 decisões, atualizada no servidor do Órbita. Por ano: 2021 (80), 2022 (88), 2023 (56), 2024 (35), 2025 (60), 2026
(23). Pela ação fiscal: improcedente (132), procedente (101), parcialmente procedente (73), nula (36). Responda **a
partir desta base**. Cite sempre o número (`Decisão JUPAF 20/2021`), a data do julgamento e o relator.

A fonte é a **SEFAZ-AP**: os PDFs da pasta pública das decisões da JUPAF no SIGDOC (sigdoc.ap.gov.br, "Anos",
2021–2026, ligada pelo portal novo da SEFAZ, em Institucional > JUPAF > Decisões); cada ficha traz o link do original
(`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ap(base="jupafap", texto="substituicao tributaria")` |
| Frase exata | `texto='"impugnacao intempestiva"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Pelo resultado da ação fiscal | `texto="antecipacao", resultado="improcedente"` |
| Um processo (e o acórdão do CERF em `orbita-fiscal:acordaos-cerf-ap`) | `pesquisar_ap(base="jupafap", processo="0174822019-5")` |
| Um auto de infração | `pesquisar_ap(base="jupafap", auto="0634/2019-99")` |
| Um autuado | `pesquisar_ap(base="jupafap", parte="Direcional Engenharia")` |
| Um relator | `texto="icms", relator="Maria Nilma"` |
| Uma decisão pelo número | `obter_ap(base="jupafap", documento="Decisão JUPAF 20/2021")` (ou `"20/2021"`) |
| Todos os documentos de um processo ou auto, nas duas instâncias | `obter_ap(base="jupafap", documento="auto 0634/2019-99")` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |

## Limites

- **Decisões de 2021 a 2026** publicadas no SIGDOC (antes de 2021 a JUPAF não publica). O PDF traz o cabeçalho
  (processo, auto, autuado, relator, data), a ementa, a decisão e os participantes; às vezes o voto inteiro.
- **Só o que a SEFAZ-AP publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** as decisões citam nomes de autuados (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas físicas
  em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
