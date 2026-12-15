---
name: consultas-sefaz-to
description: >-
  consultas da SEFAZ-TO — FONTE NÃO OFICIAL: 538 respostas da Diretoria de Tributação a consultas tributárias, de 2013 a
  2025, das cópias que o Wayback Machine guardou do site de legislação da SEFAZ-TO (fora do ar) e da reprodução do
  NormasBrasil, com número, processo, consulente, assunto, ementa e texto. Use SEMPRE que perguntarem como a SEFAZ-TO
  interpretou a legislação do ICMS do Tocantins (substituição tributária, crédito presumido, TARE, isenção,
  diferimento, documentos fiscais, Simples Nacional...), do ITCD ou de taxa numa consulta, pedirem resposta a consulta
  do Tocantins ou citarem o número dela. Responda A PARTIR DESTA BASE, avisando que a fonte não é oficial e citando
  número, ano e data.
---

# Consultas da SEFAZ-TO

Base com as **respostas da Diretoria de Tributação (DTRI) da SEFAZ-TO a consultas tributárias**: 538 consultas de 2013
a 2025. Por ano: 2013 (11), 2014 (36), 2015 (64), 2016 (60), 2017 (48), 2018 (30), 2019 (35), 2020 (49), 2021 (62),
2022 (49), 2023 (57), 2024 (35), 2025 (2). A mais recente é a nº 057/2025, de 16/12/2025. Responda **a partir desta base**, citando o número e o ano (`Consulta SEFAZ-TO nº 028/2015`) e a data — e
**dizendo sempre que a fonte não é oficial**.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_to`, `obter_to` e `cobertura_to`, sempre com
`base="consto"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória. Se responderem que a base
`consto` é desconhecida, a base das consultas ainda não está disponível no servidor do Orbita: diga isso ao usuário, em
vez de responder de memória.

**A fonte não é oficial.** As respostas às consultas tributárias só eram publicadas no site de legislação da SEFAZ-TO
(dtri.sefaz.to.gov.br, o "Acervo de consultas"), que saiu do ar; não há publicação oficial delas hoje. O texto desta base
vem de duas fontes não oficiais: as **cópias que o Wayback Machine (web.archive.org) guardou** dessas páginas (capturas
de 25/05/2016 a 31/05/2023) e a **reprodução do NormasBrasil** (normasbrasil.com.br, site privado), que traz as
respostas de 2022 em diante e completa o texto de anos anteriores que o Wayback não arquivou. Cada ficha traz o link
da fonte (`url`), o endereço original quando houver (`url_original`) e a data da captura (`data_captura`).

## FONTE NÃO OFICIAL

**Todos os 538 registros trazem o aviso** na ficha (`obs`), com a fonte de cada um:

```
FONTE NÃO OFICIAL: cópia arquivada no Wayback Machine (web.archive.org) em DD/MM/AAAA; o site da SEFAZ-TO que a
publicava (dtri.sefaz.to.gov.br) não existe mais
FONTE NÃO OFICIAL: reprodução do NormasBrasil (normasbrasil.com.br, site privado), coletada em DD/MM/AAAA; ...
```

Ao usar uma resposta desta base:

- **diga ao usuário que a fonte não é oficial** (cópia arquivada da página da SEFAZ-TO ou reprodução do NormasBrasil,
  conforme o `obs`) e cite como "resposta à consulta nº ..., conforme cópia arquivada" ou "conforme reprodução do
  NormasBrasil", com a data da captura;
- **dê o link da cópia** (`url`) e o endereço original (`url_original`), para o usuário conferir;
- não apresente a resposta como publicação oficial vigente da SEFAZ-TO.

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_to(base="consto", texto="substituicao tributaria")` |
| Um tributo | `pesquisar_to(base="consto", texto='"credito presumido"', tributo="ICMS")` |
| O consulente | `pesquisar_to(base="consto", interessado="Seara", ordem="recente")` |
| Pelo processo | `pesquisar_to(base="consto", processo="2015/6040/502773")` |
| Uma pelo número | `obter_to(base="consto", documento="Consulta SEFAZ-TO nº 028/2015")` (ou `"Consulta 28/2015"`) |
| Os mais novos primeiro | `ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_to(base="consto")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_to` com o identificador.
`sem=["palavra"]` exclui os documentos que a têm.

Filtros desta base: `tributo` (`ICMS` (279), `Multa formal` (5), `ITCD` (2), `ITCD, ICMS` (1), `FECOEP` (1)), `assunto`
(o assunto escrito na resposta: trecho), `interessado` (o consulente), `processo` (`"2015/6040/502773"`), `orgao`,
`tipo` e `numero` (o número da consulta; a numeração recomeça a cada ano: junte `ano`). `numero` compara o valor
inteiro; os outros aceitam trecho. `ano` recorta pela data da resposta. A ficha traz também quem **elaborou** (`autor`) e
quem **homologou** (`homologado_por`) a resposta. `obter_to` aceita o identificador, o número (`"Consulta 28/2015"`) ou
o processo, que traz todos os documentos dele.

## Como ler

- **É a interpretação da Fazenda do Tocantins para o caso do consulente** (Lei 1.288/2001, arts. 74 e seguintes;
  Decreto 3.088/2007): a Diretoria de Tributação responde; não é norma. **Vale sob a norma da época**: muitas citam o
  RICMS e leis já alterados — confira o dispositivo em `orbita-fiscal:legislacao-tributaria-tocantins` antes de aplicar.
- **Não vincula o COCRE nem o Judiciário.**

## Limites

- **Só o que as duas fontes guardaram**: 10 consultas vêm só com a linha da tabela de consultas do ano, sem o texto da
  resposta (a ficha avisa), 76 sem ementa e 12 sem data (ficam fora do `ano` e da ordem por data; a busca por palavra
  as alcança). De 2025 há só 2 respostas: o NormasBrasil ainda não reproduziu as demais.
- **O NormasBrasil às vezes cataloga errado**: a base filtra o que não é consulta da SEFAZ-TO, e a data vem da
  assinatura da resposta (o título do site pode errar o ano). Confira número e data no texto.
- **A ementa** é o trecho destacado antes da exposição; quando a resposta não o tem, vem a da tabela do ano (a ficha
  avisa) ou nada.
- **LGPD:** as consultas trazem o nome do consulente. Pseudonimize pessoas físicas em texto que circule fora do
  escritório.

## Skills vizinhas

- O texto da norma (confira o dispositivo vigente antes de aplicar a resposta): `orbita-fiscal:legislacao-tributaria-tocantins`. Como
  o contencioso decidiu: `orbita-fiscal:acordaos-cocre-to` (COCRE) e `orbita-fiscal:decisoes-primeira-instancia-to`. Os convênios do CONFAZ:
  `orbita-fiscal:legislacao-confaz`.
