---
name: legislacao-tributaria-amazonas
description: >-
  legislação tributária do Amazonas (SEFAZ-AM), em duas camadas: (1) as normas centrais — LC 19/1997 (Código Tributário
  do Amazonas), RICMS (Decreto 20.686/1999) com os anexos, RIPVA (Decreto 26.428/2006), RPTA (Decreto 4.564/1979), Lei
  2.826/2003 dos incentivos fiscais e os regulamentos (Decretos 47.727/2023 e 23.994/2003), CODAM e a Constituição do
  Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 7.401 atos
  do SILT da SEFAZ-AM: 4.023 decretos concessivos, resoluções, decretos, leis, portarias. Use SEMPRE que perguntarem
  sobre ICMS, IPVA, ITCMD ou taxas do Amazonas, Zona Franca de Manaus, crédito estímulo, diferimento, ST, alíquota,
  isenção, multa, prazo de impugnação ou recurso ao CRF, ou citarem norma amazonense pelo número. Responda A PARTIR
  DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária do Amazonas

Base com o **texto da legislação tributária do Amazonas**: 9.274 registros — 1.873 dispositivos das normas centrais e
7.401 atos (1975 a 2026), atualizada no servidor do Orbita (o SILT, o sistema de decisões do CRF, o Diário Oficial
Eletrônico da SEFAZ e o Plantão Fiscal são conferidos e o que mudou é carregado). Responda perguntas sobre o tema **a
partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa
na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_am`, `obter_am` e `cobertura_am`, sempre com
`base="legisam"`, e `referencia_legislacao_am` para o texto inteiro das normas centrais). Se as ferramentas não
estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AM** — o SILT, o Sistema Integrado de Legislação Tributária (sistemas.sefaz.am.gov.br/silt: a lista
de cada tipo de norma, com a ementa e a publicação, e o texto do LeXML da SEFAZ, com a versão vigente, a multivigente e
a original, o "Alterado por:" e a situação de cada norma); cada ficha traz o link do original (`url`). Convênios e
protocolos do CONFAZ ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | LC 19/1997 (Código Tributário do Amazonas), RICMS (Decreto 20.686/1999: o decreto de aprovação, o regulamento e os anexos), RIPVA (Decreto 26.428/2006), RPTA (Decreto 4.564/1979), Lei 2.826/2003 e os regulamentos (Decretos 47.727/2023 e 23.994/2003), Leis 3.830/2012 e 3.151/2007, Decretos 14.168/1991 e 14.181/1991 (CODAM), Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_am` | `pesquisar_am` (com `tipo="dispositivo"`) e `referencia_legislacao_am` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Decreto Concessivo (4.023), Resolução (1.527), Decreto (1.111), Lei (339), Portaria (226), Emenda Constitucional (133), Lei Complementar (39), Ordem de Serviço (3) | `pesquisar_am` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede um decreto, uma resolução, uma portaria específicos, o decreto concessivo de uma empresa, ou o conjunto de atos de um tema |

## Como pesquisar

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

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase exata.
Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural, masculino e
feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão listas
diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e
a busca não combina uma frase entre aspas com outras palavras, nem traz número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento); a
`cauda` lista só os títulos dos resultados seguintes: para ver um deles, aumente `max` ou chame `obter_am`.

Cada resultado traz o `titulo`, o `identificador`, a ementa (no dispositivo, o começo dele), o texto onde casou e o link
(`url`); `max` muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm.
`obter_am(base="legisam", documento=...)` traz um documento pelo identificador que a busca devolve ou escrito de outro
jeito (sem os zeros, sem a sigla): o servidor acha a ficha.

