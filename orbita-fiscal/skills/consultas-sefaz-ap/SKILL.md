---
name: consultas-sefaz-ap
description: >-
  consultas da SEFAZ-AP: o Ementário de Consulta Tributária da Coordenadoria de Tributação, 104 pareceres dos exercícios de 2021 e 2022 (o número do parecer, o assunto, o resumo da consulta e o da resposta), a interpretação da Fazenda do Amapá para casos concretos. Use SEMPRE que perguntarem como a SEFAZ-AP interpreta a legislação do ICMS (restituição de ICMS-ST, crédito, crédito presumido, importação por conta e ordem, Corredor de Importação, isenção, cesta básica, regime especial...), pedirem parecer ou consulta da SEFAZ-AP ou citarem o número dele (2022.01.05.00013). Responda A PARTIR DESTA BASE, citando o número do parecer.
---

# Consultas da SEFAZ-AP

Base com o **Ementário de Consulta Tributária da SEFAZ-AP**: 104 pareceres da Coordenadoria de Tributação, por
exercício: 2021 (51), 2022 (53), atualizada no servidor do Órbita. Responda **a partir desta base**, citando o número do
parecer (`Parecer 2022.01.05.00013`).

A fonte é a **SEFAZ-AP**: os dois PDFs do Ementário de Consulta Tributária (os exercícios de 2021 e 2022, na pasta
Benefícios Fiscais / EMENTÁRIO DE PARECERES / CONSULTA TRIBUTÁRIA do SIGDOC), lidos linha a linha da tabela; cada ficha
traz o link do PDF (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ap(base="consap", texto="restituicao substituicao")` |
| Um assunto do ementário | `pesquisar_ap(base="consap", assunto="Restituicao de icms")` |
| Frase exata e palavra | `pesquisar_ap(base="consap", texto='importacao "conta e ordem"')` |
| Um parecer pelo número | `obter_ap(base="consap", documento="Parecer 2022.01.05.00013")` (ou `"2022.01.05.00013"`, `"13/2022"`) |
| O que a base cobre | `cobertura_ap(base="consap")` |

## Limites

- **A SEFAZ-AP não publica as respostas a consulta uma a uma**: só o Ementário de Consulta Tributária dos exercícios de
  2021 e 2022. Sem data, sem a consulente e sem o parecer inteiro; o que veio antes de 2021 e depois de 2022 não está
  publicado.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
