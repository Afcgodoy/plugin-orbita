---
name: legislacao-tributaria-para
description: >-
  legislação tributária do Pará (SEFA-PA), em duas camadas: (1) as normas centrais — Lei 5.530/1989 (ICMS), RICMS
  (Decreto 4.676/2001, o texto integral com os anexos), Lei 5.529/1989 e Decreto 2.150/2006 (ITCD), Lei 6.017/1996 e
  Decreto 2.703/2006 (IPVA), Lei 6.182/1998 (processo administrativo tributário), LC 58/2006 (Código do Contribuinte) e
  a Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou
  trecho; (2) 6.011 atos do índice de legislação da SEFA-PA: decretos, portarias, instruções normativas, resoluções,
  leis. Use SEMPRE que perguntarem sobre ICMS, ITCD ou IPVA do Pará, a redação de um artigo, alíquota, isenção, crédito
  presumido, antecipação especial, diferimento, ST, MVA, multa, prazo de impugnação ou recurso ao TARF, ou citarem norma
  paraense pelo número. Responda A PARTIR DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária do Pará

Base com o **texto da legislação tributária do Pará**: 8.989 registros — 2.978 dispositivos das normas centrais e 6.011
atos (1959 a 2026). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo,
parágrafo, inciso), e **não** de memória nem de pesquisa na web. A base é atualizada no servidor do Orbita, que confere
o índice de legislação do site da SEFA-PA e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pa`, `obter_pa` e `cobertura_pa`, sempre com
`base="legispa"`, e `referencia_legislacao_pa` para o texto inteiro das normas centrais). Se as ferramentas não
estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFA-PA** — os PDFs do índice de legislação do site da Secretaria da Fazenda (o menu "Legislação", que
abre o site antigo, antigo.sefa.pa.gov.br: leis, decretos, instruções normativas, portarias, resoluções, decretos
legislativos, emendas e a Constituição; as normas centrais pelos textos consolidados da SEFA), com a ementa da tabela do
índice; cada ficha traz o link do original (`url`). A legislação externa (federal, CONFAZ) fica fora (os convênios e
protocolos estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | Lei 5.530/1989, RICMS (Decreto 4.676/2001) com os anexos, ITCD (Lei 5.529/1989 e Decreto 2.150/2006), IPVA (Lei 6.017/1996 e Decreto 2.703/2006), Lei 6.182/1998, LC 58/2006, Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_pa` | `pesquisar_pa` (com `tipo="dispositivo"`) e `referencia_legislacao_pa` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Decreto (2.284), Portaria (1.685), Instrução Normativa (815), Resolução (535), Lei (309), Emenda Constitucional (100), Decreto Legislativo (58), Portaria (Coordenação da CEEAT - IPVA/ITCD) (42) | `pesquisar_pa` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede um decreto, uma portaria, uma instrução normativa específicos, ou o conjunto de atos de um tema |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_pa(base="legispa", texto="antecipacao especial")` |
| Só o RICMS em vigor | `pesquisar_pa(base="legispa", texto="diferimento", tipo="dispositivo", norma="RICMS/PA")` |
| O processo administrativo tributário | `pesquisar_pa(base="legispa", texto="impugnacao prazo", tipo="dispositivo", norma="6.182")` |
| Um ato pelo número | `pesquisar_pa(base="legispa", especie="Decreto", numero="5652")` |
| Os atos de um tema | `pesquisar_pa(base="legispa", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_pa(base="legispa", documento="Lei 5.530/1989 (ICMS), art. 2")` |
| A lista das normas centrais | `referencia_legislacao_pa()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_pa(nome="Lei-5530-1989-ICMS", artigo="2")` |
| As passagens com um termo | `referencia_legislacao_pa(nome="RICMS-PA-Decreto-4676-2001-texto-integral", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_pa(nome="Lei-6017-1996-IPVA", artigo="3", historico=true)` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (filtros, última carga) | `cobertura_pa(base="legispa")` |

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
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento). A
`cauda` lista só os títulos dos resultados seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_pa`
com o identificador.

Cada resultado traz o título, a ementa (no dispositivo, o começo dele), o texto e o link; `max` muda o número de
resultados (até 500) e `sem` exclui os documentos que têm a palavra. `obter_pa` traz um documento pelo identificador
da ficha ou pelo número, com ou sem ponto (`documento="Decreto 5652/2026"`, `documento="Lei 5530/1989, art. 2"`).

Filtros desta base: `especie` (Decreto, Portaria, Instrução Normativa, Resolução, Lei, Emenda Constitucional, Decreto
Legislativo, Lei Complementar, Norma consolidada), `tipo` (`ato` ou `dispositivo`), `norma` (trecho do nome da norma
central: `5.530`, `RICMS/PA`, `5.529`, `2.150`, `6.017`, `2.703`, `6.182`, `Complementar 58`, `Constituição`),
`categoria` (a lista do índice: `Decretos`, `Portarias`, `Instruções Normativas`, `Leis`, `Resoluções`, `Constituição`,
`Decretos Legislativos`), `assunto` (`ICMS`, `IPVA`, `ITCD`, `Taxa`), `situacao` (`vigente`, `revogado`) e `numero` (o
número do ato, valor inteiro). Todos menos o número aceitam trecho. `ano` recorta pela data do ato e **deixa de fora os
dispositivos**, que não têm data: para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"5.530"`, `"4.676"`): na busca por `texto`, `5530` acha só
onde o número aparece sem ponto. Escreva-os com ponto. Os identificadores dos dispositivos são `Lei 5.530/1989 (ICMS),
art. 2`, `Lei 6.182/1998 (Procedimentos Administrativo-Tributários), art. 1-A`, `Constituição do Estado do Pará, art.
5`, `RICMS/PA (Decreto 4.676/2001), texto integral, Anexo I, art. 174`; os dos atos, `Decreto 5.652/2026`, `Portaria
428/2026`, `Instrução Normativa 16/2013`, `Lei Complementar 58/2006`.

## O texto em vigor e a redação superada

Esta base separa o texto em vigor da redação superada:

- nos **consolidados da SEFA** (as normas centrais e muitos atos), o texto em vigor vem em preto; a **nota da
  alteração** vem em vermelho e **antes** do dispositivo ("Redação dada ao inciso IX do art. 2º pela Lei 6.523/02,
  efeitos a partir de 01.01.03."); a **redação superada** vem em verde, aberta pela nota dela ("Redação anterior dada ao
  inciso IX do art. 2º, pela Lei 6.012/96, efeitos de 30.12.96 a 31.12.02.");
- a busca e `referencia_legislacao_pa` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]`; o campo
  `alterado_por` de cada dispositivo lista esses atos;
- `referencia_legislacao_pa(..., historico=true)` mostra o texto com a redação superada entre `[REDAÇÃO SUPERADA:
  ...]` — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás);
- nos **atos isolados**, o site não diz a situação (vigente ou revogado): a base marca revogado só o que o próprio texto
  diz (456 atos). O campo `mais_recente` ("↻ a mais recente sobre este tema é...") não serve para artigos (o
  dispositivo não tem data própria): ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_pa`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-PA` | Constituição do Estado do Pará | 21/10/2026 | 373.149 |
| `Lei-5529-1989-ITCD` | Lei 5.529/1989 (ITCD) | 01/01/2020 | 26.432 |
| `Lei-5530-1989-ICMS` | Lei 5.530/1989 (ICMS) | 22/12/2025 | 148.935 |
| `Lei-6017-1996-IPVA` | Lei 6.017/1996 (IPVA) | 11/12/2025 | 38.233 |
| `Lei-6182-1998-Procedimentos-Administrativo-Tributarios` | Lei 6.182/1998 (Procedimentos Administrativo-Tributários) | 17/03/2022 | 125.076 |
| `Lei-Complementar-58-2006-Codigo-do-Contribuinte` | Lei Complementar 58/2006 (Código do Contribuinte) | 12/06/2019 | 24.198 |
| `Regulamento-do-IPVA-Decreto-2703-2006` | Regulamento do IPVA (Decreto 2.703/2006) | 22/04/2026 | 52.494 |
| `Regulamento-do-ITCD-Decreto-2150-2006` | Regulamento do ITCD (Decreto 2.150/2006) | 01/01/2026 | 8.810 |
| `RICMS-PA-Decreto-4676-2001-texto-integral` | RICMS/PA (Decreto 4.676/2001), texto integral | 24/07/2026 | 2.664.072 |

`referencia_legislacao_pa()` sem nome lista todas; parte do nome serve (`nome="6017"`, `nome="texto-integral"`), se
não for de duas normas: a que casa com duas (`nome="5530"`) devolve um `erro` com as duas para escolher — use o nome
inteiro. `artigo` aceita `"2"`, `"1-A"`. Sem `artigo` nem `trecho` vem o texto inteiro, que é grande: prefira um dos
dois. `max_trechos` limita as passagens devolvidas por `trecho`. Estão só para conferência (a busca usa os
consolidados da SEFA): `RICMS-PA-Decreto-4676-2001-texto-atual`, `Constituicao-Estadual-PA-Legispara`,
`Lei-5530-1989-ICMS-texto-compilado-do-Legispara`, `Lei-6182-1998-publicacao-da-CGE`.

## Hierarquia

- **Lei antes do regulamento.** A Lei 5.530/1989 institui o ICMS (as penalidades no art. 78); o RICMS (Decreto
  4.676/2001) e os anexos o regulamentam (isenções, reduções, crédito presumido, substituição tributária, antecipação,
  obrigações acessórias); decretos, instruções normativas, portarias e resoluções detalham e alteram. O ITCD está na
  Lei 5.529/1989 (regulamento: Decreto 2.150/2006); o IPVA na Lei 6.017/1996 (regulamento: Decreto 2.703/2006). Cite a
  lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao TARF, consulta) está na Lei 6.182/1998; os direitos
  do contribuinte, na LC 58/2006.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Pará depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o publicado pela SEFA-PA** no índice de legislação: na dúvida, confira no Diário Oficial.
- **A situação dos atos isolados** não vem do site: o ato aparece sem situação, salvo quando o próprio texto diz que
  foi revogado.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-tarf-pa` (TARF: Câmaras Permanentes de Julgamento e Tribunal Pleno); como a
  SEFA respondeu a consultas: `orbita-fiscal:consultas-sefa-pa`. Os convênios e protocolos que o RICMS internaliza:
  `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC 123/2006): `orbita-fiscal:legislacao-federal-planalto`. A
  jurisprudência judicial: `orbita-fiscal:jurisprudencia-tjpa` e `orbita-fiscal:jurisprudencia-trf1`.
