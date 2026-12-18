---
name: jurisprudencia-tjsp-tributario
description: >-
  jurisprudência tributária do TJSP (Tribunal de Justiça de São Paulo, 2º grau): 159.972 acórdãos publicados de 01/2025 a 10/2026 com assunto da Tabela Processual Unificada dentro de Direito Tributário (ICMS, ISS, IPTU, ITBI, ITCMD, IPVA, taxas, execução fiscal, crédito tributário, imunidade, isenção), com ementa integral, classe, assunto, relator, comarca, Câmara de Direito Público, datas e link do inteiro teor. Use SEMPRE que perguntarem como o TJSP ou uma Câmara de Direito Público decide um tema tributário, pedirem acórdão, ementa ou precedente paulista, citarem número CNJ 8.26, ou tratarem de execução fiscal em São Paulo, IPTU/ISS municipais paulistas, ICMS-SP, ITCMD-SP, IPVA-SP.
---

# Jurisprudência tributária do TJSP

Base extraída da Consulta de Jurisprudência do 2º grau do e-SAJ (`esaj.tjsp.jus.br/cjsg`), filtrada pela subárvore
"DIREITO TRIBUTÁRIO" da Tabela Processual Unificada (282 assuntos).

| Conteúdo | Registros | Período (publicação) |
|---|---|---|
| Acórdãos com ementa integral, classe, assunto, relator, comarca, órgão julgador, datas, link do PDF | 159.972 | 01/2025 a 10/2026 |

O TJSP publica cerca de 7.271 acórdãos tributários por mês. A base leva o recorte **inteiro** e é atualizada todo dia
no servidor do Órbita (a coleta do tribunal, às 22h, e logo depois a carga).

Responda a partir desta base. As ementas do TJSP terminam com a citação oficial entre parênteses (classe, número,
relator, órgão, datas): use-a ao citar.

## Chamadas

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

## O que não cobre

Só o 2º grau e só o recorte tributário (não há criminal, cível comum, consumidor). Não há decisões monocráticas, nem
1º grau, nem Turmas Recursais. Só o que foi coletado (o período está no alto desta página: a coleta começou pelas
publicações de 01/2025). Ementa, não inteiro teor.

## Hierarquia

Câmaras de Direito Público divergem entre si com frequência; a uniformização vem do Órgão Especial (arguições de
inconstitucionalidade, ADI estadual) e dos IRDRs das Turmas Especiais. Ao afirmar "a posição do TJSP", diga de qual
Câmara é o acórdão e se há decisão de Órgão Especial ou tese de IRDR; acórdãos posteriores a tese vinculante do STF/STJ
(skills `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj`) prevalecem sobre os anteriores. Embargos de declaração e agravos
internos podem alterar o julgado: confira a classe e a data.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
