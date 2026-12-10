---
name: jurisprudencia-carf
description: >-
  jurisprudência do contencioso administrativo fiscal FEDERAL: 473 mil acórdãos do CARF, da Câmara Superior (CSRF) e
  dos antigos Conselhos de Contribuintes, 1973 a 2026, com ementa, dispositivo, resultado, colegiado, relator e
  INTEIRO TEOR pesquisável. Use SEMPRE que perguntarem como o CARF ou a CSRF decidem tema de tributo federal, pedirem
  acórdão ou jurisprudência administrativa federal, citarem número de acórdão (ex.: 9101-006.636, 3402-002.172,
  CSRF/01-03.281), ou tratarem de ágio, trava de 30%, planejamento tributário, preços de transferência, crédito de
  PIS/Cofins, conceito de insumo, IRPJ, CSLL, IRPF, omissão de receitas, contribuição previdenciária, IPI, aduaneiro,
  compensação, multa isolada, decadência, voto de qualidade ou súmula CARF. Acione mesmo sem a palavra "acórdão": se a
  dúvida for como o tribunal administrativo federal aplicou a norma, responda A PARTIR DESTA BASE, não de memória nem
  da web. NÃO use para ICMS estadual.
---

# Jurisprudência do CARF

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_acordaos_carf`, `obter_acordao_carf`,
`listar_acordaos_carf`, `contar_acordaos_carf`, `sumula_carf` e `cobertura_carf`), numa base própria, separada das
outras. O acervo inteiro, com o inteiro teor, responde desde a primeira chamada. Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

Cerca de **473 mil acórdãos** do índice público do CARF (`acordaos.economia.gov.br`), atualizados toda noite no
servidor do Orbita; `cobertura_carf()` dá os números do dia e a data da última carga. Três eras institucionais: os
antigos Conselhos de Contribuintes (até 2008), o CARF (2009 em diante) e a Câmara Superior de Recursos Fiscais.

Responda a partir desta base. Números, ementas e relatores de acórdão são fáceis de confundir — são quase meio
milhão de decisões, com numeração que mudou três vezes em cinquenta anos. Reconstruir de memória é o erro mais caro
possível aqui.

## Fluxo de trabalho

1. **Busque** com `pesquisar_acordaos_carf`, usando o vocabulário do jargão fiscal federal ("ágio interno", "trava de
   30%", "glosa", "insumo", "multa isolada").
2. **Dimensione antes de afirmar.** Antes de dizer "o CARF entende que X", rode `contar_acordaos_carf(por="resultado",
   ...)` com a mesma busca e os mesmos filtros e veja a proporção real. Um acórdão favorável entre trezentos contrários
   não é "o entendimento do CARF".
3. **Confira a origem.** Turma extraordinária e Câmara Superior não pesam igual.
4. **Aprofunde** no inteiro teor: `campo="inteiro_teor"` procura na fundamentação (voto, precedentes invocados) e
   `obter_acordao_carf(numero=..., texto=true)` lê o texto — ou, com `trecho="..."`, só as passagens com um termo.
5. **Cite** número, colegiado, relator, data da sessão, votação com o regime (`votacao_com_regime`) e o link do PDF
   oficial (`url_pdf`).

## Como pesquisar

`pesquisar_acordaos_carf(texto="agio amortizacao", orgao="CSRF", de=2020)`

| Objetivo | Chamada |
|---|---|
| Busca livre (acentos ignorados) | `pesquisar_acordaos_carf(texto="insumo credito")` |
| Frase exata | `pesquisar_acordaos_carf(texto='"trava de 30"')` |
| **Procurar na fundamentação (inteiro teor)** | `pesquisar_acordaos_carf(texto="conceito de insumo", campo="inteiro_teor")` |
| Ementa + dispositivo + inteiro teor | `campo="tudo"` |
| Só Câmara Superior | `orgao="CSRF"` |
| Colegiado específico | `colegiado="9101"` |
| Recorte temporal | `de=2020, ate=2026` ou `ano=2025` (ano da sessão) |
| Por resultado | `resultado="dado provimento"` |
| Por critério de votação | `votacao="voto de qualidade"` |
| **Dimensionar a jurisprudência** | `contar_acordaos_carf(por="resultado", texto="agio amortizacao", orgao="CSRF")` |
| Quem mais relatou o tema | `contar_acordaos_carf(por="relator", texto="...")` |
| Ficha completa | `obter_acordao_carf(numero="9101-006.636")` |
| Todas as decisões de um processo | `obter_acordao_carf(processo="16682.720206/2017-14")` |
| Listar só por filtro (sem texto) | `listar_acordaos_carf(colegiado="3401", ano=2025)` |
| A Súmula CARF e quantos a invocam | `sumula_carf(numero=119)` |
| Quem aplica uma Súmula CARF | `listar_acordaos_carf(sumula=119)` |
| Sintaxe booleana na contagem | `contar_acordaos_carf(por="resultado", texto="agio OR goodwill amortiza*", cru=true)` |
| O que a base cobre | `cobertura_carf()` |
| Inteiro teor | `obter_acordao_carf(numero="9101-006.636", texto=true)` |
| Achar passagem no inteiro teor | `obter_acordao_carf(numero="9101-006.965", trecho="amortizacao contabil")` |

Paginação: `por_pagina` (até 20) e `pagina` (até 10). Outros filtros combináveis: `secao` (Primeira, Segunda,
Terceira), `instancia` (Turma Ordinária, Turma Extraordinária, Câmara Superior, Pleno), `relator`, `materia`,
`conhecimento`, `com_teor`, `sumula`, `ordem` (`recente` | `antiga`). `contar_acordaos_carf` agrupa por `resultado`,
`conhecimento`, `votacao`, `orgao`, `instancia`, `cod_colegiado`, `colegiado`, `relator`, `ano_sessao` ou `secao`.

**Pergunta comprida não volta vazia.** Os acórdãos que casam com **todas** as palavras vêm primeiro; depois, os que
casam com **pelo menos uma** delas (descartadas as de ligação: "como", "decide", "tribunal"), por relevância, com a
palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos casaram com tudo e quais palavras
entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true` desliga o recuo, e é o
que se usa para conferir se um termo existe mesmo na base; `amplo=true` o força. Ele não entra quando a consulta traz
**número de processo ou de acórdão** ou **frase entre aspas**: para número, use `obter_acordao_carf(numero=...)` ou
`obter_acordao_carf(processo=...)`.

