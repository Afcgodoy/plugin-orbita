---
name: solucoes-consulta-sefaz-ma
description: >-
  Soluções de Consulta da SEFAZ-MA (Secretaria da Fazenda do Maranhão): 65 respostas do Corpo Técnico para a Tributação (CEGAT/COTET) a consultas de contribuintes, as que a SEFAZ publicou no portal (2023 a 2025), com número, data, ementa, a consulta, a resposta e os dispositivos legais. Use SEMPRE que perguntarem como a Fazenda do Maranhão interpreta a legislação, qual a posição da SEFAZ-MA, pedirem solução de consulta ou consulta tributária do Maranhão, ou tratarem de ICMS, substituição tributária, MVA, isenção, redução de base, crédito ou FUMACOP no MA. A resposta vale para o caso concreto, sob a norma da época: confira a legislação vigente em legislacao-tributaria-maranhao. Responda A PARTIR DESTA BASE, citando número e data.
---

# Soluções de Consulta da SEFAZ-MA

Base com as **Soluções de Consulta da SEFAZ-MA**: 65 respostas do Corpo Técnico para a Tributação (CEGAT/COTET) a
consultas de contribuintes — ICMS (56), FUMACOP e ICMS (3), ITCD (3), ICMS e taxa (2), taxa (1). Por ano: 2023 (10),
2024 (30), 2025 (25). É a interpretação da Fazenda do Maranhão, em resposta à consulta de um contribuinte. A base é
atualizada toda semana no servidor do Órbita: `cobertura_ma(base="consma")` dá os números do dia. Responda **a partir
desta base**, citando o número (`Solução de Consulta 22/2025`) e a data.

A fonte é a **SEFAZ-MA**: os PDFs da categoria "Solução de Consulta" da tela Legislação Tributária do portal
(portal-sgc.sefaz.ma.gov.br), publicados sem o nome do consulente; cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ma(base="consma", texto="substituicao tributaria pneumaticos")` |
| Frase exata | `pesquisar_ma(base="consma", texto='"mva ajustada"')` |
| Excluir termo | `pesquisar_ma(base="consma", texto="isencao", sem=["energia"])` |
| Um tributo | `pesquisar_ma(base="consma", texto="credito", tributo="ICMS")` |
| Um período | `pesquisar_ma(base="consma", texto="energia", ano="2023-2024")` |
| Uma solução pelo número | `pesquisar_ma(base="consma", numero="22", ano="2025")` ou `obter_ma(base="consma", documento="Solução de Consulta 22/2025")` |
| Os mais novos primeiro | `pesquisar_ma(base="consma", texto="isencao", ordem="recente")` |
| O que a base cobre | `cobertura_ma(base="consma")` |

## Hierarquia

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época (Lei 7.799/2002, art. 187 e ss.;
  RICMS, Decreto 19.714/2003). Confira o dispositivo em `orbita-fiscal:legislacao-tributaria-maranhao` antes de aplicar e diga ao
  usuário a data da solução. Entendimento novo da SEFAZ prevalece sobre a solução antiga; a **consulta ineficaz** (a
  ementa diz) não vincula.
- **Não vincula o Judiciário nem o contencioso**: o TARF pode decidir de outro modo (`orbita-fiscal:acordaos-tarf-ma`).

## Limites

- **Só as Soluções de Consulta que a SEFAZ-MA publicou no portal** (2023 a 2025), sem o nome do consulente: o que não
  foi publicado não está aqui.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
