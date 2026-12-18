---
name: legislacao-tributaria-amazonas
description: >-
  legislação tributária do Amazonas (SEFAZ-AM), em duas camadas: (1) as normas centrais — LC 19/1997 (Código Tributário do Amazonas), RICMS (Decreto 20.686/1999) com os anexos, RIPVA (Decreto 26.428/2006), RPTA (Decreto 4.564/1979), Lei 2.826/2003 dos incentivos fiscais e os regulamentos (Decretos 47.727/2023 e 23.994/2003), CODAM e a Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 7.401 atos do SILT da SEFAZ-AM: 4.023 decretos concessivos, resoluções, decretos, leis, portarias. Use SEMPRE que perguntarem sobre ICMS, IPVA, ITCMD ou taxas do Amazonas, Zona Franca de Manaus, crédito estímulo, diferimento, ST, alíquota, isenção, multa, prazo de impugnação ou recurso ao CRF, ou citarem norma amazonense pelo número.
---

# Legislação tributária do Amazonas

Base com o **texto da legislação tributária do Amazonas**: 9.274 registros — 1.873 dispositivos das normas centrais e
7.401 atos (1975 a 2026), atualizada no servidor do Órbita (o SILT, o sistema de decisões do CRF, o Diário Oficial
Eletrônico da SEFAZ e o Plantão Fiscal são conferidos e o que mudou é carregado). Responda perguntas sobre o tema **a
partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa
na web.

A fonte é a **SEFAZ-AM** — o SILT, o Sistema Integrado de Legislação Tributária (sistemas.sefaz.am.gov.br/silt: a lista
de cada tipo de norma, com a ementa e a publicação, e o texto do LeXML da SEFAZ, com a versão vigente, a multivigente e
a original, o "Alterado por:" e a situação de cada norma); cada ficha traz o link do original (`url`). Convênios e
protocolos do CONFAZ ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_am(base="legisam", texto="credito estimulo")` |
| Só o RICMS em vigor | `pesquisar_am(base="legisam", texto="diferimento", tipo="dispositivo", norma="20.686")` |
| O processo tributário (RPTA) | `pesquisar_am(base="legisam", texto="impugnacao prazo", tipo="dispositivo", norma="4.564")` |
| Um ato pelo número | `pesquisar_am(base="legisam", especie="Decreto", numero="55302")` |
| Os atos de um tema, os mais novos primeiro | `pesquisar_am(base="legisam", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo como se cita | `obter_am(base="legisam", documento="LC 19/1997, art. 54")` |
| A lista das normas centrais | `referencia_legislacao_am()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_am(nome="LC-19-1997", artigo="54")` |
| As passagens com um termo | `referencia_legislacao_am(nome="RICMS-AM", trecho="energia eletrica")` |
| Com a redação revogada | `referencia_legislacao_am(nome="RIPVA", artigo="3", historico=true)` |
| O que a base cobre | `cobertura_am(base="legisam")` |

## Hierarquia

- **Lei antes do regulamento.** A LC 19/1997 (Código Tributário do Amazonas) institui o ICMS, o IPVA, o ITCMD e as taxas
  e traz o processo tributário (o ITCMD não tem decreto regulamentador); o RICMS (Decreto 20.686/1999) e o RIPVA
  (Decreto 26.428/2006) regulamentam; o RPTA (Decreto 4.564/1979) rege o processo administrativo. Cite a lei quando a
  regra estiver nela.
- **Os incentivos da Zona Franca** estão na Lei 2.826/2003 (regulamento: Decreto 47.727/2023, que revogou quase todo o
  Decreto 23.994/2003) e são concedidos empresa a empresa por **decreto concessivo** (espécie própria, 4.023 atos),
  ouvido o CODAM (Decretos 14.168/1991 e 14.181/1991). Resoluções GSEFAZ e portarias detalham.

## Limites

- **O texto é o consolidado pela SEFAZ-AM no SILT**: na dúvida, confira no Diário Oficial (a ficha traz a publicação).
- **A situação dos atos** vem só do SILT: o ato que ele não marca aparece sem situação.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
