---
name: acordaos-tate-ac
description: >-
  acórdãos do TATE/AC (Tribunal Administrativo de Tributos Estaduais do Acre, SEFAZ-AC) e do antigo CONCEA (Conselho de Contribuintes do Estado do Acre), a 2ª instância do contencioso administrativo tributário acreano: 1.260 acórdãos (CONCEA 2010–2021 (597), TATE 2024–2026 (663)), com número, órgão, processo, auto de infração, recurso, partes, relator, sessão, desfecho e votação.
---

# Acórdãos do TATE/AC (e do antigo CONCEA)

Base com os **acórdãos de 2ª instância do contencioso administrativo tributário do Acre**: 1.260 acórdãos, atualizada
no servidor do Órbita. Por órgão: Conselho de Contribuintes do Estado do Acre (CONCEA) — 597 acórdãos de 2010 a 2021;
Tribunal Administrativo de Tributos Estaduais (TATE) — 663 acórdãos de 2024 a 2026. Por recurso: Recurso Voluntário
(1.185), Pedido de Reconsideração (25), Recurso de Ofício (22), Recurso de Revista (6), Embargos de Declaração (3),
Recurso Voluntário e Agravo (1). Responda **a partir desta base**. Cite sempre o número (`Acórdão 266/2025`), o órgão, a
data da sessão e o relator — é o que permite ao usuário localizar o original.

A fonte é a **SEFAZ-AC**: os PDFs da aba "Acórdãos" da página do TATE no site da Secretaria da Fazenda
(sefaz.ac.gov.br), por ano; cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ac(base="tateac", texto="substituicao tributaria")` |
| Frase exata | `texto='"area de livre comercio"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Um órgão | `texto="nulidade", orgao="TATE"` (ou `orgao="CONCEA"`) |
| Pelo recurso | `pesquisar_ac(base="tateac", recurso="Pedido de Reconsideração", ordem="recente")` |
| Pelo resultado do recurso | `texto="antecipacao", resultado="provido"` |
| Um processo (todos os acórdãos dele) | `pesquisar_ac(base="tateac", processo="2019/81/35865")` ou `obter_ac(base="tateac", documento="2019/81/35865")` |
| Um auto de infração | `pesquisar_ac(base="tateac", auto="9701")` (só os algarismos) ou `obter_ac(base="tateac", documento="auto 09.701/2017")` |
| Uma parte (a recorrente) | `pesquisar_ac(base="tateac", parte="Churrascaria Estrela")` |
| Um relator | `texto="decadencia", relator="Hilton"` |
| Um acórdão pelo número | `obter_ac(base="tateac", documento="Acórdão 266/2025")` (ou `"266/2025"`) ou `pesquisar_ac(base="tateac", numero="266", ano="2025")` |

## Limites

- **Quase todos os PDFs são digitalizados** e foram lidos por OCR (1.117 acórdãos): nomes, números e datas podem ter
  erro de leitura — confira no PDF (`url`).
- **O número, o ano, o processo e a parte vêm do nome do arquivo**; a ementa, o recurso, o desfecho, a votação, o
  relator, o presidente, a data da sessão, o auto de infração (373 fichas) e a decisão da DIAT são lidos do texto:
  confira no texto. 50 acórdãos vêm sem a data da sessão (o OCR não a leu): ficam fora do `ano` e da ordem por data, e a
  busca por palavra os alcança. 26 vêm sem ementa (7 PDFs de 2018 estão corrompidos no site e trazem só o que o nome do
  arquivo diz).

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
