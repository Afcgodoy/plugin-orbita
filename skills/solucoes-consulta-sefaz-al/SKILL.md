---
name: solucoes-consulta-sefaz-al
description: >-
  Soluções de Consulta da SEFAZ-AL (Secretaria da Fazenda de Alagoas): 289 pareceres de 2005 a 2026 da Gerência (antes
  Diretoria) de Tributação em consultas de contribuintes, com o número do parecer, a data, o tributo, a ementa, a
  resposta (a conclusão do parecer) e o texto integral, anonimizados pela SEFAZ. Use SEMPRE que perguntarem como a
  Fazenda de Alagoas interpreta a legislação, qual a posição da SEFAZ-AL, pedirem parecer ou consulta fiscal de Alagoas,
  ou tratarem de ICMS, ITCD, IPVA, FECOEP, substituição tributária, antecipado, crédito presumido, isenção, regime
  especial ou benefício fiscal em AL. A resposta vale para o caso concreto, sob a norma da época: confira a legislação
  vigente em legislacao-tributaria-alagoas. Responda A PARTIR DESTA BASE, citando número e data do parecer.
---

# Soluções de Consulta da SEFAZ-AL

Base com as **Soluções de Consulta da SEFAZ-AL**: 289 pareceres de **08/2005 a 10/2026** — ICMS (267), ITCD (9),
(não identificado) (7), IPVA (3), taxas (3) —, atualizada toda semana no servidor do Orbita. É a interpretação da
Fazenda de Alagoas, em resposta à consulta de um contribuinte. Responda **a partir desta base**, citando o número do
parecer (`Parecer GTR 76/2021`) e a data.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_al`, `obter_al` e `cobertura_al`, sempre com
`base="consal"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é o portal **GCS da SEFAZ-AL** (gcs2.sefaz.al.gov.br), coletado inteiro; cada ficha traz o link do documento
no portal (`url`).

## Como pesquisar

`pesquisar_al(base="consal", texto="fecoep combustiveis")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_al(base="consal", texto="fecoep combustiveis")` |
| Frase exata | `texto='"credito presumido"'` |
| Um tributo | `texto="isencao", tributo="IPVA"` |
| Confirmar que o tema não existe | `texto='"cartao de credito"', estrito=true` (sem o recuo à busca ampla) |
| Um período | `texto="substituicao tributaria", ano="2023-2026"` |
| Um parecer pelo número | `pesquisar_al(base="consal", numero="76")` (todos os anos) ou `obter_al(base="consal", documento="Parecer GTR 76/2021")` |
| O que reviu ou anulou um parecer | `pesquisar_al(base="consal", texto='"454/2025"')` (os pareceres posteriores que o citam) |
| Os mais novos primeiro | `texto="antecipado", ordem="recente"` |
| O que a base cobre (por ano, tributo) | `cobertura_al(base="consal")` |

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
complemento), e `mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os
títulos dos resultados seguintes: para ver um deles, aumente `max` (padrão 10, até 500) ou chame `obter_al` com o
identificador. `sem=["palavra"]` exclui os documentos que a têm.

`obter_al` traz um parecer pelo identificador **exato** da ficha (com a sigla como ela escreve); na dúvida, use
`numero`.

Filtros desta base: `tributo` (ICMS, IPVA, ITCD, taxas; os sem tributo identificado ficam fora do filtro), `orgao`
(Gerência de Tributação, Diretoria de Tributação) e `numero` (o número do parecer, valor inteiro). `ano` recorta pelo
ano da **data** do parecer, que pode diferir do ano do número (a ficha avisa): para achar pelo número, use `numero`
sozinho (`numero="661"`, sem o ano).

Cada ficha traz a **ementa** (começando pelo número da Solução de Consulta, "[Solução de Consulta 60/2026]", quando o
portal o dá — `texto='"Solução de Consulta 60/2026"'` acha), o texto integral e, no campo `resposta`, a conclusão
inteira do parecer (276 dos 289: a seção CONCLUSÃO, o "Ante o exposto, opina-se que se responda..." ou os parágrafos
antes do "É o parecer"). Leia a resposta inteira antes de citar: ela costuma responder quesito por quesito.

## Onde este parecer pesa

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época: orienta, mas a legislação pode ter
  mudado depois — confira o dispositivo em `orbita-fiscal:legislacao-tributaria-alagoas`.
- **Não vincula o Judiciário nem o contencioso**: o CTE/TATE pode decidir de outro modo (`orbita-fiscal:acordaos-cte-al`), e decisão
  posterior do STF ou do STJ supera o parecer (ITCD sobre PGBL/VGBL, por exemplo).
- **Um parecer posterior pode anular, rever ou ratificar o anterior.** A ficha avisa quando a base tem o posterior
  (**⚠ anulado pelo Parecer GTR 43/2026**; o carimbo "PARECER NULO" no alto do documento também). Antes de citar um
  parecer, procure o número dele entre aspas (`texto='"454/2025"'`) para achar o que o reviu.
- **A consulta pode ser ineficaz** (art. 57 da Lei 6.771/2006): o parecer diz quando é o caso.

## Limites

- **O texto é o PDF publicado no portal**, em geral anonimizado pela SEFAZ (xxxx no lugar do consulente, do processo,
  do endereço e, muitas vezes, do próprio número do parecer; alguns poucos saíram sem a anonimização). O número vem
  então do nome do arquivo do portal ("PAR 43-26"); quando o cabeçalho traz o número, vale o do cabeçalho. Quando o
  cabeçalho e o arquivo divergem, ou quando o ano do número não bate com a data (o arquivo "PAR 278-24" de um parecer
  de 2025), a ficha avisa; quando falta nos dois, o identificador é "Parecer sem número (data)". O despacho que
  esclarece um parecer leva o número dele, com "(despacho)" no identificador. Há números repetidos na fonte: a ficha
  avisa — cite pelo processo e pela data.
- **A data é a da assinatura** quando o parecer a traz; sem ela, a da publicação no portal (a ficha diz).
- **Só o que o portal publica**: parecer não publicado não está aqui.

## Skills vizinhas

- O texto da norma: `orbita-fiscal:legislacao-tributaria-alagoas`. Como o contencioso decidiu o tema: `orbita-fiscal:acordaos-cte-al` e
  `orbita-fiscal:decisoes-primeira-instancia-al`. Convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
