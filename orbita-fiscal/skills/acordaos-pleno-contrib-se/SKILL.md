---
name: acordaos-pleno-contrib-se
description: >-
  acórdãos do Conselho Pleno do CONTRIB/SE (Conselho de Contribuintes do Estado de Sergipe, SEFAZ-SE), a instância especial do contencioso administrativo tributário sergipano: 1.036 acórdãos de 2014 a 2026 em recurso especial e pedido de reconsideração contra as decisões das Câmaras de Recursos Fiscais, com número, auto de infração, recurso, partes, relator, sessão, desfecho e votação. Use SEMPRE que perguntarem como o Pleno do Conselho de Contribuintes de Sergipe decide um tema de ICMS ou ITCMD, pedirem acórdão ou precedente do Pleno, citarem número de acórdão (202230011) ou de auto de infração, perguntarem sobre recurso especial, divergência entre Câmaras ou pedido de reconsideração em Sergipe. Responda A PARTIR DESTA BASE, citando número, data e relator.
---

# Acórdãos do Conselho Pleno do CONTRIB/SE

Base com os **acórdãos do Conselho Pleno do Conselho de Contribuintes do Estado de Sergipe (CONTRIB/SE)**: 1.036
acórdãos. Por recurso: Pedido de Reconsideração (621), Recurso Especial (386). Responda **a partir desta base**. Cite
sempre o número (`Acórdão 202230011`), a data da sessão e o relator. A base é atualizada no servidor do Órbita, que
confere as bibliotecas do legislacaoonline da SEFAZ-SE e carrega o que mudou.

A fonte é a **SEFAZ-SE**: os PDFs da biblioteca do Conselho de Contribuinte do legislacaoonline (a pasta do Pleno, por
ano e mês); cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_se(base="plenose", texto="decadencia")` |
| Frase exata | `texto='"recurso especial" divergencia'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| Pelo recurso | `pesquisar_se(base="plenose", recurso="Recurso Especial", ordem="recente")` |
| Pelo resultado do recurso | `texto="decadencia", resultado="provido"` |
| Pelo resultado do lançamento | `pesquisar_se(base="plenose", lancamento="nulo", ordem="recente")` |
| Um auto de infração (e a decisão da Câmara em `orbita-fiscal:acordaos-camaras-contrib-se`) | `obter_se(base="plenose", documento="auto 201713879")` ou `pesquisar_se(base="plenose", auto="201713879")` |
| Um recorrente | `pesquisar_se(base="plenose", recorrente="Magazine Luiza")` |
| Um relator | `texto="decadencia", relator="Israel Batista"` |
| Um acórdão pelo número | `obter_se(base="plenose", documento="Acórdão 202230011")` (ou `documento="202230011"`) ou `pesquisar_se(base="plenose", numero="202230011")` |
| Os mais novos primeiro | `texto="antecipacao", ordem="recente"` |

## Hierarquia

- **É a instância especial** (Lei 7.651/2013): o Conselho Pleno julga o **recurso especial** contra a decisão de uma
  Câmara de Recursos Fiscais (`orbita-fiscal:acordaos-camaras-contrib-se`) e o **pedido de reconsideração**. O mesmo auto de infração
  se acha nas duas bases pelo número (`obter_se(base="camse", documento="auto 201713879")` e o mesmo com
  `base="plenose"`): **procure a decisão da Câmara antes de citar**.
- **Não vincula o Judiciário.**

## Limites

- **O texto é o PDF publicado pela SEFAZ-SE**: a certidão do julgamento e o voto do relator (às vezes também o voto em
  separado). 120 acórdãos vêm sem ementa no texto (a ficha avisa).
- **Só o que a SEFAZ publica** (2014 a 2026), e a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes: pseudonimize pessoas físicas em texto que circule fora do
  escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
