---
name: pareceres-pgfn
description: >-
  Pareceres da PGFN (Procuradoria-Geral da Fazenda Nacional): 220 pareceres de 2017 a 2026 — os tributários que a PGFN
  publica na Cidadania Tributária, com a tese que ela mesma resume, e os do Regime de Recuperação Fiscal dos estados —,
  com número, data, ementa, tese, conclusão, parecerista, processo SEI, consulente, normas citadas e os pareceres que
  citam e que os citam. Use SEMPRE que perguntarem qual o entendimento da PGFN, pedirem um Parecer SEI ou Parecer
  PGFN/CAT, ou tratarem de interpretação da legislação tributária federal pela Procuradoria (contribuições, IRPF,
  IRPJ, CSLL, PIS, Cofins, IPI, Simples Nacional, prescrição, repetição de indébito, dívida ativa, benefícios fiscais,
  IBS e CBS) ou do Regime de Recuperação Fiscal (LC 159/2017, LC 178/2021). Responda A PARTIR DESTA BASE, citando a
  espécie, o número, a data, a tese e a conclusão.
---

# Pareceres da PGFN

Base com os **pareceres da Procuradoria-Geral da Fazenda Nacional (PGFN)** que a própria PGFN e o Conselho de
Supervisão do RRF publicam: 220 pareceres de **04/2017 a 08/2026** — 185 **tributários** (Cidadania
Tributária) e 36 do **Regime de Recuperação Fiscal**. Espécies: Parecer SEI (169), Parecer PGFN/CAT (40), Parecer Conjunto SEI (5), Nota SEI (4), Despacho SEI (1), Parecer PGFN/CAT/CRJ (1). Por ano: 2017 (13), 2018 (34), 2019 (26), 2020 (15), 2021 (35), 2022 (19), 2023 (20), 2024 (16), 2025 (18), 2026 (11). Responda **a partir
desta base**, citando a espécie e o número como a ficha os escreve (`Parecer SEI nº 3098/2023/MF`, `Parecer PGFN/CAT nº
1563/2017`), a data, a **tese** e a **conclusão** — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pareceres_pgfn`, `obter_parecer_pgfn` e
`cobertura_pareceres_pgfn`), numa base própria, separada das outras. As páginas da PGFN e do Conselho são conferidas
toda semana e o que mudou é carregado no servidor do Orbita. Se as ferramentas não estiverem disponíveis nesta
conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita › Conectar** (entra com a
conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa, diga isso ao usuário —
não responda de memória.

As fontes são duas páginas oficiais (campo `colecao`):
- **Tributários** — as páginas por ano "Pareceres PGFN" da **Cidadania Tributária da PGFN** (gov.br/pgfn), 2017 em
  diante: cada parecer com o PDF e a **tese** que a própria PGFN resume ("A Procuradoria da Fazenda Nacional entende
  que: ...", campo `tese`);
- **Regime de Recuperação Fiscal** — a pasta "Pareceres PGFN" do **Conselho de Supervisão do RRF** (gov.br/fazenda),
  2018–2023.

Cada ficha traz o link do PDF (`url`). Os demais campos (data, parecerista, processo, conclusão) saem do **texto** do
PDF.

## Como pesquisar

`pesquisar_pareceres_pgfn(texto="salario-maternidade contribuicao")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pareceres_pgfn(texto="salario-maternidade contribuicao")` |
| Frase exata | `pesquisar_pareceres_pgfn(texto='"repeticao de indebito"')` |
| Palavra composta | escreva como o texto, com o hífen (`salario-maternidade`) ou como duas palavras soltas (`salario maternidade`); entre aspas e sem o hífen (`'"salario maternidade"'`) não acha |
| Só os tributários / só os do RRF | `pesquisar_pareceres_pgfn(texto="prescricao", colecao="tributarios")` · `pesquisar_pareceres_pgfn(texto="vedacoes", colecao="recuperação fiscal")` |
| Um parecer pelo número | `obter_parecer_pgfn(parecer="3098/2023")` (aceita `Parecer SEI nº 3098/2023/MF`, `PGFN/CAT 1563/2017`, `13142` e o número do documento SEI) |
| Quem consultou | `pesquisar_pareceres_pgfn(texto="", consulente="Receita Federal")` (ou `"Tesouro"`, `"Conselho"`) |
| Uma norma citada | `pesquisar_pareceres_pgfn(texto="", norma="LC 214/2025")` (`"Lei Complementar 214"`, `"Lei 9.430/1996"`, `"LRF"` também servem) |
| Um estado (os do RRF) | `pesquisar_pareceres_pgfn(texto="vedacoes", estado="RJ")` |
| Um processo SEI (todos os pareceres dele) | `obter_parecer_pgfn(parecer="12105.100709/2021-58")` |
| Texto integral | `obter_parecer_pgfn(parecer="...")` com o identificador que a busca devolveu |
| Os mais novos primeiro | `pesquisar_pareceres_pgfn(texto="ibs cbs", ordem="recente")` |
| Uma ação no STF | `pesquisar_pareceres_pgfn(texto="6930")` — só o número, como o texto o escreve (o "nº" entre a sigla e o número impede a frase `"ADI 6930"`; com ou sem o ponto do milhar, tente as duas) |
| O que a base cobre | `cobertura_pareceres_pgfn()` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve. Texto vazio
com um filtro lista pelo filtro.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três
documentos (e a busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua
sozinha para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação;
os que casaram com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo
`busca_ampla` da resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a
lista se leria como casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base);
`amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada); `mais_recente` diz qual é o mais
novo e onde está; a `cauda` lista só os títulos dos resultados seguintes.

