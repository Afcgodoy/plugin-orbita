---
name: acordaos-consef-ba
description: >-
  acórdãos do CONSEF (Conselho de Fazenda Estadual da Bahia), o contencioso administrativo tributário baiano: 63.288
  acórdãos de 2002 a 2026 das Juntas de Julgamento Fiscal (JJF, 1ª instância), das Câmaras de Julgamento Fiscal (CJF, 2ª
  instância) e da Câmara Superior, e as súmulas do CONSEF, com ementa, texto, número, órgão, sessão, relator, auto de
  infração ou notificação fiscal, autuado, recurso e resultado. Use SEMPRE que perguntarem como o CONSEF decide um tema
  de ICMS, ITD ou IPVA da Bahia, pedirem acórdão, ementa, súmula ou precedente do Conselho, citarem número de acórdão
  (JJF 0322-03/02, CJF 0142-12/26-VD) ou de auto baiano (269616.0056/24-5), perguntarem se vale recorrer da Junta à
  Câmara, ou tratarem de omissão de saídas, crédito indevido, antecipação parcial, ST, DIFAL, decadência, nulidade ou
  multa na BA. Responda A PARTIR DESTA BASE, citando número, órgão, data e relator.
---

# Acórdãos do CONSEF da Bahia

Base com os **acórdãos do Conselho de Fazenda Estadual da Bahia (CONSEF)**: 63.288 documentos de **01/2002 a 09/2026**
— 1ª instância (41.454), 2ª instância (21.375), Câmara Superior (446), súmula (12) —, atualizada toda semana no servidor
do Orbita. Responda **a partir desta base**. Cite sempre o número (`JJF 0322-03/02`, `CJF 0142-12/26-VD`,
`CS 0040-21/02`, `Súmula CONSEF nº 6`), o órgão (a Junta ou a Câmara), a data da sessão e o relator — é o que permite
ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ba`, `obter_ba` e `cobertura_ba`, sempre com
`base="consefba"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-BA**: os PDFs dos acórdãos que o CONSEF publica no buscador oficial (mbusca.sefaz.ba.gov.br) e as
resoluções das súmulas; cada ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_ba(base="consefba", texto="omissao saidas cartao credito")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ba(base="consefba", texto="omissao saidas cartao credito")` |
| Frase exata | `texto='"antecipacao parcial" decadencia'` |
| Excluir termo | `texto="credito indevido", sem=["energia"]` |
| Um período | `texto="difal", ano="2023-2026"` |
| Só a 2ª instância (Câmaras) | `texto="nulidade", instancia="2ª instância"` |
| As súmulas | `pesquisar_ba(base="consefba", instancia="súmula")` |
| Uma Junta ou Câmara | `texto="arbitramento", orgao="2ª Câmara"` |
| Pelo recurso | `texto="nulidade", recurso="recurso de ofício"` |
| Pelo resultado do lançamento | `texto="cartao", lancamento="improcedente"` |
| Um auto de infração (Junta e Câmara) | `obter_ba(base="consefba", documento="269616.0056/24-5")` (aceita também só os dígitos) ou `pesquisar_ba(base="consefba", auto="269616.0056/24-5")` (como o acórdão escreve, ou um trecho: `"0056/24-5"`) |
| Um contribuinte | `pesquisar_ba(base="consefba", sujeito="MAGAZINE LUIZA")` |
| Um acórdão pelo número | `obter_ba(base="consefba", documento="CJF 0142-12/26-VD")` ou `pesquisar_ba(base="consefba", numero="142", ano="2026")` |
| Uma súmula | `obter_ba(base="consefba", documento="Súmula CONSEF nº 12")` |
| Os mais novos primeiro | `texto="omissao saidas", ordem="recente"` |
| Um julgado por processo | `texto="cartao", um_por_processo=true` |
| O que a base cobre (por ano, instância, órgão, recurso, lançamento) | `cobertura_ba(base="consefba")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos
(e a busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua sozinha
para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que
casaram com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo
`busca_ampla` da resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a
lista se leria como casamento exato. Quando o recuo não entra, o campo `explicacao` diz por quê. `estrito=true`
desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais
novo sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os
documentos mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como
complemento), e `mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os
títulos dos resultados seguintes: para ver um deles, aumente `max` (padrão 10, até 500) ou chame `obter_ba` com o
número.

Cada resultado traz a ementa, o texto inteiro do acórdão (campo `decisao`), a resolução, os metadados e os `avisos`.
`obter_ba` traz um acórdão pelo identificador **exato** da ficha, com os zeros, a sigla e o sufixo como ela escreve
(`CJF 0142-12/26-VD`; sem o `-VD` não acha; a súmula é `Súmula CONSEF nº 12`): na dúvida, procure com `numero` e
`ano` e copie o identificador da resposta.

Filtros desta base: `instancia` (`1ª instância`, `2ª instância`, `Câmara Superior`, `súmula`), `orgao` (3ª Junta de
Julgamento Fiscal, 1ª, 2ª ou 3ª Câmara de Julgamento Fiscal, Câmara Superior), `relator`, `recurso` (recurso
voluntário, recurso de ofício, recurso de ofício e voluntário, representação da PGE/PROFIS, pedido de reconsideração,
recurso de revista, recurso extraordinário, pedido de dispensa de multa...), `comarca` (a origem do auto: a inspetoria
fazendária, `INFAZ IGUATEMI`, `IFEP COMÉRCIO`), `auto` (o auto de infração ou a notificação fiscal, como o acórdão o
escreve — `269616.0056/24-5` — ou um trecho dele; só os dígitos, aqui, não acham: para isso use `obter_ba` com o número do auto), `sujeito` (o autuado), `lancamento` (`procedente`,
`procedente em parte`, `improcedente`, `nulo`, `extinto`, `decisão recorrida anulada`) e `numero` (o número do
acórdão, valor inteiro). Todos menos o número aceitam trecho (`lancamento="procedente"` traz também os "procedente em
parte"). `ano` recorta pelo ano da sessão.

**Leia o `resultado` antes de citar.** Ele é lido da resolução e da ementa: o que se decidiu do **lançamento**
(procedente, procedente em parte, improcedente, nulo, extinto) e, na Câmara, de **cada recurso** (`recurso de ofício
não provido · recurso voluntário provido em parte`: provido, não provido, provido em parte, não conhecido,
prejudicado), e se a decisão foi unânime. **"Decisão recorrida anulada"** é a Câmara que anulou a decisão da Junta e
devolveu o processo para novo julgamento — não é o lançamento nulo: procure, pelo `auto`, a decisão que veio depois.
É leitura de regra: confirme no texto quando for decisivo.

A ficha traz também o **acórdão recorrido** (`acordao_recorrido`: na Câmara, o número da decisão da Junta — o elo entre
as instâncias), o **valor** (o primeiro valor em R$ da resolução: em geral o imposto mantido, não o do auto — a multa
percentual que a resolução aplica à parte, como a do art. 42, II, "d", c/c §1º, quando as saídas foram tributadas, e
as multas por descumprimento de obrigação acessória não entram nele: leia a resolução), a **origem** (a inspetoria) e
o **tipo de lançamento** (`tipo_lancamento`: `auto de infração` ou `notificação fiscal`; a notificação tem `NF` no
número do acórdão). Não há filtro por tipo de lançamento: para separar, leia o campo `tipo_lancamento` de cada
resultado (a notificação de trânsito, de instância única, não se compara a um auto de estabelecimento). Os avisos ⚠
dizem o que a leitura do PDF não resolveu sozinha (o número do arquivo diferente do texto, a data da sessão corrigida,
a resolução que julga o lançamento procedente e dá provimento ao recurso): leia o texto nesses casos.

Versões do mesmo acórdão (a republicação, a versão "CORRIGIDO", com o mesmo número e a mesma ementa) aparecem uma vez,
com a nota de agrupamento.

## A escala do contencioso baiano

- **Junta de Julgamento Fiscal (JJF)**: julga em **1ª instância** a defesa do auto de infração e, em **instância
  única**, a da notificação fiscal (RPAF, Decreto 7.629/1999, art. 176, I; acórdãos `JJF NNNN-0J/AA`, com `NF` quando é
  notificação fiscal: `JJF 0251-02/23NF-VD`).
- **Câmara de Julgamento Fiscal (CJF)**: a 2ª instância (1ª, 2ª e 3ª Câmaras; acórdãos `CJF NNNN-11/AA`, `-12/`,
  `-13/`) — julga o **recurso de ofício** da decisão de Junta favorável ao contribuinte acima do valor de alçada (art.
  169, I, "a"), o **recurso voluntário** do autuado contra a decisão da Junta em processo de **auto de infração** (art.
  169, I, "b"; prazo de **20 dias** da ciência, art. 171) e o **pedido de reconsideração** (art. 169, I, "d"). Da
  notificação fiscal não cabe recurso voluntário (os acórdãos mostram, como vias, a representação da PGE/PROFIS ao
  CONSEF e o mandado de segurança). O sufixo `-VD` marca a sessão virtual (desde 2020).
- **Câmara Superior** (`CS NNNN-21/AA`; o PDF imprime "ACÓRDÃO CJF Nº ...-21/AA", e a ficha diz `CS`): julgava o
  **recurso de revista** (extinto); hoje julga o **recurso extraordinário** da representação da PGE (RPAF, art. 169,
  II, "c") e, em instância única, o **pedido de dispensa ou redução de multa por infração de obrigação principal, ao
  apelo de equidade** (art. 176, III, "c"; não vale para multa por descumprimento de obrigação acessória), e
  aprova as **súmulas** do CONSEF, que pesam mais que o acórdão isolado (12 súmulas nesta base).
- As Juntas são sete (a **7ª JJF** julgou notificações fiscais em 2024 e 2025); a **3ª Câmara** (`-13/`) existiu de
  2012 a 2014.
- Confira os prazos e as alçadas no RPAF em vigor (`orbita-fiscal:legislacao-tributaria-bahia`:
  `referencia_legislacao_ba(nome="Decreto-7629-1999-RPAF", artigo="169")`).
- **Antes de citar a decisão de Junta, procure o acórdão de Câmara do mesmo auto**
  (`obter_ba(base="consefba", documento="<número do auto>")`): ela pode ter sido reformada.
- **Não vincula o Judiciário.** O contribuinte vencido pode ir a juízo (`orbita-fiscal:jurisprudencia-tjba`).

## Cronologia: a data decide

1. **Informe a data da sessão** e a norma da época: a Lei 7.014/1996 e o RICMS mudaram muito (o RICMS/97 valeu até
   31/03/2012); um acórdão antigo aplica a redação de então.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição atual, `ordem="recente"`
   — que ordena só pela data: use termos precisos ou filtros (`instancia`, `recurso`) com ela, senão o mais novo pode
   ser de outro tema.
3. **O mesmo auto pode ter vários acórdãos** (Junta, Câmara, reconsideração, nova decisão depois da anulação):
   `auto` (ou `obter_ba` com o número do auto) traz todos, do mais antigo ao mais novo.

## Limites

- **O texto é o PDF publicado pela SEFAZ-BA** (acórdãos numerados de 2002 a 2026; o texto de alguns dos primeiros traz
  sessão de 2001, em geral o ano digitado errado). Número, órgão, sessão, auto, partes e relator saem do cabeçalho e das
  assinaturas do próprio acórdão, conferidos com o nome do arquivo e com o órgão do cabeçalho: quando o PDF imprime o
  número de outro acórdão (o recorrido, o do ano anterior), vale o do arquivo, e a ficha avisa (⚠) com o número
  impresso — procure-o pela busca livre.
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de autuados (empresas e, às vezes, pessoas físicas) e de autuantes. Pseudonimize
  pessoas físicas em texto que circule fora do escritório.

## Skills vizinhas

- O texto da norma: `orbita-fiscal:legislacao-tributaria-bahia`. A interpretação da Fazenda: `orbita-fiscal:pareceres-sefaz-ba`. O Judiciário
  baiano: `orbita-fiscal:jurisprudencia-tjba`.
