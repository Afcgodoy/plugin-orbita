---
name: decisoes-primeira-instancia-al
description: >-
  decisões de 1ª instância do contencioso administrativo tributário de Alagoas — o julgador singular da Coordenadoria
  (CJ), hoje Gerência de Julgamento (GJ) da SEFAZ-AL: 7.307 decisões de 2007 a 2026, com ementa, texto, número, data,
  julgador, processo, auto de infração, autuado, autuante e o resultado do lançamento. Use SEMPRE que perguntarem como a
  1ª instância administrativa de Alagoas julga a impugnação de um auto de infração de ICMS, ITCD ou IPVA — omissão de
  saídas, cartão de crédito, crédito indevido, falta de escrituração, substituição tributária, antecipado, denúncia
  espontânea, decadência, nulidade, multa, benefício fiscal —, pedirem decisão singular ou citarem número de decisão
  (CJ 18.621/2012, GJ 74/2022) ou de processo (1500-...). A decisão pode ter sido reformada: confira o acórdão do mesmo
  processo em acordaos-cte-al. Responda A PARTIR DESTA BASE, citando número, data e julgador.
---

# Decisões de 1ª instância do contencioso tributário de Alagoas

Base com as **decisões de 1ª instância do contencioso administrativo tributário de Alagoas**: 7.307 decisões de
**06/2007 a 09/2026** — Coordenadoria de Julgamento (4.351), Gerência de Julgamento (2.932), 1ª instância (24) —,
atualizada toda semana no servidor do Orbita. É o julgador singular que decide a impugnação do auto de infração.
Responda **a partir desta base**, citando o número da decisão (`CJ 18.621/2012`, `GJ 74/2022`), a data e o julgador.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_al`, `obter_al` e `cobertura_al`, sempre com
`base="cjal"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é o portal **GCS da SEFAZ-AL** (gcs2.sefaz.al.gov.br), coletado inteiro; cada ficha traz o link do documento
no portal (`url`).

## Como pesquisar

