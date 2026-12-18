---
name: jurisprudencia-tjgo
description: >-
  jurisprudência do TJGO (Tribunal de Justiça de Goiás): 212.302 decisões de 06/1988 a 12/2026, com ementa integral, classe, órgão julgador, relator, datas e número do processo, pesquisáveis por texto e por filtro. Use SEMPRE que perguntarem como o TJGO (Tribunal de Justiça de Goiás) decide um tema, pedirem acórdão, ementa, precedente ou jurisprudência desse tribunal, citarem número de processo dele, ou tratarem de Goiás, Goiânia. Acione mesmo sem o nome do tribunal: se a dúvida é como esse tribunal aplicou a norma, responda A PARTIR DESTA BASE, não de memória nem da web, e cite classe, número do processo, órgão julgador, relator e data.
---

# Jurisprudência do TJGO (Tribunal de Justiça de Goiás)

Base com **212.302 decisões de 06/1988 a 12/2026** do TJGO, atualizada toda semana no servidor do Órbita. Responda **a partir desta base**. Cite sempre classe, número do processo, órgão julgador, relator e data — é o que permite ao usuário localizar o original.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_tj(tribunal="tjgo", texto="execucao fiscal prescricao")` |
| Frase exata | `texto='"prescricao intercorrente"'` |
| Excluir termo | `texto="icms", sem=["penal"]` |
| Um período | `texto="iptu", ano="2024"` (ou `"2020-2024"`) |
| Um órgão | `texto="icms", orgao="4A CAMARA CIVEL"` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| Um julgado por processo | `texto="icms", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as decisões de um processo | `obter_decisoes_tj(tribunal="tjgo", processo="5042511-72.2018.8.09.0000")` |
| O que a base cobre (períodos, órgãos, filtros) | `cobertura_tj(tribunal="tjgo")` |

## Cronologia

Jurisprudência não se lê sem data. Ao citar qualquer decisão desta base:

1. **Informe a data de julgamento** quando a ficha a trouxer — nesta base, a data do `ano` e da ordenação é a de publicação; diga qual das duas está citando. Uma tese de 2019 pode ter sido superada por repetitivo ou repercussão geral
   posterior; a base guarda o que o tribunal decidiu naquele dia, não o que vale hoje.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data; e um mesmo
   processo pode ter vários julgados (embargos de declaração, agravo interno, juízo de retratação). Confira a classe:
   quem decide o mérito é a apelação ou o recurso próprio, não o agravo interlocutório.

## Hierarquia

- **Precedente qualificado prevalece.** Repercussão geral e recurso repetitivo vinculam o tribunal; súmula vinculante
  também. Acórdão local em sentido contrário é argumento fraco e precisa ser sinalizado como tal.
- **Órgão importa.** Câmaras e turmas do mesmo tribunal divergem entre si com frequência. Diga de qual órgão é o
  acórdão, e quando houver divergência interna, diga que há.
- **Decisão de tribunal não é norma.** Para o texto da norma, use as skills de legislação; para a interpretação do
  fisco, as skills de consulta; para o contencioso administrativo, as de CARF, TIT-SP ou conselhos estaduais.

## Limites

- **Ementa, não inteiro teor.** O texto completo fica no portal do tribunal; a resposta traz o endereço quando a fonte
  o publica.
- **Só o que o portal publica.** Decisão sem ementa publicada não está aqui, e a ausência de resultado não prova
  ausência de julgado.
- **⚠ 486 documentos (menos de 1%) não têm data na fonte:** a busca por palavra alcança todos; o `ano` alcança 486 deles pelo ano próprio do documento; na ordenação por data, vêm por último.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
