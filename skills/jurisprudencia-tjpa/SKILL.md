---
name: jurisprudencia-tjpa
description: >-
  jurisprudência do TJPA (Tribunal de Justiça do Pará): 55.631 decisões de 10/2005 a 09/2026, com ementa integral,
  classe, órgão julgador, relator, datas e número do processo, pesquisáveis por texto e por filtro. Recorte tributário.
  Use SEMPRE que perguntarem como o TJPA (Tribunal de Justiça do Pará) decide um tema, pedirem acórdão, ementa,
  precedente ou jurisprudência desse tribunal, citarem número de processo dele, ou tratarem de Pará, Belém. Acione mesmo
  sem o nome do tribunal: se a dúvida é como esse tribunal aplicou a norma, responda A PARTIR DESTA BASE, não de memória
  nem da web, e cite classe, número do processo, órgão julgador, relator e data.
---

# Jurisprudência do TJPA (Tribunal de Justiça do Pará)

Base com **55.631 decisões tributárias de 10/2005 a 09/2026** do TJPA, atualizada toda semana no servidor do Orbita. Responda **a partir desta base**. Cite sempre classe, número do processo, órgão julgador, relator e data — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_tj`, `obter_decisoes_tj` e `cobertura_tj`, sempre com `tribunal="tjpa"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

## Como pesquisar

`pesquisar_tj(tribunal="tjpa", texto="execucao fiscal prescricao")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_tj(tribunal="tjpa", texto="execucao fiscal prescricao")` |
| Frase exata | `texto='"prescricao intercorrente"'` |
| Excluir termo | `texto="icms", sem=["penal"]` |
| Um período | `texto="iptu", ano="2026"` (ou `"2020-2026"`) |
| Um órgão | `texto="icms", orgao="Desembargadora EZILDA PASTANA MUTRAN"` |
| Uma turma | `texto="icms", instancia="Turma de Direito Público"` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| Um julgado por processo | `texto="icms", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as decisões de um processo | `obter_decisoes_tj(tribunal="tjpa", processo="0440698-30.2016.8.14.0301")` |
| O que a base cobre (períodos, órgãos, filtros) | `cobertura_tj(tribunal="tjpa")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `execucao` encontra `execução`.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos,
a busca recua sozinha para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas
as de ligação ("como", "decide", "tribunal"); os que casaram com todas vêm **primeiro** e o resto sai por relevância,
com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos casaram com tudo e quais palavras
entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true` desliga o recuo (para
conferir se um termo existe mesmo na base); `amplo=true` o força, inclusive na ordem por data, onde o recuo não entra
sozinho. Ele também não entra quando a consulta traz **número de processo** ou **frase curta entre aspas**. Medido em
10/09/2026 com 120 perguntas de frase inteira por base: a busca estrita achava o documento certo entre os dez
primeiros em 0% dos casos, e a ampla em 80% (nos três primeiros, 67%).

Filtros desta base: `orgao`, `relator`, `classe`, `assunto`, `comarca`, `tipo`, `instancia`, `processo`. Todos aceitam trecho, não precisam do valor exato. `ano` recorta o período (`"2025"` ou `"2020-2026"`).

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual a decisão
mais nova sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data.

**O documento recente que não coube na lista vem à parte.** O BM25 é cego à data: medido em 11/09/2026, quando a
resposta certa era **recente** ela ficava fora dos dez primeiros em 37% dos casos. Por isso a resposta traz
`anexo_recentes`: os documentos mais novos bem ranqueados que ficaram de fora. **A lista principal não é reordenada**
— leia o anexo como complemento, não como continuação do ranqueamento. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_decisoes_tj` com o processo. Duplicata idêntica já é
descartada sempre; `um_por_processo=true` deixa um julgado por processo, útil quando o mesmo caso aparece várias
vezes (mérito, embargos, agravo interno).

**Leia o `resultado` antes de citar.** Cada decisão traz o desfecho lido do fim da ementa (provido, desprovido,
parcialmente provido, não conhecido…), com a votação (unânime, por maioria) quando a ementa a declara. Ele existe
porque em metade das ementas o desfecho fica longe do começo: confira-o para não invocar um acórdão contra o próprio
argumento, e confirme no texto integral quando for decisivo. Sem `resultado`, a ementa não declara desfecho
reconhecível (tema sem julgamento, diligência, ementa só temática).

