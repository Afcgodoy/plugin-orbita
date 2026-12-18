---
name: legislacao-tributaria-para
description: >-
  legislação tributária do Pará (SEFA-PA), em duas camadas: (1) as normas centrais — Lei 5.530/1989 (ICMS), RICMS (Decreto 4.676/2001, o texto integral com os anexos), Lei 5.529/1989 e Decreto 2.150/2006 (ITCD), Lei 6.017/1996 e Decreto 2.703/2006 (IPVA), Lei 6.182/1998 (processo administrativo tributário), LC 58/2006 (Código do Contribuinte) e a Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 6.011 atos do índice de legislação da SEFA-PA: decretos, portarias, instruções normativas, resoluções, leis.
---

# Legislação tributária do Pará

Base com o **texto da legislação tributária do Pará**: 8.989 registros — 2.978 dispositivos das normas centrais e 6.011
atos (1959 a 2026). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo,
parágrafo, inciso), e **não** de memória nem de pesquisa na web. A base é atualizada no servidor do Órbita, que confere
o índice de legislação do site da SEFA-PA e carrega o que mudou.

A fonte é a **SEFA-PA** — os PDFs do índice de legislação do site da Secretaria da Fazenda (o menu "Legislação", que
abre o site antigo, antigo.sefa.pa.gov.br: leis, decretos, instruções normativas, portarias, resoluções, decretos
legislativos, emendas e a Constituição; as normas centrais pelos textos consolidados da SEFA), com a ementa da tabela do
índice; cada ficha traz o link do original (`url`). A legislação externa (federal, CONFAZ) fica fora (os convênios e
protocolos estão em `orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_pa(base="legispa", texto="antecipacao especial")` |
| Só o RICMS em vigor | `pesquisar_pa(base="legispa", texto="diferimento", tipo="dispositivo", norma="RICMS/PA")` |
| O processo administrativo tributário | `pesquisar_pa(base="legispa", texto="impugnacao prazo", tipo="dispositivo", norma="6.182")` |
| Um ato pelo número | `pesquisar_pa(base="legispa", especie="Decreto", numero="5652")` |
| Os atos de um tema | `pesquisar_pa(base="legispa", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_pa(base="legispa", documento="Lei 5.530/1989 (ICMS), art. 2")` |
| A lista das normas centrais | `referencia_legislacao_pa()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_pa(nome="Lei-5530-1989-ICMS", artigo="2")` |
| As passagens com um termo | `referencia_legislacao_pa(nome="RICMS-PA-Decreto-4676-2001-texto-integral", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_pa(nome="Lei-6017-1996-IPVA", artigo="3", historico=true)` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (filtros, última carga) | `cobertura_pa(base="legispa")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 5.530/1989 institui o ICMS (as penalidades no art. 78); o RICMS (Decreto
  4.676/2001) e os anexos o regulamentam (isenções, reduções, crédito presumido, substituição tributária, antecipação,
  obrigações acessórias); decretos, instruções normativas, portarias e resoluções detalham e alteram. O ITCD está na
  Lei 5.529/1989 (regulamento: Decreto 2.150/2006); o IPVA na Lei 6.017/1996 (regulamento: Decreto 2.703/2006). Cite a
  lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, recursos ao TARF, consulta) está na Lei 6.182/1998; os direitos
  do contribuinte, na LC 58/2006.
- **Convênio do CONFAZ** autoriza; o benefício só vale no Pará depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o publicado pela SEFA-PA** no índice de legislação: na dúvida, confira no Diário Oficial.
- **A situação dos atos isolados** não vem do site: o ato aparece sem situação, salvo quando o próprio texto diz que
  foi revogado.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
