---
name: acordaos-cocre-to
description: >-
  acórdãos do COCRE (Conselho de Contribuintes e Recursos Fiscais do Tocantins, SEFAZ-TO), a 2ª instância do contencioso
  administrativo-tributário tocantinense: 2.820 acórdãos de 2015 a 2026, com número, processo, auto de infração,
  recurso, partes, relator, sessão, desfecho e votação. Use SEMPRE que perguntarem como o COCRE ou o CAT do Tocantins
  decide um tema de ICMS, ITCD ou multa formal, pedirem acórdão, ementa ou precedente do Conselho, citarem número de
  acórdão (054/2024), de auto de infração (2019/001779) ou de processo, perguntarem sobre reexame necessário ou recurso
  voluntário, ou tratarem de omissão de saídas, levantamento fiscal, crédito indevido, substituição tributária, FECOEP,
  TARE, decadência, nulidade do auto ou multa no Tocantins. Responda A PARTIR DESTA BASE, citando número, data e
  relator.
---

# Acórdãos do COCRE/TO

Base com os **acórdãos do Conselho de Contribuintes e Recursos Fiscais do Tocantins (COCRE)**, a 2ª instância do
Contencioso Administrativo-Tributário (CAT) da SEFAZ-TO: 2.820 acórdãos, atualizada no servidor do Orbita. Por recurso:
Recurso Voluntário (1.239), Reexame Necessário (1.235) (343 sem o recurso no cabeçalho). Responda **a partir desta
base**. Cite sempre o número (`Acórdão COCRE nº 054/2024`), a data da sessão e o relator — é o que permite ao usuário
localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_to`, `obter_to` e `cobertura_to`, sempre com
`base="cocreto"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é o **portal da SEFAZ-TO**: os PDFs das páginas "Acórdãos/<ano>" do Contencioso Administrativo-Tributário
(to.gov.br/sefaz, os arquivos em central.to.gov.br); cada ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_to(base="cocreto", texto="omissao de saidas")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_to(base="cocreto", texto="omissao de saidas")` |
| Frase exata | `texto='"levantamento fiscal"'` |
| Excluir termo | `texto="multa formal", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| A Segunda Câmara (de 2025 em diante) | `texto="credito", orgao="Segunda Câmara"` |
| Pelo recurso | `texto="nulidade", recurso="voluntario"` |
| Pelo resultado do recurso | `texto="decadencia", resultado="decisão reformada"` |
| Pelo resultado do lançamento | `texto="credito tributario", lancamento="nulo"` |
| Um auto de infração (e a sentença dele em `orbita-fiscal:decisoes-primeira-instancia-to`) | `pesquisar_to(base="cocreto", auto="2019/001779")` ou `obter_to(base="cocreto", documento="auto 2019/001779")` |
| Uma parte | `pesquisar_to(base="cocreto", parte="Energisa")` |
| Um relator | `texto="decadencia", relator="Konya"` |
| Um acórdão pelo número | `obter_to(base="cocreto", documento="54/2024")` (ou `"Acórdão COCRE nº 054/2024"`) |
| Os mais novos primeiro | `texto="substituicao tributaria", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (anos, recursos, resultados) | `cobertura_to(base="cocreto")` |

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

Cada resultado traz `titulo` (número, recurso, relator e data), `identificador`, a `ementa`, o `texto` do acórdão, os
campos da ficha e o `url`; `um_por_processo=true` deixa um acórdão por processo.

Filtros desta base: `orgao` (`"Segunda Câmara"`: de 2025 em diante o COCRE julga em câmaras, e só a Segunda vem nomeada
no PDF — 181 acórdãos), `recurso` (`"reexame"`, `"voluntario"`: trecho), `resultado` (`provido`, `provido em parte`,
`não provido`, `não conhecido`, `decisão mantida`, `decisão reformada`), `lancamento` (`procedente`, `procedente em
parte`, `improcedente`, `nulo`, `extinto`), `votacao` (`unanimidade`, `maioria`), `tributo` (`ICMS`, `Multa formal`,
`ITCD`, `FECOEP`, `Taxa`), `auto` (o número do auto de infração como a ficha o escreve, `"2019/001779"`), `processo`
(`"2019/6040/502767"`), `parte` (o recorrido), `recorrente`, `relator`, `tipo` e `numero` (o número do acórdão, que
recomeça a cada ano). `resultado`, `lancamento`, `votacao`, `auto` e `numero` comparam o valor inteiro; os outros
aceitam trecho. `ano` é o da **sessão** — que nem sempre é o ano do número (o `054/2025` foi julgado em 04/10/2024):
para achar um acórdão pelo número, use `obter_to` com `"54/2024"`, não `numero` + `ano`.

**O desfecho é lido do texto do acórdão** (o cabeçalho e a DECISÃO, até "PLENÁRIO DO CONSELHO"): o recurso
(`resultado_recurso`: provido, provido em parte, não provido, não conhecido, decisão mantida, reformada), o lançamento
(`lancamento`: procedente, procedente em parte, improcedente, nulo, extinto) e a votação (`votacao`). É leitura de regra
sobre o texto, às vezes de OCR: confirme no texto quando for decisivo. No **reexame necessário** a recorrente é a
Fazenda Pública Estadual e o recorrido, o contribuinte; no **recurso voluntário**, o contrário: para achar uma empresa,
tente `parte` e `recorrente`.

**O identificador** é `Acórdão COCRE nº 054/2024`; quando o portal publicou dois acórdãos com o mesmo número no mesmo
ano, o auto vai junto (`Acórdão COCRE nº 028/2020 (Auto de Infração 2017/000273)`), e 22 PDFs sem número legível ficam
com o arquivo (`Acórdão COCRE (central.to.gov.br/216349.pdf)`). `obter_to` aceita também o número sem os zeros
(`"54/2024"`, `"Acórdão 28/2020"`), o auto (`"auto 2019/001779"`) ou o processo (`"2019/6040/502767"`): com o auto ou o
processo, traz todos os documentos dele na base, do mais antigo ao mais novo.

## A escala do contencioso tocantinense

- **1ª instância** (o julgador do CAT, Lei 1.288/2001): decide a impugnação do auto de infração (sentença). As
  publicadas, de 2026, estão em `orbita-fiscal:decisoes-primeira-instancia-to`; procure o mesmo auto lá
  (`pesquisar_to(base="primto", auto="...")`).
- **COCRE** (esta base): o **reexame necessário** da sentença contrária à Fazenda e o **recurso voluntário** do
  contribuinte vencido. A decisão do COCRE encerra a instância administrativa; **não vincula o Judiciário**.

## Limites

- **O texto é o PDF publicado pela SEFAZ-TO** (o acórdão inteiro: cabeçalho, ementa, relatório, voto, decisão). De 2021
  em diante muitos são digitalizados: 1.196 lidos por OCR (a ficha avisa; pode haver erro de leitura, inclusive nos
  nomes e no número do auto).
- **O relator** é quem assina; de 2023 em diante a assinatura sai estragada pelo carimbo e o relator é o conselheiro da
  sessão mais parecido com ela (1.058 fichas avisam, em `avisos`/`obs`); 483 vêm sem relator. Para achar um
  conselheiro, `relator` com o sobrenome.
- **Só o que a SEFAZ publica** (2015 a 2026), e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- A sentença de 1ª instância do mesmo auto (as publicadas em 2026): `orbita-fiscal:decisoes-primeira-instancia-to`. O texto da norma:
  `orbita-fiscal:legislacao-tributaria-tocantins`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`. A legislação federal:
  `orbita-fiscal:legislacao-federal-planalto`. O Judiciário federal da região: `orbita-fiscal:jurisprudencia-trf1` (o TJTO não tem base no Orbita).
