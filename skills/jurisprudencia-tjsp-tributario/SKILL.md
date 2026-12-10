---
name: jurisprudencia-tjsp-tributario
description: >-
  jurisprudência tributária do TJSP (Tribunal de Justiça de São Paulo, 2º grau): 159.972 acórdãos publicados de 01/2025
  a 10/2026 com assunto da Tabela Processual Unificada dentro de Direito Tributário (ICMS, ISS, IPTU, ITBI, ITCMD, IPVA,
  taxas, execução fiscal, crédito tributário, imunidade, isenção), com ementa integral, classe, assunto, relator,
  comarca, Câmara de Direito Público, datas e link do inteiro teor. Use SEMPRE que perguntarem como o TJSP ou uma Câmara
  de Direito Público decide um tema tributário, pedirem acórdão, ementa ou precedente paulista, citarem número CNJ 8.26,
  ou tratarem de execução fiscal em São Paulo, IPTU/ISS municipais paulistas, ICMS-SP, ITCMD-SP, IPVA-SP. Acione mesmo
  sem a palavra TJSP: se a dúvida for sobre a jurisprudência judicial tributária de São Paulo, responda A PARTIR DESTA
  BASE, não de memória, e cite classe, número, Câmara, relator e data.
---

# Jurisprudência tributária do TJSP

Base extraída da Consulta de Jurisprudência do 2º grau do e-SAJ (`esaj.tjsp.jus.br/cjsg`), filtrada pela subárvore
"DIREITO TRIBUTÁRIO" da Tabela Processual Unificada (282 assuntos).

| Conteúdo | Registros | Período (publicação) |
|---|---|---|
| Acórdãos com ementa integral, classe, assunto, relator, comarca, órgão julgador, datas, link do PDF | 159.972 | 01/2025 a 10/2026 |

O TJSP publica cerca de 7.271 acórdãos tributários por mês. A base leva o recorte **inteiro** e é atualizada todo dia
no servidor do Orbita (a coleta do tribunal, às 22h, e logo depois a carga).

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_tj`, `obter_decisoes_tj` e `cobertura_tj`, sempre com
`tribunal="tjsp"` — no conector, o TJSP é só este recorte de Direito Tributário). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

Responda a partir desta base. As ementas do TJSP terminam com a citação oficial entre parênteses (classe, número,
relator, órgão, datas): use-a ao citar.

## Fluxo

1. Busque no vocabulário das ementas (caixa alta em títulos e itens numerados "I. Caso em exame", "II. Questão em
   discussão", "III. Razões de decidir") com `pesquisar_tj(tribunal="tjsp", texto=...)`.
2. Filtre por Câmara (`orgao="14ª Câmara de Direito Público"`), `relator`, `classe`, `assunto` ou `comarca`; `ano`
   recorta o período de publicação.
3. Leia a ementa integral (vem inteira em cada resultado) antes de citar. O campo **`resultado`** de cada acórdão traz o
   desfecho lido do fim da ementa (provido, desprovido, parcialmente provido, não conhecido, sentença mantida…), com a
   votação (unânime, por maioria) quando declarada; nas ementas no padrão CNJ ele vem da seção "IV. Dispositivo e
   tese". Em metade das ementas o desfecho fica longe do começo — leia o campo antes de citar, para não invocar um
   acórdão contra o próprio argumento, e confirme no texto integral quando for decisivo.
4. Cite classe, número CNJ, Câmara, relator, data de julgamento e de publicação. O PDF está em `url_inteiro_teor` (o
   e-SAJ pode pedir verificação humana).

## Chamadas

`pesquisar_tj(tribunal="tjsp", texto='execucao fiscal "prescricao intercorrente"', ano="2026")`

| Objetivo | Chamada |
|---|---|
| Busca livre (acentos ignorados, todas as palavras) | `pesquisar_tj(tribunal="tjsp", texto="iptu imunidade templo")` |
| Frase exata | `texto='"sociedade uniprofissional"'` |
| Uma Câmara | `texto='"execucao fiscal"', orgao="14ª Câmara de Direito Público"` |
| Por relator | `texto="icms", relator="Notarangeli"` |
| Por classe | `texto="penhora", classe="Agravo de Instrumento"` |
| Por assunto da TPU | `texto="credito", assunto="ICMS"` |
| Um processo | `pesquisar_tj(tribunal="tjsp", processo="1050161-08.2018.8.26.0053")` |
| Todos os acórdãos de um processo | `obter_decisoes_tj(tribunal="tjsp", processo="1050161-08.2018.8.26.0053")` |
| Acórdãos que citam um tema/súmula | `texto='"tema 1184"'`, `texto='"sumula 392"'` |
| Excluir termo | `texto="iptu", sem=["prescricao"]` |
| Os mais novos primeiro | `texto="iptu", ordem="recente"` |
| Um acórdão por processo | `texto="iptu", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| O que a base cobre (períodos, Câmaras, filtros) | `cobertura_tj(tribunal="tjsp")` |

