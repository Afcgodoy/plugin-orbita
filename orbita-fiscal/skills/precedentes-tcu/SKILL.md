---
name: precedentes-tcu
description: >-
  jurisprudência selecionada do TCU: 17.836 enunciados de 1973 a 2026, incluindo as 230 súmulas, cada um com a ÁREA, o TEMA e o SUBTEMA atribuídos pelo próprio Tribunal, a indexação, o autor da tese e o acórdão de origem, pesquisáveis por texto e por filtro. É a destilação oficial do que o TCU decidiu: comece por aqui quando a pergunta for qual o entendimento do TCU sobre alguma coisa. Use SEMPRE que pedirem tese, enunciado, súmula ou orientação do TCU, ou tratarem de contas públicas, licitação, contrato administrativo, convênio, pessoal e aposentadoria sob registro, responsabilidade de gestor, débito, multa, renúncia de receita ou controle externo. Responda A PARTIR DESTA BASE, citando área, tema, o acórdão de origem e a data. O enunciado resume; o caso está em jurisprudencia-tcu.
---

# Jurisprudência selecionada do TCU (enunciados e súmulas)

Base com **17.836 enunciados de 12/1973 a 09/2026**, incluindo as 230 súmulas, atualizada toda semana no servidor do
Órbita. Responda **a partir desta base**. Cite sempre a área, o tema, o acórdão de origem e a data da sessão — é o que
permite ao usuário localizar o original.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_contas(base="tcuteses", texto="sobrepreco bdi obra")` |
| Frase exata | `texto='"tomada de contas especial"'` |
| Excluir termo | `texto="adesao ata", sem=["estatal"]` |
| Um período | `texto="pregao eletronico", ano="2026"` (ou `"2020-2026"`) |
| Uma área (trecho do valor) | `texto="credenciamento", assunto="licitacao"` (ou `texto="parecerista", assunto="responsabilidade"`) |
| Um tema ou subtema | `texto="parecer juridico", tema="parecer"` |
| Uma súmula pelo número | `pesquisar_contas(base="tcuteses", sumula="287")` |
| Os mais novos primeiro | `texto="sobrepreco", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| Um enunciado pelo identificador | `obter_contas(base="tcuteses", documento="JURISPRUDENCIA-SELECIONADA-22830")` |
| O que a base cobre (anos, áreas, filtros) | `cobertura_contas(base="tcuteses")` |

## Cronologia

Enunciado não se lê sem data. Ao citar qualquer um desta base:

1. **Informe a data da sessão que fixou o entendimento.** O TCU não marca, nesta base, o enunciado superado: um de
   2010 pode ter sido revisto por acórdão posterior do Plenário, por súmula ou pela lei nova (a Lei 14.133/2021
   substituiu a 8.666/1993).
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data:
   `ordem="recente"` mostra o entendimento mais novo sobre o tema.
3. **Confira o acórdão de origem** (campo `acordao`) em `orbita-fiscal:jurisprudencia-tcu` antes de citar, e, se a matéria foi ao
   Judiciário, `orbita-fiscal:jurisprudencia-stf`.

## Hierarquia

- **É o entendimento destilado pelo próprio TCU**, com o acórdão de origem indicado. Vincula a Administração federal,
  não o Judiciário.
- **Súmula pesa mais que enunciado comum**: quando o resultado traz `numero_sumula`, é posição sumulada do Tribunal.
- **O enunciado resume; o acórdão decide.** Antes de citar, confira o acórdão de origem na skill
  `orbita-fiscal:jurisprudencia-tcu` ou pelo link do inteiro teor.
- `orbita-fiscal:jurisprudencia-tcu` tem os 166.078 acórdãos e decisões com sumário, de 1991 a 2026.

## Limites

- **Enunciado, não acórdão.** Cada linha é a tese como o TCU a redigiu; o caso concreto, os fatos e o dispositivo
  estão no acórdão de origem (campo `acordao`).
- **Não há campo de vigência**: o TCU não publica, nesta base, se um enunciado foi superado. Enunciado antigo pode
  estar vencido — confira a data e procure o tema em `orbita-fiscal:jurisprudencia-tcu`.
- **Só o que o TCU seleciona.** Entendimento que o Tribunal não destacou como jurisprudência selecionada não está
  aqui: procure o tema em `orbita-fiscal:jurisprudencia-tcu`.
- **LGPD:** os documentos citam nomes de gestores, responsáveis e interessados. Pseudonimize pessoas físicas em texto
  que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
