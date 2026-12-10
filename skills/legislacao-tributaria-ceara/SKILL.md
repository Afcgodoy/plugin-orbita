---
name: legislacao-tributaria-ceara
description: >-
  legislação tributária do Ceará (SEFAZ-CE), em duas camadas: (1) as normas consolidadas — Lei 18.665/2023 (ICMS),
  Decreto 34.605/2022 (fiscalização, infrações, penalidades e consulta), ITCD (Lei 15.812/2015 e Decreto 32.082/2016),
  IPVA (Lei 12.023/1992 e Decreto 22.311/1992), processo administrativo tributário (Lei 18.185/2022 e RPAT, Decreto
  35.010/2022) —, um ARTIGO por resultado, com o texto em vigor e as notas de alteração, e o texto inteiro por artigo ou
  trecho; (2) 1.573 atos: leis, decretos, instruções normativas, normas de execução e atos declaratórios do SefazLegis,
  os atos do CONAT e as 136 Emendas à Constituição do Estado. Use SEMPRE que perguntarem sobre ICMS, ITCD ou IPVA do
  Ceará, a redação de um artigo, multa, prazo de impugnação ou recurso no CONAT, ICMS antecipado, substituição
  tributária, ou citarem norma cearense pelo número. Responda A PARTIR DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária do Ceará

Base com o **texto da legislação tributária do Ceará**: 3.173 registros — 1.600 dispositivos das normas consolidadas e
1.573 atos. Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo,
parágrafo, inciso), e **não** de memória nem de pesquisa na web. As fontes públicas (a página do Conat, as Emendas, a
numeração das resoluções) são conferidas toda semana, e o que muda é carregado no servidor do Orbita.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ce`, `obter_ce` e `cobertura_ce`, sempre com
`base="legisce"`, e `referencia_legislacao_ce` para as normas consolidadas inteiras). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-CE** — os PDFs consolidados e os atos do SefazLegis (sefazlegis.sefaz.ce.gov.br) e do site da
SEFAZ (as leis do ITCD, a página "Legislação Conat") — e, nas Emendas à Constituição e na Lei do IPVA, a **Assembleia
Legislativa** (al.ce.gov.br); cada ficha traz o link do original (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas consolidadas | Lei 18.665/2023 (ICMS), Decreto 34.605/2022, ITCD, IPVA, Lei 18.185/2022 e RPAT, e as versões anteriores (Constituição até a EC 56, leis antigas do ITCD) — um artigo por resultado na busca; o texto inteiro em `referencia_legislacao_ce` | `pesquisar_ce` (com `tipo="dispositivo"`) e `referencia_legislacao_ce` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma multa, um prazo |
| Atos | Decreto (400), Instrução Normativa (359), Ato Declaratório (248), Lei (163), Emenda Constitucional (136), Nota Explicativa (90), Norma de Execução (84), Portaria (52), Provimento (12), Resolução (10), Lei Complementar (7), Outras Normas (6), Comunicado (5), Decisão Administrativa (1) | `pesquisar_ce` (com `tipo="ato"`, `especie`, `numero`) e `obter_ce` | A pergunta pede uma Emenda à Constituição, uma lei ou um ato do CONAT específico |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ce(base="legisce", texto='"icms antecipado"')` |
| Só os artigos do Decreto 34.605/2022 | `pesquisar_ce(base="legisce", texto="multa", tipo="dispositivo", norma="34.605")` |
| O processo administrativo tributário | `pesquisar_ce(base="legisce", texto="impugnacao prazo", tipo="dispositivo", norma="RPAT")` |
| Uma Emenda pelo número | `pesquisar_ce(base="legisce", especie="Emenda Constitucional", numero="133")` |
| Um artigo pelo identificador | `obter_ce(base="legisce", documento="Lei 18.665/2023 (ICMS), art. 2")` |
| Só o texto em vigor (sem as versões antigas) | `pesquisar_ce(base="legisce", texto="aliquota", tipo="dispositivo", situacao="vigente")` |
| Os atos mais novos sobre o tema | `pesquisar_ce(base="legisce", texto='"substituicao tributaria"', tipo="ato", ordem="recente")` |
| O que a base cobre (números atuais) | `cobertura_ce(base="legisce")` |
| A lista das normas consolidadas | `referencia_legislacao_ce()` |
| Um artigo, com as notas de alteração | `referencia_legislacao_ce(nome="Lei-18665-2023-ICMS", artigo="2")` |
| As passagens com um termo | `referencia_legislacao_ce(nome="Decreto-34605-2022", trecho="denuncia espontanea")` |
| Com a redação anterior, rotulada | `referencia_legislacao_ce(nome="Decreto-34605-2022", artigo="19", historico=true)` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos
(e a busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua sozinha
para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que
casaram com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo
`busca_ampla` da resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a
lista se leria como casamento exato. Quando o recuo não entra, o campo `explicacao` diz por quê. `estrito=true`
desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais
novo sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os
documentos mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como
complemento). A `cauda` lista só os títulos dos resultados seguintes: para ver um deles, aumente `max` (padrão 10, até
500) ou chame `obter_ce` com o identificador. `sem=["palavra"]` exclui os documentos que a têm.

