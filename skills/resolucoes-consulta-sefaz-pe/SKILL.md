---
name: resolucoes-consulta-sefaz-pe
description: >-
  Resoluções de Consulta da SEFAZ-PE (Diretoria de Legislação e Orientação Tributárias, DLO): 382 resoluções e 194
  despachos de não acolhimento, 2022 a 2026 — a interpretação oficial da Fazenda de Pernambuco para casos concretos, com
  ementa, consulente, assuntos do índice do site, data e texto integral. Use SEMPRE que perguntarem como a SEFAZ-PE
  interpreta a legislação do ICMS (antecipação, substituição tributária, PRODEPE, isenção, crédito presumido,
  importação, combustíveis...), pedirem resolução de consulta ou citarem o número dela. Responda A PARTIR DESTA BASE,
  citando número, ano e data.
---

# Resoluções de Consulta da SEFAZ-PE

Base com as **Resoluções de Consulta da SEFAZ-PE** (DLO — Diretoria de Legislação e Orientação Tributárias): 382
resoluções e 194 despachos de não acolhimento. Por ano: 2022 (167), 2023 (125), 2024 (105), 2025 (95), 2026 (85). A
base é atualizada toda semana no servidor do Orbita: `cobertura_pe(base="conspe")` dá os números do dia. Responda **a
partir desta base**, citando o número e o ano (`Resolução de Consulta 36/2025`) e a data.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pe`, `obter_pe` e `cobertura_pe`, sempre com
`base="conspe"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-PE**: o PDF índice das Resoluções de Consulta (com o índice por assunto e a data de publicação no
DOE) e os PDFs de cada resolução e de cada despacho de não acolhimento da DLO (2022–2026); cada ficha traz o link do
original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pe(base="conspe", texto="substituicao tributaria")` |
| Pelo índice por assunto do site | `pesquisar_pe(base="conspe", assunto="PRODEPE", ordem="recente")` |
| Sem os despachos de não acolhimento | `pesquisar_pe(base="conspe", texto="importacao", especie="Resolução de Consulta")` |
| Uma resolução pelo número | `obter_pe(base="conspe", documento="Resolução de Consulta 36/2025")` ou `pesquisar_pe(base="conspe", numero="36", ano="2025")` |
| Frase exata | `pesquisar_pe(base="conspe", texto='"mva ajustada"')` |
| O que a base cobre | `cobertura_pe(base="conspe")` |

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
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: as resoluções
mais novas bem ranqueadas que ficaram de fora da lista (a lista principal não é reordenada — leia o anexo como
complemento); `mais_recente` aponta a mais nova sobre o tema quando ela não está entre as mostradas. A `cauda` lista só
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_pe` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa`, o `consulente`, os `assuntos` do índice, o `texto` integral
e o `url`; `max` muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm.

Filtros desta base: `especie` (`"Resolução de Consulta"`, `"Despacho"`), `tributo` (`"ICMS"`, `"ITCMD"`), `assunto` (o
tema do índice por assunto do site: `"PRODEPE"`, `"Importação"`, `"Combustíveis"`, `"Antecipação tributária ..."`;
trecho) e `numero` (valor inteiro; a numeração recomeça a cada ano e a dos despachos corre à parte — o mesmo número pode
trazer uma resolução e um despacho: junte `ano` e, se preciso, `especie`). `ano` recorta pela data da resolução.

## Como ler

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época (a consulta é regida pela Lei
  10.654/1991; os despachos citam os arts. 57 e 60): confira o dispositivo em `orbita-fiscal:legislacao-tributaria-pernambuco` antes de
  aplicar a outro caso.
- **O despacho de não acolhimento não responde à dúvida**: diz por que a consulta não foi conhecida (sem os dispositivos
  a interpretar, sem dúvida razoável, matéria já tratada).
- **Até 2021 as consultas eram respondidas pelo Pleno do TATE**: estão em `orbita-fiscal:acordaos-tate-pe`, com `recurso="Consulta"`.
- **Não vincula o TATE nem o Judiciário.**

## Limites

- **Só o que a SEFAZ-PE publicou** no índice das Resoluções de Consulta (2022 a 2026). A data da ficha é a da assinatura
  da resolução; `publicado_em`, a do DOE.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-pernambuco`. Como o TATE decidiu o mesmo tema (e as consultas
  respondidas pelo Pleno até 2021): `orbita-fiscal:acordaos-tate-pe`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
