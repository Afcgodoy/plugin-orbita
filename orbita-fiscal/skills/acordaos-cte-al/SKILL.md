---
name: acordaos-cte-al
description: >-
  acórdãos da 2ª instância do contencioso administrativo tributário de Alagoas — CTE (Conselho Tributário Estadual; TATE, Tribunal Administrativo de Tributos Estaduais, desde a Lei 9.127/2023): 3.490 acórdãos de 2001 a 2026 das Câmaras e do Pleno, com ementa, texto, número, Câmara, sessão, relator, processo, auto de infração, autuado, recurso e o resultado de cada recurso, do portal da SEFAZ-AL.
---

# Acórdãos do CTE/TATE de Alagoas

Base com os **acórdãos da 2ª instância do contencioso administrativo tributário de Alagoas**: 3.490 acórdãos de
**01/2001 a 03/2026** — 1ª Câmara (1.775), 2ª Câmara (1.404), Pleno (311) —, atualizada toda semana no servidor do
Órbita. Pela Lei 9.127/2023, o Conselho Tributário Estadual (CTE) passou a se chamar **TATE** (Tribunal Administrativo
de Tributos Estaduais): o prefixo TATE aparece nos acórdãos a partir do fim de 2023 (256 acórdãos), e alguns de
2024–2025 ainda dizem CTE — o identificador segue o que o próprio acórdão diz (se
`obter_al(base="cteal", documento="TATE-2C 045/2025")` não achar, tente `"CTE-2C 045/2025"`, ou
`pesquisar_al(base="cteal", numero="45", orgao="2ª")`). Responda **a partir desta base**. Cite sempre o número
(`CTE-1C 019/2016`, `TATE-1C 014/2025`, `CTE-P 202/2022`), a Câmara ou o Pleno, a data da sessão e o relator — é o que
permite ao usuário localizar o original.

A fonte é o portal **GCS da SEFAZ-AL** (gcs2.sefaz.al.gov.br), coletado inteiro; cada ficha traz o link do documento
no portal (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_al(base="cteal", texto="omissao saidas cartao credito")` |
| Frase exata | `texto='"substituicao tributaria" decadencia'` |
| Excluir termo | `texto="credito indevido", sem=["energia"]` |
| Um período | `texto="antecipado", ano="2023-2026"` |
| Só o Pleno (recurso especial) | `texto="divergencia", orgao="Pleno"` |
| Pelo recurso | `texto="nulidade", recurso="recurso ordinario"` |
| Pelo resultado do lançamento | `texto="cartao", lancamento="improcedente"` |
| Um processo (todos os acórdãos dele) | `obter_al(base="cteal", documento="1500-016921/2014")` ou `pesquisar_al(base="cteal", processo="1500-016921/2014")` |
| Um auto de infração | `pesquisar_al(base="cteal", auto="7019417002")` (só os dígitos ou como no documento) |
| Um contribuinte | `pesquisar_al(base="cteal", sujeito="MAGAZINE LUIZA")` |
| Um acórdão pelo número | `obter_al(base="cteal", documento="CTE-1C 019/2016")` ou `pesquisar_al(base="cteal", numero="19", orgao="1ª")` (todos os anos) |
| Só a certidão ou o inteiro teor | `texto="decadencia", integra="inteiro teor"` |

## Cronologia

1. **Informe a data da sessão** e a norma da época: o RICMS/AL e a Lei 5.900/1996 mudaram muito; um acórdão antigo
   aplica a redação de então.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição atual, `ordem="recente"`.
3. **O mesmo processo pode ter vários acórdãos** (Câmara, Pleno, embargos, correção de erro material): `processo` (ou
   `obter_al` com o número do processo) traz todos, e `um_por_processo=true` colapsa a lista. O processo vai numa forma
   única (`1500-016921/2014`, com 6 dígitos no meio e o ano com 4).
4. **Multa:** a redação da multa da Lei 5.900/1996 mudou várias vezes; vale a da data do fato, salvo a lei posterior
   mais benéfica (CTN, art. 106, II, "c") — o acórdão costuma dizer qual aplicou.

## Limites

- **O texto é o do documento publicado no portal** (HTML nos recentes; PDF, DOC e DOCX nos antigos). Parte dos antigos
  é só a **certidão** do julgamento — ementa e dispositivo, sem relatório nem voto (399 acórdãos; o campo `integra` diz
  qual). Alguns PDFs vieram com OCR ruim da própria SEFAZ: palavras truncadas no texto.
- **O metadado sai do próprio acórdão** (número, Câmara, sessão, processo, partes, relator): a listagem do portal tem
  erros — documento listado na Câmara errada, ementa de outro julgado. Quando a listagem divergia, a ficha avisa (⚠).

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
