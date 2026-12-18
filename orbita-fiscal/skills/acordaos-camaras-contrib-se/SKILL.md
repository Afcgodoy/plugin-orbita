---
name: acordaos-camaras-contrib-se
description: >-
  acórdãos das Câmaras de Recursos Fiscais do CONTRIB/SE (Conselho de Contribuintes do Estado de Sergipe, SEFAZ-SE), a 2ª instância do contencioso administrativo tributário sergipano: 8.736 acórdãos de 2012 a 2026 da Primeira, Segunda e Terceira Câmara, com número, auto de infração, recurso, partes, relator, sessão, desfecho e votação. Use SEMPRE que perguntarem como o Conselho de Contribuintes de Sergipe decide um tema de ICMS, ITCMD ou IPVA, pedirem acórdão, ementa ou precedente das Câmaras, citarem número de acórdão (202410288) ou de auto de infração, perguntarem sobre reexame necessário ou recurso voluntário, ou tratarem de crédito fiscal, PSDI, antecipação, substituição tributária, nota fiscal inidônea, decadência, nulidade ou multa em Sergipe.
---

# Acórdãos das Câmaras do CONTRIB/SE

Base com os **acórdãos das Câmaras de Recursos Fiscais do Conselho de Contribuintes do Estado de Sergipe
(CONTRIB/SE)**: 8.736 acórdãos. Por Câmara: Primeira Câmara de Recursos Fiscais (4.403), Segunda Câmara de Recursos
Fiscais (4.073), Terceira Câmara de Recursos Fiscais (260). Por recurso: Reexame Necessário (6.826), Recurso Voluntário
(1.886), Reexame Necessário e Recurso Voluntário (22). Responda **a partir desta base**. Cite sempre o número
(`Acórdão 202410288`), a data da sessão e o relator — é o que permite ao usuário localizar o original. A base é
atualizada no servidor do Órbita, que confere as bibliotecas do legislacaoonline da SEFAZ-SE e carrega o que mudou.

A fonte é a **SEFAZ-SE**: os PDFs da biblioteca do Conselho de Contribuinte do legislacaoonline (Primeira, Segunda e
Terceira Câmara, por ano e mês); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_se(base="camse", texto="credito presumido")` |
| Frase exata | `texto='"nota fiscal inidonea"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| Pela Câmara | `texto="PSDI", orgao="Terceira Câmara"` |
| Pelo recurso | `texto="nulidade", recurso="Recurso Voluntário"` |
| Pelo resultado do recurso | `texto="antecipacao", resultado="provido"` |
| Pelo resultado do lançamento | `texto="estoque", lancamento="improcedente"` |
| Pela votação | `texto="decadencia", votacao="maioria"` |
| Um auto de infração (e o recurso dele em `orbita-fiscal:acordaos-pleno-contrib-se`) | `obter_se(base="camse", documento="auto 201713879")` ou `pesquisar_se(base="camse", auto="201713879")` |
| Uma parte (a recorrida) | `pesquisar_se(base="camse", parte="Raia Drogasil")` |
| Um relator | `texto="decadencia", relator="Marta Eugenia"` |

## Limites

- **O texto é o PDF publicado pela SEFAZ-SE** (os PDFs têm texto): de 2016 em diante, a certidão do julgamento e o voto
  do relator; em 2014 e 2015, o acórdão numa peça só. 675 acórdãos vêm sem ementa no texto (a ficha avisa; a decisão e
  o voto estão no texto).
- **Só o que a SEFAZ publica** (2012 a 2026, com alguns acórdãos mais antigos), e a ausência de resultado não prova
  ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
