---
name: resolucoes-consulta-sefaz-pe
description: >-
  Resoluções de Consulta da SEFAZ-PE (Diretoria de Legislação e Orientação Tributárias, DLO): 382 resoluções e 194 despachos de não acolhimento, 2022 a 2026 — a interpretação oficial da Fazenda de Pernambuco para casos concretos, com ementa, consulente, assuntos do índice do site, data e texto integral. Use SEMPRE que perguntarem como a SEFAZ-PE interpreta a legislação do ICMS (antecipação, substituição tributária, PRODEPE, isenção, crédito presumido, importação, combustíveis...), pedirem resolução de consulta ou citarem o número dela. Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Resoluções de Consulta da SEFAZ-PE

Base com as **Resoluções de Consulta da SEFAZ-PE** (DLO — Diretoria de Legislação e Orientação Tributárias): 382
resoluções e 194 despachos de não acolhimento. Por ano: 2022 (167), 2023 (125), 2024 (105), 2025 (95), 2026 (85). A
base é atualizada toda semana no servidor do Órbita: `cobertura_pe(base="conspe")` dá os números do dia. Responda **a
partir desta base**, citando o número e o ano (`Resolução de Consulta 36/2025`) e a data.

A fonte é a **SEFAZ-PE**: o PDF índice das Resoluções de Consulta (com o índice por assunto e a data de publicação no
DOE) e os PDFs de cada resolução e de cada despacho de não acolhimento da DLO (2022–2026); cada ficha traz o link do
original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pe(base="conspe", texto="substituicao tributaria")` |
| Pelo índice por assunto do site | `pesquisar_pe(base="conspe", assunto="PRODEPE", ordem="recente")` |
| Sem os despachos de não acolhimento | `pesquisar_pe(base="conspe", texto="importacao", especie="Resolução de Consulta")` |
| Uma resolução pelo número | `obter_pe(base="conspe", documento="Resolução de Consulta 36/2025")` ou `pesquisar_pe(base="conspe", numero="36", ano="2025")` |
| Frase exata | `pesquisar_pe(base="conspe", texto='"mva ajustada"')` |
| O que a base cobre | `cobertura_pe(base="conspe")` |

## Limites

- **Só o que a SEFAZ-PE publicou** no índice das Resoluções de Consulta (2022 a 2026). A data da ficha é a da assinatura
  da resolução; `publicado_em`, a do DOE.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
