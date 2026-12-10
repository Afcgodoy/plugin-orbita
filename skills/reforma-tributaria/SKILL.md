---
name: reforma-tributaria
description: >-
  Reforma Tributária do consumo — IBS, CBS e Imposto
  Seletivo: 104 normas de 2023 a 2026, atualizadas toda noite — EC 132/2023, LC 214/2025 (lei geral), LCs 224, 225
  (Código de Defesa do Contribuinte), 227 (CGIBS) e 229, Decreto 12.955/2026 (Regulamento da CBS), Resolução CGIBS
  6/2026 (Regulamento do IBS) e as demais resoluções e portarias do CGIBS, atos conjuntos RFB/CGIBS, portarias MF e
  Ajustes SINIEF —, com 2.370 artigos das normas grandes, um por resultado, e as normas inteiras
  (referencia_reforma). Use SEMPRE que perguntarem sobre IBS, CBS, IS, CGIBS, alíquota de referência, split payment,
  cashback, cesta básica nacional, créditos, regimes específicos ou diferenciados, transição 2026–2033, documentos
  fiscais com IBS/CBS, ou citarem uma dessas normas, mesmo sem dizer "reforma tributária". Responda A PARTIR DESTA BASE,
  citando espécie, número, data e artigo.
---

# Reforma Tributária — IBS, CBS e Imposto Seletivo

Base com as **normas da Reforma Tributária do consumo**: 2.474 registros — 104 normas e
2.370 artigos (e blocos de anexo) das normas grandes. Responda perguntas sobre o tema **a partir desta base**,
citando a espécie, o número, a data e o artigo (`LC 214/2025, art. 156`), e **não** de memória nem de pesquisa na web:
o tema é novo, as normas mudam toda semana, e detalhes de redação e vigência importam.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_reforma`, `obter_norma_reforma`, `referencia_reforma` e
`cobertura_reforma`), numa base própria, separada das outras. A base é remontada toda noite no servidor do Orbita (o
site do CGIBS, o Planalto, o portal de normas da RFB e o CONFAZ). Se as ferramentas não estiverem disponíveis nesta
conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita › Conectar** (entra com a
conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa, diga isso ao usuário —
não responda de memória.

As fontes são quatro (campo `fonte` de cada ficha); cada ficha traz o link do original (`url`):

| `fonte` | De onde | O quê |
|---|---|---|
| `planalto` | planalto.gov.br (a página **compilada**, com as alterações posteriores) | EC 132/2023, LCs 214, 224, 225, 227 e 229, Decreto 12.955/2026 e toda norma federal nova cuja ementa trata de IBS, CBS, IS ou do CGIBS |
| `cgibs` | cgibs.gov.br (o PDF publicado) | resoluções (a **Resolução CGIBS 6/2026 é o Regulamento do IBS**), portarias e o regimento interno do CGIBS |
| `rfb` | normas.receita.fazenda.gov.br (o texto multivigente) | atos conjuntos e atos técnicos conjuntos RFB/CGIBS, portarias conjuntas MF/CGIBS, portarias MF e RFB, IN e resoluções do CGSN sobre a reforma |
| `confaz` | confaz.fazenda.gov.br | Ajustes SINIEF sobre IBS/CBS nos documentos fiscais eletrônicos |

O ato que está no site do CGIBS e no portal da RFB (os atos conjuntos) entra uma vez, pela RFB. Normas por fonte:
rfb (60), cgibs (34), planalto (8), confaz (2). Por espécie: Portaria (21), Resolução CGIBS (20), Portaria CGIBS (13), Ato Técnico Conjunto (12), Ato Conjunto (9), Lei Complementar (5), Resolução (5), Instrução Normativa (3), Nota (2), Ato Declaratório Executivo (2), Decreto (2), Ajuste SINIEF (2) e outras (8).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas | cada ato, com a ementa, a situação e o link | `pesquisar_reforma` (com `tipo="ato"`, `especie`, `fonte`, `situacao`) e `obter_norma_reforma` | A pergunta é sobre um ato: o que uma resolução do CGIBS, um ato conjunto ou um ajuste estabelece |
| Normas grandes, artigo por artigo | as 12 normas com texto longo (LC 214, Decreto 12.955, Resolução CGIBS 6, LC 227, EC 132...) — um artigo por resultado na busca, os anexos em blocos; a norma inteira em `referencia_reforma` | `pesquisar_reforma` (com `tipo="dispositivo"`, `norma`) e `referencia_reforma` (`artigo`, `trecho`) | A pergunta é sobre a regra: a redação de um artigo, uma alíquota, um prazo, um crédito |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_reforma(texto='"cesta basica" reducao')` |
| Só os artigos da LC 214 | `pesquisar_reforma(texto="credito presumido", tipo="dispositivo", norma="214/2025")` |
| No Regulamento do IBS | `pesquisar_reforma(texto='"split payment"', norma="Resolução CGIBS nº 6/2026")` |
| Um artigo (a forma livre serve) | `obter_norma_reforma(norma="LC 214/2025 art. 156")` |
| Uma norma pelo número | `obter_norma_reforma(norma="Resolução CGIBS 6/2026")` |
| O que o CGIBS publicou por último | `pesquisar_reforma(fonte="cgibs", ordem="recente")` |
| Atos técnicos sobre documentos fiscais | `pesquisar_reforma(texto="documentos fiscais", especie="Ato Técnico Conjunto")` |
| Um artigo, inteiro | `referencia_reforma(nome="LC-214-2025", artigo="156")` |
| As passagens de uma norma grande com um termo | `referencia_reforma(nome="12-955-2026", trecho="bens de capital")` |
| Com a redação superada, marcada | `referencia_reforma(nome="LC-214-2025", trecho="pagamento", historico=true)` |
| A lista das normas grandes | `referencia_reforma()` |
| O que a base cobre | `cobertura_reforma()` |

