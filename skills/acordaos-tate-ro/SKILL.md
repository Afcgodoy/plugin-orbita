---
name: acordaos-tate-ro
description: >-
  acórdãos do TATE/RO (Tribunal Administrativo de Tributos Estaduais de Rondônia, SEFIN-RO), a 2ª instância do
  contencioso administrativo tributário rondoniense: 3.078 acórdãos de 2021 a 2026 da 1ª e da 2ª Câmara de Julgamento
  de 2ª Instância e da Câmara Plena, com número, PAT, recurso, partes, relator, sessão, resultado e votação. Use SEMPRE
  que perguntarem como o TATE de Rondônia decide um tema de ICMS, ITCD ou IPVA, pedirem acórdão, ementa ou precedente
  do TATE/RO, citarem número de acórdão ou de PAT, perguntarem sobre recurso voluntário, recurso de ofício, pedido de
  retificação de julgado ou recurso de revisão, ou tratarem de substituição tributária, antecipação, DIFAL, crédito
  presumido, levantamento de estoque, decadência, nulidade ou multa em Rondônia. Responda A PARTIR DESTA BASE, citando
  número, órgão, PAT, data e relator.
---

# Acórdãos do TATE/RO

Base com os **acórdãos do Tribunal Administrativo de Tributos Estaduais de Rondônia (TATE/RO)** na 2ª instância: 3.078
acórdãos, atualizada no servidor do Orbita. Por órgão: 1ª Câmara (1.509), 2ª Câmara (1.474), Câmara Plena (82), Câmara
de 2ª Instância (13). Por recurso: Recurso Voluntário (1.877), Recurso de Ofício (824), Recurso de Ofício e Voluntário
(136), Pedido de retificação de julgado (133), Recurso de Revisão (59). Por ano da sessão: 2021 (561), 2022 (912), 2023
(590), 2024 (414), 2025 (414), 2026 (182). Responda **a partir desta base**. Cite sempre o número com o órgão
(`Acórdão 088/2026/2ª Câmara`), o PAT, a data da sessão e o relator — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ro`, `obter_ro` e `cobertura_ro`, sempre com
`base="tatero"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é o **site do TATE** (tate.sefin.ro.gov.br): os PDFs ligados pelas páginas "2ª Instância" e "Câmara Plena" de
cada ano (os posts "Decisões MM.AAAA", com o PAT e a ementa na tabela) e os da biblioteca de mídia; cada ficha traz o
link do original (`url`) e a página do site (`pagina`).

## Como pesquisar

`pesquisar_ro(base="tatero", texto="credito presumido")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ro(base="tatero", texto="credito presumido")` |
| Frase exata | `texto='"levantamento de estoque"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Pela Câmara | `texto="diferimento", orgao="2ª Câmara"` |
| Só a Câmara Plena | `pesquisar_ro(base="tatero", instancia="Câmara Plena", ordem="recente")` |
| Pelo recurso | `texto="nulidade", recurso="Recurso de Ofício"` |
| Pelo resultado | `texto="antecipacao", resultado="recurso provido"` |
| Um PAT (e a decisão singular dele em `orbita-fiscal:decisoes-primeira-instancia-ro`) | `pesquisar_ro(base="tatero", processo="20222703600007")` ou `obter_ro(base="tatero", documento="PAT 20222703600007")` |
| Um sujeito passivo | `pesquisar_ro(base="tatero", parte="VOTORANTIM")` |
| Um relator | `texto="decadencia", relator="Valladão"` |
| Um acórdão pelo número | `obter_ro(base="tatero", documento="Acórdão 088/2026/2ª Câmara")` (ou `"88/2026"`, que traz os de todos os órgãos) |
| Os mais novos primeiro | `texto="substituicao tributaria", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_ro(base="tatero")` |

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

Cada resultado traz `titulo`, `identificador`, a `ementa`, o `texto`, os campos da ficha e o `url`;
`um_por_processo=true` deixa um julgado por PAT.

Filtros desta base: `orgao` (`"1ª Câmara"`, `"2ª Câmara"`, `"Câmara de 2ª Instância"` — quando o PDF não diz qual —,
`"Câmara Plena"`), `instancia` (`"2ª instância"`, `"Câmara Plena"`), `recurso` (`Recurso Voluntário`, `Recurso de
Ofício`, `Pedido de retificação de julgado`, `Recurso de Revisão`, `Recurso Especial`), `resultado` (o recurso e o
auto: `"recurso não provido; auto procedente"`, `"recurso provido; auto improcedente"`, `"recurso parcialmente
provido; auto parcialmente procedente"`, `"auto nulo"`...), `votacao` (`unanimidade`, `maioria`), `tributo` (`ICMS`,
`ITCD`), `processo` (o PAT, 14 dígitos), `parte` (o sujeito passivo), `recorrente`, `relator`, `tipo` (`Acórdão`,
`Despacho`) e `numero` (o número do acórdão sem o ano: junte `ano`, `numero="88", ano="2026"`). `processo`, `votacao`,
`instancia` e `numero` comparam o valor inteiro; os outros aceitam trecho (`resultado="recurso provido"` pega também
os de auto improcedente e nulo). `ano` recorta pelo ano da sessão.

