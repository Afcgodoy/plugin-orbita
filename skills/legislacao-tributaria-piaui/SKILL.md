---
name: legislacao-tributaria-piaui
description: >-
  legislação tributária do Piauí (SEFAZ-PI), em duas camadas: (1) as normas centrais — Lei 4.257/1989 (ICMS e
  penalidades), RICMS (Decreto 21.866/2023) com os Anexos I a X, o RICMS anterior (Decreto 13.500/2008, vigente até
  07/03/2023), Lei 4.261/1989 (ITCMD), Lei 4.548/1992 (IPVA), Lei 6.949/2017 (processo administrativo tributário) e a
  Constituição —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 2.990
  atos do Portal da Legislação: decretos, portarias, Atos Normativos UNATRI, IN, leis. Use SEMPRE que perguntarem sobre
  ICMS, ITCMD ou IPVA do Piauí, a redação de um artigo, alíquota, isenção, antecipação parcial, diferimento, ST, multa,
  prazo de impugnação ou recurso, ou citarem norma piauiense pelo número. Responda A PARTIR DESTA BASE, citando norma e
  dispositivo.
---

# Legislação tributária do Piauí

Base com o **texto da legislação tributária do Piauí**: 8.530 registros — 5.540 dispositivos das normas centrais e
2.990 atos (1988 a 2026), atualizada no servidor do Orbita a partir do Portal da Legislação da SEFAZ-PI (as listas e as
fichas de cada documento). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo
(artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pi`, `obter_pi` e `cobertura_pi`, sempre com
`base="legispi"`, e `referencia_legislacao_pi` para a norma central inteira). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-PI** — os documentos do Portal da Legislação (portaldalegislacao.sefaz.pi.gov.br: leis, leis
complementares, decretos, portarias, Atos Normativos UNATRI, instruções normativas, comunicados, atos declaratórios,
atos concessivos, manuais, os dois RICMS com os anexos), com a ficha de cada um (número, publicação no DOE, situação,
os atos que o alteram ou revogam) — e, na Constituição, a **ALEPI**; cada ficha traz o link do original (`url`).
Convênios e protocolos do CONFAZ ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | Lei 4.257/1989, RICMS (Decreto 21.866/2023) com os Anexos, o RICMS de 2008, ITCMD, IPVA, Lei 6.949/2017, Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_pi` | `pesquisar_pi` (com `tipo="dispositivo"`) e `referencia_legislacao_pi` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Decreto (1.055), Ato Normativo UNATRI (831), Portaria (731), Lei (159), Comunicado (127), Instrução Normativa (44), Ato Declaratório (23), Atos Concessivos Vigentes (9), Manuais de Orientação (6), Lei Complementar (3), Tabela de UFR-PI (1), Instrução Normativa Conjunta MA/PI (1) | `pesquisar_pi` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede um decreto, uma portaria, um Ato Normativo específicos, ou o conjunto de atos de um tema |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_pi(base="legispi", texto="antecipacao parcial")` |
| Só o RICMS em vigor | `pesquisar_pi(base="legispi", texto="diferimento", tipo="dispositivo", norma="21.866")` |
| O processo administrativo tributário | `pesquisar_pi(base="legispi", texto="impugnacao prazo", tipo="dispositivo", norma="6.949")` |
| O RICMS de 2008 (fatos até 07/03/2023) | `pesquisar_pi(base="legispi", texto="diferimento", tipo="dispositivo", norma="RICMS/PI 2008")` |
| Um ato pelo número | `pesquisar_pi(base="legispi", especie="Decreto", numero="24771")` |
| Os atos de um tema | `pesquisar_pi(base="legispi", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um documento pelo identificador | `obter_pi(base="legispi", documento="Lei 4.257/1989 (ICMS), art. 2")` |
| A lista das normas centrais | `referencia_legislacao_pi()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_pi(nome="Lei-4257-1989-ICMS", artigo="2")` |
| Um artigo de Anexo do RICMS | `referencia_legislacao_pi(nome="RICMS-PI-Anexo-VI", artigo="97")` |
| As passagens com um termo | `referencia_legislacao_pi(nome="RICMS-PI-Regulamento", trecho="energia eletrica")` |
| Com a redação anterior | `referencia_legislacao_pi(nome="Lei-4261-1989-ITCMD", artigo="1", historico=true)` |
| O que a base cobre | `cobertura_pi(base="legispi")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_pi` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa` (no dispositivo, o começo dele), o `texto` e o `url`; `max`
muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_pi` traz um documento
pelo identificador da ficha, como a busca o devolve.

Filtros desta base: `especie` (Decreto, Ato Normativo UNATRI, Portaria, Lei, Comunicado, Instrução Normativa, Ato
Declaratório, Lei Complementar, Norma consolidada), `tipo` (`"ato"` ou `"dispositivo"`), `norma` (trecho do nome da
norma central: `"4.257"`, `"21.866"`, `"Anexo VI"`, `"RICMS/PI 2008"`, `"4.261"`, `"4.548"`, `"6.949"`,
`"Constituição"` — por ser trecho, `"Anexo VI"` também traz o Anexo VII e o VIII), `categoria` (o tipo do portal:
`"Decreto"`, `"Portaria"`, `"RICMS / Vigente a partir 08/03/2023"`), `assunto` (a classificação e as palavras-chave da
ficha do portal: `"ICMS"`, `"IPVA"`, `"ITCMD"`, `"TAXA"`), `situacao` (`"vigente"`, `"alterado"`, `"revogado"`) e
`numero` (o número do ato, valor inteiro). Todos menos o número aceitam trecho. `ano` recorta pela data do ato e
**deixa de fora os dispositivos**, que não têm data: para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"4.257"`, `"21.866"`): a busca por `4257` acha só onde o número
aparece sem ponto — escreva com ponto. Os identificadores dos dispositivos são `Lei 4.257/1989 (ICMS), art. 2`,
`RICMS/PI (Decreto 21.866/2023) — Regulamento, art. 78`, `RICMS/PI (Decreto 21.866/2023) — Anexo VI, art. 97`, `Lei
6.949/2017 (processo administrativo tributário e TARF), art. 55`; os dos atos, `Decreto 24.771/2026`, `Portaria
11/2026`, `Ato Normativo UNATRI 24/2026`, `IN 1/2026`, `LC 327/2025`.

## O texto em vigor e a redação anterior

A SEFAZ-PI publica as normas centrais **consolidadas**: antes do dispositivo alterado vem a nota da alteração ("Nova
redação dada ao Art. 1°, pelo Art. 1°, da Lei 4.892, de 30/12/1996, efeitos a partir de 01/11/1996.") e, depois dele, a
redação anterior com a data até a qual valeu ("Redação anterior, efeitos até 16/11/2023."). Esta base separa os dois:

- a busca e `referencia_legislacao_pi` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]` (que diz o ato e a
  data de efeitos); o campo `alterado_por` de cada dispositivo lista esses atos;
- `referencia_legislacao_pi(..., historico=true)` mostra o texto com a redação anterior entre `[REDAÇÃO SUPERADA: ...]`
  — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás);
- os **fatos até 07/03/2023** seguem o RICMS anterior (Decreto 13.500/2008), que está na base marcado como revogado: use
  `norma="RICMS/PI 2008"`;
- nos **atos isolados**, a ficha do portal diz a situação e as relações: `alterado_por`, `altera` e `revogado_por`. O
  campo `mais_recente` não serve para artigos (o dispositivo não tem data própria): ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_pi`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-PI` | Constituição do Estado do Piauí (ALEPI) | — | 368.238 |
| `Lei-4257-1989-ICMS` | Lei 4.257/1989 (ICMS) | 23/12/2024 | 168.693 |
| `Lei-4261-1989-ITCMD` | Lei 4.261/1989 (ITCMD) | 17/12/2025 | 41.903 |
| `Lei-4548-1992-IPVA` | Lei 4.548/1992 (IPVA) | 06/04/2026 | 43.921 |
| `Lei-6949-2017-processo-administrativo-tributario-e-TARF` | Lei 6.949/2017 (processo administrativo tributário e TARF) | 06/04/2026 | 58.847 |
| `RICMS-PI-2008-Anexos-parte-1` | RICMS/PI 2008 (Decreto 13.500/2008, vigente até 07/03/2023) — Anexos, parte 1 (I a XXXVI) | — | 300.005 |
| `RICMS-PI-2008-Anexos-parte-2` | RICMS/PI 2008 (Decreto 13.500/2008, vigente até 07/03/2023) — Anexos, parte 2 (XXXVII a XXXVIII) | — | 148.577 |
| `RICMS-PI-2008-Anexos-parte-3` | RICMS/PI 2008 (Decreto 13.500/2008, vigente até 07/03/2023) — Anexos, parte 3 (XL a CLIII) | — | 492.779 |
| `RICMS-PI-2008-Anexos-parte-4` | RICMS/PI 2008 (Decreto 13.500/2008, vigente até 07/03/2023) — Anexos, parte 4 (CLIV a CLVIII) | — | 53.477 |
| `RICMS-PI-2008-Anexos-parte-5` | RICMS/PI 2008 (Decreto 13.500/2008, vigente até 07/03/2023) — Anexos, parte 5 (CLIX a CCXXV-A) | — | 68.932 |
| `RICMS-PI-2008-Anexos-parte-6` | RICMS/PI 2008 (Decreto 13.500/2008, vigente até 07/03/2023) — Anexos, parte 6 (CCXXVI a CCXLI) | 03/09/2010 | 56.266 |
| `RICMS-PI-2008-Anexos-parte-7` | RICMS/PI 2008 (Decreto 13.500/2008, vigente até 07/03/2023) — Anexos, parte 7 (CCXLII a CCCXXVI) | — | 329.273 |
| `RICMS-PI-2008-Regulamento` | RICMS/PI 2008 (Decreto 13.500/2008, vigente até 07/03/2023) — Regulamento | — | 3.044.512 |
| `RICMS-PI-2008-Regulamento-historico-2009-2019` | RICMS/PI 2008 (Decreto 13.500/2008, vigente até 07/03/2023) — Regulamento, histórico das redações de 2009 a 2019 | — | 2.776.309 |
| `RICMS-PI-Anexo-I` | RICMS/PI (Decreto 21.866/2023) — Anexo I | — | 17.129 |
| `RICMS-PI-Anexo-II` | RICMS/PI (Decreto 21.866/2023) — Anexo II | — | 48.025 |
| `RICMS-PI-Anexo-III` | RICMS/PI (Decreto 21.866/2023) — Anexo III | — | 1.991 |
| `RICMS-PI-Anexo-IV` | RICMS/PI (Decreto 21.866/2023) — Anexo IV | — | 381.385 |
| `RICMS-PI-Anexo-IX` | RICMS/PI (Decreto 21.866/2023) — Anexo IX | — | 33.747 |
| `RICMS-PI-Anexo-V` | RICMS/PI (Decreto 21.866/2023) — Anexo V | — | 30.814 |
| `RICMS-PI-Anexo-VI` | RICMS/PI (Decreto 21.866/2023) — Anexo VI | — | 484.548 |
| `RICMS-PI-Anexo-VII` | RICMS/PI (Decreto 21.866/2023) — Anexo VII | — | 133.872 |
| `RICMS-PI-Anexo-VIII` | RICMS/PI (Decreto 21.866/2023) — Anexo VIII | — | 399.845 |
| `RICMS-PI-Anexo-X` | RICMS/PI (Decreto 21.866/2023) — Anexo X | — | 407.743 |
| `RICMS-PI-Regulamento` | RICMS/PI (Decreto 21.866/2023) — Regulamento | — | 250.199 |

`referencia_legislacao_pi()` sem nome lista todas; parte do nome serve (`nome="4257"`, `nome="RICMS-PI-Anexo-VI"`).
`artigo` aceita `"2"`, `"12-A"`, `"art. 2º"`; nos Anexos do RICMS, peça o Anexo pelo nome e o artigo dele
(`nome="RICMS-PI-Anexo-VI", artigo="97"`). Sem `artigo` nem `trecho`, vem o texto inteiro (grande: prefira um dos
dois). `trecho` ignora acento e caixa; `contexto` (caracteres ao redor, padrão 700) e `max_trechos` (padrão 12) ajustam
o recorte.

## Hierarquia

- **Lei antes do regulamento.** A Lei 4.257/1989 institui o ICMS e as penalidades; o RICMS (Decreto 21.866/2023) e os
  Anexos I a X o regulamentam (benefícios fiscais, substituição tributária, antecipação, obrigações acessórias); decretos,
  portarias, Atos Normativos UNATRI e instruções normativas detalham e alteram. O ITCMD está na Lei 4.261/1989; o IPVA na
  Lei 4.548/1992. Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos, consulta) está na Lei 6.949/2017.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Piauí depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o consolidado pela SEFAZ-PI**: na dúvida, confira no Diário Oficial (a ficha diz o DOE de cada ato). Uns
  poucos documentos do portal não têm arquivo e não estão aqui.
- **A situação dos atos isolados** vem da ficha do portal: quando o portal não registrou a revogação, o ato aparece como
  vigente.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-tarf-pi`; como a SEFAZ respondeu a consultas: `orbita-fiscal:consultas-sefaz-pi`. Os
  convênios e protocolos que o RICMS internaliza: `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC
  123/2006): `orbita-fiscal:legislacao-federal-planalto`. A jurisprudência federal da região: `orbita-fiscal:jurisprudencia-trf1`.
