---
name: acordaos-crf-pb
description: >-
  acórdãos do CRF da Paraíba (Conselho de Recursos Fiscais, SEFAZ-PB), o contencioso administrativo tributário
  paraibano: 7.359 acórdãos das Câmaras de Julgamento (1ª e 2ª) e do Tribunal Pleno, publicados de 2014 a 2026, com
  ementa, texto integral, número, órgão, recurso, processo, auto de infração, recorrente, relator, sessão e desfecho. Use
  SEMPRE que perguntarem como o CRF decide um tema de ICMS, ITCD ou IPVA da Paraíba, pedirem acórdão, ementa ou
  precedente do Conselho, citarem número de acórdão (71/2018) ou de processo, perguntarem sobre recurso voluntário, de
  ofício (hierárquico), embargos ou recurso especial, ou tratarem de omissão de saídas, cartão de crédito, conta
  mercadorias, EFD, Simples Nacional, substituição tributária, nulidade ou multa na PB. Responda A PARTIR DESTA BASE,
  citando número, órgão, data e relator.
---

# Acórdãos do CRF da Paraíba

Base com os **acórdãos do Conselho de Recursos Fiscais (CRF) da Paraíba**: 7.359 acórdãos — 1ª CJ (2.412), 2ª CJ
(2.372), Pleno (2.536). Por recurso: Recurso Voluntário (2.937), Recurso de Ofício (2.294), Recurso de Ofício e
Voluntário (1.096), Embargos de Declaração (713), Agravo (198), Recurso Especial (13). Por ano da sessão: 2015 (658),
2016 (460), 2017 (588), 2018 (696), 2019 (660), 2020 (537), 2021 (708), 2022 (698), 2023 (608), 2024 (673), 2025
(657), 2026 (373). A base é atualizada toda semana no servidor do Orbita (as páginas mais novas da legislação do site da
SEFAZ-PB, com os acórdãos do CRF): `cobertura_pb(base="crfpb")` dá os números do dia. Responda **a partir desta base**.
Cite sempre o número com o órgão (`Acórdão 71/2018 (2ª CJ)`), a data da sessão e o relator — é o que permite ao
usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pb`, `obter_pb` e `cobertura_pb`, sempre com
`base="crfpb"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-PB**: os PDFs dos acórdãos que o site publica em Legislação › Acórdãos
(www.sefaz.pb.gov.br/legislacao/58-acordaos); cada ficha traz o link do original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pb(base="crfpb", texto="omissao saidas cartao credito")` |
| Frase exata | `pesquisar_pb(base="crfpb", texto='"conta mercadorias" levantamento')` |
| Excluir termo | `pesquisar_pb(base="crfpb", texto="multa", sem=["efd"])` |
| Um período | `pesquisar_pb(base="crfpb", texto="decadencia", ano="2022-2026")` |
| Só o Pleno | `pesquisar_pb(base="crfpb", texto='"recurso especial"', orgao="Pleno")` |
| Uma Câmara | `pesquisar_pb(base="crfpb", texto="nulidade", orgao="2ª CJ")` |
| Pelo recurso | `pesquisar_pb(base="crfpb", texto="combustivel", recurso="Recurso de Ofício")` |
| Pelo resultado do recurso | `pesquisar_pb(base="crfpb", texto="cartao", resultado="provido")` |
| Pelo resultado do lançamento | `pesquisar_pb(base="crfpb", texto='"nota fiscal"', lancamento="improcedente")` |
| Um processo (todas as instâncias) | `pesquisar_pb(base="crfpb", processo="142.227.2014-3")` |
| Um auto de infração | `pesquisar_pb(base="crfpb", auto="93300008.09.00001562/2014-11")` |
| Uma parte (o recorrente) | `pesquisar_pb(base="crfpb", parte="Magazine Luiza")` |
| Um acórdão pelo número | `obter_pb(base="crfpb", documento="Acórdão 71/2018 (2ª CJ)")` ou `pesquisar_pb(base="crfpb", numero="71", ano="2018")` |
| Todos os acórdãos de um processo ou auto | `obter_pb(base="crfpb", documento="142.227.2014-3")` |
| Os mais novos primeiro | `pesquisar_pb(base="crfpb", texto="omissao saidas", ordem="recente")` |
| Um julgado por processo | `pesquisar_pb(base="crfpb", texto="omissao saidas", um_por_processo=true)` |
| O que a base cobre | `cobertura_pb(base="crfpb")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_pb` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa`, o `texto` integral e o `url`; `max` muda o número de
resultados (padrão 10 — com textos integrais, a resposta cresce depressa).

