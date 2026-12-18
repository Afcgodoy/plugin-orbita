---
name: legislacao-tributaria-alagoas
description: >-
  legislação tributária de Alagoas, do portal da SEFAZ-AL, em duas camadas: (1) as normas centrais consolidadas — Lei 5.900/1996 (ICMS), RICMS/AL e 36 Anexos, Decreto 90.309/2023 (ST e MVA), ITCD (Lei 5.077/1989, Decreto 10.306/2011), IPVA, PAT (Lei 6.771/2006, RPAT), FECOEP, PRODESIN, atacadista e Constituição —, um ARTIGO por resultado, com o texto em vigor e as notas de alteração, e o texto inteiro por artigo ou trecho; (2) 5.783 atos (decretos, leis, IN, portarias, comunicados) de 1967 a 2026, com texto integral.
---

# Legislação tributária de Alagoas

Base com o **texto da legislação tributária de Alagoas**: 9.049 registros — 3.266 dispositivos das normas centrais
consolidadas e 5.783 atos do acervo da SEFAZ-AL —, atualizada toda semana no servidor do Órbita. Responda perguntas
sobre o tema **a partir desta base**, citando a norma e o dispositivo (artigo, parágrafo, inciso), e **não** de memória
nem de pesquisa na web.

A fonte é o portal **GCS da SEFAZ-AL** (gcs2.sefaz.al.gov.br), coletado inteiro; cada ficha traz o link do documento
no portal (`url`).

A base tem **duas camadas**, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre, nas duas camadas | `pesquisar_al(base="legisal", texto="credito presumido")` |
| Só os artigos do RICMS/AL consolidado | `pesquisar_al(base="legisal", texto="antecipado", tipo="dispositivo", norma="RICMS")` |
| Os artigos de uma lei consolidada | `pesquisar_al(base="legisal", texto="impugnacao prazo", tipo="dispositivo", norma="6.771")` |
| Uma espécie num período | `pesquisar_al(base="legisal", texto='"substituicao tributaria"', especie="Instrução Normativa", ano="2024-2026")` |
| Um ato isolado pelo número | `pesquisar_al(base="legisal", tipo="ato", especie="Decreto", numero="4096")` |
| Um ato pelo identificador | `obter_al(base="legisal", documento="Lei 6.474/2004")` |
| Os atos mais novos sobre o tema | `pesquisar_al(base="legisal", texto="prodesin", tipo="ato", ordem="recente", max=20)` |
| O que a base cobre (números atuais) | `cobertura_al(base="legisal")` |
| A lista das normas consolidadas | `referencia_legislacao_al()` |
| Um artigo, com as notas de alteração | `referencia_legislacao_al(nome="Lei-5900-1996-ICMS", artigo="17")` |
| As passagens com um termo | `referencia_legislacao_al(nome="RICMS-AL-Decreto-35245-1991", trecho="energia eletrica")` |
| Um artigo de anexo do decreto de ST | `referencia_legislacao_al(nome="Decreto-90309-2023", artigo="Anexo XII, art. 5")` |

## Hierarquia

- **Lei antes do regulamento.** A Lei 5.900/1996 institui o ICMS de Alagoas (fato gerador, base de cálculo, alíquotas,
  multas); o RICMS/AL (Decreto 35.245/1991, anterior à lei e mantido por ela) e os Anexos regulamentam; instruções
  normativas, portarias e comunicados da SEFAZ detalham. Cite a lei quando a regra estiver nela.

## Limites

- **O ato isolado é o texto como foi publicado.** Quando o portal marca a revogação (a nota "REVOGADO PELO ..." no alto
  ou o texto inteiro em vermelho), a ficha avisa **⚠ REVOGADO**; quando parte do texto está em vermelho, **⚠ ALTERADO**.
  Quando o portal não marca, nada avisa: antes de citar um ato antigo, procure o mesmo tema nas normas consolidadas e
  nos atos posteriores (`ordem="recente"`).

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
