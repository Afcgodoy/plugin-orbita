---
name: legislacao-tributaria-piaui
description: >-
  legislação tributária do Piauí (SEFAZ-PI), em duas camadas: (1) as normas centrais — Lei 4.257/1989 (ICMS e penalidades), RICMS (Decreto 21.866/2023) com os Anexos I a X, o RICMS anterior (Decreto 13.500/2008, vigente até 07/03/2023), Lei 4.261/1989 (ITCMD), Lei 4.548/1992 (IPVA), Lei 6.949/2017 (processo administrativo tributário) e a Constituição —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 2.990 atos do Portal da Legislação: decretos, portarias, Atos Normativos UNATRI, IN, leis. Use SEMPRE que perguntarem sobre ICMS, ITCMD ou IPVA do Piauí, a redação de um artigo, alíquota, isenção, antecipação parcial, diferimento, ST, multa, prazo de impugnação ou recurso, ou citarem norma piauiense pelo número.
---

# Legislação tributária do Piauí

Base com o **texto da legislação tributária do Piauí**: 8.530 registros — 5.540 dispositivos das normas centrais e
2.990 atos (1988 a 2026), atualizada no servidor do Órbita a partir do Portal da Legislação da SEFAZ-PI (as listas e as
fichas de cada documento). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo
(artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

A fonte é a **SEFAZ-PI** — os documentos do Portal da Legislação (portaldalegislacao.sefaz.pi.gov.br: leis, leis
complementares, decretos, portarias, Atos Normativos UNATRI, instruções normativas, comunicados, atos declaratórios,
atos concessivos, manuais, os dois RICMS com os anexos), com a ficha de cada um (número, publicação no DOE, situação,
os atos que o alteram ou revogam) — e, na Constituição, a **ALEPI**; cada ficha traz o link do original (`url`).
Convênios e protocolos do CONFAZ ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_pi(base="legispi", texto="antecipacao parcial")` |
| Só o RICMS em vigor | `pesquisar_pi(base="legispi", texto="diferimento", tipo="dispositivo", norma="21.866")` |
| O processo administrativo tributário | `pesquisar_pi(base="legispi", texto="impugnacao prazo", tipo="dispositivo", norma="6.949")` |
| O RICMS de 2008 (fatos até 07/03/2023) | `pesquisar_pi(base="legispi", texto="diferimento", tipo="dispositivo", norma="RICMS/PI 2008")` |
| Um ato pelo número | `pesquisar_pi(base="legispi", especie="Decreto", numero="24771")` |
| Os atos de um tema | `pesquisar_pi(base="legispi", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um documento pelo identificador | `obter_pi(base="legispi", documento="Lei 4.257/1989 (ICMS), art. 2")` |
| A lista das normas centrais | `referencia_legislacao_pi()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_pi(nome="Lei-4257-1989-ICMS", artigo="2")` |
| Um artigo de Anexo do RICMS | `referencia_legislacao_pi(nome="RICMS-PI-Anexo-VI", artigo="97")` |
| As passagens com um termo | `referencia_legislacao_pi(nome="RICMS-PI-Regulamento", trecho="energia eletrica")` |
| Com a redação anterior | `referencia_legislacao_pi(nome="Lei-4261-1989-ITCMD", artigo="1", historico=true)` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 4.257/1989 institui o ICMS e as penalidades; o RICMS (Decreto 21.866/2023) e os
  Anexos I a X o regulamentam (benefícios fiscais, substituição tributária, antecipação, obrigações acessórias); decretos,
  portarias, Atos Normativos UNATRI e instruções normativas detalham e alteram. O ITCMD está na Lei 4.261/1989; o IPVA na
  Lei 4.548/1992. Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos, consulta) está na Lei 6.949/2017.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Piauí depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o consolidado pela SEFAZ-PI**: na dúvida, confira no Diário Oficial (a ficha diz o DOE de cada ato). Uns
  poucos documentos do portal não têm arquivo e não estão aqui.
- **A situação dos atos isolados** vem da ficha do portal: quando o portal não registrou a revogação, o ato aparece como
  vigente.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
