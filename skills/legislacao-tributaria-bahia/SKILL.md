---
name: legislacao-tributaria-bahia
description: >-
  legislação tributária da Bahia (SEFAZ-BA), em duas camadas: (1) as normas consolidadas — Lei 7.014/1996 (ICMS),
  RICMS/BA (Decreto 13.780/2012) e o Anexo 1 da ST de cada ano, COTEB, RPAF, ITD, IPVA, Taxas, Pauta Fiscal e a
  Constituição do Estado, e as versões históricas (RICMS/97, RICMS de 2012 a 2020) —, um ARTIGO por resultado, com o
  texto em vigor e as notas de alteração, e o texto inteiro por artigo ou trecho; (2) 10.022 atos (leis, decretos,
  instruções normativas, portarias, resoluções do DESENVOLVE e do PROBAHIA, Emendas) de 1971 a 2026. Use SEMPRE que
  perguntarem sobre ICMS, ITD, IPVA ou taxas da Bahia, a redação de um artigo, alíquota, base de cálculo, ST e MVA,
  antecipação parcial, DIFAL, benefício fiscal, DESENVOLVE ou processo administrativo fiscal na BA, ou citarem norma
  baiana pelo número. Responda A PARTIR DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária da Bahia

Base com o **texto da legislação tributária da Bahia**: 13.638 registros — 3.616 dispositivos das normas consolidadas
e 10.022 atos da SEFAZ-BA —, atualizada toda semana no servidor do Orbita. Responda perguntas sobre o tema **a partir
desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ba`, `obter_ba` e `cobertura_ba`, sempre com
`base="legisba"`, e `referencia_legislacao_ba` para as normas consolidadas inteiras). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-BA** — o buscador oficial (mbusca.sefaz.ba.gov.br: leis, decretos, instruções normativas,
portarias e resoluções) e a página "Textos legais" (as normas consolidadas em PDF) — e, na Constituição e nas Emendas,
o **LegislaBahia** (Casa Civil); cada ficha traz o link do original (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas consolidadas | Lei 7.014/1996, RICMS/BA e o Anexo 1 de cada ano, COTEB, RPAF, ITD, IPVA, Taxas, Pauta Fiscal, Regimento do CONSEF, Constituição — um artigo por resultado na busca (o Anexo 1 e a Pauta, em blocos); o texto inteiro em `referencia_legislacao_ba` | `pesquisar_ba` (com `tipo="dispositivo"`) e `referencia_legislacao_ba` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, a MVA de um item do Anexo 1 |
| Atos da SEFAZ-BA | Resolução do Desenvolve (3.844), Resolução do Probahia (2.160), Decreto (1.367), Instrução Normativa (1.109), Portaria (881), Lei (228), Resolução do FUNDESE (203), Resolução do BAHIAPLAST (127), Resolução do PROCOMEX (47), Emenda Constitucional (33), Resolução do INOVATEC (14), Lei Complementar (5), Resolução do INCACULT (3), Resolução (1) | `pesquisar_ba` (com `tipo="ato"`, `especie`, `numero`) e `obter_ba` | A pergunta pede uma lei, decreto, IN, portaria ou resolução específica, ou o ato que alterou a norma |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ba(base="legisba", texto="antecipacao parcial")` |
| Só os artigos do RICMS/BA | `pesquisar_ba(base="legisba", texto='"credito presumido"', tipo="dispositivo", norma="RICMS")` |
| Uma espécie num período | `pesquisar_ba(base="legisba", texto="desenvolve", especie="Resolução do Desenvolve", ano="2025-2026")` |
| O ato pelo número | `pesquisar_ba(base="legisba", especie="Decreto", numero="24829")` |
| O ato pelo identificador | `obter_ba(base="legisba", documento="Decreto 24.829/2026")` |
| Só o texto em vigor (sem as versões históricas) | `pesquisar_ba(base="legisba", texto='"aliquota interna"', tipo="dispositivo", situacao="vigente")` |
| Os atos mais novos sobre o tema | `pesquisar_ba(base="legisba", texto='"substituicao tributaria"', ordem="recente", max=20)` |
| O que a base cobre (números atuais) | `cobertura_ba(base="legisba")` |
| A lista das normas consolidadas | `referencia_legislacao_ba()` |
| Um artigo, com as notas de alteração | `referencia_legislacao_ba(nome="Lei-7014-1996-ICMS", artigo="16")` |
| As passagens com um termo | `referencia_legislacao_ba(nome="RICMS-BA-Decreto-13780-2012", trecho="energia eletrica")` |
| Um NCM no Anexo 1 vigente | `referencia_legislacao_ba(nome="RICMS-BA-Anexo-1-2026", trecho="2201.1")` |
| Com a redação anterior, rotulada | `referencia_legislacao_ba(nome="Lei-7014-1996-ICMS", artigo="2", historico=true)` |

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
500) ou chame `obter_ba` com o identificador. `sem=["palavra"]` exclui os documentos que a têm.

