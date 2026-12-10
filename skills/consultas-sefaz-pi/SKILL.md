---
name: consultas-sefaz-pi
description: >-
  consultas da SEFAZ-PI: 661 pareceres da UNATRI (Unidade de Administração Tributária) em resposta a consultas e pedidos
  de contribuintes, 2001 a 2025 — a interpretação da Fazenda do Piauí para casos concretos, com assunto, conclusão, data
  e texto integral. Use SEMPRE que perguntarem como a SEFAZ-PI interpreta a legislação do ICMS, IPVA ou ITCMD
  (diferimento, antecipação parcial, substituição tributária, crédito fiscal, regime especial, isenção...), pedirem
  parecer ou consulta da SEFAZ-PI ou citarem o número dela. Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Consultas da SEFAZ-PI

Base com os **pareceres da SEFAZ-PI em consultas** (UNATRI — Unidade de Administração Tributária; nos antigos, DATRI):
661 pareceres. Por ano: 2001 (28), 2002 (40), 2003 (56), 2004 (54), 2005 (66), 2006 (94), 2007 (22), 2008 (137), 2009
(56), 2014 (26), 2022 (2), 2023 (25), 2024 (25), 2025 (3). A base é atualizada no servidor do Orbita a partir do Portal
da Legislação da SEFAZ-PI: `cobertura_pi(base="conspi")` dá os números do dia. Responda **a partir desta base**,
citando o número e o ano (`Consulta 372/2023`) e a data.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pi`, `obter_pi` e `cobertura_pi`, sempre com
`base="conspi"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-PI**: os PDFs do tipo "Consulta" do Portal da Legislação (os pareceres da UNATRI, 2001 a 2025);
cada ficha traz o link do original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pi(base="conspi", texto="diferimento ativo")` |
| Pela conclusão do parecer | `pesquisar_pi(base="conspi", texto="credito fiscal", resposta="favorável")` |
| Por tributo | `pesquisar_pi(base="conspi", tributo="IPVA", ordem="recente")` |
| Um parecer pelo número | `obter_pi(base="conspi", documento="Consulta 372/2023")` ou `pesquisar_pi(base="conspi", numero="372", ano="2023")` |
| Frase exata | `pesquisar_pi(base="conspi", texto='"antecipacao parcial"')` |
| O que a base cobre | `cobertura_pi(base="conspi")` |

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
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os pareceres
mais novos bem ranqueados que ficaram de fora da lista (a lista principal não é reordenada — leia o anexo como
complemento); `mais_recente` aponta o mais novo sobre o tema quando ele não está entre os mostrados. A `cauda` lista só
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_pi` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa`, o `assunto`, a `conclusao`, a `resposta`, o `texto`
integral e o `url`; `max` muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm.

Filtros desta base: `tributo` (`"ICMS"`, `"IPVA"`, `"ITCMD"`), `resposta` (a conclusão: `"favorável"` (130),
`"desfavorável"` (118), `"na forma do parecer"` (284)), `orgao` (a unidade que assina: `"UNATRI"`, `"DATRI"`,
`"GETRI"`) e `numero` (valor inteiro; a numeração recomeça a cada ano: junte `ano`). `ano` recorta pela data do
parecer.

## Como ler

- **É a interpretação da Fazenda para o caso do interessado**, sob a norma da época (o RICMS de 2008 até 07/03/2023;
  depois, o Decreto 21.866/2023): confira o dispositivo em `orbita-fiscal:legislacao-tributaria-piaui` antes de aplicar a outro caso.
- **Muitos pareceres antigos respondem a pedidos** (crédito extemporâneo, dispensa de multa, regime especial), não a
  dúvidas de interpretação: a `conclusao` diz o que foi decidido.
- **Não vincula o TARF nem o Judiciário.**

## Limites

- **Só o que a SEFAZ-PI publicou** no Portal da Legislação: 2001 a 2009, 2014 e 2022 a 2025. **Não há nada de 2010 a
  2013 nem de 2015 a 2021** no portal.
- Os pareceres recentes vêm com o interessado anonimizado ("a empresa acima qualificada") e, vários, sem data no texto:
  aí a data é a da ficha do portal (a ficha avisa).

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-piaui`. Como o TARF decidiu o mesmo tema: `orbita-fiscal:acordaos-tarf-pi`.
  Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
