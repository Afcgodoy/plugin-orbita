---
name: acordaos-cerf-ap
description: >-
  acórdãos do CERF/AP (Conselho Estadual de Recursos Fiscais do Amapá, SEFAZ-AP), a 2ª instância do contencioso administrativo tributário amapaense: 709 acórdãos de 2011 a 2026, com número, recurso, processo, auto de infração ou notificação de lançamento, partes, relator, data do julgamento, desfecho, votação e a situação da decisão da JUPAF. Use SEMPRE que perguntarem como o CERF decide um tema de ICMS ou IPVA no Amapá, pedirem acórdão, ementa ou precedente do CERF, citarem número de acórdão (14/2024), de processo ou de auto de infração, perguntarem sobre recurso voluntário, recurso de ofício ou embargos, ou tratarem de substituição tributária, antecipação, DIFAL, crédito, decadência, nulidade, multa ou regime especial no Amapá. Responda A PARTIR DESTA BASE, citando número, data e relator.
---

# Acórdãos do CERF/AP

Base com os **acórdãos do Conselho Estadual de Recursos Fiscais do Amapá (CERF)**: 709 acórdãos de 2011 a 2026,
atualizada no servidor do Órbita. Por recurso: Recurso de Ofício (203), Recurso Voluntário (152), Recurso Voluntário e
de Ofício (25), Embargos de Declaração (10), Pedido de Reconsideração (3). Por desfecho: não provido (225), provido
(91), provido em parte (36), não conhecido (24), anulado (15). Responda **a partir desta base**. Cite sempre o número
(`Acórdão CERF 14/2024`), a data do julgamento e o relator — é o que permite ao usuário localizar o original.

A fonte é a **SEFAZ-AP**: os arquivos da pasta pública dos acórdãos do CERF no SIGDOC (sigdoc.ap.gov.br, "Acórdãos /
POR ANO", 2011–2026); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ap(base="cerfap", texto="decadencia")` |
| Frase exata | `texto='"extincao pelo pagamento"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2020-2026"` |
| Pelo recurso | `texto="nulidade", recurso="Recurso de Ofício"` |
| Pelo desfecho | `texto="antecipacao", resultado="provido"` |
| Pela espécie do lançamento | `pesquisar_ap(base="cerfap", especie="Notificação de Lançamento", ordem="recente")` |
| Um processo (e a decisão da JUPAF em `orbita-fiscal:decisoes-jupaf-ap`) | `pesquisar_ap(base="cerfap", processo="0174822019-5")` |
| Um auto de infração | `pesquisar_ap(base="cerfap", auto="0634/2019-99")` |
| Uma parte (o contribuinte) | `pesquisar_ap(base="cerfap", parte="Direcional Engenharia")` |
| Um relator | `texto="icms", relator="Francisco Rocha"` |
| Um acórdão pelo número | `obter_ap(base="cerfap", documento="Acórdão CERF 14/2024")` (ou `"14/2024"`) |

## Limites

- **Acórdãos de 2011 a 2026** publicados no SIGDOC: até 2022, o PDF do acórdão (uma página: cabeçalho, ementa, a
  decisão, os participantes); de 2023 em diante, a página recortada do Diário Oficial (a ficha é o acórdão do número do
  arquivo; os outros atos da página ficam fora).
- **305 acórdãos vêm sem texto**: os em Word (2011 a ~2019), que o SIGDOC entrega vazios, e os poucos cujo PDF
  publicado traz outro acórdão. A ficha diz o número, o ano e a parte (do nome do arquivo) e avisa (⚠); a busca por
  palavra só os alcança pela parte. 305 acórdãos ficam sem data: `ano` os alcança pelo ano do número; a ordem por data,
  não.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
