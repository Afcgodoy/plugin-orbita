---
name: acordaos-cte-al
description: >-
  acórdãos da 2ª instância do contencioso administrativo tributário de Alagoas — CTE (Conselho Tributário Estadual;
  TATE, Tribunal Administrativo de Tributos Estaduais, desde a Lei 9.127/2023): 3.490 acórdãos de 2001 a 2026 das
  Câmaras e do Pleno, com ementa, texto, número, Câmara, sessão, relator, processo, auto de infração, autuado, recurso e
  o resultado de cada recurso, do portal da SEFAZ-AL. Use SEMPRE que perguntarem como o CTE/TATE decide um tema de ICMS,
  ITCD ou IPVA de Alagoas, pedirem acórdão ou precedente do Conselho, perguntarem se vale recorrer ao TATE, citarem
  número de acórdão (CTE-1C 019/2016, TATE-P 049/2025) ou de processo (1500-...), ou tratarem de auto de infração,
  omissão de saídas, cartão de crédito, crédito indevido, substituição tributária, antecipado, decadência, nulidade,
  multa ou benefício fiscal (PRODESIN, atacadista) em AL. Responda A PARTIR DESTA BASE, citando número, Câmara, data e
  relator.
---

# Acórdãos do CTE/TATE de Alagoas

Base com os **acórdãos da 2ª instância do contencioso administrativo tributário de Alagoas**: 3.490 acórdãos de
**01/2001 a 03/2026** — 1ª Câmara (1.775), 2ª Câmara (1.404), Pleno (311) —, atualizada toda semana no servidor do
Orbita. Pela Lei 9.127/2023, o Conselho Tributário Estadual (CTE) passou a se chamar **TATE** (Tribunal Administrativo
de Tributos Estaduais): o prefixo TATE aparece nos acórdãos a partir do fim de 2023 (256 acórdãos), e alguns de
2024–2025 ainda dizem CTE — o identificador segue o que o próprio acórdão diz (se
`obter_al(base="cteal", documento="TATE-2C 045/2025")` não achar, tente `"CTE-2C 045/2025"`, ou
`pesquisar_al(base="cteal", numero="45", orgao="2ª")`). Responda **a partir desta base**. Cite sempre o número
(`CTE-1C 019/2016`, `TATE-1C 014/2025`, `CTE-P 202/2022`), a Câmara ou o Pleno, a data da sessão e o relator — é o que
permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_al`, `obter_al` e `cobertura_al`, sempre com
`base="cteal"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é o portal **GCS da SEFAZ-AL** (gcs2.sefaz.al.gov.br), coletado inteiro; cada ficha traz o link do documento
no portal (`url`).

## Como pesquisar

`pesquisar_al(base="cteal", texto="omissao saidas cartao credito")`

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
| Os mais novos primeiro | `texto="omissao saidas", ordem="recente"` |
| Um julgado por processo | `texto="cartao", um_por_processo=true` |
| O que a base cobre (por ano, Câmara, recurso, lançamento) | `cobertura_al(base="cteal")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural,
masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão
listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos
(e a busca não tem frase entre aspas, número nem `ordem`), a busca recua sozinha para a **ampla**: passam a valer os
documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram com todas vêm **primeiro** e
o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos
casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato.
Quando o recuo não entra, o campo `explicacao` diz por quê. `estrito=true` desliga o recuo (para conferir se um termo
existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais
novo sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os
documentos mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como
complemento), e `mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os
títulos dos resultados seguintes: para ver um deles, aumente `max` (padrão 10, até 500) ou chame `obter_al` com o
número.

Cada resultado traz a ementa, o texto inteiro do acórdão (campo `decisao`), o dispositivo, os metadados (Câmara,
relator, processo, auto, autuado, recurso, lançamento, `integra`) e os `avisos`. `obter_al` traz um acórdão pelo
identificador **exato** da ficha (com os zeros e a sigla como ela escreve); na dúvida, use `numero`.

Filtros desta base: `orgao` (1ª Câmara, 2ª Câmara, Pleno), `relator`, `processo`, `recurso` (reexame necessário,
recurso ordinário, recurso voluntário, recurso especial, embargos, pedido de revisão), `auto` (o auto de infração),
`sujeito` (o autuado), `lancamento`, `integra` (`certidão`, `inteiro teor` ou `resenha` — a página do Diário Oficial)
e `numero` (o número do acórdão, valor inteiro). `lancamento` e `numero` exigem o valor exato — `lancamento` aceita
`procedente`, `parcialmente procedente`, `improcedente`, `nulo`, `prejudicado`, `extinto pelo pagamento`, `extinto pela
decadência`, `extinto pela remissão` —; os outros aceitam trecho. `ano` recorta pelo ano da sessão (que pode ser o
anterior ao do número: o acórdão de janeiro julgado em dezembro). `um_por_processo=true` deixa um acórdão por processo.

**Leia o `resultado` antes de citar.** Ele é lido do ACORDAM do próprio acórdão (não do que o voto transcreve): o
desfecho do **lançamento**, quando o acórdão o diz, e **um veredito por recurso** — `lançamento procedente em parte ·
recurso ordinário parcialmente provido · reexame necessário não provido`. "Autos devolvidos" quer dizer que a decisão
anterior foi anulada ou reformada para continuar o julgamento (o lançamento não foi julgado ali). Quando a ementa diz
outra coisa, a ficha avisa (⚠ resultado: a ementa diz...). É leitura de regra: confirme no texto quando for decisivo.

