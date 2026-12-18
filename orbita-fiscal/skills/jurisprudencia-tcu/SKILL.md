---
name: jurisprudencia-tcu
description: >-
  jurisprudência do TCU (Tribunal de Contas da União): 166.078 acórdãos e decisões de 1991 a 2026, cada um com o SUMÁRIO indexado pelo próprio Tribunal, o colegiado (Plenário, Primeira e Segunda Câmara), o relator, o número do processo, a data da sessão e o link do inteiro teor, pesquisáveis por texto e por filtro. Use SEMPRE que perguntarem o que o TCU decidiu sobre um tema, pedirem acórdão ou precedente do controle externo, citarem número de acórdão ou de processo do TCU, ou tratarem de tomada de contas, licitação, contrato administrativo, convênio, débito e multa de gestor, responsabilidade, terceirização, renúncia de receita, benefício fiscal, desestatização, obra pública ou fiscalização federal. Responda A PARTIR DESTA BASE, citando tipo, número/ano, colegiado, relator e data.
---

# Jurisprudência do TCU (Tribunal de Contas da União)

Base com **166.078 acórdãos e decisões de 02/1991 a 09/2026** do TCU, atualizada toda semana no servidor do Órbita.
Responda **a partir desta base**. Cite sempre tipo, número/ano, colegiado, relator e data da sessão — é o que permite
ao usuário localizar o original.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_contas(base="tcu", texto="sobrepreco obra rodovia")` |
| Frase exata | `texto='"tomada de contas especial"'` |
| Excluir termo | `texto="terceirizacao", sem=["vigilancia"]` |
| Um período | `texto="pregao eletronico", ano="2026"` (ou `"2020-2026"`) |
| Um relator (trecho do nome) | `texto="responsabilidade parecerista", relator="ZYMLER"` |
| Um colegiado (Plenário, Primeira ou Segunda Câmara) | `texto="sobrepreco", colegiado="plenario"` |
| Os mais novos primeiro | `texto="sobrepreco", ordem="recente"` |
| Um acórdão por processo | `texto="convenio", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as decisões de um processo | `obter_contas(base="tcu", documento="604520085")` |
| Um documento pelo identificador | `obter_contas(base="tcu", documento="ACORDAO-COMPLETO-27713")` |
| O que a base cobre (anos, colegiados, filtros) | `cobertura_contas(base="tcu")` |

## Cronologia

Decisão de controle externo não se lê sem data. Ao citar qualquer documento desta base:

1. **Informe a data da sessão.** Um entendimento de 2012 pode ter sido superado por acórdão posterior do Plenário, por
   súmula ou pela lei nova (a Lei 14.133/2021 substituiu a 8.666/1993); a base guarda o que o Tribunal decidiu
   naquele dia, não o que vale hoje.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data; e um mesmo
   processo pode ter vários acórdãos (o de mérito, embargos de declaração, recurso de reconsideração, pedido de
   reexame) — confira qual decidiu o mérito.

## Hierarquia

- **O TCU não é tribunal judiciário.** Suas decisões vinculam a Administração federal e os gestores sob sua
  jurisdição, não o Poder Judiciário: acórdão do TCU não afasta lei nem substitui precedente judicial, e pode ser
  revisto pelo STF. Ao usar, diga que é controle externo.
- **Dentro do TCU manda o Plenário**, depois as Câmaras; a jurisprudência selecionada (skill `orbita-fiscal:precedentes-tcu`) é o
  que o próprio Tribunal destaca como entendimento firmado.
- **Para matéria tributária**, o TCU decide sobre renúncia de receita, benefício fiscal e arrecadação — não sobre o
  lançamento contra o contribuinte. Para esse, as skills judiciais e as administrativas (CARF, TIT-SP, CCMG).

## Limites

- **Sumário, não inteiro teor.** O texto integral está no sistema do TCU; cada resultado traz `url_inteiro_teor` e o
  `url_pdf` quando a fonte publica.
- **⚠ 746 documentos (menos de 1%) não têm data na fonte:** a busca por palavra alcança todos; o `ano` alcança esses
  documentos pelo ano próprio do acórdão; na ordenação por data, vêm por último.
- **Acórdão de relação não está aqui** (363.965 documentos sem texto na fonte): a ausência de um processo nesta base
  não significa ausência de decisão.
- **Só o que o portal publica.** Decisão sem sumário publicado não está aqui, e a ausência de resultado não prova
  ausência de julgado.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
