---
name: decisoes-jupaf-ap
description: >-
  decisões da JUPAF/AP (Junta de Julgamento do Processo Administrativo Fiscal da SEFAZ-AP), a 1ª instância do
  contencioso administrativo tributário amapaense: 342 decisões de 2021 a 2026, com número, processo, auto de infração,
  autuado, relator, data do julgamento, ementa e o resultado da ação fiscal (procedente, parcialmente procedente,
  improcedente, nula). Use SEMPRE que perguntarem como a JUPAF decide a impugnação de um auto de infração de ICMS no
  Amapá, pedirem decisão de 1ª instância da SEFAZ-AP, citarem número de decisão (20/2021), de processo ou de auto, ou
  tratarem de intempestividade, nulidade do lançamento, substituição tributária, antecipação, DIFAL ou multa no Amapá.
  Responda A PARTIR DESTA BASE, citando número, data e relator.
---

# Decisões da JUPAF/AP

Base com as **decisões de 1ª instância da Junta de Julgamento do Processo Administrativo Fiscal (JUPAF) da SEFAZ-AP**:
342 decisões, atualizada no servidor do Orbita. Por ano: 2021 (80), 2022 (88), 2023 (56), 2024 (35), 2025 (60), 2026
(23). Pela ação fiscal: improcedente (132), procedente (101), parcialmente procedente (73), nula (36). Responda **a
partir desta base**. Cite sempre o número (`Decisão JUPAF 20/2021`), a data do julgamento e o relator.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ap`, `obter_ap` e `cobertura_ap`, sempre com
`base="jupafap"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AP**: os PDFs da pasta pública das decisões da JUPAF no SIGDOC (sigdoc.ap.gov.br, "Anos",
2021–2026, ligada pelo portal novo da SEFAZ, em Institucional > JUPAF > Decisões); cada ficha traz o link do original
(`url`).

## Como pesquisar

`pesquisar_ap(base="jupafap", texto="antecipacao")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ap(base="jupafap", texto="substituicao tributaria")` |
| Frase exata | `texto='"impugnacao intempestiva"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Pelo resultado da ação fiscal | `texto="antecipacao", resultado="improcedente"` |
| Um processo (e o acórdão do CERF em `orbita-fiscal:acordaos-cerf-ap`) | `pesquisar_ap(base="jupafap", processo="0174822019-5")` |
| Um auto de infração | `pesquisar_ap(base="jupafap", auto="0634/2019-99")` |
| Um autuado | `pesquisar_ap(base="jupafap", parte="Direcional Engenharia")` |
| Um relator | `texto="icms", relator="Maria Nilma"` |
| Uma decisão pelo número | `obter_ap(base="jupafap", documento="Decisão JUPAF 20/2021")` (ou `"20/2021"`) |
| Todos os documentos de um processo ou auto, nas duas instâncias | `obter_ap(base="jupafap", documento="auto 0634/2019-99")` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| O que a base cobre | `cobertura_ap(base="jupafap")` |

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
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: as decisões
mais novas bem ranqueadas que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento), e
`mais_recente` diz qual é a mais nova sobre o tema e se ela está na lista. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles, aumente `max` ou chame `obter_ap`.

Cada resultado traz o `titulo`, o `identificador`, a ementa, o texto onde casou e o link (`url`); `max` muda o número de
resultados (padrão 10). `obter_ap` aceita o identificador escrito de outro jeito (sem os zeros, sem a sigla): o
servidor acha a ficha.

Filtros desta base: `resultado` (a ação fiscal: `procedente`, `parcialmente procedente`, `improcedente`, `nula`; valor
inteiro), `tributo` (`ICMS`, `Simples Nacional`), `processo`, `auto`, `parte` (o autuado), `relator`, `orgao`, `tipo` e
`numero` (o número da decisão, valor inteiro; recomeça a cada ano: junte `ano`). Os outros aceitam trecho; `processo`
com 10 dígitos ou mais compara só os dígitos. `ano` recorta pela data do julgamento. A ficha traz também o presidente da
Junta.

**O resultado da ação fiscal é lido da decisão**, senão do fim da ementa: confirme no texto quando for decisivo. As
decisões com letra (`5-A/2021`) e o número repetido no ano trazem no identificador o nome do arquivo ou o autuado
(`Decisão JUPAF 45/2025 (TELEFONICA BRASIL S.A)`): `obter_ap(base="jupafap", documento="45/2025")` traz só a
primeira; para ver todas as do número, use `pesquisar_ap(base="jupafap", numero="45", ano="2025")`.

## A escala do contencioso amapaense

- **1ª instância — JUPAF** (Junta de Julgamento do Processo Administrativo Fiscal; Lei 400/1997, arts. 197 a 207):
  julga a impugnação do auto de infração ou da notificação de lançamento e declara a **ação fiscal** procedente,
  parcialmente procedente, improcedente ou nula (esta base, de 2021 em diante; antes a JUPAF não publicava).
- **2ª instância — CERF** (Conselho Estadual de Recursos Fiscais; arts. 208 a 220): julga o **recurso voluntário** do
  contribuinte (30 dias, art. 205) e o **recurso de ofício** da decisão contrária à Fazenda acima do valor de alçada
  (art. 206), às vezes em sessão plena ("DECISÃO: CERF-PLENO"), e também o recurso contra a resposta à consulta (art.
  234). O acórdão diz se a decisão da JUPAF foi mantida, reformada ou anulada (`orbita-fiscal:acordaos-cerf-ap`).
- **O mesmo processo liga as duas**: `processo` (os acórdãos do Diário Oficial, de 2023 em diante, escrevem o número
  sem o prefixo 28730: busque pelo núcleo, `"0174822019-5"`, que acha as duas formas) ou `auto` (o CERF escreve o auto
  curto, `0634/2019-99`; a JUPAF, inteiro, `10900000.11.00000634/2019-99`: busque pelo final). Não vincula o
  Judiciário.
- **Antes de citar a JUPAF, procure o acórdão do CERF no mesmo processo**
  (`pesquisar_ap(base="cerfap", processo=...)`): a decisão pode ter sido reformada.

## Limites

- **Decisões de 2021 a 2026** publicadas no SIGDOC (antes de 2021 a JUPAF não publica). O PDF traz o cabeçalho
  (processo, auto, autuado, relator, data), a ementa, a decisão e os participantes; às vezes o voto inteiro.
- **Só o que a SEFAZ-AP publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** as decisões citam nomes de autuados (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas físicas
  em texto que circule fora do escritório.

## Skills vizinhas

- O acórdão do CERF no mesmo processo: `orbita-fiscal:acordaos-cerf-ap`. O texto da norma: `orbita-fiscal:legislacao-tributaria-amapa`.
