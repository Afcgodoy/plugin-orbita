---
name: legislacao-tributaria-tocantins
description: >-
  legislação tributária do Tocantins, em duas camadas: (1) as normas centrais — Lei 1.287/2001 (Código Tributário: ICMS,
  ITCD, IPVA, taxas), Lei 1.288/2001 (contencioso administrativo-tributário), Decreto 3.088/2007, Regimento do CAT
  (Decreto 3.198/2007), RITCD (Decreto 5.425/2016) e a Constituição do Estado —, um DISPOSITIVO por resultado, com o
  texto em vigor, e o texto inteiro por artigo ou trecho; (2) 752 atos de matéria tributária: decretos da Casa Civil
  (entre eles os que alteram o RICMS, cujo texto consolidado não está na base), leis da Assembleia e portarias e INs
  da SEFAZ de 2026 em diante. Use SEMPRE que
  perguntarem sobre ICMS, ITCD ou IPVA do Tocantins, a redação de um artigo, alíquota, isenção, crédito presumido,
  diferimento, ST, TARE, PROSPERAR, FECOEP, multa, prazo de impugnação ou recurso ao COCRE, ou citarem norma
  tocantinense pelo número. Responda A PARTIR DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária do Tocantins

Base com o **texto da legislação tributária do Tocantins**: 1.437 registros — 685 dispositivos das normas centrais e
752 atos (leis de 1989 a 2026, decretos de 2000 a 2026, portarias e instruções normativas da SEFAZ de 2026), atualizada
no servidor do Orbita (o Acervo Digital de Decretos da Casa Civil, as leis da Assembleia e o Diário Oficial do Estado). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o
dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_to`, `obter_to` e `cobertura_to`, sempre com
`base="legisto"`, e `referencia_legislacao_to` para a norma central inteira). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é **oficial, mas não é a SEFAZ-TO**: o site de legislação da Secretaria (dtri.sefaz.to.gov.br) saiu do ar (o
nome não existe mais no DNS, verificado em 18/11/2026). No lugar, o **Acervo Digital de Decretos da Casa Civil**
(servicos.casacivil.to.gov.br: o texto consolidado de cada decreto, de 2000 em diante) e as **leis da Assembleia
Legislativa** (al.to.leg.br: o PDF consolidado), escolhidos os de matéria tributária pela ementa; cada ficha traz o link
do original (`url`). As **portarias e instruções normativas da SEFAZ** de 2026 em diante vêm do **Diário Oficial do
Estado** (o dtri as reunia): só as de alcance geral e matéria tributária — prazos, parcelamento, autorregularização,
crédito acumulado, cadastro, documentos fiscais, a pauta de preços —; o link leva à página do DOE. As anteriores a 2026
e as de uma empresa só (TARE, regime especial) não estão; os convênios e protocolos do CONFAZ estão em
`orbita:legislacao-confaz`.

## O RICMS consolidado não está na base

O regulamento do ICMS (Decreto 2.912/2006) e os anexos **não estão nesta base: não foram encontradas fontes oficiais do
texto consolidado** (o site de legislação da SEFAZ-TO, dtri.sefaz.to.gov.br, não existe mais, e a Casa Civil só remete
a ele). `referencia_legislacao_to(nome="RICMS")` responde que a norma não existe e `pesquisar_to(base="legisto",
norma="RICMS")` volta vazio — mesmo que o texto da `ressalva` mencione uma cópia arquivada do regulamento. O que a base
tem:

- os **decretos da Casa Civil que alteram o RICMS** (138), como atos inteiros ("Altera o Regulamento do Imposto sobre
  Operações Relativas à Circulação de Mercadorias ..."):
  `pesquisar_to(base="legisto", texto='"altera o regulamento" icms', especie="Decreto", ordem="recente")`;
- a Lei 1.287/2001, que institui o ICMS e de que o RICMS é o regulamento.

Quando a pergunta pedir o texto do RICMS (um artigo, um anexo, uma alíquota que só o regulamento diz), **diga ao
usuário que não foram encontradas fontes oficiais do RICMS consolidado** e responda pela lei e pelos decretos que o
alteram, citando-os.

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais | Constituição do Estado do Tocantins (1989) (208), Lei 1.287/2001 (195), Lei 1.288/2001 (94), Decreto 3.088/2007 (89), Decreto 3.198/2007 (70), Regulamento do ITCD (29) — um dispositivo por resultado na busca; o texto inteiro em `referencia_legislacao_to` | `pesquisar_to` (com `tipo="dispositivo"`, `norma`) e `referencia_legislacao_to` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor na lei: a redação de um artigo, uma alíquota, um prazo |
| Atos | Lei (326), Decreto (290), Instrução Normativa (110), Portaria (25), Lei Complementar (1) | `pesquisar_to` (com `tipo="ato"`, `especie`, `numero`, `assunto`) | A pergunta pede um decreto ou uma lei específicos, ou o conjunto de atos de um tema |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_to(base="legisto", texto="credito presumido")` |
| Só a Lei 1.287/2001 | `pesquisar_to(base="legisto", texto="aliquota", tipo="dispositivo", norma="1.287")` |
| O processo administrativo tributário | `pesquisar_to(base="legisto", texto="impugnacao prazo", tipo="dispositivo", norma="1.288")` |
| Um ato pelo número | `pesquisar_to(base="legisto", especie="Decreto", numero="7250")` |
| Portarias e INs da SEFAZ (2026+) | `pesquisar_to(base="legisto", categoria="Portarias (SEFAZ)", ordem="recente")`; a pauta de preços: `pesquisar_to(base="legisto", texto="lista de precos cerveja", especie="Instrução Normativa")` |
| Os atos de um tema | `pesquisar_to(base="legisto", assunto="ITCD", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_to(base="legisto", documento="Lei 1.287/2001, art. 82")` |
| Um ato pelo número e o ano | `obter_to(base="legisto", documento="Decreto 4133/2010")` |
| A lista das normas centrais | `referencia_legislacao_to()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_to(nome="Lei-1287-2001", artigo="82")` |
| As passagens com o termo | `referencia_legislacao_to(nome="Lei-1287-2001", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_to(nome="Lei-1288-2001", artigo="20", historico=true)` |
| O que a base cobre | `cobertura_to(base="legisto")` |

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
os títulos dos resultados seguintes: para ler um deles, aumente `max` ou chame `obter_to` com o identificador.

