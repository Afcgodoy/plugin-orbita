---
name: consultas-contribuinte-icms-mg
description: >-
  Base de pesquisa das Consultas de Contribuinte do ICMS da SEF/MG (Secretaria de Estado de Fazenda de Minas Gerais), de 1993 a 2026 — 7,7 mil consultas com número, data, PTA, ementa, consulente, exposição, quesitos, resposta oficial, situação (inepta, ineficaz, reformulada), citações e sinais de vigência. Use SEMPRE que o usuário perguntar sobre entendimento/posição da SEF-MG, Consulta de Contribuinte, ementa ou parecer de ICMS mineiro, um número de consulta específico (ex.: "consulta 45/2015"), ou quiser saber como Minas Gerais interpreta um tema de ICMS (substituição tributária, crédito, diferimento, base de cálculo, obrigação acessória, NF-e, MVA, isenção etc.).
---

# Consultas de Contribuinte — ICMS/MG (1993–2026)

Base consolidada de **7.726 Consultas de Contribuinte** vigentes respondidas pela Superintendência de Tributação da
SEF/MG (mais 5 redações anteriores de consultas reformuladas), atualizada no servidor do Órbita. Cada consulta é a
resposta oficial da fazenda mineira a uma dúvida de um contribuinte sobre a legislação do ICMS.

Bases complementares: o **texto da norma** está em `orbita-fiscal:legislacao-tributaria-mineira`; a **jurisprudência
administrativa** do Conselho de Contribuintes em `orbita-fiscal:acordaos-ccmg`; os convênios que autorizam os benefícios em
`orbita-fiscal:legislacao-confaz`.

## Chamadas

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

## Cronologia

Consulta de contribuinte responde **ao caso concreto daquele contribuinte, sob a norma da época**; em Minas ela perde
eficácia por si quando norma posterior conflita com ela, e a SEF **não** publica campo de consulta superada. Por isso
cada consulta traz, em `vigencia.avisos`, os sinais que o próprio documento carrega:

- **data da resposta** (e sua proveniência, em `data_fonte`: campo, texto ou só o ano — neste caso cite o ano como
  ano);
- **regulamento aplicado** (`Aplica o RICMS/2002…`): escrito sob regulamento substituído pelo RICMS/2023 desde
  1º/07/2023 — o dispositivo mudou de endereço e às vezes de conteúdo; use a correlação;
- **norma citada revogada/substituída**, com a data — é ela que diz se a consulta ainda alcança o fato gerador;

## Limites

- Cobertura e última carga: `cobertura()`. Consultas publicadas depois da última carga não estão na base.
- Até 20 resultados por página (`por_pagina`) e 10 páginas (`pagina`); não há listagem sem filtro.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
