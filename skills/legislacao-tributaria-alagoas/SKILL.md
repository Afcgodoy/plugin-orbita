---
name: legislacao-tributaria-alagoas
description: >-
  legislação tributária de Alagoas, do portal da SEFAZ-AL, em duas camadas: (1) as normas centrais consolidadas — Lei
  5.900/1996 (ICMS), RICMS/AL e 36 Anexos, Decreto 90.309/2023 (ST e MVA), ITCD (Lei 5.077/1989, Decreto 10.306/2011),
  IPVA, PAT (Lei 6.771/2006, RPAT), FECOEP, PRODESIN, atacadista e Constituição —, um ARTIGO por resultado, com o texto
  em vigor e as notas de alteração, e o texto inteiro por artigo ou trecho; (2) 5.783 atos (decretos, leis, IN,
  portarias, comunicados) de 1967 a 2026, com texto integral. Use SEMPRE que perguntarem sobre ICMS, ITCD ou IPVA de
  Alagoas, a redação de um artigo, alíquota, base de cálculo, isenção, crédito presumido, ST e MVA, antecipação, FECOEP,
  PRODESIN, prazo de impugnação ou de recurso ao TATE, multa ou processo administrativo tributário em AL, ou citarem
  norma alagoana pelo número. Responda A PARTIR DESTA BASE, citando norma e dispositivo.
---

# Legislação tributária de Alagoas

Base com o **texto da legislação tributária de Alagoas**: 9.049 registros — 3.266 dispositivos das normas centrais
consolidadas e 5.783 atos do acervo da SEFAZ-AL —, atualizada toda semana no servidor do Orbita. Responda perguntas
sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória
nem de pesquisa na web.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_al`, `obter_al` e `cobertura_al`, sempre com
`base="legisal"`, e `referencia_legislacao_al` para as normas consolidadas inteiras). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

A fonte é o portal **GCS da SEFAZ-AL** (gcs2.sefaz.al.gov.br), coletado inteiro; cada ficha traz o link do documento
no portal (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais consolidadas | Lei 5.900/1996, RICMS/AL e Anexos, Decreto 90.309/2023 (ST), ITCD (Lei 5.077/1989 e Decreto 10.306/2011), IPVA, PAT (Lei 6.771/2006 e RPAT), FECOEP, PRODESIN (Lei 5.671/1995 e Decreto 38.394/2000), atacadista (Decreto 20.747/2012), Constituição — um artigo por resultado na busca; o texto inteiro em `referencia_legislacao_al` | `pesquisar_al` (com `tipo="dispositivo"`) e `referencia_legislacao_al` (`artigo`, `trecho`) | A pergunta é sobre a regra em vigor: a redação de um artigo, uma alíquota, um benefício do Anexo |
| Atos do acervo | Decreto (1.879), Instrução Normativa (1.841), Portaria (1.400), Comunicado (341), Lei (278), Boletim Tributário (40), Anexo do RICMS (3), Sumário do RICMS (1) | `pesquisar_al` (com `tipo="ato"`, `especie`, `numero`) e `obter_al` | A pergunta pede um decreto, IN, portaria ou comunicado específico, ou o ato que alterou a norma |

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_al(base="legisal", texto="credito presumido")` |
| Só os artigos do RICMS/AL consolidado | `pesquisar_al(base="legisal", texto="antecipado", tipo="dispositivo", norma="RICMS")` |
| Os artigos de uma lei consolidada | `pesquisar_al(base="legisal", texto="impugnacao prazo", tipo="dispositivo", norma="6.771")` |
| Uma espécie num período | `pesquisar_al(base="legisal", texto='"substituicao tributaria"', especie="Instrução Normativa", ano="2024-2026")` |
| Um ato isolado pelo número | `pesquisar_al(base="legisal", tipo="ato", especie="Decreto", numero="4096")` |
| Um ato pelo identificador | `obter_al(base="legisal", documento="Lei 6.474/2004")` |
| Os atos mais novos sobre o tema | `pesquisar_al(base="legisal", texto="prodesin", tipo="ato", ordem="recente", max=20)` |
| O que a base cobre (números atuais) | `cobertura_al(base="legisal")` |
| A lista das normas consolidadas | `referencia_legislacao_al()` |
| Um artigo, com as notas de alteração | `referencia_legislacao_al(nome="Lei-5900-1996-ICMS", artigo="17")` |
| As passagens com um termo | `referencia_legislacao_al(nome="RICMS-AL-Decreto-35245-1991", trecho="energia eletrica")` |
| Um artigo de anexo do decreto de ST | `referencia_legislacao_al(nome="Decreto-90309-2023", artigo="Anexo XII, art. 5")` |
| Com a redação superada, rotulada | `referencia_legislacao_al(nome="Lei-5900-1996-ICMS", artigo="7", historico=true)` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos
(e a busca não tem frase entre aspas, número nem `ordem`), a busca recua sozinha para a **ampla**: passam a valer os
documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram com todas vêm **primeiro** e
o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos
casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato.
Quando o recuo não entra, o campo `explicacao` diz por quê. `estrito=true` desliga o recuo (para conferir se um termo
existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais
novo sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os
documentos mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como
complemento). A `cauda` lista só os títulos dos resultados seguintes: para ver um deles, aumente `max` (padrão 10, até
500) ou chame `obter_al` com o identificador. `sem=["palavra"]` exclui os documentos que a têm.

