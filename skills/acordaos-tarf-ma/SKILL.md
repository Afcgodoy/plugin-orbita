---
name: acordaos-tarf-ma
description: >-
  acórdãos do TARF do Maranhão (Tribunal Administrativo de Recursos Fiscais, SEFAZ-MA), o contencioso administrativo
  tributário maranhense: 3.584 acórdãos das Câmaras Julgadoras (1ª a 3ª) e do Tribunal Pleno, publicados de 2017 a 2026,
  com ementa, texto integral, número, órgão, recurso, processo, auto de infração ou notificação de lançamento,
  contribuinte, relator, sessão e desfecho. Use SEMPRE que perguntarem como o TARF decide um tema de ICMS, ITCD ou IPVA
  do Maranhão, pedirem acórdão, ementa ou precedente do Tribunal, citarem número de acórdão (200093/2022) ou de
  processo, perguntarem sobre recurso voluntário, de ofício ou de revista, ou tratarem de omissão de receita, cartão de
  crédito, DIEF, Simples Nacional, diferencial de alíquota, FUMACOP, nulidade ou multa no MA. Responda A PARTIR DESTA
  BASE, citando número, órgão, data e relator.
---

# Acórdãos do TARF do Maranhão

Base com os **acórdãos do Tribunal Administrativo de Recursos Fiscais (TARF) do Maranhão**: 3.584 acórdãos — 1ª CJ
(1.162), 2ª CJ (1.133), 3ª CJ (1.062), Pleno (204). Por recurso: Recurso Voluntário (2.401), Recurso de Ofício (787),
Recurso de Revista (226), Recurso de Ofício e Voluntário (135), Revisão de Ofício (1). Por ano da sessão: 2016 (3),
2017 (414), 2018 (464), 2019 (369), 2020 (232), 2021 (314), 2022 (430), 2023 (240), 2024 (462), 2025 (489), 2026
(162). A base é atualizada toda semana no servidor do Orbita (as páginas de acórdãos do TARF no portal da SEFAZ-MA):
`cobertura_ma(base="tarfma")` dá os números do dia. Responda **a partir desta base**. Cite sempre o número com o órgão
(`Acórdão 200093/2022 (3ª CJ)`), a data da sessão e o relator — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ma`, `obter_ma` e `cobertura_ma`, sempre com
`base="tarfma"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-MA**: os PDFs dos acórdãos que o portal publica nas páginas "Acórdãos <ano>" do TARF
(portal-sgc.sefaz.ma.gov.br); cada ficha traz o link do original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ma(base="tarfma", texto="omissao receita cartao credito")` |
| Frase exata | `pesquisar_ma(base="tarfma", texto='"diferencial de aliquota" simples')` |
| Excluir termo | `pesquisar_ma(base="tarfma", texto="multa", sem=["dief"])` |
| Um período | `pesquisar_ma(base="tarfma", texto="decadencia", ano="2022-2026")` |
| Só o Pleno | `pesquisar_ma(base="tarfma", texto="divergencia", orgao="Pleno")` |
| Uma Câmara | `pesquisar_ma(base="tarfma", texto="nulidade", orgao="2ª CJ")` |
| Pelo recurso | `pesquisar_ma(base="tarfma", texto="combustivel", recurso="Recurso de Ofício")` |
| Pelo resultado do recurso | `pesquisar_ma(base="tarfma", texto="cartao", resultado="provido")` |
| Pelo resultado do lançamento | `pesquisar_ma(base="tarfma", texto="fumacop", lancamento="improcedente")` |
| Um processo (Câmara e Pleno) | `pesquisar_ma(base="tarfma", processo="46027/2018")` |
| Um auto de infração ou notificação | `pesquisar_ma(base="tarfma", auto="531863001120-5")` |
| Um contribuinte | `pesquisar_ma(base="tarfma", sujeito="Via Varejo")` |
| Um acórdão pelo número | `obter_ma(base="tarfma", documento="Acórdão 200093/2022 (3ª CJ)")` ou `obter_ma(base="tarfma", documento="200093/2022")` |
| Todos os acórdãos de um processo ou auto | `obter_ma(base="tarfma", documento="46027/2018")` |
| Os mais novos primeiro | `pesquisar_ma(base="tarfma", texto="omissao receita", ordem="recente")` |
| Um julgado por processo | `pesquisar_ma(base="tarfma", texto="omissao receita", um_por_processo=true)` |
| O que a base cobre | `cobertura_ma(base="tarfma")` |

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
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os acórdãos
mais novos bem ranqueados que ficaram de fora da lista (a lista principal não é reordenada — leia o anexo como
complemento); `mais_recente` aponta o mais novo sobre o tema quando ele não está entre os mostrados. A `cauda` lista só
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_ma` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa`, o `texto` integral e o `url`; `max` muda o número de
resultados (padrão 10 — com textos integrais, a resposta cresce depressa).

Filtros desta base: `orgao` (`"1ª CJ"`, `"2ª CJ"`, `"3ª CJ"` — as Câmaras Julgadoras —, `"Pleno"`), `recurso`
(`"Recurso Voluntário"`, `"Recurso de Ofício"`, `"Recurso de Revista"`), `resultado` (`"provido"`, `"parcialmente
provido"`, `"não provido"`, `"não conhecido"`), `lancamento` (`"procedente"`, `"parcialmente procedente"`,
`"improcedente"`, `"nulo"`, `"extinto"`), `processo`, `auto` (o auto de infração ou a notificação de lançamento, como o
acórdão o escreve), `sujeito` (o contribuinte), `relator` e `numero` (o número do acórdão, valor inteiro, ex.
`"200093"`). `resultado`, `lancamento` e `numero` comparam o valor inteiro (`resultado="provido"` não traz "não
provido"); os outros aceitam trecho. `ano` recorta pelo ano da sessão.

**Leia o desfecho antes de citar.** `resultado_recurso` e `lancamento` são lidos da ementa e do "ACORDAM": o que ficou
do **recurso** (provido, parcialmente provido, não provido, não conhecido; "com revisão de ofício" quando a Câmara não
conheceu do recurso mas reviu o lançamento de ofício) e, quando a ementa o diz, do **lançamento**; `unanime` diz a
votação. É leitura de regra: confirme no texto quando for decisivo. Com **recurso de ofício e voluntário** no mesmo
acórdão e resultados diferentes, o campo separa os dois (`de ofício: não provido; voluntário: provido`) —
`resultado="provido"` não os traz (compara o valor inteiro): use o valor inteiro, `resultado="de ofício: não provido;
voluntário: provido"`. O lançamento vem da ementa, do "ACORDAM" ou, quando o Tribunal manteve a decisão, do
"Considerando". A ficha traz também o **processo** (os vários números, quando há), o **auto** ou a **notificação**
(`auto_infracao`), o **contribuinte** (`sujeito_passivo`), a **decisão recorrida** (`recorrido`), a **procedência** (o
município), o **fundamento** (o "Considerando" do acórdão) e a **decisão** (o "ACORDAM"). Os `avisos` ⚠ dizem quando o
PDF diverge de si mesmo: quem assina como relator não é o do cabeçalho, a data da sessão é de outro ano que o do número,
o número veio do portal.

## A escala do contencioso maranhense

- **Primeira Instância do TARF**: o julgador singular decide a impugnação do auto de infração ou da notificação de
  lançamento ("Decisão nº ..."; as decisões de 1ª instância não estão nesta base).
- **Câmaras Julgadoras** (1ª a 3ª): o **recurso voluntário** do contribuinte e o **recurso de ofício** da decisão de 1ª
  instância contrária à Fazenda (no de ofício, a recorrente é a Primeira Instância e o contribuinte é o interessado); a
  Câmara pode fazer **revisão de ofício** do lançamento.
- **Tribunal Pleno**: o **recurso de revista** contra o acórdão de Câmara que divergiu de outra (as ementas citam o art.
  205, III, da Lei 7.799/2002 e o art. 26, III, da Lei 7.765/2002): sem a divergência comprovada, não é conhecido.
- **Antes de citar o acórdão de Câmara, procure o do Pleno no mesmo processo** (`processo=` na busca, ou `obter_ma` com
  o número do processo).
- **Não vincula o Judiciário.** O contribuinte vencido pode ir a juízo.

## Cronologia: a data decide

1. **Informe a data da sessão** e a norma da época: o RICMS vigente é o Decreto 19.714/2003 (o de 1995, Decreto
   14.744/1995, aparece nos autos antigos) — confira a redação da época em `orbita-fiscal:legislacao-tributaria-maranhao`
   (`referencia_legislacao_ma` com `historico=true`).
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **O portal publica de 2017 em diante** (4 acórdãos têm sessão anterior: os de 2016 publicados em 2017 e um "Dossiê
   Anterior" de 2006). Os anteriores a 2017 não estão no portal.

## Limites

- **O texto é o PDF publicado pela SEFAZ-MA.** Número, órgão, recurso, processo, auto, partes, relator e data saem do
  cabeçalho e das assinaturas do próprio PDF; quando o rótulo do portal traz outro número, a ficha avisa (⚠).
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- O texto da norma: `orbita-fiscal:legislacao-tributaria-maranhao`. A interpretação da SEFAZ em consulta:
  `orbita-fiscal:solucoes-consulta-sefaz-ma`. A legislação federal: `orbita-fiscal:legislacao-federal-planalto`.
