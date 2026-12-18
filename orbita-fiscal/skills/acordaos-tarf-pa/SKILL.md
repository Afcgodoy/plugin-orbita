---
name: acordaos-tarf-pa
description: >-
  acórdãos do TARF (Tribunal Administrativo de Recursos Fazendários do Pará, SEFA-PA), o contencioso administrativo tributário paraense: 20.628 acórdãos de 1999 a 2026 da 1ª e da 2ª Câmara Permanente de Julgamento e do Tribunal Pleno, com ementa, número, órgão, recurso, processo/AINF, relator, sessão, DOE, resultado e, de 2021 em diante, o inteiro teor.
---

# Acórdãos do TARF do Pará

Base com os **acórdãos do Tribunal Administrativo de Recursos Fazendários (TARF) do Pará**, a 2ª instância do
contencioso administrativo tributário paraense: 20.628 documentos de **08/1999 a 08/2026** — 1ª Câmara Permanente de Julgamento (10.076), 2ª Câmara Permanente de Julgamento (9.723), Tribunal Pleno (828), e a
Resolução Interpretativa do Pleno. Responda **a partir desta base**. Cite sempre o número com o órgão (`Acórdão 9165
da 1ª CPJ`, `Acórdão 794 do Pleno`), a data da sessão e o relator — é o que permite ao usuário localizar o original.

A fonte é o **TARF** e a **SEFA-PA**: o site do Tribunal (tarf.sefa.pa.gov.br), que desde 2024 publica cada acórdão com
os campos (sessão, data, DOE, órgão, resultado, tema) e o PDF do inteiro teor, e o site antigo da Secretaria
(antigo.sefa.pa.gov.br), com as ementas de 1999 a 2023 e o inteiro teor de 2021 a 2023; cada ficha traz o link do
original (`url`, e `url_pdf` quando há o PDF).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras; a frase entre aspas: `"ativo nao regular"` não traz "ativo regular") | `pesquisar_acordaos_tarf_pa(texto='"ativo nao regular" antecipacao especial')` |
| Frase exata | `pesquisar_acordaos_tarf_pa(texto='"diferencial de aliquota" consumidor final')` |
| Excluir termo | `pesquisar_acordaos_tarf_pa(texto="credito indevido", sem=["energia"])` |
| Um período | `pesquisar_acordaos_tarf_pa(texto="decadencia", ano="2021-2026")` |
| Uma Câmara ou o Pleno | `pesquisar_acordaos_tarf_pa(texto="nulidade", orgao="Pleno")` |
| Pelo recurso | `pesquisar_acordaos_tarf_pa(texto="omissao saidas", recurso="de ofício")` (trecho: inclui a revisão de ofício do Pleno; só as Câmaras: `instancia="Câmara"`) |
| Pelo resultado do lançamento | `pesquisar_acordaos_tarf_pa(texto="difal", lancamento="improcedente")` (valor exato) |
| Pelo resultado do recurso | `pesquisar_acordaos_tarf_pa(texto='"ativo nao regular"', resultado="provido")` |
| Só os que têm o inteiro teor | `pesquisar_acordaos_tarf_pa(texto="decadencia", integra="inteiro teor")` |
| Um processo/AINF (a Câmara e o Pleno) | `obter_acordao_tarf_pa(acordao="012022510000499-8")` |
| Um contribuinte (acórdãos com PDF) | `pesquisar_acordaos_tarf_pa(texto="", sujeito="J MACEDO")` |
| Um acórdão pelo número | `obter_acordao_tarf_pa(acordao="Acórdão 9165 da 1ª CPJ")` (só `"9165"`: o número nas duas Câmaras e no Pleno) ou `pesquisar_acordaos_tarf_pa(texto="", numero="9165")` |

## Cronologia

1. **Informe a data da sessão** e a norma da época: o ICMS do Pará é a Lei 5.530/1989 com o RICMS aprovado pelo Decreto
   4.676/2001; o processo, a Lei 6.182/1998 (reescrita em boa parte pela Lei 8.869/2019: o AINF, o art. 26, o art. 47).
   Um acórdão antigo aplica a redação de então.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância, e as ementas curtas e antigas pesam mais;
   para a posição mais nova, `ordem="recente"` com termos precisos ou filtros. O número do acórdão segue a data em que
   ele é **lavrado**, não a da sessão (o 9951 da 2ª CPJ, julgado em 21/05/2026, saiu depois do 9920, de 09/06/2026):
   `ordem="recente"` ordena pela sessão.

## Limites

- **O texto é o que o TARF e a SEFA publicam.** A ementa vem da página do acórdão (HTML), que traz número, recurso,
  processo/AINF, relator, ementa, decisão, sessão e DOE num parágrafo; partes e inscrição estadual vêm do cabeçalho do
  PDF. Por isso **o filtro `sujeito` só alcança os acórdãos com o inteiro teor** (4.979, de 2021 em
  diante): para um contribuinte, rode também a busca pelo nome como termo e pelo número do AINF (`processo`), e
  diga ao usuário que até 2020 a base não registra a parte. O tipo de
  sociedade (S/A, S.A., LTDA) é ignorado no filtro `sujeito`, porque as fichas o escrevem de vários jeitos.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