**Termos e frases:** em `texto`, palavras soltas são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam: quando a palavra varia, rode as duas formas ou use a expressão como o texto a
escreve.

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
novo e onde está; a `cauda` lista só os títulos dos resultados seguintes (para ver um deles, aumente `max` ou abra-o
com `obter_norma_reforma`).

O `texto` de cada resultado é a **passagem que casou** com a busca, não o começo do documento; `obter_norma_reforma`
traz o ato ou o artigo inteiro, e `max` muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os
documentos que a têm. `obter_norma_reforma` aceita o identificador da ficha (`LC 214/2025`, `LC 214/2025, art. 156`,
`Ato Conjunto RFB/CGIBS nº 1/2025`) e também a forma livre (`Lei Complementar nº 214, de 2025`, `Decreto 12955/2026
art. 33`, `Res CGIBS 6/2026 art. 10`): o servidor acha a norma pelo número e pelo ano, e o `identificador` da resposta é
a forma da ficha — cite essa.

Filtros desta base: `fonte` (`planalto`, `cgibs`, `rfb`, `confaz`), `especie` (Lei Complementar, Emenda
Constitucional, Decreto, Resolução CGIBS, Portaria CGIBS, Ato Conjunto, Ato Técnico Conjunto, Portaria, Portaria
Conjunta, Instrução Normativa, Ajuste SINIEF...), `orgao` (`Presidência`, `CGIBS`, `RFB`, `MF`, `CONFAZ`...),
`situacao` (`vigente`, `revogado`), `tipo` (`ato` ou `dispositivo`), `norma` (a norma do artigo: `214/2025`, `LC
214/2025`, `Resolução CGIBS nº 6/2026`) e `numero` (o número do ato, valor inteiro). Todos aceitam trecho. `ano`
recorta pela data do ato (`"2026"` ou `"2025-2026"`).

## A hierarquia das normas

- **Constituição, lei complementar, regulamento, ato.** A EC 132/2023 é o plano constitucional (arts. 156-A, 156-B,
  195, V, e o ADCT da transição); a **LC 214/2025** institui IBS, CBS e IS e resolve a maioria das dúvidas materiais; a
  **LC 227/2026** cria o CGIBS, o processo administrativo do IBS e alterou muito a 214; o **Decreto 12.955/2026**
  regulamenta a CBS e a **Resolução CGIBS 6/2026** o IBS — os dois trazem, em cada artigo, a remissão `(Art. N da LC
  214/2025)`, que leva à regra da lei. Cite a LC quando a regra estiver nela; diante de conflito, a LC prevalece.
