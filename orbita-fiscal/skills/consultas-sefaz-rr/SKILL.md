---
name: consultas-sefaz-rr
description: >-
  consultas da SEFAZ-RR: 155 respostas do DPAF (Contencioso Administrativo Fiscal da Secretaria da Fazenda de Roraima) — 104 Processos Especiais de Consulta e 51 Soluções de Consulta Tributária —, a interpretação da Fazenda para casos concretos, com ementa, data, consulente, processo e texto integral. Use SEMPRE que perguntarem como a SEFAZ-RR interpreta a legislação do ICMS (incidência, isenção, redução de base de cálculo, substituição tributária, diferencial de alíquota, crédito, Área de Livre Comércio...), do ITCMD ou do IPVA, pedirem consulta ou solução de consulta de Roraima ou citarem o número dela. Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Consultas da SEFAZ-RR

Base com as **respostas da SEFAZ-RR em consulta**: 155 documentos do DPAF — 104 Processos Especiais de Consulta
(2015–2022) e 51 Soluções de Consulta Tributária (2022–2026), atualizada no servidor do Órbita. Por ano: 2015 (9), 2016
(11), 2017 (18), 2018 (19), 2019 (15), 2020 (9), 2021 (15), 2022 (6), 2023 (9), 2024 (25), 2025 (12), 2026 (3); 4 sem
data no texto. Responda **a partir desta base**, citando o número e o ano (`Consulta DPAF nº 001/2021`, `Solução de
Consulta DPAF nº 014/2024`) e a data.

A fonte é a **SEFAZ-RR**: os PDFs das consultas no acervo de downloads do site (www.sefaz.rr.gov.br/downloads, a árvore
`acervo-contencioso`, pasta "CONSULTA DPAF 1ª INSTÂNCIA", por ano); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_rr(base="consrr", texto="substituicao tributaria")` |
| As soluções mais novas | `pesquisar_rr(base="consrr", tipo="Solução de Consulta", ordem="recente")` |
| Um tributo | `pesquisar_rr(base="consrr", texto="isencao", tributo="ICMS")` |
| Uma consulta pelo número | `obter_rr(base="consrr", documento="Consulta DPAF nº 001/2021")` (ou `"1/2021"`) |
| O texto integral de uma consulta | `obter_rr(base="consrr", documento="Solução de Consulta 14/2024")` |
| O que a base cobre | `cobertura_rr(base="consrr")` |

## Limites

- **Só o que a SEFAZ-RR publica** no acervo de downloads (de 2015 em diante). 40 consultas são PDFs digitalizados lidos
  por OCR (a ficha avisa); 4 vêm sem data no texto: ficam fora do `ano` e da ordem por data, e a busca por palavra as
  alcança.
- **LGPD:** as consultas trazem o nome do consulente. Pseudonimize pessoas físicas em texto que circule fora do
  escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
