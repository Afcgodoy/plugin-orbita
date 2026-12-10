---
name: resolucoes-conat-ce
description: >-
  resoluções do CONAT (Contencioso Administrativo Tributário do Ceará), o contencioso administrativo tributário
  cearense: 6.034 documentos — as resoluções das Câmaras de Julgamento (1ª a 4ª, 2ª instância) e da Câmara Superior do
  Conselho de Recursos Tributários de 2009 a 2023 e as súmulas do CONAT —, com ementa, texto, número, Câmara, sessão,
  relator, processo, auto de infração, contribuinte, recurso e resultado. Use SEMPRE que perguntarem como o CONAT ou o
  CRT decide um tema de ICMS, ITCD ou IPVA do Ceará, pedirem resolução, ementa, súmula ou precedente do Conselho,
  citarem número de resolução (63/2021 da 4ª Câmara) ou de processo (1/3464/2018), perguntarem sobre recurso ordinário,
  reexame necessário ou recurso extraordinário, ou tratarem de omissão de vendas, levantamento de estoque, ICMS
  antecipado, ST, crédito indevido, nulidade, decadência ou multa no CE. Responda A PARTIR DESTA BASE, citando número,
  Câmara, data e relator.
---

# Resoluções do CONAT do Ceará

Base com as **resoluções do Conselho de Recursos Tributários (CRT) do Contencioso Administrativo Tributário do Ceará
(CONAT)**: 6.034 documentos — 2ª instância (5.765), Câmara Superior (234), 1ª instância (21), súmula (14). Por ano:
2009 (1), 2011 (1), 2016 (49), 2017 (971), 2018 (956), 2019 (1.007), 2020 (596), 2021 (1.119), 2022 (993), 2023 (306).
As fontes públicas (a página do Conat, a numeração das resoluções) são conferidas toda semana, e o que muda é carregado
no servidor do Orbita. Responda **a partir desta base**. Cite sempre o número com a Câmara (`Resolução 63/2021 da 4ª
Câmara`, `Resolução 5/2019 da Câmara Superior`, `Súmula CONAT nº 11`), a data da sessão e o relator — é o que permite
ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ce`, `obter_ce` e `cobertura_ce`, sempre com
`base="conatce"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-CE**: os PDFs das resoluções do Conselho de Recursos Tributários que o servidor público de arquivos
da SEFAZ guarda (servicos.sefaz.ce.gov.br) e o PDF das Súmulas do CONAT (página "Legislação Conat"); cada ficha traz o
link do original (`url`).

## Como pesquisar

`pesquisar_ce(base="conatce", texto="omissao vendas levantamento estoque")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ce(base="conatce", texto="omissao vendas levantamento estoque")` |
| Frase exata | `texto='"icms antecipado" transferencia'` |
| Excluir termo | `texto="credito indevido", sem=["energia"]` |
| Um período | `texto="decadencia", ano="2021-2023"` |
| Só a Câmara Superior | `texto='"recurso extraordinario"', instancia="Câmara Superior"` |
| As súmulas | `pesquisar_ce(base="conatce", instancia="súmula")` |
| Uma Câmara | `texto="nulidade", orgao="2ª Câmara"` |
| Pelo recurso | `texto="estoque", recurso="reexame necessário"` |
| Pelo resultado do lançamento | `texto="antecipado", lancamento="improcedente"` |
| Um processo (Câmara e Câmara Superior) | `obter_ce(base="conatce", documento="1/3464/2018")` ou `pesquisar_ce(base="conatce", processo="1/3464/2018")` |
| Um auto de infração | `pesquisar_ce(base="conatce", auto="1/201806808-6")` (ou um trecho dele) |
| Um contribuinte | `pesquisar_ce(base="conatce", sujeito="BOMPREÇO")` |
| Uma resolução pelo número | `obter_ce(base="conatce", documento="Resolução 63/2021 da 4ª Câmara")` ou, sem saber a Câmara, `pesquisar_ce(base="conatce", numero="63", ano="2021")` |
| Uma súmula | `obter_ce(base="conatce", documento="Súmula CONAT nº 11")` |
| Os mais novos primeiro | `texto="omissao vendas", ordem="recente"` |
| O que a base cobre (por ano, instância, Câmara, recurso, lançamento) | `cobertura_ce(base="conatce")` |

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
complemento), e `mais_recente` diz qual é a mais nova sobre o tema e se ela está na lista. A `cauda` lista só os
títulos dos resultados seguintes: para ver um deles, aumente `max` (padrão 10, até 500) ou chame `obter_ce` com o
número.

Cada resultado traz a ementa, o texto inteiro da resolução, os metadados e os `avisos`. `obter_ce` traz uma resolução
pelo identificador **exato** da ficha (com a Câmara: `Resolução 63/2021 da 4ª Câmara`); o mesmo número se repete em
Câmaras diferentes, e sem a Câmara não acha — use então `numero` e `ano` e escolha pela Câmara.

