---
name: legislacao-tributaria-amapa
description: >-
  legislação tributária do Amapá (SEFAZ-AP), em duas camadas: (1) as normas centrais — Lei 400/1997 (Código Tributário do Estado, consolidado até a Lei 3.150/2024), RICMS (Decreto 2.269/1998, consolidado até 04/03/2024), Lei 3.149/2024 e Decreto 5.541/2025 (ITCMD), Lei 3.152/2024 e Decreto 3.677/2025 (IPVA) e a Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 3.384 atos das pastas públicas da SEFAZ-AP: decretos, atos declaratórios, portarias, leis, instruções normativas.
---

# Legislação tributária do Amapá

Base com o **texto da legislação tributária do Amapá**: 5.659 registros — 2.275 dispositivos das normas centrais e
3.384 atos (1946 a 2026), atualizada no servidor do Órbita (as pastas públicas da SEFAZ-AP no SIGDOC são conferidas e o
que mudou é carregado). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo
(artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

A fonte é a **SEFAZ-AP** — os PDFs das pastas públicas do SIGDOC (sigdoc.ap.gov.br: Código Tributário, Regulamentos,
Leis Tributárias, Decretos, Instruções Normativas, Portarias, Atos Declaratórios, Benefícios Fiscais e o Índice da
Legislação; as normas centrais pelos textos consolidados da SEFAZ) — e, na Constituição, a **Assembleia Legislativa**;
cada ficha traz o link do original (`url`). Os convênios e protocolos do CONFAZ ficam fora (estão em
`orbita-fiscal:legislacao-confaz`); os relatórios e as planilhas de Benefícios Fiscais também.

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ap(base="legisap", texto="diferimento")` |
| Só o RICMS em vigor | `pesquisar_ap(base="legisap", texto="isencao", tipo="dispositivo", norma="RICMS/AP")` |
| O processo administrativo fiscal | `pesquisar_ap(base="legisap", texto="impugnacao prazo", tipo="dispositivo", norma="400/1997")` |
| Um ato pelo número | `pesquisar_ap(base="legisap", especie="Decreto", numero="4596")` |
| Os atos de um tema, os mais novos primeiro | `pesquisar_ap(base="legisap", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo como se cita | `obter_ap(base="legisap", documento="Lei 400/1997, art. 2")` |
| A lista das normas centrais | `referencia_legislacao_ap()` |
| Um artigo | `referencia_legislacao_ap(nome="Lei-400-1997-Codigo-Tributario-do-Estado-do-Amapa-CTE", artigo="2")` |
| As passagens com um termo | `referencia_legislacao_ap(nome="RICMS-AP-Decreto-2269-1998-2", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_ap(nome="Lei-400-1997-Codigo-Tributario-do-Estado-do-Amapa-CTE", artigo="7", historico=true)` |
| O que a base cobre | `cobertura_ap(base="legisap")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 400/1997 (o Código Tributário do Estado) institui o ICMS e as taxas, as
  penalidades (art. 161), a administração tributária e o **processo administrativo fiscal** (Título III, arts. 173 a
  235: a JUPAF, o CERF e a consulta — não há lei nem decreto à parte); o RICMS (Decreto 2.269/1998, com os anexos) a
  regulamenta; decretos, portarias (T) e instruções normativas detalham e alteram. O ITCMD está na Lei 3.149/2024
  (regulamento: Decreto 5.541/2025; antes, o ITCD na Lei 400 e no Decreto 3.601/2000, revogado); o IPVA na Lei
  3.152/2024 (alterada pela Lei 3.166/2024; regulamento: Decreto 3.677/2025). Cite a lei quando a regra estiver nela.
- **O Ato Declaratório** concede regime especial ou benefício a um contribuinte: não vale para terceiros.

## Limites

- **Os atos em Word vêm sem texto** (1.814 atos, a maioria dos decretos até ~2015, portarias e atos declaratórios
  antigos): o SIGDOC entrega o arquivo vazio, e a ficha traz só o nome (espécie, número, ano e a descrição que o nome
  dá), com aviso (⚠). A busca por palavra só os alcança pelo nome; confira o original pelo link.
- **O texto é o publicado pela SEFAZ-AP** no SIGDOC: na dúvida, confira no Diário Oficial (a ficha traz a publicação,
  quando o texto a diz).

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