**Ordem da lista.** Por palavras (padrão `modo="bm25"`): o servidor acha os candidatos com radical ("amortização" acha
"amortizar") e os ordena pela fórmula do bm25 sobre a forma exata, com pesos por campo (ementa 10, dispositivo 3,
relator e colegiado 1) — vence quem reúne mais palavras raras da pergunta, não quem repete uma delas.
`modo="hibrido"` funde, do 4º resultado em diante, a busca por significado (vetores da ementa); um resultado achado
por vetor não contém necessariamente as palavras da pergunta. A busca no inteiro teor (`campo="inteiro_teor"`) é só
por palavras e sobe o acórdão que reúne os termos num mesmo trecho do voto, mostrado no campo `trecho`.

## A origem da decisão

O prefixo do número identifica o colegiado, e está no campo `cod_colegiado`:

| Padrão | Era | Leitura |
|---|---|---|
| `3401-011.726` | CARF (2009→) | seção 3, câmara 4, turma 01 |
| `9101-006.636` | CSRF (2009→) | `9` = Câmara Superior; 1ª Turma |
| `106-16995` | Conselhos (até 2008) | 1º Conselho, 6ª Câmara |
| `CSRF/01-03.281` | CSRF antiga | 1ª Turma |
| `PLENO/00-00.002` | Pleno da CSRF | — |

Câmara `0` (`3001`, `2003`) = **Turma Extraordinária**; câmara `8` (`1802`) = **Turma Especial**.

**Peso do precedente**, do mais fraco ao mais forte: Turma Extraordinária → Turma Especial → Turma Ordinária → **CSRF** → Pleno da CSRF. A Câmara Superior só julga recurso especial por divergência: quando há acórdão dela sobre a tese, é ele que orienta e é ele que se cita primeiro.

Competência por seção: **1ª** IRPJ, CSLL, ágio, planejamento; **2ª** IRPF, previdenciárias, ITR; **3ª** PIS/Cofins,
IPI, aduaneiro, compensação.

## Resultado do julgamento

Três eixos independentes, porque no processo administrativo fiscal eles são mesmo distintos:

- **`conhecimento`** — admissibilidade: `conhecido`, `não conhecido`, `conhecido em parte`
- **`resultado`** — mérito: `negado provimento`, `dado provimento`, `provimento parcial`, `anulado`, `embargos
  acolhidos`, `decadência/prescrição acolhida`, `declínio/remessa`, `diligência`
- **`votacao`** — `unanimidade`, `maioria`, `voto de qualidade`, `empate (desempate pró-contribuinte)`

