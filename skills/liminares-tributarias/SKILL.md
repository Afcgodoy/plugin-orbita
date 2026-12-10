---
name: liminares-tributarias
description: >-
  liminares e tutelas de urgência em matéria tributária publicadas no DJEN: 89.186 decisões de TJs e TRFs de 01/2026 a
  10/2026, atualizadas toda semana, cada uma com o DISPOSITIVO, o desfecho (deferida, indeferida, parcial), o tema, o
  tribunal, o órgão, a classe, o número do processo, a data e o link do inteiro teor. Use SEMPRE que perguntarem como
  os tribunais vêm decidindo pedidos de urgência, qual a chance ou a taxa de deferimento de uma tese, o que se decide
  AGORA em 1º e 2º graus, em que vara ou tribunal uma tese passa, ou tratarem de liminar, tutela de urgência, tutela
  antecipada, efeito suspensivo, medida cautelar fiscal, DIFAL, protesto de CDA, CND, parcelamento, Simples Nacional,
  PIS/COFINS, execução fiscal, DJEN. Responda A PARTIR DESTA BASE, citando tribunal, órgão, classe, processo e data.
  Não é precedente: para tese use jurisprudencia-stf e jurisprudencia-stj.
---

# Liminares e tutelas de urgência em matéria tributária (DJEN)

Base com **89.186 decisões de 01/2026 a 10/2026** — liminares, tutelas de urgência e efeitos suspensivos em matéria
tributária publicados no DJEN por TJs e TRFs —, atualizada toda semana no servidor do Orbita. Responda **a partir
desta base**. Cite sempre tribunal, órgão, classe, número do processo e data — é o que permite ao usuário localizar o
original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_liminares`, `obter_liminares` e `cobertura_liminares`).
Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações
› Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a
assinatura não está ativa, diga isso ao usuário — não responda de memória.

## Como pesquisar

`pesquisar_liminares(texto="execucao fiscal prescricao")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_liminares(texto="execucao fiscal prescricao")` |
| Frase exata | `texto='"prescricao intercorrente"'` |
| Excluir termo | `texto="icms", sem=["penal"]` |
| Um período | `texto="iptu", ano="2026"` |
| Um órgão (vara, câmara, turma) | `texto="", orgao="1º Juizado Especial de Fazenda Pública"` |
| Um tribunal | `texto="difal", tribunal="TRF3"` |
| Só um desfecho | `texto="protesto cda", desfecho="deferida"` |
| Um tema, os mais novos primeiro | `texto="", tema="difal", ordem="recente"` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| Um julgado por processo | `texto="certidao negativa", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as decisões de urgência de um processo | `obter_liminares(documento="0052133-45.2026.8.27.2729")` |
| Uma decisão pelo identificador que a busca devolve | `obter_liminares(documento="4b99d20f799ff03b797c")` |
| O que a base cobre (meses, dias coletados, tribunais, temas) | `cobertura_liminares()` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `execucao` encontra `execução`; siglas do jargão valem como a expressão
(`difal` = diferencial de alíquota).

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos,
a busca recua sozinha para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas
as de ligação ("como", "decide", "tribunal"); os que casaram com todas vêm **primeiro** e o resto sai por relevância,
com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos casaram com tudo e quais palavras
entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true` desliga o recuo (para
conferir se um termo existe mesmo na base); `amplo=true` o força, inclusive na ordem por data, onde o recuo não entra
sozinho. Ele também não entra quando a consulta traz **número de processo** ou **frase curta entre aspas**; quando a
busca volta vazia, o campo `explicacao` diz por quê. Medido em 10/09/2026 em 47 bases, com 120 perguntas de frase
inteira por base (5.640 no total): a busca estrita achava o documento certo entre os dez primeiros em 0% dos casos, e
a ampla em 80% (nos três primeiros, 67%).

Filtros desta base: `orgao`, `classe`, `tipo` (Decisão, Sentença, Acórdão…), `processo`, `tribunal` (`TJMG`,
`TRF3`…), `tema` e `desfecho` (`deferida`, `indeferida`, `parcial`, `ambiguo`, `sem verbo`). Todos aceitam trecho, não
precisam do valor exato. `ano` recorta o período pela data de disponibilização (`"2026"` ou `"2025-2026"`). Com
`texto` vazio e um filtro, a busca lista pelo filtro, do mais recente para trás. Os temas (`difal`, `protesto`, `cnd`,
`parcelamento`, `simples`, `execucao fiscal`…) e os órgãos com mais decisões estão em `cobertura_liminares()`.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "o que se
decide agora sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data.

**O documento recente que não coube na lista vem à parte.** O BM25 é cego à data: medido em 11/09/2026, quando a
resposta certa era **recente** ela ficava fora dos dez primeiros em 37% dos casos (o primeiro documento recente
costuma estar por volta da posição 16). Por isso a resposta traz `anexo_recentes`: os documentos mais novos bem
ranqueados que ficaram de fora, cada um marcado com `anexo_recente`. **A lista principal não é reordenada** — leia o
anexo como complemento, não como continuação do ranqueamento. Quando a decisão mais nova sobre o tema não aparece em
nenhum dos dois, o campo `mais_recente` diz qual é e de quando. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_liminares` com o processo.

