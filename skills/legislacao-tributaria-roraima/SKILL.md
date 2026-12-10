---
name: legislacao-tributaria-roraima
description: >-
  legislação tributária de Roraima (SEFAZ-RR), em duas camadas: (1) as normas centrais — Lei 59/1993 (Código Tributário
  Estadual: ICMS, ITCD e IPVA), RICMS (Decreto 4.335-E/2001) com os anexos, o RICMS de 1994 (revogado), Regulamento do
  IPVA (Decreto 1.083-E/1995), Lei 72/1994 e Decretos 856-E e 878-E/1994 (contencioso administrativo fiscal) e a
  Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho;
  (2) 2.697 atos do acervo da SEFAZ-RR: leis, decretos, portarias, instruções normativas. Use SEMPRE que perguntarem
  sobre ICMS, ITCD ou IPVA de Roraima, a redação de um artigo, alíquota, isenção, redução de base de cálculo, crédito
  presumido, substituição tributária, diferencial de alíquota, Área de Livre Comércio, PMPF, multa, impugnação, recurso
  ao CRF ou restituição, ou citarem norma roraimense pelo número. Responda A PARTIR DESTA BASE, citando norma e
  dispositivo.
---

# Legislação tributária de Roraima

Base com o **texto da legislação tributária de Roraima**: 5.293 registros — 2.596 dispositivos das normas centrais e
2.697 atos (1985 a 2026), atualizada no servidor do Orbita (o acervo de downloads da SEFAZ-RR, a legislação e o
contencioso, é conferido e o que mudou é carregado). Responda perguntas sobre o tema **a partir desta base**, citando a
norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_rr`, `obter_rr` e `cobertura_rr`, sempre com
`base="legisrr"`, e `referencia_legislacao_rr` para o texto inteiro das normas centrais). Se as ferramentas não
estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-RR** — os arquivos do acervo de downloads do site (www.sefaz.rr.gov.br/downloads, a árvore
`legislacao`: a legislação estadual — leis, leis complementares e delegadas, decretos, portarias, instruções
normativas, a Constituição, as normas recentes e as pastas temáticas, como PMPF, DVA/IVA e Simples Nacional —, com as
normas centrais pelos textos consolidados da SEFAZ-RR; e a legislação específica do contencioso, na árvore
`acervo-contencioso`), PDF ou Word; cada ficha traz o link do original (`url`). O site não dá data nem metadado: a
espécie, o número e a data vêm do título do texto ou do nome do arquivo. A legislação federal e a cópia das normas do
CONFAZ ficam fora (os convênios e protocolos estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | Lei 59/1993 (CTE), RICMS (Decreto 4.335-E/2001) com os anexos, o RICMS de 1994, Regulamento do IPVA (Decreto 1.083-E/1995), Lei 72/1994, Decretos 856-E e 878-E/1994, Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_rr` | `pesquisar_rr` (com `tipo="dispositivo"`) e `referencia_legislacao_rr` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Lei (1.193), Decreto (630), Portaria (454), Lei Complementar (259), Documento (76), Instrução Normativa (42), Lei Delegada (23), Portaria Conjunta (18) | `pesquisar_rr` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede uma lei, um decreto, uma portaria específicos, ou o conjunto de atos de um tema |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_rr(base="legisrr", texto="diferencial aliquota")` |
| Só o RICMS em vigor | `pesquisar_rr(base="legisrr", texto="isencao", tipo="dispositivo", norma="4.335-E")` |
| O processo administrativo fiscal | `pesquisar_rr(base="legisrr", texto="impugnacao prazo", tipo="dispositivo", norma="72/1994")` |
| Um ato pelo número | `pesquisar_rr(base="legisrr", especie="Decreto", numero="37319")` |
| Os atos de um tema, os mais novos primeiro | `pesquisar_rr(base="legisrr", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo como se cita | `obter_rr(base="legisrr", documento="Lei 59/1993, art. 69")` |
| A lista das normas centrais | `referencia_legislacao_rr()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_rr(nome="Lei-59-1993", artigo="69")` |
| As passagens com um termo | `referencia_legislacao_rr(nome="RICMS-RR-Regulamento", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_rr(nome="Regulamento-do-IPVA", artigo="3", historico=true)` |
| O que a base cobre | `cobertura_rr(base="legisrr")` |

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
`cauda` lista só os títulos dos resultados seguintes: para ver um deles, aumente `max` ou chame `obter_rr`.

Cada resultado traz o `titulo`, o `identificador`, a ementa (no dispositivo, o começo dele), o texto onde casou e o link
(`url`); `max` muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm.
`obter_rr(base="legisrr", documento=...)` traz um documento pelo identificador que a busca devolve ou escrito de outro
jeito (sem os zeros, sem a sigla): o servidor acha a ficha.

Filtros desta base: `especie` (Lei, Decreto, Portaria, Lei Complementar, Instrução Normativa, Lei Delegada, Portaria
Conjunta, Norma consolidada), `tipo` (`ato` ou `dispositivo`), `norma` (trecho do nome da norma central: `59/1993`,
`4.335-E`, `RICMS/RR 1994`, `1.083-E`, `72/1994`, `856-E`, `878-E`, `Constituição`), `categoria` (a pasta do site:
`Leis Ordinárias`, `Leis Complementares`, `Decretos`, `Portarias`, `Instrução Normativa`, `Normas Recentes`, `Pmpf`,
`Dva Iva`), `assunto` (`ICMS`, `Processo administrativo tributário`, `IPVA`, `Taxa`, `Simples Nacional`, `ITCD`,
`ITCMD`), `situacao` (`vigente`, `revogado`) e `numero` (o número do ato, valor inteiro). Todos menos o número aceitam
trecho. `ano` recorta pela data do ato e **deixa de fora os dispositivos**, que não têm data: para artigos, não use
`ano`.

**Números de norma se escrevem com ponto** nos textos (`"4.335-E"`, `"1.083-E"`): a busca por `4335` acha só onde o
número aparece sem ponto — escreva com o ponto. Os identificadores dos dispositivos são `Lei 59/1993 — Código
Tributário Estadual (ICMS, ITCD, IPVA, taxas), art. 69`, `RICMS/RR (Decreto 4.335-E/2001) — Regulamento e anexos, art.
704-D`, `Regulamento do IPVA (Decreto 1.083-E/1995), art. 3`, `Constituição do Estado de Roraima, art. 180`; os dos
atos, `Decreto 37.319/2025`, `Decreto 3.769-E/2000`, `Lei 1.640/2022`, `Lei Complementar 218/2013`, `Portaria
559/2025`. O artigo dividido por tamanho vem em partes (`art. 69 (parte 1 de 3)`): `obter_rr(base="legisrr",
documento="Lei 59/1993, art. 69")` (ou `"CTE art 69"`, `"RICMS, art. 704-D"`) traz as partes juntas.

## O texto em vigor e a redação superada

Esta base separa o texto em vigor da redação superada:

- nos **consolidados da SEFAZ-RR** (a Lei 59/1993, o RICMS, o Regulamento do IPVA, a Lei 72/1994), o texto em vigor vem
  em preto; a **nota da alteração** vem em azul, **no fim** do dispositivo ("(redação dada pela Lei nº 1.608/2021)"); a
  **redação superada** vem em vermelho e tachada, aberta por "Redação anterior" ou "Redação original";
- na **Constituição**, as emendas vêm anotadas "(NR) (EMENDA CONSTITUCIONAL Nº ...)" e o texto antigo depois de "TEXTO
  ANTERIOR:"; o **RICMS de 1994** vem do Word do site;
- a busca e `referencia_legislacao_rr` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]`; o campo
  `alterado_por` de cada dispositivo lista esses atos;
- `referencia_legislacao_rr(..., historico=true)` mostra o texto inteiro com a redação superada entre `[REDAÇÃO
  SUPERADA: ...]` — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás);
- os **fatos anteriores ao RICMS de 2001** seguem o RICMS de 1994 (Decreto 711-E/1994), que está na base marcado como
  revogado: use `norma="RICMS/RR 1994"`;
- nos **atos isolados**, o site não diz quem os alterou nem a situação: a base marca revogado só o que se sabe (114
  atos). O campo `mais_recente` ("↻ a mais recente") não serve para artigos (o dispositivo não tem data própria):
  ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_rr`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-RR` | Constituição do Estado de Roraima | cópia do site, sem data | 114.864 |
| `Decreto-856-E-1994-Regulamento-do-Processo-Administrativo-Tributario-Lei-72-1994` | Decreto 856-E/1994 — Regulamento do Processo Administrativo Tributário (Lei 72/1994) | cópia do site, sem data | 95.031 |
| `Decreto-878-E-1994-Regimento-Interno-do-Conselho-de-Recursos-Fiscais` | Decreto 878-E/1994 — Regimento Interno do Conselho de Recursos Fiscais | cópia do site, sem data | 27.345 |
| `Lei-59-1993-Codigo-Tributario-Estadual-ICMS-ITCD-IPVA-taxas` | Lei 59/1993 — Código Tributário Estadual (ICMS, ITCD, IPVA, taxas) | 31/05/2025 | 204.756 |
| `Lei-72-1994-Contencioso-Administrativo-Fiscal-processo-administrativo-tributario` | Lei 72/1994 — Contencioso Administrativo Fiscal (processo administrativo tributário) | 31/10/2025 | 206.618 |
| `Regulamento-do-IPVA` | Regulamento do IPVA (Decreto 1.083-E/1995) | 31/12/2025 | 20.430 |
| `RICMS-RR-1994` | RICMS/RR 1994 (Decreto 711-E/1994, revogado) | cópia do site, sem data | 519.917 |
| `RICMS-RR-Regulamento-e-anexos` | RICMS/RR (Decreto 4.335-E/2001) — Regulamento e anexos | 31/10/2026 | 1.482.972 |

`referencia_legislacao_rr()` sem `nome` lista todas; parte do nome serve (`nome="59-1993"`, `nome="RICMS-RR-1994"`); o
nome que casa com duas normas devolve as duas para escolher (`72-1994` casa com a consolidada e com a original).
`artigo` aceita `"69"`, `"704-D"`, `"art. 2º"`; `trecho` devolve as passagens com o termo (sem acento; `max_trechos`
limita quantas). Sem `artigo` nem `trecho` vem o texto inteiro — grande: prefira um dos dois. Está só para conferência
(a busca usa a consolidada): `Lei-72-1994-Contencioso-Administrativo-Fiscal-redacao-original`.

## Hierarquia

- **Lei antes do regulamento.** A Lei 59/1993 (Código Tributário Estadual) institui o ICMS, o ITCD e o IPVA numa lei só
  (as penalidades do ICMS no art. 69); o RICMS (Decreto 4.335-E/2001, com o Anexo I de isenções e reduções e os demais
  anexos) regulamenta o ICMS; decretos, portarias e instruções normativas detalham e alteram. O IPVA tem regulamento
  (Decreto 1.083-E/1995); **o ITCD não tem**: vale a própria Lei 59/1993. Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao CRF, restituição, consulta) está na Lei 72/1994 e
  no Decreto 856-E/1994; o Regimento Interno do CRF, no Decreto 878-E/1994.
- **Convênio do CONFAZ** autoriza; o benefício só vale em Roraima depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o publicado pela SEFAZ-RR** no acervo de downloads: na dúvida, confira no Diário Oficial. A Constituição e
  os Decretos 856-E e 878-E são a cópia do site, sem consolidação recente.
- **A Lei 72/1994 consolidada traz, no fim, o texto das leis que a alteraram**: os artigos delas aparecem como
  ocorrências repetidas (`art. 2 (3ª ocorrência)`; 101 dispositivos da Lei 72/1994 ao todo). Confira no texto qual lei
  é.
- **207 atos vêm sem data** (o título e o nome do arquivo não a dão): ficam fora do `ano` e da ordem por data; a busca
  por palavra os alcança. As leis estaduais da pasta da SEFAZ não são só tributárias.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-crf-rr` (CRF: Câmara de Julgamento) e `orbita-fiscal:decisoes-primeira-instancia-rr` (DPAF:
  1ª instância); como a SEFAZ respondeu a consultas: `orbita-fiscal:consultas-sefaz-rr`. Os convênios e protocolos que o RICMS
  internaliza: `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC 123/2006): `orbita-fiscal:legislacao-federal-planalto`.
  A jurisprudência judicial: `orbita-fiscal:jurisprudencia-trf1` (não há base do TJ de Roraima).
