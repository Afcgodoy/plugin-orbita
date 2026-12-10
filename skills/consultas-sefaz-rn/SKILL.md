---
name: consultas-sefaz-rn
description: >-
  consultas da SEFAZ-RN: 252 respostas da Fazenda do Rio Grande do Norte a consultas de contribuintes — 194 decisões da
  COJUP em consulta (2011 a 2017) e 58 Respostas à Consulta (2023 e 2024) —, a interpretação da Fazenda para casos
  concretos, com assunto, ementa, data e texto integral. Use SEMPRE que perguntarem como a SEFAZ-RN interpreta a
  legislação do ICMS (DIFAL, isenção, redução de base de cálculo, substituição tributária, antecipação, crédito
  fiscal...), pedirem consulta ou resposta da SEFAZ-RN ou citarem o número dela. Responda A PARTIR DESTA BASE, citando
  número, ano e data.
---

# Consultas da SEFAZ-RN

Base com as **respostas da SEFAZ-RN a consultas de contribuintes**: 252 documentos — 194 decisões da COJUP em consulta
(até 2017) e 58 Respostas à Consulta (2023 e 2024). Por ano: 2011 (45), 2012 (1), 2013 (60), 2014 (39), 2015 (15), 2017
(28), 2023 (34), 2024 (24). Responda **a partir desta base**, citando o número e o ano (`Resposta à Consulta 3/2023`,
`Consulta — Decisão 11/2013-COJUP`) e a data. A base é atualizada no servidor do Orbita, que confere as pastas do site
de documentos da SEFAZ-RN e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_rn`, `obter_rn` e `cobertura_rn`, sempre com
`base="consrn"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-RN**: as decisões da COJUP em consulta (pasta PAT/Decisões COJUP/Consulta, 2011 a 2017) e as
Respostas à Consulta (pasta PAT/Respostas de Consultas, 2023 e 2024) do site de documentos; cada ficha traz o link do
original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_rn(base="consrn", texto="diferencial aliquota")` |
| Só as Respostas à Consulta | `pesquisar_rn(base="consrn", orgao="SEFAZ-RN", ordem="recente")` |
| Só as decisões da COJUP | `pesquisar_rn(base="consrn", texto="substituicao tributaria", orgao="COJUP")` |
| Uma pelo número | `obter_rn(base="consrn", documento="Resposta à Consulta 3/2023")` (ou `documento="3/2023"`) |
| Frase exata | `pesquisar_rn(base="consrn", texto='"garantia estendida"')` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, filtros, última carga) | `cobertura_rn(base="consrn")` |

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

Filtros desta base: `orgao` (`COJUP`, `SEFAZ-RN`), `tipo` (`Decisão da COJUP em consulta`, `Resposta à Consulta`),
`tributo` (`ICMS`, `IPVA`, `ITCD`) e `numero` (valor inteiro; a numeração recomeça a cada ano: junte `ano`). `ano`
recorta pela data da decisão ou da resposta. As Respostas à Consulta trazem também o **CNAE** do consulente e a
**admissibilidade** (aceita ou não).

## Como ler

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época (o RICMS de 1997 até 06/11/2022;
  depois, o Decreto 31.825/2022): confira o dispositivo em `orbita-fiscal:legislacao-tributaria-rio-grande-do-norte` antes de aplicar
  a outro caso.
- **Até 2017, a consulta era decidida pela COJUP**, com recurso de ofício ao Secretário: a decisão pode ter sido
  reformada. As de 2023 e 2024 são as respostas da SEFAZ, com a admissibilidade no cabeçalho.
- **Não vincula o CRF nem o Judiciário.**

## Limites

- **Só o que a SEFAZ-RN publicou**: as decisões da COJUP de 2011, 2013 a 2015 e 2017 e as Respostas à Consulta de 2023
  e 2024. **Não há nada de 2018 a 2022 nem de 2025 em diante** no site.
- As decisões da COJUP são PDFs digitalizados: o texto veio por OCR (o campo `avisos` da ficha diz).

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-rio-grande-do-norte`. Como o CRF decidiu o mesmo tema:
  `orbita-fiscal:acordaos-crf-rn`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
