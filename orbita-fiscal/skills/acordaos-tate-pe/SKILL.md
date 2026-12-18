---
name: acordaos-tate-pe
description: >-
  acórdãos do TATE de Pernambuco (Tribunal Administrativo Tributário do Estado, SEFAZ-PE), o contencioso administrativo tributário pernambucano: 19.047 acórdãos das Turmas Julgadoras e do Tribunal Pleno — 2.806 com inteiro teor (2021–2024) e 16.241 pela ementa do ementário (1998–2020) —, com número, órgão, recurso, processo, auto, partes, relator, sessão e desfecho. Use SEMPRE que perguntarem como o TATE decide um tema de ICMS, ITCMD ou IPVA de Pernambuco, pedirem acórdão, ementa ou precedente do Tribunal, citarem número de acórdão (68/2022) ou de processo, perguntarem sobre recurso ordinário, reexame necessário ou recurso especial, ou tratarem de PRODEPE, antecipação tributária, omissão de saídas, levantamento de estoque, crédito indevido, restituição, nulidade ou multa em PE.
---

# Acórdãos do TATE de Pernambuco

Base com os **acórdãos do Tribunal Administrativo Tributário do Estado (TATE) de Pernambuco**: 19.047 acórdãos —
Pleno (6.502), 2ª TJ (3.341), 1ª TJ (3.039), 3ª TJ (2.347), 5ª TJ (1.999), 4ª TJ (1.750), 1ª Instância (19). Por
recurso: Recurso Ordinário (2.866), Reexame Necessário (1.591), Consulta (1.509), Recurso Voluntário (586), Recurso
Especial (491), Recurso Ordinário e Reexame Necessário (224), Pedido de Revisão (173). A base é atualizada toda semana
no servidor do Órbita (as bibliotecas do TATE no site da SEFAZ-PE): `cobertura_pe(base="tatepe")` dá os números do
dia. Responda **a partir desta base**. Cite sempre o número com o órgão (`Acórdão 68/2022 (1ª TJ)`), a data da sessão
e o relator — é o que permite ao usuário localizar o original.

A fonte é a **SEFAZ-PE**: os PDFs das bibliotecas "Acórdãos de Turmas" e "Acórdãos do Pleno" do TATE (inteiro teor de
2021 a 2024, e alguns de 2026) e os ementários do TATE (1998–2012 e 2013–2024); cada ficha traz o link do original
(`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_pe(base="tatepe", texto="antecipacao tributaria")` |
| Frase exata | `pesquisar_pe(base="tatepe", texto='"levantamento quantitativo" estoque')` |
| Excluir termo | `pesquisar_pe(base="tatepe", texto="multa", sem=["prodepe"])` |
| Um período | `pesquisar_pe(base="tatepe", texto="decadencia", ano="2021-2024")` |
| Só o Pleno | `pesquisar_pe(base="tatepe", texto='"recurso especial"', orgao="Pleno")` |
| Uma Turma | `pesquisar_pe(base="tatepe", texto="nulidade", orgao="2ª TJ")` |
| Pelo recurso | `pesquisar_pe(base="tatepe", texto="restituicao", recurso="Reexame Necessário")` |
| Pelo resultado do recurso | `pesquisar_pe(base="tatepe", texto="credito", resultado="provido")` |
| Pelo resultado do lançamento | `pesquisar_pe(base="tatepe", texto="estoque", lancamento="improcedente")` |
| Só o inteiro teor (2021–2024) | `pesquisar_pe(base="tatepe", texto="prodepe", fonte="inteiro teor")` |
| Um processo (Turma, Pleno) | `pesquisar_pe(base="tatepe", processo="00.761/21-4")` |
| Um auto de infração | `pesquisar_pe(base="tatepe", auto="2017.000004941149-61")` |

## Cronologia

1. **Informe a data da sessão** e a norma da época: o RICMS de 2017 (Decreto 44.650) substituiu o Decreto 14.876/1991,
   que os acórdãos antigos citam — confira a redação da época em `orbita-fiscal:legislacao-tributaria-pernambuco`
   (`referencia_legislacao_pe` com `historico=true`).
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **2025 não está publicado** no site do TATE; de 1998 a 2020, só a ementa.

## Limites

- **O texto é o PDF publicado pela SEFAZ-PE** (ou a entrada do ementário). Número e órgão saem do nome do arquivo e do
  cabeçalho; partes, relator e data, do próprio texto.
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
