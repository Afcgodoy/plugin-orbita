---
name: legislacao-tributaria-pernambuco
description: >-
  legislação tributária de Pernambuco (SEFAZ-PE), em duas camadas: (1) as normas centrais — Lei 15.730/2016 (ICMS),
  RICMS (Decreto 44.650/2017) com os Anexos (benefícios, substituição e antecipação tributária), Lei 13.974/2009 e
  Decreto 60.078/2025 (ITCMD), Lei 10.849/1992 e Decreto 55.937/2023 (IPVA), Lei 10.654/1991 (processo administrativo
  tributário), Lei 11.514/1997 (penalidades), Lei 7.550/1977 (TFUSP) e a Constituição —, um DISPOSITIVO por resultado,
  com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 6.723 atos do site desde 1984: decretos, portarias
  SF, IN, leis, informativos fiscais. Use SEMPRE que perguntarem sobre ICMS, ITCMD, IPVA ou PRODEPE de Pernambuco, a
  redação de um artigo, alíquota, isenção, antecipação, ST, multa, prazo de impugnação ou recurso no TATE, ou citarem
  norma pernambucana pelo número. Responda A PARTIR DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária de Pernambuco

Base com o **texto da legislação tributária de Pernambuco**: 9.122 registros — 2.399 dispositivos das normas centrais e
6.723 atos (1984 a 2026), atualizada toda semana no servidor do Orbita (os índices da legislação do site da SEFAZ-PE).
Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e
**não** de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pe`, `obter_pe` e `cobertura_pe`, sempre com
`base="legispe"`, e `referencia_legislacao_pe` para a norma central inteira). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-PE** — os atos que o site publica na Legislação Estadual (www.sefaz.pe.gov.br, índices anuais
desde 1984: leis, leis complementares, decretos, portarias SF, instruções normativas, ordens de serviço, cada um
consolidado pela própria SEFAZ), os Informativos Fiscais, Normas e Tabelas e as ementas dos Regimes Especiais — e, na
Constituição, a **ALEPE** (texto anotado); cada ficha traz o link do original (`url`). Convênios e protocolos do CONFAZ
ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | Lei 15.730/2016, RICMS (Decreto 44.650/2017) com os Anexos, ITCMD, IPVA, PAT, penalidades, TFUSP, Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_pe` | `pesquisar_pe` (com `tipo="dispositivo"`) e `referencia_legislacao_pe` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Decreto (2.975), Portaria (2.189), Instrução Normativa (830), Lei (534), Lei Complementar (83), Informativo Fiscal (76), Portaria Conjunta (18), Ordem de Serviço (13), Tabela (3), Regimes Especiais (ementas) (1), Ato (1) | `pesquisar_pe` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede um decreto, uma portaria, uma IN específicos, ou o conjunto de atos de um tema |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_pe(base="legispe", texto="ITCMD aliquota")` |
| Só o RICMS | `pesquisar_pe(base="legispe", texto="antecipacao tributaria", tipo="dispositivo", norma="RICMS")` |
| O processo administrativo tributário | `pesquisar_pe(base="legispe", texto="impugnacao prazo", tipo="dispositivo", norma="PAT")` |
| Um ato pelo número | `pesquisar_pe(base="legispe", especie="Decreto", numero="58007")` |
| Os atos de um tema | `pesquisar_pe(base="legispe", assunto="PRODEPE", tipo="ato", ordem="recente")` |
| Um documento pelo identificador | `obter_pe(base="legispe", documento="Lei 15.730/2016 (ICMS), art. 2")` |
| A lista das normas centrais | `referencia_legislacao_pe()` |
| Um artigo, com o ato da redação | `referencia_legislacao_pe(nome="Lei-15730-2016-ICMS", artigo="2")` |
| Os artigos de um Anexo do RICMS | `pesquisar_pe(base="legispe", texto='"anexo 37" antecipacao', tipo="dispositivo")` |
| As passagens com um termo | `referencia_legislacao_pe(nome="RICMS-PE-Decreto-44650-2017", trecho="energia eletrica")` |
| Com a redação anterior | `referencia_legislacao_pe(nome="Lei-13974-2009-ITCMD", artigo="1", historico=true)` |
| O que a base cobre | `cobertura_pe(base="legispe")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_pe` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa` (no dispositivo, o começo dele), o `texto` e o `url`; `max`
muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_pe` traz um documento
pelo identificador da ficha, como a busca o devolve.

Filtros desta base: `especie` (Decreto, Portaria, Instrução Normativa, Lei, Lei Complementar, Portaria Conjunta, Ordem
de Serviço, Informativo Fiscal, Tabela, Norma consolidada), `tipo` (`"ato"` ou `"dispositivo"`), `norma` (trecho do
nome da norma central: `"15.730"`, `"RICMS/PE"`, `"13.974"`, `"10.849"`, `"PAT"`, `"Penalidades"`, `"Constituição"`),
`categoria` (a pasta do site: `"decretos/2025"`, `"portarias/2016"`, `"informativos-fiscais"`), `assunto` (o tema da
"Legislação Consolidada por Assunto" do site: `"PRODEPE"`, `"Antecipação Tributária"`, `"Autopeças"`, `"IPVA"`,
`"ITCMD"`), `situacao` (`"vigente"`, `"revogado"`, `"alterado"`) e `numero` (o número do ato, valor inteiro). Todos
menos o número aceitam trecho. `ano` recorta pela data do ato e **deixa de fora os dispositivos**, que não têm data:
para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"15.730"`, `"44.650"`): a busca por `15730` acha só onde o
número aparece sem ponto — escreva com ponto. Os identificadores dos dispositivos são `Lei 15.730/2016 (ICMS), art. 2`,
`RICMS/PE (Decreto 44.650/2017), art. 330`, `Lei 10.654/1991 (PAT), art. 14`, `Constituição do Estado de Pernambuco,
ADCT, art. 1`; os dos atos, `Decreto 60.078/2025`, `Portaria 48/2020`, `IN 18/2016`, `LC 563/2025`, `Ordem de Serviço
1/2009`.

