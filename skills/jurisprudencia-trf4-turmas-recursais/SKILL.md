---
name: jurisprudencia-trf4-turmas-recursais
description: >-
  jurisprudência do TRF4 — Turmas Recursais, voto integral (colegiado que não publica ementa): 30.444 decisões de
  08/2011 a 08/2026, com texto integral da decisão, datas e número do processo, pesquisáveis por texto e por filtro.
  Recorte integral. Use SEMPRE que perguntarem como o TRF4 — Turmas Recursais, voto integral (colegiado que não
  publica ementa) decide um tema, pedirem acórdão, ementa, precedente ou jurisprudência desse tribunal, citarem número
  de processo dele, ou tratarem de TRF4, Turmas Recursais, JEF, juizado especial federal, voto integral, Rio Grande do
  Sul, Santa Catarina, Paraná. Acione mesmo sem o nome do tribunal: se a dúvida é como esse tribunal aplicou a norma,
  responda A PARTIR DESTA BASE, não de memória nem da web, e cite número do processo e data.
---

# Jurisprudência do TRF4 — Turmas Recursais, voto integral (colegiado que não publica ementa)

Base com **30.444 decisões de 08/2011 a 08/2026** do TRF4 — Turmas Recursais (o recorte inteiro, sem filtro de
matéria), atualizada no servidor do Orbita a cada nova coleta do voto integral (coleta feita à parte, fora da rotina
semanal). Responda **a partir desta base**. Cite sempre número do processo e data — é o que permite ao usuário
localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_trf`, `obter_decisoes_trf` e `cobertura_trf`, sempre com
`tribunal="trf4tr"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o
Orbita em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o
acesso foi negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

## Como pesquisar

`pesquisar_trf(tribunal="trf4tr", texto="imposto de renda isencao molestia grave")`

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

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `execucao` encontra `execução`; siglas do jargão valem como a expressão
(`st` = substituição tributária).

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

Filtros desta base: `assunto`, `processo`. Todos aceitam trecho, não precisam do valor exato. `ano` recorta o período
pela data de julgamento (`"2025"` ou `"2020-2026"`). Com `texto` vazio e um filtro, a busca lista pelo filtro, do mais
recente para trás.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual a decisão
mais nova sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data.

**O documento recente que não coube na lista vem à parte.** O BM25 é cego à data: medido em 11/09/2026, quando a
resposta certa era **recente** ela ficava fora dos dez primeiros em 37% dos casos (o primeiro documento recente
costuma estar por volta da posição 16). Por isso a resposta traz `anexo_recentes`: os documentos mais novos bem
ranqueados que ficaram de fora, cada um marcado com `anexo_recente`. **A lista principal não é reordenada** — leia o
anexo como complemento, não como continuação do ranqueamento. Quando a decisão mais nova sobre o tema não aparece em
nenhum dos dois, o campo `mais_recente` diz qual é e de quando. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_decisoes_trf` com o processo.

`um_por_processo=true` deixa um julgado por processo, útil quando o mesmo caso aparece várias vezes (mérito, embargos,
agravo interno). Textos idênticos de processos distintos (tema julgado em bloco) vêm agrupados, e o campo
`agrupamento` diz quantos.

Cada ficha traz o **voto inteiro** no campo `texto` (com relatório e fundamentação; costuma passar de 10 mil
caracteres — use `max` baixo), o assunto, a data e o `url` do documento original.

**Leia o `resultado` antes de citar.** Cada decisão traz o desfecho lido do fim da voto (provido, desprovido,
parcialmente provido, não conhecido…), com `· unânime` ou `· por maioria` quando o texto declara a votação. Ele existe
porque em metade das ementas o desfecho fica longe do começo: confira-o para não invocar um acórdão contra o próprio
argumento, e confirme no texto integral quando for decisivo. Sem `resultado`, o texto não declara desfecho
reconhecível (tema sem julgamento, diligência, ementa só temática).

## O que está na base

| | |
|---|---|
| Decisões na base | 30.444 |
| Período | 08/2011 a 08/2026 |
| Recorte | integral — o recorte inteiro |
| Base completa do coletor | 30.444 decisões, 2011-08-04 a 2026-08-31 |
| Campo de data usado no filtro | `data_julgamento` |
| Campo de texto pesquisado | `texto` |

A base traz todas as decisões coletadas, de todos os anos, sem filtro de matéria: a coleta desta fonte já foi feita
por recorte temático.

Os números acima são os da preparação desta skill; a base cresce a cada carga — `cobertura_trf` dá a contagem atual,
decisões por ano e por órgão, e a data da última carga.

## Cronologia: a data decide

Jurisprudência não se lê sem data. Ao citar qualquer decisão desta base:

1. **Informe a data de julgamento.** Uma tese de 2019 pode ter sido superada por repetitivo ou repercussão geral
   posterior; a base guarda o que o tribunal decidiu naquele dia, não o que vale hoje.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data; e um mesmo
   processo pode ter vários julgados (embargos de declaração, agravo interno, juízo de retratação). Confira a classe:
   quem decide o mérito é a apelação ou o recurso próprio, não o agravo interlocutório.
3. **Confira a tese vinculante** nas skills `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj` antes de afirmar que a posição
   do tribunal é a atual.

## Hierarquia: onde esta decisão pesa

- **Precedente qualificado prevalece.** Repercussão geral e recurso repetitivo vinculam o tribunal; súmula vinculante
  também. Acórdão local em sentido contrário é argumento fraco e precisa ser sinalizado como tal.
- **Órgão importa.** As Turmas Recursais divergem entre si e da Turma Regional de Uniformização. Diga de qual órgão é o
  acórdão, e quando houver divergência interna, diga que há.
- **Decisão de tribunal não é norma.** Para o texto da norma, use as skills de legislação; para a interpretação do
  fisco, as skills de consulta; para o contencioso administrativo, as de CARF, TIT-SP ou conselhos estaduais.

## Especialidade: a regra específica manda

Antes de responder pela regra geral, procure a regra do caso: o regime do tributo (ICMS, ISS, IPTU, ITBI, ITCMD, IPVA,
IPI, IRPJ, CSLL, PIS/Cofins), o rito (execução fiscal, mandado de segurança, repetição de indébito, embargos), e a
situação do contribuinte (Simples Nacional, imunidade, isenção, regime especial). Combine os termos do caso concreto
em vez de buscar um só: `redirecionamento socio dissolucao` acha mais que `responsabilidade`.

## Limites

- **O campo pesquisado é `texto`, que é o VOTO.** É o texto que a fonte publica nesse campo, não um resumo oficial nem
  ementa: cite-o como voto, e o endereço do documento original vem em cada resultado (`url`).
- **Só o que o portal publica.** Voto que a fonte não publicou não está aqui, e a ausência de resultado não prova
  ausência de julgado.
- **O recorte não é a base inteira do coletor.** Esta base tem o recorte da skill inteiro, de todos os anos; o que está
  fora dele não está aqui, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os votos citam nomes de partes. Pseudonimize pessoas físicas em texto que circule fora do escritório.
