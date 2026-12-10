---
name: pareceres-sefaz-ba
description: >-
  pareceres tributários da SEFAZ-BA (Secretaria da Fazenda da Bahia): 531 respostas da DITRI (Diretoria de Tributação)
  a consultas formais de contribuintes, os que a SEFAZ publicou — quase todos de 2013 a 2015 (o mais recente, de 2017)
  —, em 46 assuntos, com número, data, ementa, a consulta, a resposta e o parecerista. Use SEMPRE que perguntarem como a
  Fazenda da Bahia interpreta a legislação, qual a posição da SEFAZ-BA ou da DITRI, pedirem parecer ou consulta fiscal
  da Bahia, ou tratarem de ICMS, substituição tributária, antecipação parcial, crédito fiscal, diferimento, DESENVOLVE,
  isenção ou redução de base de cálculo na BA. A resposta vale para o caso concreto, sob a norma da época: confira a
  legislação vigente em legislacao-tributaria-bahia. Responda A PARTIR DESTA BASE, citando número e data do parecer.
---

# Pareceres da SEFAZ-BA

Base com os **pareceres tributários da SEFAZ-BA**: 531 respostas da DITRI (Diretoria de Tributação) a consultas
formais — ICMS (530), ITD (1). Por ano: 2010 (1), 2013 (445), 2014 (34), 2015 (45), 2016 (5), 2017 (1). É a
interpretação da Fazenda da Bahia, em resposta à consulta de um contribuinte. Responda **a partir desta base**,
citando o número do parecer (`Parecer 20909/2013`) e a data. A página da SEFAZ é conferida toda semana no servidor do
Orbita, mas ela **não recebe parecer novo desde 2017**: o que está aqui é o que a SEFAZ publicou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_ba`, `obter_ba` e `cobertura_ba`, sempre com
`base="consba"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a página "Pareceres Tributários" do portal da SEFAZ-BA (portal.sefaz.ba.gov.br), com os PDFs que ela
publicou de 2010 a 2017; cada ficha traz o link do original (`url`).

## Como pesquisar