Cada resultado traz o título, a ementa (no artigo consolidado, o começo dele), o texto inteiro (campo `texto`), os
`avisos` e o link. `obter_ba` traz um documento pelo identificador **exato** que a busca devolve (`Decreto
24.829/2026`, com o ponto; `Decreto 24829/2026` não acha): na dúvida, procure com `numero` e copie o identificador da
resposta.

Filtros desta base: `especie` (Lei, Lei Complementar, Decreto, Instrução Normativa, Portaria, Resolução do Desenvolve,
Resolução do Probahia, Resolução do FUNDESE, do BAHIAPLAST, do PROCOMEX, Emenda Constitucional, Norma consolidada),
`tipo` (`ato` ou `dispositivo`), `norma` (trecho do nome da norma consolidada: `RICMS`, `7.014`, `COTEB`, `Anexo 1
(2026)`), `situacao` (`vigente` — só os dispositivos das versões em vigor, sem o RICMS/97, o RICMS de 2012 a 2020 e os
Anexos 1 antigos —, `histórico`, `revogado`, `alterado`) e `numero` (o número do ato, valor inteiro:
`numero="24829"`). Todos menos o número aceitam trecho. `ano` recorta pela data do ato (`"2025"` ou `"2020-2026"`) e
**deixa de fora os dispositivos**, que não têm data (a ficha traz `consolidado_em`, a data em que a SEFAZ publicou a
versão consolidada do PDF): para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"7.014"`, `"13.780"`, `"8.205"`): em `texto`, escreva-os com o
ponto — `texto="8205"` acha só os poucos documentos em que o número aparece sem ponto. O identificador dos atos é
`Lei 14.629/2023`, `Decreto 24.829/2026`, `IN 56/2007`, `Resolução DESENVOLVE 20/2024`, `Resolução FUNDESE 1/1999`. As
normas consolidadas (Lei 7.014, RICMS, COTEB, RPAF, ITD, IPVA, Taxas) não estão na camada de atos: para elas,
`referencia_legislacao_ba` ou `pesquisar_ba` com `tipo="dispositivo"` e `norma`. `situacao="vigente"` traz só
dispositivos (deixa de fora todos os atos).

## O texto em vigor e a redação anterior

Nos PDFs consolidados, a SEFAZ-BA mantém a **redação anterior no próprio texto**: depois do dispositivo vem a nota
("Nota: A redação atual do inciso III do art. 2º foi dada pela Lei nº 7.710, de 30/10/00, DOE de 31/10/00, efeitos a
partir de 01/01/01.") e, em letra menor e itálica, "Redação original, efeitos até 31/12/00:" com o texto antigo entre
aspas. Esta base separa os dois:

- a busca e `referencia_legislacao_ba` mostram o **texto em vigor**: sem a redação anterior, com as notas de alteração
  (que dizem desde quando a redação vale);
- `referencia_legislacao_ba(..., historico=true)` mostra o texto inteiro com a redação anterior entre
  `[REDAÇÃO SUPERADA: ...]` — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos
  atrás).

Duas marcas mais, no texto em vigor: **`[REDAÇÃO COM EFEITOS A PARTIR DE dd/mm/aa (ver a nota acima): ...]`** — a
redação nova que a SEFAZ já publicou ("vigorará conforme a seguir, efeitos a partir de 01/11/26"): **compare a data
com a de hoje** — se já passou, é ela o texto em vigor, e o que vem fora dos colchetes é o anterior; se não, diga ao
usuário as duas; e **`[TEXTO TRANSCRITO (ver a nota acima): ...]`** — o trecho de outro ato que a nota reproduz ("Ver
o art. 2º do Dec. 21.796/2022, que dispõe o seguinte:"), que vale com ele. Nos **atos isolados** (decretos,
resoluções), o texto vem como a SEFAZ o deixou, com a redação anterior entre `[REDAÇÃO SUPERADA: ...]` no meio: leia
só o que está fora dos colchetes como em vigor.

As **versões que não valem mais** estão na base, marcadas como **histórico** (aviso na ficha; `situacao="histórico"`;
para deixá-las de fora, `situacao="vigente"`): o RICMS/97 (Decreto 6.284/1997, de 01/04/1997 a 31/03/2012, revogado
pelo RICMS/2012, art. 494), a versão do RICMS/2012 de 2012 a 2020 e o Anexo 1 de cada ano anterior. Para a MVA ou a
lista da ST de um ano passado, use o Anexo 1 daquele ano; em **2016, 2023 e 2024 houve duas versões** no ano, e o nome
traz o período (`RICMS-BA-Anexo-1-2024-de-01-01-a-06-02`, `RICMS-BA-Anexo-1-2024-de-07-02-a-31-12`): o nome só com o
ano lista as duas.

**Alíquota de uma mercadoria**: a regra está na Lei 7.014 — art. 15 (a geral), art. 16 (as específicas) e art. 16-A
(o adicional do Fundo de Combate à Pobreza) —, e a redução ou a carga especial no RICMS (arts. 266 a 268): leia esses
artigos por `referencia_legislacao_ba` em vez de confiar na busca livre (`cerveja aliquota` acha primeiro a regra da
microcervejaria).

O campo `mais_recente` ("↻ a mais recente") não serve para artigos (o dispositivo não tem data própria; ele pode
apontar um preâmbulo ou uma versão antiga): ignore-o com `tipo="dispositivo"`.

**Dispositivo "Revogado." sem nota no RICMS em vigor**: o PDF de 2021 em diante não repete a nota das revogações
anteriores; ela está na versão de 2012 a 2020
(`referencia_legislacao_ba(nome="RICMS-BA-Decreto-13780-2012-versao-2012-a-2020", artigo="N")`).

O campo `alterado_por` de cada artigo lista os atos citados nas notas dele. **Confira a data**: a SEFAZ consolida com
atraso, e o ato publicado depois de `consolidado_em` (busque-o na camada de atos, `ordem="recente"`) pode ter mudado o
artigo.

## As normas consolidadas

A data de consolidação atual vem em cada resposta de `referencia_legislacao_ba` (`consolidado_em`); a tabela abaixo é
um retrato.

| Nome (para `referencia_legislacao_ba`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-BA-1989` | Constituição do Estado da Bahia | — | 259.132 |
| `Decreto-14528-2013-Regulamento-IPVA` | Decreto 14.528/2013 (Regulamento do IPVA) | 22/04/2025 | 7.155 |
| `Decreto-17711-2017-Regulamento-Taxas` | Decreto 17.711/2017 (Regulamento das Taxas) | 28/03/2023 | 15.437 |
| `Decreto-2487-1989-Regulamento-ITD` | Decreto 2.487/1989 (Regulamento do ITD) | 24/04/2025 | 31.747 |
| `Decreto-4316-1995-Importacao` | Decreto 4.316/1995 (importação: informática, eletrônica) | 24/08/2026 | 26.044 |
| `Decreto-6734-1997-Credito-Presumido` | Decreto 6.734/1997 (crédito presumido) | 25/09/2026 | 114.788 |
| `Decreto-7592-1999-Regimento-CONSEF` | Regimento do CONSEF (Decreto 7.592/1999) | 16/05/2022 | 57.124 |
| `Decreto-7629-1999-RPAF` | RPAF/BA (Decreto 7.629/1999) | 13/07/2026 | 173.348 |
| `Decreto-7798-2000-FUNDESE` | Decreto 7.798/2000 (Regulamento do FUNDESE) | 09/04/2025 | 141.891 |
| `Decreto-7799-2000-Atacadistas` | Decreto 7.799/2000 (atacadistas) | 18/09/2026 | 38.868 |
| `Decreto-8205-2002-DESENVOLVE` | Decreto 8.205/2002 (Regulamento do DESENVOLVE) | 10/03/2026 | 44.689 |
| `IN-4-2009-Pauta-Fiscal` | IN 4/2009 (Pauta Fiscal) | 02/10/2026 | 65.162 |
| `IN-4-2009-Pauta-Fiscal-sem-notas` | IN 4/2009 (Pauta Fiscal), sem notas | 13/07/2026 | 34.902 |
| `Lei-11631-2009-Taxas` | Lei 11.631/2009 (Taxas) | 07/10/2026 | 152.986 |
| `Lei-11631-2009-Taxas-Anexo-II-redacoes-anteriores` | Lei 11.631/2009 (Taxas), Anexo II, redações anteriores | 23/01/2026 | 26.378 |
| `Lei-11631-2009-Taxas-Anexo-I-redacoes-anteriores` | Lei 11.631/2009 (Taxas), Anexo I, redações anteriores | 31/12/2025 | 27.745 |
| `Lei-3956-1981-COTEB` | Lei 3.956/1981 (COTEB) | 09/09/2025 | 90.791 |
| `Lei-4826-1989-ITD` | Lei 4.826/1989 (ITD) | 09/09/2025 | 14.544 |
| `Lei-6348-1991-IPVA` | Lei 6.348/1991 (IPVA) | 26/03/2025 | 22.447 |
| `Lei-7014-1996-ICMS` | Lei 7.014/1996 (ICMS) | 13/03/2026 | 198.582 |
| `Lei-7980-2001-DESENVOLVE` | Lei 7.980/2001 (DESENVOLVE) | 22/12/2017 | 8.591 |
| `Portaria-79-2025-SGITD` | Portaria 79/2025 (ITD) | 09/06/2025 | 10.194 |
| `RICMS-BA-1997-Decreto-6284-1997-parte-1` | RICMS/BA de 1997 (Decreto 6.284/1997) | 16/05/2022 | 1.081.826 |
| `RICMS-BA-1997-Decreto-6284-1997-parte-2` | RICMS/BA de 1997 (Decreto 6.284/1997) | 16/05/2022 | 1.009.049 |
| `RICMS-BA-2012-indice` | RICMS/BA, índice | 25/05/2023 | 12.492 |
| `RICMS-BA-Anexo-1-2012` | RICMS/BA, Anexo 1 (2012) | 16/05/2022 | 72.490 |
| `RICMS-BA-Anexo-1-2013` | RICMS/BA, Anexo 1 (2013) | 16/05/2022 | 150.742 |
| `RICMS-BA-Anexo-1-2014` | RICMS/BA, Anexo 1 (2014) | 16/05/2022 | 82.483 |
| `RICMS-BA-Anexo-1-2015` | RICMS/BA, Anexo 1 (2015) | 16/05/2022 | 82.778 |
| `RICMS-BA-Anexo-1-2016-de-01-01-a-09-03` | RICMS/BA, Anexo 1 (01/01/2016 a 09/03/2016) | 15/01/2024 | 191.347 |
| `RICMS-BA-Anexo-1-2016-de-10-03-a-31-12` | RICMS/BA, Anexo 1 (10/03/2016 a 31/12/2016) | 15/01/2024 | 227.356 |
| `RICMS-BA-Anexo-1-2017` | RICMS/BA, Anexo 1 (2017) | 15/01/2024 | 90.731 |
| `RICMS-BA-Anexo-1-2018` | RICMS/BA, Anexo 1 (2018) | 15/01/2024 | 102.042 |
| `RICMS-BA-Anexo-1-2019` | RICMS/BA, Anexo 1 (2019) | 15/01/2024 | 76.015 |
| `RICMS-BA-Anexo-1-2020` | RICMS/BA, Anexo 1 (2020) | 15/01/2024 | 98.334 |
| `RICMS-BA-Anexo-1-2021` | RICMS/BA, Anexo 1 (2021) | 03/08/2026 | 91.352 |
| `RICMS-BA-Anexo-1-2022` | RICMS/BA, Anexo 1 (2022) | 03/08/2026 | 113.982 |
| `RICMS-BA-Anexo-1-2023-de-01-01-a-21-03` | RICMS/BA, Anexo 1 (01/01/2023 a 21/03/2023) | 25/08/2026 | 70.453 |
| `RICMS-BA-Anexo-1-2023-de-22-03-a-31-12` | RICMS/BA, Anexo 1 (22/03/2023 a 31/12/2023) | 03/08/2026 | 94.105 |
| `RICMS-BA-Anexo-1-2024-de-01-01-a-06-02` | RICMS/BA, Anexo 1 (01/01/2024 a 06/02/2024) | 03/08/2026 | 78.252 |
| `RICMS-BA-Anexo-1-2024-de-07-02-a-31-12` | RICMS/BA, Anexo 1 (07/02/2024 a 31/12/2024) | 25/08/2026 | 74.324 |
| `RICMS-BA-Anexo-1-2025` | RICMS/BA, Anexo 1 (2025) | 03/08/2026 | 80.251 |
| `RICMS-BA-Anexo-1-2026` | RICMS/BA, Anexo 1 (2026) | 30/09/2026 | 77.646 |
| `RICMS-BA-Anexo-2` | RICMS/BA, Anexo 2 | 25/05/2023 | 354 |
| `RICMS-BA-Decreto-13780-2012` | RICMS/BA (Decreto 13.780/2012) | 25/09/2026 | 745.878 |
| `RICMS-BA-Decreto-13780-2012-versao-2012-a-2020` | RICMS/BA (Decreto 13.780/2012), versão de 2012 a 2020 | 09/12/2025 | 794.508 |

