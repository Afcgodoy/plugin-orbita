---
name: acordaos-camaras-contrib-se
description: >-
  acórdãos das Câmaras de Recursos Fiscais do CONTRIB/SE (Conselho de Contribuintes do Estado de Sergipe, SEFAZ-SE), a
  2ª instância do contencioso administrativo tributário sergipano: 8.736 acórdãos de 2012 a 2026 da Primeira, Segunda e
  Terceira Câmara, com número, auto de infração, recurso, partes, relator, sessão, desfecho e votação. Use SEMPRE que
  perguntarem como o Conselho de Contribuintes de Sergipe decide um tema de ICMS, ITCMD ou IPVA, pedirem acórdão, ementa
  ou precedente das Câmaras, citarem número de acórdão (202410288) ou de auto de infração, perguntarem sobre reexame
  necessário ou recurso voluntário, ou tratarem de crédito fiscal, PSDI, antecipação, substituição tributária, nota
  fiscal inidônea, decadência, nulidade ou multa em Sergipe. Responda A PARTIR DESTA BASE, citando número, data e
  relator.
---

# Acórdãos das Câmaras do CONTRIB/SE

Base com os **acórdãos das Câmaras de Recursos Fiscais do Conselho de Contribuintes do Estado de Sergipe
(CONTRIB/SE)**: 8.736 acórdãos. Por Câmara: Primeira Câmara de Recursos Fiscais (4.403), Segunda Câmara de Recursos
Fiscais (4.073), Terceira Câmara de Recursos Fiscais (260). Por recurso: Reexame Necessário (6.826), Recurso Voluntário
(1.886), Reexame Necessário e Recurso Voluntário (22). Responda **a partir desta base**. Cite sempre o número
(`Acórdão 202410288`), a data da sessão e o relator — é o que permite ao usuário localizar o original. A base é
atualizada no servidor do Orbita, que confere as bibliotecas do legislacaoonline da SEFAZ-SE e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_se`, `obter_se` e `cobertura_se`, sempre com
`base="camse"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-SE**: os PDFs da biblioteca do Conselho de Contribuinte do legislacaoonline (Primeira, Segunda e
Terceira Câmara, por ano e mês); cada ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_se(base="camse", texto="credito presumido")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_se(base="camse", texto="credito presumido")` |
| Frase exata | `texto='"nota fiscal inidonea"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| Pela Câmara | `texto="PSDI", orgao="Terceira Câmara"` |
| Pelo recurso | `texto="nulidade", recurso="Recurso Voluntário"` |
| Pelo resultado do recurso | `texto="antecipacao", resultado="provido"` |
| Pelo resultado do lançamento | `texto="estoque", lancamento="improcedente"` |
| Pela votação | `texto="decadencia", votacao="maioria"` |
| Um auto de infração (e o recurso dele em `orbita-fiscal:acordaos-pleno-contrib-se`) | `obter_se(base="camse", documento="auto 201713879")` ou `pesquisar_se(base="camse", auto="201713879")` |
| Uma parte (a recorrida) | `pesquisar_se(base="camse", parte="Raia Drogasil")` |
| Um relator | `texto="decadencia", relator="Marta Eugenia"` |
| Um acórdão pelo número | `obter_se(base="camse", documento="Acórdão 202410288")` (ou `documento="202410288"`) ou `pesquisar_se(base="camse", numero="202410288")` |
| Os mais novos primeiro | `texto="antecipacao", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, filtros, última carga) | `cobertura_se(base="camse")` |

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
seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_se` com o identificador.

Cada resultado traz o título, a ementa, o texto e o link; `max` muda o número de resultados (até 500) e `sem` exclui os
documentos que têm a palavra.

Filtros desta base: `orgao` (`Primeira Câmara`, `Segunda Câmara`, `Terceira Câmara`), `recurso` (`Reexame Necessário`,
`Recurso Voluntário`), `resultado` (`provido`, `provido em parte`, `não provido`, `não conhecido`, `decisão recorrida
anulada`), `lancamento` (`procedente`, `procedente em parte`, `improcedente`, `nulo`), `votacao` (`unanimidade`,
`maioria`, `maioria (voto de desempate do presidente)`), `tributo` (`ICMS`, `ITCMD`, `IPVA`, `Simples Nacional`), `auto`
(o número do auto de infração, só os dígitos), `processo`, `parte` (a recorrida), `recorrente`, `relator` e `numero` (o
número do acórdão: o ano, a Câmara e a sequência, `202410288`). `resultado`, `lancamento`, `votacao`, `auto` e `numero`
comparam o valor inteiro; os outros aceitam trecho. `ano` recorta pelo ano da sessão.

**O desfecho é lido da certidão do julgamento** ("Certificamos que ... acordaram os membros ..."): o recurso (provido,
provido em parte, não provido, não conhecido), o lançamento (procedente, procedente em parte, improcedente, nulo), a
decisão recorrida (mantida, reformada) e a votação. É leitura de regra sobre o texto: confirme no texto quando for
decisivo. O relator é quem assina o voto. No **reexame necessário** a recorrente é a Fazenda e a recorrida, o
contribuinte; no **recurso voluntário**, o contrário: para achar uma empresa, tente `parte` e `recorrente`.

## A escala do contencioso sergipano

- **1ª instância** (o julgador singular da SEFAZ, Lei 7.651/2013): decide a defesa do auto de infração. A decisão **não
  é publicada**.
- **Câmaras de Recursos Fiscais** (esta base): o **reexame necessário** da decisão contrária à Fazenda e o **recurso
  voluntário** do contribuinte vencido.
- **Conselho Pleno** (`orbita-fiscal:acordaos-pleno-contrib-se`): o **recurso especial** e o **pedido de reconsideração** contra a
  decisão da Câmara. **Antes de citar, procure o mesmo auto lá** (`obter_se(base="plenose", documento="auto
  201713879")`). Não vincula o Judiciário.

## Limites

- **O texto é o PDF publicado pela SEFAZ-SE** (os PDFs têm texto): de 2016 em diante, a certidão do julgamento e o voto
  do relator; em 2014 e 2015, o acórdão numa peça só. 675 acórdãos vêm sem ementa no texto (a ficha avisa; a decisão e
  o voto estão no texto).
- **Só o que a SEFAZ publica** (2012 a 2026, com alguns acórdãos mais antigos), e a ausência de resultado não prova
  ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- O recurso especial ou o pedido de reconsideração do mesmo auto: `orbita-fiscal:acordaos-pleno-contrib-se`. O texto da norma:
  `orbita-fiscal:legislacao-tributaria-sergipe`. A interpretação da SEFAZ em consulta: `orbita-fiscal:consultas-sefaz-se`. A legislação federal:
  `orbita-fiscal:legislacao-federal-planalto`.
