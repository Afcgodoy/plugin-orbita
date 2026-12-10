---
name: legislacao-tributaria-acre
description: >-
  legislação tributária do Acre (SEFAZ-AC e Portal Legis), em duas camadas: (1) as normas centrais — LC 55/1997 (ICMS),
  RICMS (Decreto 8/1998, o consolidado da SEFAZ, com os anexos), LC 7/1982 (Código Tributário do Estado), LC 373/2020
  (ITCMD), LC 483/2024 (IPVA), LC 413/2022 e Decreto 462/1987 (processo administrativo tributário), Lei 4.184/2023
  (TATE) e a Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo
  ou trecho; (2) 1.233 atos do site da SEFAZ-AC: decretos, portarias, leis, instruções normativas, resoluções do CODIP.
  Use SEMPRE que perguntarem sobre ICMS, ITCMD ou IPVA do Acre, a redação de um artigo, alíquota, isenção, crédito
  presumido, Área de Livre Comércio, substituição tributária, antecipação, diferimento, REFIS, multa, prazo de
  impugnação ou recurso ao TATE, ou citarem norma acreana pelo número. Responda A PARTIR DESTA BASE, citando norma e
  dispositivo.
---

# Legislação tributária do Acre

Base com o **texto da legislação tributária do Acre**: 3.239 registros — 2.006 dispositivos das normas centrais e 1.233
atos (1966 a 2026), atualizada no servidor do Orbita (o site da SEFAZ-AC e o Portal Legis). Responda perguntas sobre o
tema **a partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de
pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ac`, `obter_ac` e `cobertura_ac`, sempre com
`base="legisac"`, e `referencia_legislacao_ac` para a norma central inteira). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AC** — os posts das categorias Legislação e Resoluções do CODIP do site da Secretaria da Fazenda
(sefaz.ac.gov.br: decretos, portarias, leis, leis complementares, instruções normativas), com a ementa do resumo do post
e os assuntos das tags, e os arquivos da biblioteca de documentos que não têm post (entre eles o RICMS consolidado) — e o
**Portal Legis** da Casa Civil (legis.ac.gov.br: as leis compiladas e a Constituição); cada ficha traz o link do
original (`url`; o do PDF da biblioteca em `url_pdf`, quando há). A pasta "Legislação não tributária" fica fora; os
convênios e protocolos do CONFAZ estão em `orbita-fiscal:legislacao-confaz`.

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | LC 55/1997, RICMS (Decreto 8/1998) com os anexos, LC 7/1982, LC 373/2020 (ITCMD), LC 483/2024 (IPVA), LC 413/2022 e Decreto 462/1987 (processo), Lei 4.184/2023 (TATE), Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_ac` | `pesquisar_ac` (com `tipo="dispositivo"`) e `referencia_legislacao_ac` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Decreto (571), Portaria (410), Lei (123), Lei Complementar (71), Resolução (33), Instrução Normativa (23), Portaria Conjunta (2) | `pesquisar_ac` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede um decreto, uma portaria, uma instrução normativa específicos, ou o conjunto de atos de um tema |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ac(base="legisac", texto="antecipacao")` |
| Só o RICMS em vigor | `pesquisar_ac(base="legisac", texto="diferimento", tipo="dispositivo", norma="RICMS/AC")` |
| O processo administrativo | `pesquisar_ac(base="legisac", texto="impugnacao prazo", tipo="dispositivo", norma="413/2022")` |
| Um ato pelo número | `pesquisar_ac(base="legisac", especie="Decreto", numero="11947")` |
| Os atos de um tema (as tags do site) | `pesquisar_ac(base="legisac", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_ac(base="legisac", documento="Lei Complementar 55/1997 (ICMS), art. 2")` |
| O mesmo, escrito de outro jeito | `obter_ac(base="legisac", documento="LC 55/1997, art. 2")` |
| A lista das normas centrais | `referencia_legislacao_ac()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_ac(nome="Lei-Complementar-55-1997-ICMS", artigo="2")` |
| As passagens com o termo | `referencia_legislacao_ac(nome="RICMS-AC", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_ac(nome="Lei-Complementar-55-1997-ICMS", artigo="2", historico=true)` |
| O que a base cobre | `cobertura_ac(base="legisac")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_ac` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa` (no dispositivo, o começo dele), o `texto` e o `url`; `max`
muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_ac` traz um documento
pelo identificador da ficha, como a busca o devolve.

Filtros desta base: `especie` (Decreto, Portaria, Lei, Lei Complementar, Resolução, Instrução Normativa, Portaria
Conjunta, Norma consolidada), `tipo` (`"ato"` ou `"dispositivo"`), `norma` (trecho do nome da norma central:
`"RICMS/AC"`, `"55/1997"`, `"7/1982"`, `"373/2020"`, `"483/2024"`, `"413/2022"`, `"462/1987"`, `"4.184"`,
`"Constituição"`), `categoria` (a categoria do post ou a pasta da biblioteca: `"Legislação / Decretos"`, `"Legislação /
Portarias"`, `"Legislação / Leis Complementares"`, `"Leis (Portal Legis)"`, `"ICMS / Decretos"`), `assunto` (as tags do
site; as maiores: `ICMS`, `Legislação Institucional e Funcional`, `IPVA`, `CODIP`, `Taxas`, `Nota premiada`, `REFIS`,
`IPM`, `ITCMD`, `PECF`), `situacao` (`vigente`, `revogado`) e `numero` (o número do ato, valor inteiro, sem ponto).
Todos menos o número aceitam trecho. `ano` recorta pela data do ato e **deixa de fora os dispositivos**, que não têm
data: para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"11.947"`, `"4.184"`): em `texto`, a busca por `11947` acha só
onde o número aparece sem ponto (aqui, nada; o campo `explicacao` da resposta diz por quê) e `'"11.947"'` acha o
decreto e os artigos que o citam — escreva com o ponto, ou use o filtro `numero`. Os identificadores dos dispositivos são `Lei Complementar
55/1997 (ICMS), art. 2`, `RICMS/AC (Decreto 8/1998) — Regulamento e anexos, art. 21`, `RICMS/AC (Decreto 8/1998) —
Regulamento e anexos, Anexo I, art. 1`, `Decreto 462/1987 (Processo Tributário Administrativo), art. 77`, `Constituição
do Estado do Acre, art. 29`; os dos atos, `Decreto nº 11.947/2026`, `Portaria SEFAZ nº 491/2026`, `Lei Complementar nº
378/2020`, `Instrução Normativa DIAT nº 1/2024`, `Resolução CODIP/ICMS nº 3/2020`. `obter_ac` aceita também a forma sem
o "nº", sem o ponto, sem o órgão, com a sigla (`"Portaria 491/2026"`, `"LC 55/1997, art. 2"`, `"RICMS, art. 21"`) e
devolve a ficha com o identificador oficial — cite esse.

## O texto em vigor e a redação superada

Esta base separa o texto em vigor da redação superada:

- no **RICMS** (o PDF consolidado da SEFAZ) e nos **posts da SEFAZ** (as leis e decretos que ela consolida), o texto em
  vigor vem em preto; a **nota da alteração** vem em vermelho e **antes** do dispositivo ("Nova redação dada ao inciso
  I, pelo Decreto nº 2.716, de 11 de junho de 2015, efeitos a partir de 12 de junho de 2015."); a **redação anterior**
  vem em verde ("Redação original: ...");
- nas **leis do Portal Legis** e na Constituição, a redação superada vem **tachada** e a nota fica no fim do dispositivo
  ("(Redação dada pela Lei Complementar nº 113, de 30/12/2002)");
- a busca e `referencia_legislacao_ac` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]`; o campo
  `alterado_por` de cada dispositivo lista esses atos;
- `referencia_legislacao_ac(..., historico=true)` mostra o texto com a redação superada entre `[REDAÇÃO SUPERADA: ...]`
  — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás);
