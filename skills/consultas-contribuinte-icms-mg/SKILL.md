---
name: consultas-contribuinte-icms-mg
description: >-
  Base de pesquisa das Consultas de Contribuinte do ICMS da SEF/MG (Secretaria de Estado de Fazenda de Minas Gerais),
  de 1993 a 2026 — 7,7 mil consultas com número, data, PTA, ementa, consulente, exposição, quesitos, resposta oficial,
  situação (inepta, ineficaz, reformulada), citações e sinais de vigência. Use SEMPRE que o usuário perguntar sobre
  entendimento/posição da SEF-MG, Consulta de Contribuinte, ementa ou parecer de ICMS mineiro, um número de consulta
  específico (ex.: "consulta 45/2015"), ou quiser saber como Minas Gerais interpreta um tema de ICMS (substituição
  tributária, crédito, diferimento, base de cálculo, obrigação acessória, NF-e, MVA, isenção etc.). Acione mesmo que o
  usuário não diga a palavra "consulta" — se o tema for ICMS/MG e houver dúvida sobre a interpretação da fazenda
  mineira, esta base é a fonte.
---

# Consultas de Contribuinte — ICMS/MG (1993–2026)

Base consolidada de **7.726 Consultas de Contribuinte** vigentes respondidas pela Superintendência de Tributação da
SEF/MG (mais 5 redações anteriores de consultas reformuladas), atualizada no servidor do Orbita. Cada consulta é a
resposta oficial da fazenda mineira a uma dúvida de um contribuinte sobre a legislação do ICMS.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_consultas`, `obter_consulta`, `consultas_posteriores`,
`consultas_por_norma` e `cobertura`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para
conectar o Orbita em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem
que o acesso foi negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

Bases complementares: o **texto da norma** está em `orbita-fiscal:legislacao-tributaria-mineira`; a **jurisprudência
administrativa** do Conselho de Contribuintes em `orbita-fiscal:acordaos-ccmg`; os convênios que autorizam os benefícios em
`orbita-fiscal:legislacao-confaz`.

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca por relevância (acentos indiferentes) | `pesquisar_consultas(texto="substituicao tributaria sorvete")` |
| Um ano | `pesquisar_consultas(texto="diferimento", ano_de=2015, ano_ate=2015)` |
| Um período, mais resultados | `pesquisar_consultas(texto="MVA", ano_de=2018, ano_ate=2022, por_pagina=15)` |
| Frase exata | `pesquisar_consultas(texto='"armazem geral"')` |
| Artigo citado com o regulamento (traduzido pela correlação) | `pesquisar_consultas(texto="art. 102 do RICMS/2002 credito")` |
| A consulta 045/2015, texto integral | `obter_consulta(numero=45, ano=2015)` |
| A redação anterior de uma consulta reformulada | `obter_consulta(numero=..., ano=..., versao="anterior")` |
| Há entendimento posterior sobre o mesmo assunto? | `consultas_posteriores(numero=179, ano=2022)` |
| Quem cita esse decreto, e se ele ainda vale | `consultas_por_norma(norma="decreto 46.931/2015")` |
| Respostas de 2024 que aplicam o RICMS/2023 | `consultas_por_norma(norma="RICMS/2023", ano_de=2024, ano_ate=2024)` |
| Dispositivo interpretado (consultas de 2023 em diante) | `consultas_por_norma(norma="art. 31 do RICMS/2023")` |
| Quem cita uma consulta | `consultas_por_norma(norma="consulta 018/2016")` |
| O que a base cobre, por ano e por situação | `cobertura()` |

`pesquisar_consultas` devolve em `resultados` o número (`consulta`), `data_resposta`, `consulente`, `origem`,
`ementa`, `url`, o `trecho` casado, a `vigencia` (com os `avisos`) e a `via` por onde a consulta entrou na lista;
`total_estimado` e `casaram_com_todas_as_palavras` dizem quantos há. `obter_consulta` traz o documento inteiro:
ementa, exposição, quesitos, resposta oficial, dispositivos interpretados, PTA, consulente, datas com proveniência,
situação, versões disponíveis, citações feitas (`citacoes`) e quem a cita (`citada_por`). O `resumo_ia` é triagem, não
citação.

**A lista é montada por cobertura.** Quem casou com TODAS as palavras vem primeiro; se faltarem resultados, entram
consultas com PARTE das palavras (as que casam com mais palavras raras antes), e a resposta declara isso no campo
`busca_ampla`, com o número de casamentos completos. Sem esse campo, a lista é de casamentos exatos; com ele, **diga
ao usuário** que parte da lista casou só com parte das palavras. `estrito=true` devolve só os completos (para conferir
se um termo existe na base); `amplo=true` força a ampla. Aspas do usuário e números de consulta/PTA pedem exatidão e
não recuam.

**Busca híbrida (padrão).** Os três primeiros resultados vêm da busca por palavras; do quarto em diante a lista funde a
busca por palavras com a busca semântica (vizinhos por significado). Cada resultado diz por onde veio no campo `via`:
`bm25`, `vetor` ou `bm25+vetor`. Um resultado só por `vetor` não contém necessariamente as palavras da pergunta:
trate-o como sugestão de leitura e confira a ementa antes de citar. `modo="bm25"` desliga a parte semântica (para
comparar). Se a resposta trouxer `semantica.aviso` de modelo indisponível ou carregando, a lista saiu só por palavras.

**Citação de artigo**: diga o regulamento ("art. 102 do RICMS/2002"). A busca traduz pela tabela oficial de correlação
RICMS/2002↔2023 e declara a tradução no campo `correlacao` — repita a tradução ao usuário, porque ela muda o que foi
pedido. Sem o regulamento, a resposta avisa que o mesmo número existe nos dois com conteúdos diferentes.
`sem_correlacao=true` desliga a tradução.

**Anexo dos recentes**: a resposta traz `anexo_recentes` — consultas dos últimos cinco anos bem ranqueadas que ficaram
fora; a lista principal não é reordenada (o ranqueamento por relevância é cego à data). `sem_anexo=true` o omite.

**Ineptas** (declaradas ineptas, sem resposta de mérito) ficam fora por padrão; `incluir_ineptas=true` as mostra.

**Normas por número**: `consultas_por_norma` aceita o regulamento ("RICMS/2002"; há /1991, /1996, /2002, /2023),
decreto mineiro de 5 dígitos ("decreto 46.931", "46931/2015" — com a situação do decreto em `situacao_da_norma`:
vigente, revogado ou substituído, quando e por quem), "consulta 045/2015" e "art. 66 do RICMS/2023" (o campo
DISPOSITIVOS INTERPRETADOS, existente nas consultas de 2023 em diante). Lei, IN, Resolução e Convênio **não** são
aceitos por número (casar só pelo número dá falso positivo): para esses, use `pesquisar_consultas` com o texto. A lista
vem da mais recente para a mais antiga.

## Cronologia: a resposta antiga cai sozinha

Consulta de contribuinte responde **ao caso concreto daquele contribuinte, sob a norma da época**; em Minas ela perde
eficácia por si quando norma posterior conflita com ela, e a SEF **não** publica campo de consulta superada. Por isso
cada consulta traz, em `vigencia.avisos`, os sinais que o próprio documento carrega:

- **data da resposta** (e sua proveniência, em `data_fonte`: campo, texto ou só o ano — neste caso cite o ano como
  ano);
- **regulamento aplicado** (`Aplica o RICMS/2002…`): escrito sob regulamento substituído pelo RICMS/2023 desde
  1º/07/2023 — o dispositivo mudou de endereço e às vezes de conteúdo; use a correlação;
- **norma citada revogada/substituída**, com a data — é ela que diz se a consulta ainda alcança o fato gerador;
- **INEPTA / INEFICAZ**, **reformulada** (o texto é a versão reformulada; `obter_consulta(..., versao="anterior")`
  traz a antiga), **republicada** (nota editorial, não é mudança de entendimento), **coletiva** (um documento, vários
  números: `obter_consulta` com qualquer dos números devolve o documento único e avisa).

Antes de apresentar consulta com mais de dois ou três anos como a posição da SEF, rode `consultas_posteriores` e
repasse a `ressalva`: é pista de leitura, não declaração de superação. A resposta mostra os `termos` que
individualizam a consulta de referência e as `posteriores`, da mais recente para a mais antiga.

## Como responder

- Cite sempre número e ano ("Consulta de Contribuinte nº 002/2025") e a data da resposta; informe o endereço do
  original (`url`) quando útil. Nunca cite número que não veio das ferramentas.
- A ementa e a resposta são a posição oficial; o resumo é triagem, não citação.
- Com várias consultas, aponte convergências e mudanças de entendimento ao longo dos anos.
- Deixe claro que é a interpretação da SEF/MG à época, possivelmente superada por norma posterior; recomende conferir o
  inteiro teor e a legislação vigente (`orbita-fiscal:legislacao-tributaria-mineira`). Isto não substitui aconselhamento jurídico.

## Limites

- Cobertura e última carga: `cobertura()`. Consultas publicadas depois da última carga não estão na base.
- Até 20 resultados por página (`por_pagina`) e 10 páginas (`pagina`); não há listagem sem filtro.