O `texto` de cada resultado é a **passagem que casou** com a busca, não o começo do documento; `obter_parecer_pgfn`
traz o parecer inteiro, e `max` muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a
têm. `obter_parecer_pgfn` aceita o identificador da ficha e também outras formas (sem os zeros, sem a sigla, só o
número com o ano; `"13142"` sem o ano traz todos com esse número): cite o `identificador` que a resposta devolver.

Filtros desta base: `colecao` (`tributarios` ou `recuperação fiscal`; trecho serve), `consulente` (Receita Federal (RFB) (62), Conselho de Supervisão do Regime de Recuperação Fiscal (CSRRF) (29), Consulta interna da PGFN (15), Secretaria do Tesouro Nacional (STN) (14), Secretaria Especial de Fazenda (1)), `estado`
(Rio de Janeiro (RJ) (47), São Paulo (SP) (36), Rio Grande do Sul (RS) (24), Distrito Federal (DF) (13), Minas Gerais (MG) (8), Paraná (PR) (8); o nome ou a sigla — quase só os do RRF), `parecerista`, `orgao` (`Assuntos Tributários`, `Assuntos
Financeiros`, `CSRRF`), `norma` (como a ficha escreve, `LC 178/2021`, `Decreto 10.681/2021` — outras grafias também
são reconhecidas), `assunto` (o assunto do nome do arquivo no portal), `processo` e `numero` (o número do parecer,
valor inteiro). `ano` recorta pelo ano do parecer (`"2025"` ou `"2020-2026"`).

Cada ficha traz a **coleção**, a **tese** (o resumo que a PGFN publica dos tributários: 179 pareceres), o
**órgão**, a **ementa** (sem a classificação de acesso — "DOCUMENTO PÚBLICO...", que fica no campo `classificacao`), a
**conclusão inteira** (o trecho do "Ante o exposto" ou do capítulo de conclusão em diante; `obter_parecer_pgfn` traz o
parecer inteiro), o consulente, o processo SEI, as normas citadas, `pareceres_citados` e **`citado_por`** (os da base
que o citam), o documento SEI, a data da aprovação (a assinatura do "Aprovo") e as assinaturas.

## Onde o parecer pesa

- **É a manifestação jurídica da PGFN, órgão consultivo**: nos tributários, a interpretação da legislação em consulta da
  Receita Federal, de outro órgão ou interna — a **tese** é a forma que a própria PGFN dá ao entendimento; nos do RRF, a
  resposta ao Conselho de Supervisão ou à STN. O parecer aprovado orienta a administração; **não vincula o Judiciário**,
  e o contribuinte não está obrigado a ele.
- **Um parecer posterior pode rever o anterior**: antes de citar, veja `citado_por` (33 pareceres são
  citados por outro da base) e busque o tema com `ordem="recente"`.
- **1 é do próprio Conselho de Supervisão** (o 17782/2021), não da PGFN: a ficha avisa.
- **Sob a norma da época**: a reforma tributária (EC 132/2023, LC 214/2025) e, no RRF, a LC 178/2021 mudaram o regime —
  diga ao usuário a data do parecer e confira o dispositivo em `orbita-fiscal:legislacao-federal-planalto`.

## Limites

- **Só os pareceres que a PGFN e o Conselho publicam** nessas páginas: não é o acervo inteiro de pareceres da PGFN, e a
  ausência de resultado não prova que a PGFN não se manifestou.
- **47 pareceres, quase todos de 2017–2018, foram lidos por OCR** (PDF digitalizado ou com camada de texto
  ruim; campo `ocr`): a ficha avisa e pode haver erro de leitura — confira no PDF (`url`). Nesses, quando o cabeçalho
  está ilegível, o número vem do título da página e a ementa é a tese.
- **Data, parecerista, processo e conclusão saem do texto**; 13 digitalizados ficaram sem data legível.
  Quando o parecer não marca a conclusão, ou ela só remete aos itens do corpo, a ficha avisa — leia então o parecer
  inteiro com `obter_parecer_pgfn`.
- **Leia os avisos**: a aprovação que diverge do parecerista (no 8693/2021 o despacho inverte a conclusão), a data
  do fecho diferente da assinatura, o voto vencido, o número do nome do arquivo que o texto não traz.

## Skills vizinhas

- A legislação federal (CTN, leis, decretos, LC 159/2017, LC 178/2021, LC 214/2025): `orbita-fiscal:legislacao-federal-planalto`. As normas da Receita e da PGFN (IN, portarias, pareceres normativos): `orbita-fiscal:normas-receita-federal`. As Soluções de Consulta da RFB: `orbita-fiscal:solucoes-consulta-rfb`. O CARF: `orbita-fiscal:jurisprudencia-carf`. O STF e o STJ: `orbita-fiscal:jurisprudencia-stf`, `orbita-fiscal:jurisprudencia-stj`. O TCU: `orbita-juridica:jurisprudencia-tcu`.
