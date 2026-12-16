---
name: solucoes-consulta-rfb
description: >-
  Soluções de Consulta da Receita Federal: 16,4 mil atos de 1987 a 2026 (SC, SD e SCI), com ementa e inteiro teor
  pesquisáveis por texto, assunto, órgão, ano e norma citada, e avisos de reforma, vinculação e ineficácia. Use
  SEMPRE que perguntarem o entendimento da Receita Federal, Solução de Consulta, SC Cosit nº tal, Solução de
  Divergência, consulta fiscal federal, ou como a RFB interpreta tributo federal (IRPJ, CSLL, PIS/Pasep, Cofins, IRPF,
  IRRF, IPI, IOF, ITR, CIDE, contribuição previdenciária, Simples Nacional, classificação de mercadorias/NCM, retenção
  na fonte, lucro presumido, regime aduaneiro, obrigação acessória, PER/DCOMP, consulta ineficaz). Acione mesmo sem a
  expressão solução de consulta — se a dúvida for como a RFB aplica a legislação tributária federal a um caso
  concreto, responda A PARTIR DESTA BASE, não de memória nem da web. Acione também ao citarem um número de SC para
  conferir teor, vigência ou se foi reformada.
---

# Soluções de Consulta — Receita Federal do Brasil

**Os dados vêm do conector Órbita** (ferramentas `pesquisar_solucoes_rfb`, `obter_solucao_rfb`,
`listar_solucoes_rfb`, `solucoes_rfb_por_norma`, `solucoes_rfb_posteriores`, `assuntos_solucoes_rfb` e
`cobertura_solucoes_rfb`), numa base própria, separada das consultas estaduais. Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Órbita em **Configurações › Conectores › Órbita ›
Conectar** (entra com a conta do Órbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

Cerca de **16,4 mil atos** do sistema Normas da RFB (`normas.receita.fazenda.gov.br`), atualizados no servidor do
Órbita; `cobertura_solucoes_rfb()` dá os números do dia e a data da última carga (`ultima_carga`).

| Espécie | Atos (29/09/2026) | O que é |
|---|---|---|
| Solução de Consulta (SC) | ~15,6 mil | Resposta a consulta formulada por sujeito passivo |
| Solução de Divergência (SD) | ~370 | Uniformiza entendimento quando SCs divergem |
| Solução de Consulta Interna (SCI) | ~260 | Consulta formulada por unidade da própria RFB |

Responda a partir desta base. Ela guarda o **inteiro teor** — ementa, relatório, fundamentos e conclusão — de ~90% dos
atos, o que torna desnecessário e arriscado reconstruir de memória a ementa ou o raciocínio de uma SC. Números de SC
são fáceis de confundir: há sequências numéricas paralelas por órgão, e o mesmo número reaparece a cada ano.

## Fluxo de trabalho

1. **Busque** com `pesquisar_solucoes_rfb`, usando o vocabulário da legislação federal ("crédito presumido",
   "insumo", "fator r", "lucro arbitrado", "ineficaz").
2. **Abra a ficha** dos atos promissores com `obter_solucao_rfb(identificador=...)` e leia a íntegra com `texto=true`.
3. **Leia os `avisos` da ficha** antes de citar: `REFORMADA por …` (com a cadeia e o marco temporal, quando há),
   `CONSULTA INEFICAZ / PARCIALMENTE INEFICAZ`, `VINCULADA a … QUE FOI REFORMADA` e a situação do portal. É o erro
   mais caro desta base — ver abaixo.
4. **Cite** espécie, órgão, número, data e link (`url`), e distinga o que a SC decidiu do que você extrapola.

## Como pesquisar

`pesquisar_solucoes_rfb(texto="simples nacional fator r")`

| Objetivo | Chamada |
|---|---|
| Busca livre (acentos são ignorados) | `pesquisar_solucoes_rfb(texto="credito presumido agroindustria")` |
| Frase exata | `pesquisar_solucoes_rfb(texto='"lucro presumido"')` |
| Ficha de um ato | `obter_solucao_rfb(identificador="SC Cosit nº 160/2026")` |
| Desempatar identificador repetido | `obter_solucao_rfb(id_ato="80297")` |
| Inteiro teor | `obter_solucao_rfb(identificador="SC Cosit nº 160/2026", texto=true)` |
| Atos posteriores sobre o mesmo assunto | `solucoes_rfb_posteriores(identificador="SC Cosit nº 35/2025")` |
| Só o que não foi reformado | `pesquisar_solucoes_rfb(texto="pis cofins insumo", situacao="vigente")` |
| Só as reformadas | `listar_solucoes_rfb(situacao="reformada")` |
| Só as consultas declaradas ineficazes | `listar_solucoes_rfb(situacao="ineficaz")` |
| Vinculadas a Cosit reformada | `listar_solucoes_rfb(situacao="vinculada")` |
| Recorte de período | `pesquisar_solucoes_rfb(texto="difal", ano_de=2020, ano_ate=2026)` |
| Quem citou uma norma | `solucoes_rfb_por_norma(norma="Lei nº 9.430")` (também `"IN RFB 2.058"`, `"LC 123"`, `"Decreto-Lei 1.598"`, `"CTN"`) |
| Um número em todos os órgãos e anos | `listar_solucoes_rfb(numero=160)` |
| Só um órgão | `pesquisar_solucoes_rfb(texto="irrf", orgao="Cosit")` (ou `orgao="SRRF09"`) |
| Só uma espécie | `pesquisar_solucoes_rfb(texto="cofins", especie="SD")` |
| Restringir a um campo | `pesquisar_solucoes_rfb(texto="notário", campo="ementa")` (ou `assunto_normalizado`, `texto_integral`, `normas_citadas`, `relatorio`, `fundamentos`, `conclusao`, `dispositivos_legais`) |
| Mais recentes primeiro | `pesquisar_solucoes_rfb(texto="reforma tributária", ordem="recente")` |
| Panorama de assuntos | `assuntos_solucoes_rfb(ano_de=2025, ano_ate=2025)` |
| O que a base cobre | `cobertura_solucoes_rfb()` |

Outros filtros combináveis: `assunto="Simples Nacional"`, `desde="AAAA-MM-DD"`, `ate="AAAA-MM-DD"` (data de
publicação), `por_pagina` (padrão 10, até 20), `pagina` (até 10). `listar_solucoes_rfb` aceita os mesmos filtros sem
texto e exige ao menos um; ordena pela publicação mais recente.

**Como a lista é montada.** Quem casou com TODAS as palavras vem primeiro; se faltarem resultados, entram atos com
PARTE das palavras, por relevância (a palavra rara pesa mais que a comum), e a resposta declara isso no campo
`busca_ampla`, com o número de casamentos completos (`casaram_com_todas_as_palavras`) e as palavras usadas. Sem
`busca_ampla`, a lista é de casamentos exatos — **diga ao usuário quando a lista veio da busca ampla**. Dentro de cada
grupo, o ato que reúne as palavras **num mesmo trecho** sobe (pontuação por passagem): o inteiro teor é longo, e quem
só menciona o termo de passagem não deve vencer quem trata dele; o `trecho` de cada resultado mostra onde casou.
`estrito=true` devolve só os completos (para conferir se um termo existe na base); `amplo=true` força a ampla. Frase
entre aspas e número de ato pedem exatidão e não recuam. Letra solta depois de palavra vira expressão: "fator r",
"anexo v".

**Busca híbrida (padrão).** Os três primeiros resultados vêm da busca por palavras; do quarto em diante a lista funde
a busca por palavras com a busca semântica (vizinhos por significado: ementa, relatório e conclusão). Cada ato diz no
campo `via` se veio por `bm25`, `vetor` ou `bm25+vetor`. Um resultado só por `vetor` não contém necessariamente as
palavras da pergunta: trate-o como sugestão de leitura e confira a ementa antes de citar. `modo="bm25"` desliga a
parte semântica. Se nenhum ato contém nenhuma das palavras, a lista sai vazia (a parte semântica não inventa
resultado).

Quando a busca livre vier vazia, o problema costuma ser vocabulário, não ausência: use o termo da lei em vez do
coloquial ("segurado contribuinte individual" e não "autônomo"), ou procure pela norma com `solucoes_rfb_por_norma`.

## Reforma de entendimento: o ponto crítico

A RFB reforma entendimento por Solução de Consulta posterior — e **o portal quase nunca marca a anterior**: a situação
do portal marca só 26 atos como não vigentes, enquanto a leitura do dispositivo de reforma no texto dos atos encontra
**204 atos reformados** por **276 reformadores**. A grande maioria dos reformados continua constando como "Vigente" no
portal (`situacao_portal`). Confiar na situação do portal faz citar como vigente um entendimento que a própria Receita
já abandonou; os `avisos` e o campo `reformada_por` marcam esses casos, e `situacao="vigente"` já os exclui.

O dispositivo é lido nas grafias que a RFB usa — "Fica reformada a Solução de Consulta…", "REFORMA A SOLUÇÃO DE
CONSULTA…", "reforma-se a…", a proposta acolhida, a nota do portal ("REFORMADA PELA SC COSIT Nº 187, DE 2018", inclusive
"REFORMADA, NO QUE FOR CONTRÁRIA, PELA SD…") e os verbos de superação ("resta superada", "cancela-se", "torna
insubsistente", "revogando"), com o alvo colado ao verbo e anterior a quem cita. A **Solução de Divergência**, que
nunca escreve "fica reformada", é justamente quem reforma quando há divergência: a `SD Cosit nº 1/2025` reforma a
`SC Cosit nº 20/2021` e a `SC Cosit nº 73/2014`.

A ficha vai além do primeiro elo:

- **cadeia de reforma** — quando o reformador também foi reformado, a ficha diz até onde ir;
- **modulação da reforma** — em uma dúzia de atos o reformador fixa marco temporal (a nova orientação só alcança fatos
  geradores posteriores). Sem isso nascem dois erros: o reformado parece imprestável quando ainda é **o entendimento
  correto para o fato gerador anterior**, e o reformador parece valer para trás.

Ressalvas honestas sobre esse campo:

- Ele é **piso, não teto**. Depende de o ato reformador dizer que reforma. **Reforma tácita** — SC nova que contradiz a
  antiga sem dizê-lo — **não é marcada**: o teto medido é de ~4% dos atos, e derivá-la por padrão de texto produziu
  falso positivo, porque a contradição está no fundamento e não na forma. Ao citar uma SC antiga em tema movimentado,
  rode `solucoes_rfb_posteriores` (pista de leitura, não declaração de reforma) e repasse a `ressalva` que ela devolve.
- Quando o ato citado não fecha com um só ato da base, a reforma guarda a citação com a marca **"(não localizado na
  base)"** em vez de apontar para o ato errado.

