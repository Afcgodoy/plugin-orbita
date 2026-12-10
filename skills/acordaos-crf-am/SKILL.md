---
name: acordaos-crf-am
description: >-
  acórdãos do CRF/AM (Conselho de Recursos Fiscais da SEFAZ-AM), a 2ª instância do contencioso administrativo tributário
  amazonense: 9.680 acórdãos de 2001 a 2026 das Câmaras de Julgamento e do Conselho Pleno, com número, processo, AINF,
  recurso, interessado, relator, sessão, desfecho e votação. Use SEMPRE que perguntarem como o CRF do Amazonas decide um
  tema de ICMS, IPVA ou ITCMD, pedirem acórdão, ementa ou precedente do CRF/AM, citarem número de acórdão
  (043/2017-2ªC), de processo ou de AINF, perguntarem sobre recurso de ofício, voluntário, revisão de ofício, recurso de
  revista ou extraordinário, ou tratarem de Zona Franca de Manaus, incentivos fiscais, ICMS antecipado, substituição
  tributária, crédito, decadência, nulidade ou multa no Amazonas. Responda A PARTIR DESTA BASE, citando número, data e
  relator.
---

# Acórdãos do CRF/AM

Base com os **acórdãos do Conselho de Recursos Fiscais da SEFAZ-AM (CRF/AM)**: 9.680 acórdãos, atualizada no servidor
do Orbita. Por órgão: 1ª Câmara (4.855), 2ª Câmara (4.260), 3ª Câmara (16), Conselho Pleno (549). Por recurso: De
ofício (4.781), Revisão de ofício (2.494), Voluntário (1.915), Revista (180). Responda **a partir desta base**. Cite
sempre o número (`Acórdão 043/2017-2ªC`), a data da sessão e o relator — é o que permite ao usuário localizar o
original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_am`, `obter_am` e `cobertura_am`, sempre com
`base="crfam"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AM**: o sistema de decisões do CRF (sistemas.sefaz.am.gov.br/crf) — o legado, um HTML por acórdão,
e o novo, o PDF assinado no e-Doc, com o número, o órgão, o recurso, o interessado e o relator da lista do site; cada
ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_am(base="crfam", texto="credito estimulo")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_am(base="crfam", texto="credito estimulo")` |
| Frase exata | `texto='"substituicao tributaria" decadencia'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| Um órgão | `texto="decadencia", orgao="Conselho Pleno"` |
| Pelo recurso | `texto="nulidade", recurso="Revisão de ofício"` |
| Pelo resultado do recurso | `texto="antecipado", resultado="provido"` |
| Pelo desfecho do AINF | `pesquisar_am(base="crfam", lancamento="nulo", ordem="recente")` |
| Um processo (e a decisão da Auditoria em `orbita-fiscal:decisoes-primeira-instancia-am`) | `pesquisar_am(base="crfam", processo="16576/99")` |
| Um AINF | `pesquisar_am(base="crfam", auto="088.941-5")` |
| Um interessado | `pesquisar_am(base="crfam", parte="Mercantil Nova Era")` |
| Um relator | `texto="decadencia", relator="Eva Simone"` |
| Um acórdão pelo número | `obter_am(base="crfam", documento="Acórdão 043/2017-2ªC")` (ou `"43/2017-2ªC"`, `"43/2017"`) |
| Todas as decisões de um processo ou AINF, nas duas instâncias | `obter_am(base="crfam", documento="AINF 088.941-5")` |
| Os mais novos primeiro | `texto="zona franca", ordem="recente"` |
| O que a base cobre | `cobertura_am(base="crfam")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase exata.
Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural, masculino e
feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão listas
diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e
a busca não combina uma frase entre aspas com outras palavras, nem traz número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os acórdãos mais
novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento), e
`mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles, aumente `max` ou chame `obter_am`.

Cada resultado traz o `titulo`, o `identificador`, a ementa, o texto onde casou e o link (`url`); `max` muda o número de
resultados (padrão 10). `um_por_processo=true` deixa só o mais recente de cada processo. `obter_am` aceita o
identificador escrito de outro jeito (sem os zeros, sem a sigla): o servidor acha a ficha.

