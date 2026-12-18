---
name: reforma-tributaria
description: >-
  Reforma Tributária do consumo — IBS, CBS e Imposto Seletivo: 104 normas de 2023 a 2026, atualizadas toda noite — EC 132/2023, LC 214/2025 (lei geral), LCs 224, 225 (Código de Defesa do Contribuinte), 227 (CGIBS) e 229, Decreto 12.955/2026 (Regulamento da CBS), Resolução CGIBS 6/2026 (Regulamento do IBS) e as demais resoluções e portarias do CGIBS, atos conjuntos RFB/CGIBS, portarias MF e Ajustes SINIEF —, com 2.370 artigos das normas grandes, um por resultado, e as normas inteiras (referencia_reforma).
---

# Reforma Tributária — IBS, CBS e Imposto Seletivo

Base com as **normas da Reforma Tributária do consumo**: 2.474 registros — 104 normas e
2.370 artigos (e blocos de anexo) das normas grandes. Responda perguntas sobre o tema **a partir desta base**,
citando a espécie, o número, a data e o artigo (`LC 214/2025, art. 156`), e **não** de memória nem de pesquisa na web:
o tema é novo, as normas mudam toda semana, e detalhes de redação e vigência importam.

As fontes são quatro (campo `fonte` de cada ficha); cada ficha traz o link do original (`url`):

| `fonte` | De onde | O quê |
|---|---|---|
| `planalto` | planalto.gov.br (a página **compilada**, com as alterações posteriores) | EC 132/2023, LCs 214, 224, 225, 227 e 229, Decreto 12.955/2026 e toda norma federal nova cuja ementa trata de IBS, CBS, IS ou do CGIBS |
| `cgibs` | cgibs.gov.br (o PDF publicado) | resoluções (a **Resolução CGIBS 6/2026 é o Regulamento do IBS**), portarias e o regimento interno do CGIBS |

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_reforma(texto='"cesta basica" reducao')` |
| Só os artigos da LC 214 | `pesquisar_reforma(texto="credito presumido", tipo="dispositivo", norma="214/2025")` |
| No Regulamento do IBS | `pesquisar_reforma(texto='"split payment"', norma="Resolução CGIBS nº 6/2026")` |
| Um artigo (a forma livre serve) | `obter_norma_reforma(norma="LC 214/2025 art. 156")` |
| Uma norma pelo número | `obter_norma_reforma(norma="Resolução CGIBS 6/2026")` |
| O que o CGIBS publicou por último | `pesquisar_reforma(fonte="cgibs", ordem="recente")` |
| Atos técnicos sobre documentos fiscais | `pesquisar_reforma(texto="documentos fiscais", especie="Ato Técnico Conjunto")` |
| Um artigo, inteiro | `referencia_reforma(nome="LC-214-2025", artigo="156")` |
| As passagens de uma norma grande com um termo | `referencia_reforma(nome="12-955-2026", trecho="bens de capital")` |
| Com a redação superada, marcada | `referencia_reforma(nome="LC-214-2025", trecho="pagamento", historico=true)` |
| A lista das normas grandes | `referencia_reforma()` |
| O que a base cobre | `cobertura_reforma()` |

## Limites

- **A base é o que as quatro fontes publicam**: a ausência de resultado não prova ausência de norma (o DOU traz atos
  que nenhuma das quatro republica). Normas novas entram na noite seguinte à publicação na fonte.
- **O texto do CGIBS não é consolidado**: a resolução alterada por outra aparece como foi publicada.
- **Atos estaduais e municipais sobre o IBS** (leis de alíquota, regulamentos locais) não estão aqui.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
