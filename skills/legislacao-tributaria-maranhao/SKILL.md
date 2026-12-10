---
name: legislacao-tributaria-maranhao
description: >-
  legislação tributária do Maranhão (SEFAZ-MA), em duas camadas: (1) as normas centrais — Lei 7.799/2002 (Sistema
  Tributário: ICMS, ITCD, IPVA, taxas, administração tributária), RICMS (Decreto 19.714/2003) e os 141 Anexos (isenções,
  diferimento, redução de base, crédito presumido, substituição tributária), RATPAT (Decreto 14.689/1995), Lei 7.765/2002
  (TARF) e a Constituição —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho;
  (2) 4.819 atos do portal: decretos, leis, resoluções administrativas, portarias, MPs. Use SEMPRE que perguntarem sobre
  ICMS, ITCD, IPVA ou FUMACOP do Maranhão, a redação de um artigo, alíquota, isenção, ST, multa, prazo de impugnação ou
  recurso no TARF, ou citarem norma maranhense pelo número. Responda A PARTIR DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária do Maranhão

Base com o **texto da legislação tributária do Maranhão**: 9.602 registros — 4.783 dispositivos das normas consolidadas
e 4.819 atos (1977 a 2026), atualizada toda semana no servidor do Orbita (as categorias da Legislação Tributária do
portal da SEFAZ-MA). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo,
parágrafo, inciso), e **não** de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ma`, `obter_ma` e `cobertura_ma`, sempre com
`base="legisma"`, e `referencia_legislacao_ma` para a norma consolidada inteira). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-MA** — os PDFs da tela "Legislação Tributária" do portal (portal-sgc.sefaz.ma.gov.br: a Lei
7.799/2002, o RICMS e os Anexos, decretos, leis, resoluções administrativas, portarias, medidas provisórias, instruções
normativas, atos declaratórios) — e, na Constituição, a **Assembleia Legislativa** (legislacao.al.ma.leg.br); cada
ficha traz o link do original (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas consolidadas | Lei 7.799/2002, RICMS (Decreto 19.714/2003) e os 141 Anexos, RATPAT, Lei 7.765/2002, Constituição; o RICMS de 1995 como histórico — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_ma` | `pesquisar_ma` (com `tipo="dispositivo"`) e `referencia_legislacao_ma` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, uma isenção, um prazo |
| Atos | Portaria (2.161), Decreto (1.519), Resolução Administrativa (608), Lei (317), Medida Provisória (132), Ato Declaratório de Desoneração de IPVA (23), Informativo (18), Portaria Conjunta (14), Instrução Normativa (10), Ato Declaratório (6), Edital (4), Lei Complementar (4), Ato Declaratório Interpretativo (2), Lei federal (1) | `pesquisar_ma` (com `tipo="ato"`, `especie`, `numero`) | A pergunta pede um decreto, uma lei, uma resolução administrativa ou uma portaria específicos |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ma(base="legisma", texto="ITCD aliquota")` |
| Um Anexo do RICMS | `pesquisar_ma(base="legisma", texto="credito presumido", tipo="dispositivo", norma="Anexo 1.5")` |
| O processo administrativo tributário | `pesquisar_ma(base="legisma", texto="impugnacao prazo", tipo="dispositivo", norma="RATPAT")` |
| Um ato pelo número | `pesquisar_ma(base="legisma", especie="Decreto", numero="42792")` |
| Um documento pelo identificador | `obter_ma(base="legisma", documento="Lei 7.799/2002 (Sistema Tributário), art. 110")` |
| Só o texto em vigor | `pesquisar_ma(base="legisma", texto="aliquota", tipo="dispositivo", situacao="vigente")` |
| A lista das normas consolidadas | `referencia_legislacao_ma()` |
| Um artigo, com as anotações | `referencia_legislacao_ma(nome="Lei-7799-2002-Sistema-Tributario", artigo="110")` |
| As passagens com um termo | `referencia_legislacao_ma(nome="RICMS-MA-Decreto-19714-2003", trecho="diferencial de aliquota")` |
| Com a redação anterior | `referencia_legislacao_ma(nome="Lei-7799-2002-Sistema-Tributario", artigo="9", historico=true)` |
| O que a base cobre | `cobertura_ma(base="legisma")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_ma` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa` (no dispositivo, o começo dele), o `texto` e o `url`; `max`
muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_ma` traz um documento
pelo identificador da ficha, como a busca o devolve.

Filtros desta base: `especie` (Decreto, Lei, Lei Complementar, Resolução Administrativa, Portaria, Portaria Conjunta,
Medida Provisória, Instrução Normativa, Ato Declaratório, Informativo, Norma consolidada), `tipo` (`"ato"` ou
`"dispositivo"`), `norma` (trecho do nome da norma consolidada: `"7.799"`, `"RICMS/MA"`, `"Anexo 4.29"`, `"RATPAT"`,
`"7.765"`, `"Constituição"`), `categoria` (a categoria do portal: `"Decretos"`, `"Portarias"`, `"Anexos do
Regulamento"`), `situacao` (`"vigente"`, `"histórico"`, `"revogado"`, `"alterado"`) e `numero` (o número do ato, valor
inteiro). Todos menos o número aceitam trecho. `ano` recorta pela data do ato e **deixa de fora os dispositivos**, que
não têm data (a ficha traz `consolidado_em`, a data em que a SEFAZ atualizou o PDF consolidado): para artigos, não use
`ano`.