Cada resultado traz o título, a ementa (no artigo consolidado, o começo dele), o texto inteiro (campo `texto`), os
`avisos` e o link. `obter_ce` traz um documento pelo identificador **exato** que a busca devolve (com o ponto no
número e a sigla como a ficha escreve); na dúvida, procure com `numero` e copie o identificador da resposta.

Filtros desta base: `especie` (Lei, Lei Complementar, Decreto, Instrução Normativa, Norma de Execução, Ato
Declaratório, Nota Explicativa, Portaria, Provimento, Emenda Constitucional, Decisão Administrativa, Norma
consolidada), `tipo` (`ato` ou `dispositivo`), `norma` (trecho do nome da norma consolidada: `18.665`, `34.605`,
`RPAT`, `ITCD`, `IPVA`), `situacao` (`vigente` — só os dispositivos das versões em vigor —, `histórico`, `revogado`,
`alterado`) e `numero` (o número do ato, valor inteiro). Todos menos o número aceitam trecho. `ano` recorta pela data
do ato e **deixa de fora os dispositivos**, que não têm data (a ficha traz `consolidado_em`, a data em que a SEFAZ
publicou a versão consolidada do PDF): para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"18.665"`, `"34.605"`, `"12.670"`): em `texto`, escreva-os com
o ponto — sem ele, a busca acha só onde o número aparece sem ponto. O identificador dos dispositivos é
`Lei 18.665/2023 (ICMS), art. 2`, `Decreto 34.605/2022, art. 19`, `RPAT/CE (Decreto 35.010/2022), art. 40`; o das
Emendas, `EC 133/2025 (Constituição do Ceará)`.

## O que ainda não está na base

- **O RICMS (Decreto 33.327/2019) em vigor**, que regulamenta a obrigação principal do ICMS (isenções do Anexo I,
  diferimento do Anexo II, crédito presumido, base de cálculo reduzida, substituição tributária): o servidor da SEFAZ
  que o publica não respondeu à coleta. A base tem só o **texto original de 2019**, sem as alterações posteriores
  (`RICMS-CE-Decreto-33327-2019-texto-original`, marcado histórico). Para o texto em vigor, diga ao usuário que a base
  não o tem e indique o SefazLegis (sefazlegis.sefaz.ce.gov.br).
- **Todos os atos do SefazLegis**: a busca do portal exige captcha, e a lista vem de buscas feitas no site — pode
  faltar ato. Se não achar o que procura, diga ao usuário e indique o SefazLegis.
- **A Constituição em vigor**: a Assembleia publica consolidada só até a EC 56 (marcada histórico,
  `Constituicao-Estadual-CE-1989-ate-EC-56`); as Emendas posteriores estão na camada de atos — leia a Emenda que
  alterou o artigo.

## O texto em vigor e a redação anterior

Nos PDFs consolidados, a SEFAZ-CE mantém a **redação anterior no próprio texto**: depois da nota ("Nota: o caput do
art. 19 com nova redação determinada pelo inciso I do art. 1.º do Decreto nº 35.974, de 2024 (DOE 02/05/2024),
produzindo efeitos a partir de 1º de fevereiro de 2024.") vem o dispositivo novo e, em **verde**, "Redação original:"
com o texto antigo. Esta base separa os dois:

- a busca e `referencia_legislacao_ce` mostram o **texto em vigor**: sem a redação anterior, com as notas de alteração
  (que dizem desde quando a redação vale);
- `referencia_legislacao_ce(..., historico=true)` mostra o texto inteiro com a redação anterior entre
  `[REDAÇÃO SUPERADA: ...]` — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos
  atrás).

Nos **atos isolados**, o texto vem como foi publicado, com a redação anterior entre `[REDAÇÃO SUPERADA: ...]` no meio:
leia só o que está fora dos colchetes como em vigor. A **Lei 18.665/2023 sucedeu a Lei 12.670/1996**: os regulamentos
(o Decreto 34.605/2022 se diz regulamento dos Capítulos X a XIV da Lei 12.670) e as resoluções do CONAT anteriores a
2024 citam a lei antiga — confira o artigo correspondente na lei nova antes de citar.

O campo `mais_recente` ("↻ a mais recente") não serve para artigos (o dispositivo não tem data própria): ignore-o com
`tipo="dispositivo"`. O campo `alterado_por` de cada artigo lista os atos citados nas notas dele.

## As normas consolidadas

A data de consolidação atual vem em cada resposta de `referencia_legislacao_ce` (`consolidado_em`); a tabela abaixo é
um retrato.

| Nome (para `referencia_legislacao_ce`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-CE-1989-ate-EC-56` | Constituição do Estado do Ceará (texto até a EC 56) | 25/02/2012 | 471.913 |
| `Decreto-22311-1992-Regulamento-IPVA` | Decreto 22.311/1992 (Regulamento do IPVA) | — | 25.287 |
| `Decreto-32082-2016-Regulamento-ITCD` | Decreto 32.082/2016 (Regulamento do ITCD) | 25/05/2020 | 49.593 |
| `Decreto-34605-2022-Obrigacoes-Acessorias` | Decreto 34.605/2022 | — | 253.259 |
| `Decreto-35010-2022-RPAT` | RPAT/CE (Decreto 35.010/2022) | 19/06/2026 | 109.189 |
| `Lei-11527-1988-ITCD-anterior` | Lei 11.527/1988 (ITCD anterior) | 25/05/2020 | 11.876 |
| `Lei-12023-1992-IPVA` | Lei 12.023/1992 (IPVA) | 25/02/2012 | 11.932 |
| `Lei-13417-2003-ITCD-anterior` | Lei 13.417/2003 (ITCD anterior) | 25/05/2020 | 18.138 |
| `Lei-15812-2015-ITCD` | Lei 15.812/2015 (ITCD) | 25/05/2020 | 28.732 |
| `Lei-18185-2022-PAT` | Lei 18.185/2022 (processo administrativo tributário) | 19/06/2026 | 68.957 |
| `Lei-18665-2023-ICMS` | Lei 18.665/2023 (ICMS) | — | 304.796 |
| `RICMS-CE-Decreto-33327-2019-texto-original` | RICMS/CE (Decreto 33.327/2019), texto original de 2019 | 31/01/2020 | 591.867 |

