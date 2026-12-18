---
name: acordaos-crf-pb
description: >-
  acórdãos do CRF da Paraíba (Conselho de Recursos Fiscais, SEFAZ-PB), o contencioso administrativo tributário paraibano: 7.359 acórdãos das Câmaras de Julgamento (1ª e 2ª) e do Tribunal Pleno, publicados de 2014 a 2026, com ementa, texto integral, número, órgão, recurso, processo, auto de infração, recorrente, relator, sessão e desfecho. Use SEMPRE que perguntarem como o CRF decide um tema de ICMS, ITCD ou IPVA da Paraíba, pedirem acórdão, ementa ou precedente do Conselho, citarem número de acórdão (71/2018) ou de processo, perguntarem sobre recurso voluntário, de ofício (hierárquico), embargos ou recurso especial, ou tratarem de omissão de saídas, cartão de crédito, conta mercadorias, EFD, Simples Nacional, substituição tributária, nulidade ou multa na PB.
---

# Acórdãos do CRF da Paraíba

Base com os **acórdãos do Conselho de Recursos Fiscais (CRF) da Paraíba**: 7.359 acórdãos — 1ª CJ (2.412), 2ª CJ
(2.372), Pleno (2.536). Por recurso: Recurso Voluntário (2.937), Recurso de Ofício (2.294), Recurso de Ofício e
Voluntário (1.096), Embargos de Declaração (713), Agravo (198), Recurso Especial (13). Por ano da sessão: 2015 (658),
2016 (460), 2017 (588), 2018 (696), 2019 (660), 2020 (537), 2021 (708), 2022 (698), 2023 (608), 2024 (673), 2025
(657), 2026 (373). A base é atualizada toda semana no servidor do Órbita (as páginas mais novas da legislação do site da
SEFAZ-PB, com os acórdãos do CRF): `cobertura_pb(base="crfpb")` dá os números do dia. Responda **a partir desta base**.
Cite sempre o número com o órgão (`Acórdão 71/2018 (2ª CJ)`), a data da sessão e o relator — é o que permite ao
usuário localizar o original.

A fonte é a **SEFAZ-PB**: os PDFs dos acórdãos que o site publica em Legislação › Acórdãos
(www.sefaz.pb.gov.br/legislacao/58-acordaos); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pb(base="crfpb", texto="omissao saidas cartao credito")` |
| Frase exata | `pesquisar_pb(base="crfpb", texto='"conta mercadorias" levantamento')` |
| Excluir termo | `pesquisar_pb(base="crfpb", texto="multa", sem=["efd"])` |
| Um período | `pesquisar_pb(base="crfpb", texto="decadencia", ano="2022-2026")` |
| Só o Pleno | `pesquisar_pb(base="crfpb", texto='"recurso especial"', orgao="Pleno")` |
| Uma Câmara | `pesquisar_pb(base="crfpb", texto="nulidade", orgao="2ª CJ")` |
| Pelo recurso | `pesquisar_pb(base="crfpb", texto="combustivel", recurso="Recurso de Ofício")` |
| Pelo resultado do recurso | `pesquisar_pb(base="crfpb", texto="cartao", resultado="provido")` |
| Pelo resultado do lançamento | `pesquisar_pb(base="crfpb", texto='"nota fiscal"', lancamento="improcedente")` |
| Um processo (todas as instâncias) | `pesquisar_pb(base="crfpb", processo="142.227.2014-3")` |
| Um auto de infração | `pesquisar_pb(base="crfpb", auto="93300008.09.00001562/2014-11")` |
| Uma parte (o recorrente) | `pesquisar_pb(base="crfpb", parte="Magazine Luiza")` |

## Cronologia

1. **Informe a data da sessão** e a norma da época: confira a redação do RICMS de então em
   `orbita-fiscal:legislacao-tributaria-paraiba` (`referencia_legislacao_pb(nome="RICMS-PB-Decreto-18930-1997-com-historico",
   artigo="N", historico=true)`).
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **O site publica de 2014 em diante**; os acórdãos anteriores não estão nele.

## Limites

- **O texto é o PDF publicado pela SEFAZ-PB.** Número, órgão, recurso, processo, auto, partes, relator e data saem do
  cabeçalho e do fecho ("Sala das Sessões ..., em ...") do próprio PDF; quando o título no site traz outro número, a
  ficha avisa (⚠).
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
