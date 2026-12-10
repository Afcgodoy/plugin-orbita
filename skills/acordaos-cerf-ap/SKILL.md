---
name: acordaos-cerf-ap
description: >-
  acórdãos do CERF/AP (Conselho Estadual de Recursos Fiscais do Amapá, SEFAZ-AP), a 2ª instância do contencioso
  administrativo tributário amapaense: 709 acórdãos de 2011 a 2026, com número, recurso, processo, auto de infração ou
  notificação de lançamento, partes, relator, data do julgamento, desfecho, votação e a situação da decisão da JUPAF.
  Use SEMPRE que perguntarem como o CERF decide um tema de ICMS ou IPVA no Amapá, pedirem acórdão, ementa ou precedente
  do CERF, citarem número de acórdão (14/2024), de processo ou de auto de infração, perguntarem sobre recurso
  voluntário, recurso de ofício ou embargos, ou tratarem de substituição tributária, antecipação, DIFAL, crédito,
  decadência, nulidade, multa ou regime especial no Amapá. Responda A PARTIR DESTA BASE, citando número, data e
  relator.
---

# Acórdãos do CERF/AP

Base com os **acórdãos do Conselho Estadual de Recursos Fiscais do Amapá (CERF)**: 709 acórdãos de 2011 a 2026,
atualizada no servidor do Orbita. Por recurso: Recurso de Ofício (203), Recurso Voluntário (152), Recurso Voluntário e
de Ofício (25), Embargos de Declaração (10), Pedido de Reconsideração (3). Por desfecho: não provido (225), provido
(91), provido em parte (36), não conhecido (24), anulado (15). Responda **a partir desta base**. Cite sempre o número
(`Acórdão CERF 14/2024`), a data do julgamento e o relator — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ap`, `obter_ap` e `cobertura_ap`, sempre com
`base="cerfap"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AP**: os arquivos da pasta pública dos acórdãos do CERF no SIGDOC (sigdoc.ap.gov.br, "Acórdãos /
POR ANO", 2011–2026); cada ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_ap(base="cerfap", texto="substituicao tributaria")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ap(base="cerfap", texto="decadencia")` |
| Frase exata | `texto='"extincao pelo pagamento"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2020-2026"` |
| Pelo recurso | `texto="nulidade", recurso="Recurso de Ofício"` |
| Pelo desfecho | `texto="antecipacao", resultado="provido"` |
| Pela espécie do lançamento | `pesquisar_ap(base="cerfap", especie="Notificação de Lançamento", ordem="recente")` |
| Um processo (e a decisão da JUPAF em `orbita-fiscal:decisoes-jupaf-ap`) | `pesquisar_ap(base="cerfap", processo="0174822019-5")` |
| Um auto de infração | `pesquisar_ap(base="cerfap", auto="0634/2019-99")` |
| Uma parte (o contribuinte) | `pesquisar_ap(base="cerfap", parte="Direcional Engenharia")` |
| Um relator | `texto="icms", relator="Francisco Rocha"` |
| Um acórdão pelo número | `obter_ap(base="cerfap", documento="Acórdão CERF 14/2024")` (ou `"14/2024"`) |
| Todos os documentos de um processo ou auto, nas duas instâncias | `obter_ap(base="cerfap", documento="auto 0634/2019-99")` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| O que a base cobre | `cobertura_ap(base="cerfap")` |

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
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os acórdãos mais
novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento), e
`mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles, aumente `max` ou chame `obter_ap`.

Cada resultado traz o `titulo`, o `identificador`, a ementa, o texto onde casou e o link (`url`); `max` muda o número de
resultados (padrão 10). `obter_ap` aceita o identificador escrito de outro jeito (sem os zeros, sem a sigla): o
servidor acha a ficha.

Filtros desta base: `recurso` (`Recurso de Ofício`, `Recurso Voluntário`, `Recurso Voluntário e de Ofício`, `Embargos
de Declaração`, `Pedido de Reconsideração`), `resultado` (`provido`, `provido em parte`, `não provido`, `não
conhecido`, `anulado`), `votacao` (`unanimidade`, `maioria`), `especie` (o lançamento: `Auto de Infração`, `Notificação
de Lançamento`), `tributo` (`ICMS`, `IPVA`), `processo`, `auto` (o auto de infração ou a notificação), `parte` (o
contribuinte, recorrente ou recorrido), `relator`, `orgao`, `tipo` e `numero` (o número do acórdão, valor inteiro;
recomeça a cada ano: junte `ano`). `resultado`, `votacao` e `numero` comparam o valor inteiro; os outros aceitam trecho;
`processo` com 10 dígitos ou mais compara só os dígitos. `ano` recorta pelo ano do acórdão. A ficha traz também o
recorrente e o recorrido, o número do recurso, a data do acórdão e a **decisão recorrida** (a da JUPAF: mantida,
reformada ou anulada).

**O desfecho é lido da decisão** ("Vistos, relatados... ACORDAM..."): o recurso (provido, provido em parte, não
provido, não conhecido, anulado), a votação e a situação da decisão da JUPAF. É leitura de regra sobre o texto:
confirme no texto quando for decisivo. O número repetido no mesmo ano (dois arquivos com o mesmo número) traz a parte
no identificador (`Acórdão CERF 57/2018 (EDIFICA ENGENHARIA LTDA)`): `obter_ap(base="cerfap", documento="57/2018")` traz só o
primeiro; para ver todos os do número, use `pesquisar_ap(base="cerfap", numero="57", ano="2018")`.

## A escala do contencioso amapaense

- **1ª instância — JUPAF** (Junta de Julgamento do Processo Administrativo Fiscal; Lei 400/1997, arts. 197 a 207):
  julga a impugnação do auto de infração ou da notificação de lançamento e declara a **ação fiscal** procedente,
  parcialmente procedente, improcedente ou nula (`orbita-fiscal:decisoes-jupaf-ap`, de 2021 em diante; antes a JUPAF não publicava).
- **2ª instância — CERF** (Conselho Estadual de Recursos Fiscais; arts. 208 a 220): julga o **recurso voluntário** do
  contribuinte (30 dias, art. 205) e o **recurso de ofício** da decisão contrária à Fazenda acima do valor de alçada
  (art. 206), às vezes em sessão plena ("DECISÃO: CERF-PLENO"), e também o recurso contra a resposta à consulta (art.
  234). O acórdão diz se a decisão da JUPAF foi mantida, reformada ou anulada.
- **O mesmo processo liga as duas**: `processo` (os acórdãos do Diário Oficial, de 2023 em diante, escrevem o número
  sem o prefixo 28730: busque pelo núcleo, `"0174822019-5"`, que acha as duas formas) ou `auto` (o CERF escreve o auto
  curto, `0634/2019-99`; a JUPAF, inteiro, `10900000.11.00000634/2019-99`: busque pelo final). `obter_ap` com o
  processo ou o auto traz os documentos dele nas duas instâncias. Não vincula o Judiciário.
- **O CERF tem súmulas** (a Súmula 2: extinção pelo pagamento; a Súmula 4: nulidade pela falta de ciência da
  diligência), citadas nas ementas: `pesquisar_ap(base="cerfap", texto="sumula")`.

## Limites

- **Acórdãos de 2011 a 2026** publicados no SIGDOC: até 2022, o PDF do acórdão (uma página: cabeçalho, ementa, a
  decisão, os participantes); de 2023 em diante, a página recortada do Diário Oficial (a ficha é o acórdão do número do
  arquivo; os outros atos da página ficam fora).
- **305 acórdãos vêm sem texto**: os em Word (2011 a ~2019), que o SIGDOC entrega vazios, e os poucos cujo PDF
  publicado traz outro acórdão. A ficha diz o número, o ano e a parte (do nome do arquivo) e avisa (⚠); a busca por
  palavra só os alcança pela parte. 305 acórdãos ficam sem data: `ano` os alcança pelo ano do número; a ordem por data,
  não.
- **Só o que a SEFAZ-AP publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- A decisão da JUPAF no mesmo processo: `orbita-fiscal:decisoes-jupaf-ap`. O texto da norma: `orbita-fiscal:legislacao-tributaria-amapa`. A
  interpretação da SEFAZ em consulta: `orbita-fiscal:consultas-sefaz-ap`. A jurisprudência judicial: não há base do TJAP no Orbita; a
  federal da região é `orbita-fiscal:jurisprudencia-trf1`, e a tese vinculante, `orbita-fiscal:jurisprudencia-stj` e `orbita-fiscal:jurisprudencia-stf`.
