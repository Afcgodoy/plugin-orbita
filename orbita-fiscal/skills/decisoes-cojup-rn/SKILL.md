---
name: decisoes-cojup-rn
description: >-
  decisões de 1ª instância da COJUP do Rio Grande do Norte (Coordenadoria de Julgamento de Processos Fiscais, SEFAZ-RN): 3.050 decisões do julgador fiscal sobre impugnações de autos de infração, restituições de indébito e termos de exclusão e de indeferimento do Simples Nacional (2010 a 2016), com número, PAT, interessado, julgador, data e o resultado. Use SEMPRE que perguntarem como a 1ª instância potiguar decide um tema de ICMS ou ITCD, pedirem uma decisão da COJUP, citarem o número dela ou do PAT, ou quiserem o histórico de um auto antes do recurso ao CRF. Responda A PARTIR DESTA BASE, citando número, data e julgador.
---

# Decisões de 1ª instância da COJUP do Rio Grande do Norte

Base com as **decisões da Coordenadoria de Julgamento de Processos Fiscais (COJUP) da SEFAZ-RN**, a 1ª instância do
contencioso potiguar: 3.050 decisões do julgador fiscal. Por tipo: Impugnação (2.085, 2010–2015), Restituição de
Indébito (834, 2011–2016), TISN (112, 2013–2016), TESN (19, 2014). Responda **a partir desta base**. Cite o número
(`Decisão 216/2014-COJUP`), a data e o julgador. A base é atualizada no servidor do Órbita, que confere as pastas do
site de documentos da SEFAZ-RN e carrega o que mudou.

A fonte é a **SEFAZ-RN**: os PDFs da pasta PAT/Decisões COJUP do site de documentos (impugnações, restituições de
indébito, TESN e TISN); cada ficha traz o link do original (`url`).

**Quase todos os PDFs do PAT são digitalizados**: o texto veio por OCR (o campo `avisos` da ficha diz) e pode ter erro
de leitura em nomes, números e valores. Antes de citar um trecho literal, um valor ou um nome, confira no PDF original
(`url`). De 2016 a 2019 o site publica só a folha da ementa de cada decisão.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_rn(base="cojuprn", texto="antecipado falta recolhimento")` |
| Frase exata | `texto='"levantamento quantitativo"'` |
| Pelo tipo | `pesquisar_rn(base="cojuprn", tipo="Restituição de Indébito", ordem="recente")` |
| Pelo resultado | `texto="estoque", resultado="improcedente"` (restituição: `deferido`, `indeferido`, `deferido em parte`) |
| Um PAT (e o recurso dele em `orbita-fiscal:acordaos-crf-rn`) | `obter_rn(base="cojuprn", documento="PAT 377/2014")` ou `pesquisar_rn(base="cojuprn", pat="377/2014")` |
| Uma parte | `pesquisar_rn(base="cojuprn", parte="Lafarge")` |
| Um julgador | `texto="sintegra", relator="Isnard"` |
| Uma decisão pelo número | `obter_rn(base="cojuprn", documento="Decisão 216/2014-COJUP (Impugnação)")` ou `pesquisar_rn(base="cojuprn", numero="216", ano="2014")` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, filtros, última carga) | `cobertura_rn(base="cojuprn")` |

## Hierarquia

- O julgador fiscal decide a **impugnação** do auto, o pedido de **restituição** e a impugnação aos termos de
  **exclusão (TESN)** e de **indeferimento (TISN)** do Simples Nacional; a decisão contrária à Fazenda sobe por **recurso
  de ofício** e a do contribuinte vencido por **recurso voluntário** ao CRF (`orbita-fiscal:acordaos-crf-rn`). **Antes de citar,
  procure o acórdão no mesmo PAT**: `obter_rn(base="crfrn", documento="PAT 1720/2014")` acha o Acórdão 50/2024-CRF do
  PAT cuja impugnação a COJUP julgou na Decisão 103/2015. Quando a resposta vem com `nao_encontrado`, a base não tem
  acórdão publicado daquele PAT — o que não prova que não houve recurso.
- **Não vincula o CRF nem o Judiciário.**

## Limites

- **O que a SEFAZ-RN publica**: impugnações de 2011 a 2019, restituições de 2012 a 2015, TESN de 2014 e TISN de 2013 a
  2015. As consultas decididas pela COJUP estão em `orbita-fiscal:consultas-sefaz-rn`.
- **LGPD:** as decisões citam contribuintes (empresas e pessoas físicas): pseudonimize pessoas físicas em texto que
  circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
