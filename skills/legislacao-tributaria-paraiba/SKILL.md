---
name: legislacao-tributaria-paraiba
description: >-
  legislação tributária da Paraíba (SEFAZ-PB), em duas camadas: (1) as normas centrais — Lei 6.379/1996 (ICMS), RICMS
  (Decreto 18.930/1997) e os 111 Anexos (lista de serviços, substituição tributária, CFOP, modelos de documentos), Lei
  10.094/2013 (processo administrativo tributário), Lei 11.007/2017 e Decreto 37.814/2017 (IPVA), Lei 5.123/1989
  (ITCD), Lei 5.127/1989 (taxas) e a Constituição —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto
  inteiro por artigo ou trecho; (2) 4.162 atos do site: decretos, leis, portarias, MPs. Use SEMPRE que perguntarem
  sobre ICMS, ITCD, IPVA ou taxas da Paraíba, a redação de um artigo, alíquota, isenção, ST, multa, prazo de impugnação
  ou recurso no CRF, ou citarem norma paraibana pelo número. Responda A PARTIR DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária da Paraíba

Base com o **texto da legislação tributária da Paraíba**: 8.271 registros — 4.109 dispositivos das normas consolidadas
e 4.162 atos (1989 a 2026), atualizada toda semana no servidor do Orbita (as páginas mais novas da legislação do site da
SEFAZ-PB e as normas consolidadas). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o
dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pb`, `obter_pb` e `cobertura_pb`, sempre com
`base="legispb"`, e `referencia_legislacao_pb` para a norma consolidada inteira). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-PB** — os atos que o site publica em Legislação (www.sefaz.pb.gov.br/legislacao: a Lei
6.379/1996, o RICMS e os Anexos, decretos, leis, portarias, medidas provisórias, instruções normativas; o texto do
próprio site ou o PDF anexo) — e, na Constituição, a **Assembleia Legislativa** (al.pb.leg.br); cada ficha traz o link
do original (`url`). Convênios, protocolos e atos COTEPE ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas consolidadas | Lei 6.379/1996, RICMS (Decreto 18.930/1997) e os 111 Anexos, Lei 10.094/2013 (PAT), Lei 11.007/2017 e Decreto 37.814/2017 (IPVA), Lei 5.123/1989 (ITCD), Lei 5.127/1989 (taxas), Constituição — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_pb` | `pesquisar_pb` (com `tipo="dispositivo"`) e `referencia_legislacao_pb` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, uma isenção, um prazo |
| Atos | Decreto (2.253), Portaria (1.580), Lei (180), Medida Provisória (88), Página do portal (35), Instrução Normativa (14), Portaria Conjunta (7), Resolução (3), Lei Complementar (1), Edital (1) | `pesquisar_pb` (com `tipo="ato"`, `especie`, `numero`) | A pergunta pede um decreto, uma lei, uma portaria específicos |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_pb(base="legispb", texto="ITCD aliquota")` |
| Só a lei do ICMS | `pesquisar_pb(base="legispb", texto="diferencial aliquota", tipo="dispositivo", norma="6.379")` |
| O processo administrativo tributário | `pesquisar_pb(base="legispb", texto="impugnacao prazo", tipo="dispositivo", norma="PAT")` |
| Um ato pelo número | `pesquisar_pb(base="legispb", especie="Decreto", numero="42843")` |
| Um documento pelo identificador | `obter_pb(base="legispb", documento="Lei 6.379/1996 (ICMS), art. 31-C")` |
| As portarias mais novas sobre a UFR | `pesquisar_pb(base="legispb", texto="UFR", especie="Portaria", ordem="recente")` |
| A lista das normas consolidadas | `referencia_legislacao_pb()` |
| Um artigo, com o ato da redação | `referencia_legislacao_pb(nome="Lei-6379-1996-ICMS", artigo="31-C")` |
| As passagens com um termo | `referencia_legislacao_pb(nome="RICMS-PB-Decreto-18930-1997", trecho="energia eletrica")` |
| A redação anterior do RICMS | `referencia_legislacao_pb(nome="RICMS-PB-Decreto-18930-1997-com-historico", artigo="2", historico=true)` |
| O que a base cobre | `cobertura_pb(base="legispb")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_pb` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa` (no dispositivo, o começo dele), o `texto` e o `url`; `max`
muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_pb` traz um documento
pelo identificador da ficha, como a busca o devolve.

Filtros desta base: `especie` (Decreto, Lei, Lei Complementar, Portaria, Portaria Conjunta, Medida Provisória,
Instrução Normativa, Resolução, Edital, Norma consolidada, Página do portal), `tipo` (`"ato"` ou `"dispositivo"`),
`norma` (trecho do nome da norma consolidada: `"6.379"`, `"RICMS/PB"`, `"Anexo 05"`, `"PAT"`, `"11.007"`,
`"Constituição"`), `categoria` (o caminho do site: `"decretos-estaduais/icms"`, `"portarias/portarias-2016"`,
`"leis/pat"`), `situacao` (`"vigente"`, `"revogado"`, `"alterado"`) e `numero` (o número do ato, valor inteiro). Todos
menos o número aceitam trecho. `ano` recorta pela data do ato e **deixa de fora os dispositivos**, que não têm data:
para artigos, não use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"6.379"`, `"18.930"`): a busca por `6379` acha só onde o
número aparece sem ponto — escreva com ponto. Os identificadores dos dispositivos são `Lei 6.379/1996 (ICMS), art.
31-C`, `RICMS/PB (Decreto 18.930/1997), art. 38-C`, `Lei 10.094/2013 (PAT), art. 12`, `Constituição do Estado da
Paraíba, ADCT, art. 1`; os dos atos, `Decreto 42.843/2022`, `Portaria 51/2026`, `MP 296/2021`, `IN 1/2021`, `LC
160/2017`.

