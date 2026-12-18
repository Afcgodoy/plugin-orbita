---
name: acordaos-tarf-pi
description: >-
  acórdãos do TARF do Piauí (Tribunal Administrativo de Recursos Fiscais, SEFAZ-PI), o contencioso administrativo tributário piauiense: 2.975 acórdãos das Câmaras e do Tribunal Pleno, inteiro teor de 2017 a 2026, com número, órgão, recurso, auto de infração, partes, relator, sessão e desfecho. Use SEMPRE que perguntarem como o TARF do Piauí decide um tema de ICMS, pedirem acórdão, ementa ou precedente do Tribunal, citarem número de acórdão (114/2026) ou de auto, perguntarem sobre recurso voluntário, reexame necessário ou recurso de revista, ou tratarem de antecipação parcial, exclusão do Simples Nacional, crédito fiscal, omissão de saídas, levantamento de estoque, nulidade ou multa no Piauí. Responda A PARTIR DESTA BASE, citando número, órgão, data e relator.
---

# Acórdãos do TARF do Piauí

Base com os **acórdãos do Tribunal Administrativo de Recursos Fiscais (TARF) do Piauí**: 2.975 acórdãos — 1ª Câmara
(1.553), 2ª Câmara (1.213), Pleno (209). Por recurso: Recurso Voluntário (2.482), Reexame Necessário (220), Recurso
Voluntário e Reexame Necessário (165), Recurso de Revista (108). A base é atualizada no servidor do Órbita a partir do
Portal da Legislação da SEFAZ-PI: `cobertura_pi(base="tarfpi")` dá os números do dia. Responda **a partir desta
base**. Cite sempre o número com o órgão (`Acórdão 195/2024 (Pleno)`), a data da sessão e o relator — é o que permite
ao usuário localizar o original.

A fonte é a **SEFAZ-PI**: os PDFs do tipo "Acórdão" do Portal da Legislação (inteiro teor, de 2018 a 2026); cada ficha
traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pi(base="tarfpi", texto="antecipacao parcial")` |
| Frase exata | `pesquisar_pi(base="tarfpi", texto='"exclusao do simples nacional"')` |
| Excluir termo | `pesquisar_pi(base="tarfpi", texto="multa", sem=["nulidade"])` |
| Um período | `pesquisar_pi(base="tarfpi", texto="decadencia", ano="2022-2025")` |
| Só o Pleno | `pesquisar_pi(base="tarfpi", texto='"recurso de revista"', orgao="Pleno")` |
| Uma Câmara | `pesquisar_pi(base="tarfpi", texto="nulidade", orgao="2ª Câmara")` |
| Pelo recurso | `pesquisar_pi(base="tarfpi", texto="credito", recurso="Reexame Necessário")` |
| Pelo resultado do recurso | `pesquisar_pi(base="tarfpi", texto="credito", resultado="provido")` |
| Pelo resultado do lançamento | `pesquisar_pi(base="tarfpi", texto="estoque", lancamento="improcedente")` |
| Um auto de infração | `pesquisar_pi(base="tarfpi", auto="120089630034049")` |
| Uma parte | `pesquisar_pi(base="tarfpi", parte="Agropecuaria")` |
| Um acórdão pelo número | `obter_pi(base="tarfpi", documento="Acórdão 195/2024 (Pleno)")` ou `pesquisar_pi(base="tarfpi", numero="195", ano="2024")` |

## Cronologia

1. **Informe a data da sessão** e a norma da época: o RICMS de 2023 (Decreto 21.866) substituiu o Decreto 13.500/2008,
   que os acórdãos citam para os fatos até 07/03/2023 — confira a redação da época em `orbita-fiscal:legislacao-tributaria-piaui`.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **Não há acórdãos antes de 2018** no portal (os do antigo Conselho de Contribuintes não foram publicados).

## Limites

- **O texto é o PDF publicado pela SEFAZ-PI.** Número, órgão, partes, relator, data e desfecho saem do próprio texto.
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
