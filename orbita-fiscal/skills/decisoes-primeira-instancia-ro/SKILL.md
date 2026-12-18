---
name: decisoes-primeira-instancia-ro
description: >-
  decisões de 1ª instância do TATE/RO (Tribunal Administrativo de Tributos Estaduais de Rondônia, SEFIN-RO): 3.008 decisões singulares de 2021 a 2026 da Unidade de Julgamento de 1ª Instância sobre a defesa do auto de infração — procedente, parcialmente procedente, improcedente ou nulo —, com número, PAT, sujeito passivo, data da autuação, recurso de ofício, ementa e julgador. Use SEMPRE que perguntarem como o julgador singular do TATE de Rondônia decide um tema de ICMS, pedirem decisão de primeira instância, citarem número de decisão ou de PAT, ou tratarem de defesa de auto de infração, substituição tributária, antecipação, DIFAL, crédito indevido, omissão de saídas ou multa em Rondônia.
---

# Decisões de 1ª instância do TATE/RO

Base com as **decisões singulares da Unidade de Julgamento de 1ª Instância do Tribunal Administrativo de Tributos
Estaduais de Rondônia (TATE/RO)**: 3.008 decisões, atualizada no servidor do Órbita. Por resultado: auto procedente
(1.503), auto improcedente (742), auto parcialmente procedente (579), auto nulo (158). Por ano: 2021 (587), 2022 (730),
2023 (523), 2024 (363), 2025 (360), 2026 (444). Responda **a partir desta base**. Cite o número (`Decisão
2022/1/748`), o PAT, a data e o julgador.

A fonte é o **site do TATE** (tate.sefin.ro.gov.br): os PDFs ligados pelas páginas "1ª Instância" de cada ano (os posts
"Decisões MM.AAAA", com o PAT e a ementa na tabela) e os da biblioteca de mídia que nenhuma página liga; cada ficha traz
o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ro(base="primro", texto="credito presumido")` |
| Frase exata | `texto='"levantamento de estoque"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Pelo resultado | `texto="diferimento", resultado="auto improcedente"` |
| Com recurso de ofício | `pesquisar_ro(base="primro", recurso_oficio="sim", ordem="recente")` |
| Um PAT (e o acórdão dele em `orbita-fiscal:acordaos-tate-ro`) | `pesquisar_ro(base="primro", processo="20222703600007")` ou `obter_ro(base="primro", documento="PAT 20222703600007")` |
| Um sujeito passivo | `pesquisar_ro(base="primro", sujeito="VOTORANTIM")` |
| Uma decisão pelo número | `obter_ro(base="primro", documento="Decisão 2022/1/748")` (ou `"2022/1/748"`) ou `pesquisar_ro(base="primro", numero="748", ano="2022")` |
| Os mais novos primeiro | `texto="substituicao tributaria", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_ro(base="primro")` |

## Hierarquia

- **É a 1ª instância administrativa** (Lei 688/1996; Regimento Interno do TATE, Decreto 9.157/2000): o julgador singular
  decide a defesa do auto de infração e **recorre de ofício** à Câmara quando a decisão é contrária à Fazenda acima da
  alçada. O contribuinte vencido tem **recurso voluntário**.
- **A decisão pode ter sido reformada**: procure o acórdão do mesmo PAT em `orbita-fiscal:acordaos-tate-ro`
  (`pesquisar_ro(base="tatero", processo="...")`) antes de citar.
- **Não vincula ninguém além do caso.**

## Limites

- **Só o que o site do TATE publica** (2021 a 2026). 143 decisões vêm da biblioteca de mídia do site, sem página de
  julgamentos que as ligue (a ficha avisa); 16 vêm sem ementa no texto nem no site e 478 sem o nome do julgador legível.
- **LGPD:** as decisões citam nomes de contribuintes (empresas e pessoas físicas; nos PDFs mais novos o site mascara
  parte deles). Pseudonimize pessoas físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
