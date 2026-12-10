---
name: legislacao-tributaria-mineira
description: >-
  legislação tributária de Minas Gerais em duas camadas: (1) texto consolidado das normas centrais (Lei 6.763/1975,
  RICMS/2023 e Anexos I a X, IPVA, ITCD, RPTA, REGULARIZE, Resoluções SEF, Constituição Estadual), lido por artigo ou
  trecho; (2) o acervo do portal da SEF-MG e do LegisFácil — 8.914 documentos de 1968 a 2026 (portarias, decretos,
  resoluções, leis, instruções normativas, páginas do RICMS, atos do CONFAZ) com texto integral, nível hierárquico,
  unidade emissora e aviso de norma revogada ou substituída, de dispositivo "Revogado" e de prazo vencido em "EFICÁCIA
  ATÉ". Use SEMPRE que perguntarem sobre legislação tributária mineira, ICMS/IPVA/ITCD/taxas de MG, a redação de um
  artigo, alíquota, base de cálculo, isenção, diferimento, ST, crédito, multa, parcelamento, regime especial ou
  processo administrativo fiscal, ou citarem norma pelo número. Responda a partir DESTA base.
---

# Legislação Tributária Mineira — Texto das Normas (Estado de MG)

**Os dados vêm do conector Orbita** (ferramentas `referencia_legislacao_mg`, `pesquisar_legislacao_mg` e
`cobertura_legislacao_mg`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar
o Orbita em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o
acesso foi negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

Base de pesquisa com o **texto integral** da legislação tributária do Estado de Minas Gerais, atualizada no servidor
do Orbita. Responda perguntas sobre o tema **a partir desta base**, citando o dispositivo (artigo, parágrafo, inciso,
item), e **não** de memória nem de pesquisa na web.

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais (`referencia_legislacao_mg`) | Texto consolidado das 22 normas centrais (Lei 6.763, RICMS/2023 e os dez anexos, IPVA, ITCD, RPTA, REGULARIZE, Constituição Estadual), pelo nome | `referencia_legislacao_mg(nome=..., artigo=...)` ou `trecho=...` | A pergunta é sobre a redação de um dispositivo dessas normas — é a via mais direta e precisa |
| Acervo completo (`pesquisar_legislacao_mg`) | Acervo do portal da SEF-MG e do LegisFácil: 8.891 documentos, 1968-2026 | busca por texto e por filtro, índice de texto completo | A pergunta pede um decreto, portaria, resolução, comunicado, instrução normativa ou orientação específicos, ou você não sabe em que norma a regra está |

`cobertura_legislacao_mg()` diz o que a base contém hoje: documentos por tipo e situação, normas centrais, a tabela
de correlação, a última carga e as ressalvas.

Esta base é o **texto da norma** (o que a lei/decreto diz). Ela é complementar a outras bases e não as substitui:

- Como a SEF-MG interpreta um tema → `orbita-fiscal:consultas-contribuinte-icms-mg`.
- Como o Conselho de Contribuintes decidiu (jurisprudência administrativa) → `orbita-fiscal:acordaos-ccmg`.
- Convênios e protocolos do CONFAZ que autorizam os benefícios → `orbita-fiscal:legislacao-confaz`.
- Reforma tributária (IBS/CBS/IS: EC 132/2023 e LC 214/2025) → `orbita-fiscal:legislacao-federal-planalto`.
- Escrituração na EFD/SPED Fiscal: fora desta base.

## Como pesquisar

### 1. Normas centrais (`referencia_legislacao_mg`)

| Objetivo | Chamada |
|---|---|
| A lista das 22, com os nomes | `referencia_legislacao_mg()` |
| Um artigo | `referencia_legislacao_mg(nome="Lei-6763-1975-Consolidacao-Legislacao-Tributaria", artigo="12")` |
| As passagens com um termo | `referencia_legislacao_mg(nome="RICMS-2023-Anexo-X-Isencoes", trecho="medicamento")` |
| Parte do nome também serve, com limite de trechos | `referencia_legislacao_mg(nome="Anexo-VII-Substituicao", trecho="autopeças", max_trechos=5)` |

A resposta vem em `referencia`: `nome`, `titulo`, `caracteres` (o tamanho da norma) e o texto pedido —
`dispositivos` (com `artigo`) ou `trechos` (com `trecho`, e `ocorrencias` diz quantas há). Parte do nome que sirva a
mais de uma norma devolve `erro` com as candidatas: `"Anexo-VII"` casa com o VII e o VIII; use
`"Anexo-VII-Substituicao"`.

1. Identifique o tributo/tema e a norma-alvo pelo índice abaixo. Muitas regras existem em dois níveis: a **lei** (base
   legal) e o **regulamento/anexo** (detalhamento operacional) — quando fizer sentido, consulte os dois.
2. Use `trecho` dentro da norma para localizar a seção — por dispositivo (`Art. 13`, `§ 2º`, `Art. 222`) ou por
   palavra-chave (`diferimento`, `crédito presumido`, `energia elétrica`, um NCM, um produto). Depois leia o
   dispositivo com `artigo`. **Não peça as normas grandes inteiras** (sem `artigo` nem `trecho` vem o texto todo, e
   várias têm centenas de milhares de caracteres): localize e leia por partes.
3. Os artigos estão marcados em negrito no início da linha (`**Art. 13 ...**`) — `artigo="13"` cai direto no
   dispositivo (aceita `"13"`, `"222"`, `"12-A"`). Títulos, Capítulos, Seções e Subseções viraram cabeçalhos Markdown
   (`##`, `###`).
4. Nos **Anexos do RICMS** o conteúdo é majoritariamente tabular (itens numerados, alíquotas, MVA, listas de
   mercadorias por NCM), e os itens **não** são artigos: `artigo` volta vazio. Busque com `trecho` pelo número do item
   (ex.: `1.2`), pela mercadoria ou pelo NCM. Cada item traz colunas de percentual, eficácia (vigência) e
   fundamentação (convênio/protocolo).

### 2. Acervo completo (`pesquisar_legislacao_mg`)

| Objetivo | Chamada |
|---|---|
| Busca livre, por relevância | `pesquisar_legislacao_mg(texto="credito presumido cafe")` |
| Um tipo num período | `pesquisar_legislacao_mg(texto="substituicao tributaria", tipo="Resolução", ano="2023-2026")` |
| Frase exata, mais resultados | `pesquisar_legislacao_mg(texto='"armazem geral"', max=20)` |
| Localizar a norma pelo número | `pesquisar_legislacao_mg(norma="Decreto 48589")` |
| Só as vigentes (exclui revogadas e substituídas) | `pesquisar_legislacao_mg(texto="isencao medicamento", situacao="vigente")` |
| Um de cada nível, da lei para baixo | `pesquisar_legislacao_mg(texto="diferimento", hierarquia=true)` |
| O que há na base, por tipo, situação e período | `cobertura_legislacao_mg()` |

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três normas, a
busca recua sozinha para a **ampla**: passam a valer as normas com **pelo menos uma** das palavras, descartadas as de
ligação ("como", "decide", "tribunal"); as que casaram com todas vêm **primeiro** e o resto sai por relevância, com a
palavra mais rara pesando mais. A linha `busca ampla:` em `notas` diz quantos casaram com tudo e quais palavras
entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true` desliga o recuo, e é
o que se usa para conferir se um termo existe mesmo na base; `amplo=true` o força, inclusive na ordem por data, onde o
recuo não entra sozinho. Ele também não entra quando a consulta traz **número** ou **frase curta entre aspas**: nesses
casos `notas` diz qual campo usar. Medido em 10/09/2026 nas 47 bases do acervo, com 120 perguntas de frase inteira por
base (5.640 no total): a busca estrita achava o documento certo entre os dez primeiros em 0% dos casos, e a ampla em
80% (nos três primeiros, 67%).

Cada resultado (em `resultados`) traz `id`, `tipo`, `numero`, `ano`, `titulo`, `emissor`, a `ficha` (cabeçalho com o
nível hierárquico), a `situacao` com a fonte da marca, `revogada_por` e `revogada_em`, `eficacia_ate`,
`revogacao_parcial`, os `avisos` de vigência, um `trecho` com os termos destacados entre `»«` e o endereço oficial do
documento no portal da SEF-MG (`url`). A `ressalva` repete os limites da marca de vigência. Acentos são indiferentes
na busca ("credito" acha "crédito").

Use `tipo` para restringir (Decreto, Lei, Resolução, Portaria, Instrução Normativa, Comunicado, RICMS, Ato CONFAZ,
Orientação Tributária) e `ano` para o período (`"2024"` ou `"2020-2026"`). `max` muda o número de resultados (padrão
10), e `ordem` (`recente` ou `antiga`) ordena por data. Sem texto, a consulta lista as normas mais recentes do filtro.

**O texto integral de um documento do acervo** não vem na busca: ela devolve o trecho casado e o `url`. Para ler mais
de uma norma central, use `referencia_legislacao_mg`; para as demais, refaça a busca com os termos do dispositivo que
interessa (o `trecho` muda com a busca) ou leia o original pelo `url`. Diga ao usuário quando a resposta se apoiou só
no trecho.

### 3. Roteiro recomendado

1. Se a dúvida é sobre ICMS, IPVA, ITCD, taxas ou processo administrativo em tese, comece pelas normas centrais
   (`referencia_legislacao_mg`).
2. Se a regra não estiver lá, ou se a pergunta cita um decreto/portaria/resolução específico, use
   `pesquisar_legislacao_mg`.
3. **Cite sempre** a norma e o dispositivo: nome da norma + artigo/anexo/item, e a norma central ou o endereço
   consultado. Quando a regra tiver prazo de vigência ("eficácia até") ou fundamentação, informe.
4. Se o tema **não** estiver coberto, diga isso explicitamente antes de complementar com conhecimento geral — nunca
   apresente conhecimento externo como se fosse texto da base. Encaminhe a outra base quando for o caso (interpretação
   → consultas; jurisprudência → acórdãos).

## Índice das normas centrais (`referencia_legislacao_mg`, pelo nome)

### Norma-mãe
| Nome | Norma | Conteúdo |
|---|---|---|
| `Lei-6763-1975-Consolidacao-Legislacao-Tributaria` | Lei 6.763/1975 (Consolidação da Legislação Tributária de MG) | Norma central do sistema tributário estadual: ICMS (incidência, base de cálculo, alíquotas, não cumulatividade, crédito, ST), taxas estaduais, obrigações acessórias, **infrações e penalidades/multas**, e demais disposições. ~318 artigos. Ponto de partida para quase toda dúvida de ICMS/taxas de MG. |

### ICMS — RICMS/2023 (Decreto nº 48.589/2023) e Anexos
| Nome | Anexo / tema | Use quando a dúvida for sobre |
|---|---|---|
| `RICMS-2023-Decreto-48589-Regulamento` | Corpo do RICMS/2023 (~186 arts.) | Regras gerais do ICMS: incidência, fato gerador, contribuinte/responsável, local da operação, base de cálculo, alíquotas internas, apuração, crédito e sua vedação, DIFAL — remete aos anexos |
| `RICMS-2023-Anexo-I-Aliquotas` | Anexo I — Das Alíquotas | Alíquotas internas por mercadoria/serviço e situações específicas |
| `RICMS-2023-Anexo-II-Reducao-Base-Calculo` | Anexo II — Da Redução de Base de Cálculo | Hipóteses de redução de BC, percentuais, condições, prazos e fundamentação |
| `RICMS-2023-Anexo-III-Credito-Acumulado` | Anexo III — Crédito Acumulado de ICMS | Transferência e utilização de crédito acumulado (exportação, diferimento etc.) |
| `RICMS-2023-Anexo-IV-Credito-Presumido` | Anexo IV — Do Crédito Presumido | Hipóteses de crédito presumido, percentuais e condições por setor/produto |
| `RICMS-2023-Anexo-V-Documentos-Fiscais-Escrituracao` | Anexo V — Documentos Fiscais e Escrituração | Obrigações acessórias: documentos fiscais e escrituração |
| `RICMS-2023-Anexo-VI-Diferimento` | Anexo VI — Do Diferimento | Hipóteses de diferimento do ICMS e encerramento |
| `RICMS-2023-Anexo-VII-Substituicao-Tributaria` | Anexo VII — Substituição Tributária | ST: responsabilidade, MVA/base, cálculo, mercadorias sujeitas, inaplicabilidade, prazos (~174 arts. + listas) |
| `RICMS-2023-Anexo-VIII-Disposicoes-Especiais` | Anexo VIII — Disposições Especiais de Tributação | Regimes/tratamentos especiais por operação, setor ou produto (~492 arts.) |
| `RICMS-2023-Anexo-IX-Suspensao` | Anexo IX — Da Suspensão | Hipóteses de suspensão do imposto |
| `RICMS-2023-Anexo-X-Isencoes` | Anexo X — Das Isenções | Hipóteses de isenção do ICMS, condições, prazos e fundamentação |

### IPVA, ITCD, processo administrativo, regularização e Constituição Estadual
| Nome | Norma | Conteúdo |
|---|---|---|
| `Lei-14937-2003-IPVA` | Lei 14.937/2003 | IPVA: incidência, fato gerador, base de cálculo, alíquotas, isenções, sujeito passivo |
| `Decreto-43709-2003-Regulamento-IPVA` | Decreto 43.709/2003 | Regulamento do IPVA: imunidade, isenção, revisão de base de cálculo, alíquotas, prazos, transferência de veículo, penalidades |
| `Lei-14941-2003-ITCD` | Lei 14.941/2003 | ITCD (causa mortis e doação): incidência, base de cálculo, alíquotas, isenções, contribuinte |
| `Decreto-43981-2005-Regulamento-ITCD` | Decreto 43.981/2005 | Regulamento do ITCD: fato gerador, avaliação, alíquotas, pagamento, obrigações |
| `Decreto-44747-2008-RPTA-Processo-Administrativo` | Decreto 44.747/2008 — RPTA | PTA, impugnação e defesa, provas, instâncias, Conselho de Contribuintes, prazos, nulidades, regimes especiais, restituição (~180 arts.) |
| `Resolucao-SEF-5824-2024-ePTA-RE-Prioridade` | Resolução SEF 5.824/2024 | Tramitação prioritária do e-PTA-RE (regime especial) |
| `Decreto-46817-2015-REGULARIZE` | Decreto 46.817/2015 | Pagamento incentivado de débitos: condições, reduções de multa/juros, parcelamento |
| `Decreto-48790-2024-Plano-de-Regularizacao` | Decreto 48.790/2024 | Pagamento à vista ou parcelado, com reduções, de ICMS no Plano de Regularização (Lei 24.612/2023) |
| `Resolucao-SEF-5793-2024-TTS-Comercio-Eletronico` | Resolução SEF 5.793/2024 | Tratamento Tributário Setorial (TTS) no comércio eletrônico |
| `Constituicao-Estadual-MG-1989` | Constituição do Estado de MG (1989) | Texto constitucional estadual (~311 arts.), incluindo Sistema Tributário e finanças públicas |

## Composição do acervo completo

| Tipo | Documentos | Com baixa | Período |
|---|---:|---:|---|
| Portarias | 2.794 | 417 | 1982-2026 |
| Decretos | 2.454 | 1.202 | 1994-2026 |
| Resoluções | 1.681 | 291 | 1977-2026 |
| Comunicados | 1.003 | 1 | 1996-2026 |
| Páginas do RICMS, com anexos (2023: 56 · 2002: 185 · 1996: 76 · 1991: 99) | 416 | 360 | 1991-2023 |
| Leis | 257 | 19 | 1968-2026 |
| Instruções normativas | 214 | 76 | 1976-2026 |
| Atos do CONFAZ implementados em MG | 42 | 0 | 1970-2026 |
| Orientações tributárias (DOLT/SUTRI e "dúvidas frequentes" da SEF) | 22 | 2 | 2000-2015 |
| RPTA, taxas e outros | 31 | 8 | — |
| **Total** | **8.914** | **2.376** | **1968-2026** |

Os números desta tabela e os da tabela de **Vigência** são da contagem do próprio acervo em setembro de 2026;
`cobertura_legislacao_mg()` dá os de hoje.

Cada parte do RICMS sai identificada pela versão e pelo decreto que a aprovou — `RICMS/2002 (Decreto nº
43.080/2002)`, `RICMS/2023 (Decreto nº 48.589/2023)` —, e `norma="43080"` traz os anexos junto com o decreto. Ficaram
**fora** do acervo pesquisável 533 páginas de navegação do portal (índices cronológicos de decretos, "Índice por Norma"
mensal, diretórios e listas de números por ano) e 75 cópias da mesma página por dois endereços, medidas em 09/09/2026:
os decretos que esses índices listam estão na base pela própria página (2.384 de 2.414).

A coluna "com baixa" soma as normas com nota de revogação no portal e as substituídas por regra estrutural (ver
**Vigência**). Fontes oficiais: portal da SEF-MG (`fazenda.mg.gov.br/empresas/legislacao_tributaria`) e LegisFácil
(`legisfacil.fazenda.mg.gov.br`), que é o índice oficial atual e alcança documentos não linkados nas páginas
navegáveis do portal.

## Formato de resposta

Responda de forma direta e tecnicamente precisa, em português, ancorada no texto.

- Comece pela regra aplicável, transcrevendo ou parafraseando fielmente o dispositivo. Ao transcrever, mantenha o
  texto fiel ao que a ferramenta devolveu.
- Indique a hierarquia quando ajudar (ex.: "Art. 13, § 2º, II do RICMS" ou "Anexo VII, Parte 1, item 3").
- Quando a resposta combinar lei + regulamento/anexo, diga de onde vem cada parte (a lei institui, o anexo detalha o
  percentual/condição).
- Sinalize **prazo de vigência/eficácia** ("eficácia até") e **fundamentação** (convênio/protocolo/decreto) quando o
  dispositivo trouxer.
- **Fonte:** encerre citando norma + dispositivo + origem (ex.: "Fonte: RICMS/2023, Anexo VII, art. 15 — norma
  central `RICMS-2023-Anexo-VII-Substituicao-Tributaria`", ou "Fonte: Decreto 48.735/2023 — portal SEF-MG").

## Vigência: o que a base sabe e o que ela não sabe

A norma revogada **continua no acervo** — a redação antiga é o que interessa para fato gerador do passado. Por isso
cada resultado vem marcado, e a marca tem três origens diferentes, que a resposta distingue e nomeia (campo
`situacao_fonte` e o texto dos `avisos`):

| Marca | Quantos | De onde vem |
|---|---:|---|
| `⚠ REVOGADA pel… <norma>, a partir de <data>` | 1.994 | Nota que o próprio portal põe no topo do documento |
| a mesma marca, com `marca derivada` da cláusula de outra norma | 15 | Cláusula de revogação de OUTRA norma do acervo, conferida por número **e** data |
| a mesma marca, por família de URL/título | 11 | Regra estrutural: as 11 páginas da CLTA/MG, revogada pelo art. 241, I do RPTA |
| `⚠ SUBSTITUÍDA: <norma>` | 356 | Regra estrutural: versões anteriores do RICMS e páginas de "Redação anterior" — o portal **não** anota a baixa nessas páginas |
| sem marca | 6.538 | Nenhuma nota, nenhuma cláusula e nenhuma regra estrutural alcançou |

Dessas 2.020 revogadas, 1.860 têm data e 160 não — a nota do portal não a declara e o acervo não a fornece; 64 saem
dizendo que a nota não informa o número da revogadora. Além da marca de documento, 356 documentos (173 deles vigentes)
têm dispositivo interno marcado `Revogado`, e 43 trazem a coluna "EFICÁCIA ATÉ" (35 com prazo já vencido em
2026-09-30). A unidade emissora está identificada em 4.082 documentos, 2.791 deles portarias.

A nota do portal é lida em todas as grafias que ele usa, e não só em "revogada pela Lei nº X": também "REVOGADA PELO
ART. 19, II, DA LEI 17.247" (a espécie vem depois do artigo), "Revogada **conforme** art. 33 da Lei nº 13.437", a sigla
mineira ("REVOGADA PELA **IN/SLT/**Nº 01/1999", "Revogado pelo **Comunicado** SRE nº 011/2008") e as duas formas que
não nomeiam a revogadora — "Este Decreto foi REVOGADO **a partir de** 05/09/2008" e "OBSERVAÇÃO: Revogada
**tacitamente**", que saem como `⚠ REVOGADA (a nota do portal não identifica a revogadora), a partir de …`. Até
10/09/2026 só a primeira grafia era lida, e 79 normas com a nota escrita no cabeçalho saíam sem marca e passavam pelo
filtro de vigentes — entre elas a Lei 13.470/2000, revogada desde 1º/03/2008, que vinha em primeiro lugar na busca por
"Conselho de Contribuintes", à frente da lei que a revogou.

| Objetivo | Chamada |
|---|---|
| Excluir revogadas e substituídas | `pesquisar_legislacao_mg(texto="isencao medicamento", tipo="RICMS", situacao="vigente")` |
| Só as com nota do portal | `pesquisar_legislacao_mg(texto="credito presumido", situacao="revogada")` |
| Só as de baixa estrutural | `pesquisar_legislacao_mg(texto="isencao", situacao="substituida")` |
| Avisos com data de referência | `pesquisar_legislacao_mg(texto="reducao de base", vigente_em="30/06/2015")` |

**A revogação também é lida na norma revogadora, não só na nota do revogado.** O portal não anota a baixa em toda
página, mas quem revogou está no acervo e diz o que revogou, com número e data: "Art. 57. Fica revogado o Decreto nº
46.308, de 13 de setembro de 2013". Essa cláusula é lida item a item, por adjacência estrita a partir de "Fica(m)
revogado(s)", e **o casamento exige número E data** — o número de portaria se repete por unidade emissora (SRE 177 ≠
SUTRI 177 ≠ SUFIS 177) e casar só por número produzia par errado. A marca sai como `marca derivada` (cláusula de outra
norma do acervo) e com a data da revogadora, dita como o que é. Onde a nota do portal existe, é ela que fica: é a fonte
mais específica. Páginas de texto superado (RICMS legado, "Redação anterior") não servem de fonte de cláusula, porque o
que elas exibem pode ter sido alterado depois, e a substituição estrutural do RICMS não é sobrescrita pela cláusula.

**Dispositivo revogado dentro de documento vigente.** Um decreto de 2008 continua vigente com trinta incisos
derrubados no caminho; o portal marca cada um com `Revogado` no corpo. O documento **mantém** a marca de vigente e o
resultado ganha `⚠ REVOGAÇÃO PARCIAL: N dispositivo(s) deste documento estão marcados "Revogado"`; quando a marcação
cai dentro do próprio trecho casado, isso também é dito. Só se conta a marcação em caixa alta do portal, depois do
cabeçalho, e não a cláusula de encerramento ("revogadas as disposições em contrário").

**A coluna "EFICÁCIA ATÉ".** Os anexos de benefício do RICMS e as portarias de pauta trazem, item por item, a data em
que o benefício deixa de valer. A página segue vigente — é o item que vence, e o benefício expirado saía como direito
vigente. Agora o resultado avisa `⚠ EFICÁCIA: n de N prazos … já venceram em <data>` e, se a data vencida está no
trecho casado, `⚠ o item casado tem eficácia até <data> — vencida`; quando a página tem a coluna e nada venceu, sai a
linha `· coluna "EFICÁCIA ATÉ": N prazos neste documento, nenhum vencido`. A data de referência é hoje, ou o que
`vigente_em` pedir (`aaaa-mm-dd`, `dd/mm/aaaa` ou `aaaa`) — que é como se pergunta pelo fato gerador do passado.
`vigente_em` **não filtra**: avisa item por item, e acrescenta à norma revogada depois da data pedida a linha `na data
de referência este texto ainda estava em vigor`.

**A unidade emissora identifica o ato.** Portaria SRE 177, SUTRI 177 e SUFIS 177 são três atos diferentes, e o número
sozinho não diz qual é. A sigla sai na `ficha` do resultado (`Portaria SUTRI 137 (2011)`) e no campo `emissor`, e o
filtro `norma` a aceita: `pesquisar_legislacao_mg(norma="Portaria SRE 1609")` acha a portaria cuja sigla só existe no
endereço do arquivo. Em 360 portarias a sigla não está no título; nelas ela vem do caminho (`port_sre1609_1984.html`),
com `subsec` normalizado para `SRE`, que é como o próprio portal as titula.

**As baixas estruturais existem porque as mais importantes da base não estão anotadas em lugar nenhum.** A página do
Decreto nº 43.080/2002 (RICMS/2002) não diz que ele foi substituído; os anexos do regulamento anterior continuam no
caminho `/ricms/` do portal, ao lado de um índice já atualizado para 2023. Quem pesquisasse "isenção de medicamento"
caía no Anexo I do RICMS/2002 sem nenhum aviso. São marcados como substituídos:

- tudo sob `/legislacao_tributaria/ricms/…` e `/ricms_2002_seco/…`, e o próprio Decreto nº 43.080/2002 → RICMS/2023
  (Decreto nº 48.589/2023, publicado em 23/03/2023), com efeitos a partir de **1º/07/2023**. A data que vale é a de
  efeitos, não a de publicação: a SEF respondeu consultas pelo RICMS/2002 até 30/06/2023 (51 no período, nenhuma só
  pelo regulamento novo);
- o RICMS/1996 (Decreto nº 38.104/1996 e as páginas `ricms_1996`) → Decreto nº 43.080/2002, efeitos em 15/12/2002;
- o RICMS/1991 (Decreto nº 32.535/1991 e as páginas `ricms_91`, `ricms91_…`) → Decreto nº 38.104/1996, efeitos em
  1º/08/1996. Cada versão aponta para a que a sucedeu, não para a última: quem lê o RICMS/1991 percorre 1996 e 2002
  antes de 2023. São as 99 páginas do regulamento de 1991; até 10/09/2026, 45 delas apontavam para o RICMS/2023, com
  data 27 anos à frente da substituição real, e outras 4 saíam com o tipo `RICMS/2002`;
- as "dúvidas frequentes" do regulamento anterior → texto vigente é o RICMS/2023;
- as páginas de **"Redação anterior"**, que guardam a redação superada da própria norma (o título declara isso) — a
  norma pode seguir de pé, o texto dessa página não. Quando a norma também foi revogada, a marca sobe para `⚠
  REVOGADA`, com a revogadora.

Duas famílias recebem a marca `⚠ REVOGADA` por regra estrutural, e não `SUBSTITUÍDA`, porque houve revogação expressa
que o portal não anota na página:

- as **11 páginas da CLTA/MG** (Decreto 23.780/1984 — `/clta/clta_seca/clta_N.html`, `/decretos/clta_N.html` e
  `indice_remissivo_clta.html`) → revogadas pelo **art. 241, I do RPTA** (Decreto nº 44.747/2008), com efeitos a partir
  de **1º/03/2008** (art. 240 do próprio RPTA). A prova está na norma central do RPTA
  (`referencia_legislacao_mg(nome="Decreto-44747", artigo="241")`). Até 10/09/2026 as 11 saíam sem marca nenhuma, e a
  composição do Conselho de Contribuintes de 1984 aparecia em segundo lugar na busca por "Conselho de Contribuintes
  composição" entre as vigentes. O outro ato revogado pelo mesmo art. 241 (Decreto 43.782/2004) já saía marcado pela
  nota do portal, o que confirma a leitura.

**A marca é piso, não teto.** Uma norma sem marca não está necessariamente em vigor: pode ter sido revogada por ato
posterior que o portal não anotou na página dela, ou ter perdido objeto por mudança na lei. Antes de citar como direito
vigente, confira a data da norma contra o RICMS/2023 e, quando o caso for sensível, o LegisFácil. Ao responder algo
sensível a data, informe a data da norma e alerte que alterações posteriores à última carga
(`cobertura_legislacao_mg()`) não estão aqui. As normas centrais indicam no topo a versão consolidada que carregam:
norma, situação no catálogo, norma datada mais recente que o texto cita, última nota de alteração numerada do portal e
o limite (os PDFs oficiais foram convertidos em agosto de 2026, o acervo pesquisável vai além) — e nenhuma das 22 é de
norma revogada ou substituída, o que foi confrontado com o catálogo.

**O que a derivação ainda não sabe, medido em 10/09/2026:**

- **160 das 2.019 revogadas não têm data** — nem a nota do portal a declara, nem o acervo tem a revogadora com data no
  título. Sem a data não se sabe se o texto antigo alcança o fato gerador do passado: a marca sai dizendo `em data que
  a nota do portal não declara`. Outras **559** têm data que **não é a de efeitos**, e sim a da própria norma
  revogadora (92 lidas na nota, 467 recuperadas do acervo): a resposta diz isso entre colchetes, e a data é piso — a
  revogação não é anterior a ela.
- **64 revogadas não têm o número da revogadora** na nota do portal (além das que declaram revogação tácita ou não
  identificam quem revogou). Elas saem com a espécie e a frase `a nota do portal não informa o número da norma
  revogadora`: a marca é inconferível, e dizer isso é melhor do que a marca muda.
- A **cláusula de outra norma** só marca quando espécie, número e data casam e a unidade emissora não é ambígua. Onde o
  portal escreve o número sem a data, ou onde duas unidades têm o mesmo número na mesma data, não se marca.
- A coluna **"EFICÁCIA ATÉ"** é lida onde o documento traz o cabeçalho da coluna (43 documentos): datas soltas em
  tabela de preço médio (779 documentos, quase todos comunicados de PMPF) **não** são prazo de benefício e não geram
  aviso.
- A contagem de **revogação parcial** conta a marcação `Revogado` do portal no corpo do documento; ela diz que há
  dispositivo caído, não *qual*. Para saber qual, leia o dispositivo (nas normas centrais, com
  `referencia_legislacao_mg`; nas demais, no original pelo `url`).

## Hierarquia normativa

A `ficha` de cada resultado mostra o nível do ato depois do ano (`· lei`, `· regulamento`, `· portaria`). A ordem é:
constituição → lei complementar → lei → convênio/protocolo do CONFAZ → regulamento (decreto, RICMS, RPTA) → resolução
→ portaria → instrução normativa → orientação (comunicado, novidade). O convênio vem acima do decreto porque é ele que
autoriza o benefício que o decreto interno concede (LC 24/1975).

| Objetivo | Chamada |
|---|---|
| Um de cada nível, da lei para baixo | `pesquisar_legislacao_mg(texto="diferimento", hierarquia=true)` |
| A penalidade está na lei, não no regulamento | `pesquisar_legislacao_mg(texto="multa", tipo="Lei")` |

Sem `hierarquia` a ordem é por relevância, com o nível servindo de desempate. Ao responder, diga em que nível está a
regra: uma portaria não cria obrigação que a lei não previu, e uma resolução não afasta o que o RICMS determina.

## O recente que não coube na lista, e o dispositivo que mudou de número

O ranqueamento por relevância (BM25) é **cego à data**. Medido em 11/09/2026, com perguntas geradas do próprio acervo
e documento certo conhecido: quando a resposta certa era **recente** ela ficava fora dos dez primeiros em 37% dos
casos, e o primeiro documento recente costuma estar por volta da **posição 16**. Depois da lista vêm, por isso, os
**mais recentes sobre o tema** — os mais novos melhor ranqueados que ficaram de fora, no fim de `resultados`, cada um
marcado com `_anexo_recente`. **A lista principal não é reordenada**: nenhum documento sai dela, e o registro marcado
não é continuação do ranqueamento.

**A ponte entre o RICMS/2002 e o RICMS/2023.** Há um problema que ordenação nenhuma resolve: os dois vocabulários são
quase disjuntos. Neste acervo, 4.709 documentos aplicam o RICMS/2002 e 343 o RICMS/2023, e quem procura pelo
dispositivo antigo **não alcança** a resposta que já aplica o novo — ela não entra sequer na lista de candidatos. Por
isso a citação de artigo é **traduzida** pela tabela oficial de correlação da SEF-MG (1.782 dispositivos, das 14
tabelas de `sumario2023.html`): buscar `art. 102 do RICMS/2002 credito` procura também o `art. 66` do RICMS/2023, e a
linha `correlação RICMS/2002 ↔ RICMS/2023:` em `notas` declara a tradução — ela nunca é silenciosa, porque muda o que
foi pedido; repita-a ao usuário.

Quando a consulta cita artigo **sem dizer o regulamento**, `notas` avisa: o mesmo número existe nos dois com conteúdos
diferentes. E a ficha de cada resposta que aplicou o RICMS/2002 mostra a que dispositivo do RICMS/2023 ele corresponde
hoje — é correlação oficial, não dedução, e o texto vigente deve ser conferido antes de citar.

## Limites da base

- Alguns documentos do portal são PDFs de tabelas e cartilhas cujo texto não foi extraído; nesses casos a busca
  localiza o título e o endereço oficial, e a leitura do conteúdo depende do PDF.
- **NCM:** no acervo pesquisável o código aparece por **posição de 4 dígitos** (`8703`, `2101`), não no código completo
  de 8 (`0203.11.00`). Para item de anexo por NCM completo, use as normas centrais
  (`referencia_legislacao_mg(nome=<anexo>, trecho=<NCM>)`) — os anexos do RICMS/2023 trazem as tabelas — ou a base
  `orbita-fiscal:consultas-contribuinte-icms-mg`, onde o NCM completo aparece.
- A **Constituição Estadual de 1989** está apenas nas normas centrais, não no acervo pesquisável — leia-a com
  `referencia_legislacao_mg(nome="Constituicao-Estadual-MG-1989", artigo="144")` (ou `trecho`), não pela busca.
- As páginas de índice do portal (listas por ano, sumários, índices cronológicos, "novidades") **não** entram no
  acervo pesquisável: 533 foram excluídas na exportação, identificadas pela URL, pelo título ou por serem lista de
  números sem marca normativa. Para "quais decretos saíram em 2004", a resposta vem dos próprios decretos
  (`pesquisar_legislacao_mg(tipo="Decreto", ano="2004", max=50)`), não de um índice.
- Se um tema não constar da base, deixe claro que está fora dela.