Cada resultado traz `titulo`, `identificador`, a `ementa` (no dispositivo, o começo dele), o `texto` e o `url`; `max`
muda o número de resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_to` traz um documento
pelo identificador da ficha, como a busca o devolve.

Filtros desta base: `especie` (Lei, Decreto, Lei Complementar, Portaria, Instrução Normativa, Norma consolidada), `tipo` (`"ato"` ou `"dispositivo"`),
`norma` (trecho do nome da norma central: `"1.287"`, `"1.288"`, `"3.088"`, `"3.198"`, `"Regulamento do ITCD"`,
`"Constituição"`), `categoria` (`"Decretos (Casa Civil)"`, `"Leis (Assembleia)"`, `"Leis Complementares
(Assembleia)"`, `"Portarias (SEFAZ)"`, `"Instruções Normativas (SEFAZ)"`; nos dispositivos, `"Decretos"`, `"Leis"`, `"Constituição"`), `assunto` (`ICMS`, `ITCD`, `IPVA`,
`Taxas`, `Benefícios fiscais`, `Processo administrativo tributário`, `Documentos fiscais`, `Dívida ativa /
parcelamento`), `situacao` (`vigente`, `revogado`) e `numero` (o número do ato, valor inteiro). Todos menos o número
aceitam trecho. `ano` recorta pela data do ato e **deixa de fora os dispositivos**, que não têm data: para artigos, não
use `ano`.

**Números de norma se escrevem com ponto** nos textos (`"1.287"`, `"2.912"`): em `texto`, a busca por `1287` acha só
onde o número aparece sem ponto — escreva com o ponto (no filtro `numero`, o número vai sem ponto: `numero="7250"`). Os
identificadores dos dispositivos são `Lei 1.287/2001, art. 82`, `Lei 1.288/2001, art. 20`, `Decreto 3.088/2007, art.
70`, `RITCD, art. 8` (o regulamento do ITCD; o decreto que o aprova é `Decreto 5.425/2016, art. 1`), `Constituição do
Estado do Tocantins (1989), art. 129` e `Constituição do Estado do Tocantins (1989), ADCT, art. 5`; os artigos grandes
vêm em partes (`Lei 1.287/2001, art. 50 (parte 2 de 3)`). Os dos atos trazem a data: `Decreto nº 7.250, de
16/10/2026`, `Lei nº 1.570, de 27/04/2005`. `obter_to` aceita também a forma sem ponto e sem "nº" (`"Decreto
4133/2010"`, `"Lei 1287/2001 art 82"`, `"RITCD, art. 8"`); no **ADCT** use o identificador completo
(`"Constituição do Estado do Tocantins (1989), ADCT, art. 5"`) — a forma abreviada cai no artigo do corpo permanente.

## O texto em vigor e a redação superada

Esta base separa o texto em vigor da redação superada:

- nos **decretos da Casa Civil** (o RITCD, os Decretos 3.088 e 3.198 e os atos), a redação superada vem riscada e a nota
  da alteração fica no fim do dispositivo ("(redação dada pelo Decreto 6.512, de 17 de outubro de 2022, DOE 6.191)");
