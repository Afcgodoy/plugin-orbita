---
name: acordaos-crf-rr
description: >-
  resoluções da Câmara de Julgamento do CRF/RR (Conselho de Recursos Fiscais de Roraima, SEFAZ-RR), a 2ª instância do
  contencioso administrativo fiscal roraimense: 2.308 resoluções de 2015 a 2026 em recurso voluntário, recurso de
  ofício e pedido de restituição de tributo (a maior parte), com número, processo, auto de infração, sujeito passivo,
  relator, sessão, ementa, desfecho e votação. Use SEMPRE que perguntarem como o CRF de Roraima decide um tema de ICMS,
  IPVA ou ITCMD, pedirem resolução, ementa ou precedente do Conselho, citarem número de resolução ("Resolução CRF/RR nº
  011/2018") ou de auto de infração, ou tratarem de restituição de ICMS pago em duplicidade ou indevidamente,
  substituição tributária, diferencial de alíquota, nulidade, decadência ou multa em Roraima. Responda A PARTIR DESTA
  BASE, citando número, data da sessão e relator.
---

# Resoluções do CRF/RR

Base com as **resoluções da Câmara de Julgamento do Conselho de Recursos Fiscais de Roraima (CRF/RR)**: 2.308
resoluções (2015 a 2026), atualizada no servidor do Orbita. Por recurso: Pedido de Restituição (1.779), Recurso de
Ofício (263), Recurso Voluntário (205), Recurso de Ofício e Recurso Voluntário (35), Pedido de Reconsideração (2),
Recurso Voluntário e Pedido de Restituição (1). Responda **a partir desta base**. Cite sempre o número (`Resolução
CRF/RR nº 011/2018`), a data da sessão e o relator — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_rr`, `obter_rr` e `cobertura_rr`, sempre com
`base="crfrr"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-RR**: os PDFs das resoluções da 2ª instância no acervo de downloads do site
(www.sefaz.rr.gov.br/downloads, a árvore `acervo-contencioso`, pasta "RESOLUÇÕES 2ª INSTÂNCIA", por ano); cada ficha
traz o link do original (`url`).

## Como pesquisar

`pesquisar_rr(base="crfrr", texto="restituicao substituicao tributaria")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_rr(base="crfrr", texto="restituicao substituicao tributaria")` |
| Frase exata | `texto='"pagamento em duplicidade"'` |
| Excluir termo | `texto="multa", sem=["restituicao"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Pelo recurso | `texto="nulidade", recurso="Recurso Voluntário"` |
| Pelo resultado | `pesquisar_rr(base="crfrr", recurso="Pedido de Restituição", resultado="indeferido", ordem="recente")` |
| Um auto de infração (e a decisão de 1ª instância em `orbita-fiscal:decisoes-primeira-instancia-rr`) | `pesquisar_rr(base="crfrr", auto="000642/2013")` |
| Um processo | `pesquisar_rr(base="crfrr", processo="887/2016")` |
| Uma parte (o sujeito passivo) | `pesquisar_rr(base="crfrr", parte="Parima Distribuidora")` |
| Um relator | `texto="restituicao", relator="Vilmar Lana"` |
| Uma resolução pelo número | `obter_rr(base="crfrr", documento="Resolução CRF/RR nº 011/2018")` (ou `"11/2018"`), ou `pesquisar_rr(base="crfrr", numero="11", ano="2018")` |
| Todas as decisões de um auto ou processo | `obter_rr(base="crfrr", documento="auto 642/2013")` |
| Os mais novos primeiro | `texto="restituicao", ordem="recente"` |
| O que a base cobre | `cobertura_rr(base="crfrr")` |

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
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: as resoluções
mais novas bem ranqueadas que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento), e
`mais_recente` diz qual é a mais nova sobre o tema e se ela está na lista. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles, aumente `max` ou chame `obter_rr`.

Cada resultado traz o `titulo`, o `identificador`, a ementa, o texto onde casou e o link (`url`); `max` muda o número de
resultados (padrão 10). `obter_rr` aceita o identificador escrito de outro jeito (sem os zeros, sem a sigla): o servidor
acha a ficha.

Filtros desta base: `recurso` (`Pedido de Restituição`, `Recurso de Ofício`, `Recurso Voluntário`, `Recurso de Ofício e
Recurso Voluntário`), `resultado` (deferido (783), indeferido (673), não provido (427), provido (177), deferido em parte
(74), convertido em diligência (53), provido em parte (48), não conhecido (47)), `lancamento` (`procedente`,
`procedente em parte`, `improcedente`, `nulo`), `votacao` (`unanimidade`, `maioria`, `maioria (voto de desempate do
presidente)`), `tributo` (`ICMS`, `IPVA`, `ITCMD`, `Taxa`, `Simples Nacional`), `auto` (o número do auto de infração
como a ficha o escreve, `000642/2013`, com os zeros), `processo`, `parte` (o sujeito passivo: recorrente, recorrido,
interessado ou requerente), `relator`, `assunto` (o assunto do cabeçalho), `orgao`, `tipo` e `numero` (o número da
resolução; recomeça a cada ano: junte `ano`). `resultado`, `lancamento`, `votacao`, `auto` e `numero` comparam o valor
inteiro; os outros aceitam trecho. `ano` recorta pelo ano da sessão.

**O desfecho é lido da decisão** ("RESOLVEM os membros da CÂMARA DE JULGAMENTO ..."): o recurso, o resultado (no pedido
de restituição, deferido ou indeferido; no recurso, provido, provido em parte, não provido, não conhecido ou convertido
em diligência) e a votação. É leitura de regra sobre o texto: confirme no texto quando for decisivo. O mesmo número com
dois processos vem com o processo no identificador (`Resolução CRF/RR nº 524/2019 (processo 1584/2019)`):
`obter_rr(base="crfrr", documento="524/2019")` traz as duas — confira o processo; `numero="524"` também
(com `ano="2019"`, só a de sessão em 2019: o ano é o da sessão).

## A escala do contencioso roraimense

- **1ª instância** (`orbita-fiscal:decisoes-primeira-instancia-rr`): o julgador da DPAF (Divisão de Procedimentos Administrativos
  Fiscais) decide a **impugnação do auto de infração** (Lei 72/1994; Decreto 856-E/1994) e **recorre de ofício** da
  decisão contrária à Fazenda.
- **Câmara de Julgamento do CRF** (esta base): julga, por **Resolução**, o **recurso voluntário** do sujeito passivo, o
  **recurso de ofício** e, originariamente, o **pedido de restituição** de tributo (a maior parte das resoluções). Não
  vincula o Judiciário.
- **O mesmo auto de infração nas duas bases** (`auto="000642/2013"`): **procure a outra instância antes de citar**
  (`pesquisar_rr(base="primrr", auto="000642/2013")`).

## Limites

- **O texto é o do PDF publicado pela SEFAZ-RR.** 800 resoluções (quase todas de 2019 a 2021) são PDFs digitalizados
  lidos por OCR: pode haver erro de leitura em nomes e números (a ficha avisa). 13 vêm sem ementa legível; 13 sem data.
- **O auto de infração** só vem nas resoluções de recurso (519 das 2.308): o pedido de restituição não tem auto.
- **Só o que a SEFAZ publica** (2015 a 2026; poucas de 2016 e de 2023), e a ausência de resultado não prova ausência de
  julgado.
- **LGPD:** as resoluções citam nomes de contribuintes (empresas e pessoas físicas). Pseudonimize pessoas físicas em
  texto que circule fora do escritório.

## Skills vizinhas

- A decisão de 1ª instância no mesmo auto de infração: `orbita-fiscal:decisoes-primeira-instancia-rr` (`auto=`). O texto da norma:
  `orbita-fiscal:legislacao-tributaria-roraima`. A interpretação da SEFAZ em consulta: `orbita-fiscal:consultas-sefaz-rr`. A legislação federal:
  `orbita-fiscal:legislacao-federal-planalto`; a jurisprudência judicial: `orbita-fiscal:jurisprudencia-trf1`.
