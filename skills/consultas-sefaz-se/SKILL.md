---
name: consultas-sefaz-se
description: >-
  consultas da SEFAZ-SE: 367 pareceres da Gerência de Orientação Tributária da Secretaria da Fazenda de Sergipe — 359
  Pareceres Consultivos (a resposta à consulta de um contribuinte) e 8 Pareceres Normativos —, a interpretação da
  Fazenda para casos concretos, com assunto, ementa, data, autor e texto integral. Use SEMPRE que perguntarem como a
  SEFAZ-SE interpreta a legislação do ICMS (crédito fiscal, substituição tributária, DIFAL, isenção, PSDI, regime
  especial, Simples Nacional...), pedirem parecer ou consulta da SEFAZ-SE ou citarem o número dele. Responda A PARTIR
  DESTA BASE, citando número, ano e data.
---

# Consultas da SEFAZ-SE

Base com os **pareceres da SEFAZ-SE em consulta**: 367 documentos da Gerência de Orientação Tributária — 359 Pareceres
Consultivos e 8 Pareceres Normativos. Por ano: 2012 (4), 2013 (56), 2014 (27), 2015 (17), 2016 (12), 2017 (40), 2018
(41), 2019 (40), 2020 (10), 2021 (12), 2022 (5), 2023 (2), 2024 (19), 2025 (64), 2026 (15). Responda **a partir desta
base**, citando o número e o ano (`Parecer Consultivo 14/2025`) e a data. A base é atualizada no servidor do Orbita, que
confere as bibliotecas do legislacaoonline da SEFAZ-SE e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_se`, `obter_se` e `cobertura_se`, sempre com
`base="consse"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-SE**: os PDFs da biblioteca Pareceres Tributários do legislacaoonline (as consultas guardadas por
assunto e os pareceres normativos); cada ficha traz o link do original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_se(base="consse", texto="diferencial aliquota")` |
| Os pareceres normativos | `pesquisar_se(base="consse", tipo="Parecer Normativo")` |
| Um assunto (a pasta do site) | `pesquisar_se(base="consse", assunto="Crédito fiscal", ordem="recente")` |
| Um pelo número | `obter_se(base="consse", documento="Parecer Consultivo 14/2025")` (ou `documento="14/2025"`) |
| Frase exata | `pesquisar_se(base="consse", texto='"energia eletrica"')` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, assuntos, última carga) | `cobertura_se(base="consse")` |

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

Filtros desta base: `tipo` (`Parecer Consultivo`, `Parecer Normativo`), `assunto` (a pasta do site, que o mesmo parecer
pode ter mais de uma; as maiores: Crédito fiscal (33), Substituição tributária (29), Outros assuntos não especificados
(18), Substituição tributária NCM (18), Isenção de ICMS (17), DIFAL-Consumidor final, não contribuinte do ICMS (15),
Simples nacional (15), Diferença de alíquota (13), Incidência (13), Outras obrigações acessórias (12), Regime especial
(12), Benefício fiscal (11)), `tributo` (`ICMS`, `ITCMD`, `IPVA`, `Simples Nacional`) e `numero` (valor inteiro; a
numeração recomeça a cada ano: junte `ano`). `ano` recorta pela data do parecer. A ficha traz também o **autor** (o
auditor que assina) e quem **homologou** o parecer.

## Como ler

- **O Parecer Consultivo é a interpretação da Fazenda para o caso do consulente** (a consulta do Decreto
  29.803/2014), sob a norma da época: confira o dispositivo em `orbita-fiscal:legislacao-tributaria-sergipe` antes de aplicar a outro
  caso. O **Parecer Normativo** orienta todos.
- **Não vincula o Conselho de Contribuintes nem o Judiciário.**

## Limites

- **Só o que a SEFAZ-SE publica** na biblioteca Pareceres Tributários: os pareceres de 2012 a 2026 (poucos de alguns
  anos), guardados por assunto; o mesmo parecer em dois assuntos vem uma vez, com os dois. A consulente vem sem nome no
  texto.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-sergipe`. Como o Conselho de Contribuintes decidiu o mesmo
  tema: `orbita-fiscal:acordaos-camaras-contrib-se` e `orbita-fiscal:acordaos-pleno-contrib-se`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
