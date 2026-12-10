---
name: consultas-sefa-pa
description: >-
  consultas da SEFA-PA: 930 manifestações da Diretoria de Tributação da Secretaria da Fazenda do Pará — 125 Soluções de
  Consulta, 189 Declarações de Ineficácia e 616 Pareceres Técnicos —, a interpretação da Fazenda para casos concretos,
  com ementa, data, tributo, quem assina e aprova e texto integral. Use SEMPRE que perguntarem como a SEFA-PA interpreta
  a legislação do ICMS (antecipação especial, substituição tributária, MVA, diferimento, crédito presumido, isenção,
  SEMEAR...), do ITCD ou do IPVA, pedirem solução de consulta ou parecer técnico da SEFA-PA ou citarem o número dele.
  Responda A PARTIR DESTA BASE, citando número, ano e data.
---

# Consultas da SEFA-PA

Base com as **manifestações da SEFA-PA em consulta**: 930 documentos da Diretoria de Tributação — 125 Soluções de
Consulta (2016–2026), 189 Declarações de Ineficácia (2017–2025) e 616 Pareceres Técnicos (2011–2024). Por ano: 2011
(72), 2012 (56), 2013 (43), 2014 (69), 2015 (51), 2016 (54), 2017 (85), 2018 (83), 2019 (128), 2020 (35), 2021 (58), 2022
(47), 2023 (51), 2024 (28), 2025 (7), 2026 (6); 57 sem data no texto. Responda **a partir desta base**, citando o número
e o ano (`Solução de Consulta nº 002/2024`, `Parecer Técnico nº pr010/2014`) e a data. A base é atualizada no servidor
do Orbita, que confere o índice de legislação do site da SEFA-PA e carrega o que mudou.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_pa`, `obter_pa` e `cobertura_pa`, sempre com
`base="conspa"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado
ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

A fonte é a **SEFA-PA**: os PDFs das Soluções de Consulta e das Declarações de Ineficácia listadas no índice de
legislação do site e os dos Pareceres Técnicos listados no sumário em PDF (por seção: ICMS, MVA, SEMEAR, ITCD, IPVA);
cada ficha traz o link do original (`url`).

## Como pesquisar

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_pa(base="conspa", texto="antecipacao especial")` |
| As soluções mais novas | `pesquisar_pa(base="conspa", tipo="Solução de Consulta", ordem="recente")` |
| Sem as consultas ineficazes | `pesquisar_pa(base="conspa", texto="diferimento", resultado="respondida")` |
| Uma pelo número | `obter_pa(base="conspa", documento="Solução de Consulta nº 002/2024")` |
| Frase exata | `pesquisar_pa(base="conspa", texto='"energia eletrica"')` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (por ano, tipos, última carga) | `cobertura_pa(base="conspa")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase exata.
Acentos e maiúsculas são indiferentes: `credito presumido` encontra `crédito presumido`. Singular e plural, masculino e
feminino **não** se juntam (`cosmeticos` não acha "preparações cosméticas"; `cartao` e `cartoes` dão listas
diferentes): quando a palavra varia, rode as duas formas ou use a expressão como o texto a escreve.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos (e a
busca não combina uma frase entre aspas com outras palavras, nem tem número ou `ordem`), a busca recua sozinha para a
**ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas as de ligação; os que casaram
com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais. O campo `busca_ampla` da
resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como
casamento exato. `estrito=true` desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força.

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não o
mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o mais novo
sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data. A resposta traz `anexo_recentes`: os documentos
mais novos bem ranqueados que ficaram de fora (a lista principal não é reordenada — leia o anexo como complemento), e
`mais_recente` diz qual é o mais novo sobre o tema e se ele está na lista. A `cauda` lista só os títulos dos resultados
seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_pa` com o identificador.

Cada resultado traz o título, a ementa, o texto e o link; `max` muda o número de resultados (até 500) e `sem` exclui os
documentos que têm a palavra.

Filtros desta base: `tipo` (`Solução de Consulta`, `Declaração de Ineficácia`, `Parecer Técnico`), `resultado`
(`respondida`, `consulta declarada ineficaz`), `tributo` (ICMS (901), ITCD (12), Taxa (11), IPVA (5)), `assunto` (o
assunto do sumário dos pareceres técnicos, trecho), `orgao` e `numero` (valor inteiro; a numeração recomeça a cada ano:
junte `ano`). `tipo`, `resultado` e `numero` comparam o valor inteiro; os outros aceitam trecho. `ano` recorta pela
data da manifestação. A ficha traz também quem **assina** (o auditor ou a coordenação da CCOT) e quem **aprova** (a
Diretora de Tributação ou o Secretário).

**O Parecer Técnico tem duas séries** com a mesma numeração: `pr` e `cs` (`Parecer Técnico nº pr012/2023`, `Parecer
Técnico nº cs011/2011`), e os três tipos numeram cada um do 1 a cada ano. Por isso o número sozinho
(`obter_pa(base="conspa", documento="2/2024")`) devolve **todas** as manifestações com esse número — a Solução de
Consulta, a Declaração de Ineficácia e as duas séries do Parecer Técnico que existirem: confira o tipo no título antes
de citar. Para uma só, escreva o tipo (`documento="Parecer Técnico 12/2023"`, `documento="pr12/2023"`,
`documento="Solução de Consulta nº 002/2024"`).

## Como ler

- **A Solução de Consulta é a interpretação da Fazenda do Pará para o caso do consulente** (Lei 6.182/1998, arts. 54 a
  58; Decreto 428/2019): responde a quem consultou e só a ele, enquanto vigente a norma interpretada. Vale sob a norma da
  época: confira o dispositivo em `orbita-fiscal:legislacao-tributaria-para` antes de aplicar a outro caso.
- **A Declaração de Ineficácia recusa a consulta** que não atende os requisitos (pedido genérico, fato não concreto,
  matéria já expressa na lei), muitas vezes indicando a legislação aplicável: leia o texto antes de tratá-la como
  resposta.
- **O Parecer Técnico** (2011–2024) é a resposta da forma antiga.
- **Não vincula o TARF nem o Judiciário.**

## Limites

- **Só o que a SEFA-PA publica** no índice de legislação e no sumário dos pareceres técnicos; as respostas anteriores a
  2011 não estão publicadas. A consulente vem sem nome no texto.
- 57 manifestações vêm sem data no texto (assinadas sem data): ficam fora do `ano` e da ordem por data; a busca por
  palavra as alcança.

## Skills vizinhas

- O texto da norma (em vigor hoje): `orbita-fiscal:legislacao-tributaria-para`. Como o TARF decidiu o mesmo tema: `orbita-fiscal:acordaos-tarf-pa`.
  Os convênios do CONFAZ: `orbita-fiscal:legislacao-confaz`.
