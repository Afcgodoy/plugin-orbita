---
name: legislacao-tributaria-rondonia
description: >-
  legislação tributária de Rondônia (SEFIN-RO), em duas camadas: (1) as normas centrais — Lei 688/1996 (ICMS e o processo
  administrativo tributário), RICMS (Decreto 22.721/2018) e os Anexos I a XIII e XVI, Lei 959/2000 (ITCD) e o RITCD,
  Lei 950/2000 (IPVA) e o RIPVA, Lei 4.929/2020 e o Regimento Interno do TATE (Decreto 9.157/2000) e a Constituição do
  Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 1.680 atos
  do Sistema de Legislação da SEFIN-RO: instruções normativas, decretos, leis, resoluções. Use SEMPRE que perguntarem
  sobre ICMS, ITCD ou IPVA de Rondônia, a redação de um artigo, alíquota, isenção, redução de base, crédito presumido,
  diferimento, ST, antecipação, regime especial, multa, prazo de defesa ou recurso ao TATE, ou citarem norma
  rondoniense pelo número. Responda A PARTIR DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária de Rondônia

Base com o **texto da legislação tributária de Rondônia**: 4.175 registros — 2.495 dispositivos das normas centrais e
1.680 atos (1966 a 2026), atualizada no servidor do Orbita (o Sistema de Legislação e o portal da SEFIN-RO). Responda
perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não**
de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ro`, `obter_ro` e `cobertura_ro`, sempre com
`base="legisro"`, e `referencia_legislacao_ro` para a norma central inteira). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFIN-RO** — o Sistema de Legislação da Secretaria de Finanças (legislacao.sefin.ro.gov.br: as normas
numeradas, com o texto em HTML, a categoria, a ementa e a publicação no DOE; também as que o site não lista mas abre pelo
número, como as versões "CONSOLIDADO" das normas centrais e o RICMS de 1998) — e a **ALE/RO** (a Constituição do
Estado); cada ficha traz o link do original (`url`). Convênios e protocolos do CONFAZ ficam fora (estão em
`orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | Lei 688/1996, RICMS (Decreto 22.721/2018) e os Anexos I a XIII e XVI, ITCD (Lei 959/2000 e RITCD), IPVA (Lei 950/2000 e RIPVA), Lei 4.929/2020 e Regimento Interno do TATE, Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_ro` | `pesquisar_ro` (com `tipo="dispositivo"`) e `referencia_legislacao_ro` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Instrução Normativa (679), Decreto (522), Lei (230), Resolução Conjunta (97), Resolução (63), Lei Complementar (33), Ato (31), Portaria (10) | `pesquisar_ro` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede uma instrução normativa, um decreto, uma lei específicos, ou o conjunto de atos de um tema |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ro(base="legisro", texto="diferimento")` |
| Um anexo do RICMS | `pesquisar_ro(base="legisro", texto='"credito presumido"', tipo="dispositivo", norma="Anexo IV")` |
| O PAT na Lei 688/1996 | `pesquisar_ro(base="legisro", texto="defesa prazo", tipo="dispositivo", norma="688")` |
| Um ato pelo número | `pesquisar_ro(base="legisro", especie="Decreto", numero="27246")` |
| Os atos de um tema | `pesquisar_ro(base="legisro", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_ro(base="legisro", documento="Lei 688/1996 (ICMS), art. 99")` |
| A lista das normas centrais | `referencia_legislacao_ro()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_ro(nome="Lei-688-1996-ICMS", artigo="77")` |
| As passagens com o termo (parte do nome serve) | `referencia_legislacao_ro(nome="Anexo-VI-", trecho="cerveja")` |
| Com a redação superada | `referencia_legislacao_ro(nome="Lei-950-2000-IPVA", artigo="3", historico=true)` |
| O que a base cobre | `cobertura_ro(base="legisro")` |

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

