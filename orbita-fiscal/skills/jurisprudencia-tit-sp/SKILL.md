---
name: jurisprudencia-tit-sp
description: >-
  acórdãos do TIT-SP (Tribunal de Impostos e Taxas da SEFAZ-SP), o contencioso administrativo do ICMS, ITCMD e IPVA paulistas: 72.406 acórdãos publicados de 01/01/2009 a 28/09/2026, com ementa integral, tipo de recurso (ordinário, especial, de ofício, reforma, revisão), DRT, número do processo e do AIIM. Use SEMPRE que perguntarem como o TIT ou a Câmara Superior do TIT decidem um tema, pedirem acórdão ou precedente administrativo paulista, citarem AIIM, DRT, auto de infração da SEFAZ-SP, ou tratarem de ICMS-SP (crédito indevido, substituição tributária, ressarcimento, denúncia espontânea, multa, transferência de crédito, nota fiscal inidônea, arbitramento).
---

# Jurisprudência do TIT-SP

Acórdãos extraídos da Consulta de Acórdãos do Tribunal de Impostos e Taxas (`fazenda.sp.gov.br/VDTIT/ConsultarVotos.aspx`), atualizados toda noite no servidor do Órbita.

| Conteúdo | Registros | Período |
|---|---|---|
| Acórdãos publicados: ementa integral, tipo de recurso, DRT, processo, ano, AIIM, data de publicação | 72.406 | 01/01/2009 a 28/09/2026 |

Acórdãos distintos: o portal publica 4 julgados duas vezes, com dois tipos de recurso (ORDINARIO e RETIFICACAO, por exemplo) e a mesma ementa e data, e a base os conta uma vez. Por tipo de recurso: ORDINARIO 40.876; ESPECIAL 18.142; ORDINARIO / OFICIO 5.741; OFICIO 3.561; RETIFICACAO 2.910; REFORMA 568; VOLUNTARIO 408; DEFESA 107; REVISAO 46; EXTRAORDINARIO 12; VOLUNTARIO / OFICIO 11; DILIGENCIA 8; RECONSIDERACAO 8; outros 8. `cobertura_tit()` dá os números do dia e a data da última carga.

Responda a partir desta base. O TIT publica só a ementa e o PDF do voto; a ementa aqui é integral, como publicada. Números de processo e de AIIM são fáceis de confundir de memória.

## Chamadas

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

## O que não cobre

Só acórdãos (não há decisões monocráticas de diligência sem ementa). Não há órgão julgador por câmara (o site não informa a câmara), nem o resultado estruturado do julgamento além do desfecho lido da ementa: leia a ementa. O PDF do voto não está na base. "Conversão do julgamento em diligência" aparece como ementa em muitos registros: são decisões interlocutórias, não de mérito.

**LGPD:** as ementas podem citar nomes de partes. Pseudonimize pessoas físicas em texto que circule fora do escritório.

## Hierarquia

A Câmara Superior (recursos `ESPECIAL`, `REFORMA`, `REVISAO`, `RETIFICACAO`) uniformiza divergências entre Câmaras Julgadoras; ao afirmar "a posição do TIT", prefira acórdão da Câmara Superior e o mais recente. Divergência entre Câmaras é real e deve ser dita. O TIT segue as súmulas do próprio TIT e as decisões vinculantes do STF/STJ; para a tese judicial correspondente, use as skills `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj`, e para a interpretação da SEFAZ-SP, `orbita-fiscal:respostas-consulta-sefaz-sp`.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
