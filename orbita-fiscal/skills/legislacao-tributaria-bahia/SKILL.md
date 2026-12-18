---
name: legislacao-tributaria-bahia
description: >-
  legislação tributária da Bahia (SEFAZ-BA), em duas camadas: (1) as normas consolidadas — Lei 7.014/1996 (ICMS), RICMS/BA (Decreto 13.780/2012) e o Anexo 1 da ST de cada ano, COTEB, RPAF, ITD, IPVA, Taxas, Pauta Fiscal e a Constituição do Estado, e as versões históricas (RICMS/97, RICMS de 2012 a 2020) —, um ARTIGO por resultado, com o texto em vigor e as notas de alteração, e o texto inteiro por artigo ou trecho; (2) 10.022 atos (leis, decretos, instruções normativas, portarias, resoluções do DESENVOLVE e do PROBAHIA, Emendas) de 1971 a 2026.
---

# Legislação tributária da Bahia

Base com o **texto da legislação tributária da Bahia**: 13.638 registros — 3.616 dispositivos das normas consolidadas
e 10.022 atos da SEFAZ-BA —, atualizada toda semana no servidor do Órbita. Responda perguntas sobre o tema **a partir
desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

A fonte é a **SEFAZ-BA** — o buscador oficial (mbusca.sefaz.ba.gov.br: leis, decretos, instruções normativas,
portarias e resoluções) e a página "Textos legais" (as normas consolidadas em PDF) — e, na Constituição e nas Emendas,
o **LegislaBahia** (Casa Civil); cada ficha traz o link do original (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ba(base="legisba", texto="antecipacao parcial")` |
| Só os artigos do RICMS/BA | `pesquisar_ba(base="legisba", texto='"credito presumido"', tipo="dispositivo", norma="RICMS")` |
| Uma espécie num período | `pesquisar_ba(base="legisba", texto="desenvolve", especie="Resolução do Desenvolve", ano="2025-2026")` |
| O ato pelo número | `pesquisar_ba(base="legisba", especie="Decreto", numero="24829")` |
| O ato pelo identificador | `obter_ba(base="legisba", documento="Decreto 24.829/2026")` |
| Só o texto em vigor (sem as versões históricas) | `pesquisar_ba(base="legisba", texto='"aliquota interna"', tipo="dispositivo", situacao="vigente")` |
| Os atos mais novos sobre o tema | `pesquisar_ba(base="legisba", texto='"substituicao tributaria"', ordem="recente", max=20)` |
| O que a base cobre (números atuais) | `cobertura_ba(base="legisba")` |
| A lista das normas consolidadas | `referencia_legislacao_ba()` |
| Um artigo, com as notas de alteração | `referencia_legislacao_ba(nome="Lei-7014-1996-ICMS", artigo="16")` |
| As passagens com um termo | `referencia_legislacao_ba(nome="RICMS-BA-Decreto-13780-2012", trecho="energia eletrica")` |
| Um NCM no Anexo 1 vigente | `referencia_legislacao_ba(nome="RICMS-BA-Anexo-1-2026", trecho="2201.1")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 7.014/1996 institui o ICMS da Bahia (fato gerador, base de cálculo, alíquotas,
  multas do art. 42); o RICMS/BA (Decreto 13.780/2012) regulamenta, com o Anexo 1 da substituição tributária;
  instruções normativas e portarias detalham. O COTEB (Lei 3.956/1981) e o RPAF (Decreto 7.629/1999) tratam do crédito
  tributário e do processo. Cite a lei quando a regra estiver nela.
- **Convênio do CONFAZ** autoriza; o benefício só vale na Bahia depois de internalizado: procure aqui o ato.
- **Benefício individual**: as resoluções do DESENVOLVE e do PROBAHIA concedem o incentivo a uma empresa determinada
  (o nome dela vem na ementa); não são regra geral.

## Limites

- **O ato isolado é o texto como a SEFAZ-BA o publica**: quando revogado, ela anota no alto ("Revogada pela Lei nº
  ..."), e a ficha avisa (1.918 atos marcados). Antes de citar um ato antigo, confira na norma consolidada e nos atos
  posteriores.
- **O texto em vigor é o que a SEFAZ não marca como anterior** (o itálico depois da nota): onde ela deixou de marcar,
  a redação antiga e a nova aparecem juntas — leia as notas de alteração.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