Parte do nome serve (`nome="RPAT"`, `nome="18665"`). `artigo` aceita `"19"`, `"19-A"`, `"art. 2º"`. Sem `artigo` nem
`trecho`, vem o texto inteiro — que é grande: prefira um dos dois; `max_trechos` (padrão 12) e `contexto` (caracteres
ao redor, padrão 700) ajustam o tamanho do `trecho`. Na Constituição, os artigos do Ato das Disposições
Constitucionais Transitórias se citam `ADCT, art. N`.

## Hierarquia

- **Lei antes do regulamento.** A Lei 18.665/2023 dispõe sobre o ICMS do Ceará (incidência, base de cálculo, alíquotas,
  ICMS antecipado, infrações); o RICMS (Decreto 33.327/2019) regulamenta a obrigação principal e o Decreto 34.605/2022
  a fiscalização, as infrações e penalidades, a consulta e as disposições finais. A Lei 18.185/2022 (com o RPAT,
  Decreto 35.010/2022) rege o processo administrativo tributário e o CONAT. Cite a lei quando a regra estiver nela.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Ceará depois de internalizado.
- **O processo administrativo geral** (fora do tributário) segue, subsidiariamente, a Lei federal 9.784/1999
  (`orbita-fiscal:legislacao-federal-planalto`).

## Limites

- **O ato isolado é o texto como foi publicado**: quando revogado, a SEFAZ anota no alto e a ficha avisa. Antes de citar
  um ato antigo, confira na norma consolidada e nos atos posteriores.
- **O texto em vigor é o que a SEFAZ não marca em verde**: onde ela deixou de marcar, a redação antiga e a nova aparecem
  juntas — leia as notas de alteração.
- **As leis do ITCD vêm do site da SEFAZ** (PDFs consolidados em 2019 e 2020): alterações posteriores podem faltar —
  confira a data de `consolidado_em`.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:resolucoes-conat-ce`; como a SEFAZ respondeu a consultas: `orbita-fiscal:pareceres-sefaz-ce`. Os
  convênios e protocolos que o RICMS internaliza: `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, Lei
  9.784/1999): `orbita-fiscal:legislacao-federal-planalto`. A jurisprudência judicial: `orbita-fiscal:jurisprudencia-tjce` e `orbita-fiscal:jurisprudencia-trf5`.