Cada resultado traz o título, a ementa (no artigo consolidado, o começo dele), o texto inteiro (campo `texto`), os
`avisos` e o link. `obter_al` traz um documento pelo identificador **exato** que a busca devolve (com a sigla e o órgão
como a ficha escreve); na dúvida, procure com `numero`. Documentos de texto idêntico (o original e o compilado do mesmo
ato) saem agrupados, e o campo `agrupamento` diz quantos.

Filtros desta base: `especie` (Decreto, Lei, Instrução Normativa, Portaria, Comunicado, Boletim Tributário, Anexo do
RICMS...), `tipo` (`ato` ou `dispositivo`), `norma` (trecho do nome da norma consolidada: `RICMS`, `5.900`, `IPVA`,
`Anexo III`, `6.771`) e `numero` (o número do ato, valor inteiro: `numero="4096"`; sem o ponto). Todos menos o número
aceitam trecho. Pelo número, use `tipo="ato"` para o ato isolado — sem ele, `numero="90309"` traz também os artigos da
norma consolidada. A norma consolidada não tem ficha de ato: `obter_al(base="legisal", documento="Lei 6.771/2006")` e
`tipo="ato", numero="6771"` não acham; use `tipo="dispositivo", norma="6.771"` ou
`referencia_legislacao_al(nome="Lei-6771")`. Não há filtro por situação (revogado, alterado): a marca vem nos `avisos`
de cada ficha. `ano` recorta pela data do ato (`"2025"` ou `"2020-2026"`); nos dispositivos, a data é a da norma (não a
da alteração), e a ficha traz também `consolidado_em`, a data da última alteração da consolidação no portal — por isso o
campo `mais_recente` ("↻ a mais recente") não diz nada sobre artigos: para saber desde quando vale a redação, leia as
notas de alteração.

## O texto em vigor e a redação superada