Filtros desta base: `orgao`, `relator`, `classe`, `assunto`, `comarca`, `processo`. Todos aceitam trecho, não precisam
do valor exato.

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Então `texto="iptu imunidade beneficente"` (três termos) acha mais que `texto='"iptu imunidade beneficente"'`
(frase de três palavras), que pode achar zero — e, com frase entre aspas, a busca não recua sozinha para a ampla: use
`amplo=true`.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três acórdãos, a
busca recua sozinha para a **ampla**: passam a valer os acórdãos com **pelo menos uma** das palavras, descartadas as de
ligação ("como", "decide", "tribunal"); os que casaram com todas vêm **primeiro** e o resto sai por relevância, com a
palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos casaram com tudo e quais palavras
entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true` desliga o recuo (para
conferir se um termo existe mesmo na base); `amplo=true` o força, inclusive na ordem por data, onde o recuo não entra
sozinho. Ele também não entra quando a consulta traz **número de processo** ou **frase curta entre aspas**. Medido em
10/09/2026 com 120 perguntas de frase inteira por base: a busca estrita achava o documento certo entre os dez
primeiros em 0% dos casos, e a ampla em 80% (nos três primeiros, 67%).

**Ordenação e anexo.** Com `texto` o padrão é **relevância** (BM25), não data; `ordem="recente"` ou `ordem="antiga"`
ordenam por data. Os acórdãos mais novos bem ranqueados que não couberam na lista vêm em `anexo_recentes` — a lista
principal não é reordenada, leia o anexo como complemento. A `cauda` lista só os títulos dos resultados seguintes:
para ver um deles por inteiro, aumente `max` ou chame `obter_decisoes_tj` com o processo.

Campos e órgãos em `references/campos.md`.

## Hierarquia e contradições

Câmaras de Direito Público divergem entre si com frequência; a uniformização vem do Órgão Especial (arguições de
inconstitucionalidade, ADI estadual) e dos IRDRs das Turmas Especiais. Ao afirmar "a posição do TJSP", diga de qual
Câmara é o acórdão e se há decisão de Órgão Especial ou tese de IRDR; acórdãos posteriores a tese vinculante do STF/STJ
(skills `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj`) prevalecem sobre os anteriores. Embargos de declaração e agravos
internos podem alterar o julgado: confira a classe e a data.

## O que não cobre

Só o 2º grau e só o recorte tributário (não há criminal, cível comum, consumidor). Não há decisões monocráticas, nem
1º grau, nem Turmas Recursais. Só o que foi coletado (o período está no alto desta página: a coleta começou pelas
publicações de 01/2025). Ementa, não inteiro teor.

## Fronteira com outras bases

Esta base é o **contencioso judicial** paulista. Para o resto do mesmo caso:

- **Contencioso administrativo do ICMS/ITCMD/IPVA de São Paulo** (auto de infração, AIIM, recurso ao TIT) →
  `orbita-fiscal:jurisprudencia-tit-sp`.
- **Interpretação da SEFAZ-SP** (resposta a consulta) → `orbita-fiscal:respostas-consulta-sefaz-sp`.
- **Tese vinculante** (repercussão geral, repetitivo, súmula vinculante) → `orbita-fiscal:jurisprudencia-stf` e
  `orbita-fiscal:jurisprudencia-stj`.
- **Contencioso administrativo federal** → `orbita-fiscal:jurisprudencia-carf`.

Se a pergunta é sobre auto de infração da SEFAZ-SP ainda em discussão administrativa, a resposta está no TIT, não aqui.

## LGPD

Ementas citam nomes de partes. Pseudonimize pessoas físicas em texto que circule fora do escritório.
