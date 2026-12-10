---
name: normas-receita-federal
description: >-
  normas da Receita Federal (portal de normas da RFB): 99.313 atos de 1969 a 2026 — instruções normativas, portarias,
  atos declaratórios executivos, interpretativos e normativos, pareceres normativos, resoluções do CGSN, notas,
  despachos —, com o texto EM VIGOR (multivigente, com as notas de alteração), a situação (vigente, revogado) e o link
  do portal; e 13.908 artigos das 363 normas grandes em vigor, um por resultado, com as normas inteiras e a redação
  superada. Use SEMPRE que perguntarem sobre uma IN, portaria, ADE, ADI ou parecer normativo da RFB, o que a Receita
  exige (obrigação acessória, prazo, leiaute, código de receita, habilitação, regime especial, despacho aduaneiro), a
  redação de um artigo de IN, ou citarem ato da RFB pelo número. Responda A PARTIR DESTA BASE, citando espécie,
  número, data e artigo.
---

# Normas da Receita Federal

Base com os **atos do portal de normas da Receita Federal**: 113.221 registros — 99.313 atos e
13.908 artigos das normas grandes em vigor. Responda perguntas sobre o tema **a partir desta base**, citando a
espécie, o número, a data e o artigo (`IN RFB nº 1700/2017, art. 30-D`), e **não** de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_normas_rfb`, `obter_norma_rfb`, `referencia_normas_rfb`
e `cobertura_normas_rfb`), numa base própria, separada das outras. A base é atualizada toda noite no servidor do
Orbita (a listagem do portal, o texto dos atos novos e a revisão do texto dos antigos). Se as ferramentas não
estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita
› Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é o **portal de normas da Receita Federal** (normas.receita.fazenda.gov.br) — a listagem de todos os tipos de
ato e o texto de cada um (a versão multivigente, com as notas de alteração; a original, nos atos antigos que o portal só
tem assim); cada ficha traz o link do ato no portal (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Atos | Ato Declaratório Executivo (77.134), Portaria (11.223), Instrução Normativa (5.726), Ato Declaratório (2.682), Resolução (405), Portaria Conjunta (371), Ato Declaratório Normativo (366), Parecer Normativo (349), Ato Declaratório Interpretativo (301), Decisão (144), Ato Declaratório Executivo Conjunto (127), Despacho (77), Parecer (72), Instrução Normativa Conjunta (51) e outras (285) | `pesquisar_normas_rfb` (com `tipo="ato"`, `especie`, `orgao`, `situacao`) e `obter_norma_rfb` | A pergunta é sobre um ato: o que uma IN, um ADE ou uma portaria estabelece |
| Normas grandes, artigo por artigo | as 363 normas em vigor com texto longo (IN RFB 1700/2017, IN RFB 2121/2022, IN RFB 2055/2021...) — um artigo por resultado na busca; a norma inteira em `referencia_normas_rfb` | `pesquisar_normas_rfb` (com `tipo="dispositivo"`, `norma`) e `referencia_normas_rfb` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, um prazo, uma exigência |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_normas_rfb(texto='"lucro presumido" percentual')` |
| Só os artigos da IN RFB 1700/2017 | `pesquisar_normas_rfb(texto="aliquota csll", tipo="dispositivo", norma="1700/2017")` |
| Um ato pelo número (a forma livre serve) | `obter_norma_rfb(ato="IN 1700/2017")` |
| Um artigo de norma grande | `obter_norma_rfb(ato="IN RFB 1700/2017 art. 30-D")` |
| Códigos de receita mais novos da Codac | `pesquisar_normas_rfb(texto="codigo de receita", especie="Ato Declaratório Executivo", orgao="Codac", ordem="recente")` |
| Só atos em vigor | `pesquisar_normas_rfb(texto="dctfweb prazo", situacao="vigente")` |
| Uma IN pelo número | `pesquisar_normas_rfb(especie="Instrução Normativa", numero="2345")` |
| Um artigo, com as notas de alteração | `referencia_normas_rfb(nome="1700-2017", artigo="30-D")` |
| As passagens de uma norma grande com um termo | `referencia_normas_rfb(nome="2121-2022", trecho="credito presumido")` |
| Com a redação superada, marcada | `referencia_normas_rfb(nome="1700-2017", trecho="aliquota", historico=true)` |
| A lista das normas grandes | `referencia_normas_rfb()` |
| O que a base cobre | `cobertura_normas_rfb()` |

