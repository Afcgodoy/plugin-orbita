---
name: acordaos-tarf-pa
description: >-
  acórdãos do TARF (Tribunal Administrativo de Recursos Fazendários do Pará, SEFA-PA), o contencioso administrativo
  tributário paraense: 20.628 acórdãos de 1999 a 2026 da 1ª e da 2ª Câmara Permanente de Julgamento e do Tribunal
  Pleno, com ementa, número, órgão, recurso, processo/AINF, relator, sessão, DOE, resultado e, de 2021 em diante, o
  inteiro teor. Use SEMPRE que perguntarem como o TARF decide um tema de ICMS, IPVA ou ITCD do Pará, pedirem acórdão,
  ementa ou precedente do Tribunal, citarem número de acórdão (9165 da 1ª CPJ, 794 do Pleno) ou de processo/AINF,
  perguntarem sobre recurso voluntário, de ofício, de revisão ou de reconsideração, ou tratarem de antecipação
  especial, ativo não regular, DIFAL, crédito indevido, omissão de saídas, mercadoria desacompanhada, decadência,
  nulidade do AINF ou multa no PA. Responda A PARTIR DESTA BASE, citando número, órgão, data e relator.
---

# Acórdãos do TARF do Pará

Base com os **acórdãos do Tribunal Administrativo de Recursos Fazendários (TARF) do Pará**, a 2ª instância do
contencioso administrativo tributário paraense: 20.628 documentos de **08/1999 a 08/2026** — 1ª Câmara Permanente de Julgamento (10.076), 2ª Câmara Permanente de Julgamento (9.723), Tribunal Pleno (828), e a
Resolução Interpretativa do Pleno. Responda **a partir desta base**. Cite sempre o número com o órgão (`Acórdão 9165
da 1ª CPJ`, `Acórdão 794 do Pleno`), a data da sessão e o relator — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_acordaos_tarf_pa`, `obter_acordao_tarf_pa` e
`cobertura_tarf_pa`), numa base própria, separada das outras. O site do TARF é conferido toda semana e o que mudou é
carregado no servidor do Orbita. Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para
conectar o Orbita em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem
que o acesso foi negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é o **TARF** e a **SEFA-PA**: o site do Tribunal (tarf.sefa.pa.gov.br), que desde 2024 publica cada acórdão com
os campos (sessão, data, DOE, órgão, resultado, tema) e o PDF do inteiro teor, e o site antigo da Secretaria
(antigo.sefa.pa.gov.br), com as ementas de 1999 a 2023 e o inteiro teor de 2021 a 2023; cada ficha traz o link do
original (`url`, e `url_pdf` quando há o PDF).

## Como pesquisar

`pesquisar_acordaos_tarf_pa(texto='"ativo nao regular" antecipacao especial')`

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
| Texto integral | `obter_acordao_tarf_pa(acordao="...")` com o identificador que a busca devolveu |
| Os mais novos primeiro (a posição atual) | `pesquisar_acordaos_tarf_pa(texto='"ativo nao regular" "tema 456"', ordem="recente")` |
| Um julgado por processo | `um_por_processo=true` |
| As séries antigas do Pleno | `obter_acordao_tarf_pa(acordao="Acórdão 40 do Pleno (reconsideração)")`; `pesquisar_acordaos_tarf_pa(texto="", orgao="Pleno", recurso="de reconsideração", ano="2001-2005")` |
| O que a base cobre | `cobertura_tarf_pa()` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve. Texto vazio
com um filtro lista pelo filtro.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três
documentos (e a busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua
sozinha para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação;
os que casaram com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo
`busca_ampla` da resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a
lista se leria como casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base);
`amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada); `mais_recente` diz qual é o mais
novo e onde está; a `cauda` lista só os títulos dos resultados seguintes.

O texto de cada resultado é a **passagem que casou** com a busca, não o começo do documento; `obter_acordao_tarf_pa`
traz o acórdão inteiro, e `max` muda o número de resultados (padrão 10). `obter_acordao_tarf_pa` aceita o
identificador da ficha e também o número sem o órgão ou o número do processo/AINF: cite o `identificador` que a
resposta devolver.

