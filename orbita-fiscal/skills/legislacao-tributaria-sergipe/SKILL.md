---
name: legislacao-tributaria-sergipe
description: >-
  legislação tributária de Sergipe (SEFAZ-SE), em duas camadas: (1) as normas centrais — Lei 3.796/1996 (ICMS), RICMS (Decreto 21.400/2002) com os anexos, o RICMS de 1997 (revogado), Lei 7.724/2013 (ITCMD) e o RITCMD (Decreto 29.994/2015), Lei 7.655/2013 (IPVA), Lei 7.651/2013 (PAF), Lei 2.070/1976 e a Constituição —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 4.382 atos do legislacaoonline da SEFAZ-SE: portarias, decretos, instruções normativas, leis. Use SEMPRE que perguntarem sobre ICMS, ITCMD ou IPVA de Sergipe, a redação de um artigo, alíquota, isenção, crédito presumido, PSDI, antecipação, diferimento, ST, multa, prazo de defesa ou recurso, ou citarem norma sergipana pelo número.
---

# Legislação tributária de Sergipe

Base com o **texto da legislação tributária de Sergipe**: 8.376 registros — 3.994 dispositivos das normas centrais e
4.382 atos (1985 a 2026). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo
(artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web. A base é atualizada no servidor do Órbita, que
confere as bibliotecas do legislacaoonline da SEFAZ-SE e carrega o que mudou.

A fonte é a **SEFAZ-SE** — os arquivos das bibliotecas ICMS, IPVA, ITCMD, PAF e Diversos do legislacaoonline
(legislacaoonline.sefaz.se.gov.br: leis, decretos, portarias, instruções normativas, comunicados, o RICMS "com
histórico" e os anexos), com as colunas de cada um (o número, a publicação e a ementa) —, a **ALESE** (as leis
consolidadas e a Constituição) e o **portal da legislação do Estado** (o RITCMD); cada ficha traz o link do original
(`url`). Convênios e protocolos do CONFAZ ficam fora (estão em `orbita-fiscal:legislacao-confaz`); as planilhas e a pauta fiscal
também.

A base tem **duas camadas**, que se completam:

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_se(base="legisse", texto="antecipacao")` |
| Só o RICMS em vigor | `pesquisar_se(base="legisse", texto="diferimento", tipo="dispositivo", norma="21.400")` |
| O processo administrativo fiscal | `pesquisar_se(base="legisse", texto="defesa prazo", tipo="dispositivo", norma="7.651")` |
| Um ato pelo número | `pesquisar_se(base="legisse", especie="Decreto", numero="40711")` |
| Os atos de um tema (a biblioteca) | `pesquisar_se(base="legisse", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_se(base="legisse", documento="Lei 3.796/1996 (ICMS), art. 2")` |
| A lista das normas centrais | `referencia_legislacao_se()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_se(nome="Lei-3796-1996-ICMS", artigo="2")` |
| As passagens com um termo | `referencia_legislacao_se(nome="RICMS-SE-Regulamento", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_se(nome="Lei-7655-2013-IPVA", artigo="5", historico=true)` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (filtros, última carga) | `cobertura_se(base="legisse")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 3.796/1996 institui o ICMS (as penalidades no art. 72); o RICMS (Decreto
  21.400/2002) e os anexos o regulamentam (isenções, reduções, crédito presumido, substituição tributária, antecipação,
  obrigações acessórias); decretos, portarias e instruções normativas detalham e alteram. O ITCMD está na Lei
  7.724/2013 (regulamento: Decreto 29.994/2015); o IPVA na Lei 7.655/2013. Cite a lei quando a regra estiver nela.
- **O processo administrativo fiscal** (defesa, recursos ao Conselho de Contribuintes, consulta) está na Lei
  7.651/2013; o sistema tributário estadual, na Lei 2.070/1976.
- **Convênio do CONFAZ** autoriza; o benefício só vale em Sergipe depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o consolidado pela SEFAZ-SE e pela ALESE**: na dúvida, confira no Diário Oficial (a coluna de publicação
  diz onde saiu cada ato).
- **A situação dos atos isolados** vem só das colunas da biblioteca: quando o site não a registrou, o ato aparece sem
  situação.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
