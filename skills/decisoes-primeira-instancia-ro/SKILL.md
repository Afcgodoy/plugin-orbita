---
name: decisoes-primeira-instancia-ro
description: >-
  decisões de 1ª instância do TATE/RO (Tribunal Administrativo de Tributos Estaduais de Rondônia, SEFIN-RO): 3.008
  decisões singulares de 2021 a 2026 da Unidade de Julgamento de 1ª Instância sobre a defesa do auto de infração —
  procedente, parcialmente procedente, improcedente ou nulo —, com número, PAT, sujeito passivo, data da autuação,
  recurso de ofício, ementa e julgador. Use SEMPRE que perguntarem como o julgador singular do TATE de Rondônia decide
  um tema de ICMS, pedirem decisão de primeira instância, citarem número de decisão ou de PAT, ou tratarem de defesa de
  auto de infração, substituição tributária, antecipação, DIFAL, crédito indevido, omissão de saídas ou multa em
  Rondônia. Responda A PARTIR DESTA BASE, citando número, PAT, data e julgador, e procure o acórdão do mesmo PAT em
  acordaos-tate-ro.
---

# Decisões de 1ª instância do TATE/RO

Base com as **decisões singulares da Unidade de Julgamento de 1ª Instância do Tribunal Administrativo de Tributos
Estaduais de Rondônia (TATE/RO)**: 3.008 decisões, atualizada no servidor do Orbita. Por resultado: auto procedente
(1.503), auto improcedente (742), auto parcialmente procedente (579), auto nulo (158). Por ano: 2021 (587), 2022 (730),
2023 (523), 2024 (363), 2025 (360), 2026 (444). Responda **a partir desta base**. Cite o número (`Decisão
2022/1/748`), o PAT, a data e o julgador.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ro`, `obter_ro` e `cobertura_ro`, sempre com
`base="primro"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é o **site do TATE** (tate.sefin.ro.gov.br): os PDFs ligados pelas páginas "1ª Instância" de cada ano (os posts
"Decisões MM.AAAA", com o PAT e a ementa na tabela) e os da biblioteca de mídia que nenhuma página liga; cada ficha traz
o link do original (`url`).

## Como pesquisar

`pesquisar_ro(base="primro", texto="credito presumido")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ro(base="primro", texto="credito presumido")` |
| Frase exata | `texto='"levantamento de estoque"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Pelo resultado | `texto="diferimento", resultado="auto improcedente"` |
| Com recurso de ofício | `pesquisar_ro(base="primro", recurso_oficio="sim", ordem="recente")` |
| Um PAT (e o acórdão dele em `orbita-fiscal:acordaos-tate-ro`) | `pesquisar_ro(base="primro", processo="20222703600007")` ou `obter_ro(base="primro", documento="PAT 20222703600007")` |
| Um sujeito passivo | `pesquisar_ro(base="primro", sujeito="VOTORANTIM")` |
| Uma decisão pelo número | `obter_ro(base="primro", documento="Decisão 2022/1/748")` (ou `"2022/1/748"`) ou `pesquisar_ro(base="primro", numero="748", ano="2022")` |
| Os mais novos primeiro | `texto="substituicao tributaria", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_ro(base="primro")` |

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
`um_por_processo=true` deixa uma decisão por PAT.

Filtros desta base: `resultado` (`auto procedente`, `auto parcialmente procedente`, `auto improcedente`, `auto nulo`),
`recurso_oficio` (`"sim"`: o julgador recorreu de ofício, 731; `"não"`: deixou de recorrer, 685; as demais não dizem),
`tributo` (`ICMS`, `ITCD`), `processo` (o PAT, 14 dígitos), `sujeito` (o sujeito passivo; `parte` também serve),
`orgao`, `tipo` (`Decisão singular`, `Despacho de diligência`) e `numero` (o número da decisão sem o ano: `2022/1/748`
→ `numero="748", ano="2022"`). `resultado`, `recurso_oficio`, `processo` e `numero` comparam o valor inteiro; os
outros aceitam trecho. `ano` recorta pela data da decisão. O julgador sai no título de cada ficha (não é filtro:
busque o nome em `texto`).

**A numeração mudou com os anos**: `2021/1/118` (ano, instância, sequência; a maioria), `2021.08.15.01.0125` (as de 2020
a 2022), `<PAT>/<ano>` (as de 2025-2026, que o título numera pelo PAT, "DECISÃO Nº: <PAT>/2025/PROCEDENTE/1ª/TATE/SEFIN")
e 78 sem número legível (`Decisão — PAT ...`). `obter_ro` aceita o número sem o resto (`"2022/1/748"`) e o PAT
(`"PAT 20222703600007"`, que traz todas as decisões dele).

**O despacho de diligência não decide**: o julgador pede diligência ao Presidente antes de julgar; vem com
`tipo="Despacho de diligência"`, sem resultado (18 na base). `tipo="Decisão singular"` os exclui.

**Parte dos PDFs é digitalizada** (imagem): o texto vem por OCR, sujeito a erro de leitura (letras trocadas, palavras
coladas, o carimbo e a assinatura no meio do texto). Parte deles ainda tem só a primeira e as últimas páginas lidas — o
cabeçalho, a ementa e a decisão —, até a rodada completa de OCR: a ficha avisa (`obs`: "OCR parcial"). Para palavra rara
ou nome próprio, tente variações e confira o PDF do link.

## Onde a 1ª instância se encaixa

- **É a 1ª instância administrativa** (Lei 688/1996; Regimento Interno do TATE, Decreto 9.157/2000): o julgador singular
  decide a defesa do auto de infração e **recorre de ofício** à Câmara quando a decisão é contrária à Fazenda acima da
  alçada. O contribuinte vencido tem **recurso voluntário**.
- **A decisão pode ter sido reformada**: procure o acórdão do mesmo PAT em `orbita-fiscal:acordaos-tate-ro`
  (`pesquisar_ro(base="tatero", processo="...")`) antes de citar.
- **Não vincula ninguém além do caso.**

## Limites

- **Só o que o site do TATE publica** (2021 a 2026). 143 decisões vêm da biblioteca de mídia do site, sem página de
  julgamentos que as ligue (a ficha avisa); 16 vêm sem ementa no texto nem no site e 478 sem o nome do julgador legível.
- **LGPD:** as decisões citam nomes de contribuintes (empresas e pessoas físicas; nos PDFs mais novos o site mascara
  parte deles). Pseudonimize pessoas físicas em texto que circule fora do escritório.

## Skills vizinhas

- O acórdão do mesmo PAT (recurso voluntário ou de ofício): `orbita-fiscal:acordaos-tate-ro`. O texto da norma:
  `orbita-fiscal:legislacao-tributaria-rondonia`. A interpretação da SEFIN em consulta: `orbita-fiscal:consultas-sefin-ro`.
