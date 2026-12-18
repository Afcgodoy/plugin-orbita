---
name: acordaos-cocre-to
description: >-
  acórdãos do COCRE (Conselho de Contribuintes e Recursos Fiscais do Tocantins, SEFAZ-TO), a 2ª instância do contencioso administrativo-tributário tocantinense: 2.820 acórdãos de 2015 a 2026, com número, processo, auto de infração, recurso, partes, relator, sessão, desfecho e votação. Use SEMPRE que perguntarem como o COCRE ou o CAT do Tocantins decide um tema de ICMS, ITCD ou multa formal, pedirem acórdão, ementa ou precedente do Conselho, citarem número de acórdão (054/2024), de auto de infração (2019/001779) ou de processo, perguntarem sobre reexame necessário ou recurso voluntário, ou tratarem de omissão de saídas, levantamento fiscal, crédito indevido, substituição tributária, FECOEP, TARE, decadência, nulidade do auto ou multa no Tocantins.
---

# Acórdãos do COCRE/TO

Base com os **acórdãos do Conselho de Contribuintes e Recursos Fiscais do Tocantins (COCRE)**, a 2ª instância do
Contencioso Administrativo-Tributário (CAT) da SEFAZ-TO: 2.820 acórdãos, atualizada no servidor do Órbita. Por recurso:
Recurso Voluntário (1.239), Reexame Necessário (1.235) (343 sem o recurso no cabeçalho). Responda **a partir desta
base**. Cite sempre o número (`Acórdão COCRE nº 054/2024`), a data da sessão e o relator — é o que permite ao usuário
localizar o original.

A fonte é o **portal da SEFAZ-TO**: os PDFs das páginas "Acórdãos/<ano>" do Contencioso Administrativo-Tributário
(to.gov.br/sefaz, os arquivos em central.to.gov.br); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_to(base="cocreto", texto="omissao de saidas")` |
| Frase exata | `texto='"levantamento fiscal"'` |
| Excluir termo | `texto="multa formal", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| A Segunda Câmara (de 2025 em diante) | `texto="credito", orgao="Segunda Câmara"` |
| Pelo recurso | `texto="nulidade", recurso="voluntario"` |
| Pelo resultado do recurso | `texto="decadencia", resultado="decisão reformada"` |
| Pelo resultado do lançamento | `texto="credito tributario", lancamento="nulo"` |
| Um auto de infração (e a sentença dele em `orbita-fiscal:decisoes-primeira-instancia-to`) | `pesquisar_to(base="cocreto", auto="2019/001779")` ou `obter_to(base="cocreto", documento="auto 2019/001779")` |
| Uma parte | `pesquisar_to(base="cocreto", parte="Energisa")` |
| Um relator | `texto="decadencia", relator="Konya"` |
| Um acórdão pelo número | `obter_to(base="cocreto", documento="54/2024")` (ou `"Acórdão COCRE nº 054/2024"`) |

## Limites

- **O texto é o PDF publicado pela SEFAZ-TO** (o acórdão inteiro: cabeçalho, ementa, relatório, voto, decisão). De 2021
  em diante muitos são digitalizados: 1.196 lidos por OCR (a ficha avisa; pode haver erro de leitura, inclusive nos
  nomes e no número do auto).
- **O relator** é quem assina; de 2023 em diante a assinatura sai estragada pelo carimbo e o relator é o conselheiro da
  sessão mais parecido com ela (1.058 fichas avisam, em `avisos`/`obs`); 483 vêm sem relator. Para achar um
  conselheiro, `relator` com o sobrenome.
- **Só o que a SEFAZ publica** (2015 a 2026), e a ausência de resultado não prova ausência de julgado.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