Cada resultado traz `titulo`, `identificador`, a `ementa` (no dispositivo, o começo dele), o `texto` e o `url`; `max`
muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_ro` traz um documento
pelo identificador da ficha, como a busca o devolve.

Filtros desta base: `especie` (Instrução Normativa, Decreto, Lei, Resolução Conjunta, Resolução, Lei Complementar, Ato
Normativo, Portaria, Portaria Conjunta, Ato Conjunto, Outros; `Norma consolidada` nos dispositivos), `tipo` (`"ato"` ou
`"dispositivo"`), `norma` (trecho do nome da norma central: `"688"`, `"22.721"` — o RICMS e os anexos —,
`"Regulamento"`, `"Anexo X ("`, `"959"`, `"15.474"`, `"950"`, `"9.963"`, `"4.929"`, `"9.157"`, `"Constituição"`),
`categoria` (a do Sistema de Legislação: `"Decretos"`, `"Leis Ordinárias"`, `"Leis Complementares"`, `"Instrução
Normativa"`, `"Resoluções Conjuntas"`, `"Regulamento do ICMS e ANEXOS (Novo)"`, `"Regulamento do ICMS e ANEXOS
(Antigo)"`, `"Regulamento do IPVA"`, `"Regulamento do ITCD"`), `assunto` (`ICMS`, `IPVA`, `ITCD`, `PAT`, `Taxas`,
`Simples Nacional`, `FUNDAT/FITHA/FECOEP`, `Constituição`), `situacao` (`vigente`, `revogado`) e `numero` (o número do
ato, valor inteiro, sem ponto). Todos menos o número aceitam trecho. `ano` recorta pela data do ato e **deixa de fora
os dispositivos**, que não têm data: para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"22.721"`, `"4.929"`): em `texto`, a busca por `22721` acha só
onde o número aparece sem ponto (45 documentos, contra quase 2 mil com `"22.721"`) — escreva com o ponto. Os
identificadores dos dispositivos são `Lei 688/1996 (ICMS), art. 99`, `RICMS/RO (Decreto 22.721/2018) — Regulamento, art.
48`, `RICMS/RO (Decreto 22.721/2018) — Anexo X (Regimes Especiais), art. 344`, `Constituição do Estado de Rondônia,
art. 3`; os dos atos, `Decreto 27.246/2022`, `Instrução Normativa 51/2020`, `Lei 914/2000`. `obter_ro` aceita também a
forma sem ponto, sem "nº", com o ano de dois dígitos ou pelo decreto da norma central (`"Lei 688/96, art. 99"`,
`"Decreto 22721/2018, art. 48"`) e devolve a ficha com o identificador oficial — cite esse.

## O texto em vigor e a redação superada

Esta base separa o texto em vigor da redação superada:

- no **Sistema de Legislação**, a versão em vigor traz a **nota da alteração** em vermelho numa linha própria,
  **depois** do dispositivo ("Nota: Nova Redação Lei nº 3583, de 9/7/15 – efeitos a partir de 01/07/15"); o dispositivo
  revogado também vem em vermelho ("REVOGADO PELA LEI Nº ...");
- a versão **"CONSOLIDADO"** do site traz a **redação superada** depois do dispositivo, aberta por "Redação original:" ou
  "Redação anterior:", em azul;
- a busca e `referencia_legislacao_ro` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]`; o campo
  `alterado_por` de cada dispositivo lista esses atos;
- `referencia_legislacao_ro(..., historico=true)` mostra o texto com a redação superada entre `[REDAÇÃO SUPERADA: ...]`
  — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás). Sem redação
  superada marcada: `RICMS-RO-Decreto-22721-2018-Anexo-XVI-Siglario-e-Glossario` (e a Constituição);
- os **fatos anteriores ao RICMS de 2018** seguem o RICMS de 1998 (Decreto 8.321/1998), que está na base como atos
  revogados (`categoria="(Antigo)"`);
- nos **atos isolados**, revogado é o que a ementa do sistema marca "REVOGADA" (229 atos). O aviso `mais_recente` não
  serve para artigos (o dispositivo não tem data própria): ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_ro`) | Norma | Último ato alterador anotado pelo site | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-RO` | Constituição do Estado de Rondônia | — | 349.374 |
