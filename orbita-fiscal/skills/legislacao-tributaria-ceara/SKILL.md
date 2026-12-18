---
name: legislacao-tributaria-ceara
description: >-
  legislação tributária do Ceará (SEFAZ-CE), em duas camadas: (1) as normas consolidadas — Lei 18.665/2023 (ICMS), Decreto 34.605/2022 (fiscalização, infrações, penalidades e consulta), ITCD (Lei 15.812/2015 e Decreto 32.082/2016), IPVA (Lei 12.023/1992 e Decreto 22.311/1992), processo administrativo tributário (Lei 18.185/2022 e RPAT, Decreto 35.010/2022) —, um ARTIGO por resultado, com o texto em vigor e as notas de alteração, e o texto inteiro por artigo ou trecho; (2) 1.573 atos: leis, decretos, instruções normativas, normas de execução e atos declaratórios do SefazLegis, os atos do CONAT e as 136 Emendas à Constituição do Estado.
---

# Legislação tributária do Ceará

Base com o **texto da legislação tributária do Ceará**: 3.173 registros — 1.600 dispositivos das normas consolidadas e
1.573 atos. Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo,
parágrafo, inciso), e **não** de memória nem de pesquisa na web. As fontes públicas (a página do Conat, as Emendas, a
numeração das resoluções) são conferidas toda semana, e o que muda é carregado no servidor do Órbita.

A fonte é a **SEFAZ-CE** — os PDFs consolidados e os atos do SefazLegis (sefazlegis.sefaz.ce.gov.br) e do site da
SEFAZ (as leis do ITCD, a página "Legislação Conat") — e, nas Emendas à Constituição e na Lei do IPVA, a **Assembleia
Legislativa** (al.ce.gov.br); cada ficha traz o link do original (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ce(base="legisce", texto='"icms antecipado"')` |
| Só os artigos do Decreto 34.605/2022 | `pesquisar_ce(base="legisce", texto="multa", tipo="dispositivo", norma="34.605")` |
| O processo administrativo tributário | `pesquisar_ce(base="legisce", texto="impugnacao prazo", tipo="dispositivo", norma="RPAT")` |
| Uma Emenda pelo número | `pesquisar_ce(base="legisce", especie="Emenda Constitucional", numero="133")` |
| Um artigo pelo identificador | `obter_ce(base="legisce", documento="Lei 18.665/2023 (ICMS), art. 2")` |
| Só o texto em vigor (sem as versões antigas) | `pesquisar_ce(base="legisce", texto="aliquota", tipo="dispositivo", situacao="vigente")` |
| Os atos mais novos sobre o tema | `pesquisar_ce(base="legisce", texto='"substituicao tributaria"', tipo="ato", ordem="recente")` |
| O que a base cobre (números atuais) | `cobertura_ce(base="legisce")` |
| A lista das normas consolidadas | `referencia_legislacao_ce()` |
| Um artigo, com as notas de alteração | `referencia_legislacao_ce(nome="Lei-18665-2023-ICMS", artigo="2")` |
| As passagens com um termo | `referencia_legislacao_ce(nome="Decreto-34605-2022", trecho="denuncia espontanea")` |
| Com a redação anterior, rotulada | `referencia_legislacao_ce(nome="Decreto-34605-2022", artigo="19", historico=true)` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 18.665/2023 dispõe sobre o ICMS do Ceará (incidência, base de cálculo, alíquotas,
  ICMS antecipado, infrações); o RICMS (Decreto 33.327/2019) regulamenta a obrigação principal e o Decreto 34.605/2022
  a fiscalização, as infrações e penalidades, a consulta e as disposições finais. A Lei 18.185/2022 (com o RPAT,
  Decreto 35.010/2022) rege o processo administrativo tributário e o CONAT. Cite a lei quando a regra estiver nela.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Ceará depois de internalizado.
- **O processo administrativo geral** (fora do tributário) segue, subsidiariamente, a Lei federal 9.784/1999
  (`orbita-fiscal:legislacao-federal-planalto`).

## Limites

- **O ato isolado é o texto como foi publicado**: quando revogado, a SEFAZ anota no alto e a ficha avisa. Antes de citar
  um ato antigo, confira na norma consolidada e nos atos posteriores.
- **O texto em vigor é o que a SEFAZ não marca em verde**: onde ela deixou de marcar, a redação antiga e a nova aparecem
  juntas — leia as notas de alteração.
- **As leis do ITCD vêm do site da SEFAZ** (PDFs consolidados em 2019 e 2020): alterações posteriores podem faltar —
  confira a data de `consolidado_em`.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
