---
name: respostas-consulta-sefaz-sp
description: >-
  Respostas de Consulta Tributária (RC) da SEFAZ-SP: 16,2 mil respostas de 2012 a 2026, com ementa, relato e
  interpretação integrais, pesquisáveis por texto, tema, tributo, ano e norma citada, e avisos de resposta sem efeitos.
  Use SEMPRE que o usuário perguntar sobre o entendimento ou a posição da fazenda paulista, Resposta de Consulta, RC nº
  tal, consulta tributária de SP, ou quiser saber como São Paulo interpreta um tema de ICMS (substituição tributária,
  crédito, diferimento, alíquota, base de cálculo, isenção, obrigações acessórias, NF-e, CFOP, CST/CSOSN, importação,
  DIFAL, Simples Nacional, armazém geral, industrialização por conta de terceiro, MVA/IVA-ST) ou de ITCMD, IPVA e ITBI
  paulistas. Acione mesmo sem a expressão "resposta de consulta" — se a dúvida envolver como a SEFAZ-SP aplica o
  RICMS/2000 a um caso concreto, responda A PARTIR DESTA BASE, não de memória nem da web. Acione também quando citarem
  um número de RC paulista.
---

# Respostas de Consulta Tributária — SEFAZ-SP

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_respostas_sp`, `obter_resposta_sp`,
`listar_respostas_sp`, `respostas_sp_por_norma`, `respostas_sp_posteriores`, `temas_respostas_sp` e
`cobertura_respostas_sp`), numa base própria, separada das consultas de MG e das Soluções de Consulta da RFB. Se as
ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações ›
Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a
assinatura não está ativa, diga isso ao usuário — não responda de memória.

Cerca de **16,2 mil respostas** publicadas pela Consultoria Tributária da Secretaria da Fazenda e Planejamento de São
Paulo entre **2012 e 2026** (`legislacao.fazenda.sp.gov.br`), atualizadas no servidor do Orbita;
`cobertura_respostas_sp()` dá os números do dia e a data da última carga. A base guarda o **inteiro teor** — ementa,
relato e interpretação —, o que torna desnecessário e arriscado reconstruir de memória a ementa ou o raciocínio de uma
RC.

## Fluxo de trabalho

1. **Busque** com `pesquisar_respostas_sp`, começando por termos do jargão fiscal paulista (o vocabulário é o do
   RICMS/2000: "crédito outorgado", "substituído tributário", "diferimento", "CADESP", "MVA").
2. **Abra a ficha** das respostas promissoras com `obter_resposta_sp(identificador=...)`, e `texto=true` para relato e
   interpretação.
3. **Confira a situação** antes de citar (ver abaixo — é o erro mais caro possível aqui).
4. **Cite** número, data e link (`url`), e distinga o que a RC decidiu do que você está extrapolando.

## Como pesquisar

`pesquisar_respostas_sp(texto="credito outorgado transporte")`

| Objetivo | Chamada |
|---|---|
| Busca livre (acentos são ignorados) | `pesquisar_respostas_sp(texto="substituicao tributaria autopecas")` |
| Frase exata | `pesquisar_respostas_sp(texto='"armazem geral"')` |
| Vários termos, frase entre eles | `pesquisar_respostas_sp(texto='transferencia "mesmo titular" credito')` |
| Ficha de uma resposta | `obter_resposta_sp(identificador="RC 33903/2026")` |
| Texto integral | `obter_resposta_sp(identificador="RC 33903/2026", texto=true)` |
| Respostas posteriores sobre o mesmo assunto | `respostas_sp_posteriores(identificador="RC 25909/2022")` |
| Só as **não modificadas pela SEFAZ** (não é o mesmo que "atuais") | `pesquisar_respostas_sp(texto="difal", situacao="vigente")` |
| Só as sem efeitos | `listar_respostas_sp(situacao="sem-efeitos")` |
| Recorte de período | `pesquisar_respostas_sp(texto="arla 32", ano_de=2020, ano_ate=2026)` (ou `desde`/`ate`, AAAA-MM-DD, pela data do ato) |
| Quem citou uma norma | `respostas_sp_por_norma(norma="artigo 313-W")` |
| Um número e suas modificativas | `listar_respostas_sp(numero=25909)` |
| Restringir a um campo | `pesquisar_respostas_sp(texto="paletes", campo="ementa")` (ou `assunto`, `relato`, `interpretacao`, `corpo_integral`, `normas_citadas`, `texto_sem_efeitos`) |
| Filtros | `tributo="ICMS"` (ou `ITCMD`, `IPVA`, `ITBI`), `tema="Crédito"` |
| Mais recentes primeiro | `pesquisar_respostas_sp(texto="nff produtor rural", ordem="recente")` |
| Panorama de temas | `temas_respostas_sp(ano_de=2025, ano_ate=2025)` |
| O que a base cobre | `cobertura_respostas_sp()` |

Paginação: `por_pagina` (padrão 10, até 20) e `pagina` (até 10). `listar_respostas_sp` usa só filtros (sem texto) e
exige ao menos um.

**Como a lista é montada.** Quem casou com TODAS as palavras vem primeiro; se faltarem resultados, entram respostas com
PARTE das palavras, por relevância (a palavra rara pesa mais), e a resposta declara isso no campo `busca_ampla` — **diga
isso ao usuário**. Sem `busca_ampla`, a lista é de casamentos exatos. Dentro de cada grupo sobe a resposta que reúne as
palavras **num mesmo trecho** (pontuação por passagem; o `trecho` de cada resultado mostra onde casou).
`estrito=true` devolve só os completos; `amplo=true` força a ampla; aspas e número de RC pedem exatidão.

**Busca híbrida (padrão).** Os três primeiros vêm da busca por palavras; do quarto em diante a lista funde a busca por
palavras com a busca semântica (ementa, relato, interpretação). Cada resposta diz no campo `via` se veio por `bm25`,
`vetor` ou `bm25+vetor`; um resultado só por `vetor` não contém necessariamente as palavras da pergunta. `modo="bm25"`
desliga. Se nenhuma resposta contém nenhuma das palavras, a lista sai vazia.

Quando a busca vier vazia, o problema costuma ser vocabulário: tente o termo técnico do regulamento ("substituído
tributário" e não "quem comprou com ST"), ou busque pelo artigo com `respostas_sp_por_norma`.

## Situação da resposta: o ponto crítico

**361 respostas da base estão sem efeitos**, substituídas por uma resposta modificativa. Citar uma delas como se valesse
é o pior erro possível nesta base, porque o texto lê como qualquer outra RC — só o campo `situacao` denuncia. A
resposta marca `sem_efeitos` e traz nos `avisos` o **SEM EFEITOS** e a resposta que a substituiu (`modificada_por`);
ao encontrar uma, vá à modificativa, que é o entendimento atual. Em `RC 93/2013` e `RC 1019/2012` a SEFAZ marcou a
situação sem preencher o campo da substituta: o aviso sai igual, e a ficha aponta o número que a própria ementa cita
ou manda procurar a modificativa com `listar_respostas_sp(numero=...)`.

**"Vigente" aqui significa só "a SEFAZ não a modificou".** É o único dado de situação que a fonte publica: não existe
campo que registre que a norma interpretada mudou depois da resposta. Muitas das marcadas `Vigente` são de 2012 a 2018 —
entre elas as que discutem o desenho da substituição tributária por artigo 313-* do RICMS/2000, redações alteradas
várias vezes desde então. Por isso cada resposta traz `idade_anos`, e as de 5 anos ou mais levam aviso de idade na
lista e na ficha: é marca de **idade**, não afirmação de superação. Ao citar uma resposta antiga, confira o artigo no
RICMS/2000 e diga ao usuário que a conferência é necessária.

Particularidades herdadas da própria SEFAZ:

- Na página de uma RC modificada, a SEFAZ publica **o texto novo no topo** e o antigo abaixo: `ementa`, `relato` e
  `interpretacao` trazem o texto que vale hoje; o revogado fica em `texto_sem_efeitos`. Ele **é pesquisável**, à parte:
  a busca mostra primeiro o que vale, depois o que caiu, e **cada achado desses sai marcado**
  (`so_no_texto_sem_efeitos`: o termo buscado aparece SÓ no texto que perdeu efeito); o campo
  `casaram_so_no_texto_sem_efeitos` diz quantas respostas trazem o termo no teor derrubado. Para procurar só nele,
  `campo="texto_sem_efeitos"`; para lê-lo, `obter_resposta_sp(identificador=..., texto=true)`.
- O portal nem sempre marca a original quando emite uma modificativa. Antes de citar, rode
  `listar_respostas_sp(numero=25909)`: ele lista a original e todas as `M1`/`M2` do mesmo número (a ficha também
  mostra o mesmo número-base, em `mesmo_numero`).
- Há atos cujo objeto é **revogar** uma RC anterior que não está na base (anterior a 2012 ou nunca publicada): a base
  mostra o ato que revoga e **não tem como mostrar o que foi revogado** — diga isso, sem supor o teor.
- Campo `tributo` vazio (43 registros) **não** é marca de revogação — é ementa fora do padrão `TRIBUTO – tema`.

## Valor jurídico

Uma resposta de consulta **aproveita ao consulente** que a formulou (art. 520 do RICMS/2000).
Não é norma geral e não vincula terceiros. O que ela oferece é a interpretação oficial da Consultoria Tributária sobre aquele ponto — forte como
argumento e como previsão de conduta do fisco, mas não como fundamento autônomo. Verifique se a legislação mudou desde a
data da resposta.

## Limite declarado: esta base não sabe nada sobre a vigência das normas que cita

`normas_citadas` está preenchido em quase todas as respostas, e `respostas_sp_por_norma` acha quem citou cada
remissão, mas nenhuma vem com situação de vigência e não há base de legislação paulista para cruzar. A grafia é a do
texto da resposta, não normalizada: a mesma lei aparece como `Lei 6.374/89` e `Lei 6.374/1989` — ao contar quem citou
uma norma, tente as duas formas. Ao citar uma RC, diga **o que a SEFAZ disse naquela data**, sem afirmar que o
dispositivo continua com a mesma redação; aponte o RICMS/2000 e as Portarias CAT no `legislacao.fazenda.sp.gov.br`.
Para normas **federais** citadas (LC 87/1996, LC 116/2003, LC 123/2006, Constituição), use
`orbita-fiscal:legislacao-federal-planalto`.

## O que a base não cobre

- **Nada anterior a 2012.** O portal removeu do índice as RCs mais antigas.
- **Só o que a SEFAZ publicou.** Cerca de metade dos números da sequência nunca foi ao ar — se o usuário citar um número
  ausente, diga que ele não consta da base publicada, em vez de supor teor.
- **O consulente nunca é identificado** ("a Consulente").
- 449 respostas antigas em texto corrido: o corpo fica em `corpo_integral`, sem relato/interpretação separados.
- Respostas publicadas depois da última carga (`cobertura_respostas_sp()`).

## O recente que não coube na lista

O ranqueamento por relevância é **cego à data**. Por isso a resposta traz `anexo_recentes` (as mais novas bem
ranqueadas que ficaram fora; a lista principal **não** é reordenada; `sem_anexo=true` omite), a `cauda` (os candidatos
seguintes, uma linha cada; `sem_cauda=true` omite) e `mais_recente`, com a resposta mais nova que casou com todas as
palavras e onde ela está. `ordem="recente"` / `ordem="antiga"` ordenam por data.