No portal, as normas consolidadas mantêm a **redação anterior em vermelho** (às vezes riscada), seguida da redação
nova e da nota que diz o ato alterador ("*Nova redação dada ao inciso IV do art. 6º pela Lei n.º 6.973/08. Efeitos a
partir de 08/08/08."). Esta base separa os dois:

- a busca e `referencia_legislacao_al` mostram o **texto em vigor**: sem o vermelho, com as notas de alteração (que
  dizem desde quando a redação vale);
- `referencia_legislacao_al(..., historico=true)` mostra o texto inteiro com a redação superada entre
  `[REDAÇÃO SUPERADA: ...]` — é o caminho para saber a regra numa data passada (fato gerador antigo, auto de infração
  de anos atrás).

O campo `alterado_por` de cada artigo lista os atos citados nas notas dele, e `consolidado_em` é a data da última
alteração da consolidação no portal. **Confira a data**: o portal consolida com atraso, e o ato publicado depois
dessa data (busque-o na camada de atos, `ordem="recente"`) pode ter mudado o artigo.

## As normas consolidadas

A data de consolidação atual vem em cada resposta de `referencia_legislacao_al` (`consolidado_em`); a tabela abaixo é
um retrato.

| Nome (para `referencia_legislacao_al`) | Norma | Consolidada em | Caracteres |
|---|---|---|---|
| `Constituicao-Estadual-AL-1989` | Constituição do Estado de Alagoas | — | 295.002 |
| `Decreto-10306-2011-Regulamento-ITCD` | Decreto 10.306/2011 (RITCD) | 05/08/2024 | 38.295 |
| `Decreto-20747-2012-Atacadista` | Decreto 20.747/2012 (atacadista) | 15/05/2026 | 65.046 |
| `Decreto-25370-2013-RPAT-Processo-Administrativo` | Decreto 25.370/2013 (RPAT) | 27/05/2026 | 219.462 |
| `Decreto-38394-2000-Regulamento-PRODESIN` | Decreto 38.394/2000 (PRODESIN) | 07/11/2025 | 93.879 |
| `Decreto-90309-2023-Substituicao-Tributaria` | Decreto 90.309/2023 (ST) | — | 423.896 |
| `Lei-5077-1989-Codigo-Tributario-ITCD` | Lei 5.077/1989 (Código Tributário) | 26/03/2025 | 24.397 |
| `Lei-5671-1995-PRODESIN` | Lei 5.671/1995 (PRODESIN) | 07/11/2025 | 19.049 |
| `Lei-5900-1996-ICMS` | Lei 5.900/1996 (ICMS) | 15/05/2026 | 203.685 |
| `Lei-6555-2004-IPVA` | Lei 6.555/2004 (IPVA) | 24/04/2026 | 57.655 |
| `Lei-6558-2004-FECOEP` | Lei 6.558/2004 (FECOEP) | 14/01/2025 | 15.530 |
| `Lei-6771-2006-PAT-Processo-Administrativo-Tributario` | Lei 6.771/2006 (PAT) | 10/06/2025 | 93.516 |
| `RICMS-AL-Anexo-I-DAS-ISENCOES` | RICMS/AL, Anexo I | 01/07/2026 | 266.680 |
| `RICMS-AL-Anexo-II-DAS-REDUCOES-DA-BASE-DE-CALCULO` | RICMS/AL, Anexo II | 24/04/2026 | 109.420 |
| `RICMS-AL-Anexo-III-DO-CREDITO-PRESUMIDO` | RICMS/AL, Anexo III | 24/04/2026 | 54.829 |
| `RICMS-AL-Anexo-IV` | RICMS/AL, Anexo IV | 19/04/2024 | 180.589 |
| `RICMS-AL-Anexo-IX-CODIGO-DE-ATIVIDADES-ECONOMICAS` | RICMS/AL, Anexo IX | 15/03/2024 | 56 |
| `RICMS-AL-Anexo-VI-DOS-DOCUMENTOS-E-LIVROS-FISCAIS` | RICMS/AL, Anexo VI | 06/06/2013 | 5.058 |
| `RICMS-AL-Anexo-VII-DOS-PERCENTUAIS-DE-VALOR-ACRESCIDO` | RICMS/AL, Anexo VII | 06/06/2013 | 648 |
| `RICMS-AL-Anexo-VIII-CODIGO-FISCAL-DE-OPERACOES-E-PRESTACOES-CFOP` | RICMS/AL, Anexo VIII | 07/08/2020 | 206.884 |
| `RICMS-AL-Anexo-V-LISTA-DE-SERVICOS` | RICMS/AL, Anexo V | 15/03/2024 | 11.570 |
| `RICMS-AL-Anexo-X-DOS-DEMAIS-DOCUMENTOS-E-GUIAS-DE-INFORMACOES` | RICMS/AL, Anexo X | 15/03/2024 | 493 |
| `RICMS-AL-Anexo-XI-DOS-DOCUMENTOS-RELATIVOS-AO-TRANSPORTE-DE-CANA-DE-` | RICMS/AL, Anexo XI | 19/04/2024 | 2.577 |
| `RICMS-AL-Anexo-XIII` | RICMS/AL, Anexo XIII | 15/03/2024 | 109 |
| `RICMS-AL-Anexo-XII-MERCADORIAS-SUJEITAS-AO-PAGAMENTO-ANTECIPADO-DO-IM` | RICMS/AL, Anexo XII | 06/06/2013 | 85 |
| `RICMS-AL-Anexo-XIV-RELACAO-DAS-RECEITAS-ESTADUAIS` | RICMS/AL, Anexo XIV | 15/03/2024 | 5.943 |
| `RICMS-AL-Anexo-XVI-A-DO-CODIGO-DE-REGIME-TRIBUTARIO-CRT-Ajuste-SINIEF-1` | RICMS/AL, Anexo XVI-A | 13/11/2019 | 1.492 |
| `RICMS-AL-Anexo-XVI-CODIGO-DE-SITUACAO-TRIBUTARIA-CST` | RICMS/AL, Anexo XVI | 19/04/2024 | 14.129 |
| `RICMS-AL-Anexo-XVIII-MANUAL-DE-ORIENTACAO-PROCESSAMENTO-DE-DADOS-ART-32` | RICMS/AL, Anexo XVIII | 06/06/2013 | 82 |
| `RICMS-AL-Anexo-XVII-IMPORTACAO-DE-MERCADORIAS-OU-BENS` | RICMS/AL, Anexo XVII | 19/04/2024 | 3.481 |
| `RICMS-AL-Anexo-XV-MANUAL-DE-ORIENTACAO-PROCESSAMENTO-DE-DADOS-ART-32` | RICMS/AL, Anexo XV | 06/06/2013 | 79 |
| `RICMS-AL-Anexo-XXIII-RELACAO-DE-EQUIPAMENTOS-E-INSUMOS-ISENTOS-DO-ICMS-` | RICMS/AL, Anexo XXIII | 17/01/2014 | 149 |
| `RICMS-AL-Anexo-XXII-TERMO-DE-ACORDO-DE-PARCELAMENTO-DE-DEBITOS-FISCAIS` | RICMS/AL, Anexo XXII | 06/06/2013 | 3.064 |
| `RICMS-AL-Anexo-XXI-TERMO-DE-ACORDO-DE-PARCELAMENTO-DE-DEBITOS-FISCAIS` | RICMS/AL, Anexo XXI | 06/06/2013 | 3.033 |
| `RICMS-AL-Anexo-XXIV-Das-Margens-de-Valores-Agregados-MVA-Para-Operacoe` | RICMS/AL, Anexo XXIV | 19/04/2024 | 317 |
| `RICMS-AL-Anexo-XXIX-Da-Substituicao-Tributaria-nas-Operacoes-com-Pneum` | RICMS/AL, Anexo XXIX | 31/07/2023 | 300 |
| `RICMS-AL-Anexo-XXV-Das-Operacoes-com-Combustiveis-e-Lubrificantes-Der` | RICMS/AL, Anexo XXV | 19/04/2024 | 298 |
| `RICMS-AL-Anexo-XXVI-Da-Substituicao-Tributaria-nas-Operacopes-com-Auto` | RICMS/AL, Anexo XXVI | 19/04/2024 | 255 |
| `RICMS-AL-Anexo-XXVII-Da-Substituicao-Tributaria-nas-Operacoes-com-Mater` | RICMS/AL, Anexo XXVII | 19/04/2024 | 272 |
| `RICMS-AL-Anexo-XXVIII-Da-Substituicao-Tributaria-nas-Operacoes-com-Supor` | RICMS/AL, Anexo XXVIII | 19/04/2024 | 245 |
| `RICMS-AL-Anexo-XXX-DA-SUBSTITUICAO-TRIBUTARIA-NAS-OPERACOES-COM-MATER` | RICMS/AL, Anexo XXX | 31/07/2023 | 303 |
| `RICMS-AL-Anexo-XXXI-DA-SUBSTITUICAO-TRIBUTARIA-NAS-OPERACOES-COM-COSME` | RICMS/AL, Anexo XXXI | 31/07/2023 | 313 |
| `RICMS-AL-Anexo-XXXII-DA-SUBSTITUICAO-TRIBUTARIA-NAS-OPERACOES-COM-LEITE` | RICMS/AL, Anexo XXXII | 29/06/2016 | 108 |
| `RICMS-AL-Anexo-XXXIII-DA-SUBSTITUICAO-TRIBUTARIA-NAS-OPERACOES-COM-PRODU` | RICMS/AL, Anexo XXXIII | — | 276 |
| `RICMS-AL-Anexo-XXXIV-DA-SUBSTITUICAO-TRIBUTARIA-NAS-OPERACOES-COM-FERRA` | RICMS/AL, Anexo XXXIV | — | 263 |
| `RICMS-AL-Anexo-XXXV-DA-SUBSTITUICAO-TRIBUTARIA-NAS-OPERACOES-COM-PRODU` | RICMS/AL, Anexo XXXV | 31/07/2023 | 270 |
| `RICMS-AL-Anexo-XXXVI-DA-ANTECIPACAO-DO-RECOLHIMENTO-COM-ENCERRAMENTO-DE` | RICMS/AL, Anexo XXXVI | 31/07/2023 | 295 |
| `RICMS-AL-Anexo-XXXVII-DA-SUBSTITUICAO-TRIBUTARIA-NAS-OPERACOES-COM-TRIGO` | RICMS/AL, Anexo XXXVII | 31/07/2023 | 316 |
| `RICMS-AL-Decreto-35245-1991` | RICMS/AL (Decreto 35.245/1991) | 15/05/2026 | 1.125.160 |

Parte do nome serve (`nome="RICMS-AL-Anexo-I-"`, `nome="Constituicao"`). `artigo` aceita `"17"`, `"17-A"`,
`"art. 2º"` e, num decreto com anexos de artigos próprios (o 90.309/2023), `"Anexo XII, art. 5"` — o número sozinho
(`artigo="22"`) traz o artigo do corpo e os de mesmo número dos anexos, cada um com a parte (`[Anexo XII]`); na
Constituição, o do ADCT vem junto, e `artigo="ADCT, art. 13"` traz só ele. Artigo revogado não está no texto em
vigor: a resposta avisa (campo `aviso`) e `historico=true` o mostra. No `trecho`, a frase que não existe vira busca
pelas palavras (a resposta diz o `casamento`), com as passagens que têm todas primeiro; `max_trechos` (padrão 12) e
`contexto` (caracteres ao redor, padrão 700) ajustam o tamanho. Sem `artigo` nem `trecho`, vem o texto inteiro — que é
grande: prefira um dos dois. Os Anexos do RICMS não têm artigos: na busca, os Anexos I a III (isenções, reduções de base
de cálculo, crédito presumido) vêm **um item por resultado** (`RICMS/AL, Anexo I, Parte I, item 35` — é assim que se
cita), e os demais anexos tabulares (CFOP, MVA, listas de mercadorias por NCM), em blocos; em
`referencia_legislacao_al`, use `trecho` com o item, a mercadoria ou o NCM. Vários anexos antigos do RICMS foram
revogados (os de substituição tributária e MVA, pelo Decreto 90.309/2023, a partir de 01/08/2023): vêm marcados
**REVOGADO**, com o texto em vigor reduzido à nota de revogação; o texto antigo (para fato gerador anterior) vem com
`referencia_legislacao_al(nome="<anexo>", historico=true)`.

## Hierarquia

- **Lei antes do regulamento.** A Lei 5.900/1996 institui o ICMS de Alagoas (fato gerador, base de cálculo, alíquotas,
  multas); o RICMS/AL (Decreto 35.245/1991, anterior à lei e mantido por ela) e os Anexos regulamentam; instruções
  normativas, portarias e comunicados da SEFAZ detalham. Cite a lei quando a regra estiver nela.
- **Confira a lei mesmo quando o regulamento responde.** O regulamento consolidado no portal às vezes está atrás da lei
  que o alterou, e a busca pode trazê-lo primeiro:
  - prazo de impugnação: o RPAT, art. 109, ainda distingue 15 dias (auto de até 400 UPFAL e IPVA) e 30 dias; a **Lei
    6.771/2006, art. 23**, dá 30 dias desde 01/01/2019 (Lei 8.076/2018), sem a distinção;
  - alíquota do ITCD: o RITCD (Decreto 10.306/2011), art. 24, ainda traz as alíquotas fixas; a **Lei 5.077/1989, art.
    168**, as progressivas desde 01/04/2025 (Lei 9.440/2024);
  - alíquotas do ICMS: o RICMS, art. 73, traz as antigas; as de hoje estão na **Lei 5.900/1996, art. 17**.
- **FECOEP.** Nas mercadorias e serviços do art. 2º da Lei 6.558/2004 (bebidas alcoólicas, cosméticos e perfumes,
  armas, fumo, embarcações de esporte, energia e comunicação em certas faixas...), a alíquota do ICMS tem o **adicional**
  de 1 ou 2 pontos destinado ao fundo: ao responder a carga, some-o (perfume: 25% + 2% = 27%) e cite o dispositivo da
  Lei 6.558. A lista do art. 2º muda (desde 2024 inclui os alimentos prejudiciais à saúde, com a relação de produtos
  em instrução normativa conjunta): leia o art. 2º inteiro (`referencia_legislacao_al(nome="Lei-6558", artigo="2")`).
  As fichas desses três artigos de regulamento trazem o aviso "regulamento defasado".
- **Benefício fiscal condicionado.** Desde 2026, PRODESIN, o regime do atacadista e outros benefícios dependem do
  depósito no FEFAL (Decreto 107.473/2026): ao responder sobre um benefício, procure o ato
  (`pesquisar_al(base="legisal", tipo="ato", numero="107473")`).
- **O ICMS antecipado** está na Lei 6.474/2004 (ato isolado, não consolidado:
  `obter_al(base="legisal", documento="Lei 6.474/2004")`) e nos arts. 591-A a 591-G do RICMS.
- **Convênio do CONFAZ** autoriza; o benefício só vale em Alagoas depois de internalizado (no RICMS/AL ou em decreto):
  procure aqui o ato que o internalizou.
- **O processo administrativo tributário** está na Lei 6.771/2006 (prazos, recursos, reexame) e no RPAT (Decreto
  25.370/2013, que a regulamenta): os dois vêm por artigo.

## Limites

- **O ato isolado é o texto como foi publicado.** Quando o portal marca a revogação (a nota "REVOGADO PELO ..." no alto
  ou o texto inteiro em vermelho), a ficha avisa **⚠ REVOGADO**; quando parte do texto está em vermelho, **⚠ ALTERADO**.
  Quando o portal não marca, nada avisa: antes de citar um ato antigo, procure o mesmo tema nas normas consolidadas e
  nos atos posteriores (`ordem="recente"`).
- **Artigo revogado dentro da norma consolidada** (o Decreto 90.309/2023, em PDF, mantém o texto do artigo revogado
  com a nota no fim): a ficha avisa **⚠ REVOGADO**. As tabelas de um capítulo (as MVAs do 90.309) vêm como
  dispositivo próprio (`Anexo XII, tabela (Capítulo I)`), separadas do artigo que as precede.
- **Compilado e original.** De algumas leis e decretos o portal publica também um "COMPILADO DOS ARTIGOS EM VIGOR":
  ele vem como `Lei 5.671/1995 (compilado)`, ao lado do original com as alterações marcadas.
- **Mesmo número, atos diferentes.** Há várias "IN 1/2024", de órgãos diferentes: o identificador traz o órgão depois
  do número, quando o texto diz quem assina — `IN 27/2024 (SEF)`, `IN 27/2024 (SURE)`; no ato conjunto, as pastas que
  assinam: `IN 1/2024 (conjunta SEF/Saúde)`, `IN 1/2024 (conjunta SEF/PGE/Governo)`. A frase `'"IN 27/2024"'` acha
  todas; a ficha avisa quando ainda coincidem — cite com o órgão e a data.
- **O texto em vigor é o que o portal não marca como superado** (o vermelho); a SEFAZ às vezes deixa de marcar, e a
  redação antiga e a nova aparecem juntas no mesmo artigo — leia as notas de alteração.
- **Decreto 90.309/2023 (ST)** e a Constituição vêm do PDF que o portal publica (com as MVAs atualizadas): as tabelas
  viram texto corrido, linha a linha, e o portal não informa a data da consolidação (a ficha diz quando o texto foi
  baixado).
- **Benefício individual** (PRODESIN, regime especial concedido a uma empresa) é publicado como decreto: está na
  camada de atos, com o nome da empresa na ementa.

## Skills vizinhas

- A interpretação da Fazenda: `orbita-fiscal:solucoes-consulta-sefaz-al`. Como o contencioso decidiu: `orbita-fiscal:acordaos-cte-al` (2ª
  instância) e `orbita-fiscal:decisoes-primeira-instancia-al` (1ª). Os convênios e protocolos que o RICMS/AL internaliza:
  `orbita-fiscal:legislacao-confaz`. A jurisprudência judicial: `orbita-fiscal:jurisprudencia-tjal` e `orbita-fiscal:jurisprudencia-trf5`.