- nos **atos isolados**, o site não diz quem os alterou; a situação vem do site (100 atos marcados revogados). O aviso
  `mais_recente` não serve para artigos (o dispositivo não tem data própria): ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_ac`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-AC` | Constituição do Estado do Acre | 21/03/2024 | 208.861 |
| `Decreto-462-1987-Processo-Tributario-Administrativo` | Decreto 462/1987 (Processo Tributário Administrativo) | 20/04/2023 | 82.792 |
| `Lei-4184-2023-Tribunal-Administrativo-de-Tributos-Estaduais` | Lei 4.184/2023 (Tribunal Administrativo de Tributos Estaduais) | — | 5.708 |
| `Lei-Complementar-373-2020-ITCMD` | Lei Complementar 373/2020 (ITCMD) | — | 55.302 |
| `Lei-Complementar-413-2022-Processo-Administrativo-Tributario` | Lei Complementar 413/2022 (Processo Administrativo Tributário) | 29/12/2025 | 79.563 |
| `Lei-Complementar-483-2024-IPVA` | Lei Complementar 483/2024 (IPVA) | 20/07/2026 | 43.450 |
| `Lei-Complementar-55-1997-ICMS` | Lei Complementar 55/1997 (ICMS) | 19/01/2026 | 154.618 |
| `Lei-Complementar-7-1982-Codigo-Tributario-do-Estado` | Lei Complementar 7/1982 (Código Tributário do Estado) | 25/07/2022 | 95.204 |
| `RICMS-AC` | RICMS/AC (Decreto 8/1998) — Regulamento e anexos | 10/09/2026 | 1.306.753 |