Filtros desta base: `orgao` (`1ª Câmara`, `2ª Câmara`, `3ª Câmara`, `Conselho Pleno`), `recurso` (`De ofício`,
`Voluntário`, `Revisão de ofício`, `Revista`, `Extraordinário`, `Pedido de reconsideração`), `resultado` (`provido`,
`provido em parte`, `não provido`, `não conhecido`), `lancamento` (`procedente`, `procedente em parte`, `improcedente`,
`nulo`, `restituição deferida`), `votacao` (`unanimidade`, `maioria`), `sistema` (`legado`, `novo`), `tributo` (`ICMS`,
`IPVA`, `ITCMD`, `FTI`, `UEA`, `FMPES`), `auto` (o AINF como a ficha o escreve, `088.941-5`), `processo`, `parte` (o
interessado), `recorrente`, `relator`, `tipo` e `numero` (o número do acórdão; recomeça a cada ano e em cada órgão).
`resultado`, `lancamento`, `votacao`, `sistema`, `auto` e `numero` comparam o valor inteiro; os outros aceitam trecho.
`ano` recorta pelo ano da sessão (ou, sem ela no texto, da publicação).

O número do acórdão traz o ano e o órgão (`043/2017-2ªC`, `011/2019-CP`): **o mesmo número existe em cada Câmara e no
Pleno**. `obter_am(base="crfam", documento="43/2017")` (sem o órgão) devolve todos os que têm esse número; o número
repetido no mesmo órgão vem com o processo no identificador (`Acórdão 011/2019-CP (processo 59173/16-6- SEFAZ)`).

**O desfecho é lido do texto**, no ACÓRDÃO do fim ("Vistos, relatados e discutidos ... acordam os membros da 1ª Câmara
..., por unanimidade, ..."): o recurso (`resultado_recurso`: provido, provido em parte, não provido, não conhecido), o
AINF (`lancamento`: procedente, procedente em parte, improcedente, nulo; na restituição, deferida), a decisão recorrida
e a votação. É leitura de regra sobre o texto: confirme no texto quando for decisivo. No **recurso de ofício** a
recorrente é a Fazenda (a Auditoria Tributária) e o interessado, o contribuinte; no **voluntário**, o contribuinte
recorre: para achar uma empresa, tente `parte` e `recorrente`.

## A escala do contencioso amazonense

- **1ª instância** (`orbita-fiscal:decisoes-primeira-instancia-am`): o julgador singular da Auditoria Tributária e, de 2026 em diante,
  as Turmas de Julgamento decidem a impugnação do AINF e o pedido de restituição (LC 19/1997 e RPTA, Decreto
  4.564/1979). O DOE-SEFAZ publica só a ementa.
- **Câmaras de Julgamento do CRF** (esta base): o **recurso de ofício** da decisão contrária à Fazenda, o **recurso
  voluntário** do contribuinte vencido e a **revisão de ofício** pedida pela PGE.
- **Conselho Pleno** (também nesta base, `orgao="Conselho Pleno"`): o **recurso de revista** (divergência), o
  **extraordinário** e o **pedido de reconsideração**. **Antes de citar, procure o mesmo processo nas duas instâncias**
  (`processo=`, ou `obter_am` com o processo ou o AINF, que liga a decisão da Auditoria ao acórdão da Câmara e do Pleno).
- **Não vincula o Judiciário** (`orbita-fiscal:jurisprudencia-tjam`).

## Limites

- **O texto é o publicado pelo CRF**: de 2001 a 2020, o HTML do sistema legado (8.799 acórdãos, `sistema="legado"`); de
  2020 a 2026, o PDF assinado do sistema novo (881, `sistema="novo"`; OCR só nas páginas sem texto, com aviso). 131
  acórdãos vêm sem ementa no texto e 49 são só o modelo vazio que o site publica (a ficha avisa: veja o processo no
  CRF); 365 vêm sem data (nem a sessão nem a publicação no texto).
- **O órgão** é o do texto quando a pasta do site diverge (a ficha avisa).
- **Só o que o CRF publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- A decisão de 1ª instância do mesmo processo: `orbita-fiscal:decisoes-primeira-instancia-am`. O texto da norma:
  `orbita-fiscal:legislacao-tributaria-amazonas`. A interpretação da SEFAZ em consulta: `orbita-fiscal:consultas-sefaz-am`. Como o Judiciário
  decidiu depois: `orbita-fiscal:jurisprudencia-tjam` (o TJ do Amazonas). A legislação federal: `orbita-fiscal:legislacao-federal-planalto`.
