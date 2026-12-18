---
name: legislacao-tributaria-paraiba
description: >-
  legislação tributária da Paraíba (SEFAZ-PB), em duas camadas: (1) as normas centrais — Lei 6.379/1996 (ICMS), RICMS (Decreto 18.930/1997) e os 111 Anexos (lista de serviços, substituição tributária, CFOP, modelos de documentos), Lei 10.094/2013 (processo administrativo tributário), Lei 11.007/2017 e Decreto 37.814/2017 (IPVA), Lei 5.123/1989 (ITCD), Lei 5.127/1989 (taxas) e a Constituição —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 4.162 atos do site: decretos, leis, portarias, MPs. Use SEMPRE que perguntarem sobre ICMS, ITCD, IPVA ou taxas da Paraíba, a redação de um artigo, alíquota, isenção, ST, multa, prazo de impugnação ou recurso no CRF, ou citarem norma paraibana pelo número.
---

# Legislação tributária da Paraíba

Base com o **texto da legislação tributária da Paraíba**: 8.271 registros — 4.109 dispositivos das normas consolidadas
e 4.162 atos (1989 a 2026), atualizada toda semana no servidor do Órbita (as páginas mais novas da legislação do site da
SEFAZ-PB e as normas consolidadas). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o
dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

A fonte é a **SEFAZ-PB** — os atos que o site publica em Legislação (www.sefaz.pb.gov.br/legislacao: a Lei
6.379/1996, o RICMS e os Anexos, decretos, leis, portarias, medidas provisórias, instruções normativas; o texto do
próprio site ou o PDF anexo) — e, na Constituição, a **Assembleia Legislativa** (al.pb.leg.br); cada ficha traz o link
do original (`url`). Convênios, protocolos e atos COTEPE ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_pb(base="legispb", texto="ITCD aliquota")` |
| Só a lei do ICMS | `pesquisar_pb(base="legispb", texto="diferencial aliquota", tipo="dispositivo", norma="6.379")` |
| O processo administrativo tributário | `pesquisar_pb(base="legispb", texto="impugnacao prazo", tipo="dispositivo", norma="PAT")` |
| Um ato pelo número | `pesquisar_pb(base="legispb", especie="Decreto", numero="42843")` |
| Um documento pelo identificador | `obter_pb(base="legispb", documento="Lei 6.379/1996 (ICMS), art. 31-C")` |
| As portarias mais novas sobre a UFR | `pesquisar_pb(base="legispb", texto="UFR", especie="Portaria", ordem="recente")` |
| A lista das normas consolidadas | `referencia_legislacao_pb()` |
| Um artigo, com o ato da redação | `referencia_legislacao_pb(nome="Lei-6379-1996-ICMS", artigo="31-C")` |
| As passagens com um termo | `referencia_legislacao_pb(nome="RICMS-PB-Decreto-18930-1997", trecho="energia eletrica")` |
| A redação anterior do RICMS | `referencia_legislacao_pb(nome="RICMS-PB-Decreto-18930-1997-com-historico", artigo="2", historico=true)` |
| O que a base cobre | `cobertura_pb(base="legispb")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 6.379/1996 institui o ICMS; o RICMS (Decreto 18.930/1997) e os seus Anexos o
  regulamentam (o Anexo 05, a substituição tributária por mercadoria; o 07, o CFOP); decretos e portarias da SEFAZ
  detalham e alteram. O ITCD está na Lei 5.123/1989, o IPVA na Lei 11.007/2017 (regulamentada pelo Decreto 37.814/2017)
  e as taxas na Lei 5.127/1989. Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao CRF, prazos) está na Lei 10.094/2013 (PAT).
- **Convênio do CONFAZ** autoriza; o benefício só vale na Paraíba depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O ato isolado é o texto como foi publicado**: quando revogado, a SEFAZ anota no alto e a ficha avisa. Antes de citar
  um ato antigo, confira na norma consolidada e nos atos posteriores.
- **Sem a data da assinatura**, a portaria leva a data da publicação no DOE, e a ficha avisa (⚠).
- A categoria dos Anexos do site também guarda **páginas de orientação** ("Substituição Tributária - Legislação -
  Bebidas", "Estabelecimentos - TARE"): vêm com `especie="Página do portal"`, com a lista dos atos do tema.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
