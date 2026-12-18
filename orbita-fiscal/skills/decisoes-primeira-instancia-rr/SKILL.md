---
name: decisoes-primeira-instancia-rr
description: >-
  decisões de 1ª instância do DPAF (Divisão de Procedimentos Administrativos Fiscais do Contencioso Administrativo Fiscal da SEFAZ-RR): 1.132 decisões de 2015 a 2026 sobre a impugnação de autos de infração, com número, processo, auto, autuado, autuante, ementa, resultado (procedente, procedente em parte, improcedente, nulo), recurso de ofício e julgador. Use SEMPRE que perguntarem como a 1ª instância da SEFAZ de Roraima julga um auto de infração de ICMS, pedirem decisão do DPAF ou do julgador singular, citarem número de decisão ("Decisão DPAF nº 105/2021") ou de auto, ou tratarem de impugnação, nota fiscal inidônea, mercadoria desacobertada, diferencial de alíquota, ICMS antecipado, GIM, nulidade ou multa em Roraima. Responda A PARTIR DESTA BASE, citando número, data e julgador.
---

# Decisões de 1ª instância do DPAF/RR

Base com as **decisões de 1ª instância do Contencioso Administrativo Fiscal da SEFAZ-RR** (os julgadores da DPAF):
1.132 decisões (2015 a 2026), atualizada no servidor do Órbita. Por resultado: procedente (777), procedente em parte
(156), improcedente (105), nulo (89), extinto (1); 352 com recurso de ofício. Responda **a partir desta base**. Cite
sempre o número (`Decisão DPAF nº 105/2021`), a data e o julgador.

A fonte é a **SEFAZ-RR**: os PDFs das decisões de 1ª instância no acervo de downloads do site
(www.sefaz.rr.gov.br/downloads, a árvore `acervo-contencioso`, pastas "DECISÕES 1ª INSTÂNCIA", por ano, e "AUTO DE
INFRAÇÃO DPAF 1ª INSTANCIA"); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_rr(base="primrr", texto="nota fiscal inidonea")` |
| Frase exata | `texto='"diferencial de aliquota"'` |
| Excluir termo | `texto="nulidade", sem=["decadencia"]` |
| Um período | `texto="antecipado", ano="2021-2026"` |
| Pelo resultado | `pesquisar_rr(base="primrr", resultado="improcedente", ordem="recente")` |
| Um auto de infração (e o recurso dele em `orbita-fiscal:acordaos-crf-rr`) | `pesquisar_rr(base="primrr", auto="000642/2013")` |
| Um processo | `pesquisar_rr(base="primrr", processo="0024/2017")` |
| Uma parte (o autuado) | `pesquisar_rr(base="primrr", parte="Friller Brasil")` |
| Uma decisão pelo número | `obter_rr(base="primrr", documento="Decisão DPAF nº 105/2021")` (ou `"105/2021"`), ou `pesquisar_rr(base="primrr", numero="105", ano="2021")` |
| Todas as decisões de um auto ou processo | `obter_rr(base="primrr", documento="auto 642/2013")` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| O que a base cobre | `cobertura_rr(base="primrr")` |

## Limites

- **O texto é o do PDF publicado pela SEFAZ-RR.** 242 decisões (sobretudo de 2019 a 2022) são PDFs digitalizados lidos
  por OCR: pode haver erro de leitura em nomes e números (a ficha avisa). Quando a assinatura não é legível, o julgador
  vem pela matrícula; 33 vêm sem julgador. 38 vêm sem data.
- **Só o que a SEFAZ publica** (2015 a 2026), e a ausência de resultado não prova ausência de julgado.
- **LGPD:** as decisões citam nomes de autuados (empresas e pessoas físicas). Pseudonimize pessoas físicas em texto que
  circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
