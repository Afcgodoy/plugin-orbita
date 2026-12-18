---
name: decisoes-primeira-instancia-al
description: >-
  decisões de 1ª instância do contencioso administrativo tributário de Alagoas — o julgador singular da Coordenadoria (CJ), hoje Gerência de Julgamento (GJ) da SEFAZ-AL: 7.307 decisões de 2007 a 2026, com ementa, texto, número, data, julgador, processo, auto de infração, autuado, autuante e o resultado do lançamento. Use SEMPRE que perguntarem como a 1ª instância administrativa de Alagoas julga a impugnação de um auto de infração de ICMS, ITCD ou IPVA — omissão de saídas, cartão de crédito, crédito indevido, falta de escrituração, substituição tributária, antecipado, denúncia espontânea, decadência, nulidade, multa, benefício fiscal —, pedirem decisão singular ou citarem número de decisão (CJ 18.621/2012, GJ 74/2022) ou de processo (1500-...).
---

# Decisões de 1ª instância do contencioso tributário de Alagoas

Base com as **decisões de 1ª instância do contencioso administrativo tributário de Alagoas**: 7.307 decisões de
**06/2007 a 09/2026** — Coordenadoria de Julgamento (4.351), Gerência de Julgamento (2.932), 1ª instância (24) —,
atualizada toda semana no servidor do Órbita. É o julgador singular que decide a impugnação do auto de infração.
Responda **a partir desta base**, citando o número da decisão (`CJ 18.621/2012`, `GJ 74/2022`), a data e o julgador.

A fonte é o portal **GCS da SEFAZ-AL** (gcs2.sefaz.al.gov.br), coletado inteiro; cada ficha traz o link do documento
no portal (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_al(base="cjal", texto="omissao saidas cartao credito")` |
| Frase exata | `texto='"levantamento de caixa"'` |
| Um período | `texto="antecipado", ano="2022-2026"` |
| Pelo resultado do lançamento | `texto="falta escrituracao", lancamento="improcedente"` |
| Um processo (todas as decisões dele) | `obter_al(base="cjal", documento="1500.500359/2019")` ou `pesquisar_al(base="cjal", processo="1500.500359/2019")` |
| Um auto de infração | `pesquisar_al(base="cjal", auto="7070700001")` (só os dígitos ou como no documento) |
| Uma decisão pelo número | `obter_al(base="cjal", documento="CJ 18.621/2012")` ou `pesquisar_al(base="cjal", numero="18621")` (sem ponto, todos os anos) |
| Um contribuinte | `pesquisar_al(base="cjal", sujeito="CENCOSUD")` |
| Um julgador | `texto="decadencia", relator="Antonio Carlos"` |
| Os mais novos primeiro | `texto="denuncia espontanea", ordem="recente"` |
| O que a base cobre (por ano, órgão, lançamento) | `cobertura_al(base="cjal")` |

## Cronologia

1. **Informe a data da decisão** e a norma da época; com texto, a ordem é por relevância — para a posição atual,
   `ordem="recente"`.
2. **A Coordenadoria (CJ) virou Gerência de Julgamento (GJ)**; o julgador muda com o tempo: `relator` mostra como cada
   um decide.
3. **Multa:** vale a redação da data do fato, salvo a lei posterior mais benéfica (CTN, art. 106, II, "c").
4. **O processo** vai numa forma única (`1500-007611/2008`, com 6 dígitos no meio e o ano com 4), a mesma do CTE, e
   `auto` compara só os dígitos.
- **Não vincula ninguém além do caso**: a orientação da Fazenda está nas Soluções de Consulta
  (`orbita-fiscal:solucoes-consulta-sefaz-al`).

## Hierarquia

- **É a 1ª instância administrativa.** A decisão contrária à Fazenda acima da alçada sobe em **reexame necessário** ao
  CTE/TATE, e o contribuinte pode interpor **recurso ordinário**: antes de citar, procure o acórdão do mesmo processo
  em `orbita-fiscal:acordaos-cte-al` — por `processo` (o número como na decisão) e também por `auto` (só os dígitos), porque o CTE às
  vezes escreve o processo de outro jeito: `pesquisar_al(base="cteal", auto="<só os dígitos do auto>")`. Não achar o acórdão não
  prova que não houve recurso.

## Limites

- **O texto é o do documento publicado no portal** (PDF em quase todas): número, processo, autuado, autuante e julgador
  saem do cabeçalho do próprio documento (o julgador, quando falta o rótulo, da assinatura); a data, do fecho
  ("Maceió, dd de mês de aaaa"), da assinatura digital ou da listagem do portal. A marca d'água da assinatura digital
  (nome e CPF do julgador intercalados no texto do PDF) é retirada, e o CPF que sobra no texto vai mascarado.
- **Só o que o portal publica**, e a ausência de resultado não prova ausência de decisão.
- **LGPD:** as decisões citam nomes de autuados e de autuantes. Pseudonimize pessoas físicas em texto que circule fora
  do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
