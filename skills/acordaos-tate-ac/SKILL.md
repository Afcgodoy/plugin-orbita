---
name: acordaos-tate-ac
description: >-
  acórdãos do TATE/AC (Tribunal Administrativo de Tributos Estaduais do Acre, SEFAZ-AC) e do antigo CONCEA (Conselho de
  Contribuintes do Estado do Acre), a 2ª instância do contencioso administrativo tributário acreano: 1.260 acórdãos
  (CONCEA 2010–2021 (597), TATE 2024–2026 (663)), com número, órgão, processo, auto de infração, recurso, partes,
  relator, sessão, desfecho e votação. Use SEMPRE que perguntarem como o TATE ou o CONCEA decidem um tema de ICMS, IPVA
  ou ITCMD do Acre, pedirem acórdão, ementa ou precedente deles, citarem número de acórdão (266/2025), processo ou auto
  de infração, perguntarem sobre recurso voluntário, recurso de ofício, pedido de reconsideração ou recurso de revista,
  ou tratarem de antecipação, substituição tributária, Área de Livre Comércio, crédito fiscal, Simples Nacional,
  decadência, nulidade ou multa no Acre. Responda A PARTIR DESTA BASE, citando número, órgão, data e relator.
---

# Acórdãos do TATE/AC (e do antigo CONCEA)

