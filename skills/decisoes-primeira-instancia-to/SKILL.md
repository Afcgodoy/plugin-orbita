---
name: decisoes-primeira-instancia-to
description: >-
  sentenças de 1ª instância do CAT do Tocantins (Contencioso Administrativo-Tributário da SEFAZ-TO): 225 sentenças
  publicadas de 01/2026 a 08/2026, com processo, auto de infração, sujeito passivo, resultado (procedente, procedente em
  parte, improcedente, nulo, extinto), julgador e data. Use SEMPRE que perguntarem como o julgador de 1ª instância do
  Tocantins decidiu uma impugnação de auto de infração de ICMS, FECOEP ou multa formal, pedirem sentença ou decisão de
  primeira instância da SEFAZ-TO, citarem número de processo (2020/6180/500131) ou de auto (2021/000979), ou tratarem de
  nulidade, decadência ou procedência do lançamento no Tocantins. Responda A PARTIR DESTA BASE, citando processo, data e
  julgador.
---

# Sentenças de 1ª instância do CAT/TO

Base com as **sentenças de 1ª instância do Contencioso Administrativo-Tributário do Tocantins (CAT, SEFAZ-TO)**: 225
sentenças, as que o portal publicou de 01/2026 a 08/2026, atualizada no servidor do Orbita. Por resultado: procedente
(103), procedente em parte (55), nulo (26), improcedente (23), extinto (17), (não identificado) (1). Responda **a partir
desta base**, citando o processo (`Sentença CAT/TO — Processo 2020/6180/500131`), a data e o julgador.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_to`, `obter_to` e `cobertura_to`, sempre com
`base="primto"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é o **portal da SEFAZ-TO**: os PDFs da página "Sentenças de primeira instância" do Contencioso
Administrativo-Tributário (to.gov.br/sefaz, por mês; os arquivos em central.to.gov.br); cada ficha traz o link do
original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_to(base="primto", texto="nulidade")` |
| Pelo resultado (valor inteiro) | `pesquisar_to(base="primto", texto="nulidade", resultado="improcedente")` |
| Um julgador | `pesquisar_to(base="primto", julgador="Luiz Lopes de Souza", ordem="recente")` |
| O sujeito passivo | `pesquisar_to(base="primto", parte="Bunge")` |
| Um auto (e o acórdão no COCRE) | `pesquisar_to(base="primto", auto="2021/000979")` ou `obter_to(base="primto", documento="auto 2021/000979")` |
| Uma pelo identificador | `obter_to(base="primto", documento="Sentença CAT/TO — Processo 2020/6180/500131")` |
| A numerada, pelo número | `obter_to(base="primto", documento="Sentença 21/2026")` |
| Frase exata | `texto='"credito presumido"'` |
| Os mais novos primeiro | `ordem="recente"` |
| O que a base cobre (resultados, julgadores, meses) | `cobertura_to(base="primto")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e
a busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora da lista (a lista principal não é reordenada — leia o anexo como
complemento); `mais_recente` aponta o mais novo sobre o tema quando ele não está entre os mostrados. A `cauda` lista só
os títulos dos resultados seguintes: para ler um deles, aumente `max` (padrão 10) ou chame `obter_to` com o
identificador. `sem=["palavra"]` exclui os documentos que a têm.

Filtros desta base: `resultado` (`procedente`, `procedente em parte`, `improcedente`, `nulo`, `extinto`: valor
inteiro), `auto` (o número do auto de infração como a ficha o escreve, `"2021/000979"`, valor inteiro), `processo`
(`"2021/6860/501114"`), `parte` (o sujeito passivo), `julgador`, `tributo` (`ICMS`, `Multa formal`, `FECOEP`, `Taxa`),
`orgao` e `tipo`. `ano` recorta pela data da sentença (2 sem data no texto ficam fora dele). A ficha traz também o
**mês de publicação** no portal.

**O identificador** é o processo (`Sentença CAT/TO — Processo 2020/6180/500131`); as sentenças numeradas no PDF levam o
número (`Sentença CAT/TO nº 021/2026`) e as sem processo legível, o nome do arquivo. `obter_to` aceita também o número
(`"Sentença 21/2026"`), o processo (`"2020/6180/500131"`) ou o auto (`"auto 2021/000979"`).

## Como ler

- **É a 1ª instância** do contencioso tocantinense (Lei 1.288/2001): o julgador do CAT decide a impugnação do auto de
  infração. Da sentença contrária à Fazenda cabe **reexame necessário** e da do contribuinte vencido, **recurso
  voluntário** ao COCRE (`orbita-fiscal:acordaos-cocre-to`). **Antes de citar, procure o mesmo auto lá**
  (`pesquisar_to(base="cocreto", auto="...")`).
- **O resultado é lido da decisão**: confira no texto quando for decisivo. Não vincula o COCRE nem o Judiciário.

## Limites

- **Só as sentenças que o portal publica**: as de 01/2026 a 08/2026 (a página "Sentenças de primeira instância" começa
  em 2026; algumas são de julgamentos de 2025). As anteriores não são publicadas.
- **Quase nenhuma sentença tem ementa** (8 de 225): a busca vai pelo texto inteiro.
- **LGPD:** as sentenças citam nomes de contribuintes: pseudonimize pessoas físicas em texto que circule fora do
  escritório.

## Skills vizinhas

- O acórdão do COCRE no mesmo auto (o reexame necessário ou o recurso voluntário): `orbita-fiscal:acordaos-cocre-to`. O texto da
  norma: `orbita-fiscal:legislacao-tributaria-tocantins`.
