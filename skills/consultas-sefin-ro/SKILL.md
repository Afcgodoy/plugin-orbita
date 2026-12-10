---
name: consultas-sefin-ro
description: >-
  consultas da SEFIN-RO: 230 manifestações da Gerência de Tributação (GETRI/CRE) da Secretaria de Finanças de Rondônia
  — 185 Pareceres (a resposta à consulta de um contribuinte), 19 Pareceres Normativos e 26 Informações Fiscais —, a
  interpretação da Fazenda para casos concretos, com ementa, data, tributo, autor e texto integral. Use SEMPRE que
  perguntarem como a SEFIN-RO interpreta a legislação do ICMS (substituição tributária, DIFAL, crédito presumido,
  diferimento, isenção, Área de Livre Comércio de Guajará-Mirim, Zona Franca de Manaus...), do ITCD ou do IPVA, pedirem
  parecer da GETRI ou da SEFIN-RO ou citarem o número dele. Responda A PARTIR DESTA BASE, citando tipo, número, ano e
  data.
---

# Consultas da SEFIN-RO

Base com as **manifestações da SEFIN-RO em consulta**: 230 documentos da Gerência de Tributação (GETRI) da
Coordenadoria da Receita Estadual — 185 Pareceres (1998–2024), 19 Pareceres Normativos (2002–2026) e 26 Informações
Fiscais (1998–2019), atualizada no servidor do Orbita. Por década: 1990–1999 (15), 2000–2009 (113), 2010–2019 (77),
2020–2029 (17); 8 sem data no texto. Responda **a partir desta base**, citando o tipo, o número e o ano (`Parecer
72/2006`, `Parecer Normativo 46/2026`) e a data.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ro`, `obter_ro` e `cobertura_ro`, sempre com
`base="consro"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFIN-RO**: a lista "Consultoria Tributária" do portal (www.sefin.ro.gov.br, os PDFs dos pareceres,
pareceres normativos e informações fiscais) e as mesmas categorias no Sistema de Legislação
(legislacao.sefin.ro.gov.br); o mesmo parecer nos dois lugares vem uma vez, com os dois links (`url` e `url_sistema`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ro(base="consro", texto="substituicao tributaria")` |
| Os normativos mais novos | `pesquisar_ro(base="consro", tipo="Parecer Normativo", ordem="recente")` |
| Um tributo | `pesquisar_ro(base="consro", texto="diferimento", tributo="ICMS")` |
| Um pelo número | `obter_ro(base="consro", documento="Parecer 72/2006")` (ou `"72/2006"`, `"PN 46/2026"`, `"IF 4/2014"`) |
| Frase exata | `texto='"energia eletrica"'` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_ro(base="consro")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_ro` com o identificador.
`sem=["palavra"]` exclui os documentos que a têm.

Filtros desta base: `tipo` (`Parecer`, `Parecer Normativo`, `Informação Fiscal`), `tributo` (ICMS (179), ITCD (7), IPVA
(3), Taxas (1), ICMS; IPVA; ITCD (1), ICMS; IPVA (1)), `assunto` (o assunto escrito no parecer, quando há: trecho),
`orgao` e `numero` (valor inteiro; a numeração recomeça a cada ano e cada tipo tem a sua: junte `ano` e `tipo`).
`numero` compara o valor inteiro; os outros aceitam trecho (`tipo="Parecer"` pega também os Pareceres Normativos).
`ano` recorta pela data do parecer. A ficha traz também o **autor** (quem assina, quando o texto o diz). `obter_ro`
aceita `"72/2006"` (tenta os três tipos), `"PN 46/2026"` e `"IF 4/2014"`.

## Como ler

- **O Parecer é a interpretação da Fazenda de Rondônia para o caso do consulente** (a consulta da Lei 688/1996, arts. 67
  a 70): responde a quem consultou, sob a norma da época — muitos citam o RICMS de 1998 (Decreto 8.321/1998), substituído
  pelo de 2018 (Decreto 22.721/2018). Confira o dispositivo em `orbita-fiscal:legislacao-tributaria-rondonia` antes de aplicar a outro
  caso.
- **O Parecer Normativo** orienta todos; a **Informação Fiscal** responde a outra unidade da SEFIN.
- **Não vincula o TATE nem o Judiciário.**

## Limites

- **Só o que a SEFIN publica**: a lista do portal e as mesmas categorias do Sistema de Legislação (202 estão nos dois).
  É uma seleção: a GETRI não publica todos os pareceres que emite, e há anos sem nenhum. A consulente às vezes vem
  nomeada no texto.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-rondonia`. Como o TATE decidiu o mesmo tema:
  `orbita-fiscal:acordaos-tate-ro` e `orbita-fiscal:decisoes-primeira-instancia-ro`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
