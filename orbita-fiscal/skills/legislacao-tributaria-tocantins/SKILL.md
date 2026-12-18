---
name: legislacao-tributaria-tocantins
description: >-
  legislação tributária do Tocantins, em duas camadas: (1) as normas centrais — Lei 1.287/2001 (Código Tributário: ICMS, ITCD, IPVA, taxas), Lei 1.288/2001 (contencioso administrativo-tributário), Decreto 3.088/2007, Regimento do CAT (Decreto 3.198/2007), RITCD (Decreto 5.425/2016) e a Constituição do Estado —, um DISPOSITIVO por resultado, com o texto em vigor, e o texto inteiro por artigo ou trecho; (2) 752 atos de matéria tributária: decretos da Casa Civil (entre eles os que alteram o RICMS, cujo texto consolidado não está na base), leis da Assembleia e portarias e INs da SEFAZ de 2026 em diante.
---

# Legislação tributária do Tocantins

Base com o **texto da legislação tributária do Tocantins**: 1.437 registros — 685 dispositivos das normas centrais e
752 atos (leis de 1989 a 2026, decretos de 2000 a 2026, portarias e instruções normativas da SEFAZ de 2026), atualizada
no servidor do Órbita (o Acervo Digital de Decretos da Casa Civil, as leis da Assembleia e o Diário Oficial do Estado). Responda perguntas sobre o tema **a partir desta base**, citando a norma e o
dispositivo (artigo, parágrafo, inciso), e **não** de memória nem de pesquisa na web.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_to(base="legisto", texto="credito presumido")` |
| Só a Lei 1.287/2001 | `pesquisar_to(base="legisto", texto="aliquota", tipo="dispositivo", norma="1.287")` |
| O processo administrativo tributário | `pesquisar_to(base="legisto", texto="impugnacao prazo", tipo="dispositivo", norma="1.288")` |
| Um ato pelo número | `pesquisar_to(base="legisto", especie="Decreto", numero="7250")` |
| Portarias e INs da SEFAZ (2026+) | `pesquisar_to(base="legisto", categoria="Portarias (SEFAZ)", ordem="recente")`; a pauta de preços: `pesquisar_to(base="legisto", texto="lista de precos cerveja", especie="Instrução Normativa")` |
| Os atos de um tema | `pesquisar_to(base="legisto", assunto="ITCD", tipo="ato", ordem="recente")` |
| Um artigo pelo identificador | `obter_to(base="legisto", documento="Lei 1.287/2001, art. 82")` |
| Um ato pelo número e o ano | `obter_to(base="legisto", documento="Decreto 4133/2010")` |
| A lista das normas centrais | `referencia_legislacao_to()` |
| Um artigo, com a nota da alteração | `referencia_legislacao_to(nome="Lei-1287-2001", artigo="82")` |
| As passagens com o termo | `referencia_legislacao_to(nome="Lei-1287-2001", trecho="energia eletrica")` |
| Com a redação superada | `referencia_legislacao_to(nome="Lei-1288-2001", artigo="20", historico=true)` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 1.287/2001 (Código Tributário do Estado) institui o ICMS, o ITCD, o IPVA e as
  taxas (as penalidades nos arts. 47 a 51; as do IPVA no art. 82); o RICMS (Decreto 2.912/2006, com os anexos) o
  regulamenta — o texto consolidado dele não está na base (acima); o ITCD tem regulamento próprio (Decreto 5.425/2016);
  o IPVA é regulado na própria Lei 1.287 e em decretos avulsos. Cite a lei quando a regra estiver nela.
- **O processo administrativo tributário** (impugnação, reexame necessário, recurso voluntário ao COCRE, consulta) está
  na Lei 1.288/2001, regulamentada pelo Decreto 3.088/2007 (restituição, consulta, apreensão, leilão) e pelo Regimento
  do CAT (Decreto 3.198/2007).

## Limites

- **Sem o RICMS consolidado** (Decreto 2.912/2006): não foram encontradas fontes oficiais dele; os decretos que o
  alteram estão como atos.
- **Portarias e INs só de 2026 em diante** (do DOE): as anteriores estavam só no dtri e ficam fora; os decretos
  anteriores a 2000 não estão no Acervo da Casa Civil (as respostas a consultas estão em `orbita-fiscal:consultas-sefaz-to`).
- **Só o que é de matéria tributária** pela ementa (e o começo do texto): um ato tributário de ementa genérica pode ter
  ficado de fora; na dúvida, procure no Acervo da Casa Civil ou na Assembleia.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
