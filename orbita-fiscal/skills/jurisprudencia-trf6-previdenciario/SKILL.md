---
name: jurisprudencia-trf6-previdenciario
description: >-
  jurisprudência do TRF6 (Tribunal Regional Federal da 6ª Região) — previdenciário e assistencial: 120.080 decisões de 02/2024 a 09/2026, com ementa integral, classe, órgão, relator, datas e número do processo, pesquisáveis por texto e por filtro. Recorte só benefício previdenciário. Use SEMPRE que perguntarem como o TRF6 (Tribunal Regional Federal da 6ª Região) decide um tema, pedirem acórdão, ementa, precedente ou jurisprudência desse tribunal, citarem número de processo dele, ou tratarem de Minas Gerais, TRF6, INSS, aposentadoria, pensão por morte, auxílio por incapacidade, salário-maternidade, BPC, LOAS, tempo especial, revisão de RMI.
---

# Jurisprudência do TRF6 (Tribunal Regional Federal da 6ª Região) — previdenciário e assistencial

Base com **120.080 decisões de 02/2024 a 09/2026** do TRF6 (recorte só benefício previdenciário), atualizada toda
semana no servidor do Órbita. Responda **a partir desta base**. Cite sempre classe, número do processo, órgão
julgador, relator e data — é o que permite ao usuário localizar o original. Cada ficha já traz a `citacao` pronta
nesse formato.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_trf(tribunal="trf6prev", texto="aposentadoria especial ruido")` |
| Frase exata | `texto='"tempo especial"'` |
| Excluir termo | `texto="auxilio", sem=["acidente"]` |
| Um período | `texto="pensao por morte", ano="2026"` (ou `"2020-2026"`) |
| Um órgão | `texto="aposentadoria", orgao="2ª Turma - PREV"` |
| Os mais novos primeiro | `texto="bpc loas", ordem="recente"` |
| Um julgado por processo | `texto="salario maternidade", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as decisões de um processo | `obter_decisoes_trf(tribunal="trf6prev", processo="1011099-14.2023.4.06.9999")` |
| O que a base cobre (períodos, órgãos, filtros) | `cobertura_trf(tribunal="trf6prev")` |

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
- **Órgão importa.** Turmas do mesmo tribunal divergem entre si com frequência. Diga de qual órgão é o acórdão, e quando
  houver divergência interna, diga que há.
- **Decisão de tribunal não é norma.** Para o texto da norma, use as skills de legislação; para a interpretação do
  fisco, as skills de consulta; para o contencioso administrativo, as de CARF, TIT-SP ou conselhos estaduais.
- Para CUSTEIO previdenciário (contribuição patronal, terço constitucional de férias) e para os demais ramos do
  tribunal, use `orbita-fiscal:jurisprudencia-trf6`.

## Limites

- **Ementa, não inteiro teor.** O texto completo fica no portal do tribunal; a ficha traz o endereço quando a fonte o
  publica.
- **49.681 dos 120.080 documentos (41%) não têm ementa publicada.** Nesses, o campo `ementa` traz o começo do
  dispositivo — muitas vezes despacho de andamento e não julgamento de mérito — e a ficha vem marcada com
  `texto_reserva: "decisao"`: não os cite como ementa.
- **Só o que o portal publica.** Decisão sem ementa publicada não está aqui, e a ausência de resultado não prova
  ausência de julgado.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
