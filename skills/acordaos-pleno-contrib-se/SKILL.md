---
name: acordaos-pleno-contrib-se
description: >-
  acórdãos do Conselho Pleno do CONTRIB/SE (Conselho de Contribuintes do Estado de Sergipe, SEFAZ-SE), a instância
  especial do contencioso administrativo tributário sergipano: 1.036 acórdãos de 2014 a 2026 em recurso especial e
  pedido de reconsideração contra as decisões das Câmaras de Recursos Fiscais, com número, auto de infração, recurso,
  partes, relator, sessão, desfecho e votação. Use SEMPRE que perguntarem como o Pleno do Conselho de Contribuintes de
  Sergipe decide um tema de ICMS ou ITCMD, pedirem acórdão ou precedente do Pleno, citarem número de acórdão (202230011)
  ou de auto de infração, perguntarem sobre recurso especial, divergência entre Câmaras ou pedido de reconsideração em
  Sergipe. Responda A PARTIR DESTA BASE, citando número, data e relator.
---

# Acórdãos do Conselho Pleno do CONTRIB/SE

Base com os **acórdãos do Conselho Pleno do Conselho de Contribuintes do Estado de Sergipe (CONTRIB/SE)**: 1.036
acórdãos. Por recurso: Pedido de Reconsideração (621), Recurso Especial (386). Responda **a partir desta base**. Cite
sempre o número (`Acórdão 202230011`), a data da sessão e o relator. A base é atualizada no servidor do Orbita, que
confere as bibliotecas do legislacaoonline da SEFAZ-SE e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_se`, `obter_se` e `cobertura_se`, sempre com
`base="plenose"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-SE**: os PDFs da biblioteca do Conselho de Contribuinte do legislacaoonline (a pasta do Pleno, por
ano e mês); cada ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_se(base="plenose", texto="decadencia")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_se(base="plenose", texto="decadencia")` |
| Frase exata | `texto='"recurso especial" divergencia'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| Pelo recurso | `pesquisar_se(base="plenose", recurso="Recurso Especial", ordem="recente")` |
| Pelo resultado do recurso | `texto="decadencia", resultado="provido"` |
| Pelo resultado do lançamento | `pesquisar_se(base="plenose", lancamento="nulo", ordem="recente")` |
| Um auto de infração (e a decisão da Câmara em `orbita-fiscal:acordaos-camaras-contrib-se`) | `obter_se(base="plenose", documento="auto 201713879")` ou `pesquisar_se(base="plenose", auto="201713879")` |
| Um recorrente | `pesquisar_se(base="plenose", recorrente="Magazine Luiza")` |
| Um relator | `texto="decadencia", relator="Israel Batista"` |
| Um acórdão pelo número | `obter_se(base="plenose", documento="Acórdão 202230011")` (ou `documento="202230011"`) ou `pesquisar_se(base="plenose", numero="202230011")` |
| Os mais novos primeiro | `texto="antecipacao", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, filtros, última carga) | `cobertura_se(base="plenose")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase exata.
Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural, masculino e
feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão listas
diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e a
busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento), e
`mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_se` com o identificador.

Cada resultado traz o título, a ementa, o texto e o link; `max` muda o número de resultados (até 500) e `sem` exclui os
documentos que têm a palavra.

Filtros desta base: `recurso` (`Recurso Especial`, `Pedido de Reconsideração`), `resultado` (`provido`, `provido em
parte`, `não provido`, `não conhecido`, `decisão recorrida anulada`), `lancamento` (`procedente`, `procedente em
parte`, `improcedente`, `nulo`), `votacao` (`unanimidade`, `maioria`, `maioria (voto de desempate do presidente)`),
`tributo` (`ICMS`, `ITCMD`, `Simples Nacional`), `auto` (o número do auto de infração, só os dígitos), `processo`,
`parte` (a recorrida), `recorrente`, `relator` e `numero` (o número do acórdão, `202230011`). `resultado`,
`lancamento`, `votacao`, `auto` e `numero` comparam o valor inteiro; os outros aceitam trecho. `ano` recorta pelo ano da
sessão.

**O desfecho é lido da certidão do julgamento** ("Certificamos que ... acordaram os membros ..."): o recurso (provido,
provido em parte, não provido, não conhecido), o lançamento (procedente, procedente em parte, improcedente, nulo), a
decisão recorrida (mantida, reformada) e a votação. É leitura de regra sobre o texto: confirme no texto quando for
decisivo. O relator é quem assina o voto.

## Onde o Pleno se encaixa

- **É a instância especial** (Lei 7.651/2013): o Conselho Pleno julga o **recurso especial** contra a decisão de uma
  Câmara de Recursos Fiscais (`orbita-fiscal:acordaos-camaras-contrib-se`) e o **pedido de reconsideração**. O mesmo auto de infração
  se acha nas duas bases pelo número (`obter_se(base="camse", documento="auto 201713879")` e o mesmo com
  `base="plenose"`): **procure a decisão da Câmara antes de citar**.
- **Não vincula o Judiciário.**

## Limites

- **O texto é o PDF publicado pela SEFAZ-SE**: a certidão do julgamento e o voto do relator (às vezes também o voto em
  separado). 120 acórdãos vêm sem ementa no texto (a ficha avisa).
- **Só o que a SEFAZ publica** (2014 a 2026), e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes: pseudonimize pessoas físicas em texto que circule fora do
  escritório.

## Skills vizinhas

- A decisão da Câmara no mesmo auto: `orbita-fiscal:acordaos-camaras-contrib-se`. O texto da norma: `orbita-fiscal:legislacao-tributaria-sergipe`.
