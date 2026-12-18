---
name: legislacao-tributaria-mineira
description: >-
  legislação tributária de Minas Gerais em duas camadas: (1) texto consolidado das normas centrais (Lei 6.763/1975, RICMS/2023 e Anexos I a X, IPVA, ITCD, RPTA, REGULARIZE, Resoluções SEF, Constituição Estadual), lido por artigo ou trecho; (2) o acervo do portal da SEF-MG e do LegisFácil — 8.914 documentos de 1968 a 2026 (portarias, decretos, resoluções, leis, instruções normativas, páginas do RICMS, atos do CONFAZ) com texto integral, nível hierárquico, unidade emissora e aviso de norma revogada ou substituída, de dispositivo "Revogado" e de prazo vencido em "EFICÁCIA ATÉ".
---

# Legislação Tributária Mineira — Texto das Normas (Estado de MG)

Base de pesquisa com o **texto integral** da legislação tributária do Estado de Minas Gerais, atualizada no servidor
do Órbita. Responda perguntas sobre o tema **a partir desta base**, citando o dispositivo (artigo, parágrafo, inciso,
item), e **não** de memória nem de pesquisa na web.

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Normas centrais (`referencia_legislacao_mg`) | Texto consolidado das 22 normas centrais (Lei 6.763, RICMS/2023 e os dez anexos, IPVA, ITCD, RPTA, REGULARIZE, Constituição Estadual), pelo nome | `referencia_legislacao_mg(nome=..., artigo=...)` ou `trecho=...` | A pergunta é sobre a redação de um dispositivo dessas normas — é a via mais direta e precisa |
| Acervo completo (`pesquisar_legislacao_mg`) | Acervo do portal da SEF-MG e do LegisFácil: 8.891 documentos, 1968-2026 | busca por texto e por filtro, índice de texto completo | A pergunta pede um decreto, portaria, resolução, comunicado, instrução normativa ou orientação específicos, ou você não sabe em que norma a regra está |

## Chamadas

| Objetivo | Chamada |
|---|---|
| A lista das 22, com os nomes | `referencia_legislacao_mg()` |
| Um artigo | `referencia_legislacao_mg(nome="Lei-6763-1975-Consolidacao-Legislacao-Tributaria", artigo="12")` |
| As passagens com um termo | `referencia_legislacao_mg(nome="RICMS-2023-Anexo-X-Isencoes", trecho="medicamento")` |
| Parte do nome também serve, com limite de trechos | `referencia_legislacao_mg(nome="Anexo-VII-Substituicao", trecho="autopeças", max_trechos=5)` |
| Objetivo | Chamada |
|---|---|
| Busca livre, por relevância | `pesquisar_legislacao_mg(texto="credito presumido cafe")` |
| Um tipo num período | `pesquisar_legislacao_mg(texto="substituicao tributaria", tipo="Resolução", ano="2023-2026")` |
| Frase exata, mais resultados | `pesquisar_legislacao_mg(texto='"armazem geral"', max=20)` |
| Localizar a norma pelo número | `pesquisar_legislacao_mg(norma="Decreto 48589")` |
| Só as vigentes (exclui revogadas e substituídas) | `pesquisar_legislacao_mg(texto="isencao medicamento", situacao="vigente")` |
| Um de cada nível, da lei para baixo | `pesquisar_legislacao_mg(texto="diferimento", hierarquia=true)` |

## Hierarquia

A `ficha` de cada resultado mostra o nível do ato depois do ano (`· lei`, `· regulamento`, `· portaria`). A ordem é:
constituição → lei complementar → lei → convênio/protocolo do CONFAZ → regulamento (decreto, RICMS, RPTA) → resolução
→ portaria → instrução normativa → orientação (comunicado, novidade). O convênio vem acima do decreto porque é ele que
autoriza o benefício que o decreto interno concede (LC 24/1975).

| Objetivo | Chamada |
|---|---|
| Um de cada nível, da lei para baixo | `pesquisar_legislacao_mg(texto="diferimento", hierarquia=true)` |
| A penalidade está na lei, não no regulamento | `pesquisar_legislacao_mg(texto="multa", tipo="Lei")` |

## Limites

- Alguns documentos do portal são PDFs de tabelas e cartilhas cujo texto não foi extraído; nesses casos a busca
  localiza o título e o endereço oficial, e a leitura do conteúdo depende do PDF.
- **NCM:** no acervo pesquisável o código aparece por **posição de 4 dígitos** (`8703`, `2101`), não no código completo
  de 8 (`0203.11.00`). Para item de anexo por NCM completo, use as normas centrais
  (`referencia_legislacao_mg(nome=<anexo>, trecho=<NCM>)`) — os anexos do RICMS/2023 trazem as tabelas — ou a base
  `orbita-fiscal:consultas-contribuinte-icms-mg`, onde o NCM completo aparece.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