Filtros desta base: `orgao` (`"1ª CJ"`, `"2ª CJ"` — as Câmaras de Julgamento —, `"Pleno"`), `recurso` (`"Recurso
Voluntário"`, `"Recurso de Ofício"`, `"Recurso de Ofício e Voluntário"`, `"Embargos de Declaração"`, `"Agravo"`,
`"Recurso Especial"`), `resultado` (`"provido"`, `"parcialmente provido"`, `"não provido"`, `"não conhecido"`),
`lancamento` (`"procedente"`, `"parcialmente procedente"`, `"improcedente"`, `"nulo"`), `processo`, `auto`, `parte` (o
recorrente), `relator` e `numero` (o número do acórdão, valor inteiro; a numeração recomeça a cada ano: junte `ano`).
`resultado`, `lancamento` e `numero` comparam o valor inteiro (`resultado="provido"` não traz "não provido"); os outros
aceitam trecho. `ano` recorta pelo ano da sessão.

**Leia o desfecho antes de citar.** A ficha traz `resultado_recurso` e `lancamento` — lidos da ementa e do "VOTO pelo
...": o que ficou do recurso (provido, parcialmente provido, não provido, não conhecido) e do auto de infração
(procedente, parcialmente procedente, improcedente, nulo); `unanime` diz a votação. É leitura de regra: confirme no
texto quando for decisivo. Com **recurso de ofício e voluntário** no mesmo acórdão e resultados diferentes, o campo
separa os dois (`de ofício: não provido; voluntário: parcialmente provido`): use o valor inteiro em `resultado`. A ficha
traz também o **processo**, o **auto** (`auto_infracao`) e o tipo de lançamento, o **recorrente** e o **recorrido**, o
autuante, a repartição e a **decisão** (o "VOTO"). Os `avisos` ⚠ dizem quando o número do PDF e o do título no site
divergem.

## A escala do contencioso paraibano

- **GEJUP** (Gerência Executiva de Julgamento de Processos Fiscais): a primeira instância, que decide a impugnação do
  auto de infração (as decisões dela não estão nesta base).
- **CRF**: o **recurso voluntário** do contribuinte (art. 77 da Lei 10.094/2013) e o **recurso de ofício** da decisão
  contrária à Fazenda — nos acórdãos antigos, **"recurso hierárquico"** (art. 80), em que a GEJUP é a recorrente —, além
  de **embargos de declaração** e **agravo** (contra o termo de revelia ou a defesa tida por intempestiva).
- **Câmaras de Julgamento** (1ª e 2ª) desde **27/03/2017**; antes, o Conselho julgava reunido ("ACORDAM os membros
  deste Conselho"): esses acórdãos estão aqui como **Pleno**. O **Tribunal Pleno** julga também o **recurso especial**.
- **Antes de citar um acórdão, procure os outros do mesmo processo** (`processo=` na busca, ou `obter_pb` com o número
  do processo): os embargos e o recurso especial mudam o resultado.
- **Não vincula o Judiciário.** O contribuinte vencido pode ir a juízo.

## Cronologia: a data decide

1. **Informe a data da sessão** e a norma da época: confira a redação do RICMS de então em
   `orbita-fiscal:legislacao-tributaria-paraiba` (`referencia_legislacao_pb(nome="RICMS-PB-Decreto-18930-1997-com-historico",
   artigo="N", historico=true)`).
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **O site publica de 2014 em diante**; os acórdãos anteriores não estão nele.

## Limites

- **O texto é o PDF publicado pela SEFAZ-PB.** Número, órgão, recurso, processo, auto, partes, relator e data saem do
  cabeçalho e do fecho ("Sala das Sessões ..., em ...") do próprio PDF; quando o título no site traz outro número, a
  ficha avisa (⚠).
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- O texto da norma: `orbita-fiscal:legislacao-tributaria-paraiba`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`. A legislação federal:
  `orbita-fiscal:legislacao-federal-planalto`.
