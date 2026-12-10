---
name: jurisprudencia-tit-sp
description: >-
  acórdãos do TIT-SP (Tribunal de Impostos e Taxas da SEFAZ-SP), o contencioso administrativo do ICMS, ITCMD e IPVA
  paulistas: 72.406 acórdãos publicados de 01/01/2009 a 28/09/2026, com ementa integral, tipo de recurso (ordinário,
  especial, de ofício, reforma, revisão), DRT, número do processo e do AIIM. Use SEMPRE que perguntarem como o TIT ou a
  Câmara Superior do TIT decidem um tema, pedirem acórdão ou precedente administrativo paulista, citarem AIIM, DRT,
  auto de infração da SEFAZ-SP, ou tratarem de ICMS-SP (crédito indevido, substituição tributária, ressarcimento,
  denúncia espontânea, multa, transferência de crédito, nota fiscal inidônea, arbitramento). Acione mesmo sem a
  palavra TIT: se a dúvida for sobre a jurisprudência administrativa fiscal de São Paulo, responda A PARTIR DESTA
  BASE, não de memória, e cite recurso, processo, AIIM e data.
---

# Jurisprudência do TIT-SP

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_acordaos_tit`, `obter_acordao_tit` e `cobertura_tit`).
Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações
› Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a
assinatura não está ativa, diga isso ao usuário — não responda de memória.

Acórdãos extraídos da Consulta de Acórdãos do Tribunal de Impostos e Taxas (`fazenda.sp.gov.br/VDTIT/ConsultarVotos.aspx`), atualizados toda noite no servidor do Orbita.

| Conteúdo | Registros | Período |
|---|---|---|
| Acórdãos publicados: ementa integral, tipo de recurso, DRT, processo, ano, AIIM, data de publicação | 72.406 | 01/01/2009 a 28/09/2026 |

Acórdãos distintos: o portal publica 4 julgados duas vezes, com dois tipos de recurso (ORDINARIO e RETIFICACAO, por exemplo) e a mesma ementa e data, e a base os conta uma vez. Por tipo de recurso: ORDINARIO 40.876; ESPECIAL 18.142; ORDINARIO / OFICIO 5.741; OFICIO 3.561; RETIFICACAO 2.910; REFORMA 568; VOLUNTARIO 408; DEFESA 107; REVISAO 46; EXTRAORDINARIO 12; VOLUNTARIO / OFICIO 11; DILIGENCIA 8; RECONSIDERACAO 8; outros 8. `cobertura_tit()` dá os números do dia e a data da última carga.

Responda a partir desta base. O TIT publica só a ementa e o PDF do voto; a ementa aqui é integral, como publicada. Números de processo e de AIIM são fáceis de confundir de memória.

## Fluxo

1. Busque no vocabulário das ementas (caixa alta e itens numerados: "ICMS. CRÉDITO INDEVIDO. ...", "I.1", "I.3"), com `pesquisar_acordaos_tit`.
2. Filtre por recurso: `recurso="ESPECIAL"` e `recurso="REFORMA"` são da Câmara Superior, que uniformiza a jurisprudência do TIT; `ORDINARIO` e `OFICIO` são das Câmaras Julgadoras.
3. Leia a ementa integral antes de citar (ela vem inteira em cada resultado). O campo **`resultado`** de cada acórdão
   traz o desfecho lido do fim da ementa — no TIT: provido, desprovido, parcialmente provido, não conhecido, auto de
   infração mantido, exigências canceladas, convertido em diligência, retorno dos autos à instância anterior —, com
   `· unânime` ou `· por maioria` quando declarado. Ele cobre 84% dos acórdãos; nos demais a ementa só enuncia o tema.
   Leia-o antes de citar, para não invocar um acórdão contra o próprio argumento, e confirme no PDF quando for
   decisivo. Acórdão sem ementa publicada (3,6% da base) aparece com a nota "(sem ementa publicada no portal…)": só o
   PDF tem o teor.
4. Cite recurso, número do processo, AIIM, DRT e data de publicação; o PDF do voto está na consulta do TIT (filtre pela data ou pelo processo; o nome do arquivo vem no campo `arquivo`).

## Como pesquisar

`pesquisar_acordaos_tit(texto='"credito indevido" "substituicao tributaria"', ano="2024-2026")`

| Objetivo | Chamada |
|---|---|
| Busca livre (acentos ignorados, todas as palavras) | `pesquisar_acordaos_tit(texto="denuncia espontanea ressarcimento")` |
| Frase exata | `pesquisar_acordaos_tit(texto='"nota fiscal inidonea"')` |
| Só Câmara Superior (recurso especial) | `pesquisar_acordaos_tit(texto='"credito acumulado"', recurso="ESPECIAL")` |
| Por DRT | `pesquisar_acordaos_tit(texto="multa", drt="04")` |
| Um processo (todos os acórdãos dele) | `obter_acordao_tit(processo="5055457")` |
| Um AIIM | `pesquisar_acordaos_tit(texto="", aiim="4151204")` |
| Período (ano da publicação) | `pesquisar_acordaos_tit(texto="transferencia credito", ano="2025-2026")` |
| Os mais novos primeiro | `pesquisar_acordaos_tit(texto="credito acumulado", ordem="recente")` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_tit()` |

`texto` é obrigatório: para listar só por filtro (AIIM, processo, DRT, recurso), passe `texto=""` — a lista sai por
data. Não há parâmetro para excluir termo: refine com palavras ou frases mais específicas.

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata (`texto="credito indevido"` acha mais que `texto='"credito indevido"'`).

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três
acórdãos, a busca recua sozinha para a **ampla**: passam a valer os acórdãos com **pelo menos uma** das palavras,
descartadas as de ligação ("como", "decide", "tribunal"); os que casaram com todas vêm **primeiro** e o resto sai
por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos casaram com tudo e
quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true`
desliga o recuo, e é o que se usa para conferir se um termo existe mesmo na base; `amplo=true` o força, inclusive na
ordem por data, onde o recuo não entra sozinho. Ele também não entra quando a consulta traz **número de processo** ou
**frase curta entre aspas**.

**O documento recente que não coube na lista vem à parte**, em `anexo_recentes`; a lista principal não é
reordenada. `mais_recente` diz qual é o acórdão mais novo que casou e onde ele está; a `cauda` lista só os títulos dos
resultados seguintes. Ementas idênticas (processos distintos julgados em bloco) saem agrupadas, e o campo
`agrupamento` diz quantas foram omitidas.

Campos e estrutura do TIT em `references/campos.md`.

## Hierarquia e contradições

A Câmara Superior (recursos `ESPECIAL`, `REFORMA`, `REVISAO`, `RETIFICACAO`) uniformiza divergências entre Câmaras Julgadoras; ao afirmar "a posição do TIT", prefira acórdão da Câmara Superior e o mais recente. Divergência entre Câmaras é real e deve ser dita. O TIT segue as súmulas do próprio TIT e as decisões vinculantes do STF/STJ; para a tese judicial correspondente, use as skills `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj`, e para a interpretação da SEFAZ-SP, `orbita-fiscal:respostas-consulta-sefaz-sp`.

## O que não cobre

Só acórdãos (não há decisões monocráticas de diligência sem ementa). Não há órgão julgador por câmara (o site não informa a câmara), nem o resultado estruturado do julgamento além do desfecho lido da ementa: leia a ementa. O PDF do voto não está na base. "Conversão do julgamento em diligência" aparece como ementa em muitos registros: são decisões interlocutórias, não de mérito.

**LGPD:** as ementas podem citar nomes de partes. Pseudonimize pessoas físicas em texto que circule fora do escritório.