Filtros desta base: `especie` (Decreto Concessivo, Resolução, Decreto, Lei, Portaria, Emenda Constitucional, Lei
Complementar, Ordem de Serviço, Norma consolidada), `tipo` (`ato` ou `dispositivo`), `norma` (trecho do nome da norma
central: `LC 19/1997`, `20.686`, `RIPVA`, `RPTA`, `Lei 2.826`, `47.727`, `23.994`, `3.830`, `3.151`, `CODAM`,
`Constituição`), `categoria` (a lista do SILT: `Decretos concessivos`, `Decretos`, `Resoluções`, `Leis`, `Leis
complementares`, `Portarias`, `Emendas constitucionais`, `Ordens de serviço`), `assunto` (`ICMS`, `IPVA`, `ITCMD`,
`Taxas`, `Incentivos fiscais`, `Processo tributário`), `situacao` (`vigente`, `revogado`) e `numero` (o número do ato,
valor inteiro). Todos menos o número aceitam trecho. `ano` recorta pela data do ato (`"2025"` ou `"2020-2026"`); **o
dispositivo tem a data da norma central** (o RICMS, 28/12/1999; a LC 19/1997, 29/12/1997), não a da última alteração:
para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"20.686"`, `"2.826"`): a busca por `20686` acha só onde o
número aparece sem ponto — escreva com o ponto. Os identificadores dos dispositivos são `Código Tributário do Amazonas
(LC 19/1997), art. 54`, `RICMS/AM (Decreto 20.686/1999), art. 8`, `RICMS/AM (Decreto 20.686/1999), Anexo II-A, parte
1`, `Lei 2.826/2003 (Política Estadual de Incentivos Fiscais), art. 48-N`, `Constituição do Estado do Amazonas, ADCT,
art. 44`; os dos atos, `Decreto 55.302/2026`, `Decreto Concessivo 53.414/2026`, `Resolução 0039/1993-GSEFAZ`, `Portaria
0573/2025-GSEFAZ`, `Lei Complementar 260/2023`. O `documento` de `obter_am` escrito de outro jeito (`"LC 19/1997, art.
54"`, `"RICMS, art. 8"`, `"Resolução 39/1993"`, `"Decreto 37738/2017"`) é resolvido pelo servidor. As normas centrais
não têm ficha de ato: estão inteiras em `referencia_legislacao_am`.

## O texto em vigor e a redação revogada

Esta base separa o texto em vigor da redação revogada:

- no **SILT** (o LeXML da SEFAZ), a **nota da alteração** vem **antes** do dispositivo ("Nova redação dada ao inciso II
  pelo Decreto nº 32.477/12, efeitos a partir de 01/06/2012"); o dispositivo revogado traz "Revogado pelo ..." no lugar
  do texto;
- a busca e `referencia_legislacao_am` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]`; o campo
  `alterado_por` lista as normas que alteraram cada ato ou dispositivo;
- `referencia_legislacao_am(..., historico=true)` mostra o texto inteiro com a redação revogada entre `[REDAÇÃO
  SUPERADA: ...]` (a versão multivigente do SILT) — é o caminho para a regra numa data passada (fato gerador antigo,
  AINF de anos atrás);
- nos **atos isolados**, a situação vem do SILT ("Revogado a partir de 05/07/2023 por Decreto nº 47.727/23", "Revogado
  tacitamente ... por fim de vigência", "Tornado sem efeito por ..."): 499 atos marcados revogados, com a ficha
  avisando; o ato sem situação é o que o SILT não marca. O campo `mais_recente` ("↻ a mais recente") não serve para
  artigos (o dispositivo traz a data da norma, não a da alteração): ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_am`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Codigo-Tributario-do-Amazonas-LC-19-1997` | Código Tributário do Amazonas (LC 19/1997) | 08/01/2026 | 562.363 |
| `Constituicao-Estadual-AM` | Constituição do Estado do Amazonas | 21/07/2026 | 483.016 |
| `Decreto-14168-1991-CODAM` | Decreto 14.168/1991 (CODAM) | 10/02/2021 | 7.321 |
| `Lei-2826-2003-Politica-Estadual-de-Incentivos-Fiscais` | Lei 2.826/2003 (Política Estadual de Incentivos Fiscais) | 29/07/2026 | 171.099 |
| `Lei-3151-2007-Simples-Nacional-no-Amazonas` | Lei 3.151/2007 (Simples Nacional no Amazonas) | 03/01/2020 | 7.411 |
| `Lei-3830-2012-incentivos-a-atividade-comercial` | Lei 3.830/2012 (incentivos à atividade comercial) | 26/08/2021 | 8.491 |
| `Regimento-Interno-do-CODAM-Decreto-14181-1991` | Regimento Interno do CODAM (Decreto 14.181/1991) | 09/07/2025 | 14.528 |
| `Regulamento-da-Lei-2826-2003-de-2003-Decreto-23994-2003` | Regulamento da Lei 2.826/2003 de 2003 (Decreto 23.994/2003) | 18/06/2024 | 12.296 |
| `Regulamento-da-Lei-2826-2003-Decreto-47727-2023` | Regulamento da Lei 2.826/2003 (Decreto 47.727/2023) | 10/09/2026 | 181.617 |
| `RICMS-AM-Decreto-20686-1999` | RICMS/AM (Decreto 20.686/1999) | 10/09/2026 | 740.984 |
| `RIPVA-AM-Decreto-26428-2006` | RIPVA/AM (Decreto 26.428/2006) | 27/01/2026 | 52.556 |
| `RPTA-AM-Processo-Tributario-Administrativo-Decreto-4564-1979` | RPTA/AM — Processo Tributário Administrativo (Decreto 4.564/1979) | 12/01/2026 | 121.270 |

`referencia_legislacao_am()` sem `nome` lista todas; parte do nome serve (`nome="LC-19"`, `nome="RIPVA"`); o nome que
casa com duas normas devolve as duas para escolher (`Lei-2826` está também no nome dos dois regulamentos: escreva
`Politica-Estadual` ou `47727`). `artigo` aceita `"54"`, `"187-T"`, `"art. 48-N"`; `trecho` devolve as passagens com o
termo (sem acento; `max_trechos` limita quantas). Sem `artigo` nem `trecho` vem o texto inteiro — grande: prefira um dos
dois.

## Hierarquia

- **Lei antes do regulamento.** A LC 19/1997 (Código Tributário do Amazonas) institui o ICMS, o IPVA, o ITCMD e as taxas
  e traz o processo tributário (o ITCMD não tem decreto regulamentador); o RICMS (Decreto 20.686/1999) e o RIPVA
  (Decreto 26.428/2006) regulamentam; o RPTA (Decreto 4.564/1979) rege o processo administrativo. Cite a lei quando a
  regra estiver nela.
- **Os incentivos da Zona Franca** estão na Lei 2.826/2003 (regulamento: Decreto 47.727/2023, que revogou quase todo o
  Decreto 23.994/2003) e são concedidos empresa a empresa por **decreto concessivo** (espécie própria, 4.023 atos),
  ouvido o CODAM (Decretos 14.168/1991 e 14.181/1991). Resoluções GSEFAZ e portarias detalham.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Amazonas depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o consolidado pela SEFAZ-AM no SILT**: na dúvida, confira no Diário Oficial (a ficha traz a publicação).
- **A situação dos atos** vem só do SILT: o ato que ele não marca aparece sem situação.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-crf-am` (CRF: Câmaras e Conselho Pleno) e `orbita-fiscal:decisoes-primeira-instancia-am`
  (Auditoria Tributária); como a SEFAZ respondeu a consultas: `orbita-fiscal:consultas-sefaz-am`. Os convênios e protocolos que o
  RICMS internaliza: `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC 123/2006, o Decreto-Lei 288/1967 da
  Zona Franca): `orbita-fiscal:legislacao-federal-planalto`. A jurisprudência judicial: `orbita-fiscal:jurisprudencia-tjam` (o TJ do Amazonas, outra
  base) e `orbita-fiscal:jurisprudencia-trf1`.