Parte do nome serve (`nome="RICMS-BA-Anexo-1-2025"`, `nome="Constituicao"`). `artigo` aceita `"16"`, `"16-A"`,
`"art. 2º"`. Sem `artigo` nem `trecho`, vem o texto inteiro — que é grande: prefira um dos dois; `max_trechos` (padrão
12) e `contexto` (caracteres ao redor, padrão 700) ajustam o tamanho do `trecho`. O Anexo 1 (mercadorias da
substituição tributária, com NCM, CEST, MVA e acordo interestadual) e a Pauta Fiscal são tabelas: na busca vêm em
blocos, cada um com os itens que tem (`RICMS/BA, Anexo 1 (2026), parte 10 (itens 8.47 a 8.60)`); em
`referencia_legislacao_ba`, use `trecho` com o NCM, o item ou a mercadoria. Na Constituição, os artigos do Ato das
Disposições Transitórias se citam `ADCT, art. N`; a Constituição vem do LegislaBahia, que não informa data de
consolidação.

Não são normas consolidadas aqui: a **IN 4/2009 (Pauta Fiscal)** está só na lista acima
(`referencia_legislacao_ba(nome="IN-4-2009-Pauta-Fiscal")`), não na camada de atos. Os atos de regime que se leem por
artigo — **Decreto 7.799/2000 (atacadistas)**, **Lei 7.980/2001 e Decreto 8.205/2002 (DESENVOLVE)**, Decreto 6.734/1997
(crédito presumido), Decreto 4.316/1995 (importação de informática e eletrônica) e Decreto 7.798/2000 (FUNDESE) — são
fichas de ato na busca e estão também na lista de `referencia_legislacao_ba`, com o texto em vigor separado da redação
superada: `referencia_legislacao_ba(nome="Decreto-7799-2000-Atacadistas", artigo="6")` (com `historico=true`, as
redações anteriores). Na busca, `obter_ba(base="legisba", documento="Decreto 7.799/2000")` traz o ato inteiro, com
cada redação superada entre `[REDAÇÃO SUPERADA: ...]`.