Filtros desta base: `instancia` (`2ª instância` — as Câmaras —, `Câmara Superior`, `súmula`, e `1ª instância` em duas
decisões antigas da Célula de Julgamento), `orgao` (`1ª Câmara de Julgamento` ... `4ª Câmara de Julgamento`, `Câmara
Superior`), `relator`, `recurso` (`recurso ordinário`, `reexame necessário`, `recurso ordinário e reexame necessário`,
`recurso extraordinário`, `pedido de restituição`), `processo` (`1/3464/2018`), `auto` (como a resolução o escreve:
`1/201806808-6`, `2015.18608-3`; um trecho serve), `sujeito` (o contribuinte), `lancamento` (`procedente`,
`parcialmente procedente`, `improcedente`, `nulo`, `extinto`, `decisão recorrida anulada`, `deferido`, `indeferido`) e
`numero` (o número da resolução, valor inteiro). Todos menos o número aceitam trecho (`lancamento="procedente"` traz
também os "parcialmente procedente"). `ano` recorta pelo ano da sessão. `um_por_processo=true` deixa uma resolução por
processo.

**Leia o `resultado` antes de citar.** Ele é lido da ementa e da decisão: o que ficou do **lançamento** (procedente,
parcialmente procedente, improcedente, nulo, extinto) e do **recurso** (provido, parcialmente provido, não provido, não
conhecido), e se houve voto vencido ou desempate. **"Decisão recorrida anulada"** é o Conselho que anulou a decisão
anterior e devolveu o processo para novo julgamento — não é o lançamento nulo. É leitura de regra: confirme no texto
quando for decisivo. A ficha traz também o **processo**, o **auto**, o **contribuinte**, o **recurso**, as
**palavras-chave** que o próprio CONAT dá e o parágrafo da **decisão** (`resolucao`).

## A escala do contencioso cearense

- **Célula de Julgamento de 1ª Instância (CEJUL)**: o julgador singular decide a impugnação do auto de infração (as
  decisões de 1ª instância não são publicadas; esta base não as tem).
- **Câmaras de Julgamento** (1ª a 4ª) do Conselho de Recursos Tributários: a 2ª instância — o **recurso ordinário** do
  contribuinte e o **reexame necessário** da decisão de 1ª instância contrária à Fazenda (no reexame, a recorrente é a
  Célula de Julgamento e o recorrido é o contribuinte).
- **Câmara Superior**: o **recurso extraordinário** contra a resolução de Câmara que divergiu de outra (ou da própria
  Câmara Superior), e a proposição das **súmulas** (14 nesta base), que vinculam os órgãos de julgamento.
- O processo rege-se pela Lei 18.185/2022 e pelo RPAT (Decreto 35.010/2022); antes, pela Lei 15.614/2014 e pela Lei
  12.732/1997 — confira prazos e alçadas em `orbita-fiscal:legislacao-tributaria-ceara` (`referencia_legislacao_ce(nome="RPAT",
  trecho="prazo")`).
- **Antes de citar a resolução de Câmara, procure a da Câmara Superior do mesmo processo**
  (`obter_ce(base="conatce", documento="<número do processo>")`).
- **Não vincula o Judiciário.** O contribuinte vencido pode ir a juízo (`orbita-fiscal:jurisprudencia-tjce`).

## Cronologia: a data decide

1. **Informe a data da sessão** e a norma da época: até 2023 o ICMS era a Lei 12.670/1996 (hoje a Lei 18.665/2023) e o
   RICMS era o Decreto 24.569/1997 (hoje o Decreto 33.327/2019 e o 34.605/2022) — as resoluções antigas citam os textos
   antigos.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **A base vai de 2009 a 2023**: as resoluções de 2024 em diante estão só no Conat Juris
   (conatjuris.sefaz.ce.gov.br), que exige captcha e ainda não entrou. Para a posição de agora, diga isso ao usuário.

## Limites

- **O texto é o PDF publicado pela SEFAZ-CE.** O número, a Câmara e o ano vêm do nome do arquivo (o do sistema);
  sessão, processo, auto, partes e relator, do cabeçalho do próprio PDF. Os PDFs de 2017 a 2019 são digitalizados com
  OCR: nomes e números podem sair com erro de leitura (a ficha avisa ⚠ quando o número impresso difere do arquivo);
  97 resoluções são só imagem, sem texto (a ficha avisa) — para elas, abra o PDF (`url`).
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** as resoluções citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- O texto da norma: `orbita-fiscal:legislacao-tributaria-ceara`. A interpretação da SEFAZ em consulta: `orbita-fiscal:pareceres-sefaz-ce`. O
  Judiciário cearense: `orbita-fiscal:jurisprudencia-tjce`. A legislação federal: `orbita-fiscal:legislacao-federal-planalto`.
