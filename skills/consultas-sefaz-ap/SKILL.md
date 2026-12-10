---
name: consultas-sefaz-ap
description: >-
  consultas da SEFAZ-AP: o Ementário de Consulta Tributária da Coordenadoria de Tributação, 104 pareceres dos
  exercícios de 2021 e 2022 (o número do parecer, o assunto, o resumo da consulta e o da resposta), a interpretação da
  Fazenda do Amapá para casos concretos. Use SEMPRE que perguntarem como a SEFAZ-AP interpreta a legislação do ICMS
  (restituição de ICMS-ST, crédito, crédito presumido, importação por conta e ordem, Corredor de Importação, isenção,
  cesta básica, regime especial...), pedirem parecer ou consulta da SEFAZ-AP ou citarem o número dele
  (2022.01.05.00013). Responda A PARTIR DESTA BASE, citando o número do parecer.
---

# Consultas da SEFAZ-AP

Base com o **Ementário de Consulta Tributária da SEFAZ-AP**: 104 pareceres da Coordenadoria de Tributação, por
exercício: 2021 (51), 2022 (53), atualizada no servidor do Orbita. Responda **a partir desta base**, citando o número do
parecer (`Parecer 2022.01.05.00013`).

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ap`, `obter_ap` e `cobertura_ap`, sempre com
`base="consap"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AP**: os dois PDFs do Ementário de Consulta Tributária (os exercícios de 2021 e 2022, na pasta
Benefícios Fiscais / EMENTÁRIO DE PARECERES / CONSULTA TRIBUTÁRIA do SIGDOC), lidos linha a linha da tabela; cada ficha
traz o link do PDF (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ap(base="consap", texto="restituicao substituicao")` |
| Um assunto do ementário | `pesquisar_ap(base="consap", assunto="Restituicao de icms")` |
| Frase exata e palavra | `pesquisar_ap(base="consap", texto='importacao "conta e ordem"')` |
| Um parecer pelo número | `obter_ap(base="consap", documento="Parecer 2022.01.05.00013")` (ou `"2022.01.05.00013"`, `"13/2022"`) |
| O que a base cobre | `cobertura_ap(base="consap")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase exata.
Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural, masculino e
feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão listas
diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e
a busca não combina uma frase entre aspas com outras palavras, nem traz número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais. A
resposta pode trazer `anexo_recentes` (os pareceres mais novos bem ranqueados que ficaram de fora; a lista principal não
é reordenada); a `cauda` lista só os títulos dos resultados seguintes: para ver um deles, aumente `max` ou chame
`obter_ap`.

Cada resultado traz o `titulo`, o `identificador`, a ementa (aqui, a resposta), o texto onde casou e o link (`url`);
`max` muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_ap` traz o
resumo inteiro da consulta e da resposta.

Filtros desta base: `assunto` (o assunto da linha do ementário, trecho: `Restituicao de icms` (46), `Aplicacao
legislacao tributaria` (31), `Credito` (9), `Substituicao tributaria` (8), `Devolucao de venda/aprov. de credito` (3),
`Isencao` (3), `Incidencia` (1), `Isencao de icms combustivel` (1), `Outros` (1), `Reducao de base de calculo` (1)),
`tributo` (`ICMS` (103), `ITCMD` (1)), `orgao` e `tipo`. Não há filtro de número: o parecer se acha por `obter_ap`
(`documento="2022.01.05.00013"`, ou o sequencial e o exercício, `"13/2022"`). **As consultas não têm data** (o
ementário não a traz): `ano` recorta pelo ano do número do parecer (2021 ou 2022; um só, o `Parecer
2023.01.00.00045`, que está no ementário de 2022), e `ordem="recente"`/`"antiga"` não as ordena por data.

## Como ler

- **É a interpretação da Fazenda do Amapá para o caso do consulente** (a consulta da Lei 400/1997, arts. 224 a 235): a
  resposta é do Secretário de Estado da Fazenda, ouvida a Coordenadoria de Tributação (art. 232); dela cabe recurso ao
  CERF (art. 234). Vale sob a norma da época: confira o dispositivo em `orbita-fiscal:legislacao-tributaria-amapa` antes de aplicar a
  outro caso.
- **A ficha é o resumo, não o parecer**: a `consulta` (o que se perguntou) e a `resposta` (a ementa) resumidas pela
  própria SEFAZ. O ementário inclui pedidos de restituição e de regime especial respondidos em parecer.
- **Não vincula o Judiciário.**

## Limites

- **A SEFAZ-AP não publica as respostas a consulta uma a uma**: só o Ementário de Consulta Tributária dos exercícios de
  2021 e 2022. Sem data, sem a consulente e sem o parecer inteiro; o que veio antes de 2021 e depois de 2022 não está
  publicado.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-amapa`. Como o CERF decidiu o mesmo tema (inclusive os
  recursos contra resposta a consulta): `orbita-fiscal:acordaos-cerf-ap`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
