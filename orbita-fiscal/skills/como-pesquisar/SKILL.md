---
name: como-pesquisar
description: >-
  Regras comuns para pesquisar nas bases do Órbita Fiscal (jurisprudência, contencioso administrativo, consultas
  fiscais e legislação do Brasil): acesso e login, como a busca entende as palavras, ordenação, resultados recentes,
  como citar, data e redação da norma, hierarquia das decisões e dados pessoais. Use SEMPRE junto com qualquer outra
  skill do Órbita Fiscal, antes de responder com base nas ferramentas do conector.
---

# Como pesquisar no Órbita Fiscal

## Acesso

Os dados vêm do conector **Órbita** (as ferramentas `pesquisar_*`, `obter_*`, `listar_*`, `contar_*`,
`referencia_*` e `cobertura_*`). Se elas não estiverem disponíveis na conversa, peça ao usuário para conectar em
**Configurações › Conectores › Órbita › Conectar** (entra com a conta do orbitafiscal.com.br). Se a ferramenta
responder que o acesso foi negado, que a assinatura não está ativa ou que o limite do mês acabou, repasse a mensagem
como veio, com o link. **Não responda de memória nem da web no lugar da base.**

## A busca

- Palavras soltas em `texto` são **todas obrigatórias**; o que vier **entre aspas** é frase exata. Acento e
  maiúscula não importam. Para listar só por filtro, passe `texto=""`.
- **Pergunta comprida não volta vazia**: com menos de três documentos casando com todas as palavras, a busca recua
  para a **ampla** (vale quem tem pelo menos uma das palavras; os que casaram com todas vêm primeiro). O campo
  `busca_ampla` diz isso: **avise o usuário**. `estrito=true` desliga o recuo.
- Combine os termos do caso concreto (tributo, operação, produto, dispositivo) em vez de um termo genérico; use os
  filtros (órgão, ano, relator, número, tributo) que cada ferramenta lista.
- Antes de afirmar que "não há decisão" ou "não há consulta", confira em `cobertura_*` se o período e o órgão estão na
  base. Ausência de resultado não prova ausência de julgado: a base só tem o que o órgão publica.

## Ordem e resultados recentes

- Com texto, a ordem padrão é **relevância**, não data. Para a posição mais nova, `ordem="recente"` com termos
  precisos. O documento recente que não coube na lista vem à parte (`anexo_recentes`, `mais_recente`); a `cauda` traz
  os números seguintes.
- Ementas idênticas saem agrupadas (`agrupamento`). Para proporção ("como o órgão costuma decidir"), use as
  ferramentas `contar_*` quando existirem, e não um punhado de exemplos.

## Como citar

- Toda afirmação sobre decisão, consulta ou norma vem com **número, órgão, data e o link** que a ferramenta devolve.
- Leia o campo de **resultado/desfecho** antes de citar, para não invocar uma decisão contra o próprio argumento.
- Repasse os **avisos** que a ferramenta devolve (`avisos`, `ressalva`, `vigencia`, ⚠): revogação, reforma,
  ineficácia, texto não oficial.

## Data e redação da norma

- Informe a **data** de cada decisão ou consulta (sessão, julgamento ou publicação, conforme o campo).
- Decisão e consulta valem para a **norma da época**: confira a redação vigente na data em `referencia_*`/`obter_*` da
  legislação (com `historico=true` quando houver) antes de aplicá-las a fatos de hoje.
- Na legislação, diga se o dispositivo está vigente, alterado ou revogado, e por qual norma.

## Hierarquia

- Tese vinculante do STF (repercussão geral, controle concentrado, súmula vinculante) e do STJ (repetitivo) prevalece
  sobre decisão isolada de qualquer tribunal ou conselho: confira nas skills do STF e do STJ.
- O contencioso administrativo (CARF, conselhos e tribunais estaduais) encerra a discussão na administração, mas não
  vincula o Judiciário. Câmara superior ou pleno prevalece sobre câmara ou turma; decisões opostas sem uniformização
  significam questão aberta: diga isso.
- Consulta respondida pelo fisco vincula a administração e o consulente, para os fatos consultados; perde efeito
  quando a norma muda ou quando é reformada.
- A regra específica (do regime, do produto, da operação, do estado) prevalece sobre a geral: procure-a antes.

## Dados pessoais

Decisões e consultas citam contribuintes, às vezes pessoas físicas. Em texto que circule fora do escritório,
pseudonimize pessoas físicas.

O Órbita Fiscal é ferramenta de pesquisa e não substitui a análise de um profissional.
