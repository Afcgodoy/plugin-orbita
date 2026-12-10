---
name: legislacao-tributaria-amapa
description: >-
  legislação tributária do Amapá (SEFAZ-AP), em duas camadas: (1) as normas centrais — Lei 400/1997 (Código Tributário
  do Estado, consolidado até a Lei 3.150/2024), RICMS (Decreto 2.269/1998, consolidado até 04/03/2024), Lei 3.149/2024
  e Decreto 5.541/2025 (ITCMD), Lei 3.152/2024 e Decreto 3.677/2025 (IPVA) e a Constituição do Estado —, um DISPOSITIVO
  por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 3.384 atos das pastas públicas da
  SEFAZ-AP: decretos, atos declaratórios, portarias, leis, instruções normativas. Use SEMPRE que perguntarem sobre
  ICMS, ITCMD, IPVA ou taxas do Amapá, a redação de um artigo, alíquota, isenção, crédito presumido, substituição
  tributária, antecipação, diferimento, Área de Livre Comércio de Macapá e Santana, regime especial, multa, prazo de
  impugnação ou recurso ao CERF, ou citarem norma amapaense pelo número. Responda A PARTIR DESTA BASE, citando norma e
  dispositivo.
---

# Legislação tributária do Amapá

Base com o **texto da legislação tributária do Amapá**: 5.659 registros — 2.275 dispositivos das normas centrais e
3.384 atos (1946 a 2026), atualizada no servidor do Orbita (as pastas públicas da SEFAZ-AP no SIGDOC são conferidas e o
que mudou é carregado). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo
(artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ap`, `obter_ap` e `cobertura_ap`, sempre com
`base="legisap"`, e `referencia_legislacao_ap` para o texto inteiro das normas centrais). Se as ferramentas não
estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-AP** — os PDFs das pastas públicas do SIGDOC (sigdoc.ap.gov.br: Código Tributário, Regulamentos,
Leis Tributárias, Decretos, Instruções Normativas, Portarias, Atos Declaratórios, Benefícios Fiscais e o Índice da
Legislação; as normas centrais pelos textos consolidados da SEFAZ) — e, na Constituição, a **Assembleia Legislativa**;
cada ficha traz o link do original (`url`). Os convênios e protocolos do CONFAZ ficam fora (estão em
`orbita-fiscal:legislacao-confaz`); os relatórios e as planilhas de Benefícios Fiscais também.

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | RICMS/AP (Decreto 2.269/1998) (1.330), Constituição do Estado do Amapá (Assembleia Legislativa) (443), Lei 400/1997 (278), Regulamento do IPVA (Decreto 3.677/2025) (60), Lei 3.149/2024 (46), Regulamento do ITCMD (Decreto 5.541/2025) (45), Lei 3.152/2024 (44), Regulamento do ITCD (Decreto 3.601/2000, anterior ao Decreto 5.541/2025) (29) — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_ap` | `pesquisar_ap` (com `tipo="dispositivo"`) e `referencia_legislacao_ap` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Decreto (1.337), Ato Declaratório (1.207), Portaria (561), Lei (152), Instrução Normativa (106), Lei Complementar (10), Ementário (7) | `pesquisar_ap` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede um decreto, um ato declaratório, uma portaria específicos, ou o conjunto de atos de um tema |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ap(base="legisap", texto="diferimento")` |
| Só o RICMS em vigor | `pesquisar_ap(base="legisap", texto="isencao", tipo="dispositivo", norma="RICMS/AP")` |
| O processo administrativo fiscal | `pesquisar_ap(base="legisap", texto="impugnacao prazo", tipo="dispositivo", norma="400/1997")` |
| Um ato pelo número | `pesquisar_ap(base="legisap", especie="Decreto", numero="4596")` |
| Os atos de um tema, os mais novos primeiro | `pesquisar_ap(base="legisap", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo como se cita | `obter_ap(base="legisap", documento="Lei 400/1997, art. 2")` |
| A lista das normas centrais | `referencia_legislacao_ap()` |
| Um artigo | `referencia_legislacao_ap(nome="Lei-400-1997-Codigo-Tributario-do-Estado-do-Amapa-CTE", artigo="2")` |
| As passagens com um termo | `referencia_legislacao_ap(nome="RICMS-AP-Decreto-2269-1998-2", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_ap(nome="Lei-400-1997-Codigo-Tributario-do-Estado-do-Amapa-CTE", artigo="7", historico=true)` |
| O que a base cobre | `cobertura_ap(base="legisap")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase exata.
Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural, masculino e
feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão listas
diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e
a busca não combina uma frase entre aspas com outras palavras, nem traz número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento); a
`cauda` lista só os títulos dos resultados seguintes: para ver um deles, aumente `max` ou chame `obter_ap`.

Cada resultado traz o `titulo`, o `identificador`, a ementa (no dispositivo, o começo dele), o texto onde casou e o link
(`url`); `max` muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm.
`obter_ap(base="legisap", documento=...)` traz um documento pelo identificador que a busca devolve ou escrito de outro
jeito (sem os zeros, sem a sigla): o servidor acha a ficha.

Filtros desta base: `especie` (Decreto, Ato Declaratório, Portaria, Lei, Instrução Normativa, Lei Complementar, Norma
consolidada), `tipo` (`ato` ou `dispositivo`), `norma` (trecho do nome da norma central: `400/1997`, `RICMS/AP`,
`3.149`, `5.541`, `3.152`, `3.677`, `3.601`, `Constituição`), `categoria` (a pasta do SIGDOC: `Decretos`, `Atos
Declaratórios`, `Portarias`, `Leis`, `Instruções Normativas`, `Benefícios Fiscais`), `assunto` (`ICMS`, `Regime
especial`, `IPVA`, `ITCMD`, `Taxas`, `Cota-parte`, `Pauta fiscal`, `Parcelamento`), `situacao` (`vigente`, `revogado`)
e `numero` (o número do ato, valor inteiro). Todos menos o número aceitam trecho. `ano` recorta pelo ano do ato e
**deixa de fora os dispositivos**, que não têm data: para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"2.269"`, `"3.152"`): a busca por `2269` acha só onde o número
aparece sem ponto — escreva com o ponto. Os identificadores dos dispositivos são longos (`Lei 400/1997 — Código
Tributário do Estado do Amapá (CTE), consolidada até a Lei 3.150/2024, art. 2`, `RICMS/AP (Decreto 2.269/1998),
consolidado até 04/03/2024, Anexo I, art. 347`, `Regulamento do IPVA (Decreto 3.677/2025), art. 5`); `obter_ap` aceita
a forma curta (`"Lei 400/1997, art. 2"`, `"CTE art. 2"`, `"RICMS art. 347"` — o corpo do RICMS é o **Anexo I** —,
`"Decreto 3.677/2025, art. 5"`, `"Constituição, art. 1"`). Os dos atos: `Decreto 4.596/2022`, `Ato Declaratório
46/2019` (ou `"AD 46/2019"`), `Portaria (T) 5/2024` (a portaria da tributação; `"Portaria 5/2024"` também a acha),
`Instrução Normativa 1/2006`, `Lei 400/1997`.

## O texto em vigor e a redação superada

Esta base separa o texto em vigor da redação superada:

- na **Lei 400 consolidada**, a redação superada vem **tachada**, aberta por "Redação anterior:", e a nota da alteração
  fica entre parênteses no **fim** do dispositivo ("(Alterado pela Lei n°. 2.955, de 2023)");
- no **RICMS consolidado**, antes de cada redação vem, numa linha própria, o ato que a deu ("2000 - DECRETO 3602"), e a
  redação superada vem tachada logo abaixo;
- a busca e `referencia_legislacao_ap` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]` (no RICMS, "[NOTA:
  redação do Decreto 3602/2000]"); o campo `alterado_por` de cada dispositivo lista esses atos;
- `referencia_legislacao_ap(..., historico=true)` mostra o texto inteiro com a redação superada entre `[REDAÇÃO
  SUPERADA: ...]` — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás);
- a **Lei 3.149/2024, o Decreto 5.541/2025, a Lei 3.152/2024 e o Decreto 3.677/2025** vêm no texto original, sem
  marcação (o do IPVA sem a Lei 3.166/2024, que o alterou: procure-a entre os atos);
- o **RICMS está consolidado até 04/03/2024**: os decretos que o alteraram depois estão na base como atos
  (`especie="Decreto", ano="2024-2026"`);
- nos **atos isolados**, o site não diz quem os alterou: a base marca revogado só o que o próprio texto diz (23 atos).
  O campo `mais_recente` ("↻ a mais recente") não serve para artigos (o dispositivo não tem data própria): ignore-o com
  `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_ap`) | Norma | Caracteres |
|---|---|---|
| `Constituicao-Estadual-AP` | Constituição do Estado do Amapá (Assembleia Legislativa) | 544.885 |
| `Lei-3149-2024-Codigo-do-ITCMD` | Lei 3.149/2024 — Código do ITCMD | 37.624 |
| `Lei-3152-2024-Codigo-do-IPVA` | Lei 3.152/2024 — Código do IPVA | 37.785 |
| `Lei-400-1997-Codigo-Tributario-do-Estado-do-Amapa-CTE` | Lei 400/1997 — Código Tributário do Estado do Amapá (CTE), consolidada até a Lei 3.150/2024 | 237.581 |
| `Regulamento-do-IPVA-Decreto-3677-2025` | Regulamento do IPVA (Decreto 3.677/2025) | 37.122 |
| `Regulamento-do-ITCD-Decreto-3601-2000-anterior-ao-Decreto-5541-2025` | Regulamento do ITCD (Decreto 3.601/2000, anterior ao Decreto 5.541/2025) — **revogada** | 15.473 |
| `Regulamento-do-ITCMD-Decreto-5541-2025` | Regulamento do ITCMD (Decreto 5.541/2025) | 36.143 |
| `RICMS-AP-Decreto-2269-1998-2` | RICMS/AP (Decreto 2.269/1998), consolidado até 04/03/2024 | 1.669.526 |

`referencia_legislacao_ap()` sem `nome` lista todas; parte do nome serve (`nome="3152"`, `nome="1998-2"`); o nome que
casa com duas normas devolve as duas para escolher. **No RICMS, a norma em vigor é a `RICMS-AP-Decreto-2269-1998-2`**
(consolidada até 04/03/2024); na Lei 400 e na Constituição, a sem o "-2". `artigo` aceita `"2"`, `"1-A"`, `"art. 2º"`
(no RICMS, o artigo do corpo, que é o Anexo I); `trecho` devolve as passagens com o termo (sem acento; `max_trechos`
limita quantas). Sem `artigo` nem `trecho` vem o texto inteiro — grande: prefira um dos dois. Estão só para conferência
(a busca não as usa): `Constituicao-Estadual-AP-2` (a Constituição do editor.amapa.gov.br, o link da planilha);
`Lei-400-1997-Codigo-Tributario-do-Estado-do-Amapa-CTE-2` (a Lei 400 consolidada até as Leis 2.740 e 2.741/2022, o link
da planilha); `Regimento-Interno-do-CERF` (o Regimento Interno do CERF); `RICMS-AP-Decreto-2269-1998` (o RICMS
consolidado até 13/07/2021, o link da planilha).

## Hierarquia

- **Lei antes do regulamento.** A Lei 400/1997 (o Código Tributário do Estado) institui o ICMS e as taxas, as
  penalidades (art. 161), a administração tributária e o **processo administrativo fiscal** (Título III, arts. 173 a
  235: a JUPAF, o CERF e a consulta — não há lei nem decreto à parte); o RICMS (Decreto 2.269/1998, com os anexos) a
  regulamenta; decretos, portarias (T) e instruções normativas detalham e alteram. O ITCMD está na Lei 3.149/2024
  (regulamento: Decreto 5.541/2025; antes, o ITCD na Lei 400 e no Decreto 3.601/2000, revogado); o IPVA na Lei
  3.152/2024 (alterada pela Lei 3.166/2024; regulamento: Decreto 3.677/2025). Cite a lei quando a regra estiver nela.
- **O Ato Declaratório** concede regime especial ou benefício a um contribuinte: não vale para terceiros.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Amapá depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **Os atos em Word vêm sem texto** (1.814 atos, a maioria dos decretos até ~2015, portarias e atos declaratórios
  antigos): o SIGDOC entrega o arquivo vazio, e a ficha traz só o nome (espécie, número, ano e a descrição que o nome
  dá), com aviso (⚠). A busca por palavra só os alcança pelo nome; confira o original pelo link.
- **O texto é o publicado pela SEFAZ-AP** no SIGDOC: na dúvida, confira no Diário Oficial (a ficha traz a publicação,
  quando o texto a diz).

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-cerf-ap` (CERF, 2ª instância) e `orbita-fiscal:decisoes-jupaf-ap` (JUPAF, 1ª instância); como
  a SEFAZ respondeu a consultas: `orbita-fiscal:consultas-sefaz-ap`. Os convênios e protocolos que o RICMS internaliza:
  `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC 123/2006): `orbita-fiscal:legislacao-federal-planalto`. A
  jurisprudência judicial: não há base do TJAP no Orbita; a federal da região é `orbita-fiscal:jurisprudencia-trf1`, e a tese
  vinculante, `orbita-fiscal:jurisprudencia-stj` e `orbita-fiscal:jurisprudencia-stf`.
