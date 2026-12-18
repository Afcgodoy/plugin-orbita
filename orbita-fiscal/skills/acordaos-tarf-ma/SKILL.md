---
name: acordaos-tarf-ma
description: >-
  acórdãos do TARF do Maranhão (Tribunal Administrativo de Recursos Fiscais, SEFAZ-MA), o contencioso administrativo tributário maranhense: 3.584 acórdãos das Câmaras Julgadoras (1ª a 3ª) e do Tribunal Pleno, publicados de 2017 a 2026, com ementa, texto integral, número, órgão, recurso, processo, auto de infração ou notificação de lançamento, contribuinte, relator, sessão e desfecho. Use SEMPRE que perguntarem como o TARF decide um tema de ICMS, ITCD ou IPVA do Maranhão, pedirem acórdão, ementa ou precedente do Tribunal, citarem número de acórdão (200093/2022) ou de processo, perguntarem sobre recurso voluntário, de ofício ou de revista, ou tratarem de omissão de receita, cartão de crédito, DIEF, Simples Nacional, diferencial de alíquota, FUMACOP, nulidade ou multa no MA.
---

# Acórdãos do TARF do Maranhão

Base com os **acórdãos do Tribunal Administrativo de Recursos Fiscais (TARF) do Maranhão**: 3.584 acórdãos — 1ª CJ
(1.162), 2ª CJ (1.133), 3ª CJ (1.062), Pleno (204). Por recurso: Recurso Voluntário (2.401), Recurso de Ofício (787),
Recurso de Revista (226), Recurso de Ofício e Voluntário (135), Revisão de Ofício (1). Por ano da sessão: 2016 (3),
2017 (414), 2018 (464), 2019 (369), 2020 (232), 2021 (314), 2022 (430), 2023 (240), 2024 (462), 2025 (489), 2026
(162). A base é atualizada toda semana no servidor do Órbita (as páginas de acórdãos do TARF no portal da SEFAZ-MA):
`cobertura_ma(base="tarfma")` dá os números do dia. Responda **a partir desta base**. Cite sempre o número com o órgão
(`Acórdão 200093/2022 (3ª CJ)`), a data da sessão e o relator — é o que permite ao usuário localizar o original.

A fonte é a **SEFAZ-MA**: os PDFs dos acórdãos que o portal publica nas páginas "Acórdãos <ano>" do TARF
(portal-sgc.sefaz.ma.gov.br); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ma(base="tarfma", texto="omissao receita cartao credito")` |
| Frase exata | `pesquisar_ma(base="tarfma", texto='"diferencial de aliquota" simples')` |
| Excluir termo | `pesquisar_ma(base="tarfma", texto="multa", sem=["dief"])` |
| Um período | `pesquisar_ma(base="tarfma", texto="decadencia", ano="2022-2026")` |
| Só o Pleno | `pesquisar_ma(base="tarfma", texto="divergencia", orgao="Pleno")` |
| Uma Câmara | `pesquisar_ma(base="tarfma", texto="nulidade", orgao="2ª CJ")` |
| Pelo recurso | `pesquisar_ma(base="tarfma", texto="combustivel", recurso="Recurso de Ofício")` |
| Pelo resultado do recurso | `pesquisar_ma(base="tarfma", texto="cartao", resultado="provido")` |
| Pelo resultado do lançamento | `pesquisar_ma(base="tarfma", texto="fumacop", lancamento="improcedente")` |
| Um processo (Câmara e Pleno) | `pesquisar_ma(base="tarfma", processo="46027/2018")` |
| Um auto de infração ou notificação | `pesquisar_ma(base="tarfma", auto="531863001120-5")` |
| Um contribuinte | `pesquisar_ma(base="tarfma", sujeito="Via Varejo")` |

## Cronologia

1. **Informe a data da sessão** e a norma da época: o RICMS vigente é o Decreto 19.714/2003 (o de 1995, Decreto
   14.744/1995, aparece nos autos antigos) — confira a redação da época em `orbita-fiscal:legislacao-tributaria-maranhao`
   (`referencia_legislacao_ma` com `historico=true`).
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **O portal publica de 2017 em diante** (4 acórdãos têm sessão anterior: os de 2016 publicados em 2017 e um "Dossiê
   Anterior" de 2006). Os anteriores a 2017 não estão no portal.

## Limites

- **O texto é o PDF publicado pela SEFAZ-MA.** Número, órgão, recurso, processo, auto, partes, relator e data saem do
  cabeçalho e das assinaturas do próprio PDF; quando o rótulo do portal traz outro número, a ficha avisa (⚠).
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
