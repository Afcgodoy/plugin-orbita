---
name: normas-receita-federal
description: >-
  normas da Receita Federal (portal de normas da RFB): 99.313 atos de 1969 a 2026 — instruções normativas, portarias, atos declaratórios executivos, interpretativos e normativos, pareceres normativos, resoluções do CGSN, notas, despachos —, com o texto EM VIGOR (multivigente, com as notas de alteração), a situação (vigente, revogado) e o link do portal; e 13.908 artigos das 363 normas grandes em vigor, um por resultado, com as normas inteiras e a redação superada. Use SEMPRE que perguntarem sobre uma IN, portaria, ADE, ADI ou parecer normativo da RFB, o que a Receita exige (obrigação acessória, prazo, leiaute, código de receita, habilitação, regime especial, despacho aduaneiro), a redação de um artigo de IN, ou citarem ato da RFB pelo número.
---

# Normas da Receita Federal

Base com os **atos do portal de normas da Receita Federal**: 113.221 registros — 99.313 atos e
13.908 artigos das normas grandes em vigor. Responda perguntas sobre o tema **a partir desta base**, citando a
espécie, o número, a data e o artigo (`IN RFB nº 1700/2017, art. 30-D`), e **não** de memória nem de pesquisa na web.

A fonte é o **portal de normas da Receita Federal** (normas.receita.fazenda.gov.br) — a listagem de todos os tipos de
ato e o texto de cada um (a versão multivigente, com as notas de alteração; a original, nos atos antigos que o portal só
tem assim); cada ficha traz o link do ato no portal (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_normas_rfb(texto='"lucro presumido" percentual')` |
| Só os artigos da IN RFB 1700/2017 | `pesquisar_normas_rfb(texto="aliquota csll", tipo="dispositivo", norma="1700/2017")` |
| Um ato pelo número (a forma livre serve) | `obter_norma_rfb(ato="IN 1700/2017")` |
| Um artigo de norma grande | `obter_norma_rfb(ato="IN RFB 1700/2017 art. 30-D")` |
| Códigos de receita mais novos da Codac | `pesquisar_normas_rfb(texto="codigo de receita", especie="Ato Declaratório Executivo", orgao="Codac", ordem="recente")` |
| Só atos em vigor | `pesquisar_normas_rfb(texto="dctfweb prazo", situacao="vigente")` |
| Uma IN pelo número | `pesquisar_normas_rfb(especie="Instrução Normativa", numero="2345")` |
| Um artigo, com as notas de alteração | `referencia_normas_rfb(nome="1700-2017", artigo="30-D")` |
| As passagens de uma norma grande com um termo | `referencia_normas_rfb(nome="2121-2022", trecho="credito presumido")` |
| Com a redação superada, marcada | `referencia_normas_rfb(nome="1700-2017", trecho="aliquota", historico=true)` |
| A lista das normas grandes | `referencia_normas_rfb()` |
| O que a base cobre | `cobertura_normas_rfb()` |

## Hierarquia

- **A lei e o decreto antes da norma da RFB.** A instrução normativa e a portaria regulamentam e **não podem contrariar
  a lei** (`orbita-fiscal:legislacao-federal-planalto`); diante de conflito, cite a lei e aponte a divergência.
- **Ato Declaratório Interpretativo (ADI) e Parecer Normativo** vinculam a administração tributária (os auditores e a
  própria RFB), não o contribuinte nem o Judiciário. A **Solução de Consulta** está em outra base
  (`orbita-fiscal:solucoes-consulta-rfb`).

## Limites

- **A situação é a que o portal marca**: ato revogado tacitamente (sem nota no portal) pode aparecer como vigente.
  Confira os atos posteriores sobre o mesmo tema (`ordem="recente"`).
- **Anexo em imagem não tem texto**; os anexos em PDF, HTML e DOC entram no texto do ato.
- **Só o que o portal publica** (a RFB não publica no portal todos os atos internos); a ausência de resultado não prova
  ausência de norma.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