**Números de norma se escrevem com ponto** nos textos (`"7.799"`, `"19.714"`): a busca por `7799` acha só onde o
número aparece sem ponto — escreva com ponto. Os identificadores dos dispositivos são `Lei 7.799/2002 (Sistema
Tributário), art. 110`, `RICMS/MA (Decreto 19.714/2003), art. 12`, `RICMS/MA, Anexo 1.1 (Isenção por tempo
Indeterminado), art. 1`, `Constituição do Estado do Maranhão, ADCT, art. 1`; os dos atos, `Decreto 42.792/2026`, `RA
35/2026` (Resolução Administrativa), `Portaria 218/2024`, `MP 342/2021`.

## O texto em vigor e a redação anterior

Nos PDFs consolidados, a SEFAZ-MA mantém a **redação anterior no próprio texto, TACHADA**, seguida da redação nova e da
anotação da alteração em letra menor: "(NR - Lei nº 8.107/04)" (nova redação), "(AC pela Lei nº 8.147/04)"
(acrescentado), "(Revogado pela Lei 11.387/20, com efeitos a partir de 21.03.21)". Esta base separa os dois:

- a busca e `referencia_legislacao_ma` mostram o **texto em vigor**: sem o tachado, com as anotações (que dizem o ato e,
  às vezes, a data de efeitos);
- `referencia_legislacao_ma(..., historico=true)` mostra o texto com o tachado entre `[REDAÇÃO SUPERADA: ...]` — é o
  caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás).

Nos **atos isolados**, o texto vem como foi publicado, com o tachado entre `[REDAÇÃO SUPERADA: ...]` no meio: leia só o
que está fora dos colchetes como em vigor. O campo `alterado_por` de cada dispositivo lista os atos das anotações dele
("RA" é Resolução Administrativa; "MP", Medida Provisória). O campo `mais_recente` não serve para artigos (o
dispositivo não tem data própria): ignore-o com `tipo="dispositivo"`.

## As normas consolidadas

| Nome (para `referencia_legislacao_ma`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-MA` | Constituição do Estado do Maranhão | — | 286.688 |
| `Decreto-14689-1995-RATPAT` | RATPAT (Decreto 14.689/1995) | 16/10/2026 | 43.111 |
| `Lei-7765-2002-TARF` | Lei 7.765/2002 (TARF) | 22/10/2026 | 25.046 |
| `Lei-7799-2002-Sistema-Tributario` | Lei 7.799/2002 (Sistema Tributário) | 22/10/2026 | 378.790 |
| `RICMS-MA-1995-anterior` | RICMS/MA de 1995 (anterior) | 13/02/2025 | 868.616 |
| `RICMS-MA-Decreto-19714-2003` | RICMS/MA (Decreto 19.714/2003) | 29/10/2026 | 1.055.486 |

E os **141 Anexos do RICMS**, um por nome (`RICMS-MA-Anexo-1-1-Isencao-por-tempo-Indeterminado`,
`RICMS-MA-Anexo-4-29-...`): `referencia_legislacao_ma()` sem nome lista todos, com a data da consolidação; parte do
nome serve (`nome="Anexo-1-1"`, `nome="7799"`, `nome="RATPAT"`). `artigo` aceita `"110"`, `"12-A"`, `"art. 2º"`; na
Constituição, os artigos do Ato das Disposições Constitucionais Transitórias se citam `ADCT, art. N`. Sem `artigo` nem
`trecho`, vem o texto inteiro (grande: prefira um dos dois). `trecho` ignora acento e caixa; `contexto` (caracteres ao
redor, padrão 700) e `max_trechos` (padrão 12) ajustam o recorte. Nos Anexos do RICMS (isenções, reduções, crédito
presumido, substituição tributária), procure pela mercadoria ou pelo NCM.

## Hierarquia

- **Lei antes do regulamento.** A Lei 7.799/2002 institui o ICMS, o ITCD (arts. 105 a 120), o IPVA e as taxas e rege a
  administração tributária e o processo administrativo (Livro II); o RICMS (Decreto 19.714/2003) e os seus Anexos
  regulamentam o ICMS — 1.1 e 1.2 as isenções, 1.3 o diferimento, 1.4 a redução de base de cálculo, 1.5 o crédito
  presumido, os 4.x a substituição tributária por mercadoria. Resoluções administrativas e portarias da SEFAZ detalham e
  alteram o RICMS. Cite a lei quando a regra estiver nela.
- **O TARF** rege-se pela Lei 7.765/2002; o processo administrativo tributário, pela Lei 7.799/2002 e pelo RATPAT
  (Decreto 14.689/1995).
- **Convênio do CONFAZ** autoriza; o benefício só vale no Maranhão depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O ato isolado é o texto como foi publicado**: quando revogado, a SEFAZ anota no alto (ou tacha o texto inteiro) e
  a ficha avisa. Antes de citar um ato antigo, confira na norma consolidada e nos atos posteriores.
- **O texto em vigor é o que a SEFAZ não tachou**: onde ela deixou de tachar, a redação antiga e a nova aparecem juntas —
  leia as anotações.
- **O RICMS de 1995** (Decreto 14.744/1995) vem marcado como histórico: serve só para fatos anteriores a 2003.

## Skills vizinhas

- Como o contencioso decidiu: `orbita-fiscal:acordaos-tarf-ma`; como a SEFAZ respondeu a consultas: `orbita-fiscal:solucoes-consulta-sefaz-ma`. Os
  convênios e protocolos que o RICMS internaliza: `orbita-fiscal:legislacao-confaz`. A legislação federal (CTN, LC 87/1996, LC
  123/2006): `orbita-fiscal:legislacao-federal-planalto`. A jurisprudência federal da região: `orbita-fiscal:jurisprudencia-trf1`.