- nas **leis da Assembleia** (a Lei 1.287, a Lei 1.288, a Constituição), a redação superada vem tachada e a nota numa
  linha própria ("Inciso I com redação determinada pela Lei nº 1.364, de 31/12/2002."); alguns tachados partidos em
  pedaços não são reconhecidos: confira no texto marcado (`historico=true`);
- a busca e `referencia_legislacao_to` mostram o **texto em vigor**, com a nota entre `[NOTA: ...]`; o campo
  `alterado_por` de cada dispositivo lista esses atos;
- `referencia_legislacao_to(..., historico=true)` mostra o texto com a redação superada entre `[REDAÇÃO SUPERADA: ...]`
  — é o caminho para a regra numa data passada (fato gerador antigo, auto de infração de anos atrás);
- nos **atos isolados**, a situação (`vigente`, `revogado`) vem da fonte quando ela a diz (39 atos revogados). O aviso
  `mais_recente` não serve para artigos (o dispositivo não tem data própria): ignore-o com `tipo="dispositivo"`.

## As normas centrais

| Nome (para `referencia_legislacao_to`) | Norma | Data do texto | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-TO` | Constituição do Estado do Tocantins (1989) | — | 457.183 |
| `Decreto-3088-2007` | Decreto 3.088/2007 — Restituição do indébito, Consulta, Apreensão e Leilão de mercadorias | — | 58.450 |
| `Decreto-3198-2007` | Decreto 3.198/2007 — Regimento Interno do Contencioso Administrativo-Tributário | — | 42.975 |
| `Lei-1287-2001` | Lei 1.287/2001 — Código Tributário do Estado do Tocantins (ICMS, ITCD, IPVA, taxas) | — | 358.648 |
| `Lei-1288-2001` | Lei 1.288/2001 — Contencioso Administrativo-Tributário e Procedimentos Administrativo-Tributários | — | 67.426 |
| `Regulamento-do-ITCD` | Regulamento do ITCD — RITCD (Decreto 5.425/2016) | — | 23.802 |

A Casa Civil e a Assembleia não datam a consolidação (—, `consolidado_em` vazio): o texto é o que estava no site na
coleta. `referencia_legislacao_to()` sem nome lista todas; parte do nome serve (`nome="1287"`, `nome="ITCD"`). `artigo`
aceita `"82"`, `"art. 2º"`; sem `artigo` nem `trecho` vem o texto inteiro (grande: prefira um dos dois); `max_trechos`
(padrão 12) e `contexto` (caracteres em volta de cada ocorrência, padrão 700) regulam o `trecho`. A Constituição traz,
depois do texto permanente, o ADCT (no identificador, `ADCT, art. 1` e seguintes): o `art. N` sem a marca é o do corpo
permanente.

## Hierarquia

- **Lei antes do regulamento.** A Lei 1.287/2001 (Código Tributário do Estado) institui o ICMS, o ITCD, o IPVA e as
  taxas (as penalidades nos arts. 47 a 51; as do IPVA no art. 82); o RICMS (Decreto 2.912/2006, com os anexos) o
  regulamenta — o texto consolidado dele não está na base (acima); o ITCD tem regulamento próprio (Decreto 5.425/2016);
  o IPVA é regulado na própria Lei 1.287 e em decretos avulsos. Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, reexame necessário, recurso voluntário ao COCRE, consulta) está
  na Lei 1.288/2001, regulamentada pelo Decreto 3.088/2007 (restituição, consulta, apreensão, leilão) e pelo Regimento
  do CAT (Decreto 3.198/2007).
- **Convênio do CONFAZ** autoriza; o benefício só vale no Tocantins depois de internalizado (`orbita:legislacao-confaz`).

## Limites

- **Sem o RICMS consolidado** (Decreto 2.912/2006): não foram encontradas fontes oficiais dele; os decretos que o
  alteram estão como atos.
- **Portarias e INs só de 2026 em diante** (do DOE): as anteriores estavam só no dtri e ficam fora; os decretos
  anteriores a 2000 não estão no Acervo da Casa Civil (as respostas a consultas estão em `orbita:consultas-sefaz-to`).
- **Só o que é de matéria tributária** pela ementa (e o começo do texto): um ato tributário de ementa genérica pode ter
  ficado de fora; na dúvida, procure no Acervo da Casa Civil ou na Assembleia.

## Skills vizinhas

- Como o contencioso decidiu: `orbita:acordaos-cocre-to` (COCRE, 2ª instância) e `orbita:decisoes-primeira-instancia-to` (as
  sentenças de 1ª instância). Como a Fazenda respondeu às consultas (2013–2022, fonte não oficial):
  `orbita:consultas-sefaz-to`. Os convênios e protocolos do CONFAZ: `orbita:legislacao-confaz`. A legislação federal (CTN, LC
  87/1996, LC 123/2006): `orbita:legislacao-federal-planalto`. A jurisprudência judicial federal da região:
  `orbita:jurisprudencia-trf1` (o TJTO não tem base no Orbita).
