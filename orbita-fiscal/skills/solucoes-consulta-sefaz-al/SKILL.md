---
name: solucoes-consulta-sefaz-al
description: >-
  Soluções de Consulta da SEFAZ-AL (Secretaria da Fazenda de Alagoas): 289 pareceres de 2005 a 2026 da Gerência (antes Diretoria) de Tributação em consultas de contribuintes, com o número do parecer, a data, o tributo, a ementa, a resposta (a conclusão do parecer) e o texto integral, anonimizados pela SEFAZ. Use SEMPRE que perguntarem como a Fazenda de Alagoas interpreta a legislação, qual a posição da SEFAZ-AL, pedirem parecer ou consulta fiscal de Alagoas, ou tratarem de ICMS, ITCD, IPVA, FECOEP, substituição tributária, antecipado, crédito presumido, isenção, regime especial ou benefício fiscal em AL. A resposta vale para o caso concreto, sob a norma da época: confira a legislação vigente em legislacao-tributaria-alagoas. Responda A PARTIR DESTA BASE, citando número e data do parecer.
---

# Soluções de Consulta da SEFAZ-AL

Base com as **Soluções de Consulta da SEFAZ-AL**: 289 pareceres de **08/2005 a 10/2026** — ICMS (267), ITCD (9),
(não identificado) (7), IPVA (3), taxas (3) —, atualizada toda semana no servidor do Órbita. É a interpretação da
Fazenda de Alagoas, em resposta à consulta de um contribuinte. Responda **a partir desta base**, citando o número do
parecer (`Parecer GTR 76/2021`) e a data.

A fonte é o portal **GCS da SEFAZ-AL** (gcs2.sefaz.al.gov.br), coletado inteiro; cada ficha traz o link do documento
no portal (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_al(base="consal", texto="fecoep combustiveis")` |
| Frase exata | `texto='"credito presumido"'` |
| Um tributo | `texto="isencao", tributo="IPVA"` |
| Confirmar que o tema não existe | `texto='"cartao de credito"', estrito=true` (sem o recuo à busca ampla) |
| Um período | `texto="substituicao tributaria", ano="2023-2026"` |
| Um parecer pelo número | `pesquisar_al(base="consal", numero="76")` (todos os anos) ou `obter_al(base="consal", documento="Parecer GTR 76/2021")` |
| O que reviu ou anulou um parecer | `pesquisar_al(base="consal", texto='"454/2025"')` (os pareceres posteriores que o citam) |
| Os mais novos primeiro | `texto="antecipado", ordem="recente"` |
| O que a base cobre (por ano, tributo) | `cobertura_al(base="consal")` |

## Hierarquia

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época: orienta, mas a legislação pode ter
  mudado depois — confira o dispositivo em `orbita-fiscal:legislacao-tributaria-alagoas`.
- **Não vincula o Judiciário nem o contencioso**: o CTE/TATE pode decidir de outro modo (`orbita-fiscal:acordaos-cte-al`), e decisão
  posterior do STF ou do STJ supera o parecer (ITCD sobre PGBL/VGBL, por exemplo).
- **Um parecer posterior pode anular, rever ou ratificar o anterior.** A ficha avisa quando a base tem o posterior
  (**⚠ anulado pelo Parecer GTR 43/2026**; o carimbo "PARECER NULO" no alto do documento também). Antes de citar um
  parecer, procure o número dele entre aspas (`texto='"454/2025"'`) para achar o que o reviu.

## Limites

- **O texto é o PDF publicado no portal**, em geral anonimizado pela SEFAZ (xxxx no lugar do consulente, do processo,
  do endereço e, muitas vezes, do próprio número do parecer; alguns poucos saíram sem a anonimização). O número vem
  então do nome do arquivo do portal ("PAR 43-26"); quando o cabeçalho traz o número, vale o do cabeçalho. Quando o
  cabeçalho e o arquivo divergem, ou quando o ano do número não bate com a data (o arquivo "PAR 278-24" de um parecer
  de 2025), a ficha avisa; quando falta nos dois, o identificador é "Parecer sem número (data)". O despacho que
  esclarece um parecer leva o número dele, com "(despacho)" no identificador. Há números repetidos na fonte: a ficha
  avisa — cite pelo processo e pela data.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
