---
name: decisoes-primeira-instancia-rr
description: >-
  decisões de 1ª instância do DPAF (Divisão de Procedimentos Administrativos Fiscais do Contencioso Administrativo Fiscal
  da SEFAZ-RR): 1.132 decisões de 2015 a 2026 sobre a impugnação de autos de infração, com número, processo, auto,
  autuado, autuante, ementa, resultado (procedente, procedente em parte, improcedente, nulo), recurso de ofício e
  julgador. Use SEMPRE que perguntarem como a 1ª instância da SEFAZ de Roraima julga um auto de infração de ICMS,
  pedirem decisão do DPAF ou do julgador singular, citarem número de decisão ("Decisão DPAF nº 105/2021") ou de auto, ou
  tratarem de impugnação, nota fiscal inidônea, mercadoria desacobertada, diferencial de alíquota, ICMS antecipado, GIM,
  nulidade ou multa em Roraima. Responda A PARTIR DESTA BASE, citando número, data e julgador.
---

# Decisões de 1ª instância do DPAF/RR

Base com as **decisões de 1ª instância do Contencioso Administrativo Fiscal da SEFAZ-RR** (os julgadores da DPAF):
1.132 decisões (2015 a 2026), atualizada no servidor do Orbita. Por resultado: procedente (777), procedente em parte
(156), improcedente (105), nulo (89), extinto (1); 352 com recurso de ofício. Responda **a partir desta base**. Cite
sempre o número (`Decisão DPAF nº 105/2021`), a data e o julgador.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_rr`, `obter_rr` e `cobertura_rr`, sempre com
`base="primrr"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-RR**: os PDFs das decisões de 1ª instância no acervo de downloads do site
(www.sefaz.rr.gov.br/downloads, a árvore `acervo-contencioso`, pastas "DECISÕES 1ª INSTÂNCIA", por ano, e "AUTO DE
INFRAÇÃO DPAF 1ª INSTANCIA"); cada ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_rr(base="primrr", texto="nota fiscal inidonea")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_rr(base="primrr", texto="nota fiscal inidonea")` |
| Frase exata | `texto='"diferencial de aliquota"'` |
| Excluir termo | `texto="nulidade", sem=["decadencia"]` |
| Um período | `texto="antecipado", ano="2021-2026"` |
| Pelo resultado | `pesquisar_rr(base="primrr", resultado="improcedente", ordem="recente")` |
| Um auto de infração (e o recurso dele em `orbita-fiscal:acordaos-crf-rr`) | `pesquisar_rr(base="primrr", auto="000642/2013")` |
| Um processo | `pesquisar_rr(base="primrr", processo="0024/2017")` |
| Uma parte (o autuado) | `pesquisar_rr(base="primrr", parte="Friller Brasil")` |
| Uma decisão pelo número | `obter_rr(base="primrr", documento="Decisão DPAF nº 105/2021")` (ou `"105/2021"`), ou `pesquisar_rr(base="primrr", numero="105", ano="2021")` |
| Todas as decisões de um auto ou processo | `obter_rr(base="primrr", documento="auto 642/2013")` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| O que a base cobre | `cobertura_rr(base="primrr")` |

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
seguintes: para ver um deles, aumente `max` ou chame `obter_rr`.

Cada resultado traz o `titulo`, o `identificador`, a ementa, o texto onde casou e o link (`url`); `max` muda o número de
resultados (padrão 10). `obter_rr` aceita o identificador escrito de outro jeito (sem os zeros, sem a sigla): o servidor
acha a ficha.

Filtros desta base: `resultado` (`procedente`, `procedente em parte`, `improcedente`, `nulo`), `auto` (o número do auto
de infração como a ficha o escreve, `000642/2013`, com os zeros), `processo`, `parte` (o autuado), `assunto` (o assunto
do cabeçalho, que só parte das decisões traz), `tributo` (`ICMS`, `Simples Nacional`), `tipo` e `numero` (o número da
decisão; recomeça a cada ano: junte `ano`). `resultado`, `auto` e `numero` comparam o valor inteiro; os outros aceitam
trecho. `ano` recorta pelo ano da decisão. A ficha traz também o **autuante**, o **julgador** e se houve **recurso de
ofício**.

**O resultado é lido da parte dispositiva** ("JULGO PROCEDENTE ..."): é leitura de regra sobre o texto, confirme no
texto quando for decisivo. Da decisão contrária à Fazenda (improcedente, procedente em parte, nulo) o julgador recorre
de ofício à Câmara de Julgamento do CRF.

## A escala do contencioso roraimense

- **1ª instância** (esta base): o julgador da DPAF (Divisão de Procedimentos Administrativos Fiscais) decide a
  **impugnação do auto de infração** (Lei 72/1994; Decreto 856-E/1994) e **recorre de ofício** da decisão contrária à
  Fazenda.
- **Câmara de Julgamento do CRF** (`orbita-fiscal:acordaos-crf-rr`): julga, por **Resolução**, o **recurso voluntário** do sujeito
  passivo, o **recurso de ofício** e, originariamente, o **pedido de restituição** de tributo (a maior parte das
  resoluções). Não vincula o Judiciário.
- **O mesmo auto de infração nas duas bases** (`auto="000642/2013"`): **procure a outra instância antes de citar**
  (`pesquisar_rr(base="crfrr", auto="000642/2013")`).

## Limites

- **O texto é o do PDF publicado pela SEFAZ-RR.** 242 decisões (sobretudo de 2019 a 2022) são PDFs digitalizados lidos
  por OCR: pode haver erro de leitura em nomes e números (a ficha avisa). Quando a assinatura não é legível, o julgador
  vem pela matrícula; 33 vêm sem julgador. 38 vêm sem data.
- **Só o que a SEFAZ publica** (2015 a 2026), e a ausência de resultado não prova ausência de julgado.
- **LGPD:** as decisões citam nomes de autuados (empresas e pessoas físicas). Pseudonimize pessoas físicas em texto que
  circule fora do escritório.

## Skills vizinhas

- O recurso no mesmo auto de infração: `orbita-fiscal:acordaos-crf-rr` (`auto=`). O texto da norma: `orbita-fiscal:legislacao-tributaria-roraima`.
