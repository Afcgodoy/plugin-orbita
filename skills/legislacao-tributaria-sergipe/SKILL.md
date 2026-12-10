---
name: legislacao-tributaria-sergipe
description: >-
  legislação tributária de Sergipe (SEFAZ-SE), em duas camadas: (1) as normas centrais — Lei 3.796/1996 (ICMS), RICMS
  (Decreto 21.400/2002) com os anexos, o RICMS de 1997 (revogado), Lei 7.724/2013 (ITCMD) e o RITCMD (Decreto
  29.994/2015), Lei 7.655/2013 (IPVA), Lei 7.651/2013 (PAF), Lei 2.070/1976 e a Constituição —, um DISPOSITIVO por
  resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 4.382 atos do legislacaoonline da
  SEFAZ-SE: portarias, decretos, instruções normativas, leis. Use SEMPRE que perguntarem sobre ICMS, ITCMD ou IPVA de
  Sergipe, a redação de um artigo, alíquota, isenção, crédito presumido, PSDI, antecipação, diferimento, ST, multa, prazo
  de defesa ou recurso, ou citarem norma sergipana pelo número. Responda A PARTIR DESTA BASE, citando norma e
  dispositivo.
---

# Legislação tributária de Sergipe

Base com o **texto da legislação tributária de Sergipe**: 8.376 registros — 3.994 dispositivos das normas centrais e
4.382 atos (1985 a 2026). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo
(artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web. A base é atualizada no servidor do Orbita, que
confere as bibliotecas do legislacaoonline da SEFAZ-SE e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_se`, `obter_se` e `cobertura_se`, sempre com
`base="legisse"`, e `referencia_legislacao_se` para o texto inteiro das normas centrais). Se as ferramentas não
estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-SE** — os arquivos das bibliotecas ICMS, IPVA, ITCMD, PAF e Diversos do legislacaoonline
(legislacaoonline.sefaz.se.gov.br: leis, decretos, portarias, instruções normativas, comunicados, o RICMS "com
histórico" e os anexos), com as colunas de cada um (o número, a publicação e a ementa) —, a **ALESE** (as leis
consolidadas e a Constituição) e o **portal da legislação do Estado** (o RITCMD); cada ficha traz o link do original
(`url`). Convênios e protocolos do CONFAZ ficam fora (estão em `orbita-fiscal:legislacao-confaz`); as planilhas e a pauta fiscal
também.

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | Lei 3.796/1996, RICMS (Decreto 21.400/2002) com os anexos, o RICMS de 1997, ITCMD e RITCMD, IPVA, PAF, Lei 2.070/1976, Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_se` | `pesquisar_se` (com `tipo="dispositivo"`) e `referencia_legislacao_se` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Portaria (1.937), Decreto (1.590), Instrução Normativa (511), Lei (286), Comunicado (56), Parecer (1), Termo de Acordo (1) | `pesquisar_se` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede um decreto, uma portaria, uma instrução normativa específicos, ou o conjunto de atos de um tema |

## Como pesquisar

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

A Lei 7.651/2013 fala em **defesa**, não em impugnação: `texto="impugnacao prazo"` com `norma="7.651"` não casa com
tudo e recua para a busca ampla. Use a palavra que a norma usa.

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase exata.
Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural, masculino e
feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão listas
diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e a
busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento). A
`cauda` lista só os títulos dos resultados seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_se`
com o identificador.

Cada resultado traz o título, a ementa (no dispositivo, o começo dele), o texto e o link; `max` muda o número de
resultados (até 500) e `sem` exclui os documentos que têm a palavra. `obter_se` traz um documento pelo identificador
da ficha ou pelo número.

Filtros desta base: `especie` (Portaria, Decreto, Instrução Normativa, Lei, Comunicado, Norma consolidada), `tipo`
(`ato` ou `dispositivo`), `norma` (trecho do nome da norma central: `3.796`, `21.400`, `Anexos`, `RICMS/SE 1997`,
`7.724`, `29.994`, `7.655`, `7.651`, `2.070`, `Constituição`), `categoria` (a pasta do site: `ICMS / Decretos`, `ICMS /
Portarias`, `ICMS / Instruções Normativas`, `IPVA / Portarias`, `Leis (ALESE)`), `assunto` (a biblioteca: `ICMS`,
`IPVA`, `ITCMD`, `PAF`, `Diversos`), `situacao` (`vigente`, `revogado`) e `numero` (o número do ato, valor inteiro).
Todos menos o número aceitam trecho. `ano` recorta pela data do ato e **deixa de fora os dispositivos**, que não têm
data: para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"3.796"`, `"21.400"`): a busca por `3796` acha só onde o
número aparece sem ponto. Escreva-os com ponto. Os identificadores dos dispositivos são `Lei 3.796/1996 (ICMS), art.
2`, `RICMS/SE (Decreto 21.400/2002) — Regulamento, art. 58`, `RICMS/SE (Decreto 21.400/2002) — Anexos, item 17.24`,
`Lei 7.651/2013 (PAF), art. 1`; os dos atos, `Decreto 40.711/2020`, `Portaria 341/2025`, `Lei 9.775/2025`, `Instrução
Normativa 1/2024`.