## A escala do contencioso alagoano

- **1ª instância**: o julgador singular da Coordenadoria de Julgamento (CJ; hoje Gerência de Julgamento, GJ) decide a
  impugnação do auto de infração — `orbita-fiscal:decisoes-primeira-instancia-al`.
- **Câmaras** (1ª e 2ª): julgam o **recurso ordinário** do contribuinte e o **reexame necessário** da decisão contrária à
  Fazenda acima da alçada (Lei 6.771/2006).
- **Pleno**: julga o **recurso especial**, cabível por divergência entre Câmaras (art. 47 da Lei 6.771/2006), e o
  **reexame necessário** da decisão de Câmara contrária à Fazenda tomada por maioria (art. 48, II): um acórdão de Câmara
  favorável ao contribuinte, por maioria, pode não ser definitivo — procure o do Pleno no mesmo processo
  (`obter_al(base="cteal", documento="<processo>")`). Decisão do Pleno prevalece sobre a da Câmara; às vezes o Pleno
  anula e devolve à Câmara. Acórdão de valor alto com votos pela procedência pode ainda subir ao Secretário da Fazenda
  (art. 49 da Lei 6.771/2006: o dispositivo diz). O Pleno às vezes publica acórdão com o número da série de uma Câmara:
  a ficha avisa, e `orgao="Pleno"` o acha pelo ACORDAM.
- **Prazos e requisitos dos recursos** estão na Lei 6.771/2006 (arts. 45 a 49) e no RPAT: procure em
  `orbita-fiscal:legislacao-tributaria-alagoas`
  (`pesquisar_al(base="legisal", texto="impugnacao recurso prazo", tipo="dispositivo", norma="6.771")`).
- **Não vincula o Judiciário.** O acórdão encerra o processo administrativo; o contribuinte vencido pode ir a juízo
  (`orbita-fiscal:jurisprudencia-tjal`).

## Cronologia: a data decide

1. **Informe a data da sessão** e a norma da época: o RICMS/AL e a Lei 5.900/1996 mudaram muito; um acórdão antigo
   aplica a redação de então.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição atual, `ordem="recente"`.
3. **O mesmo processo pode ter vários acórdãos** (Câmara, Pleno, embargos, correção de erro material): `processo` (ou
   `obter_al` com o número do processo) traz todos, e `um_por_processo=true` colapsa a lista. O processo vai numa forma
   única (`1500-016921/2014`, com 6 dígitos no meio e o ano com 4).
4. **Multa:** a redação da multa da Lei 5.900/1996 mudou várias vezes; vale a da data do fato, salvo a lei posterior
   mais benéfica (CTN, art. 106, II, "c") — o acórdão costuma dizer qual aplicou.
5. **O portal publica com atraso**: o acórdão mais novo da base é de 03/2026; o que veio depois ainda não está aqui.

## Limites

- **O texto é o do documento publicado no portal** (HTML nos recentes; PDF, DOC e DOCX nos antigos). Parte dos antigos
  é só a **certidão** do julgamento — ementa e dispositivo, sem relatório nem voto (399 acórdãos; o campo `integra` diz
  qual). Alguns PDFs vieram com OCR ruim da própria SEFAZ: palavras truncadas no texto.
- **O metadado sai do próprio acórdão** (número, Câmara, sessão, processo, partes, relator): a listagem do portal tem
  erros — documento listado na Câmara errada, ementa de outro julgado. Quando a listagem divergia, a ficha avisa (⚠).
- **Numeração repetida na fonte**: há números dados a dois acórdãos, e documentos com o número em branco ("ACÓRDÃO DO
  PLENO DO TATE Nº /2024", que recebe o número da listagem do portal). A ficha avisa: cite com o processo e a data.
- **Algumas ementas citam a decisão de 1ª instância** e o acórdão de outro tribunal: a ficha usa a ementa e o ACORDAM do
  próprio acórdão; o CPF que aparece no texto (pessoa física autuada, páginas do Diário Oficial) vai mascarado quando
  é reconhecido — não repita CPF que sobrar.
- **O Pleno antigo** (até 2012) numerava "Acórdão nº P-234/2010": é esse número que vale (o cabeçalho cita antes o
  acórdão de Câmara reexaminado). Quando o voto divergente prevaleceu, o relator da ficha é o do voto vencedor (a
  ficha diz quem ficou vencido).
- **Só o que o portal publica**: acórdão que o portal não traz não está aqui, e a ausência de resultado não prova
  ausência de julgado.
- **LGPD:** os acórdãos citam nomes de autuados (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas físicas
  em texto que circule fora do escritório.

## Skills vizinhas

- A 1ª instância do mesmo processo: `orbita-fiscal:decisoes-primeira-instancia-al`. O texto da norma: `orbita-fiscal:legislacao-tributaria-alagoas`.
  A interpretação da Fazenda: `orbita-fiscal:solucoes-consulta-sefaz-al`. O Judiciário alagoano: `orbita-fiscal:jurisprudencia-tjal`.
