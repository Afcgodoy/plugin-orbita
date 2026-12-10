---
name: acordaos-crf-rn
description: >-
  acórdãos do CRF do Rio Grande do Norte (Conselho de Recursos Fiscais, SEFAZ-RN), o contencioso administrativo
  tributário potiguar: 2.442 acórdãos de 2010 a 2026 e as 10 súmulas do CRF, com número, PAT, recurso, partes, relator,
  sessão e desfecho. Use SEMPRE que perguntarem como o CRF do RN decide um tema de ICMS, pedirem acórdão, ementa, súmula
  ou precedente do Conselho, citarem número de acórdão (50/2024) ou de PAT, perguntarem sobre recurso voluntário ou de
  ofício, ou tratarem de levantamento de estoque, omissão de saídas, antecipação, decadência, nulidade ou multa no Rio
  Grande do Norte. Responda A PARTIR DESTA BASE, citando número, data e relator.
---

# Acórdãos do CRF do Rio Grande do Norte

Base com os **acórdãos do Conselho de Recursos Fiscais (CRF) do Rio Grande do Norte**: 2.442 acórdãos e as 10 súmulas
do CRF (tipo `Súmula`). Por recurso: Recurso Voluntário (1.286), Recurso de Ofício (699), Recurso Voluntário e de Ofício
(337), Embargos de Declaração (106), Consulta (7). Responda **a partir desta base**. Cite sempre o número
(`Acórdão 50/2024-CRF`), a data da sessão e o relator — é o que permite ao usuário localizar o original. A base é
atualizada no servidor do Orbita, que confere as pastas do site de documentos da SEFAZ-RN e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_rn`, `obter_rn` e `cobertura_rn`, sempre com
`base="crfrn"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-RN**: os PDFs da pasta PAT/Acórdãos do site de documentos (2011 a 2026) e as súmulas do CRF; cada
ficha traz o link do original (`url`).

**Quase todos os PDFs do PAT são digitalizados**: o texto veio por OCR (o campo `avisos` da ficha diz) e pode ter erro
de leitura em nomes, números e valores. Antes de citar um trecho literal, um valor ou um nome, confira no PDF original
(`url`).

## Como pesquisar

`pesquisar_rn(base="crfrn", texto="levantamento quantitativo estoque")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_rn(base="crfrn", texto="levantamento quantitativo estoque")` |
| Frase exata | `texto='"denuncia espontanea"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| As súmulas | `pesquisar_rn(base="crfrn", tipo="Súmula")` |
| Pelo recurso | `texto="nulidade", recurso="Recurso de Ofício"` |
| Pelo resultado do recurso | `texto="antecipacao", resultado="provido"` |
| Pelo resultado do lançamento | `texto="estoque", lancamento="improcedente"` |
| Um PAT (e a decisão da COJUP dele em `orbita-fiscal:decisoes-cojup-rn`) | `obter_rn(base="crfrn", documento="PAT 1720/2014")` ou `pesquisar_rn(base="crfrn", pat="1720/2014")` |
| Uma parte | `pesquisar_rn(base="crfrn", parte="Petrobras")` |
| Um relator | `texto="decadencia", relator="Derance"` |
| Um acórdão pelo número | `obter_rn(base="crfrn", documento="Acórdão 50/2024-CRF")` (ou `documento="50/2024"`) ou `pesquisar_rn(base="crfrn", numero="50", ano="2024")` |
| Uma súmula | `obter_rn(base="crfrn", documento="Súmula 07 do CRF")` (ou `documento="Súmula 7"`) |
| Os mais novos primeiro | `texto="antecipacao", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, filtros, última carga) | `cobertura_rn(base="crfrn")` |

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

Filtros desta base: `tipo` (`Acórdão`, `Súmula`), `recurso` (`Recurso Voluntário`, `Recurso de Ofício`, `Recurso
Voluntário e de Ofício`), `resultado` (`provido`, `parcialmente provido`, `não provido`, `não conhecido`, `anulada a
decisão recorrida`), `lancamento` (`procedente`, `parcialmente procedente`, `improcedente`, `nulo`), `tributo` (`ICMS`,
`IPVA`, `ITCD`), `pat` (o número do PAT, `1720/2014`), `processo`, `parte` (o recorrente ou o recorrido), `relator` e
`numero` (o número do acórdão, valor inteiro; a numeração recomeça a cada ano: junte `ano`). `resultado`, `lancamento`,
`pat`, `tipo` e `numero` comparam o valor inteiro; os outros aceitam trecho. `ano` recorta pelo ano da sessão.

A ficha traz **`resultado_recurso`**, **`lancamento`** e **`decisao_recorrida`** (mantida, reformada, anulada) — lidos
do "ACORDAM" e do fim da ementa: o que ficou do recurso, do auto e da decisão singular. É leitura de regra sobre texto
de OCR: confirme no texto quando for decisivo. Traz também o **PAT**, o **processo**, as **partes** e a **decisão** (o
parágrafo "Vistos, relatados... ACORDAM").

## A escala do contencioso potiguar

- **1ª instância** (a COJUP, o julgador fiscal): julga a impugnação e recorre de ofício da decisão contrária à Fazenda
  (`orbita-fiscal:decisoes-cojup-rn`).
- **CRF**: o **recurso voluntário** do contribuinte e o **recurso de ofício**. As **súmulas** orientam os julgamentos
  (decadência, prazo da ação fiscal...): procure-as antes (`tipo="Súmula"`).
- **O mesmo processo nas duas instâncias** pelo PAT: `obter_rn(base="crfrn", documento="PAT 1720/2014")` aqui e
  `obter_rn(base="cojuprn", documento="PAT 1720/2014")` lá. Não vincula o Judiciário.

## Cronologia: a data decide

1. **Informe a data da sessão** e a norma da época: o RICMS de 2022 (Decreto 31.825) substituiu o Decreto 13.640/1997,
   que os acórdãos citam para os fatos até 06/11/2022 — confira a redação da época em
   `orbita-fiscal:legislacao-tributaria-rio-grande-do-norte`.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **De alguns anos o site publica só a folha do acórdão** (ementa e decisão, sem relatório e voto).

## Limites

- **O texto é o PDF publicado pela SEFAZ-RN**, quase sempre digitalizado (OCR). Número, PAT, partes, relator, data e
  desfecho saem do próprio texto: com OCR ruim, podem faltar (a ficha diz o que não leu).
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado. Quatro PDFs estão vazios no
  site.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- A 1ª instância do mesmo PAT: `orbita-fiscal:decisoes-cojup-rn`. O texto da norma: `orbita-fiscal:legislacao-tributaria-rio-grande-do-norte`. A
  interpretação da SEFAZ em consulta: `orbita-fiscal:consultas-sefaz-rn`. A legislação federal: `orbita-fiscal:legislacao-federal-planalto`.