Filtros desta base: `orgao` (`1ª Câmara Permanente de Julgamento`, `2ª Câmara Permanente de Julgamento`, `Tribunal
Pleno`; um trecho serve: `orgao="1ª"`, `orgao="2ª CPJ"`, `orgao="Pleno"`), `instancia` (`2ª instância (Câmara)`,
`Pleno`), `relator` (trecho, sem acento serve; o sobrenome basta), `recurso` (trecho: `voluntário`, `de ofício` — que
inclui a `revisão de ofício` do Pleno —, `de revisão`, `de reconsideração`, `revisão de ofício`; nos acórdãos antigos que
julgam os dois recursos, `voluntário e de ofício`), `processo` (o número do processo/AINF, `012022510000499-8`, com ou
sem pontos e o dígito; a ficha guarda o AINF e o processo de outra espécie quando o acórdão cita os dois, e qualquer um
acha), `sujeito` (o contribuinte, **só nos acórdãos com PDF**: ver Limites), `lancamento` (valor exato:
`procedente`, `parcialmente procedente`, `improcedente`, `nulo`, `extinto`), `resultado` (do recurso, valor exato:
`provido`, `parcialmente provido`, `não provido`, `não conhecido`, `prejudicado`, `decisão de 1ª instância anulada`,
`lançamento anulado`, e no Pleno `decisão da Câmara anulada`; "improvido" e "improvimento" valem `não provido`), `votacao` (valor exato: `unânime`, `não unânime`; "maioria" e
"voto de qualidade" valem `não unânime`), `integra` (`inteiro teor (PDF)`, `só a ementa`, `só o cabeçalho`) e
`numero` (o número do acórdão, valor inteiro; "9165/2023" vale 9165). Valor fora da lista: a resposta diz quais valem.
`ano` recorta pelo ano da sessão (20 acórdãos sem data na fonte ficam fora de qualquer `ano`).

Cada acórdão traz o campo **`resultado`**, com três partes:

