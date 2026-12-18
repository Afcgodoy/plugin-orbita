---
name: consultas-sefaz-pi
description: >-
  consultas da SEFAZ-PI: 661 pareceres da UNATRI (Unidade de Administração Tributária) em resposta a consultas e pedidos de contribuintes, 2001 a 2025 — a interpretação da Fazenda do Piauí para casos concretos, com assunto, conclusão, data e texto integral. Use SEMPRE que perguntarem como a SEFAZ-PI interpreta a legislação do ICMS, IPVA ou ITCMD (diferimento, antecipação parcial, substituição tributária, crédito fiscal, regime especial, isenção...), pedirem parecer ou consulta da SEFAZ-PI ou citarem o número dela. Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Consultas da SEFAZ-PI

Base com os **pareceres da SEFAZ-PI em consultas** (UNATRI — Unidade de Administração Tributária; nos antigos, DATRI):
661 pareceres. Por ano: 2001 (28), 2002 (40), 2003 (56), 2004 (54), 2005 (66), 2006 (94), 2007 (22), 2008 (137), 2009
(56), 2014 (26), 2022 (2), 2023 (25), 2024 (25), 2025 (3). A base é atualizada no servidor do Órbita a partir do Portal
da Legislação da SEFAZ-PI: `cobertura_pi(base="conspi")` dá os números do dia. Responda **a partir desta base**,
citando o número e o ano (`Consulta 372/2023`) e a data.

A fonte é a **SEFAZ-PI**: os PDFs do tipo "Consulta" do Portal da Legislação (os pareceres da UNATRI, 2001 a 2025);
cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pi(base="conspi", texto="diferimento ativo")` |
| Pela conclusão do parecer | `pesquisar_pi(base="conspi", texto="credito fiscal", resposta="favorável")` |
| Por tributo | `pesquisar_pi(base="conspi", tributo="IPVA", ordem="recente")` |
| Um parecer pelo número | `obter_pi(base="conspi", documento="Consulta 372/2023")` ou `pesquisar_pi(base="conspi", numero="372", ano="2023")` |
| Frase exata | `pesquisar_pi(base="conspi", texto='"antecipacao parcial"')` |
| O que a base cobre | `cobertura_pi(base="conspi")` |

## Limites

- **Só o que a SEFAZ-PI publicou** no Portal da Legislação: 2001 a 2009, 2014 e 2022 a 2025. **Não há nada de 2010 a
  2013 nem de 2015 a 2021** no portal.
- Os pareceres recentes vêm com o interessado anonimizado ("a empresa acima qualificada") e, vários, sem data no texto:
  aí a data é a da ficha do portal (a ficha avisa).

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
