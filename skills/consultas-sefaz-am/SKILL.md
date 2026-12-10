---
name: consultas-sefaz-am
description: >-
  consultas da SEFAZ-AM: 903 Soluções de Consulta publicadas no Diário Oficial Eletrônico da SEFAZ (2014 a 2026;
  respondidas pela Auditoria Tributária e, depois, pelo DETRI), a interpretação da Fazenda do Amazonas para casos
  concretos, com ementa, processo, data, autor e texto, e 857 perguntas e respostas do Plantão Fiscal, a orientação
  geral do site. Use SEMPRE que perguntarem como a SEFAZ-AM interpreta a legislação do ICMS (Zona Franca de Manaus,
  incentivos da Lei 2.826/2003, crédito estímulo, diferimento, substituição tributária, antecipação, DIFAL, isenção), do
  IPVA, do ITCMD ou das taxas, pedirem solução de consulta da SEFAZ-AM ou citarem o número dela. Responda A PARTIR DESTA
  BASE, citando número, ano e data.
---

# Consultas da SEFAZ-AM

Base com as **consultas da SEFAZ-AM**: 1.760 documentos — 903 Soluções de Consulta (2014 a 2026; por órgão: Auditoria
Tributária (891), Departamento de Tributação — DETRI (11), GSER (1)) e 857 perguntas do Plantão Fiscal (96 assuntos,
sem data). Por ano (as soluções): 2014 (321), 2015 (225), 2016 (31), 2017 (14), 2018 (17), 2019 (52), 2020 (21), 2021
(12), 2022 (88), 2023 (44), 2024 (36), 2025 (28), 2026 (14). A base é atualizada no servidor do Orbita. Responda **a
partir desta base**, citando o número e o ano (`Solução de Consulta 026/2023 – AT`) e a data.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_am`, `obter_am` e `cobertura_am`, sempre com
`base="consam"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AM**: as Soluções de Consulta publicadas no Diário Oficial Eletrônico da SEFAZ (DOE-SEFAZ/AM,
online.sefaz.am.gov.br/doe; o sistema de normas da SEFAZ não tem área de consultas) e as perguntas e respostas do
Plantão Fiscal (sistemas.sefaz.am.gov.br/get/PlantaoInternet); cada ficha traz o link do original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_am(base="consam", texto="credito estimulo")` |
| Só as soluções, as mais novas | `pesquisar_am(base="consam", texto="diferimento", tipo="Solução de Consulta", ordem="recente")` |
| O Plantão Fiscal de um assunto | `pesquisar_am(base="consam", tipo="Plantão Fiscal", assunto="substituicao")` |
| Uma solução pelo número | `obter_am(base="consam", documento="Solução de Consulta 026/2023 – AT")` (ou `"SC 26/2023"`) |
| O que a base cobre | `cobertura_am(base="consam")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase exata
(`texto='"zona franca"'`). Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`.
Singular e plural, masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e
`cartoes` dão listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e
a busca não combina uma frase entre aspas com outras palavras, nem traz número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento); a
`cauda` lista só os títulos dos resultados seguintes: para ver um deles, aumente `max` ou chame `obter_am`.

Cada resultado traz o `titulo`, o `identificador`, a ementa, o texto onde casou e o link (`url`); `max` muda o número de
resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_am` traz a consulta inteira e aceita o
identificador escrito de outro jeito (sem os zeros, sem a sigla): o servidor acha a ficha.

Filtros desta base: `tipo` (`Solução de Consulta`, `Plantão Fiscal`; valor inteiro), `orgao` (`Auditoria Tributária`,
`DETRI`, `Plantão Fiscal`), `assunto` (o assunto do Plantão Fiscal, como o site o escreve: `ICMS > CRÉDITO FISCAL`,
`INCENTIVOS FISCAIS > DIFERIMENTO`; trecho), `tributo` (ICMS (1.488), ITCMD (51), TAXA (41), IPVA (36), FTI (12)),
`processo` e `numero` (valor inteiro; a numeração recomeça a cada ano: junte `ano`). `ano` recorta pela data da
solução (as perguntas do Plantão Fiscal, sem data, ficam fora). A ficha traz também o **interessado**, o **autor** (o
auditor que assina), a data da publicação e, no Plantão Fiscal, a **resposta** e a **referência** ("Vide arts. 272 a
276 da LC 19/97").

## Como ler

- **A Solução de Consulta é a interpretação da Fazenda do Amazonas para o caso do consulente** (LC 19/1997, arts. 272 a
  276; RPTA, Decreto 4.564/1979, arts. 163 a 170), homologada pela Secretaria Executiva da Receita ou pela chefia do
  DETRI: respondeu-a a Auditoria Tributária até 2025 e o DETRI depois. Vale sob a norma da época: confira o dispositivo
  em `orbita-fiscal:legislacao-tributaria-amazonas` antes de aplicar a outro caso.
- **O Plantão Fiscal** é orientação geral da SEFAZ em perguntas e respostas, sem número, sem data e sem o efeito da
  consulta: use como pista, não como fundamento.
- **Não vincula o CRF nem o Judiciário.**

## Limites

- **Só o que o DOE-SEFAZ publicou e já foi lido** (o sistema de normas da SEFAZ não tem área de consultas): a coleta das
  edições antigas do diário continua, e a base cresce com as cargas. 527 soluções vêm **só com a ementa** (em 2014 e
  2015, a consulta respondida no edital da Auditoria; a ficha avisa) e, nelas, a data é a da publicação.
- **O Plantão Fiscal** é o do site: o mesmo par em dois assuntos fica uma vez, no assunto mais específico.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-amazonas`. Como o contencioso decidiu o mesmo tema:
  `orbita-fiscal:acordaos-crf-am` e `orbita-fiscal:decisoes-primeira-instancia-am`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