## O texto em vigor e a redação superada

Esta base separa o texto em vigor da redação superada:

- no **RICMS da SEFAZ** (o "com histórico", do Word), o texto em vigor vem em preto; em vermelho vêm a nota da
  alteração, **depois** do dispositivo ("Acrescentado o § 7º pelo Decreto n.º 25.329/08, efeitos a partir de
  1º/05/2008."), e a redação anterior ("Redação Anterior: Vigência até ...");
- nas **leis da ALESE** e na Constituição, a redação superada vem **tachada** e a nota fica no fim do dispositivo
  ("(Redação dada pela Lei n° 6.692, de 23 de setembro de 2009)");
- a busca e `referencia_legislacao_se` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]`; o campo
  `alterado_por` de cada dispositivo lista esses atos;
- `referencia_legislacao_se(..., historico=true)` mostra o texto com a redação superada entre `[REDAÇÃO SUPERADA:
  ...]` — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás);
- os **fatos anteriores ao RICMS de 2002** seguem o RICMS de 1997, que está na base marcado como revogado: use
  `norma="RICMS/SE 1997"`;
- nos **atos isolados**, o site não diz quem os alterou: a situação (`vigente`, `revogado`) vem das colunas da
  biblioteca. O campo `mais_recente` ("↻ a mais recente sobre este tema é...") não serve para artigos (o dispositivo não
  tem data própria): ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_se`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-SE` | Constituição do Estado de Sergipe | — | 277.345 |
| `Lei-2070-1976-Sistema-Tributario-Estadual` | Lei 2.070/1976 (Sistema Tributário Estadual) | — | 83.280 |
| `Lei-3796-1996-ICMS` | Lei 3.796/1996 (ICMS) | — | 223.523 |
| `Lei-7651-2013-PAF` | Lei 7.651/2013 (PAF) | — | 77.339 |
| `Lei-7655-2013-IPVA` | Lei 7.655/2013 (IPVA) | — | 45.576 |
| `Lei-7724-2013-ITCMD` | Lei 7.724/2013 (ITCMD) | — | 36.138 |
| `Regulamento-do-ITCMD-RITCMD` | Regulamento do ITCMD — RITCMD (Decreto 29.994/2015) | — | 57.270 |
| `Regulamento-do-ITCMD-RITCMD-redacao-original-PGE` | Regulamento do ITCMD — RITCMD (Decreto 29.994/2015), redação original (PGE) | — | 38.040 |
| `RICMS-SE-1997-revogado-Anexos` | RICMS/SE 1997 (revogado) — Anexos | 31/03/2017 | 625.982 |
| `RICMS-SE-1997-revogado-Regulamento` | RICMS/SE 1997 (revogado) — Regulamento | 31/03/2017 | 964.640 |
| `RICMS-SE-Anexos` | RICMS/SE (Decreto 21.400/2002) — Anexos | 20/10/2026 | 718.202 |
| `RICMS-SE-Regulamento` | RICMS/SE (Decreto 21.400/2002) — Regulamento | 28/10/2026 | 2.687.013 |
| `RICMS-SE-Regulamento-consolidado-do-portal-da-legislacao-do-Estado` | RICMS/SE (Decreto 21.400/2002) — Regulamento, consolidado do portal da legislação do Estado | 28/10/2026 | 3.408.302 |

`referencia_legislacao_se()` sem nome lista todas; parte do nome serve (`nome="7655"`, `nome="RICMS-SE-Anexos"`).
`artigo` aceita `"2"`, `"17-A"`. Sem `artigo` nem `trecho` vem o texto inteiro, que é grande: prefira um dos dois.
`max_trechos` limita as passagens devolvidas por `trecho`. O RICMS consolidado do portal da legislação do Estado e a
redação original do RITCMD (PGE) estão só para conferência: a busca usa os textos da SEFAZ e da ALESE.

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

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-camaras-contrib-se` (Câmaras) e `orbita-fiscal:acordaos-pleno-contrib-se` (Pleno); como a
  SEFAZ respondeu a consultas: `orbita-fiscal:consultas-sefaz-se`. Os convênios e protocolos que o RICMS internaliza:
  `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC 123/2006): `orbita-fiscal:legislacao-federal-planalto`. A
  jurisprudência federal da região: `orbita-fiscal:jurisprudencia-trf5`.
