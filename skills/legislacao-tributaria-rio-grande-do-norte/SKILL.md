---
name: legislacao-tributaria-rio-grande-do-norte
description: >-
  legislação tributária do Rio Grande do Norte (SEFAZ-RN), em duas camadas: (1) as normas centrais — Lei 6.968/1996
  (ICMS), RICMS (Decreto 31.825/2022) com os anexos, o RICMS anterior (Decreto 13.640/1997, vigente até 06/11/2022), Lei
  5.887/1989 (ITCD), Lei 6.967/1996 (IPVA), os regulamentos do ITCD, do IPVA, do PAT (RPAT) e do CRF e a Constituição —,
  um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 3.205 atos das pastas
  de legislação da SEFAZ-RN: decretos, portarias, leis, instruções normativas. Use SEMPRE que perguntarem sobre ICMS,
  ITCD ou IPVA do Rio Grande do Norte, a redação de um artigo, alíquota, isenção, antecipação, diferimento, ST, multa,
  prazo de impugnação ou recurso, ou citarem norma potiguar pelo número. Responda A PARTIR DESTA BASE, citando norma e
  dispositivo.
---

# Legislação tributária do Rio Grande do Norte

Base com o **texto da legislação tributária do Rio Grande do Norte**: 8.640 registros — 5.435 dispositivos das normas
centrais e 3.205 atos (1989 a 2026). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o
dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web. A base é atualizada no servidor do
Orbita, que confere as pastas do site de documentos da SEFAZ-RN e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_rn`, `obter_rn` e `cobertura_rn`, sempre com
`base="legisrn"`, e `referencia_legislacao_rn` para o texto inteiro das normas centrais). Se as ferramentas não
estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-RN** — os arquivos das pastas de legislação do site de documentos (www.sefaz.rn.gov.br/documentos,
Impostos/Legislação: leis, decretos, portarias, instruções normativas, atos declaratórios, resoluções, os dois RICMS com
os anexos, os regulamentos), com a descrição de cada um (o DOE e a ementa) — e, na Constituição, a **ALRN**; cada ficha
traz o link do original (`url`). Convênios e protocolos do CONFAZ ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | Lei 6.968/1996, RICMS (Decreto 31.825/2022) com os anexos, o RICMS de 1997, ITCD, IPVA, RPAT, CRF, Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_rn` | `pesquisar_rn` (com `tipo="dispositivo"`) e `referencia_legislacao_rn` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício, um prazo |
| Atos | Decreto (1.471), Portaria (1.235), Ato Homologatório (164), Lei (134), Instrução Normativa (47), Resolução (45), Ato Declaratório (26), Documento (17), Regulamento (14), Lei Complementar (10) | `pesquisar_rn` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede um decreto, uma portaria, uma instrução normativa específicos, ou o conjunto de atos de um tema |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_rn(base="legisrn", texto="antecipacao")` |
| Só o RICMS em vigor | `pesquisar_rn(base="legisrn", texto="diferimento", tipo="dispositivo", norma="31.825")` |
| O processo administrativo tributário | `pesquisar_rn(base="legisrn", texto="impugnacao prazo", tipo="dispositivo", norma="RPAT")` |
| Um ato pelo número | `pesquisar_rn(base="legisrn", especie="Decreto", numero="35876")` |
| Os atos de um tema (a pasta do site) | `pesquisar_rn(base="legisrn", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_rn(base="legisrn", documento="Lei 6.968/1996 (ICMS), art. 9")` |
| A lista das normas centrais | `referencia_legislacao_rn()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_rn(nome="Lei-6968-1996-ICMS", artigo="9")` |
| As passagens com um termo | `referencia_legislacao_rn(nome="RICMS-RN-Regulamento", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_rn(nome="Lei-6967-1996-IPVA", artigo="4", historico=true)` |
| Excluir termo | `texto="antecipacao", sem=["veiculo"]` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (filtros, última carga) | `cobertura_rn(base="legisrn")` |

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
Quando a busca acha pouco e o recuo não ajudaria, o campo `explicacao` diz por quê.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento). A
`cauda` lista só os títulos dos resultados seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_rn`
com o identificador.

Cada resultado traz o título, a ementa (no dispositivo, o começo dele), o texto e o link; `max` muda o número de
resultados (até 500) e `sem` exclui os documentos que têm a palavra. `obter_rn` traz um documento pelo identificador
da ficha ou pelo número.

Filtros desta base: `especie` (Decreto, Portaria, Lei, Instrução Normativa, Resolução, Ato Declaratório, Norma
consolidada), `tipo` (`ato` ou `dispositivo`), `norma` (trecho do nome da norma central: `6.968`, `31.825`, `Anexo 001`,
`RICMS/RN 1997`, `5.887`, `6.967`, `RPAT`, `CRF`, `Constituição`), `categoria` (a pasta do site: `ICMS / Decretos`,
`PAT / Regulamentos`, `Incentivos Fiscais / PROEDI / Decretos`), `assunto` (a pasta de cima: `ICMS`, `IPVA`, `ITCD`,
`PAT`, `CRF`, `Simples Nacional`, `Incentivos Fiscais`, `SEFAZ e Outros`), `situacao` (`vigente`, `revogado`) e
`numero` (o número do ato, valor inteiro). Todos menos o número aceitam trecho. `ano` recorta pela data do ato e
**deixa de fora os dispositivos**, que não têm data: para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"6.968"`, `"31.825"`): a busca por `6968` acha só onde o
número aparece sem ponto (medido: 1 documento contra 550 com `6.968`). Escreva-os com ponto. Os identificadores dos
dispositivos são `Lei 6.968/1996 (ICMS), art. 9`, `RICMS/RN (Decreto 31.825/2022) — Regulamento, art. 58`, `RICMS/RN
(Decreto 31.825/2022) — Anexo 001, art. 3`, `Regulamento do PAT — RPAT (Decreto 13.796/1998), art. 107`; os dos atos,
`Decreto 35.876/2026`, `Portaria 1.061/2026`, `Lei 12.025/2024`, `IN 1/2024`.

## O texto em vigor e a redação superada

A SEFAZ-RN publica as normas centrais **consolidadas** em .doc: a nota da alteração vem em azul, numa linha antes do
dispositivo ("(Inciso I alterado pela Lei 11.999, de 19/12/2024, conforme redação abaixo):") ou no fim dele ("(Incluído
pelo Decreto nº 34.283, de 2024)"); a redação superada vem **tachada** (o RICMS e os anexos, a lei do ITCD) ou em
**verde** (a lei do IPVA, depois de "►Redação original:"). Esta base separa os dois:

- a busca e `referencia_legislacao_rn` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]` (o ato e a data); o
  campo `alterado_por` de cada dispositivo lista esses atos;
- `referencia_legislacao_rn(..., historico=true)` mostra o texto com a redação superada entre `[REDAÇÃO SUPERADA: ...]`
  — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás);
- os **fatos até 06/11/2022** seguem o RICMS anterior (Decreto 13.640/1997), que está na base marcado como revogado:
  use `norma="RICMS/RN 1997"`;
- nos **atos isolados**, o site não diz quem os alterou: `revogado_por` só quando a descrição do site o diz. O campo
  `mais_recente` ("↻ a mais recente sobre este tema é...") não serve para artigos (o dispositivo não tem data própria):
  ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_rn`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-RN` | Constituição do Estado do Rio Grande do Norte (ALRN) | 14/12/2022 | 261.653 |
| `Lei-5887-1989-ITCD` | Lei 5.887/1989 (ITCD) | 27/12/2024 | 17.269 |
| `Lei-6967-1996-IPVA` | Lei 6.967/1996 (IPVA) | 27/12/2024 | 28.903 |
| `Lei-6968-1996-ICMS` | Lei 6.968/1996 (ICMS) | 19/12/2024 | 164.486 |
| `Lei-6968-1996-ICMS-versao-historica` | Lei 6.968/1996 (ICMS), versão histórica | 19/12/2024 | 170.921 |
| `Regimento-Interno-do-CRF` | Regimento Interno do CRF | — | 53.577 |
| `Regulamento-do-CRF-consolidado` | Regulamento do CRF (consolidado) | — | 20.533 |
| `Regulamento-do-IPVA` | Regulamento do IPVA (Decreto 18.773/2005) | 08/07/2026 | 89.633 |
| `Regulamento-do-ITCD` | Regulamento do ITCD (Decreto 22.063/2010) | — | 41.145 |
| `Regulamento-do-PAT-RPAT` | Regulamento do PAT — RPAT (Decreto 13.796/1998) | 02/09/2026 | 174.697 |
| `Regulamento-do-PAT-RPAT-versao-historica` | Regulamento do PAT — RPAT, versão histórica | 02/09/2026 | 205.825 |
| `RICMS-RN-1997-Regulamento` | RICMS/RN 1997 (Decreto 13.640/1997, revogado) — Regulamento | 18/10/2022 | 2.811.544 |
| `RICMS-RN-1997-Regulamento-versao-historica` | RICMS/RN 1997 (Decreto 13.640/1997, revogado) — Regulamento, versão histórica | 18/10/2022 | 4.729.341 |
| `RICMS-RN-Regulamento` | RICMS/RN (Decreto 31.825/2022) — Regulamento | 04/09/2026 | 1.271.280 |

E os anexos: 54 do RICMS de 2022 (`RICMS-RN-Anexo-001` a `RICMS-RN-Anexo-054`) e 187 do de 1997
(`RICMS-RN-1997-Anexo-001` ...). `referencia_legislacao_rn()` sem nome lista todas; parte do nome serve
(`nome="6967"`, `nome="RICMS-RN-Anexo-001"`). `artigo` aceita `"9"`, `"24-A"`. Sem `artigo` nem `trecho` vem o texto
inteiro, que é grande: prefira um dos dois. `max_trechos` limita as passagens devolvidas por `trecho`.

## Hierarquia

- **Lei antes do regulamento.** A Lei 6.968/1996 institui o ICMS; o RICMS (Decreto 31.825/2022) e os anexos o
  regulamentam (isenções, reduções, crédito presumido, substituição tributária, antecipação, obrigações acessórias);
  decretos, portarias e instruções normativas detalham e alteram. O ITCD está na Lei 5.887/1989 (regulamento: Decreto
  22.063/2010); o IPVA na Lei 6.967/1996 (regulamento: Decreto 18.773/2005). Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao CRF, consulta, restituição) está no RPAT (Decreto
  13.796/1998); o CRF tem regulamento e regimento próprios.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Rio Grande do Norte depois de internalizado
  (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o consolidado pela SEFAZ-RN** (o arquivo do site): na dúvida, confira no Diário Oficial (a descrição do
  site diz o DOE de cada ato).
- **A situação dos atos isolados** vem só do nome e da descrição do arquivo ("revogado"): quando o site não a registrou,
  o ato aparece sem situação.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-crf-rn` (CRF) e `orbita-fiscal:decisoes-cojup-rn` (1ª instância); como a SEFAZ respondeu a
  consultas: `orbita-fiscal:consultas-sefaz-rn`. Os convênios e protocolos que o RICMS internaliza: `orbita-fiscal:legislacao-confaz`. A legislação
  federal (CTN, LC 87/1996, LC 123/2006): `orbita-fiscal:legislacao-federal-planalto`. A jurisprudência federal da região:
  `orbita-fiscal:jurisprudencia-trf5`.