**O resultado é lido da ementa e do "ACORDAM"** (o recurso provido, não provido ou parcialmente; o auto procedente,
parcialmente procedente, improcedente ou nulo): é leitura de regra sobre o texto, às vezes por OCR — confirme no texto
quando for decisivo. No **recurso de ofício** a decisão singular foi contrária à Fazenda: "recurso não provido; auto
improcedente" mantém a vitória do contribuinte. No **recurso voluntário** a recorrente é o contribuinte.

**Não é acórdão**: o despacho do Presidente (defere ou indefere o recurso revisional) e a intimação vêm com
`tipo="Despacho"`, sem número nem resultado (2 na base): `tipo="Acórdão"` os exclui.

**Grande parte dos PDFs de 2021 a 2024 é digitalizada** (imagem): o texto vem por OCR, sujeito a erro de leitura (letras
trocadas, palavras coladas, o carimbo e a assinatura no meio do texto). Parte deles ainda tem só a primeira e as
últimas páginas lidas — o cabeçalho, a ementa e o acórdão —, até a rodada completa de OCR: a ficha avisa (`obs`: "OCR
parcial"). Para palavra rara ou nome próprio, tente variações e confira o PDF do link.

## A escala do contencioso rondoniense

- **1ª instância** (`orbita-fiscal:decisoes-primeira-instancia-ro`): o julgador singular da Unidade de Julgamento de 1ª Instância
  decide a defesa do auto de infração e recorre de ofício da decisão contrária à Fazenda (Lei 688/1996, arts. 81 e
  seguintes; Lei 4.929/2020; Regimento Interno, Decreto 9.157/2000; RICMS/RO, Anexo XII).
- **Câmaras de Julgamento de 2ª Instância** (esta base): o **recurso voluntário** do contribuinte vencido, o **recurso de
  ofício** e o **pedido de retificação de julgado**.
- **Câmara Plena** (também nesta base, `instancia="Câmara Plena"`): o **recurso de revisão** e o especial, que
  uniformizam.
- O mesmo PAT se acha nas duas bases (`processo="20222703600007"` com `base="tatero"` e com `base="primro"`): 1.333 PATs
  têm decisão nas duas. **Antes de citar a decisão singular, procure o acórdão; antes de citar o acórdão, veja o que a
  1ª instância decidiu.**
- **Não vincula o Judiciário** (`orbita-fiscal:jurisprudencia-tjro`).

## Limites

- **Só o que o site do TATE publica** (2021 a 2026, com alguns acórdãos mais antigos; os processos são de 2015 em
  diante), e a ausência de resultado não prova ausência de julgado. Antes de 2021 só há o ementário anual, fora desta
  base.
- 27 acórdãos vêm sem número legível (`Acórdão (1ª Câmara) — PAT ...`), 10 sem relator e 2 sem ementa no texto (a ficha
  avisa; a ementa da tabela do site fica em `ementa_site`).
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas; nos PDFs mais novos o site
  mascara parte deles). Pseudonimize pessoas físicas em texto que circule fora do escritório.

## Skills vizinhas

- A decisão singular do mesmo PAT: `orbita-fiscal:decisoes-primeira-instancia-ro`. O texto da norma:
  `orbita-fiscal:legislacao-tributaria-rondonia`. A interpretação da SEFIN em consulta: `orbita-fiscal:consultas-sefin-ro`. O Judiciário de
  Rondônia: `orbita-fiscal:jurisprudencia-tjro`.