`referencia_legislacao_ac()` sem nome lista todas; parte do nome serve (`nome="483-2024"`, `nome="RICMS-AC"`). `artigo`
aceita `"2"`, `"21-A"`, `"art. 2º"`; sem `artigo` nem `trecho` vem o texto inteiro (grande — o RICMS passa de 1,3 milhão
de caracteres: prefira um dos dois); `max_trechos` (padrão 12) e `contexto` (caracteres em volta de cada ocorrência,
padrão 700) regulam o `trecho`. A data de consolidação (`consolidado_em`) é a da última alteração que a fonte registra
("—" quando o Portal Legis não a diz).

## Hierarquia

- **Lei antes do regulamento.** A LC 55/1997 institui o ICMS (as penalidades no art. 61 e seguintes); o RICMS (Decreto
  8/1998) e os anexos o regulamentam (isenções, reduções, crédito presumido, substituição tributária, antecipação,
  obrigações acessórias); decretos, portarias e instruções normativas detalham e alteram. O ITCMD está na LC 373/2020; o
  IPVA na LC 483/2024; o Código Tributário do Estado é a LC 7/1982. Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao TATE, consulta, restituição) está na LC 413/2022,
  que revogou os arts. 157 a 254 da LC 7/1982; o Decreto 462/1987, que regulava o processo antigo e é citado nos
  acórdãos até 2022, está na base como norma central — confira se o dispositivo não colide com a LC 413/2022. O TATE é a
  Lei 4.184/2023.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Acre depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o publicado pela SEFAZ-AC e pelo Portal Legis**: na dúvida, confira no Diário Oficial (a ementa traz a
  publicação no DOE só quando o site a escreve).
- **O RICMS numa norma só, com os anexos**: os artigos do Decreto 8/1998 que aprova o regulamento e os do regulamento
  têm a mesma numeração no começo (o `art. 1` do regulamento é o `art. 1 (2ª ocorrência)`), e os artigos com sufixo de
  letra e número (258-U1, 298-S1) aparecem como ocorrências do artigo-base. `obter_ac` com o artigo traz todas as
  ocorrências; leia a localização de cada uma.
- **Alguns atos sem dia**: quando o título só traz o ano, o ato fica sem data (fora do `ano` e da ordem por data; a
  busca por palavra o alcança).

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-tate-ac` (o TATE e o antigo CONCEA). Os convênios e protocolos que o RICMS
  internaliza: `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC 123/2006): `orbita-fiscal:legislacao-federal-planalto`.
  A jurisprudência judicial: `orbita-fiscal:jurisprudencia-tjac` e `orbita-fiscal:jurisprudencia-trf1`.
