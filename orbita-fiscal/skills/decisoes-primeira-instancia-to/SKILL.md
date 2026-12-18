---
name: decisoes-primeira-instancia-to
description: >-
  sentenças de 1ª instância do CAT do Tocantins (Contencioso Administrativo-Tributário da SEFAZ-TO): 225 sentenças publicadas de 01/2026 a 08/2026, com processo, auto de infração, sujeito passivo, resultado (procedente, procedente em parte, improcedente, nulo, extinto), julgador e data. Use SEMPRE que perguntarem como o julgador de 1ª instância do Tocantins decidiu uma impugnação de auto de infração de ICMS, FECOEP ou multa formal, pedirem sentença ou decisão de primeira instância da SEFAZ-TO, citarem número de processo (2020/6180/500131) ou de auto (2021/000979), ou tratarem de nulidade, decadência ou procedência do lançamento no Tocantins. Responda A PARTIR DESTA BASE, citando processo, data e julgador.
---

# Sentenças de 1ª instância do CAT/TO

Base com as **sentenças de 1ª instância do Contencioso Administrativo-Tributário do Tocantins (CAT, SEFAZ-TO)**: 225
sentenças, as que o portal publicou de 01/2026 a 08/2026, atualizada no servidor do Órbita. Por resultado: procedente
(103), procedente em parte (55), nulo (26), improcedente (23), extinto (17), (não identificado) (1). Responda **a partir
desta base**, citando o processo (`Sentença CAT/TO — Processo 2020/6180/500131`), a data e o julgador.

A fonte é o **portal da SEFAZ-TO**: os PDFs da página "Sentenças de primeira instância" do Contencioso
Administrativo-Tributário (to.gov.br/sefaz, por mês; os arquivos em central.to.gov.br); cada ficha traz o link do
original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_to(base="primto", texto="nulidade")` |
| Pelo resultado (valor inteiro) | `pesquisar_to(base="primto", texto="nulidade", resultado="improcedente")` |
| Um julgador | `pesquisar_to(base="primto", julgador="Luiz Lopes de Souza", ordem="recente")` |
| O sujeito passivo | `pesquisar_to(base="primto", parte="Bunge")` |
| Um auto (e o acórdão no COCRE) | `pesquisar_to(base="primto", auto="2021/000979")` ou `obter_to(base="primto", documento="auto 2021/000979")` |
| Uma pelo identificador | `obter_to(base="primto", documento="Sentença CAT/TO — Processo 2020/6180/500131")` |
| A numerada, pelo número | `obter_to(base="primto", documento="Sentença 21/2026")` |
| Frase exata | `texto='"credito presumido"'` |
| Os mais novos primeiro | `ordem="recente"` |
| O que a base cobre (resultados, julgadores, meses) | `cobertura_to(base="primto")` |

## Limites

- **Só as sentenças que o portal publica**: as de 01/2026 a 08/2026 (a página "Sentenças de primeira instância" começa
  em 2026; algumas são de julgamentos de 2025). As anteriores não são publicadas.
- **Quase nenhuma sentença tem ementa** (8 de 225): a busca vai pelo texto inteiro.
- **LGPD:** as sentenças citam nomes de contribuintes: pseudonimize pessoas físicas em texto que circule fora do
  escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
