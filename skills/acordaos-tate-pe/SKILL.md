---
name: acordaos-tate-pe
description: >-
  acórdãos do TATE de Pernambuco (Tribunal Administrativo Tributário do Estado, SEFAZ-PE), o contencioso administrativo
  tributário pernambucano: 19.047 acórdãos das Turmas Julgadoras e do Tribunal Pleno — 2.806 com inteiro teor
  (2021–2024) e 16.241 pela ementa do ementário (1998–2020) —, com número, órgão, recurso, processo, auto, partes,
  relator, sessão e desfecho. Use SEMPRE que perguntarem como o TATE decide um tema de ICMS, ITCMD ou IPVA de
  Pernambuco, pedirem acórdão, ementa ou precedente do Tribunal, citarem número de acórdão (68/2022) ou de processo,
  perguntarem sobre recurso ordinário, reexame necessário ou recurso especial, ou tratarem de PRODEPE, antecipação
  tributária, omissão de saídas, levantamento de estoque, crédito indevido, restituição, nulidade ou multa em PE.
  Responda A PARTIR DESTA BASE, citando número, órgão, data e relator.
---

# Acórdãos do TATE de Pernambuco

Base com os **acórdãos do Tribunal Administrativo Tributário do Estado (TATE) de Pernambuco**: 19.047 acórdãos —
Pleno (6.502), 2ª TJ (3.341), 1ª TJ (3.039), 3ª TJ (2.347), 5ª TJ (1.999), 4ª TJ (1.750), 1ª Instância (19). Por
recurso: Recurso Ordinário (2.866), Reexame Necessário (1.591), Consulta (1.509), Recurso Voluntário (586), Recurso
Especial (491), Recurso Ordinário e Reexame Necessário (224), Pedido de Revisão (173). A base é atualizada toda semana
no servidor do Orbita (as bibliotecas do TATE no site da SEFAZ-PE): `cobertura_pe(base="tatepe")` dá os números do
dia. Responda **a partir desta base**. Cite sempre o número com o órgão (`Acórdão 68/2022 (1ª TJ)`), a data da sessão
e o relator — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pe`, `obter_pe` e `cobertura_pe`, sempre com
`base="tatepe"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-PE**: os PDFs das bibliotecas "Acórdãos de Turmas" e "Acórdãos do Pleno" do TATE (inteiro teor de
2021 a 2024, e alguns de 2026) e os ementários do TATE (1998–2012 e 2013–2024); cada ficha traz o link do original
(`url`).

**Duas fontes, marcadas no campo `fonte`:** `inteiro teor` (2.806 acórdãos, 2020 a 2026: o PDF inteiro, com relatório
e voto) e `ementário` (16.241, 1998 a 2021: o cabeçalho, a ementa e a decisão, recortados do ementário do TATE — o site
não publica o inteiro teor desses anos). Quando o PDF era imagem e o texto veio por OCR, a ficha avisa: pode haver erro
de leitura.

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pe(base="tatepe", texto="antecipacao tributaria")` |
| Frase exata | `pesquisar_pe(base="tatepe", texto='"levantamento quantitativo" estoque')` |
| Excluir termo | `pesquisar_pe(base="tatepe", texto="multa", sem=["prodepe"])` |
| Um período | `pesquisar_pe(base="tatepe", texto="decadencia", ano="2021-2024")` |
| Só o Pleno | `pesquisar_pe(base="tatepe", texto='"recurso especial"', orgao="Pleno")` |
| Uma Turma | `pesquisar_pe(base="tatepe", texto="nulidade", orgao="2ª TJ")` |
| Pelo recurso | `pesquisar_pe(base="tatepe", texto="restituicao", recurso="Reexame Necessário")` |
| Pelo resultado do recurso | `pesquisar_pe(base="tatepe", texto="credito", resultado="provido")` |
| Pelo resultado do lançamento | `pesquisar_pe(base="tatepe", texto="estoque", lancamento="improcedente")` |
| Só o inteiro teor (2021–2024) | `pesquisar_pe(base="tatepe", texto="prodepe", fonte="inteiro teor")` |
| Um processo (Turma, Pleno) | `pesquisar_pe(base="tatepe", processo="00.761/21-4")` |
| Um auto de infração | `pesquisar_pe(base="tatepe", auto="2017.000004941149-61")` |
| Uma parte | `pesquisar_pe(base="tatepe", parte="Claro")` |
| Um acórdão pelo número | `obter_pe(base="tatepe", documento="Acórdão 68/2022 (1ª TJ)")` ou `pesquisar_pe(base="tatepe", numero="68", ano="2022", orgao="1ª TJ")` |
| O número em todos os órgãos | `obter_pe(base="tatepe", documento="68/2022")` |
| Todos os acórdãos de um processo ou auto | `obter_pe(base="tatepe", documento="00.761/21-4")` |
| Os mais novos primeiro | `pesquisar_pe(base="tatepe", texto="omissao saidas", ordem="recente")` |
| Um julgado por processo | `pesquisar_pe(base="tatepe", texto="omissao saidas", um_por_processo=true)` |
| O que a base cobre | `cobertura_pe(base="tatepe")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_pe` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa`, o `texto` (inteiro teor ou a entrada do ementário) e o
`url`; `max` muda o número de resultados (padrão 10 — com textos integrais, a resposta cresce depressa).

