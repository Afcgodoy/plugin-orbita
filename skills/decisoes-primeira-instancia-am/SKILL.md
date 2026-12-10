---
name: decisoes-primeira-instancia-am
description: >-
  decisões de 1ª instância da SEFAZ-AM: 133.413 ementas publicadas no Diário Oficial Eletrônico da SEFAZ — 133.145
  decisões singulares da Auditoria Tributária e 268 acórdãos das Turmas de Julgamento —, com interessado, processo,
  AINF, julgador, desfecho e a marca do recurso de ofício. Use SEMPRE que perguntarem como a 1ª instância do Amazonas
  decide uma impugnação de AINF ou um pedido de restituição de ICMS, IPVA ou ITCMD (decadência, prescrição, nulidade,
  revelia, multa), pedirem decisão da Auditoria Tributária ou de Turma de Julgamento, ou citarem o número dela
  (1158/2021-AT, 000.042/2026-3ªT), o processo ou o AINF. Responda A PARTIR DESTA BASE, citando número, data e
  julgador.
---

# Decisões de 1ª instância da SEFAZ-AM

Base com as **decisões de 1ª instância do contencioso tributário do Amazonas**, como o DOE-SEFAZ as publica (**só a
ementa**): 133.413 documentos — 133.145 decisões singulares da Auditoria Tributária (`Decisão 1158/2021-AT`) e 268
acórdãos das Turmas de Julgamento (08/2026 a 11/2026, `Acórdão 000.042/2026-3ªT`). Por ano: 2013 (216), 2014 (1.214),
2015 (52.869), 2016 (15.534), 2017 (3.243), 2018 (1.976), 2019 (9.111), 2020 (17.642), 2021 (3.516), 2022 (857), 2023
(1.488), 2024 (21.392), 2025 (1.512), 2026 (2.842). A base é atualizada no servidor do Orbita. Responda **a partir desta
base**, citando o número, a data e o julgador.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_am`, `obter_am` e `cobertura_am`, sempre com
`base="primam"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AM**: o Diário Oficial Eletrônico da SEFAZ (DOE-SEFAZ/AM, online.sefaz.am.gov.br/doe), que publica
nos editais da Auditoria Tributária as ementas das decisões de 1ª instância; cada ficha traz o link do PDF da edição
(`url`) e o número dela (`edicao`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_am(base="primam", texto="decadencia icms")` |
| Os acórdãos das Turmas, os mais novos primeiro | `pesquisar_am(base="primam", tipo="Acórdão de Turma", ordem="recente")` |
| Pelo tributo e o desfecho | `pesquisar_am(base="primam", texto="prescricao", tributo="IPVA", lancamento="improcedente")` |
| Um processo (e o recurso no CRF) | `pesquisar_am(base="primam", processo="01.01.014101.075002/1952")` |
| Um interessado | `pesquisar_am(base="primam", parte="Mercantil Nova Era", ordem="recente")` |
| Uma decisão pelo número | `obter_am(base="primam", documento="Decisão 1158/2021-AT")` (ou `"1158/2021"`) |
| Todas as decisões de um processo ou AINF, nas duas instâncias | `obter_am(base="primam", documento="01.01.014101.046374/2017-57")` |
| O que a base cobre | `cobertura_am(base="primam")` |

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
seguintes: para ver um deles, aumente `max` ou chame `obter_am`.

Cada resultado traz o `titulo`, o `identificador`, a ementa, o texto onde casou e o link (`url`); `max` muda o número de
resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm; `um_por_processo=true` deixa só a mais
recente de cada processo. `obter_am` aceita o identificador escrito de outro jeito (sem os zeros, sem a sigla): o
servidor acha a ficha.

Filtros desta base: `tipo` (`Decisão singular`, `Acórdão de Turma`), `orgao` (`Auditoria Tributária (julgador
singular)`, `Auditoria Tributária (Turmas de Julgamento)`), `relator` (o julgador ou o relator da Turma), `lancamento`
(procedente (91.860), improcedente (26.339), nulo (7.211), restituição deferida (3.140), restituição indeferida
(2.032), procedente em parte (1.995), restituição deferida em parte (155)), `tributo` (IPVA (108.455), ICMS (18.188),
ITCMD (3.059), FTI (50)), `auto` (o AINF como a ficha o escreve), `processo`, `parte` (o interessado), `assunto` (o
rótulo do edital: `Restituição`) e `numero` (recomeça a cada ano: junte `ano`). `lancamento`, `auto` e `numero`
comparam o valor inteiro; os outros aceitam trecho. `ano` recorta pela data (a da publicação do edital, nas decisões
singulares). A ficha traz também `recurso_oficio` (1 = a decisão contrária à Fazenda, que sobe ao CRF: 1.200 decisões)
e a edição do diário (`edicao`).

## Como ler

- **É só a ementa.** O DOE-SEFAZ publica, nos editais da Auditoria Tributária, o interessado, o processo, o AINF, o
  número, a ementa e o julgador (art. 281-D, § 2º, da LC 19/1997); o voto não é publicado. O **desfecho**
  (`lancamento`) é lido da ementa ("AINF IMPROCEDENTE"): confira no PDF da edição (`url`) quando for decisivo.
- **A data da decisão singular é a da publicação do edital**: a decisão publicada não traz a do julgamento (a ficha
  avisa). Nos acórdãos de Turma, a data é a do julgamento.
- **Os editais-lista** (o 005/2015-AT, 51 mil decisões de IPVA, e o 0003/2016-AT) **não publicam a ementa**: o desfecho
  e o tributo vêm do preâmbulo do edital (a ficha avisa). No pedido de restituição o desfecho é "restituição
  deferida/indeferida".
- **Em 2024 vieram 20.360 decisões de IPVA**, quase todas em massa e com a mesma ementa (avocação pelo chefe da
  Auditoria e prescrição, Parecer 01/2018-PGE): para outro tema, junte palavras ou use `sem=["prescricao"]`.
- **Não vincula o CRF nem o Judiciário.** A decisão contrária à Fazenda sobe por recurso de ofício e a do contribuinte
  vencido por recurso voluntário ao CRF (`orbita-fiscal:acordaos-crf-am`): **procure o mesmo processo lá**
  (`pesquisar_am(base="crfam", processo=...)`).

## Limites

- **Só o que o DOE-SEFAZ publicou** (as edições do diário lidas, de 2013 em diante): a ausência de resultado não prova
  que a decisão não existe.
- **LGPD:** as decisões de IPVA trazem nomes de pessoas físicas. Pseudonimize em texto que circule fora do escritório.

## Skills vizinhas

- O recurso do mesmo processo ao CRF: `orbita-fiscal:acordaos-crf-am`. O texto da norma: `orbita-fiscal:legislacao-tributaria-amazonas`. A
  interpretação da SEFAZ em consulta: `orbita-fiscal:consultas-sefaz-am`.
