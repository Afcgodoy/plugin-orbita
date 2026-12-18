---
name: legislacao-tributaria-pernambuco
description: >-
  legislação tributária de Pernambuco (SEFAZ-PE), em duas camadas: (1) as normas centrais — Lei 15.730/2016 (ICMS), RICMS (Decreto 44.650/2017) com os Anexos (benefícios, substituição e antecipação tributária), Lei 13.974/2009 e Decreto 60.078/2025 (ITCMD), Lei 10.849/1992 e Decreto 55.937/2023 (IPVA), Lei 10.654/1991 (processo administrativo tributário), Lei 11.514/1997 (penalidades), Lei 7.550/1977 (TFUSP) e a Constituição —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 6.723 atos do site desde 1984: decretos, portarias SF, IN, leis, informativos fiscais.
---

# Legislação tributária de Pernambuco

Base com o **texto da legislação tributária de Pernambuco**: 9.122 registros — 2.399 dispositivos das normas centrais e
6.723 atos (1984 a 2026), atualizada toda semana no servidor do Órbita (os índices da legislação do site da SEFAZ-PE).
Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e
**não** de memória nem de pesquisa na web.

A fonte é a **SEFAZ-PE** — os atos que o site publica na Legislação Estadual (www.sefaz.pe.gov.br, índices anuais
desde 1984: leis, leis complementares, decretos, portarias SF, instruções normativas, ordens de serviço, cada um
consolidado pela própria SEFAZ), os Informativos Fiscais, Normas e Tabelas e as ementas dos Regimes Especiais — e, na
Constituição, a **ALEPE** (texto anotado); cada ficha traz o link do original (`url`). Convênios e protocolos do CONFAZ
ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_pe(base="legispe", texto="ITCMD aliquota")` |
| Só o RICMS | `pesquisar_pe(base="legispe", texto="antecipacao tributaria", tipo="dispositivo", norma="RICMS")` |
| O processo administrativo tributário | `pesquisar_pe(base="legispe", texto="impugnacao prazo", tipo="dispositivo", norma="PAT")` |
| Um ato pelo número | `pesquisar_pe(base="legispe", especie="Decreto", numero="58007")` |
| Os atos de um tema | `pesquisar_pe(base="legispe", assunto="PRODEPE", tipo="ato", ordem="recente")` |
| Um documento pelo identificador | `obter_pe(base="legispe", documento="Lei 15.730/2016 (ICMS), art. 2")` |
| A lista das normas centrais | `referencia_legislacao_pe()` |
| Um artigo, com o ato da redação | `referencia_legislacao_pe(nome="Lei-15730-2016-ICMS", artigo="2")` |
| Os artigos de um Anexo do RICMS | `pesquisar_pe(base="legispe", texto='"anexo 37" antecipacao', tipo="dispositivo")` |
| As passagens com um termo | `referencia_legislacao_pe(nome="RICMS-PE-Decreto-44650-2017", trecho="energia eletrica")` |
| Com a redação anterior | `referencia_legislacao_pe(nome="Lei-13974-2009-ITCMD", artigo="1", historico=true)` |
| O que a base cobre | `cobertura_pe(base="legispe")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 15.730/2016 institui o ICMS; o RICMS (Decreto 44.650/2017) e os seus Anexos o
  regulamentam (benefícios fiscais, substituição e antecipação tributária, o PRODEPE e outros programas); decretos,
  portarias SF e instruções normativas detalham e alteram. As penalidades estão na Lei 11.514/1997; o ITCMD na Lei
  13.974/2009 (e no Decreto 60.078/2025); o IPVA na Lei 10.849/1992 e no Decreto 55.937/2023. Cite a lei quando a regra
  estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao TATE, consulta) está na Lei 10.654/1991.
- **Convênio do CONFAZ** autoriza; o benefício só vale em Pernambuco depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o consolidado pela SEFAZ-PE** ("Estes textos legais não substituem os publicados em cada DOE"): na dúvida,
  confira no Diário Oficial. Uma minoria de atos (decretos de 1989, portarias de 1990/1992, ordens de serviço antigas)
  teve o índice ou o link quebrado no site e não está aqui.
- **Instruções normativas e portarias** muitas vezes não têm ementa (abrem em "O SECRETÁRIO DA FAZENDA..."): leia o
  campo `texto` do ato (ou `obter_pe` com o identificador).
- **Informativos Fiscais** são orientação da SEFAZ, não norma.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