| `Lei-4929-2020-estrutura-do-TATE` | Lei 4.929/2020 (estrutura do TATE) | LO 5526/23 | 20.398 |
| `Lei-688-1996-ICMS` | Lei 688/1996 (ICMS) | L25-6287 | 272.490 |
| `Lei-950-2000-IPVA` | Lei 950/2000 (IPVA) | L23/5706 | 23.608 |
| `Lei-959-2000-ITCD` | Lei 959/2000 (ITCD) | L25/6012 | 26.280 |
| `Regimento-Interno-do-TATE-Decreto-9157-2000` | Regimento Interno do TATE (Decreto 9.157/2000) | D20/25137 | 58.493 |
| `RICMS-RO-Decreto-22721-2018-Anexo-III-Diferimento` | RICMS/RO (Decreto 22.721/2018) — Anexo III (Diferimento) | Dec. 30728-25 | 29.484 |
| `RICMS-RO-Decreto-22721-2018-Anexo-II-Reducao-de-Base-de-Calculo` | RICMS/RO (Decreto 22.721/2018) — Anexo II (Redução de Base de Cálculo) | Dec. 31618-26 | 177.868 |
| `RICMS-RO-Decreto-22721-2018-Anexo-I-Isencao` | RICMS/RO (Decreto 22.721/2018) — Anexo I (Isenção) | Dec. 31657-26 | 366.680 |
| `RICMS-RO-Decreto-22721-2018-Anexo-IV-Credito-Presumido` | RICMS/RO (Decreto 22.721/2018) — Anexo IV (Crédito Presumido) | Dec. 31616-26 | 46.542 |
| `RICMS-RO-Decreto-22721-2018-Anexo-IX-Transferencia-de-Creditos-Acumulados` | RICMS/RO (Decreto 22.721/2018) — Anexo IX (Transferência de Créditos Acumulados) | Dec. 29856-24 | 33.294 |
| `RICMS-RO-Decreto-22721-2018-Anexo-VII-Antecipacao` | RICMS/RO (Decreto 22.721/2018) — Anexo VII (Antecipação) | Dec. 31965-26 | 28.138 |
| `RICMS-RO-Decreto-22721-2018-Anexo-VIII-Simples-Nacional` | RICMS/RO (Decreto 22.721/2018) — Anexo VIII (Simples Nacional) | Dec. 31961/26 | 28.896 |
| `RICMS-RO-Decreto-22721-2018-Anexo-VI-Substituicao-Tributaria` | RICMS/RO (Decreto 22.721/2018) — Anexo VI (Substituição Tributária) | Dec. 31963-26 | 240.409 |
| `RICMS-RO-Decreto-22721-2018-Anexo-V-Suspensao` | RICMS/RO (Decreto 22.721/2018) — Anexo V (Suspensão) | Dec.26005-21 | 10.052 |
| `RICMS-RO-Decreto-22721-2018-Anexo-XIII-Livros-e-Documentos-Fiscais` | RICMS/RO (Decreto 22.721/2018) — Anexo XIII (Livros e Documentos Fiscais) | Dec. 31660-26 | 119.155 |
| `RICMS-RO-Decreto-22721-2018-Anexo-XII-PA-e-PAT` | RICMS/RO (Decreto 22.721/2018) — Anexo XII (PA e PAT) | Dec. 31965-26 | 90.437 |
| `RICMS-RO-Decreto-22721-2018-Anexo-XI-Produtor-Rural` | RICMS/RO (Decreto 22.721/2018) — Anexo XI (Produtor Rural) | Dec. 29048-24 | 21.119 |
| `RICMS-RO-Decreto-22721-2018-Anexo-X-Regimes-Especiais` | RICMS/RO (Decreto 22.721/2018) — Anexo X (Regimes Especiais) | Dec. 31961-26 | 659.227 |
| `RICMS-RO-Decreto-22721-2018-Anexo-XVI-Siglario-e-Glossario` | RICMS/RO (Decreto 22.721/2018) — Anexo XVI (Siglário e Glossário) | Dec. 22883-18 | 10.928 |
| `RICMS-RO-Decreto-22721-2018-Regulamento` | RICMS/RO (Decreto 22.721/2018) — Regulamento | Dec. 31965/26 | 308.696 |
| `RIPVA-Decreto-9963-2002` | RIPVA (Decreto 9.963/2002) | — | 72.210 |
| `RITCD-Decreto-15474-2010` | RITCD (Decreto 15.474/2010) | — | 43.486 |

`referencia_legislacao_ro()` sem nome lista todas; parte do nome serve (`nome="688"`, `nome="Anexo-XII-"`); o nome
que casa com duas normas devolve as duas para escolher. `artigo` aceita `"77"`, `"17-A"`, `"art. 2º"`; sem `artigo` nem
`trecho` vem o texto inteiro (grande: prefira um dos dois); `max_trechos` (padrão 12) e `contexto` (caracteres em volta
de cada ocorrência, padrão 700) regulam o `trecho`. O site não data a consolidação (`consolidado_em` vem vazio): a
coluna acima é o último ato que ele anota como alterador da norma (`Dec. 31961-26` = Decreto 31.961/2026).

## Hierarquia

- **Lei antes do regulamento.** A Lei 688/1996 institui o ICMS, as penalidades (art. 77) e o processo administrativo
  tributário (o PAT, arts. 81 e seguintes; a consulta, arts. 67 a 70); o RICMS (Decreto 22.721/2018) e os anexos o
  regulamentam (isenções, reduções, diferimento, crédito presumido, substituição tributária, antecipação, regimes
  especiais; o Anexo XII é o PA e o PAT); decretos e instruções normativas detalham e alteram. O ITCD está na Lei
  959/2000 (regulamento: Decreto 15.474/2010); o IPVA na Lei 950/2000 (regulamento: Decreto 9.963/2002); o TATE na Lei
  4.929/2020 e no Regimento Interno (Decreto 9.157/2000). Cite a lei quando a regra estiver nela.
- **Convênio do CONFAZ** autoriza; o benefício só vale em Rondônia depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o publicado pela SEFIN-RO** no Sistema de Legislação (a Constituição, o da ALE/RO, até a EC 179/2026, sem
  a redação anterior): na dúvida, confira no Diário Oficial (o campo `publicacao` diz onde saiu cada ato).
- **Os Anexos XIV, XV e XVII do RICMS** e o RICMS de 1998 vêm como atos inteiros, não em dispositivos.
- **A situação dos atos isolados** vem só da ementa do sistema: o ato sem a marca "REVOGADA" aparece sem situação.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-tate-ro` (TATE, 2ª instância e Câmara Plena) e
  `orbita-fiscal:decisoes-primeira-instancia-ro` (julgador singular); como a SEFIN respondeu a consultas: `orbita-fiscal:consultas-sefin-ro`. Os
  convênios e protocolos que o RICMS internaliza: `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC
  123/2006): `orbita-fiscal:legislacao-federal-planalto`. A jurisprudência judicial: `orbita-fiscal:jurisprudencia-tjro` e `orbita-fiscal:jurisprudencia-trf1`.