As três são derivadas por regra automática do texto do dispositivo. O `dispositivo` guarda o original e é a fonte de
verdade: ao afirmar o resultado de um acórdão específico, confira o dispositivo, não só a etiqueta. Os campos
`recurso` e `favorece` dizem qual recurso foi julgado e a quem o resultado favorece: "negado provimento" a recurso de
ofício é vitória do contribuinte.

**O critério de desempate muda o peso do precedente.** Três regimes se sucederam: voto de qualidade pró-Fazenda até 2020; desempate pró-contribuinte da Lei 13.988/2020 (art. 19-E da Lei 10.522/2002), concentrado em 2020–2023; e o retorno do voto de qualidade com a Lei 14.689/2023, com exclusão de multas e juros. Ao citar acórdão decidido por desempate, **registre a data e o critério** — um de 2021 vencido por 19-E e um de 2024 vencido por voto de qualidade têm pesos argumentativos opostos.

| Sessão | Regime |
|---|---|
| até 13/04/2020 | voto do presidente, sempre da Fazenda (art. 25, § 9º, do Decreto 70.235/1972) |
| 14/04/2020 a 20/09/2023 | **art. 19-E da Lei 10.522/2002** (Lei 13.988/2020): empate favorece o contribuinte |
| desde 21/09/2023 | **Lei 14.689/2023**: voto de qualidade pró-Fazenda, com exclusão de multas e cancelamento de juros |

Cada acórdão traz `regime_desempate` e `regime_desempate_nota` (o rótulo e a regra), e `votacao_com_regime` já junta
a votação e o regime para a citação.

## O que muda depois do julgamento

Um acórdão do CARF não é uma fotografia estável: a súmula pode ter vindo depois, o critério de desempate pode ter
sido outro, o mesmo processo pode ter sido rejulgado, e a norma interpretada pode estar em extinção. Cada acórdão
devolvido diz cada uma dessas quatro coisas quando elas existem.

- **Súmula do CARF.** A súmula vincula os conselheiros (art. 72 do RICARF, Portaria MF 1.634/2023): acórdão anterior
  a uma súmula posterior de sentido contrário está superado, e acórdão que aplica súmula depois revogada tem
  fundamento que o CARF retirou (são 5: nºs 39, 47, 98, 119 e 125). `sumula_carf(numero=N)` traz o enunciado, a data
  de edição, a situação e quantos acórdãos **invocam a súmula pelo número** (a lista deles:
  `listar_acordaos_carf(sumula=N)`); os campos `sumulas_citadas`, `sumulas_situacao` e `alerta_sumula_revogada` de
  cada acórdão dizem quais ele invoca e avisam quando a súmula foi revogada.
- **Rejulgamento do mesmo processo.** Qualquer decisão posterior no mesmo processo — de outra turma, da Câmara
  Superior ou do mesmo colegiado em embargos — pode ter desconstituído o acórdão que se vai citar. O campo
  `revisao_posterior` aparece para qualquer posterior, nomeia o tipo e, quando o posterior anulou o julgado ou acolheu
  embargos, diz que **este acórdão pode ter sido desconstituído**. `obter_acordao_carf(processo=...)` lista todas as
  decisões do processo.
- **Norma em transição: PIS/Cofins.** A EC 132/2023 extingue as contribuições e a LC 214/2025 institui a CBS em
  substituição, com transição de 2026 a 2032. O acórdão vale como interpretação da norma vigente na época dos fatos.
  `avisos_transicao` avisa; e avisa também quando o acórdão aplica a Lei 9.718/1998 antes do RE 346.084 (STF,
  09/11/2005).
- **Decisão administrativa, não judicial.** Quando favorável ao contribuinte é definitiva para a Fazenda; quando
  contrária, o contribuinte pode levá-la ao Judiciário (art. 5º, XXXV, da Constituição; art. 38 da Lei 6.830/1980). E
  a tese pode ter sido derrubada por precedente vinculante posterior do STF ou do STJ, caso em que o CARF é obrigado a
  segui-lo (art. 62 do RICARF). Antes de apresentar a tese do acórdão como boa, confira `orbita-fiscal:jurisprudencia-stf` e
  `orbita-fiscal:jurisprudencia-stj`.

## Regras de uso

1. **Nunca invente número, data, relator ou ementa.** Todo acórdão citado sai de uma consulta a esta base. Se a busca
   não achou, diga que não achou.
2. **Sempre informe a origem**: número, colegiado, relator e data da sessão.
3. **Cite a ementa, não a paráfrase**, quando a redação importar. O caractere `¶` marca quebra de parágrafo do original.
4. **Distinga a era.** Acórdão de Conselho de Contribuintes (até 2008) é anterior ao CARF — sinalize ao usar precedente
   antigo.