- **Atos conjuntos RFB/CGIBS** e **atos técnicos conjuntos** detalham obrigações acessórias, documentos fiscais e
  leiautes (DeRE, NF-e, NFS-e, split payment); **Ajustes SINIEF** padronizam os campos de IBS/CBS/IS nos documentos.
- **Portarias e resoluções de governança do CGIBS** (eleições, comissões, orçamento, servidores) organizam o Comitê, não
  criam obrigação para o contribuinte.

## Situação e texto em vigor

Normas: vigente (98), revogado (6). A `situacao` vem em cada ficha. A LC 214 e as demais do Planalto vêm da **página compilada**, com as
alterações posteriores (da LC 227 em diante) e a nota de cada uma; `referencia_reforma(..., historico=true)` mostra a
norma com a redação superada entre `[REDAÇÃO SUPERADA: ...]` — o caminho para a regra numa data passada. O texto do
CGIBS é o do **PDF publicado**, sem consolidação das alterações posteriores (procure a resolução que alterou com
`ordem="recente"`); alguns PDFs são imagem e foram lidos por OCR — a ficha avisa, confira a grafia ao citar. Os atos da
RFB vêm no texto multivigente do portal.

## As normas grandes

As normas com texto longo vêm **um artigo por resultado** (`LC 214/2025, art. 156`), com o caminho na norma (Livro >
Título > Capítulo) em `localizacao`; os anexos (listas de NCM, de serviços, tabelas) em blocos (`LC 214/2025, Anexo I
(parte 2 de 5)`). O registro do ato fica com a ementa e o preâmbulo. Todas:

| Nome (para `referencia_reforma`) | Norma | Caracteres |
|---|---|---|
| `Resolucao-CGIBS-6-2026` | Resolução CGIBS nº 6/2026 | 888.102 |
| `LC-214-2025` | LC 214/2025 | 852.840 |
| `Decreto-12-955-2026` | Decreto 12.955/2026 | 851.462 |
| `LC-227-2026` | LC 227/2026 | 416.452 |
| `EC-132-2023` | EC 132/2023 | 102.533 |
| `LC-225-2026` | LC 225/2026 | 69.731 |
| `Resolucao-CGIBS-19-2026` | Resolução CGIBS nº 19/2026 | 37.168 |
| `Resolucao-CGIBS-8-2026` | Resolução CGIBS nº 8/2026 | 28.719 |
| `LC-224-2025` | LC 224/2025 | 26.992 |
| `Resolucao-CGIBS-20-2026` | Resolução CGIBS nº 20/2026 | 26.504 |
| `Regimento-Interno-Procedimental-do-CGIBS` | Regimento Interno Procedimental do CGIBS | 24.539 |
| `Portaria-RFB-635-2025` | Portaria RFB nº 635/2025 | 21.103 |

`referencia_reforma()` sem nome lista as 12; parte do nome serve (`nome="214-2025"`). `artigo` aceita `156`,
`36-A`, `art. 2º`; `trecho` devolve as passagens com o termo (`contexto` e `max_trechos` ajustam o tamanho e a
quantidade); sem os dois vem o texto inteiro — grande: prefira `artigo` ou `trecho`. A ementa de cada artigo é o começo
dele. O `mais_recente` não serve para artigos (todos têm a data da norma): ignore-o com `tipo="dispositivo"`.

## Limites

- **A base é o que as quatro fontes publicam**: a ausência de resultado não prova ausência de norma (o DOU traz atos
  que nenhuma das quatro republica). Normas novas entram na noite seguinte à publicação na fonte.
- **O texto do CGIBS não é consolidado**: a resolução alterada por outra aparece como foi publicada.
- **Atos estaduais e municipais sobre o IBS** (leis de alíquota, regulamentos locais) não estão aqui.

## Skills vizinhas

- As leis e os decretos federais em geral (CTN, PIS/Cofins, IPI...): `orbita-fiscal:legislacao-federal-planalto`. As demais normas da RFB: `orbita-fiscal:normas-receita-federal`. Os convênios e ajustes do CONFAZ sobre o ICMS: `orbita-fiscal:legislacao-confaz`. As Soluções de Consulta da RFB: `orbita-fiscal:solucoes-consulta-rfb`. A jurisprudência: `orbita-fiscal:jurisprudencia-stf`, `orbita-fiscal:jurisprudencia-stj`, `orbita-fiscal:jurisprudencia-carf`.
