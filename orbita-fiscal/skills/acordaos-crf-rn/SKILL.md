---
name: acordaos-crf-rn
description: >-
  acórdãos do CRF do Rio Grande do Norte (Conselho de Recursos Fiscais, SEFAZ-RN), o contencioso administrativo tributário potiguar: 2.442 acórdãos de 2010 a 2026 e as 10 súmulas do CRF, com número, PAT, recurso, partes, relator, sessão e desfecho. Use SEMPRE que perguntarem como o CRF do RN decide um tema de ICMS, pedirem acórdão, ementa, súmula ou precedente do Conselho, citarem número de acórdão (50/2024) ou de PAT, perguntarem sobre recurso voluntário ou de ofício, ou tratarem de levantamento de estoque, omissão de saídas, antecipação, decadência, nulidade ou multa no Rio Grande do Norte. Responda A PARTIR DESTA BASE, citando número, data e relator.
---

# Acórdãos do CRF do Rio Grande do Norte

Base com os **acórdãos do Conselho de Recursos Fiscais (CRF) do Rio Grande do Norte**: 2.442 acórdãos e as 10 súmulas
do CRF (tipo `Súmula`). Por recurso: Recurso Voluntário (1.286), Recurso de Ofício (699), Recurso Voluntário e de Ofício
(337), Embargos de Declaração (106), Consulta (7). Responda **a partir desta base**. Cite sempre o número
(`Acórdão 50/2024-CRF`), a data da sessão e o relator — é o que permite ao usuário localizar o original. A base é
atualizada no servidor do Órbita, que confere as pastas do site de documentos da SEFAZ-RN e carrega o que mudou.

A fonte é a **SEFAZ-RN**: os PDFs da pasta PAT/Acórdãos do site de documentos (2011 a 2026) e as súmulas do CRF; cada
ficha traz o link do original (`url`).

**Quase todos os PDFs do PAT são digitalizados**: o texto veio por OCR (o campo `avisos` da ficha diz) e pode ter erro
de leitura em nomes, números e valores. Antes de citar um trecho literal, um valor ou um nome, confira no PDF original
(`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_rn(base="crfrn", texto="levantamento quantitativo estoque")` |
| Frase exata | `texto='"denuncia espontanea"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| As súmulas | `pesquisar_rn(base="crfrn", tipo="Súmula")` |
| Pelo recurso | `texto="nulidade", recurso="Recurso de Ofício"` |
| Pelo resultado do recurso | `texto="antecipacao", resultado="provido"` |
| Pelo resultado do lançamento | `texto="estoque", lancamento="improcedente"` |
| Um PAT (e a decisão da COJUP dele em `orbita-fiscal:decisoes-cojup-rn`) | `obter_rn(base="crfrn", documento="PAT 1720/2014")` ou `pesquisar_rn(base="crfrn", pat="1720/2014")` |
| Uma parte | `pesquisar_rn(base="crfrn", parte="Petrobras")` |
| Um relator | `texto="decadencia", relator="Derance"` |
| Um acórdão pelo número | `obter_rn(base="crfrn", documento="Acórdão 50/2024-CRF")` (ou `documento="50/2024"`) ou `pesquisar_rn(base="crfrn", numero="50", ano="2024")` |

## Cronologia

1. **Informe a data da sessão** e a norma da época: o RICMS de 2022 (Decreto 31.825) substituiu o Decreto 13.640/1997,
   que os acórdãos citam para os fatos até 06/11/2022 — confira a redação da época em
   `orbita-fiscal:legislacao-tributaria-rio-grande-do-norte`.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **De alguns anos o site publica só a folha do acórdão** (ementa e decisão, sem relatório e voto).

## Limites

- **O texto é o PDF publicado pela SEFAZ-RN**, quase sempre digitalizado (OCR). Número, PAT, partes, relator, data e
  desfecho saem do próprio texto: com OCR ruim, podem faltar (a ficha diz o que não leu).
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado. Quatro PDFs estão vazios no
  site.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
