---
name: acordaos-ccmg
description: >-
  jurisprudência do CCMG (Conselho de Contribuintes de Minas Gerais): 40.590 acórdãos de 04/1999 a 09/2026, com ementa,
  Câmara, PTA, datas e a DECISÃO integral de todos (fundamentação, razões de decidir), pesquisáveis por texto e por
  filtro. Use SEMPRE que perguntarem como o CCMG decide um tema de ICMS ou taxa estadual mineira, pedirem acórdão,
  ementa, precedente ou jurisprudência do Conselho, citarem número de acórdão (ex.: 25.182/26/1ª) ou de PTA, ou
  tratarem de Minas Gerais, ICMS mineiro, auto de infração, crédito de ICMS, substituição tributária, diferimento,
  crédito presumido, mercadoria desacobertada, responsabilidade tributária, multa isolada, decadência, Câmara
  Especial, recurso de revisão, fundamentação, voto. Acione mesmo sem o nome do Conselho: se a dúvida é como o
  contencioso administrativo mineiro aplicou a norma, responda A PARTIR DESTA BASE, não de memória nem da web, e cite
  número do acórdão, Câmara e data.
---

# Jurisprudência do CCMG (Conselho de Contribuintes de Minas Gerais)

Base com **40.590 decisões de 04/1999 a 09/2026**, atualizada toda noite no servidor do Orbita. Responda **a partir
desta base**. Cite sempre número do acórdão, Câmara e data — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_acordaos_ccmg`, `obter_acordao_ccmg` e
`cobertura_ccmg`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

**A decisão integral de todos.** A ementa do Conselho é um cabeçalho temático, e a fundamentação está na seção DECISÃO
do acórdão (15,5 mil caracteres em média). Aqui a busca varre a decisão integral dos 40.575 acórdãos que a têm, de
1999 a 2026.

## Como pesquisar

`pesquisar_acordaos_ccmg(texto="credito presumido cafe")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_acordaos_ccmg(texto="credito presumido cafe")` |
| Frase exata | `pesquisar_acordaos_ccmg(texto='"substituicao tributaria"')` |
| Um período | `pesquisar_acordaos_ccmg(texto="decadencia", ano="2026")` ou `ano="2020-2026"` |
| Uma Câmara | `pesquisar_acordaos_ccmg(texto="credito icms", orgao="CE")` (ou `"1ª"`, `"2ª"`, `"3ª"`) |
| Pelo PTA | `pesquisar_acordaos_ccmg(texto="", pta="01.004164181-11")` |
| Um acórdão pelo número | `obter_acordao_ccmg(numero="25.182/26/1ª")` |
| A decisão inteira em cada resultado | `pesquisar_acordaos_ccmg(texto="issqn", decisao_integral=true, max=3)` |
| Os mais novos primeiro | `pesquisar_acordaos_ccmg(texto="icms", ordem="recente")` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_ccmg()` |

`texto` é obrigatório: para listar só por filtro (PTA, Câmara, ano), passe `texto=""` — a lista sai por data.

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos são indiferentes: `execucao` encontra `execução`. Sigla e expressão do jargão valem juntas (`st` =
substituição tributária, `mva`, `difal`). Para excluir um termo não há parâmetro: refine com palavras ou frases mais
específicas.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos,
a busca recua sozinha para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas
as de ligação ("como", "decide", "tribunal"); os que casaram com todas vêm **primeiro** e o resto sai por relevância,
com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos casaram com tudo e quais palavras
entraram — **diga isso ao usuário**. `estrito=true` desliga o recuo; `amplo=true` o força. Ele não entra quando a
consulta traz **número** ou **frase curta entre aspas**.

**Ordenação.** Com `texto` o padrão é **relevância**: vem primeiro o acórdão em que os termos pesam mais (a ementa
pesa mais que a decisão), não o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data. Numa consulta só
de filtro, sem texto, o padrão é a data.

**O documento recente que não coube na lista vem à parte**, em `anexo_recentes`; a lista principal não é
reordenada. `mais_recente` diz qual é o acórdão mais novo que casou e onde ele está; a `cauda` lista só os números
dos resultados seguintes (para ver um deles, aumente `max` ou abra-o com `obter_acordao_ccmg`).

