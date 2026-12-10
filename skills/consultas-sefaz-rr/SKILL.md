---
name: consultas-sefaz-rr
description: >-
  consultas da SEFAZ-RR: 155 respostas do DPAF (Contencioso Administrativo Fiscal da Secretaria da Fazenda de Roraima) —
  104 Processos Especiais de Consulta e 51 Soluções de Consulta Tributária —, a interpretação da Fazenda para casos
  concretos, com ementa, data, consulente, processo e texto integral. Use SEMPRE que perguntarem como a SEFAZ-RR
  interpreta a legislação do ICMS (incidência, isenção, redução de base de cálculo, substituição tributária, diferencial
  de alíquota, crédito, Área de Livre Comércio...), do ITCMD ou do IPVA, pedirem consulta ou solução de consulta de
  Roraima ou citarem o número dela. Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Consultas da SEFAZ-RR

Base com as **respostas da SEFAZ-RR em consulta**: 155 documentos do DPAF — 104 Processos Especiais de Consulta
(2015–2022) e 51 Soluções de Consulta Tributária (2022–2026), atualizada no servidor do Orbita. Por ano: 2015 (9), 2016
(11), 2017 (18), 2018 (19), 2019 (15), 2020 (9), 2021 (15), 2022 (6), 2023 (9), 2024 (25), 2025 (12), 2026 (3); 4 sem
data no texto. Responda **a partir desta base**, citando o número e o ano (`Consulta DPAF nº 001/2021`, `Solução de
Consulta DPAF nº 014/2024`) e a data.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_rr`, `obter_rr` e `cobertura_rr`, sempre com
`base="consrr"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFAZ-RR**: os PDFs das consultas no acervo de downloads do site (www.sefaz.rr.gov.br/downloads, a árvore
`acervo-contencioso`, pasta "CONSULTA DPAF 1ª INSTÂNCIA", por ano); cada ficha traz o link do original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_rr(base="consrr", texto="substituicao tributaria")` |
| As soluções mais novas | `pesquisar_rr(base="consrr", tipo="Solução de Consulta", ordem="recente")` |
| Um tributo | `pesquisar_rr(base="consrr", texto="isencao", tributo="ICMS")` |
| Uma consulta pelo número | `obter_rr(base="consrr", documento="Consulta DPAF nº 001/2021")` (ou `"1/2021"`) |
| O texto integral de uma consulta | `obter_rr(base="consrr", documento="Solução de Consulta 14/2024")` |
| O que a base cobre | `cobertura_rr(base="consrr")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase exata
(`texto='"energia eletrica"'`). Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`.
Singular e plural, masculino e feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e
`cartoes` dão listas diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e
a busca não combina uma frase entre aspas com outras palavras, nem traz número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: as consultas
mais novas bem ranqueadas que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento); a
`cauda` lista só os títulos dos resultados seguintes: para ver um deles, aumente `max` ou chame `obter_rr`.

Cada resultado traz o `titulo`, o `identificador`, a ementa, o texto onde casou e o link (`url`); `max` muda o número de
resultados (padrão 10). `sem=["palavra"]` exclui os documentos que a têm. `obter_rr` traz a consulta inteira e aceita o
identificador escrito de outro jeito (sem os zeros, sem a sigla): o servidor acha a ficha.

Filtros desta base: `tipo` (`Processo Especial de Consulta`, `Solução de Consulta Tributária`), `tributo` (`ICMS`
(150), `ITCMD` (2), `IPVA` (1)), `processo`, `orgao` e `numero` (valor inteiro; a numeração recomeça a cada ano: junte
`ano`). `numero` compara o valor inteiro; os outros aceitam trecho. `ano` recorta pela data da resposta. A ficha traz
também o **consulente** (`interessado`) e quem **assina** (o chefe da DPAF ou o julgador).

**Duas séries com a mesma numeração**: a `Consulta DPAF nº 003/2017` (o Processo Especial de Consulta) e a `Solução de
Consulta DPAF nº 003/2024`. O número sozinho (`documento="3/2015"`) tenta as duas, nessa ordem, e mostra a que existe:
para a outra, escreva o tipo (`documento="Solução de Consulta 3/2024"`).

## Como ler

- **A resposta é a interpretação da Fazenda de Roraima para o caso do consulente**, em instância única (Lei 72/1994;
  Decreto 856-E/1994): vale sob a norma da época. Confira o dispositivo em `orbita-fiscal:legislacao-tributaria-roraima` antes de
  aplicar a outro caso.
- **Não vincula o CRF nem o Judiciário.**

## Limites

- **Só o que a SEFAZ-RR publica** no acervo de downloads (de 2015 em diante). 40 consultas são PDFs digitalizados lidos
  por OCR (a ficha avisa); 4 vêm sem data no texto: ficam fora do `ano` e da ordem por data, e a busca por palavra as
  alcança.
- **LGPD:** as consultas trazem o nome do consulente. Pseudonimize pessoas físicas em texto que circule fora do
  escritório.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-roraima`. Como o contencioso decidiu o mesmo tema:
  `orbita-fiscal:acordaos-crf-rr` e `orbita-fiscal:decisoes-primeira-instancia-rr`. Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