- o desfecho do **lançamento** (7.850 acórdãos o têm; 4.383 dos 4.979 com PDF): o
  que o texto diz por extenso — o dispositivo do PDF, senão a ementa ("IMPROCEDÊNCIA DO AINF", "declarar a nulidade do
  AINF", "insubsistência do lançamento"; a frase que nega ou rejeita não conta); o campo "tipo de resultado" do site do
  TARF só quando o texto não diz ou quando diz procedência parcial (quando os dois divergem, a ficha avisa); e, na
  Câmara, com o recurso não provido, a decisão singular que o voto descreve. O desfecho que o recurso desmente não entra (o de ofício não provido não deixa
  o lançamento procedente). "**em revisão de ofício**" marca o lançamento que a Câmara julgou de ofício ao negar o
  recurso. Sem o texto dizer, fica em branco — cerca de dois terços da base, sobretudo as ementas antigas que dizem só
  "Recurso conhecido e improvido": o filtro `lancamento` não alcança esses;
- o do **recurso**, lido do dispositivo do PDF ("ACORDA ... pelo CONHECIMENTO E IMPROVIMENTO do Recurso de Ofício") ou,
  sem ele, da última frase da ementa ("Recurso conhecido e improvido"). Nos acórdãos antigos que julgam o voluntário e o
  de ofício juntos (201), um resultado para cada. **"Decisão de 1ª instância anulada"** é a Câmara que
  anulou a decisão singular e devolveu o processo — não é o lançamento nulo; no Pleno, **"decisão da Câmara anulada"**.
  Quando a ementa e o dispositivo discordam do recurso, vale o dispositivo, com aviso;
- a **votação**: `unânime`, `por maioria` ou `por voto de qualidade`, com os **vencidos** quando o acórdão os nomeia
  ("por voto de qualidade (vencidos: A e B)"). Quando o cabeçalho e o dispositivo discordam, vale o dispositivo, com aviso.

O fim do `resultado` diz de onde ele veio: **"(pelo dispositivo)"** — o PDF do inteiro teor; **"(pela ementa)"** — os
acórdãos só com a ementa, sem dispositivo; **"(pelo cabeçalho do site)"** — os que o site publicou sem ementa. É leitura
de regra: confirme no texto quando for decisivo.

O **relator** do título é o autor do voto vencedor: quando outro conselheiro redigiu o acórdão — o relator ficou vencido,
ou foi substituído —, o título diz "rel. Sicrano (designado)" e o campo **`relatoria`** diz os dois ("Fulano (vencido);
relator designado: Sicrano"; 840 acórdãos): cite o designado como autor da tese. O filtro `relator` acha
qualquer dos dois. O relator que aparece entre os vencidos sem designado na fonte ganha aviso.
A ficha traz também o **processo/AINF**, o **contribuinte** (`sujeito_passivo`, nos acórdãos com PDF), o **recurso** e
o número dele, o **DOE**, e o dispositivo do PDF (**`acordam`**: "ACORDA a 1ª CPJ, por unanimidade, pelo CONHECIMENTO E
IMPROVIMENTO do Recurso ..."). Por tipo de recurso: voluntário (13.421), de ofício (6.000), de revisão (445), de reconsideração (337), voluntário e de ofício (201), revisão de ofício (40).

## A escala do contencioso paraense

- **Julgadoria de Primeira Instância** (a Coordenação de Julgamento da SEFA): decide a impugnação do Auto de Infração e
  Notificação Fiscal (**AINF**). As decisões de 1ª instância não são publicadas; esta base não as tem.
- **Câmaras Permanentes de Julgamento** (1ª e 2ª CPJ): julgam o **recurso voluntário** do sujeito passivo contra a
  decisão que lhe foi contrária (art. 32 da Lei 6.182/1998, 30 dias) e o **recurso de ofício** da decisão contrária à
  Fazenda acima da alçada (art. 30).
- **Tribunal Pleno**: julga o **recurso de reconsideração** do sujeito passivo contra a decisão de Câmara que deu
  provimento a recurso de ofício (art. 46) e o **recurso de revisão** contra a decisão de Câmara que deu à legislação
  interpretação divergente (art. 47; do Procurador do Estado ou do sujeito passivo), e a **revisão de ofício** do
  crédito (art. 51-B); edita as **resoluções interpretativas** (art. 48; 1 nesta base:
  `obter_acordao_tarf_pa(acordao="Resolução Interpretativa 01/2021")`). Os acórdãos antigos do Pleno de
  reconsideração e de revisão (2001–2005) tinham numeração própria (40 de reconsideração, 127 de revisão):
  `Acórdão 40 do Pleno (reconsideração)`, `Acórdão 40 do Pleno (revisão)` — escreva a série entre parênteses
  (`"Acórdão 40 do Pleno"` sem ela não é achado); com o número só (`acordao="40"`), a resposta traz as duas séries e
  o 40 de cada Câmara; o recurso dessas fichas é o da série.
- **Antes de citar o acórdão de Câmara, procure o do Pleno no mesmo processo**
  (`obter_acordao_tarf_pa(acordao="<processo/AINF>")`): o Pleno pode reformá-lo.
  **"O caso acabou?"**: diga o último acórdão da base no processo e o que ainda caberia — da Câmara, o recurso de
  reconsideração (só contra a decisão que deu provimento a recurso de ofício) ou o de revisão (divergência de
  interpretação); do Pleno, nada no TARF. A base não registra a inscrição em dívida ativa, o pagamento nem a ação
  judicial: diga isso em vez de afirmar que o caso terminou.
- **Para o recurso de revisão, rode também `recurso="revisão de ofício"`**: o recurso de revisão inadmitido seguido de
  revisão de ofício (881 do Pleno) fica nesse valor.
- **O TARF não aprecia a constitucionalidade nem a validade da lei tributária** (art. 26, III, da Lei 6.182/1998), salvo
  precedente vinculante do STF ou do STJ: a ementa costuma dizê-lo ("Não compete à autoridade julgadora...").
- **Não vincula o Judiciário.** O contribuinte vencido pode ir a juízo (`orbita-fiscal:jurisprudencia-tjpa`).

## Cronologia: a data decide

1. **Informe a data da sessão** e a norma da época: o ICMS do Pará é a Lei 5.530/1989 com o RICMS aprovado pelo Decreto
   4.676/2001; o processo, a Lei 6.182/1998 (reescrita em boa parte pela Lei 8.869/2019: o AINF, o art. 26, o art. 47).
   Um acórdão antigo aplica a redação de então.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância, e as ementas curtas e antigas pesam mais;
   para a posição mais nova, `ordem="recente"` com termos precisos ou filtros. O número do acórdão segue a data em que
   ele é **lavrado**, não a da sessão (o 9951 da 2ª CPJ, julgado em 21/05/2026, saiu depois do 9920, de 09/06/2026):
   `ordem="recente"` ordena pela sessão.
3. **Temas em que a data do fato gerador decide** (os marcos que os próprios acórdãos citam; confira no texto):
   - antecipação do ICMS sem encerramento da tributação (o "ativo não regular"): o **Tema 456 do STF** e a **Lei
     9.389/2021** (eficácia em 17/12/2021) — para fatos anteriores, o TARF tem afastado o lançamento (874 do Pleno,
     improcedência; 883 do Pleno, insubsistência pelo Tema 456, com nulidade no dispositivo); para os posteriores,
     mantido (10237 da 1ª CPJ; 9937 e 9950 da 2ª CPJ). Busque `texto='"tema 456"', ordem="recente"`;
   - **DIFAL** para consumidor final não contribuinte: a EC 87/2015, a Lei estadual 8.315/2015, a modulação do **Tema
     1093** (efeitos a partir de 2022) e a **LC 190/2022** com a noventena do **Tema 1266** (04/04/2022) — fatos até
     2021 mantidos (salvo ação judicial anterior à modulação), fatos de 2022 antes da noventena afastados (9743 da 2ª
     CPJ); depois da LC 190/2022, sobre o art. 5º da Lei 8.315/2015 a 1ª CPJ oscila (10015 afasta, 10074 mantém) e a
     2ª CPJ mantém (9676), e não há Pleno. As ementas escrevem "diferencial de alíquotas" (plural), que `difal` não
     alcança: busque os dois;
   - **multas**: a **Lei 8.877/2019** mudou o art. 78 da Lei 5.530/1989, e o TARF aplica a retroatividade benigna (art.
     106, II, do CTN) aos casos não julgados em definitivo (a DIEF entregue fora do prazo: 7175 da 2ª CPJ); contra o
     confisco, os acórdãos recentes citam o **Tema 863 do STF** (multa qualificada até 100% do tributo: 9726 e 9938 da
     2ª CPJ);
   - **ordem de serviço** (IN SEFA 24/2010; a IN SEFAZ 17/2023, de 01/11/2023, revogou o prazo das diligências — 9943
     da 2ª CPJ): o Pleno não anulava o AINF lavrado com a ordem vencida (636 do Pleno, 2019) e, desde 2024, anula
     (871 e 885 do Pleno; nulidade formal, com a renovação do lançamento no prazo do art. 173, II, do CTN).
4. **Até 2020 a base tem só a ementa** (15.541 documentos, 115 deles só
   com o cabeçalho): o site
   antigo da SEFA não guarda o inteiro teor deles. De 2021 em diante, o PDF — salvo 88
   que o site publicou só com a ementa.
5. **O site do TARF publica com atraso**: o acórdão de Câmara mais novo da base é de 08/2026; o do Pleno, de
   12/2025.

## Limites

- **O texto é o que o TARF e a SEFA publicam.** A ementa vem da página do acórdão (HTML), que traz número, recurso,
  processo/AINF, relator, ementa, decisão, sessão e DOE num parágrafo; partes e inscrição estadual vêm do cabeçalho do
  PDF. Por isso **o filtro `sujeito` só alcança os acórdãos com o inteiro teor** (4.979, de 2021 em
  diante): para um contribuinte, rode também a busca pelo nome como termo e pelo número do AINF (`processo`), e
  diga ao usuário que até 2020 a base não registra a parte. O tipo de
  sociedade (S/A, S.A., LTDA) é ignorado no filtro `sujeito`, porque as fichas o escrevem de vários jeitos.
- **O site do TARF publicou de novo, em 2025–2026, os acórdãos de 2024** (no formato com os campos): as versões do mesmo
  acórdão viram uma ficha, e o que diverge entre elas (o número no texto, o órgão da categoria, o processo) a ficha
  avisa. As listas do site antigo às vezes levam a outro artigo ou dão um número que o texto não confirma: vale o
  número da lista, e a ficha avisa; a cópia do mesmo acórdão com outro número (o número do recurso na lista: "12808"
  é o 5631 da 2ª CPJ) fica de fora, e a ficha do número certo diz "a lista também o mostra como ...". Quando a ementa do
  site e a do PDF tratam de casos diferentes, ou o dispositivo do PDF nomeia outro órgão ou outro recurso, a ficha
  segue a fonte confirmada e avisa: leia o aviso antes de citar.
- **Só o que o TARF publica**: a ausência de resultado não prova ausência de julgado.
- **LGPD:** os acórdãos citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

## Skills vizinhas

- O Judiciário: `orbita-fiscal:jurisprudencia-tjpa` (o TJPA, a execução fiscal e o mandado de segurança contra o Estado) e `orbita-fiscal:jurisprudencia-trf1`. A legislação federal (CTN, LC 87/1996, Lei 9.784/1999): `orbita-fiscal:legislacao-federal-planalto`. Os convênios e protocolos do CONFAZ: `orbita-fiscal:legislacao-confaz`. Os tribunais superiores: `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj`.