## O que está na base

| | |
|---|---|
| Decisões na base | 55.631 |
| Período | 10/2005 a 09/2026 |
| Recorte | tributário, de todos os anos |
| Total coletado do tribunal (todas as matérias) | 623.221 decisões |
| Campo de data usado no filtro | `data_ref` |
| Campo de texto pesquisado | `ementa` |

A base traz apenas os documentos cuja ementa, assunto ou classe menciona matéria tributária (ICMS, ISS, IPTU, ITBI, ITCMD, IPVA, IPI, IRPJ, CSLL, PIS, Cofins, execução fiscal, dívida ativa, crédito tributário, imunidade, substituição tributária, contribuição previdenciária, auto de infração, repetição de indébito, Simples Nacional, entre outros). É um filtro por palavra, então erra nas duas direções: pega acórdão que só cita o termo de passagem e perde acórdão tributário que não usa nenhum desses termos na ementa.

## Cronologia: a data decide

Jurisprudência não se lê sem data. Ao citar qualquer decisão desta base:

1. **Informe a data de julgamento.** Uma tese de 2019 pode ter sido superada por repetitivo ou repercussão geral
   posterior; a base guarda o que o tribunal decidiu naquele dia, não o que vale hoje.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data; e um mesmo
   processo pode ter vários julgados (embargos de declaração, agravo interno, juízo de retratação). Confira a classe:
   quem decide o mérito é a apelação ou o recurso próprio, não o agravo interlocutório.
3. **Confira a tese vinculante** nas skills `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj` antes de afirmar que a
   posição do tribunal é a atual.

## Hierarquia: onde esta decisão pesa

- **Precedente qualificado prevalece.** Repercussão geral e recurso repetitivo vinculam o tribunal; súmula vinculante
  também. Acórdão local em sentido contrário é argumento fraco e precisa ser sinalizado como tal.
- **Órgão importa.** Câmaras e turmas do mesmo tribunal divergem entre si com frequência. Diga de qual órgão é o
  acórdão, e quando houver divergência interna, diga que há.
- **Decisão de tribunal não é norma.** Para o texto da norma, use as skills de legislação; para a interpretação do
  fisco, as skills de consulta; para o contencioso administrativo, as de CARF, TIT-SP ou conselhos estaduais.

## Especialidade: a regra específica manda

Antes de responder pela regra geral, procure a regra do caso: o regime do tributo (ICMS, ISS, IPTU, ITBI, ITCMD, IPVA,
IPI, IRPJ, CSLL, PIS/Cofins), o rito (execução fiscal, mandado de segurança, repetição de indébito, embargos), e a
situação do contribuinte (Simples Nacional, imunidade, isenção, regime especial). Combine os termos do caso concreto em
vez de buscar um só: `redirecionamento socio dissolucao` acha mais que `responsabilidade`.

## Limites

- **Ementa, não inteiro teor.** O texto completo fica no portal do tribunal; a resposta traz o endereço quando a fonte
  o publica.
- **Só o que o portal publica.** Decisão sem ementa publicada não está aqui, e a ausência de resultado não prova
  ausência de julgado.
- **Só o recorte tributário.** O que ficou fora do filtro de matéria não está aqui, e a ausência de resultado não
  prova ausência de julgado.
- **⚠ 26% dos documentos não têm `ementa`.** Neste tribunal parte das decisões é publicada sem ementa (em geral monocráticas e acórdãos de turma recursal). São 14.180 de 55.631 documentos. Para esses, pesquise pelo número do processo e leia o inteiro teor no portal.
- **`orgao` é o gabinete do relator; a turma está em `instancia`** (ex.: `instancia="Turma de Direito Público"`). Cite a turma pelo campo `orgao_colegiado` da resposta (ex.: "1ª Turma de Direito Público").
- **LGPD:** as ementas citam nomes de partes. Pseudonimize pessoas físicas em texto que circule fora do escritório.
