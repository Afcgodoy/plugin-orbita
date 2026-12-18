---
name: jurisprudencia-tjdft
description: >-
  jurisprudência do TJDFT (Tribunal de Justiça do Distrito Federal e Territórios): 159.563 decisões de 02/2005 a 09/2026 (o recorte inteiro, de todos os anos), com ementa integral, órgão julgador, relator, datas e número do processo, pesquisáveis por texto e por filtro. Recorte tributário. Use SEMPRE que perguntarem como o TJDFT (Tribunal de Justiça do Distrito Federal e Territórios) decide um tema, pedirem acórdão, ementa, precedente ou jurisprudência desse tribunal, citarem número de processo dele, ou tratarem de Distrito Federal, Brasília. Acione mesmo sem o nome do tribunal: se a dúvida é como esse tribunal aplicou a norma, responda A PARTIR DESTA BASE, não de memória nem da web, e cite número do processo, órgão julgador, relator e data.
---

# Jurisprudência do TJDFT (Tribunal de Justiça do Distrito Federal e Territórios)

Base com **159.563 decisões tributárias de 02/2005 a 09/2026** do TJDFT, atualizada toda semana no servidor do Órbita. Responda **a partir desta base**. Cite sempre número do processo, órgão julgador, relator e data — é o que permite ao usuário localizar o original.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_tj(tribunal="tjdft", texto="execucao fiscal prescricao")` |
| Frase exata | `texto='"prescricao intercorrente"'` |
| Excluir termo | `texto="icms", sem=["penal"]` |
| Um período | `texto="iptu", ano="2026"` (ou `"2020-2026"`) |
| Um órgão | `texto="icms", orgao="1ª TURMA CÍVEL"` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| Um julgado por processo | `texto="icms", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as decisões de um processo | `obter_decisoes_tj(tribunal="tjdft", processo="0712278-53.2024.8.07.0010")` |
| O que a base cobre (períodos, órgãos, filtros) | `cobertura_tj(tribunal="tjdft")` |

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

- **Ementa, não inteiro teor.** O texto completo fica no portal do tribunal; a resposta traz o endereço quando a fonte
  o publica.
- **Só o que o portal publica.** Decisão sem ementa publicada não está aqui, e a ausência de resultado não prova
  ausência de julgado.
- **Só o recorte tributário.** O que ficou fora do filtro de matéria não está aqui, e a ausência de resultado não
  prova ausência de julgado.
- **LGPD:** as ementas citam nomes de partes. Pseudonimize pessoas físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