Base com os **acórdãos de 2ª instância do contencioso administrativo tributário do Acre**: 1.260 acórdãos, atualizada
no servidor do Orbita. Por órgão: Conselho de Contribuintes do Estado do Acre (CONCEA) — 597 acórdãos de 2010 a 2021;
Tribunal Administrativo de Tributos Estaduais (TATE) — 663 acórdãos de 2024 a 2026. Por recurso: Recurso Voluntário
(1.185), Pedido de Reconsideração (25), Recurso de Ofício (22), Recurso de Revista (6), Embargos de Declaração (3),
Recurso Voluntário e Agravo (1). Responda **a partir desta base**. Cite sempre o número (`Acórdão 266/2025`), o órgão, a
data da sessão e o relator — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ac`, `obter_ac` e `cobertura_ac`, sempre com
`base="tateac"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AC**: os PDFs da aba "Acórdãos" da página do TATE no site da Secretaria da Fazenda
(sefaz.ac.gov.br), por ano; cada ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_ac(base="tateac", texto="substituicao tributaria")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ac(base="tateac", texto="substituicao tributaria")` |
| Frase exata | `texto='"area de livre comercio"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Um órgão | `texto="nulidade", orgao="TATE"` (ou `orgao="CONCEA"`) |
| Pelo recurso | `pesquisar_ac(base="tateac", recurso="Pedido de Reconsideração", ordem="recente")` |
| Pelo resultado do recurso | `texto="antecipacao", resultado="provido"` |
| Um processo (todos os acórdãos dele) | `pesquisar_ac(base="tateac", processo="2019/81/35865")` ou `obter_ac(base="tateac", documento="2019/81/35865")` |
| Um auto de infração | `pesquisar_ac(base="tateac", auto="9701")` (só os algarismos) ou `obter_ac(base="tateac", documento="auto 09.701/2017")` |
| Uma parte (a recorrente) | `pesquisar_ac(base="tateac", parte="Churrascaria Estrela")` |
| Um relator | `texto="decadencia", relator="Hilton"` |
| Um acórdão pelo número | `obter_ac(base="tateac", documento="Acórdão 266/2025")` (ou `"266/2025"`) ou `pesquisar_ac(base="tateac", numero="266", ano="2025")` |
| Os mais novos primeiro | `texto="antecipacao", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_ac(base="tateac")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e
a busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora da lista (a lista principal não é reordenada — leia o anexo como
complemento); `mais_recente` aponta o mais novo sobre o tema quando ele não está entre os mostrados. A `cauda` lista só
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_ac` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa`, o `texto`, os campos da ficha e o `url`;
`um_por_processo=true` deixa um acórdão por processo.

Filtros desta base: `orgao` (`TATE`, `CONCEA`), `recurso` (`Recurso Voluntário`, `Pedido de Reconsideração`, `Recurso de
Ofício`, `Recurso de Revista`, `Embargos de Declaração`), `resultado` (não provido (950), provido (102), não conhecido
(100), provido em parte (54), prejudicado (perda do objeto) (25)), `votacao` (`unanimidade`, `maioria`, `maioria (voto
de desempate do presidente)`), `tributo` (`ICMS`, `IPVA`, `ITCMD`, `Simples Nacional`), `processo`
(`"2019/81/35865"`), `auto` (só os algarismos, sem pontos, zeros à esquerda nem o ano: `03.623/2010` → `"3623"`; a
forma escrita com pontos e ano não acha nada no filtro — em `obter_ac`, `"auto 09.701/2017"` serve), `parte` (a
recorrente), `recorrido`, `relator`, `tipo` e `numero` (o número do acórdão). `resultado`, `votacao`, `processo`, `auto`
e `numero` comparam o valor inteiro; os outros aceitam trecho. `ano` recorta pelo ano da sessão. O lançamento por
Notificação Especial (sem auto de infração) deixa o auto vazio.

**A numeração recomeça a cada ano, e nos dois órgãos.** `Acórdão 33/2015` é do CONCEA e `Acórdão 33/2025`, do TATE:
junte o ano (`obter_ac(base="tateac", documento="33/2025")`, ou `numero="33", ano="2025"`). O número sozinho
(`documento="33"`) traz os de todos os anos e os dois órgãos, e a ficha de cada um diz o órgão (`orgao`). `obter_ac`
aceita também `"AC-2026-33"`, `"Acórdão 33/2015 do CONCEA"`, o processo (`"2019/81/35865"`, que liga o recurso
voluntário ao pedido de reconsideração), o auto (`"auto 09.701/2017"`) ou a decisão da DIAT (`"Decisão 826/2019"`).

**O desfecho é lido do texto** (o parágrafo "Vistos, relatados ... ACORDAM ..." e o fim da ementa): o recurso (provido,
provido em parte, não provido, não conhecido), a decisão de 1ª instância mantida ou reformada e a votação. É leitura de
regra sobre texto de OCR: confirme no texto quando for decisivo.

## A escala do contencioso acreano

- **1ª instância** (LC 413/2022, art. 60; antes, o Decreto 462/1987): o **Diretor de Administração Tributária** (DIAT)
  decide a impugnação do auto de infração e notificação fiscal. A decisão **não é publicada** (o site só traz os editais
  de intimação); a ficha guarda o número dela (`decisao_primeira_instancia`) quando o acórdão o cita.
- **2ª instância** (esta base): a decisão contrária à Fazenda sobe em **recurso de ofício**; a do contribuinte vencido,
  em **recurso voluntário**. Até 2021, o **CONCEA**; a Lei 4.184/2023 criou o **TATE**, com acórdãos de 2024 em diante.
- **Contra o acórdão**: no regime antigo, o **pedido de reconsideração** (Decreto 462/1987, art. 77); na LC 413/2022, o
  **recurso de revista** (art. 75), contra a decisão que diverge de outro acórdão. Os dois estão aqui. Não vincula o
  Judiciário.

## Limites

- **Quase todos os PDFs são digitalizados** e foram lidos por OCR (1.117 acórdãos): nomes, números e datas podem ter
  erro de leitura — confira no PDF (`url`).
- **O número, o ano, o processo e a parte vêm do nome do arquivo**; a ementa, o recurso, o desfecho, a votação, o
  relator, o presidente, a data da sessão, o auto de infração (373 fichas) e a decisão da DIAT são lidos do texto:
  confira no texto. 50 acórdãos vêm sem a data da sessão (o OCR não a leu): ficam fora do `ano` e da ordem por data, e a
  busca por palavra os alcança. 26 vêm sem ementa (7 PDFs de 2018 estão corrompidos no site e trazem só o que o nome do
  arquivo diz).
- **Só o que o site publica**: não há os acórdãos de 2011, 2022, 2023; a ausência de resultado não prova ausência de
  julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- O texto da norma (em vigor hoje e, com `historico=true` em `referencia_legislacao_ac`, a redação da época):
  `orbita-fiscal:legislacao-tributaria-acre`. O Judiciário acreano: `orbita-fiscal:jurisprudencia-tjac`; o federal: `orbita-fiscal:jurisprudencia-trf1`. Os
  convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