Filtros desta base: `orgao` (`"1ª TJ"` a `"5ª TJ"` — as Turmas Julgadoras; a 5ª só nos acórdãos antigos —, `"Pleno"`),
`recurso` (`"Recurso Ordinário"`, `"Reexame Necessário"`, `"Recurso Especial"`, `"Consulta"`, `"Pedido de Revisão"`,
`"Pedido de Restituição"`, `"Embargos de Declaração"`), `resultado` (`"provido"`, `"parcialmente provido"`, `"não
provido"`, `"não conhecido"`, `"terminação"`), `lancamento` (`"procedente"`, `"parcialmente procedente"`,
`"improcedente"`, `"nulo"`), `fonte` (`"inteiro teor"`, `"ementário"`), `processo` (o processo no TATE,
`"00.761/21-4"`), `auto` (o número SF do auto de infração ou da notificação), `parte` (o autuado, recorrente ou
interessado), `relator` e `numero` (o número do acórdão, valor inteiro; cada órgão numera do 1 a cada ano: junte `ano`
e `orgao`). `resultado`, `lancamento`, `fonte` e `numero` comparam o valor inteiro; os outros aceitam trecho. `ano`
recorta pelo ano da sessão.

**Leia o desfecho antes de citar.** A ficha traz `resultado_recurso` e `lancamento` — lidos da ementa e do "ACORDA": o
que ficou do recurso e do auto; `unanime` diz a votação. É leitura de regra: confirme no texto quando for decisivo.
Traz também o **processo** (TATE), o **processo SF** (`processo_sf`: o auto ou a notificação), as **partes**, a
**decisão recorrida** e a **decisão** (o "ACORDA"). Os `avisos` ⚠ dizem quando a data veio da assinatura e não da
sessão, quando o texto veio por OCR e quando a ficha é só a ementa do ementário.

## A escala do contencioso pernambucano

- **1ª instância** (julgador singular do TATE, "Decisão JT"): julga a impugnação (`orbita-fiscal:decisoes-tate-pe`).
- **Turmas Julgadoras**: o **recurso ordinário** do contribuinte e o **reexame necessário** da decisão contrária à
  Fazenda.
- **Tribunal Pleno**: o **recurso especial** por divergência entre Turmas (sem a divergência, não é conhecido) e, **até
  2021, as consultas** (recurso "Consulta"; de 2022 em diante, `orbita-fiscal:resolucoes-consulta-sefaz-pe`).
- **"Terminação"**: o processo se encerra sem julgamento do mérito (pagamento, parcelamento, desistência).
- **Antes de citar o acórdão de Turma, procure o do Pleno no mesmo processo** (`processo=` na busca, ou `obter_pe` com o
  número do processo). Não vincula o Judiciário.

## Cronologia: a data decide

1. **Informe a data da sessão** e a norma da época: o RICMS de 2017 (Decreto 44.650) substituiu o Decreto 14.876/1991,
   que os acórdãos antigos citam — confira a redação da época em `orbita-fiscal:legislacao-tributaria-pernambuco`
   (`referencia_legislacao_pe` com `historico=true`).
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **2025 não está publicado** no site do TATE; de 1998 a 2020, só a ementa.

## Limites

- **O texto é o PDF publicado pela SEFAZ-PE** (ou a entrada do ementário). Número e órgão saem do nome do arquivo e do
  cabeçalho; partes, relator e data, do próprio texto.
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- A 1ª instância do mesmo processo: `orbita-fiscal:decisoes-tate-pe`. O texto da norma: `orbita-fiscal:legislacao-tributaria-pernambuco`. A
  interpretação da SEFAZ em consulta: `orbita-fiscal:resolucoes-consulta-sefaz-pe`. A legislação federal: `orbita-fiscal:legislacao-federal-planalto`.
