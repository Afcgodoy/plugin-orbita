---
name: solucoes-consulta-sefaz-ma
description: >-
  Soluções de Consulta da SEFAZ-MA (Secretaria da Fazenda do Maranhão): 65 respostas do Corpo Técnico para a Tributação
  (CEGAT/COTET) a consultas de contribuintes, as que a SEFAZ publicou no portal (2023 a 2025), com número, data, ementa,
  a consulta, a resposta e os dispositivos legais. Use SEMPRE que perguntarem como a Fazenda do Maranhão interpreta a
  legislação, qual a posição da SEFAZ-MA, pedirem solução de consulta ou consulta tributária do Maranhão, ou tratarem de
  ICMS, substituição tributária, MVA, isenção, redução de base, crédito ou FUMACOP no MA. A resposta vale para o caso
  concreto, sob a norma da época: confira a legislação vigente em legislacao-tributaria-maranhao. Responda A PARTIR
  DESTA BASE, citando número e data.
---

# Soluções de Consulta da SEFAZ-MA

Base com as **Soluções de Consulta da SEFAZ-MA**: 65 respostas do Corpo Técnico para a Tributação (CEGAT/COTET) a
consultas de contribuintes — ICMS (56), FUMACOP e ICMS (3), ITCD (3), ICMS e taxa (2), taxa (1). Por ano: 2023 (10),
2024 (30), 2025 (25). É a interpretação da Fazenda do Maranhão, em resposta à consulta de um contribuinte. A base é
atualizada toda semana no servidor do Orbita: `cobertura_ma(base="consma")` dá os números do dia. Responda **a partir
desta base**, citando o número (`Solução de Consulta 22/2025`) e a data.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ma`, `obter_ma` e `cobertura_ma`, sempre com
`base="consma"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-MA**: os PDFs da categoria "Solução de Consulta" da tela Legislação Tributária do portal
(portal-sgc.sefaz.ma.gov.br), publicados sem o nome do consulente; cada ficha traz o link do original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ma(base="consma", texto="substituicao tributaria pneumaticos")` |
| Frase exata | `pesquisar_ma(base="consma", texto='"mva ajustada"')` |
| Excluir termo | `pesquisar_ma(base="consma", texto="isencao", sem=["energia"])` |
| Um tributo | `pesquisar_ma(base="consma", texto="credito", tributo="ICMS")` |
| Um período | `pesquisar_ma(base="consma", texto="energia", ano="2023-2024")` |
| Uma solução pelo número | `pesquisar_ma(base="consma", numero="22", ano="2025")` ou `obter_ma(base="consma", documento="Solução de Consulta 22/2025")` |
| Os mais novos primeiro | `pesquisar_ma(base="consma", texto="isencao", ordem="recente")` |
| O que a base cobre | `cobertura_ma(base="consma")` |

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
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: as soluções
mais novas bem ranqueadas que ficaram de fora da lista (a lista principal não é reordenada — leia o anexo como
complemento). A `cauda` lista só os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame
`obter_ma` com o identificador.

Filtros desta base: `tributo` (`"ICMS"`, `"FUMACOP"`, `"ITCD"`, `"TAXA"`; trecho), `eficacia` (`"eficaz"`,
`"ineficaz"`, como a ementa diz) e `numero` (o número da solução, valor inteiro). `ano` recorta pelo ano da data da
solução. O número recomeça a cada ano: use `numero` com `ano`, ou `obter_ma` com o número e o ano.

Cada ficha traz a **ementa**, a **consulta** (o item I: o que o contribuinte perguntou), a **resposta** (os itens II em
diante), os **dispositivos legais** que a solução cita (`dispositivos_legais`), o **processo**, a **eficácia** e o
`texto` integral. Consulta e resposta são recortes automáticos: leia a solução inteira (o campo `texto`) antes de citar.

## Onde esta solução pesa

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época (Lei 7.799/2002, art. 187 e ss.;
  RICMS, Decreto 19.714/2003). Confira o dispositivo em `orbita-fiscal:legislacao-tributaria-maranhao` antes de aplicar e diga ao
  usuário a data da solução. Entendimento novo da SEFAZ prevalece sobre a solução antiga; a **consulta ineficaz** (a
  ementa diz) não vincula.
- **Não vincula o Judiciário nem o contencioso**: o TARF pode decidir de outro modo (`orbita-fiscal:acordaos-tarf-ma`).

## Limites

- **Só as Soluções de Consulta que a SEFAZ-MA publicou no portal** (2023 a 2025), sem o nome do consulente: o que não
  foi publicado não está aqui.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-maranhao`. Como o contencioso decidiu o mesmo tema:
  `orbita-fiscal:acordaos-tarf-ma`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