`pesquisar_ba(base="consba", texto="antecipacao parcial")`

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

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos
(e a busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua sozinha
para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que
casaram com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo
`busca_ampla` da resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a
lista se leria como casamento exato. Quando o recuo não entra, o campo `explicacao` diz por quê. `estrito=true`
desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais
novo sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os
documentos mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como
complemento), e `mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os
títulos dos resultados seguintes: para ver um deles, aumente `max` (padrão 10, até 500) ou chame `obter_ba` com o
identificador. `sem=["palavra"]` exclui os documentos que a têm.

`obter_ba` traz um parecer pelo identificador **exato** da ficha (`Parecer 20909/2013`, sem zeros à esquerda); na
dúvida, procure com `numero` e `ano`.

Filtros desta base: `assunto` (o rótulo da página da SEFAZ, como ela escreve — trecho serve: `assunto="Subst"`),
`tributo` (ICMS, ITD) e `numero` (o número do parecer, valor inteiro). `ano` recorta pelo ano do parecer. Os 46
assuntos que têm parecer, com quantos: Subst. Tributária (106), Crédito Fiscal (31), Docs Fiscais (30), Alíquotas
(27), Antecipação Parcial (24), Nota Fiscal Eletrônica (23), Simples Nacional (19), Antecipação Tributária (18), Dif.
de Alíquota (18), Escrituração (16), Incidência (16), Isenção (16), Diferimento (15), Prest. S. Transporte (15), Red B.
de Cálculo (15), ECF PDV IFMR (11), Prog Desenvolve (11), Créd.Fiscal-Presumido (10), Trigo/F. Trigo/P. Deriv (9), Base
de Cálculo (8), Combustíveis (8), SINTEGRA/Arq. Mag. (7), Créd.Fiscal-Manutenção (6), EFD (6), Mercadorias Importação
(6), Proc. Industr (6), Regime Especial (6), Contribuinte (5), Créd.Fiscal-Estorno (5), Exportação (5), Mercadorias
Devolução (5), Mercadorias Trânsito (5), Gado Prod. Derivados (4), Prog Dec. 7.799/00 (4), Prazo/Pagamento (3),
Créd.Fiscal-Transfêrencia (2), Depósito Fechado (2), Prog Dec. 4.316/95 (2), Armazém Geral (1), Cadastro (1),
Exposições e Feiras (1), ITD (1), Legislação Tributária (1), Não Incidência (1), Prod Farmacêuticos (1), Regime de
Apuração (1).

Cada ficha traz a **ementa**, o texto inteiro do parecer (campo `texto`) e, no campo `resposta`, a conclusão do parecer
(a parte depois de "RESPOSTA"; sem esse título, o último parágrafo da análise antes de "É o parecer") — 501 dos 531 —,
além de `consulta` (a exposição do consulente) e `parecerista`. Leia a resposta inteira antes de citar. A **data** é a
do cabeçalho do parecer; a aprovação (GECOT, DITRI, no fim do texto) pode ser semanas depois.

## Onde este parecer pesa

- **É a interpretação da Fazenda para o caso do consulente**, sob a norma da época: o RICMS/BA mudou muito depois de
  2015 — confira o dispositivo em `orbita-fiscal:legislacao-tributaria-bahia` antes de aplicar. Entendimento novo da SEFAZ prevalece
  sobre o parecer antigo.

## Cronologia: o parecer é de 2010 a 2017

- **A ficha avisa (⚠) quando o parecer cita o RICMS/97** (Decreto 6.284/1997, substituído pelo RICMS/2012 em
  01/04/2012: 15 pareceres) **ou um decreto ou lei que a SEFAZ marca revogado** (28). Sem aviso não quer dizer vigente:
  confira cada dispositivo citado em `orbita-fiscal:legislacao-tributaria-bahia` (`referencia_legislacao_ba`, com `historico=true`
  para a redação da época).
- **O que mudou depois**, e que um parecer antigo não sabe: a alíquota interna (17% na redação original da Lei 7.014,
  18% desde 10/03/2016, 19% desde 22/03/2023, 20,5% desde 07/02/2024 — art. 15, I); a numeração dos itens do Anexo 1
  da ST, refeito todo ano; o DIFAL para não contribuinte (EC 87/2015 e LC 190/2022); a transferência entre
  estabelecimentos do mesmo titular (STF, ADC 49, e LC 204/2023). Diga ao usuário a data do parecer e o que mudou.
- **Não vincula o Judiciário nem o contencioso**: o CONSEF pode decidir de outro modo (`orbita-fiscal:acordaos-consef-ba`).

## Limites

- **Só os pareceres que a SEFAZ-BA publicou** na página "Pareceres Tributários": os atuais não são públicos (a resposta
  vai ao consulente pelo DT-e). Os publicados vêm, em geral, sem o nome do consulente; alguns trazem o CNPJ ou a
  inscrição estadual no texto — não os repita fora do escritório.
- **Em 30 o PDF não está mais no portal** (link quebrado na própria página da SEFAZ): a ficha traz só a ementa da lista
  do assunto e avisa (⚠). Esses ficam **sem data** (30 ao todo): cite "Parecer N/AAAA (sem data no portal)".
- **O número vem do PDF, conferido com o nome do arquivo e a página do assunto**: quando o PDF erra (o 192792/2013 é o
  19279/2013; o 10467/2013 repetia o número do 10426/2013), vale o que o arquivo e a página dizem, e a ficha avisa (⚠)
  com o número impresso — procure-o pela busca livre, não por `numero`. O mesmo parecer publicado em dois assuntos
  aparece uma vez, com os dois.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-bahia`. Como o contencioso decidiu o tema:
  `orbita-fiscal:acordaos-consef-ba`. Convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
