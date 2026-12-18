---
name: acordaos-crf-rr
description: >-
  resoluções da Câmara de Julgamento do CRF/RR (Conselho de Recursos Fiscais de Roraima, SEFAZ-RR), a 2ª instância do contencioso administrativo fiscal roraimense: 2.308 resoluções de 2015 a 2026 em recurso voluntário, recurso de ofício e pedido de restituição de tributo (a maior parte), com número, processo, auto de infração, sujeito passivo, relator, sessão, ementa, desfecho e votação. Use SEMPRE que perguntarem como o CRF de Roraima decide um tema de ICMS, IPVA ou ITCMD, pedirem resolução, ementa ou precedente do Conselho, citarem número de resolução ("Resolução CRF/RR nº 011/2018") ou de auto de infração, ou tratarem de restituição de ICMS pago em duplicidade ou indevidamente, substituição tributária, diferencial de alíquota, nulidade, decadência ou multa em Roraima.
---

# Resoluções do CRF/RR

Base com as **resoluções da Câmara de Julgamento do Conselho de Recursos Fiscais de Roraima (CRF/RR)**: 2.308
resoluções (2015 a 2026), atualizada no servidor do Órbita. Por recurso: Pedido de Restituição (1.779), Recurso de
Ofício (263), Recurso Voluntário (205), Recurso de Ofício e Recurso Voluntário (35), Pedido de Reconsideração (2),
Recurso Voluntário e Pedido de Restituição (1). Responda **a partir desta base**. Cite sempre o número (`Resolução
CRF/RR nº 011/2018`), a data da sessão e o relator — é o que permite ao usuário localizar o original.

A fonte é a **SEFAZ-RR**: os PDFs das resoluções da 2ª instância no acervo de downloads do site
(www.sefaz.rr.gov.br/downloads, a árvore `acervo-contencioso`, pasta "RESOLUÇÕES 2ª INSTÂNCIA", por ano); cada ficha
traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_rr(base="crfrr", texto="restituicao substituicao tributaria")` |
| Frase exata | `texto='"pagamento em duplicidade"'` |
| Excluir termo | `texto="multa", sem=["restituicao"]` |
| Um período | `texto="decadencia", ano="2024-2026"` |
| Pelo recurso | `texto="nulidade", recurso="Recurso Voluntário"` |
| Pelo resultado | `pesquisar_rr(base="crfrr", recurso="Pedido de Restituição", resultado="indeferido", ordem="recente")` |
| Um auto de infração (e a decisão de 1ª instância em `orbita-fiscal:decisoes-primeira-instancia-rr`) | `pesquisar_rr(base="crfrr", auto="000642/2013")` |
| Um processo | `pesquisar_rr(base="crfrr", processo="887/2016")` |
| Uma parte (o sujeito passivo) | `pesquisar_rr(base="crfrr", parte="Parima Distribuidora")` |
| Um relator | `texto="restituicao", relator="Vilmar Lana"` |
| Uma resolução pelo número | `obter_rr(base="crfrr", documento="Resolução CRF/RR nº 011/2018")` (ou `"11/2018"`), ou `pesquisar_rr(base="crfrr", numero="11", ano="2018")` |
| Todas as decisões de um auto ou processo | `obter_rr(base="crfrr", documento="auto 642/2013")` |

## Limites

- **O texto é o do PDF publicado pela SEFAZ-RR.** 800 resoluções (quase todas de 2019 a 2021) são PDFs digitalizados
  lidos por OCR: pode haver erro de leitura em nomes e números (a ficha avisa). 13 vêm sem ementa legível; 13 sem data.
- **O auto de infração** só vem nas resoluções de recurso (519 das 2.308): o pedido de restituição não tem auto.
- **Só o que a SEFAZ publica** (2015 a 2026; poucas de 2016 e de 2023), e a ausência de resultado não prova ausência de
  julgado.
- **LGPD:** as resoluções citam nomes de contribuintes (empresas e pessoas físicas). Pseudonimize pessoas físicas em
  texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
