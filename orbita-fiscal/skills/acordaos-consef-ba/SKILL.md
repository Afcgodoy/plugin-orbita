---
name: acordaos-consef-ba
description: >-
  acórdãos do CONSEF (Conselho de Fazenda Estadual da Bahia), o contencioso administrativo tributário baiano: 63.288 acórdãos de 2002 a 2026 das Juntas de Julgamento Fiscal (JJF, 1ª instância), das Câmaras de Julgamento Fiscal (CJF, 2ª instância) e da Câmara Superior, e as súmulas do CONSEF, com ementa, texto, número, órgão, sessão, relator, auto de infração ou notificação fiscal, autuado, recurso e resultado.
---

# Acórdãos do CONSEF da Bahia

Base com os **acórdãos do Conselho de Fazenda Estadual da Bahia (CONSEF)**: 63.288 documentos de **01/2002 a 09/2026**
— 1ª instância (41.454), 2ª instância (21.375), Câmara Superior (446), súmula (12) —, atualizada toda semana no servidor
do Órbita. Responda **a partir desta base**. Cite sempre o número (`JJF 0322-03/02`, `CJF 0142-12/26-VD`,
`CS 0040-21/02`, `Súmula CONSEF nº 6`), o órgão (a Junta ou a Câmara), a data da sessão e o relator — é o que permite
ao usuário localizar o original.

A fonte é a **SEFAZ-BA**: os PDFs dos acórdãos que o CONSEF publica no buscador oficial (mbusca.sefaz.ba.gov.br) e as
resoluções das súmulas; cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ba(base="consefba", texto="omissao saidas cartao credito")` |
| Frase exata | `texto='"antecipacao parcial" decadencia'` |
| Excluir termo | `texto="credito indevido", sem=["energia"]` |
| Um período | `texto="difal", ano="2023-2026"` |
| Só a 2ª instância (Câmaras) | `texto="nulidade", instancia="2ª instância"` |
| As súmulas | `pesquisar_ba(base="consefba", instancia="súmula")` |
| Uma Junta ou Câmara | `texto="arbitramento", orgao="2ª Câmara"` |
| Pelo recurso | `texto="nulidade", recurso="recurso de ofício"` |
| Pelo resultado do lançamento | `texto="cartao", lancamento="improcedente"` |
| Um auto de infração (Junta e Câmara) | `obter_ba(base="consefba", documento="269616.0056/24-5")` (aceita também só os dígitos) ou `pesquisar_ba(base="consefba", auto="269616.0056/24-5")` (como o acórdão escreve, ou um trecho: `"0056/24-5"`) |
| Um contribuinte | `pesquisar_ba(base="consefba", sujeito="MAGAZINE LUIZA")` |
| Um acórdão pelo número | `obter_ba(base="consefba", documento="CJF 0142-12/26-VD")` ou `pesquisar_ba(base="consefba", numero="142", ano="2026")` |

## Cronologia

1. **Informe a data da sessão** e a norma da época: a Lei 7.014/1996 e o RICMS mudaram muito (o RICMS/97 valeu até
   31/03/2012); um acórdão antigo aplica a redação de então.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição atual, `ordem="recente"`
   — que ordena só pela data: use termos precisos ou filtros (`instancia`, `recurso`) com ela, senão o mais novo pode
   ser de outro tema.
3. **O mesmo auto pode ter vários acórdãos** (Junta, Câmara, reconsideração, nova decisão depois da anulação):
   `auto` (ou `obter_ba` com o número do auto) traz todos, do mais antigo ao mais novo.

## Limites

- **O texto é o PDF publicado pela SEFAZ-BA** (acórdãos numerados de 2002 a 2026; o texto de alguns dos primeiros traz
  sessão de 2001, em geral o ano digitado errado). Número, órgão, sessão, auto, partes e relator saem do cabeçalho e das
  assinaturas do próprio acórdão, conferidos com o nome do arquivo e com o órgão do cabeçalho: quando o PDF imprime o
  número de outro acórdão (o recorrido, o do ano anterior), vale o do arquivo, e a ficha avisa (⚠) com o número
  impresso — procure-o pela busca livre.
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