`um_por_processo=true` deixa um julgado por processo, útil quando o mesmo caso aparece várias vezes (liminar,
sentença, agravo). Textos idênticos vêm agrupados, e o campo `agrupamento` diz quantos.

Cada ficha traz o **dispositivo** inteiro que a base guarda (a janela em torno do último verbo decisório, sem o
cabeçalho do tribunal), o `identificador`, o tribunal, o órgão, a classe, o tipo, o processo, a data, o `tema`, o
`desfecho` e o `url` do inteiro teor no sistema do tribunal.

No título de cada resultado, depois da classe e do processo, vem o **desfecho**: `deferida`, `indeferida`, `parcial`,
`ambíguo` ou `sem verbo`. Ele é **lido do dispositivo**, não declarado pelo tribunal: a janela em torno do último
verbo decisório do texto (defiro/indefiro/concedo/denego, "ante o exposto"). Medido em 16/09/2026 sobre 1,85 milhão
de publicações, 66,8% saem com desfecho claro; procurando o verbo no texto inteiro, quase metade ficava sem classe,
porque a decisão recapitula o pedido ("requer que se defira…") e cita precedente antes de decidir.

`ambíguo` é decisão com os dois verbos sem marca de parcialidade — quase sempre concede um pedido e nega outro; `sem
verbo` é despacho de andamento que entrou pela urgência. **Leia o DISPOSITIVO antes de citar**: o rótulo é inferência
de regra, não súmula do julgado. Para o texto completo, siga o `url` — ele leva ao documento no sistema do tribunal.

## O que está na base

| | |
|---|---|
| Decisões na base | 89.186 |
| Período | 01/2026 a 10/2026 |
| Recorte | por matéria (tributário) e por urgência — o recorte inteiro |
| Base completa do coletor | 89.186 decisões, 2026-01-12 a 2026-10-05 |
| Campo de data usado no filtro | `data` (disponibilização no DJEN) |
| Campo de texto pesquisado | `dispositivo` |

