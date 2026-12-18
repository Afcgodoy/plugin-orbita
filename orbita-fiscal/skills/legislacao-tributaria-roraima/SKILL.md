---
name: legislacao-tributaria-roraima
description: >-
  legislação tributária de Roraima (SEFAZ-RR), em duas camadas: (1) as normas centrais — Lei 59/1993 (Código Tributário Estadual: ICMS, ITCD e IPVA), RICMS (Decreto 4.335-E/2001) com os anexos, o RICMS de 1994 (revogado), Regulamento do IPVA (Decreto 1.083-E/1995), Lei 72/1994 e Decretos 856-E e 878-E/1994 (contencioso administrativo fiscal) e a Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 2.697 atos do acervo da SEFAZ-RR: leis, decretos, portarias, instruções normativas.
---

# Legislação tributária de Roraima

Base com o **texto da legislação tributária de Roraima**: 5.293 registros — 2.596 dispositivos das normas centrais e
2.697 atos (1985 a 2026), atualizada no servidor do Órbita (o acervo de downloads da SEFAZ-RR, a legislação e o
contencioso, é conferido e o que mudou é carregado). Responda perguntas sobre o tema **a partir desta base**, citando a
norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_rr(base="legisrr", texto="diferencial aliquota")` |
| Só o RICMS em vigor | `pesquisar_rr(base="legisrr", texto="isencao", tipo="dispositivo", norma="4.335-E")` |
| O processo administrativo fiscal | `pesquisar_rr(base="legisrr", texto="impugnacao prazo", tipo="dispositivo", norma="72/1994")` |
| Um ato pelo número | `pesquisar_rr(base="legisrr", especie="Decreto", numero="37319")` |
| Os atos de um tema, os mais novos primeiro | `pesquisar_rr(base="legisrr", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo como se cita | `obter_rr(base="legisrr", documento="Lei 59/1993, art. 69")` |
| A lista das normas centrais | `referencia_legislacao_rr()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_rr(nome="Lei-59-1993", artigo="69")` |
| As passagens com um termo | `referencia_legislacao_rr(nome="RICMS-RR-Regulamento", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_rr(nome="Regulamento-do-IPVA", artigo="3", historico=true)` |
| O que a base cobre | `cobertura_rr(base="legisrr")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 59/1993 (Código Tributário Estadual) institui o ICMS, o ITCD e o IPVA numa lei só
  (as penalidades do ICMS no art. 69); o RICMS (Decreto 4.335-E/2001, com o Anexo I de isenções e reduções e os demais
  anexos) regulamenta o ICMS; decretos, portarias e instruções normativas detalham e alteram. O IPVA tem regulamento
  (Decreto 1.083-E/1995); **o ITCD não tem**: vale a própria Lei 59/1993. Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao CRF, restituição, consulta) está na Lei 72/1994 e
  no Decreto 856-E/1994; o Regimento Interno do CRF, no Decreto 878-E/1994.
- **Convênio do CONFAZ** autoriza; o benefício só vale em Roraima depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o publicado pela SEFAZ-RR** no acervo de downloads: na dúvida, confira no Diário Oficial. A Constituição e
  os Decretos 856-E e 878-E são a cópia do site, sem consolidação recente.
- **A Lei 72/1994 consolidada traz, no fim, o texto das leis que a alteraram**: os artigos delas aparecem como
  ocorrências repetidas (`art. 2 (3ª ocorrência)`; 101 dispositivos da Lei 72/1994 ao todo). Confira no texto qual lei
  é.
- **207 atos vêm sem data** (o título e o nome do arquivo não a dão): ficam fora do `ano` e da ordem por data; a busca
  por palavra os alcança. As leis estaduais da pasta da SEFAZ não são só tributárias.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
