---
name: pareceres-sefaz-ce
description: >-
  pareceres de consulta tributária da SEFAZ-CE (Secretaria da Fazenda do Ceará): 301 respostas da Célula de Consultoria
  e Normas (CECON) a consultas de contribuintes, os que a SEFAZ publicou no SefazLegis (2016 a 2026), com número, data,
  ementa, a consulta e a resposta. Use SEMPRE que perguntarem como a Fazenda do Ceará interpreta a legislação, qual a
  posição da SEFAZ-CE ou da CECON, pedirem parecer ou consulta tributária do Ceará, ou tratarem de ICMS, FDI,
  diferimento, substituição tributária, carga líquida, crédito, DIFAL, base de cálculo reduzida ou isenção no CE. A
  resposta vale para o caso concreto, sob a norma da época: confira a legislação vigente em
  legislacao-tributaria-ceara. Responda A PARTIR DESTA BASE, citando número e data do parecer.
---

# Pareceres da SEFAZ-CE

Base com os **pareceres de consulta tributária da SEFAZ-CE**: 301 respostas da Célula de Consultoria e Normas (CECON)
a consultas de contribuintes — ICMS (297), (não identificado) (2), FDI (1), FECOP (1). Por ano: 2016 (16), 2017 (11),
2018 (17), 2019 (15), 2020 (6), 2021 (9), 2022 (19), 2023 (58), 2024 (97), 2025 (39), 2026 (14). É a interpretação da
Fazenda do Ceará, em resposta à consulta de um contribuinte. Responda **a partir desta base**, citando o número do
parecer (`Parecer CECON 682/2023`) e a data. Os pareceres entram quando a busca no SefazLegis é refeita (o portal exige
verificação de captcha, e a atualização no servidor do Orbita não busca sozinha): o que está aqui é o que a SEFAZ
publicou até a última busca.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ce`, `obter_ce` e `cobertura_ce`, sempre com
`base="consce"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é o **SefazLegis** (sefazlegis.sefaz.ce.gov.br), o portal de legislação da SEFAZ-CE, que publica os pareceres
da Célula de Consultoria e Normas (CECON) com a consulente anonimizada; cada ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_ce(base="consce", texto="diferimento importacao")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ce(base="consce", texto="diferimento importacao")` |
| Frase exata | `texto='"carga liquida"'` |
| Excluir termo | `texto="credito", sem=["energia"]` |
| Um tributo | `texto="isencao", tributo="ICMS"` |
| Um período | `texto="difal", ano="2023-2026"` |
| Um parecer pelo número | `pesquisar_ce(base="consce", numero="682", ano="2023")` ou `obter_ce(base="consce", documento="Parecer CECON 682/2023")` |
| Os mais novos primeiro | `texto="fdi", ordem="recente"` |
| O que a base cobre (por ano, tributo) | `cobertura_ce(base="consce")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos
(e a busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua sozinha
para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que
casaram com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo
`busca_ampla` da resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a
lista se leria como casamento exato. Quando o recuo não entra, o campo `explicacao` diz por quê. `estrito=true`
desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais
novo sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os
documentos mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como
complemento), e `mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os
títulos dos resultados seguintes: para ver um deles, aumente `max` (padrão 10, até 500) ou chame `obter_ce` com o
identificador.

`obter_ce` traz um parecer pelo identificador **exato** da ficha (`Parecer CECON 682/2023`, sem zeros à esquerda e sem
"Nº"); na dúvida, procure com `numero` e `ano`.

Filtros desta base: `tributo` (ICMS, (não identificado), FDI, FECOP), `orgao` (CECON) e `numero` (o número do parecer,
valor inteiro). `ano` recorta pelo ano da data do parecer. O número se repete de um ano para outro: use `numero` com
`ano`, ou `obter_ce` com o identificador completo (com o ano).

Cada ficha traz a **ementa** (a que o SefazLegis publica), o texto inteiro do parecer e, no campo `resposta`, a
conclusão do parecer (a seção "DA CONCLUSÃO"; sem ela, as perguntas respondidas no fim ou o último parágrafo de
conclusão antes de "É o parecer"), além de `consulta` (o relato). São recortes automáticos: leia a resposta inteira
(no texto do parecer) antes de citar. A **data** é a do cabeçalho ("DATA:") ou do fecho do parecer; quando o parecer
não traz data (121), a ficha usa a da inclusão digital do documento ou a da publicação no SefazLegis e avisa (⚠).

## Onde este parecer pesa

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época. Os anteriores a 2020 (59) citam o
  RICMS antigo (Decreto 24.569/1997, substituído pelo Decreto 33.327/2019); os anteriores a 2024, a Lei 12.670/1996
  (sucedida pela Lei 18.665/2023). Confira o dispositivo em `orbita-fiscal:legislacao-tributaria-ceara` antes de aplicar e diga ao
  usuário a data do parecer. Entendimento novo da SEFAZ prevalece sobre o parecer antigo.
- **Não vincula o Judiciário nem o contencioso**: o CONAT pode decidir de outro modo (`orbita-fiscal:resolucoes-conat-ce`).

## Limites

- **Só os pareceres que a SEFAZ-CE publicou no SefazLegis**, com a consulente anonimizada ("XXX"): o que não foi
  publicado não está aqui, e a lista vem de buscas feitas no portal — pode faltar parecer.
- **Sem número**: 9 pareceres não trazem número no título nem no texto; a ficha os chama pelo código de autenticação do
  PDF (`Parecer CECON sem número (código 19C1383D)`), que se confere em www2.sefaz.ce.gov.br/ConsultaDoc/.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-ceara`. Como o contencioso decidiu o mesmo tema:
  `orbita-fiscal:resolucoes-conat-ce`. O Judiciário cearense: `orbita-fiscal:jurisprudencia-tjce`.