A base traz só o que é ao mesmo tempo (1) julgado — decisão, sentença ou acórdão, não intimação nem despacho —, (2)
tributário pelo vocabulário que recorta as outras bases da casa (siglas com limite de palavra; sem 'repetição de
indébito', que é 77% consumo; sem INSS/FGTS, que arrastam o previdenciário) e (3) com pedido de urgência no
dispositivo. De cada decisão a base guarda o DISPOSITIVO — a janela em torno do último verbo decisório —, não o texto
inteiro; o inteiro teor está no `url`, no sistema do tribunal. A mesma decisão sai no DJEN uma vez por destinatário:
aqui ela vem uma vez só (processo + dispositivo).

Os números acima são os da preparação desta skill; a base é atualizada toda semana no servidor do Orbita (a coleta do
DJEN, aos domingos, traz os 14 dias anteriores, e logo depois vem a carga), sem teto de tamanho que corte os meses
antigos. `cobertura_liminares()` dá a contagem atual, as decisões e os **dias com publicação** de cada mês, e a data
da última carga.

**O que saiu nos últimos dias pode ainda não estar aqui.** A base cobre o que já foi coletado: uma publicação desta
semana só entra depois da próxima coleta. Quando a pergunta é "o que saiu hoje" ou "esta semana", confira em
`cobertura_liminares()` a data da última carga e diga ao usuário até quando a base vai; para o que for posterior, o
caminho é o próprio DJEN (comunica.pje.jus.br), fora desta base.

## Cronologia: a data decide

Liminar não se lê sem data. Ao citar qualquer decisão desta base:

1. **Informe a data.** A desta base é a da disponibilização no DJEN (o `ano` e a ordenação usam ela); a decisão é de
   poucos dias antes. Uma liminar pode ter sido revogada na sentença ou reformada no agravo: a base guarda o que foi
   publicado naquele dia, não o que vale hoje — `obter_liminares` com o número do processo traz as outras decisões do
   mesmo processo que estejam na base.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância (o documento em que os termos
   pesam mais vem primeiro, não o mais recente): `ordem="recente"` mostra o que se decide agora.
3. **Confira a tese vinculante** em `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj` (com `base="qualificados"`, os
   precedentes qualificados) antes de afirmar que a posição dos tribunais é a atual: um precedente recém-fechado muda
   a taxa de deferimento em semanas.

## Hierarquia: onde esta decisão pesa

- **Não é jurisprudência, é publicação.** O DJEN traz o texto que o tribunal publicou para intimar; não há ementa nem
  tese. Serve para ver COMO se está decidindo e com que argumento, não para citar precedente consolidado — para isso,
  `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj` (com `base="qualificados"`, os precedentes qualificados).
- **STF não está aqui** (não publica no DJEN) e o **STJ quase não decide liminar** — a base é de instâncias
  ordinárias: TJs e TRFs.
- **`desfecho` é inferido do dispositivo** (deferida, indeferida, parcial, ambíguo, sem verbo). Medido: 66,8% saem
  claros; o resto é o que o texto não permite classificar. Leia o dispositivo antes de afirmar o resultado.
- **`tema` é inferido por vocabulário fechado** (17 temas) casado na abertura e no dispositivo; 'outros' é decisão que
  cita tributo sem tese mapeada — não é tese escondida (medido: saneamento, citação, código civil).
- **A taxa de deferimento de um tema depende do tribunal e do precedente do momento.** Exemplo medido: DIFAL fora da
  base do PIS/COFINS sai a 80% no TRF3 e 17% no TRF6 — o TRF6 nega pelo periculum, não pelo fumus. Filtre por
  `tribunal` antes de concluir.
- Tese vinculante e precedente: `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj` (com `base="qualificados"`). Acórdãos do
  2º grau por tribunal: `orbita-fiscal:jurisprudencia-trf6`, `orbita-fiscal:jurisprudencia-tjmg-tributario` e as demais skills de jurisprudência
  dos TRFs e TJs. Legislação mineira (Lei 6.763, RICMS/2023): `orbita-fiscal:legislacao-tributaria-mineira`.

## Especialidade: a regra específica manda

Antes de responder pela regra geral, procure a regra do caso: o regime do tributo (ICMS, ISS, IPTU, ITBI, ITCMD, IPVA,
IPI, IRPJ, CSLL, PIS/Cofins), o rito (execução fiscal, mandado de segurança, repetição de indébito, embargos), e a
situação do contribuinte (Simples Nacional, imunidade, isenção, regime especial). Combine os termos do caso concreto
em vez de buscar um só: `redirecionamento socio dissolucao` acha mais que `responsabilidade`.

## Limites

- **Cobertura é por dia coletado, não por período contínuo.** O DJEN começa em 2021 e a cobertura de 2021-24 é <8% da
  de 2025-26. Esta base traz uma semana útil de cada mês de janeiro/2026 a julho/2026 e, desde agosto de 2026, quase
  todo dia útil (a coleta, aos domingos, traz os 14 dias anteriores) — a ficha diz a data, e `cobertura_liminares()`
  mostra os dias com publicação de cada mês; ausência de um dia não é ausência de decisão.
- **Só o dispositivo.** O relatório e a fundamentação longa ficaram de fora por tamanho; a ficha mostra a janela
  inteira que a base guarda, e o `url` leva ao documento no tribunal.
- **Uma decisão pode ter mais de um tema** (separados por ' · ') e cair em 'outros'.
- **O recorte não é o DJEN inteiro.** Esta base tem o recorte da skill inteiro; o que está fora dele (despacho,
  intimação, matéria não tributária, decisão sem urgência no dispositivo) não está aqui, e a ausência de resultado não
  prova ausência de decisão.
- **LGPD:** os dispositivos citam nomes de partes. Pseudonimize pessoas físicas em texto que circule fora do
  escritório.
