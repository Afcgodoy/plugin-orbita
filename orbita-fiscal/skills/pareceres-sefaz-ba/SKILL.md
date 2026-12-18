---
name: pareceres-sefaz-ba
description: >-
  pareceres tributários da SEFAZ-BA (Secretaria da Fazenda da Bahia): 531 respostas da DITRI (Diretoria de Tributação) a consultas formais de contribuintes, os que a SEFAZ publicou — quase todos de 2013 a 2015 (o mais recente, de 2017) —, em 46 assuntos, com número, data, ementa, a consulta, a resposta e o parecerista. Use SEMPRE que perguntarem como a Fazenda da Bahia interpreta a legislação, qual a posição da SEFAZ-BA ou da DITRI, pedirem parecer ou consulta fiscal da Bahia, ou tratarem de ICMS, substituição tributária, antecipação parcial, crédito fiscal, diferimento, DESENVOLVE, isenção ou redução de base de cálculo na BA. A resposta vale para o caso concreto, sob a norma da época: confira a legislação vigente em legislacao-tributaria-bahia.
---

# Pareceres da SEFAZ-BA

Base com os **pareceres tributários da SEFAZ-BA**: 531 respostas da DITRI (Diretoria de Tributação) a consultas
formais — ICMS (530), ITD (1). Por ano: 2010 (1), 2013 (445), 2014 (34), 2015 (45), 2016 (5), 2017 (1). É a
interpretação da Fazenda da Bahia, em resposta à consulta de um contribuinte. Responda **a partir desta base**,
citando o número do parecer (`Parecer 20909/2013`) e a data. A página da SEFAZ é conferida toda semana no servidor do
Órbita, mas ela **não recebe parecer novo desde 2017**: o que está aqui é o que a SEFAZ publicou.

A fonte é a página "Pareceres Tributários" do portal da SEFAZ-BA (portal.sefaz.ba.gov.br), com os PDFs que ela
publicou de 2010 a 2017; cada ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ba(base="consba", texto="antecipacao parcial")` |
| Frase exata | `texto='"credito presumido"'` |
| Um assunto da SEFAZ | `pesquisar_ba(base="consba", assunto="Subst. Tributária")` |
| Um tributo | `texto="isencao", tributo="ICMS"` |
| Um parecer pelo número | `pesquisar_ba(base="consba", numero="20909", ano="2013")` ou `obter_ba(base="consba", documento="Parecer 20909/2013")` |
| Um número de norma | `texto='"8.205"'` — os pareceres escrevem o número com ponto; sem o ponto, quase nada casa |
| Os mais novos primeiro | `texto="antecipacao parcial", ordem="recente"` |
| O que a base cobre (por ano, tributo, assunto) | `cobertura_ba(base="consba")` |

## Cronologia

- **A ficha avisa (⚠) quando o parecer cita o RICMS/97** (Decreto 6.284/1997, substituído pelo RICMS/2012 em
  01/04/2012: 15 pareceres) **ou um decreto ou lei que a SEFAZ marca revogado** (28). Sem aviso não quer dizer vigente:
  confira cada dispositivo citado em `orbita-fiscal:legislacao-tributaria-bahia` (`referencia_legislacao_ba`, com `historico=true`
  para a redação da época).

## Hierarquia

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época: o RICMS/BA mudou muito depois de
  2015 — confira o dispositivo em `orbita-fiscal:legislacao-tributaria-bahia` antes de aplicar. Entendimento novo da SEFAZ prevalece
  sobre o parecer antigo.

## Limites

- **Só os pareceres que a SEFAZ-BA publicou** na página "Pareceres Tributários": os atuais não são públicos (a resposta
  vai ao consulente pelo DT-e). Os publicados vêm, em geral, sem o nome do consulente; alguns trazem o CNPJ ou a
  inscrição estadual no texto — não os repita fora do escritório.
- **Em 30 o PDF não está mais no portal** (link quebrado na própria página da SEFAZ): a ficha traz só a ementa da lista
  do assunto e avisa (⚠). Esses ficam **sem data** (30 ao todo): cite "Parecer N/AAAA (sem data no portal)".

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