## SC vinculada: ela cai com a Cosit que aplica

A SC das Disit **não tem entendimento próprio** — aplica o da Cosit e repete a ementa dela. Reformada a Cosit, a
vinculada caiu junto, e **o portal não marca nada nela**. A vinculação declarada no texto ("SOLUÇÃO DE CONSULTA
VINCULADA À SOLUÇÃO DE CONSULTA COSIT Nº 20…") é lida em ~4,8 mil atos (campo `vinculada_a`), e a ficha avisa quando
o alvo foi reformado (`listar_solucoes_rfb(situacao="vinculada")` lista esses casos, ~100). Também aqui a marca é
**piso**: citação que não fecha com um só ato não é marcada. Ao citar uma SC de Disit, confira a vigência da Cosit que
ela aplica.

## Valor jurídico: SC Cosit não é o mesmo que SC Disit

Distinção que muda a força do argumento, conforme o art. 33 da IN RFB nº 2.058/2021:

- **SC da Cosit** têm **efeito vinculante no âmbito da RFB** e respaldam o sujeito passivo que as aplicar, **ainda que
  não seja o consulente**, desde que se enquadre na hipótese. É a peça forte.
- **SC Vinculada, das Disit**, resolve o caso concreto aplicando uma SC Cosit já existente — vale citar as duas.
- **Solução de Divergência** pacifica conflito entre SCs e prevalece sobre as divergentes.
- **SCI** orienta a fiscalização; não é resposta a contribuinte.

Verifique sempre se a legislação mudou desde a data do ato: muitas SCs antigas interpretam redações já alteradas.

## Consulta ineficaz: leia a ementa até o fim

A RFB declara a consulta **ineficaz** quando o contribuinte pergunta o que já está em disposição literal de lei, pede
assessoria jurídica, ou não descreve fato determinado. Nesse caso **a SC não decide o mérito** — e citar uma dessas
como se tivesse tese é erro grave. A ineficácia é lida na **fórmula declaratória da ementa** ("consulta ineficaz", "é
ineficaz a consulta", "não produz efeitos a consulta"): ~1,3 mil atos, quase todos exibidos como "Vigente" no portal.
A ficha e a listagem marcam `CONSULTA INEFICAZ` ou `CONSULTA PARCIALMENTE INEFICAZ` nos `avisos` (campo `ineficacia`:
`total` ou `parcial`). O padrão é a parcial (a SC responde um quesito e recusa outro); só a **total** sai do
`situacao="vigente"`, porque ali não há o que citar. Limite: a ineficácia é lida só na ementa — em ato de conclusão
longa, abra a ficha com `texto=true` e confira a conclusão.

## Numeração, órgãos e republicações

- `SC Cosit nº 160/2026` — Coordenação-Geral de Tributação, órgão central.
- `SC Disit/SRRF09 nº 9054/2016` — Divisão de Tributação da 9ª Região Fiscal. Nas SC das Disit com quatro dígitos,
  **o primeiro dígito é a região fiscal**: `7007` é da SRRF07, `4013` da SRRF04.
- Faixa **98xxx** (~4,3 mil atos): quase toda de **Classificação de Mercadorias** (NCM) — a RFB publica essas sem o
  relatório. Faixa **99xxx** (~290): outra série da Cosit. Também aparecem Coana e Diana (áreas aduaneiras).
- Por isso `obter_solucao_rfb(identificador="160/2026")` pode corresponder a mais de um ato: a resposta traz
  `candidatos`; refine com a espécie e o órgão no identificador ou escolha pelo `id_ato`.
- **~200 identificadores foram republicados** — dois atos com o mesmo número, órgão e ano, porque a RFB republica o
  ato (muitas vezes uma Retificação). As listas mostram só a publicação mais recente (a versão corrigida); a ficha
  mostra as duas (`republicacoes`) e marca a anterior.

## O que a base não cobre

- **~1,7 mil atos (~10%) só têm ementa**: em ~1,6 mil a própria fonte não tem nada além da ementa; em 76 o PDF usa
  fontes Type3 sem mapa Unicode e nenhuma extração o recupera (a íntegra existe no portal: abra o link). A ficha
  avisa; nesses casos, não afirme o que o relatório ou os fundamentos diriam.
- **Quase nada antes de 2001.** O portal indexa SC a partir de 2001; há um único ato de 1987.
- **~450 atos sem campo de situação** — os que só existem na página legada do portal ("Não informada").
- **O consulente nunca é identificado** (sigilo fiscal).
- Atos publicados depois da última carga não estão na base (`cobertura_solucoes_rfb()` mostra a data).

## O recente que não coube na lista

O ranqueamento por relevância (BM25) é **cego à data**: medido em 2026, quando a resposta certa era **recente** ela
ficava fora dos dez primeiros em 37% dos casos. Por isso a resposta traz `anexo_recentes` (os mais novos bem
ranqueados que ficaram fora; a lista principal **não** é reordenada; `sem_anexo=true` omite), a `cauda` (os
candidatos seguintes, uma linha cada; `sem_cauda=true` omite) e `mais_recente`, dizendo qual é o ato mais novo que
casou com todas as palavras e onde ele está na lista. `ordem="recente"` / `ordem="antiga"` ordenam a lista inteira
por data.

## Como responder

- Cite espécie, órgão, número/ano e data ("SC Cosit nº 160, de 24 de agosto de 2026"), com o link. Nunca cite número
  que não veio das ferramentas.
- Diga se o ato é Cosit (vinculante) ou Disit (vinculada), e repasse os avisos de reforma, vinculação e ineficácia.
- Com vários atos, aponte convergências e mudanças de entendimento ao longo dos anos.
- Deixe claro que é a interpretação da RFB para o caso consultado, possivelmente superada por norma ou ato posterior;
  recomende conferir o inteiro teor e a legislação vigente. A skill não substitui aconselhamento jurídico. Para ICMS e
  tributos estaduais, esta não é a base: a RFB trata de tributo federal.