**Termos e frases:** em `texto`, palavras soltas são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três
documentos (e a busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua
sozinha para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação;
os que casaram com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo
`busca_ampla` da resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a
lista se leria como casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base);
`amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada); `mais_recente` diz qual é o mais
novo e onde está; a `cauda` lista só os títulos dos resultados seguintes (para ver um deles, aumente `max` ou abra-o
com `obter_norma_rfb`).

O `texto` de cada resultado é a **passagem que casou** com a busca, não o começo do documento; `obter_norma_rfb` traz
o ato inteiro, e `max` muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm.
`obter_norma_rfb` aceita o identificador da ficha (`IN RFB nº 1700/2017`, `ADE Codac nº 12/2026`) e também a forma
livre (`IN 1700/2017`, `Instrução Normativa SRF nº 247, de 2002`, `IN 1700/2017 art. 30-D`): o servidor acha o ato
pelo número e pelo ano, e o `identificador` da resposta é a forma da ficha — cite essa.

Filtros desta base: `especie` (Instrução Normativa, Portaria, Ato Declaratório Executivo, Ato Declaratório
Interpretativo, Ato Declaratório Normativo, Ato Declaratório, Parecer Normativo, Resolução, Portaria Conjunta, Nota,
Despacho...), `orgao` (RFB, SRF, Cosit, Codac, Cofis, Coana, Cotec, CGSN, MF, e as unidades: `DRF/SPO`, `ALF/SSZ`,
`SRRF08`...), `situacao` (`vigente`, `revogado`, `ineficaz`, `exaurido`, `não vigente`), `tipo` (`ato` ou
`dispositivo`), `norma` (o ato do artigo: `1700/2017`, `IN RFB nº 2121/2022`) e `numero` (o número do ato, valor
inteiro). Todos aceitam trecho. `ano` recorta pela data do ato (`"2025"` ou `"2020-2026"`).

## Situação: a vigência que o portal marca

Atos: vigente (86.418), revogado (11.112), não vigente (860), sem efeito (515), anulado (241), efeitos cessados (71), insubsistente (43), suspenso (26), revigorado (23), ineficaz (4). A `situacao` vem em cada ficha, e o texto traz a nota do portal ("Revogado(a) pelo(a) Instrução Normativa RFB nº ...").
**Não cite ato revogado como vigente**: vá ao ato que o revogou. Dentro de uma norma em vigor, o **artigo revogado**
aparece no lugar dele como `Art. 30. (Revogado) [Revogado(a) pelo(a) ...]`, e cada trecho alterado leva a nota
(`[Redação dada pelo(a) ...]`, `[Incluído(a) pelo(a) ...]`), que diz por qual ato e desde quando.

## O texto em vigor e a redação superada

O portal publica o texto **multivigente**: a redação em vigor com as notas de alteração. A busca, a ficha e
`referencia_normas_rfb` mostram esse texto; `referencia_normas_rfb(..., historico=true)` mostra a norma com a redação
superada entre `[REDAÇÃO SUPERADA: ...]` — o caminho para a regra numa data passada (fato gerador antigo, autuação de
anos atrás). Atos antigos que o portal só tem no texto **original** (sem a versão multivigente) — hoje nenhum — são
marcados na ficha (`visao: original`) e a revogação, quando houve, vem na nota do portal; alterações parciais
posteriores podem não estar no texto.

## As normas grandes

As normas em vigor com texto longo vêm **um artigo por resultado** (`IN RFB nº 1700/2017, art. 30-D`), com o caminho
na norma (Livro > Título > Capítulo) em `localizacao`; o registro do ato fica com a ementa, o preâmbulo e os anexos. As
maiores:

| Nome (para `referencia_normas_rfb`) | Norma | Caracteres |
|---|---|---|
| `IN-RFB-2121-2022` | IN RFB nº 2121/2022 | 1.065.930 |
| `Resolucao-CGSN-140-2018` | Resolução CGSN nº 140/2018 | 887.502 |
| `IN-RFB-1700-2017` | IN RFB nº 1700/2017 | 853.615 |
| `IN-RFB-2110-2022` | IN RFB nº 2110/2022 | 677.798 |
| `Portaria-ME-284-2020` | Portaria ME nº 284/2020 | 667.264 |
| `IN-RFB-2090-2022` | IN RFB nº 2090/2022 | 548.192 |
| `IN-SRF-680-2006` | IN SRF nº 680/2006 | 502.541 |
| `ADE-Cofis-13-2006` | ADE Cofis nº 13/2006 | 372.095 |
| `IN-RFB-2228-2024` | IN RFB nº 2228/2024 | 339.638 |
| `IN-RFB-1781-2017` | IN RFB nº 1781/2017 | 281.158 |
| `IN-SRF-256-2002` | IN SRF nº 256/2002 | 260.204 |
| `IN-RFB-2119-2022` | IN RFB nº 2119/2022 | 243.664 |

`referencia_normas_rfb()` sem nome lista as 363; parte do nome serve (`nome="1700-2017"`). `artigo` aceita
`30`, `30-D`, `art. 2º`; `trecho` devolve as passagens com o termo (`contexto` e `max_trechos` ajustam o tamanho e a
quantidade); sem os dois vem o texto inteiro — grande: prefira `artigo` ou `trecho`. Para a redação superada, combine
`historico=true` com `trecho` (com `artigo` de dispositivo revogado a resposta pode vir sem o texto: aí busque por
`trecho`). A ementa de cada artigo é o começo dele; a norma de onde veio está no identificador e no filtro `norma`. O
`mais_recente` não serve para artigos (todos têm a data da norma): ignore-o com `tipo="dispositivo"`.

## Hierarquia

- **A lei e o decreto antes da norma da RFB.** A instrução normativa e a portaria regulamentam e **não podem contrariar
  a lei** (`orbita-fiscal:legislacao-federal-planalto`); diante de conflito, cite a lei e aponte a divergência.
- **Ato Declaratório Interpretativo (ADI) e Parecer Normativo** vinculam a administração tributária (os auditores e a
  própria RFB), não o contribuinte nem o Judiciário. A **Solução de Consulta** está em outra base
  (`orbita-fiscal:solucoes-consulta-rfb`).
- **Ato Declaratório Executivo (ADE)** é ato de execução: o da Codac fixa códigos de receita; o da Cosit e da Cofis,
  leiautes, prazos e programas; o de DRF, alfândega ou superintendência é, quase sempre, **ato individual** (habilitação,
  registro especial, exclusão, credenciamento) — vale para a empresa nomeada, não para terceiros.

## Limites

- **A situação é a que o portal marca**: ato revogado tacitamente (sem nota no portal) pode aparecer como vigente.
  Confira os atos posteriores sobre o mesmo tema (`ordem="recente"`).
- **Anexo em imagem não tem texto**; os anexos em PDF, HTML e DOC entram no texto do ato.
- **Só o que o portal publica** (a RFB não publica no portal todos os atos internos); a ausência de resultado não prova
  ausência de norma.

## Skills vizinhas

- As **Soluções de Consulta**, as SCI e as SD (a interpretação da RFB para o caso do consulente): `orbita-fiscal:solucoes-consulta-rfb`. As leis e os decretos federais que as normas regulamentam: `orbita-fiscal:legislacao-federal-planalto`. O CARF: `orbita-fiscal:jurisprudencia-carf`. A jurisprudência: `orbita-fiscal:jurisprudencia-stj`, `orbita-fiscal:jurisprudencia-stf` e as dos TRFs.
