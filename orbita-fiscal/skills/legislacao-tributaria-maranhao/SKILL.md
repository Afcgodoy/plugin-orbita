---
name: legislacao-tributaria-maranhao
description: >-
  legislação tributária do Maranhão (SEFAZ-MA), em duas camadas: (1) as normas centrais — Lei 7.799/2002 (Sistema Tributário: ICMS, ITCD, IPVA, taxas, administração tributária), RICMS (Decreto 19.714/2003) e os 141 Anexos (isenções, diferimento, redução de base, crédito presumido, substituição tributária), RATPAT (Decreto 14.689/1995), Lei 7.765/2002 (TARF) e a Constituição —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 4.819 atos do portal: decretos, leis, resoluções administrativas, portarias, MPs. Use SEMPRE que perguntarem sobre ICMS, ITCD, IPVA ou FUMACOP do Maranhão, a redação de um artigo, alíquota, isenção, ST, multa, prazo de impugnação ou recurso no TARF, ou citarem norma maranhense pelo número.
---

# Legislação tributária do Maranhão

Base com o **texto da legislação tributária do Maranhão**: 9.602 registros — 4.783 dispositivos das normas consolidadas
e 4.819 atos (1977 a 2026), atualizada toda semana no servidor do Órbita (as categorias da Legislação Tributária do
portal da SEFAZ-MA). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo,
parágrafo, inciso), e **não** de memória nem de pesquisa na web.

A fonte é a **SEFAZ-MA** — os PDFs da tela "Legislação Tributária" do portal (portal-sgc.sefaz.ma.gov.br: a Lei
7.799/2002, o RICMS e os Anexos, decretos, leis, resoluções administrativas, portarias, medidas provisórias, instruções
normativas, atos declaratórios) — e, na Constituição, a **Assembleia Legislativa** (legislacao.al.ma.leg.br); cada
ficha traz o link do original (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ma(base="legisma", texto="ITCD aliquota")` |
| Um Anexo do RICMS | `pesquisar_ma(base="legisma", texto="credito presumido", tipo="dispositivo", norma="Anexo 1.5")` |
| O processo administrativo tributário | `pesquisar_ma(base="legisma", texto="impugnacao prazo", tipo="dispositivo", norma="RATPAT")` |
| Um ato pelo número | `pesquisar_ma(base="legisma", especie="Decreto", numero="42792")` |
| Um documento pelo identificador | `obter_ma(base="legisma", documento="Lei 7.799/2002 (Sistema Tributário), art. 110")` |
| Só o texto em vigor | `pesquisar_ma(base="legisma", texto="aliquota", tipo="dispositivo", situacao="vigente")` |
| A lista das normas consolidadas | `referencia_legislacao_ma()` |
| Um artigo, com as anotações | `referencia_legislacao_ma(nome="Lei-7799-2002-Sistema-Tributario", artigo="110")` |
| As passagens com um termo | `referencia_legislacao_ma(nome="RICMS-MA-Decreto-19714-2003", trecho="diferencial de aliquota")` |
| Com a redação anterior | `referencia_legislacao_ma(nome="Lei-7799-2002-Sistema-Tributario", artigo="9", historico=true)` |
| O que a base cobre | `cobertura_ma(base="legisma")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 7.799/2002 institui o ICMS, o ITCD (arts. 105 a 120), o IPVA e as taxas e rege a
  administração tributária e o processo administrativo (Livro II); o RICMS (Decreto 19.714/2003) e os seus Anexos
  regulamentam o ICMS — 1.1 e 1.2 as isenções, 1.3 o diferimento, 1.4 a redução de base de cálculo, 1.5 o crédito
  presumido, os 4.x a substituição tributária por mercadoria. Resoluções administrativas e portarias da SEFAZ detalham e
  alteram o RICMS. Cite a lei quando a regra estiver nela.
- **O TARF** rege-se pela Lei 7.765/2002; o processo administrativo tributário, pela Lei 7.799/2002 e pelo RATPAT
  (Decreto 14.689/1995).
- **Convênio do CONFAZ** autoriza; o benefício só vale no Maranhão depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O ato isolado é o texto como foi publicado**: quando revogado, a SEFAZ anota no alto (ou tacha o texto inteiro) e
  a ficha avisa. Antes de citar um ato antigo, confira na norma consolidada e nos atos posteriores.
- **O texto em vigor é o que a SEFAZ não tachou**: onde ela deixou de tachar, a redação antiga e a nova aparecem juntas —
  leia as anotações.
- **O RICMS de 1995** (Decreto 14.744/1995) vem marcado como histórico: serve só para fatos anteriores a 2003.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
