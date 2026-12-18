---
name: acordaos-ccmg
description: >-
  jurisprudência do CCMG (Conselho de Contribuintes de Minas Gerais): 40.590 acórdãos de 04/1999 a 09/2026, com ementa, Câmara, PTA, datas e a DECISÃO integral de todos (fundamentação, razões de decidir), pesquisáveis por texto e por filtro. Use SEMPRE que perguntarem como o CCMG decide um tema de ICMS ou taxa estadual mineira, pedirem acórdão, ementa, precedente ou jurisprudência do Conselho, citarem número de acórdão (ex.: 25.182/26/1ª) ou de PTA, ou tratarem de Minas Gerais, ICMS mineiro, auto de infração, crédito de ICMS, substituição tributária, diferimento, crédito presumido, mercadoria desacobertada, responsabilidade tributária, multa isolada, decadência, Câmara Especial, recurso de revisão, fundamentação, voto.
---

# Jurisprudência do CCMG (Conselho de Contribuintes de Minas Gerais)

Base com **40.590 decisões de 04/1999 a 09/2026**, atualizada toda noite no servidor do Órbita. Responda **a partir
desta base**. Cite sempre número do acórdão, Câmara e data — é o que permite ao usuário localizar o original.

**A decisão integral de todos.** A ementa do Conselho é um cabeçalho temático, e a fundamentação está na seção DECISÃO
do acórdão (15,5 mil caracteres em média). Aqui a busca varre a decisão integral dos 40.575 acórdãos que a têm, de
1999 a 2026.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_acordaos_ccmg(texto="credito presumido cafe")` |
| Frase exata | `pesquisar_acordaos_ccmg(texto='"substituicao tributaria"')` |
| Um período | `pesquisar_acordaos_ccmg(texto="decadencia", ano="2026")` ou `ano="2020-2026"` |
| Uma Câmara | `pesquisar_acordaos_ccmg(texto="credito icms", orgao="CE")` (ou `"1ª"`, `"2ª"`, `"3ª"`) |
| Pelo PTA | `pesquisar_acordaos_ccmg(texto="", pta="01.004164181-11")` |
| Um acórdão pelo número | `obter_acordao_ccmg(numero="25.182/26/1ª")` |
| A decisão inteira em cada resultado | `pesquisar_acordaos_ccmg(texto="issqn", decisao_integral=true, max=3)` |
| Os mais novos primeiro | `pesquisar_acordaos_ccmg(texto="icms", ordem="recente")` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre | `cobertura_ccmg()` |

## Cronologia

Jurisprudência não se lê sem data. Ao citar qualquer decisão desta base:

1. **Informe a data de julgamento.** A data de referência é a da sessão; na falta dela (acórdãos antigos), a da publicação — o campo `data_ref_campo` diz qual das duas é.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data.
3. **Confira a norma e a tese vinculante**: a redação do RICMS pode ter mudado desde o julgamento, e o Judiciário pode
   ter firmado tese contrária (`orbita-fiscal:jurisprudencia-stf`, `orbita-fiscal:jurisprudencia-stj`).

## Hierarquia

- **A escala do Conselho não é a do Judiciário.** As Câmaras de Julgamento (1ª, 2ª e 3ª) decidem o contencioso administrativo; a **Câmara Especial** (`CE`) julga o **recurso de revisão**, cabível por divergência jurisprudencial (art. 163, II, do RPTA, Decreto nº 44.747/2008). A sigla `CS` é a Câmara Superior, estrutura anterior à Especial, e só aparece em 1999.
- **Divergência entre Câmaras existe e importa.** Diga de qual Câmara é o acórdão. Decisão da Câmara Especial prevalece sobre a da Câmara de Julgamento; duas Câmaras em sentido oposto, sem revisão, significam que a questão está aberta no Conselho.

## Limites

- **A ementa do Conselho é um cabeçalho temático, não um resumo do julgado.** Tem 781 caracteres em média e nomeia a matéria ("CRÉDITO PRESUMIDO – CAFÉ"), sem a fundamentação. Por isso a busca também varre a **decisão integral** (seção DECISÃO do acórdão) com peso menor que o da ementa no ranking. Cite a decisão como razões de decidir; o PDF oficial vem em cada resultado (`url_pdf`).
- **Só o que o portal publica.** Decisão sem ementa publicada não está aqui (166 acórdãos antigos têm só a decisão), e
  a ausência de resultado não prova ausência de julgado. 15 acórdãos não têm texto extraível do PDF: só a ementa.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
