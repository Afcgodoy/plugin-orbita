---
name: legislacao-tributaria-acre
description: >-
  legislação tributária do Acre (SEFAZ-AC e Portal Legis), em duas camadas: (1) as normas centrais — LC 55/1997 (ICMS), RICMS (Decreto 8/1998, o consolidado da SEFAZ, com os anexos), LC 7/1982 (Código Tributário do Estado), LC 373/2020 (ITCMD), LC 483/2024 (IPVA), LC 413/2022 e Decreto 462/1987 (processo administrativo tributário), Lei 4.184/2023 (TATE) e a Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 1.233 atos do site da SEFAZ-AC: decretos, portarias, leis, instruções normativas, resoluções do CODIP.
---

# Legislação tributária do Acre

Base com o **texto da legislação tributária do Acre**: 3.239 registros — 2.006 dispositivos das normas centrais e 1.233
atos (1966 a 2026), atualizada no servidor do Órbita (o site da SEFAZ-AC e o Portal Legis). Responda perguntas sobre o
tema **a partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de
pesquisa na web.

A fonte é a **SEFAZ-AC** — os posts das categorias Legislação e Resoluções do CODIP do site da Secretaria da Fazenda
(sefaz.ac.gov.br: decretos, portarias, leis, leis complementares, instruções normativas), com a ementa do resumo do post
e os assuntos das tags, e os arquivos da biblioteca de documentos que não têm post (entre eles o RICMS consolidado) — e o
**Portal Legis** da Casa Civil (legis.ac.gov.br: as leis compiladas e a Constituição); cada ficha traz o link do
original (`url`; o do PDF da biblioteca em `url_pdf`, quando há). A pasta "Legislação não tributária" fica fora; os
convênios e protocolos do CONFAZ estão em `orbita-fiscal:legislacao-confaz`.

A base tem **duas camadas**, que se completam:

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ac(base="legisac", texto="antecipacao")` |
| Só o RICMS em vigor | `pesquisar_ac(base="legisac", texto="diferimento", tipo="dispositivo", norma="RICMS/AC")` |
| O processo administrativo | `pesquisar_ac(base="legisac", texto="impugnacao prazo", tipo="dispositivo", norma="413/2022")` |
| Um ato pelo número | `pesquisar_ac(base="legisac", especie="Decreto", numero="11947")` |
| Os atos de um tema (as tags do site) | `pesquisar_ac(base="legisac", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_ac(base="legisac", documento="Lei Complementar 55/1997 (ICMS), art. 2")` |
| O mesmo, escrito de outro jeito | `obter_ac(base="legisac", documento="LC 55/1997, art. 2")` |
| A lista das normas centrais | `referencia_legislacao_ac()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_ac(nome="Lei-Complementar-55-1997-ICMS", artigo="2")` |
| As passagens com o termo | `referencia_legislacao_ac(nome="RICMS-AC", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_ac(nome="Lei-Complementar-55-1997-ICMS", artigo="2", historico=true)` |
| O que a base cobre | `cobertura_ac(base="legisac")` |

## Hierarquia

- **Lei antes do regulamento.** A LC 55/1997 institui o ICMS (as penalidades no art. 61 e seguintes); o RICMS (Decreto
  8/1998) e os anexos o regulamentam (isenções, reduções, crédito presumido, substituição tributária, antecipação,
  obrigações acessórias); decretos, portarias e instruções normativas detalham e alteram. O ITCMD está na LC 373/2020; o
  IPVA na LC 483/2024; o Código Tributário do Estado é a LC 7/1982. Cite a lei quando a regra estiver nela.

## Limites

- **O texto é o publicado pela SEFAZ-AC e pelo Portal Legis**: na dúvida, confira no Diário Oficial (a ementa traz a
  publicação no DOE só quando o site a escreve).
- **O RICMS numa norma só, com os anexos**: os artigos do Decreto 8/1998 que aprova o regulamento e os do regulamento
  têm a mesma numeração no começo (o `art. 1` do regulamento é o `art. 1 (2ª ocorrência)`), e os artigos com sufixo de
  letra e número (258-U1, 298-S1) aparecem como ocorrências do artigo-base. `obter_ac` com o artigo traz todas as
  ocorrências; leia a localização de cada uma.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
