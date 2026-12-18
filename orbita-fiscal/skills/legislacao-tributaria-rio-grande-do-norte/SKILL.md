---
name: legislacao-tributaria-rio-grande-do-norte
description: >-
  legislação tributária do Rio Grande do Norte (SEFAZ-RN), em duas camadas: (1) as normas centrais — Lei 6.968/1996 (ICMS), RICMS (Decreto 31.825/2022) com os anexos, o RICMS anterior (Decreto 13.640/1997, vigente até 06/11/2022), Lei 5.887/1989 (ITCD), Lei 6.967/1996 (IPVA), os regulamentos do ITCD, do IPVA, do PAT (RPAT) e do CRF e a Constituição —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 3.205 atos das pastas de legislação da SEFAZ-RN: decretos, portarias, leis, instruções normativas. Use SEMPRE que perguntarem sobre ICMS, ITCD ou IPVA do Rio Grande do Norte, a redação de um artigo, alíquota, isenção, antecipação, diferimento, ST, multa, prazo de impugnação ou recurso, ou citarem norma potiguar pelo número.
---

# Legislação tributária do Rio Grande do Norte

Base com o **texto da legislação tributária do Rio Grande do Norte**: 8.640 registros — 5.435 dispositivos das normas
centrais e 3.205 atos (1989 a 2026). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o
dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web. A base é atualizada no servidor do
Órbita, que confere as pastas do site de documentos da SEFAZ-RN e carrega o que mudou.

A fonte é a **SEFAZ-RN** — os arquivos das pastas de legislação do site de documentos (www.sefaz.rn.gov.br/documentos,
Impostos/Legislação: leis, decretos, portarias, instruções normativas, atos declaratórios, resoluções, os dois RICMS com
os anexos, os regulamentos), com a descrição de cada um (o DOE e a ementa) — e, na Constituição, a **ALRN**; cada ficha
traz o link do original (`url`). Convênios e protocolos do CONFAZ ficam fora (estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_rn(base="legisrn", texto="antecipacao")` |
| Só o RICMS em vigor | `pesquisar_rn(base="legisrn", texto="diferimento", tipo="dispositivo", norma="31.825")` |
| O processo administrativo tributário | `pesquisar_rn(base="legisrn", texto="impugnacao prazo", tipo="dispositivo", norma="RPAT")` |
| Um ato pelo número | `pesquisar_rn(base="legisrn", especie="Decreto", numero="35876")` |
| Os atos de um tema (a pasta do site) | `pesquisar_rn(base="legisrn", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_rn(base="legisrn", documento="Lei 6.968/1996 (ICMS), art. 9")` |
| A lista das normas centrais | `referencia_legislacao_rn()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_rn(nome="Lei-6968-1996-ICMS", artigo="9")` |
| As passagens com um termo | `referencia_legislacao_rn(nome="RICMS-RN-Regulamento", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_rn(nome="Lei-6967-1996-IPVA", artigo="4", historico=true)` |
| Excluir termo | `texto="antecipacao", sem=["veiculo"]` |
| Mais resultados | `max=30` (padrão 10) |

## Hierarquia

- **Lei antes do regulamento.** A Lei 6.968/1996 institui o ICMS; o RICMS (Decreto 31.825/2022) e os anexos o
  regulamentam (isenções, reduções, crédito presumido, substituição tributária, antecipação, obrigações acessórias);
  decretos, portarias e instruções normativas detalham e alteram. O ITCD está na Lei 5.887/1989 (regulamento: Decreto
  22.063/2010); o IPVA na Lei 6.967/1996 (regulamento: Decreto 18.773/2005). Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao CRF, consulta, restituição) está no RPAT (Decreto
  13.796/1998); o CRF tem regulamento e regimento próprios.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Rio Grande do Norte depois de internalizado
  (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o consolidado pela SEFAZ-RN** (o arquivo do site): na dúvida, confira no Diário Oficial (a descrição do
  site diz o DOE de cada ato).
- **A situação dos atos isolados** vem só do nome e da descrição do arquivo ("revogado"): quando o site não a registrou,
  o ato aparece sem situação.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