Ementas idênticas (processos distintos julgados em bloco) saem agrupadas, e o campo `agrupamento` diz quantas foram
omitidas; para achar os outros processos do bloco, filtre por ano e Câmara ou abra os números da `cauda`.

O `decisao_trecho` de cada resultado é a **passagem da DECISÃO que casou** com a busca. `decisao_integral=true` traz a
decisão inteira em cada resultado; `obter_acordao_ccmg` traz a ementa, a decisão integral, o desfecho, o PTA, as datas
e os links do PDF e do vídeo da sessão.

Cada resultado traz o **`resultado`** — o desfecho lido do fim da ementa (exigências canceladas, lançamento
procedente, impugnação parcialmente procedente, recurso não conhecido…), com `· unânime` ou `· por maioria` quando a
ementa declara a votação. Quando termina em **`(pela decisão)`**, a ementa não declarou o desfecho e ele foi lido da
decisão. Leia-o antes de citar, para não invocar um acórdão contra o próprio argumento.

## Cronologia: a data decide

Jurisprudência não se lê sem data. Ao citar qualquer decisão desta base:

1. **Informe a data de julgamento.** A data de referência é a da sessão; na falta dela (acórdãos antigos), a da publicação — o campo `data_ref_campo` diz qual das duas é.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data.
3. **Confira a norma e a tese vinculante**: a redação do RICMS pode ter mudado desde o julgamento, e o Judiciário pode
   ter firmado tese contrária (`orbita-fiscal:jurisprudencia-stf`, `orbita-fiscal:jurisprudencia-stj`).

## Hierarquia: onde esta decisão pesa

- **A escala do Conselho não é a do Judiciário.** As Câmaras de Julgamento (1ª, 2ª e 3ª) decidem o contencioso administrativo; a **Câmara Especial** (`CE`) julga o **recurso de revisão**, cabível por divergência jurisprudencial (art. 163, II, do RPTA, Decreto nº 44.747/2008). A sigla `CS` é a Câmara Superior, estrutura anterior à Especial, e só aparece em 1999.
- **Divergência entre Câmaras existe e importa.** Diga de qual Câmara é o acórdão. Decisão da Câmara Especial prevalece sobre a da Câmara de Julgamento; duas Câmaras em sentido oposto, sem revisão, significam que a questão está aberta no Conselho.
- **A decisão do Conselho não vincula o Judiciário.** Ela encerra o contencioso administrativo. O contribuinte vencido pode ir a juízo, e para a jurisprudência judicial mineira valem `orbita-fiscal:jurisprudencia-tjmg-tributario` e `orbita-fiscal:jurisprudencia-trf6`.
- **Só ICMS e taxas estaduais de MG.** Tributo federal não é do Conselho: para contencioso administrativo federal use `orbita-fiscal:jurisprudencia-carf`, e para o Judiciário federal os TRFs.
- O texto da norma mineira está em `orbita-fiscal:legislacao-tributaria-mineira` e a interpretação da SEF/MG em `orbita-fiscal:consultas-contribuinte-icms-mg`; para a jurisprudência judicial mineira, `orbita-fiscal:jurisprudencia-tjmg-tributario` e `orbita-fiscal:jurisprudencia-trf6`.

## Limites

- **A ementa do Conselho é um cabeçalho temático, não um resumo do julgado.** Tem 781 caracteres em média e nomeia a matéria ("CRÉDITO PRESUMIDO – CAFÉ"), sem a fundamentação. Por isso a busca também varre a **decisão integral** (seção DECISÃO do acórdão) com peso menor que o da ementa no ranking. Cite a decisão como razões de decidir; o PDF oficial vem em cada resultado (`url_pdf`).
- **Só o que o portal publica.** Decisão sem ementa publicada não está aqui (166 acórdãos antigos têm só a decisão), e
  a ausência de resultado não prova ausência de julgado. 15 acórdãos não têm texto extraível do PDF: só a ementa.
- **LGPD:** as ementas citam nomes de partes. Pseudonimize pessoas físicas em texto que circule fora do escritório.
