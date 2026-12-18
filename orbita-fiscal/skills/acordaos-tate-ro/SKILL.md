---
name: acordaos-tate-ro
description: >-
  acórdãos do TATE/RO (Tribunal Administrativo de Tributos Estaduais de Rondônia, SEFIN-RO), a 2ª instância do contencioso administrativo tributário rondoniense: 3.078 acórdãos de 2021 a 2026 da 1ª e da 2ª Câmara de Julgamento de 2ª Instância e da Câmara Plena, com número, PAT, recurso, partes, relator, sessão, resultado e votação. Use SEMPRE que perguntarem como o TATE de Rondônia decide um tema de ICMS, ITCD ou IPVA, pedirem acórdão, ementa ou precedente do TATE/RO, citarem número de acórdão ou de PAT, perguntarem sobre recurso voluntário, recurso de ofício, pedido de retificação de julgado ou recurso de revisão, ou tratarem de substituição tributária, antecipação, DIFAL, crédito presumido, levantamento de estoque, decadência, nulidade ou multa em Rondônia.
---

# Acórdãos do TATE/RO

Base com os **acórdãos do Tribunal Administrativo de Tributos Estaduais de Rondônia (TATE/RO)** na 2ª instância: 3.078
acórdãos, atualizada no servidor do Órbita. Por órgão: 1ª Câmara (1.509), 2ª Câmara (1.474), Câmara Plena (82), Câmara
de 2ª Instância (13). Por recurso: Recurso Voluntário (1.877), Recurso de Ofício (824), Recurso de Ofício e Voluntário
(136), Pedido de retificação de julgado (133), Recurso de Revisão (59). Por ano da sessão: 2021 (561), 2022 (912), 2023
(590), 2024 (414), 2025 (414), 2026 (182). Responda **a partir desta base**. Cite sempre o número com o órgão
(`Acórdão 088/2026/2ª Câmara`), o PAT, a data da sessão e o relator — é o que permite ao usuário localizar o original.

A fonte é o **site do TATE** (tate.sefin.ro.gov.br): os PDFs ligados pelas páginas "2ª Instância" e "Câmara Plena" de
cada ano (os posts "Decisões MM.AAAA", com o PAT e a ementa na tabela) e os da biblioteca de mídia; cada ficha traz o
link do original (`url`) e a página do site (`pagina`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ro(base="tatero", texto="credito presumido")` |
| Frase exata | `texto='"levantamento de estoque"'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Pela Câmara | `texto="diferimento", orgao="2ª Câmara"` |
| Só a Câmara Plena | `pesquisar_ro(base="tatero", instancia="Câmara Plena", ordem="recente")` |
| Pelo recurso | `texto="nulidade", recurso="Recurso de Ofício"` |
| Pelo resultado | `texto="antecipacao", resultado="recurso provido"` |
| Um PAT (e a decisão singular dele em `orbita-fiscal:decisoes-primeira-instancia-ro`) | `pesquisar_ro(base="tatero", processo="20222703600007")` ou `obter_ro(base="tatero", documento="PAT 20222703600007")` |
| Um sujeito passivo | `pesquisar_ro(base="tatero", parte="VOTORANTIM")` |
| Um relator | `texto="decadencia", relator="Valladão"` |
| Um acórdão pelo número | `obter_ro(base="tatero", documento="Acórdão 088/2026/2ª Câmara")` (ou `"88/2026"`, que traz os de todos os órgãos) |

## Limites

- **Só o que o site do TATE publica** (2021 a 2026, com alguns acórdãos mais antigos; os processos são de 2015 em
  diante), e a ausência de resultado não prova ausência de julgado. Antes de 2021 só há o ementário anual, fora desta
  base.
- 27 acórdãos vêm sem número legível (`Acórdão (1ª Câmara) — PAT ...`), 10 sem relator e 2 sem ementa no texto (a ficha
  avisa; a ementa da tabela do site fica em `ementa_site`).
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas; nos PDFs mais novos o site
  mascara parte deles). Pseudonimize pessoas físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