## O texto em vigor e a redação anterior

A SEFAZ-PE publica cada ato **consolidado**: a redação em vigor traz o ato que a deu entre parênteses ("(Dec.
50.840/2021)", "(LCE 563/2025 – efeitos a partir de 1º.01.2026)") e a redação anterior fica logo abaixo, com a data até a
qual valeu ("Redação anterior, efeitos até 31.12.2025: ..."). Esta base separa os dois:

- a busca e `referencia_legislacao_pe` mostram o **texto em vigor**, com os parênteses (que dizem o ato e, às vezes, a
  data de efeitos); o campo `alterado_por` de cada dispositivo lista esses atos ("Lei Complementar" para LCE, "Decreto"
  para Dec.);
- `referencia_legislacao_pe(..., historico=true)` mostra o texto com a redação anterior entre `[REDAÇÃO SUPERADA: ...]`
  — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás);
- nos **atos isolados**, o texto vem consolidado do mesmo jeito, com a redação anterior entre `[REDAÇÃO SUPERADA: ...]`:
  leia só o que está fora dos colchetes como em vigor. O campo `mais_recente` não serve para artigos (o dispositivo não
  tem data própria): ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_pe`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-PE` | Constituição do Estado de Pernambuco | — | 306.733 |
| `Decreto-55937-2023-Regulamento-do-IPVA` | Decreto 55.937/2023 (Regulamento do IPVA) | — | 18.463 |
| `Decreto-60078-2025-Regulamento-do-ITCMD-Anexo-2` | Decreto 60.078/2025 (Regulamento do ITCMD, Anexo 2) | — | 11.226 |
| `Lei-10654-1991-PAT` | Lei 10.654/1991 (PAT) | — | 142.625 |
| `Lei-10849-1992-IPVA` | Lei 10.849/1992 (IPVA) | — | 48.944 |
| `Lei-11514-1997-Penalidades` | Lei 11.514/1997 (Penalidades) | — | 79.478 |
| `Lei-13974-2009-ITCMD` | Lei 13.974/2009 (ITCMD) | — | 39.633 |
| `Lei-15730-2016-ICMS` | Lei 15.730/2016 (ICMS) | — | 163.997 |
| `Lei-15730-2016-ICMS-ALEPE` | Lei 15.730/2016 (ICMS) — texto anotado da ALEPE | — | 205.785 |
| `Lei-7550-1977-TFUSP` | Lei 7.550/1977 (TFUSP) | — | 73.995 |
| `RICMS-PE-Decreto-44650-2017` | RICMS/PE (Decreto 44.650/2017) | — | 1.403.824 |