Artigo revogado em bloco: o RICMS escreve "Arts. 201 a 211. Revogados." numa linha só (o capítulo do ECF); cada um
desses artigos tem ficha própria com essa linha, e `referencia_legislacao_ba(nome="RICMS-BA-Decreto-13780-2012",
artigo="202")` mostra a faixa.

## Hierarquia

- **Lei antes do regulamento.** A Lei 7.014/1996 institui o ICMS da Bahia (fato gerador, base de cálculo, alíquotas,
  multas do art. 42); o RICMS/BA (Decreto 13.780/2012) regulamenta, com o Anexo 1 da substituição tributária;
  instruções normativas e portarias detalham. O COTEB (Lei 3.956/1981) e o RPAF (Decreto 7.629/1999) tratam do crédito
  tributário e do processo. Cite a lei quando a regra estiver nela.
- **Convênio do CONFAZ** autoriza; o benefício só vale na Bahia depois de internalizado: procure aqui o ato.
- **Benefício individual**: as resoluções do DESENVOLVE e do PROBAHIA concedem o incentivo a uma empresa determinada
  (o nome dela vem na ementa); não são regra geral.

## Limites

- **O ato isolado é o texto como a SEFAZ-BA o publica**: quando revogado, ela anota no alto ("Revogada pela Lei nº
  ..."), e a ficha avisa (1.918 atos marcados). Antes de citar um ato antigo, confira na norma consolidada e nos atos
  posteriores.
- **O texto em vigor é o que a SEFAZ não marca como anterior** (o itálico depois da nota): onde ela deixou de marcar,
  a redação antiga e a nova aparecem juntas — leia as notas de alteração.
- **Tabelas viram texto**: no Anexo 1 e na Pauta Fiscal, as colunas saem linha a linha. Em duas versões do Anexo 1
  (01/01 a 21/03/2023 e 07/02 a 31/12/2024) o PDF saiu coluna por coluna e o item fica longe da MVA: confira a MVA na
  versão seguinte ou no PDF (`url`). Na versão de 01/01 a 21/03/2023, parte dos itens (a água mineral, NCM 2201) saiu
  em itálico no PDF e ficou fora do texto em vigor: use `historico=true`.
- **Os Anexos I e II da Lei de Taxas (Lei 11.631/2009) são tabelas de valores**: na busca vêm como `Anexo I (parte N
  de 8)`, com o item às vezes longe do valor; confira no PDF (`url`). O Anexo I da Lei 7.014 (mercadorias da
  antecipação) é a ficha `Lei 7.014/1996 (ICMS), Anexo I`.

## Skills vizinhas

- A interpretação da Fazenda: `orbita-fiscal:pareceres-sefaz-ba`. Como o contencioso decidiu: `orbita-fiscal:acordaos-consef-ba`. Os convênios e
  protocolos que o RICMS/BA internaliza: `orbita-fiscal:legislacao-confaz`. A jurisprudência judicial: `orbita-fiscal:jurisprudencia-tjba` e
  `orbita-fiscal:jurisprudencia-trf1`.
