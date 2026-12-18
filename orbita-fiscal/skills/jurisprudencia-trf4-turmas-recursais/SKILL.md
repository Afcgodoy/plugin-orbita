---
name: jurisprudencia-trf4-turmas-recursais
description: >-
  jurisprudência do TRF4 — Turmas Recursais, voto integral (colegiado que não publica ementa): 30.444 decisões de 08/2011 a 08/2026, com texto integral da decisão, datas e número do processo, pesquisáveis por texto e por filtro. Recorte integral. Use SEMPRE que perguntarem como o TRF4 — Turmas Recursais, voto integral (colegiado que não publica ementa) decide um tema, pedirem acórdão, ementa, precedente ou jurisprudência desse tribunal, citarem número de processo dele, ou tratarem de TRF4, Turmas Recursais, JEF, juizado especial federal, voto integral, Rio Grande do Sul, Santa Catarina, Paraná. Acione mesmo sem o nome do tribunal: se a dúvida é como esse tribunal aplicou a norma, responda A PARTIR DESTA BASE, não de memória nem da web, e cite número do processo e data.
---

# Jurisprudência do TRF4 — Turmas Recursais, voto integral (colegiado que não publica ementa)

Base com **30.444 decisões de 08/2011 a 08/2026** do TRF4 — Turmas Recursais (o recorte inteiro, sem filtro de
matéria), atualizada no servidor do Órbita a cada nova coleta do voto integral (coleta feita à parte, fora da rotina
semanal). Responda **a partir desta base**. Cite sempre número do processo e data — é o que permite ao usuário
localizar o original.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_trf(tribunal="trf4tr", texto="imposto de renda isencao molestia grave")` |
| Frase exata | `texto='"molestia grave"'` |
| Excluir termo | `texto="imposto de renda", sem=["penal"]` |
| Um período | `texto="isencao", ano="2026"` (ou `"2020-2026"`) |
| Um assunto (lista, sem texto) | `texto="", assunto="IRPF"` |
| Os mais novos primeiro | `texto="contribuicao previdenciaria", ordem="recente"` |
| Um julgado por processo | `texto="imposto de renda", um_por_processo=true` |
| Menos resultados (o voto é longo) | `max=3` (padrão 10) |
| Todas as decisões de um processo | `obter_decisoes_trf(tribunal="trf4tr", processo="5053871-51.2023.4.04.7000")` |
| O que a base cobre (períodos, assuntos, filtros) | `cobertura_trf(tribunal="trf4tr")` |

## Cronologia

Jurisprudência não se lê sem data. Ao citar qualquer decisão desta base:

1. **Informe a data de julgamento.** Uma tese de 2019 pode ter sido superada por repetitivo ou repercussão geral
   posterior; a base guarda o que o tribunal decidiu naquele dia, não o que vale hoje.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data; e um mesmo
   processo pode ter vários julgados (embargos de declaração, agravo interno, juízo de retratação). Confira a classe:
   quem decide o mérito é a apelação ou o recurso próprio, não o agravo interlocutório.
3. **Confira a tese vinculante** nas skills `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj` antes de afirmar que a posição
   do tribunal é a atual.

## Hierarquia

- **Precedente qualificado prevalece.** Repercussão geral e recurso repetitivo vinculam o tribunal; súmula vinculante
  também. Acórdão local em sentido contrário é argumento fraco e precisa ser sinalizado como tal.
- **Órgão importa.** As Turmas Recursais divergem entre si e da Turma Regional de Uniformização. Diga de qual órgão é o
  acórdão, e quando houver divergência interna, diga que há.
- **Decisão de tribunal não é norma.** Para o texto da norma, use as skills de legislação; para a interpretação do
  fisco, as skills de consulta; para o contencioso administrativo, as de CARF, TIT-SP ou conselhos estaduais.

## Limites

- **O campo pesquisado é `texto`, que é o VOTO.** É o texto que a fonte publica nesse campo, não um resumo oficial nem
  ementa: cite-o como voto, e o endereço do documento original vem em cada resultado (`url`).
- **Só o que o portal publica.** Voto que a fonte não publicou não está aqui, e a ausência de resultado não prova
  ausência de julgado.
- **O recorte não é a base inteira do coletor.** Esta base tem o recorte da skill inteiro, de todos os anos; o que está
  fora dele não está aqui, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os votos citam nomes de partes. Pseudonimize pessoas físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