`referencia_legislacao_pe()` sem nome lista todas; parte do nome serve (`nome="13974"`, `nome="PAT"`, `nome="RICMS"`).
`artigo` aceita `"2"`, `"12-A"`, `"art. 2º"`; na Constituição, os do Ato das Disposições Constitucionais
Transitórias, `ADCT, art. N`. Os **artigos dos Anexos do RICMS** não se pedem por `artigo` (que só alcança os artigos
do Regulamento): ache-os pela busca com `tipo="dispositivo"` — o identificador traz o Anexo e a nota da redação, ex.
`RICMS/PE (Decreto 44.650/2017), Anexo 37 (DEC. 53.565/2022 - EFEITOS A PARTIR DE 1º.10.2022), art. 26` — e leia o
artigo com `obter_pe` por esse identificador, ou use `trecho` com o termo do Anexo. Sem `artigo` nem `trecho`, vem o
texto inteiro (grande: prefira um dos dois). `trecho` ignora acento e caixa; `contexto` (caracteres ao redor, padrão
700) e `max_trechos` (padrão 12) ajustam o recorte. A `Lei-15730-2016-ICMS-ALEPE` é o texto anotado da Assembleia (a
redação revogada tachada), para conferência.

## Hierarquia

- **Lei antes do regulamento.** A Lei 15.730/2016 institui o ICMS; o RICMS (Decreto 44.650/2017) e os seus Anexos o
  regulamentam (benefícios fiscais, substituição e antecipação tributária, o PRODEPE e outros programas); decretos,
  portarias SF e instruções normativas detalham e alteram. As penalidades estão na Lei 11.514/1997; o ITCMD na Lei
  13.974/2009 (e no Decreto 60.078/2025); o IPVA na Lei 10.849/1992 e no Decreto 55.937/2023. Cite a lei quando a regra
  estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao TATE, consulta) está na Lei 10.654/1991.
- **Convênio do CONFAZ** autoriza; o benefício só vale em Pernambuco depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o consolidado pela SEFAZ-PE** ("Estes textos legais não substituem os publicados em cada DOE"): na dúvida,
  confira no Diário Oficial. Uma minoria de atos (decretos de 1989, portarias de 1990/1992, ordens de serviço antigas)
  teve o índice ou o link quebrado no site e não está aqui.
- **Instruções normativas e portarias** muitas vezes não têm ementa (abrem em "O SECRETÁRIO DA FAZENDA..."): leia o
  campo `texto` do ato (ou `obter_pe` com o identificador).
- **Informativos Fiscais** são orientação da SEFAZ, não norma.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-tate-pe` (Turmas e Pleno) e `orbita-fiscal:decisoes-tate-pe` (1ª instância); como a SEFAZ
  respondeu a consultas: `orbita-fiscal:resolucoes-consulta-sefaz-pe`. Os convênios e protocolos que o RICMS internaliza:
  `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC 123/2006): `orbita-fiscal:legislacao-federal-planalto`. A
  jurisprudência federal da região: `orbita-fiscal:jurisprudencia-trf5`.
