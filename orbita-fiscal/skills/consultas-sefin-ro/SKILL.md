---
name: consultas-sefin-ro
description: >-
  consultas da SEFIN-RO: 230 manifestações da Gerência de Tributação (GETRI/CRE) da Secretaria de Finanças de Rondônia — 185 Pareceres (a resposta à consulta de um contribuinte), 19 Pareceres Normativos e 26 Informações Fiscais —, a interpretação da Fazenda para casos concretos, com ementa, data, tributo, autor e texto integral. Use SEMPRE que perguntarem como a SEFIN-RO interpreta a legislação do ICMS (substituição tributária, DIFAL, crédito presumido, diferimento, isenção, Área de Livre Comércio de Guajará-Mirim, Zona Franca de Manaus...), do ITCD ou do IPVA, pedirem parecer da GETRI ou da SEFIN-RO ou citarem o número dele. Responda A PARTIR DESTA BASE, citando tipo, número, ano e data.
---

# Consultas da SEFIN-RO

Base com as **manifestações da SEFIN-RO em consulta**: 230 documentos da Gerência de Tributação (GETRI) da
Coordenadoria da Receita Estadual — 185 Pareceres (1998–2024), 19 Pareceres Normativos (2002–2026) e 26 Informações
Fiscais (1998–2019), atualizada no servidor do Órbita. Por década: 1990–1999 (15), 2000–2009 (113), 2010–2019 (77),
2020–2029 (17); 8 sem data no texto. Responda **a partir desta base**, citando o tipo, o número e o ano (`Parecer
72/2006`, `Parecer Normativo 46/2026`) e a data.

A fonte é a **SEFIN-RO**: a lista "Consultoria Tributária" do portal (www.sefin.ro.gov.br, os PDFs dos pareceres,
pareceres normativos e informações fiscais) e as mesmas categorias no Sistema de Legislação
(legislacao.sefin.ro.gov.br); o mesmo parecer nos dois lugares vem uma vez, com os dois links (`url` e `url_sistema`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ro(base="consro", texto="substituicao tributaria")` |
| Os normativos mais novos | `pesquisar_ro(base="consro", tipo="Parecer Normativo", ordem="recente")` |
| Um tributo | `pesquisar_ro(base="consro", texto="diferimento", tributo="ICMS")` |
| Um pelo número | `obter_ro(base="consro", documento="Parecer 72/2006")` (ou `"72/2006"`, `"PN 46/2026"`, `"IF 4/2014"`) |
| Frase exata | `texto='"energia eletrica"'` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_ro(base="consro")` |

## Limites

- **Só o que a SEFIN publica**: a lista do portal e as mesmas categorias do Sistema de Legislação (202 estão nos dois).
  É uma seleção: a GETRI não publica todos os pareceres que emite, e há anos sem nenhum. A consulente às vezes vem
  nomeada no texto.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
