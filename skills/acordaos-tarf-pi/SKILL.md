---
name: acordaos-tarf-pi
description: >-
  acórdãos do TARF do Piauí (Tribunal Administrativo de Recursos Fiscais, SEFAZ-PI), o contencioso administrativo
  tributário piauiense: 2.975 acórdãos das Câmaras e do Tribunal Pleno, inteiro teor de 2017 a 2026, com número, órgão,
  recurso, auto de infração, partes, relator, sessão e desfecho. Use SEMPRE que perguntarem como o TARF do Piauí decide
  um tema de ICMS, pedirem acórdão, ementa ou precedente do Tribunal, citarem número de acórdão (114/2026) ou de auto,
  perguntarem sobre recurso voluntário, reexame necessário ou recurso de revista, ou tratarem de antecipação parcial,
  exclusão do Simples Nacional, crédito fiscal, omissão de saídas, levantamento de estoque, nulidade ou multa no Piauí.
  Responda A PARTIR DESTA BASE, citando número, órgão, data e relator.
---

# Acórdãos do TARF do Piauí

Base com os **acórdãos do Tribunal Administrativo de Recursos Fiscais (TARF) do Piauí**: 2.975 acórdãos — 1ª Câmara
(1.553), 2ª Câmara (1.213), Pleno (209). Por recurso: Recurso Voluntário (2.482), Reexame Necessário (220), Recurso
Voluntário e Reexame Necessário (165), Recurso de Revista (108). A base é atualizada no servidor do Orbita a partir do
Portal da Legislação da SEFAZ-PI: `cobertura_pi(base="tarfpi")` dá os números do dia. Responda **a partir desta
base**. Cite sempre o número com o órgão (`Acórdão 195/2024 (Pleno)`), a data da sessão e o relator — é o que permite
ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pi`, `obter_pi` e `cobertura_pi`, sempre com
`base="tarfpi"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-PI**: os PDFs do tipo "Acórdão" do Portal da Legislação (inteiro teor, de 2018 a 2026); cada ficha
traz o link do original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pi(base="tarfpi", texto="antecipacao parcial")` |
| Frase exata | `pesquisar_pi(base="tarfpi", texto='"exclusao do simples nacional"')` |
| Excluir termo | `pesquisar_pi(base="tarfpi", texto="multa", sem=["nulidade"])` |
| Um período | `pesquisar_pi(base="tarfpi", texto="decadencia", ano="2022-2025")` |
| Só o Pleno | `pesquisar_pi(base="tarfpi", texto='"recurso de revista"', orgao="Pleno")` |
| Uma Câmara | `pesquisar_pi(base="tarfpi", texto="nulidade", orgao="2ª Câmara")` |
| Pelo recurso | `pesquisar_pi(base="tarfpi", texto="credito", recurso="Reexame Necessário")` |
| Pelo resultado do recurso | `pesquisar_pi(base="tarfpi", texto="credito", resultado="provido")` |
| Pelo resultado do lançamento | `pesquisar_pi(base="tarfpi", texto="estoque", lancamento="improcedente")` |
| Um auto de infração | `pesquisar_pi(base="tarfpi", auto="120089630034049")` |
| Uma parte | `pesquisar_pi(base="tarfpi", parte="Agropecuaria")` |
| Um acórdão pelo número | `obter_pi(base="tarfpi", documento="Acórdão 195/2024 (Pleno)")` ou `pesquisar_pi(base="tarfpi", numero="195", ano="2024")` |
| Todos os acórdãos de um número ou auto | `obter_pi(base="tarfpi", documento="114/2026")` ou `obter_pi(base="tarfpi", documento="120089630034049")` |
| Os mais novos primeiro | `pesquisar_pi(base="tarfpi", texto="antecipacao parcial", ordem="recente")` |
| Um julgado por processo | `pesquisar_pi(base="tarfpi", texto="antecipacao parcial", um_por_processo=true)` |
| O que a base cobre | `cobertura_pi(base="tarfpi")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_pi` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa`, o `texto` integral e o `url`; `max` muda o número de
resultados (padrão 10 — com textos integrais, a resposta cresce depressa).

Filtros desta base: `orgao` (`"1ª Câmara"`, `"2ª Câmara"`, `"Pleno"`), `recurso` (`"Recurso Voluntário"`, `"Reexame
Necessário"`, `"Recurso de Revista"`), `resultado` (`"provido"`, `"parcialmente provido"`, `"não provido"`, `"não
conhecido"`, `"extinto"`), `lancamento` (`"procedente"`, `"parcialmente procedente"`, `"improcedente"`, `"nulo"`),
`tributo` (`"ICMS"`, `"IPVA"`, `"ITCMD"`), `auto` (o número do auto de infração), `parte` (o recorrente ou o
recorrido), `relator` e `numero` (o número do acórdão, valor inteiro; a numeração recomeça a cada ano: junte `ano`).
`resultado`, `lancamento` e `numero` comparam o valor inteiro; os outros aceitam trecho. `ano` recorta pelo ano da
sessão. Esta base não tem filtro de processo: o caso se segue pelo **auto**.

**Leia o desfecho antes de citar.** A ficha traz `resultado_recurso` e `lancamento` — lidos da DECISÃO e da ementa: o
que ficou do recurso e do auto; `unanime` diz a votação. É leitura de regra: confirme no texto quando for decisivo.
Traz também o **auto** de infração, as **partes**, a **decisão recorrida** (o número da decisão de 1ª instância), a
**decisão** (o parágrafo "DECISÃO") e o **valor** do auto.

## A escala do contencioso piauiense

- **1ª instância** (julgador singular do Corpo de Julgadores): julga a impugnação. As decisões de 1ª instância não são
  publicadas no portal.
- **Câmaras** (a Primeira e a Segunda): o **recurso voluntário** do contribuinte e o **reexame necessário** da decisão
  contrária à Fazenda.
- **Tribunal Pleno**: o **recurso de revista** (decisões divergentes; sem acórdão paradigma, não é conhecido), as
  consultas, as restituições e a arguição de inconstitucionalidade.
- **Antes de citar o acórdão de Câmara, procure o do Pleno no mesmo auto** (`auto=` na busca, ou `obter_pi` com o
  número do auto). Não vincula o Judiciário.

## Cronologia: a data decide

1. **Informe a data da sessão** e a norma da época: o RICMS de 2023 (Decreto 21.866) substituiu o Decreto 13.500/2008,
   que os acórdãos citam para os fatos até 07/03/2023 — confira a redação da época em `orbita-fiscal:legislacao-tributaria-piaui`.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **Não há acórdãos antes de 2018** no portal (os do antigo Conselho de Contribuintes não foram publicados).

## Limites

- **O texto é o PDF publicado pela SEFAZ-PI.** Número, órgão, partes, relator, data e desfecho saem do próprio texto.
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- O texto da norma: `orbita-fiscal:legislacao-tributaria-piaui`. A interpretação da SEFAZ em consulta: `orbita-fiscal:consultas-sefaz-pi`. A
  legislação federal: `orbita-fiscal:legislacao-federal-planalto`.
