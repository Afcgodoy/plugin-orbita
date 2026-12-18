---
name: deliberacoes-tce-mg
description: >-
  deliberações do TCE-MG (Tribunal de Contas do Estado de Minas Gerais) publicadas no Diário Oficial de Contas: 47.803 acórdãos e pareceres de 2011 a 2026, cada um com a EMENTA integral, a natureza do processo, a procedência (o município ou órgão fiscalizado), o relator, o número do processo, a data da sessão e o link da edição do diário. Use SEMPRE que perguntarem como o TCE-MG decidiu um caso, pedirem acórdão, parecer prévio ou precedente do controle externo mineiro, citarem número de processo do Tribunal, ou tratarem de prestação de contas de prefeitura e câmara, parecer prévio, denúncia e representação, tomada de contas especial, licitação e contrato municipal, aposentadoria e pensão sob registro, gasto com pessoal, LRF, ou fiscalização de município mineiro.
---

# Deliberações do TCE-MG (Tribunal de Contas do Estado de Minas Gerais)

Base com **47.803 deliberações de 02/2011 a 10/2026** publicadas no Diário Oficial de Contas, atualizada toda semana
no servidor do Órbita. Responda **a partir desta base**. Cite sempre natureza, número do processo, relator e data — é
o que permite ao usuário localizar o original.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_contas(base="tcemg", texto="parecer previo aprovacao contas")` |
| Frase exata | `texto='"tomada de contas especial"'` |
| Excluir termo | `texto="licitacao", sem=["pregao"]` |
| Um período | `texto="duodecimo", ano="2026"` (ou `"2020-2026"`) |
| Uma natureza (trecho do valor) | `texto="licitacao", natureza="DENÚNCIA"` |
| Um município ou órgão | `pesquisar_contas(base="tcemg", procedencia="Belo Horizonte")` |
| Os mais novos primeiro | `texto="prestacao contas", ordem="recente"` |
| Uma deliberação por processo | `texto="nepotismo", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as deliberações de um processo | `obter_contas(base="tcemg", documento="1167038")` |
| Uma deliberação pelo identificador | `obter_contas(base="tcemg", documento="DOC-20241001-001")` |
| O que a base cobre (anos, naturezas, filtros) | `cobertura_contas(base="tcemg")` |

## Cronologia

Decisão de controle externo não se lê sem data. Ao citar qualquer documento desta base:

1. **Informe a data.** A desta base é a da publicação no Diário Oficial de Contas (o `ano` e a ordenação usam ela); a
   da sessão vem na ficha (`data_sessao`) quando o diário a publica. Diga qual das duas está citando. Um entendimento
   antigo pode ter sido superado por tese ou súmula posterior (`orbita-fiscal:precedentes-tce-mg`) ou pela lei nova.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data; e um mesmo
   processo pode ter várias deliberações (a de mérito, recurso ordinário, embargos, pedido de rescisão).
3. **Confira a tese sistematizada e a vigência** em `orbita-fiscal:precedentes-tce-mg` antes de afirmar que a posição do Tribunal é
   a atual.

## Hierarquia

- **É controle externo, não Judiciário.** A deliberação vincula o gestor e a Administração municipal e estadual
  mineira; não decide litígio tributário do contribuinte nem afasta lei.
- **Parecer prévio não é julgamento de contas**: nas contas de prefeito, o Tribunal emite parecer e quem julga é a
  Câmara Municipal (art. 31 da CR/88). Diga qual dos dois está citando.
- **Dentro do Tribunal**, o Pleno decide o que as Câmaras não decidem em definitivo; a tese sistematizada está em
  `orbita-fiscal:precedentes-tce-mg`, com a vigência declarada.
- `orbita-fiscal:precedentes-tce-mg` traz as 671 teses e súmulas sistematizadas, com vigência; `orbita-fiscal:precedentes-tcu` e
  `orbita-fiscal:jurisprudencia-tcu` cobrem o controle externo federal.

## Limites

- **O `texto` da deliberação publicado no diário está em todos os documentos, de 02/2011 a 10/2026.** A busca varre os
  dois campos (a ementa pesa mais no ranking); quando o termo casa só no `texto`, é nele que está a passagem. O acórdão
  completo está na edição do diário, cujo link vem no `url`.
- **Ementa do diário, não inteiro teor.** O acórdão completo está na edição publicada; cada resultado traz o link do
  PDF do dia.
- **Sem ementa não entrou** (92.204 blocos): despacho, intimação e pauta não estão aqui, e a ausência de um processo
  nesta base não significa ausência de decisão.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