## O texto em vigor e a redação anterior

- Nas **normas consolidadas**, a busca e `referencia_legislacao_pb` mostram o **texto em vigor**, com o ato que deu a
  redação entre parênteses no fim do dispositivo ("(Decreto nº 36.128/15 - DOE de 27.08.15)") ou na nota "Nova redação
  dada ao ... pela Lei nº ..."; o campo `alterado_por` de cada dispositivo lista esses atos.
- A **redação anterior do RICMS** está no `RICMS-PB-Decreto-18930-1997-com-historico` (a versão "com histórico" que a
  SEFAZ publica): `referencia_legislacao_pb(nome="RICMS-PB-Decreto-18930-1997-com-historico", artigo="N",
  historico=true)` mostra a redação superada entre `[REDAÇÃO SUPERADA: ...]`, seguida da nota e da redação nova — o
  caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás). Nas leis consolidadas
  no site (6.379, PAT, IPVA), a redação superada também vem marcada com `historico=true`.
- Nos **atos isolados**, o texto vem como foi publicado; o ato alterado traz a redação superada entre `[REDAÇÃO
  SUPERADA: ...]`: leia só o que está fora dos colchetes como em vigor. O campo `mais_recente` não serve para artigos
  (o dispositivo não tem data própria): ignore-o com `tipo="dispositivo"`.

## As normas consolidadas

| Nome (para `referencia_legislacao_pb`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-PB` | Constituição do Estado da Paraíba | — | 492.880 |
| `Decreto-37814-2017-Regulamento-IPVA` | Decreto 37.814/2017 (Regulamento do IPVA) | — | 79.375 |
| `Lei-10094-2013-PAT` | Lei 10.094/2013 (PAT) | — | 151.966 |
| `Lei-11007-2017-IPVA` | Lei 11.007/2017 (IPVA) | — | 52.009 |
| `Lei-5123-1989-ITCD` | Lei 5.123/1989 (ITCD) | — | 57.828 |
| `Lei-5127-1989-Taxas` | Lei 5.127/1989 (Taxas) | 26/02/2025 | 70.448 |
| `Lei-6379-1996-ICMS` | Lei 6.379/1996 (ICMS) | — | 340.254 |
| `RICMS-PB-Decreto-18930-1997` | RICMS/PB (Decreto 18.930/1997) | 28/10/2026 | 1.314.148 |
| `RICMS-PB-Decreto-18930-1997-com-historico` | RICMS/PB (Decreto 18.930/1997), com histórico | 28/10/2026 | 1.625.130 |

E os **111 Anexos do RICMS**, um por nome (`RICMS-PB-Anexo-01-Lista-de-servicos`, `RICMS-PB-Anexo-05-...`):
`referencia_legislacao_pb()` sem nome lista todos; parte do nome serve (`nome="Anexo-05"`, `nome="6379"`,
`nome="PAT"`). `artigo` aceita `"31-C"`, `"12"`, `"art. 2º"`; na Constituição, os artigos do Ato das Disposições
Constitucionais Transitórias se citam `ADCT, art. N`. Sem `artigo` nem `trecho`, vem o texto inteiro (grande: prefira
um dos dois). `trecho` ignora acento e caixa; `contexto` (caracteres ao redor, padrão 700) e `max_trechos` (padrão 12)
ajustam o recorte.

## Hierarquia

- **Lei antes do regulamento.** A Lei 6.379/1996 institui o ICMS; o RICMS (Decreto 18.930/1997) e os seus Anexos o
  regulamentam (o Anexo 05, a substituição tributária por mercadoria; o 07, o CFOP); decretos e portarias da SEFAZ
  detalham e alteram. O ITCD está na Lei 5.123/1989, o IPVA na Lei 11.007/2017 (regulamentada pelo Decreto 37.814/2017)
  e as taxas na Lei 5.127/1989. Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao CRF, prazos) está na Lei 10.094/2013 (PAT).
- **Convênio do CONFAZ** autoriza; o benefício só vale na Paraíba depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O ato isolado é o texto como foi publicado**: quando revogado, a SEFAZ anota no alto e a ficha avisa. Antes de citar
  um ato antigo, confira na norma consolidada e nos atos posteriores.
- **Sem a data da assinatura**, a portaria leva a data da publicação no DOE, e a ficha avisa (⚠).
- A categoria dos Anexos do site também guarda **páginas de orientação** ("Substituição Tributária - Legislação -
  Bebidas", "Estabelecimentos - TARE"): vêm com `especie="Página do portal"`, com a lista dos atos do tema.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-crf-pb`. Os convênios e protocolos que o RICMS internaliza: `orbita-fiscal:legislacao-confaz`.
  A legislação federal (CTN, LC 87/1996, LC 123/2006): `orbita-fiscal:legislacao-federal-planalto`. A jurisprudência federal da
  região: `orbita-fiscal:jurisprudencia-trf5`.
