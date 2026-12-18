---
name: jurisprudencia-stj
description: >-
  jurisprudência do STJ (Superior Tribunal de Justiça): TODOS os 877 mil espelhos de acórdão desde 1989 (Corte Especial, Seções e as seis Turmas inteiras) e 355 mil acórdãos do Diário da Justiça sem espelho, com ementa, relator, órgão, datas e o INTEIRO TEOR sob demanda; os 2.364 precedentes qualificados (temas repetitivos, IAC, SIRDR, PUIL) com tese e situação; os processos afetados; as 649 súmulas; 2,66 milhões de decisões monocráticas do DJ (metadados); e os repetitivos com o voto vencedor. Use SEMPRE que perguntarem como o STJ decide um tema, pedirem precedente, tese ou ementa do STJ, citarem tema repetitivo (ex. Tema 1000/STJ), REsp, AREsp, AgInt, EREsp ou IAC, ou tratarem de lei federal: tributário, previdenciário, administrativo, civil, consumidor, processo civil e penal.
---

# Jurisprudência do STJ

Extraída do Portal de Dados Abertos do Superior Tribunal de Justiça ("Precedentes qualificados", "Espelhos de
acórdãos" e as íntegras do Diário da Justiça), atualizada toda noite no servidor do Órbita. **Sem recorte**: a base
inteira.

| Base (`base=`) | Conteúdo | Registros | Período |
|---|---|---|---|
| `acordaos` (padrão) | espelhos de acórdãos: ementa integral, classe, relator, órgão, datas, nº de registro, tese e tema quando há; inteiro teor com `integral_stj` | **877.099 — Corte Especial e Seções: todos; as seis Turmas: todos** | 1989–2026 |
| `acordaos` (mesma base) | acórdãos publicados no Diário da Justiça que não têm espelho: ementa extraída do texto, relator, registro, resultado, PDF (sem órgão nem tese) | 355.063 | 2021–2026 |
| `precedentes` | temas repetitivos, controvérsias, IAC, SIRDR e PUIL: questão, tese firmada, situação, informações complementares, legislação, RG correlata | 2.364 (todos) | 2008–2026 |
| `processos` | processos afetados a cada precedente, com leading case, registro, relator, origem e situação no STF | 5.550 (todos) | 2008–2026 |

## Chamadas

| Objetivo | Chamada |
|---|---|
| Tema repetitivo pelo número (com processos afetados) | `pesquisar_stj(base="precedentes", tema=1000)` |
| Temas por assunto, texto completo | `pesquisar_stj(base="precedentes", texto="gorjeta simples nacional", texto_inteiro=true)` |
| Temas afetados e pendentes | `pesquisar_stj(base="precedentes", situacao="afetado", texto="icms")` |
| Controvérsias (fase pré-afetação) | `pesquisar_stj(base="precedentes", classe="Controvérsia", texto='"plano de saude"')` |
| IAC | `pesquisar_stj(base="precedentes", classe="IAC")` |
| Processos afetados a um tema | `pesquisar_stj(base="processos", tema=1182)` |
| Acórdãos que fixaram ou citam um tema | `pesquisar_stj(tema=1182)` |
| Só por data, sem ordenar por força | `pesquisar_stj(texto='"prescricao intercorrente"', ordem="recente")` |
| Ementa do leading case pelo registro | `pesquisar_stj(registro="201802258148", texto_inteiro=true)` |
| Um REsp específico | `pesquisar_stj(classe="REsp", numero=1763462, texto_inteiro=true)` |
| Embargos de divergência sobre um assunto | `pesquisar_stj(classe="EREsp", texto='"base de calculo"')` |
| Só a Corte Especial | `pesquisar_stj(texto="competencia", orgao="corte especial")` |

## O que não cobre

**Sem recorte de período.** Estão aqui os 877.099 espelhos (801.824 das Turmas) e os 355.063 acórdãos do DJ que não
têm espelho: o vazio de uma busca é do tribunal, não de recorte.

**Acórdão do DJ: sem data de julgamento.** O DJ não informa a data de julgamento. Aqui o filtro `ano` usa o ano da
publicação para esses acórdãos; na ordem por data (`ordem="recente"` ou `ordem="antiga"`) eles vão para o fim da
lista, depois dos que têm data. A ficha deles diz "publicado no DJ" e traz a data de publicação.

## Hierarquia

A base guarda o que o STJ publicou, inclusive o que ele depois superou. Contradições aparecem em quatro formas, e a
ficha ajuda a detectar cada uma:

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
