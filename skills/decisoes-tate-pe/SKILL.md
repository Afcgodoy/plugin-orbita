---
name: decisoes-tate-pe
description: >-
  decisões de 1ª instância do TATE de Pernambuco (julgadores singulares do Tribunal Administrativo Tributário, "Decisão
  JT"): 6.171 decisões sobre impugnações de autos de infração e notificações de débito — 5.027 com inteiro teor
  (2021–2024) e 1.144 pela ementa (2019–2020) —, com número, processo, auto, interessado, julgador, data e o resultado do
  lançamento. Use SEMPRE que perguntarem como a 1ª instância do TATE decide um tema de ICMS de Pernambuco, pedirem uma
  "Decisão JT", citarem o número dela ou do processo, ou quiserem o histórico de um auto antes do recurso. Responda A
  PARTIR DESTA BASE, citando número, data e julgador.
---

# Decisões de 1ª instância do TATE de Pernambuco

Base com as **decisões de 1ª instância do Tribunal Administrativo Tributário do Estado (TATE) de Pernambuco** — 6.171
decisões dos julgadores singulares ("Decisão JT"), que julgam a impugnação do auto de infração ou da notificação de
débito. A base é atualizada toda semana no servidor do Orbita (as bibliotecas do TATE no site da SEFAZ-PE):
`cobertura_pe(base="jtpe")` dá os números do dia. Responda **a partir desta base**. Cite o número (`Decisão JT
617/2023`), a data e o julgador.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pe`, `obter_pe` e `cobertura_pe`, sempre com
`base="jtpe"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-PE**: os PDFs da biblioteca "Decisões de Primeira Instância" do TATE (inteiro teor de 2021 a 2024)
e o ementário da 1ª instância (2019–2024); cada ficha traz o link do original (`url`).

**Duas fontes, marcadas no campo `fonte`:** `inteiro teor` (5.027, 2020 a 2024) e `ementário` (1.144, 2019 a 2020: só
a ementa e a decisão). 9 PDFs eram imagem e o texto veio por OCR (a ficha avisa).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_pe(base="jtpe", texto="credito indevido")` |
| Frase exata | `pesquisar_pe(base="jtpe", texto='"defesa intempestiva"')` |
| Pelo resultado do lançamento | `pesquisar_pe(base="jtpe", texto="antecipacao", lancamento="improcedente")` |
| Um processo (e o recurso dele em `orbita-fiscal:acordaos-tate-pe`) | `pesquisar_pe(base="jtpe", processo="00.417/22-0")` |
| Um auto de infração | `pesquisar_pe(base="jtpe", auto="2021.000001856001-10")` |
| Uma parte | `pesquisar_pe(base="jtpe", parte="Magazine Luiza")` |
| Um julgador | `pesquisar_pe(base="jtpe", texto="prodepe", relator="Gustavo Gesteira")` |
| Uma decisão pelo número | `obter_pe(base="jtpe", documento="Decisão JT 617/2023")` ou `pesquisar_pe(base="jtpe", numero="617", ano="2023")` |
| Só o inteiro teor | `pesquisar_pe(base="jtpe", texto="nulidade", fonte="inteiro teor")` |
| Os mais novos primeiro | `pesquisar_pe(base="jtpe", texto="decadencia", ordem="recente")` |
| O que a base cobre | `cobertura_pe(base="jtpe")` |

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
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: as decisões
mais novas bem ranqueadas que ficaram de fora da lista (a lista principal não é reordenada — leia o anexo como
complemento); `mais_recente` aponta a mais nova sobre o tema quando ela não está entre as mostradas. A `cauda` lista só
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_pe` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa`, o `texto` e o `url`; `max` muda o número de resultados
(padrão 10). `sem=["palavra"]` exclui os documentos que a têm.

Filtros desta base: `lancamento` (`"procedente"`, `"parcialmente procedente"`, `"improcedente"`, `"nulo"`), `fonte`
(`"inteiro teor"`, `"ementário"`), `processo` (o processo no TATE), `auto` (o número SF do auto ou da notificação),
`parte` (o interessado), `relator` (o julgador) e `numero` (valor inteiro; a numeração recomeça a cada ano: junte
`ano`). `lancamento`, `fonte` e `numero` comparam o valor inteiro. `ano` recorta pelo ano da decisão.

A ficha traz o **`lancamento`** (lido da ementa e do "DISPOSITIVO ... julgo o lançamento ..."): confirme no texto quando
for decisivo. Traz também o **processo**, o **auto** (`processo_sf`), o **interessado** (`sujeito_passivo`, `partes`),
o **valor** e o **dispositivo** (`decisao`); os `avisos` ⚠ dizem quando a ficha é só a ementa do ementário ou veio por
OCR.

## Onde a decisão se encaixa

- O julgador singular julga a **impugnação**; a decisão contrária à Fazenda sobe por **reexame necessário** e a do
  contribuinte vencido por **recurso ordinário** às Turmas Julgadoras (`orbita-fiscal:acordaos-tate-pe`). **Antes de citar, procure o
  acórdão no mesmo processo** (`pesquisar_pe` com `base="tatepe"` e `processo=`).
- **Não vincula as Turmas nem o Judiciário.**

## Limites

- **Inteiro teor de 2021 a 2024**; 2019–2020 só pela ementa; 2025 não está publicado.
- **LGPD:** as decisões citam contribuintes (empresas e pessoas físicas): pseudonimize pessoas físicas em texto que
  circule fora do escritório.

## Skills vizinhas

- O recurso do mesmo processo (Turmas, Pleno): `orbita-fiscal:acordaos-tate-pe`. O texto da norma: `orbita-fiscal:legislacao-tributaria-pernambuco`.
