---
name: jurisprudencia-tjro
description: >-
  jurisprudência do TJRO (Tribunal de Justiça de Rondônia): 182.897 decisões de 09/2016 a 09/2026 (o recorte inteiro, de todos os anos), com texto integral da decisão, classe, órgão julgador, relator, datas e número do processo, pesquisáveis por texto e por filtro. Recorte tributário. Use SEMPRE que perguntarem como o TJRO (Tribunal de Justiça de Rondônia) decide um tema, pedirem acórdão, ementa, precedente ou jurisprudência desse tribunal, citarem número de processo dele, ou tratarem de Rondônia, Porto Velho. Acione mesmo sem o nome do tribunal: se a dúvida é como esse tribunal aplicou a norma, responda A PARTIR DESTA BASE, não de memória nem da web, e cite classe, número do processo, órgão julgador, relator e data.
---

# Jurisprudência do TJRO (Tribunal de Justiça de Rondônia)

Base com **182.897 decisões tributárias de 09/2016 a 09/2026** do TJRO, atualizada toda semana no servidor do Órbita. Responda **a partir desta base**. Cite sempre classe, número do processo, órgão julgador, relator e data — é o que permite ao usuário localizar o original.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_tj(tribunal="tjro", texto="execucao fiscal prescricao")` |
| Frase exata | `texto='"prescricao intercorrente"'` |
| Excluir termo | `texto="icms", sem=["penal"]` |
| Um período | `texto="iptu", ano="2026"` (ou `"2020-2026"`) |
| Um órgão | `texto="icms", orgao="Gabinete Des. Jorge Leal"` |
| Só as ementas | `texto="icms", tipo="EMENTA"` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| Um julgado por processo | `texto="icms", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as decisões de um processo | `obter_decisoes_tj(tribunal="tjro", processo="7025741-28.2023.8.22.0001")` |
| O que a base cobre (períodos, órgãos, filtros) | `cobertura_tj(tribunal="tjro")` |

## Cronologia

Jurisprudência não se lê sem data. Ao citar qualquer decisão desta base:

1. **Informe a data de julgamento.** Uma tese de 2019 pode ter sido superada por repetitivo ou repercussão geral
   posterior; a base guarda o que o tribunal decidiu naquele dia, não o que vale hoje.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data; e um mesmo
   processo pode ter vários julgados (embargos de declaração, agravo interno, juízo de retratação). Confira a classe:
   quem decide o mérito é a apelação ou o recurso próprio, não o agravo interlocutório.
3. **Confira a tese vinculante** nas skills `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj` antes de afirmar que a
   posição do tribunal é a atual.

## Hierarquia

- **Precedente qualificado prevalece.** Repercussão geral e recurso repetitivo vinculam o tribunal; súmula vinculante
  também. Acórdão local em sentido contrário é argumento fraco e precisa ser sinalizado como tal.
- **Órgão importa.** Câmaras e turmas do mesmo tribunal divergem entre si com frequência. Diga de qual órgão é o
  acórdão, e quando houver divergência interna, diga que há.
- **Decisão de tribunal não é norma.** Para o texto da norma, use as skills de legislação; para a interpretação do
  fisco, as skills de consulta; para o contencioso administrativo, as de CARF, TIT-SP ou conselhos estaduais.

## Limites

- **O campo pesquisado é `texto`, exibido como TEXTO.** É o texto que a fonte publica nesse campo, não um resumo oficial: cite-o como texto, e o endereço do documento original vem em cada resultado.
- **Só o que o portal publica.** Decisão sem ementa publicada não está aqui, e a ausência de resultado não prova
  ausência de julgado.
- **Só o recorte tributário.** O que ficou fora do filtro de matéria não está aqui, e a ausência de resultado não
  prova ausência de julgado.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