`pesquisar_al(base="cjal", texto="omissao saidas cartao credito")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_al(base="cjal", texto="omissao saidas cartao credito")` |
| Frase exata | `texto='"levantamento de caixa"'` |
| Um período | `texto="antecipado", ano="2022-2026"` |
| Pelo resultado do lançamento | `texto="falta escrituracao", lancamento="improcedente"` |
| Um processo (todas as decisões dele) | `obter_al(base="cjal", documento="1500.500359/2019")` ou `pesquisar_al(base="cjal", processo="1500.500359/2019")` |
| Um auto de infração | `pesquisar_al(base="cjal", auto="7070700001")` (só os dígitos ou como no documento) |
| Uma decisão pelo número | `obter_al(base="cjal", documento="CJ 18.621/2012")` ou `pesquisar_al(base="cjal", numero="18621")` (sem ponto, todos os anos) |
| Um contribuinte | `pesquisar_al(base="cjal", sujeito="CENCOSUD")` |
| Um julgador | `texto="decadencia", relator="Antonio Carlos"` |
| Os mais novos primeiro | `texto="denuncia espontanea", ordem="recente"` |
| O que a base cobre (por ano, órgão, lançamento) | `cobertura_al(base="cjal")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos
(e a busca não tem frase entre aspas, número nem `ordem`), a busca recua sozinha para a **ampla**: passam a valer os
documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram com todas vêm **primeiro** e
o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos
casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato.
Quando o recuo não entra, o campo `explicacao` diz por quê. `estrito=true` desliga o recuo (para conferir se um termo
existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais
novo sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os
documentos mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como
complemento), e `mais_recente` diz qual é a mais nova sobre o tema e se ela está na lista. A `cauda` lista só os
títulos dos resultados seguintes: para ver um deles, aumente `max` (padrão 10, até 500) ou chame `obter_al` com o
número. `sem=["palavra"]` exclui os documentos que a têm.

Cada resultado traz a ementa, o texto inteiro da decisão, os metadados (julgador, processo, auto, autuado, autuante,
lançamento) e os `avisos`. `obter_al` traz uma decisão pelo identificador **exato** da ficha (com os zeros e a sigla
como ela escreve); na dúvida, use `numero`.

Filtros desta base: `orgao` (Coordenadoria de Julgamento, Gerência de Julgamento), `relator` (o julgador), `processo`,
`auto`, `sujeito` (o autuado), `lancamento` e `numero` (o número da decisão, valor inteiro). `lancamento` e `numero`
exigem o valor exato — `lancamento` aceita `procedente`, `parcialmente procedente`, `improcedente`, `nulo`, `extinto`
(pagamento, decadência, remissão), `prejudicado`, `revelia` (sem impugnação: o lançamento fica mantido) —; os outros
aceitam trecho. ITCD e ITCMD são o mesmo imposto, mas a busca não os junta: rode as duas siglas. `ano` recorta pelo ano
da **data** da decisão, que às vezes difere do ano do número (a ficha avisa): para achar pelo número, `numero` sozinho
ou `obter_al`. A GJ usou duas numerações: a contínua da antiga Coordenadoria (`GJ 22.472/2024`) e, desde 2022, a
reiniciada a cada ano (`GJ 74/2022`).

**Leia o `resultado` antes de citar.** É o desfecho do lançamento lido do "julgo ..." da conclusão (procedente,
parcialmente procedente, improcedente, nulo, extinto, prejudicado); a frase-padrão sobre a dispensa do reexame "da
parte julgada improcedente" não conta. Nulidade formal e material não se distinguem aqui: leia a ementa. É leitura de
regra: confirme no texto quando for decisivo.

**Decisão em recurso e decisão retificadora.** O pedido de revisão do procedimento especial e a correção de erro
material geram documentos com numeração própria (no e-PAT, "Decisão em Recurso nº 002/2026"; antes, com o número da
decisão revista), que coincide com a das decisões: o identificador diz qual é (`GJ 2/2026 (decisão em recurso)`) e a
ficha diz qual decisão foi revista quando o texto a cita. O `resultado` dela é o do **pedido de revisão** (não
conhecido, provido, não provido), não o do lançamento, que a decisão original julgou.

## Onde esta decisão pesa

- **É a 1ª instância administrativa.** A decisão contrária à Fazenda acima da alçada sobe em **reexame necessário** ao
  CTE/TATE, e o contribuinte pode interpor **recurso ordinário**: antes de citar, procure o acórdão do mesmo processo
  em `orbita-fiscal:acordaos-cte-al` — por `processo` (o número como na decisão) e também por `auto` (só os dígitos), porque o CTE às
  vezes escreve o processo de outro jeito: `pesquisar_al(base="cteal", auto="<só os dígitos do auto>")`. Não achar o acórdão não
  prova que não houve recurso.

## Cronologia

1. **Informe a data da decisão** e a norma da época; com texto, a ordem é por relevância — para a posição atual,
   `ordem="recente"`.
2. **A Coordenadoria (CJ) virou Gerência de Julgamento (GJ)**; o julgador muda com o tempo: `relator` mostra como cada
   um decide.
3. **Multa:** vale a redação da data do fato, salvo a lei posterior mais benéfica (CTN, art. 106, II, "c").
4. **O processo** vai numa forma única (`1500-007611/2008`, com 6 dígitos no meio e o ano com 4), a mesma do CTE, e
   `auto` compara só os dígitos.
- **Não vincula ninguém além do caso**: a orientação da Fazenda está nas Soluções de Consulta
  (`orbita-fiscal:solucoes-consulta-sefaz-al`).

## Limites

- **O texto é o do documento publicado no portal** (PDF em quase todas): número, processo, autuado, autuante e julgador
  saem do cabeçalho do próprio documento (o julgador, quando falta o rótulo, da assinatura); a data, do fecho
  ("Maceió, dd de mês de aaaa"), da assinatura digital ou da listagem do portal. A marca d'água da assinatura digital
  (nome e CPF do julgador intercalados no texto do PDF) é retirada, e o CPF que sobra no texto vai mascarado.
- **Só o que o portal publica**, e a ausência de resultado não prova ausência de decisão.
- **LGPD:** as decisões citam nomes de autuados e de autuantes. Pseudonimize pessoas físicas em texto que circule fora
  do escritório.

## Skills vizinhas

- O acórdão do CTE/TATE no mesmo processo (reexame necessário, recurso ordinário): `orbita-fiscal:acordaos-cte-al`. O texto da norma:
  `orbita-fiscal:legislacao-tributaria-alagoas`. A orientação da Fazenda: `orbita-fiscal:solucoes-consulta-sefaz-al`. O Judiciário alagoano:
  `orbita-fiscal:jurisprudencia-tjal`.
