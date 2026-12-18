---
name: legislacao-tributaria-rondonia
description: >-
  legislação tributária de Rondônia (SEFIN-RO), em duas camadas: (1) as normas centrais — Lei 688/1996 (ICMS e o processo administrativo tributário), RICMS (Decreto 22.721/2018) e os Anexos I a XIII e XVI, Lei 959/2000 (ITCD) e o RITCD, Lei 950/2000 (IPVA) e o RIPVA, Lei 4.929/2020 e o Regimento Interno do TATE (Decreto 9.157/2000) e a Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 1.680 atos do Sistema de Legislação da SEFIN-RO: instruções normativas, decretos, leis, resoluções.
---

# Legislação tributária de Rondônia

Base com o **texto da legislação tributária de Rondônia**: 4.175 registros — 2.495 dispositivos das normas centrais e
1.680 atos (1966 a 2026), atualizada no servidor do Órbita (o Sistema de Legislação e o portal da SEFIN-RO). Responda
perguntas sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não**
de memória nem de pesquisa na web.

A fonte é a **SEFIN-RO** — o Sistema de Legislação da Secretaria de Finanças (legislacao.sefin.ro.gov.br: as normas
numeradas, com o texto em HTML, a categoria, a ementa e a publicação no DOE; também as que o site não lista mas abre pelo
número, como as versões "CONSOLIDADO" das normas centrais e o RICMS de 1998) — e a **ALE/RO** (a Constituição do
Estado); cada ficha traz o link do original (`url`). Convênios e protocolos do CONFAZ ficam fora (estão em
`orbita-fiscal:legislacao-confaz`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_ro(base="legisro", texto="diferimento")` |
| Um anexo do RICMS | `pesquisar_ro(base="legisro", texto='"credito presumido"', tipo="dispositivo", norma="Anexo IV")` |
| O PAT na Lei 688/1996 | `pesquisar_ro(base="legisro", texto="defesa prazo", tipo="dispositivo", norma="688")` |
| Um ato pelo número | `pesquisar_ro(base="legisro", especie="Decreto", numero="27246")` |
| Os atos de um tema | `pesquisar_ro(base="legisro", assunto="IPVA", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_ro(base="legisro", documento="Lei 688/1996 (ICMS), art. 99")` |
| A lista das normas centrais | `referencia_legislacao_ro()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_ro(nome="Lei-688-1996-ICMS", artigo="77")` |
| As passagens com o termo (parte do nome serve) | `referencia_legislacao_ro(nome="Anexo-VI-", trecho="cerveja")` |
| Com a redação superada | `referencia_legislacao_ro(nome="Lei-950-2000-IPVA", artigo="3", historico=true)` |
| O que a base cobre | `cobertura_ro(base="legisro")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 688/1996 institui o ICMS, as penalidades (art. 77) e o processo administrativo
  tributário (o PAT, arts. 81 e seguintes; a consulta, arts. 67 a 70); o RICMS (Decreto 22.721/2018) e os anexos o
  regulamentam (isenções, reduções, diferimento, crédito presumido, substituição tributária, antecipação, regimes
  especiais; o Anexo XII é o PA e o PAT); decretos e instruções normativas detalham e alteram. O ITCD está na Lei
  959/2000 (regulamento: Decreto 15.474/2010); o IPVA na Lei 950/2000 (regulamento: Decreto 9.963/2002); o TATE na Lei
  4.929/2020 e no Regimento Interno (Decreto 9.157/2000). Cite a lei quando a regra estiver nela.
- **Convênio do CONFAZ** autoriza; o benefício só vale em Rondônia depois de internalizado (`orbita-fiscal:legislacao-confaz`).

## Limites

- **O texto é o publicado pela SEFIN-RO** no Sistema de Legislação (a Constituição, o da ALE/RO, até a EC 179/2026, sem
  a redação anterior): na dúvida, confira no Diário Oficial (o campo `publicacao` diz onde saiu cada ato).
- **Os Anexos XIV, XV e XVII do RICMS** e o RICMS de 1998 vêm como atos inteiros, não em dispositivos.
- **A situação dos atos isolados** vem só da ementa do sistema: o ato sem a marca "REVOGADA" aparece sem situação.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
