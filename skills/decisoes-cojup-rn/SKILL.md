---
name: decisoes-cojup-rn
description: >-
  decisões de 1ª instância da COJUP do Rio Grande do Norte (Coordenadoria de Julgamento de Processos Fiscais,
  SEFAZ-RN): 3.050 decisões do julgador fiscal sobre impugnações de autos de infração, restituições de indébito e termos
  de exclusão e de indeferimento do Simples Nacional (2010 a 2016), com número, PAT, interessado, julgador, data e o
  resultado. Use SEMPRE que perguntarem como a 1ª instância potiguar decide um tema de ICMS ou ITCD, pedirem uma decisão
  da COJUP, citarem o número dela ou do PAT, ou quiserem o histórico de um auto antes do recurso ao CRF. Responda A
  PARTIR DESTA BASE, citando número, data e julgador.
---

# Decisões de 1ª instância da COJUP do Rio Grande do Norte

Base com as **decisões da Coordenadoria de Julgamento de Processos Fiscais (COJUP) da SEFAZ-RN**, a 1ª instância do
contencioso potiguar: 3.050 decisões do julgador fiscal. Por tipo: Impugnação (2.085, 2010–2015), Restituição de
Indébito (834, 2011–2016), TISN (112, 2013–2016), TESN (19, 2014). Responda **a partir desta base**. Cite o número
(`Decisão 216/2014-COJUP`), a data e o julgador. A base é atualizada no servidor do Orbita, que confere as pastas do
site de documentos da SEFAZ-RN e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_rn`, `obter_rn` e `cobertura_rn`, sempre com
`base="cojuprn"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-RN**: os PDFs da pasta PAT/Decisões COJUP do site de documentos (impugnações, restituições de
indébito, TESN e TISN); cada ficha traz o link do original (`url`).

**Quase todos os PDFs do PAT são digitalizados**: o texto veio por OCR (o campo `avisos` da ficha diz) e pode ter erro
de leitura em nomes, números e valores. Antes de citar um trecho literal, um valor ou um nome, confira no PDF original
(`url`). De 2016 a 2019 o site publica só a folha da ementa de cada decisão.

## Como pesquisar

`pesquisar_rn(base="cojuprn", texto="sintegra arquivo magnetico")`

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_rn(base="cojuprn", texto="antecipado falta recolhimento")` |
| Frase exata | `texto='"levantamento quantitativo"'` |
| Pelo tipo | `pesquisar_rn(base="cojuprn", tipo="Restituição de Indébito", ordem="recente")` |
| Pelo resultado | `texto="estoque", resultado="improcedente"` (restituição: `deferido`, `indeferido`, `deferido em parte`) |
| Um PAT (e o recurso dele em `orbita-fiscal:acordaos-crf-rn`) | `obter_rn(base="cojuprn", documento="PAT 377/2014")` ou `pesquisar_rn(base="cojuprn", pat="377/2014")` |
| Uma parte | `pesquisar_rn(base="cojuprn", parte="Lafarge")` |
| Um julgador | `texto="sintegra", relator="Isnard"` |
| Uma decisão pelo número | `obter_rn(base="cojuprn", documento="Decisão 216/2014-COJUP (Impugnação)")` ou `pesquisar_rn(base="cojuprn", numero="216", ano="2014")` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, filtros, última carga) | `cobertura_rn(base="cojuprn")` |

O número sozinho (`obter_rn(base="cojuprn", documento="216/2014")`) devolve **todas** as decisões com esse número —
a numeração é por tipo, e a mesma `216/2014` existe como Impugnação e como Restituição de Indébito. Confira o tipo no
título antes de citar.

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
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento), e
`mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_rn` com o identificador.

Cada resultado traz o título, a ementa, o texto e o link; `max` muda o número de resultados (até 500) e `sem` exclui os
documentos que têm a palavra.

Filtros desta base: `tipo` (`Impugnação`, `Restituição de Indébito`, `TESN`, `TISN`), `resultado` (`procedente`,
`parcialmente procedente`, `improcedente`, `nulo`; na restituição, `deferido`, `indeferido`, `deferido em parte`),
`lancamento` (o resultado, só nas impugnações), `tributo` (`ICMS`, `ITCD`, `Simples Nacional`), `pat` (o número do PAT,
`377/2014`), `processo` (o protocolo), `parte` (o autuado ou o requerente), `relator` (o julgador) e `numero` (valor
inteiro; a numeração recomeça a cada ano: junte `ano`). `tipo`, `resultado`, `lancamento`, `pat` e `numero` comparam o
valor inteiro. `ano` recorta pelo ano da decisão.

A ficha traz o **`resultado`** (lido do "JULGO ..." da parte dispositiva e do fim da ementa) e o **`recurso_oficio`**
(1 quando o julgador recorre de ofício ao CRF): confirme no texto quando for decisivo. Traz também o **PAT**, o
**processo**, o **interessado** e a **decisão** (a parte dispositiva).

## Onde a decisão se encaixa

- O julgador fiscal decide a **impugnação** do auto, o pedido de **restituição** e a impugnação aos termos de
  **exclusão (TESN)** e de **indeferimento (TISN)** do Simples Nacional; a decisão contrária à Fazenda sobe por **recurso
  de ofício** e a do contribuinte vencido por **recurso voluntário** ao CRF (`orbita-fiscal:acordaos-crf-rn`). **Antes de citar,
  procure o acórdão no mesmo PAT**: `obter_rn(base="crfrn", documento="PAT 1720/2014")` acha o Acórdão 50/2024-CRF do
  PAT cuja impugnação a COJUP julgou na Decisão 103/2015. Quando a resposta vem com `nao_encontrado`, a base não tem
  acórdão publicado daquele PAT — o que não prova que não houve recurso.
- **Não vincula o CRF nem o Judiciário.**

## Limites

- **O que a SEFAZ-RN publica**: impugnações de 2011 a 2019, restituições de 2012 a 2015, TESN de 2014 e TISN de 2013 a
  2015. As consultas decididas pela COJUP estão em `orbita-fiscal:consultas-sefaz-rn`.
- **LGPD:** as decisões citam contribuintes (empresas e pessoas físicas): pseudonimize pessoas físicas em texto que
  circule fora do escritório.

## Skills vizinhas

- O acórdão do CRF no mesmo PAT: `orbita-fiscal:acordaos-crf-rn`. O texto da norma: `orbita-fiscal:legislacao-tributaria-rio-grande-do-norte`.