5. **Não apresente precedente isolado como entendimento consolidado.** Use `contar_acordaos_carf` e informe a
   proporção.
6. **Para caso em andamento, confirme no site oficial** pelo `url_pdf` de cada registro.
7. Quando `origem_conflito` vier `"S"`, a origem indexada pelo CARF diverge do número do acórdão — confira o PDF antes
   de citar.
8. **Confira a súmula** (`sumula_carf`): se a matéria foi sumulada depois da sessão, o acórdão contrário está superado;
   se o acórdão aplica súmula revogada, diga-o.
9. **Registre o critério de desempate com o regime.** "Voto de qualidade" sem a data não informa.
10. **Não cite acórdão desconstituído como decisão final.** Quando `revisao_posterior` avisar que o mesmo processo foi
    rejulgado, leia o posterior antes de citar.
11. **Decisão administrativa não encerra a discussão judicial** — confira `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj`.
12. **Norma em transição.** Em PIS/Cofins, diga que o regime está em extinção pela EC 132/2023 e substituído pela CBS
    da LC 214/2025.

## O recente que não coube na lista

O ranqueamento por relevância é **cego à data**. Por isso a resposta traz `anexo_recentes`: os acórdãos mais novos
melhor ranqueados que ficaram de fora. **A lista principal não é reordenada.** `mais_recente` diz qual é o acórdão mais
novo que casou com todas as palavras e onde ele está; a `cauda` lista os candidatos seguintes, uma linha cada.
`sem_anexo=true` e `sem_cauda=true` omitem esses blocos; `ordem="recente"` e `ordem="antiga"` ordenam por data.

## Limites conhecidos

- **Cerca de 110 mil acórdãos do índice do CARF não têm ementa** e ficam fora (582 mil no índice → 474 mil na base).
- **~9,7 mil registros (2%) têm conflito de origem**: a seção indexada contradiz o número. A base confia no número e
  marca `origem_conflito`.
- **~16,6 mil acórdãos não têm texto de dispositivo** e ficam sem `resultado`; ~4 mil não têm ementa (achados pelo
  dispositivo ou pelo inteiro teor).
- **~9,3 mil acórdãos não têm inteiro teor extraível** (PDF digitalizado sem camada de texto; `tem_inteiro_teor`):
  use a ementa e o PDF.
- **O inteiro teor dos acórdãos antigos vem de OCR** e tem erros em nomes e números; para antes de ~2005, prefira a
  ementa.
- `materia` só está preenchida em 15% do acervo. Não use como filtro principal.
- **O número do acórdão não é único**: repete-se entre eras. `obter_acordao_carf(numero=...)` devolve todos os
  homônimos, do mais recente ao mais antigo. Desambigue pelo processo e pela data da sessão (ou abra pelo `id`).
- **Sobre súmula, a base sabe quem cita — não quem contraria.** A citação em enumeração ("Súmulas CARF nºs 5, 6 e 2")
  é achada pelo primeiro número; a citação por nome, sem número, não.
- **O rejulgamento é procurado pelo número do processo** (só os dígitos); processo grafado de outro jeito pode escapar.
- Listas de até 20 por página (10 páginas). Para panorama de um tema maior que isso, use `contar_acordaos_carf`.

## Fronteira com outras bases

Esta base é **exclusivamente federal e exclusivamente jurisprudencial**.

- **ICMS estadual** não está aqui: Minas Gerais tem a base do CC/MG (`orbita-fiscal:acordaos-ccmg`); São Paulo, o TIT-SP
  (`orbita-fiscal:jurisprudencia-tit-sp`) e as Respostas de Consulta da SEFAZ-SP (`orbita-fiscal:respostas-consulta-sefaz-sp`).
- **Legislação federal** (`orbita-fiscal:legislacao-federal-planalto`, `orbita-fiscal:normas-receita-federal`) e **Soluções de Consulta da RFB**
  (`orbita-fiscal:solucoes-consulta-rfb`) têm bases próprias. Elas dizem o que a norma manda e como a Receita a lê; esta diz como o
  tribunal aplicou.
- **Jurisprudência judicial** sobre os mesmos tributos está em `orbita-fiscal:jurisprudencia-stf`, `orbita-fiscal:jurisprudencia-stj` e
  `orbita-fiscal:jurisprudencia-trf1` a `orbita-fiscal:jurisprudencia-trf6`. O CARF é obrigado a seguir o precedente vinculante (art. 62 do
  RICARF).
