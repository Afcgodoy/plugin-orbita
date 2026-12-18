---
name: jurisprudencia-tjmg-familia-sucessoes
description: >-
  jurisprudência do TJMG em família e sucessões — 119.898 acórdãos cíveis de 2020 a novembro de 2026, com ementa integral, voto vencido, relator, câmara e o RESULTADO do julgamento, pesquisáveis por texto, órgão, relator, classe, assunto, ano e desfecho. Use SEMPRE que perguntarem como o TJMG ou uma Câmara Cível mineira decide tema de família e sucessões, pedirem acórdão, ementa, precedente ou jurisprudência de Minas Gerais nessa matéria, citarem número de acórdão do TJMG ou número CNJ, ou quiserem taxa de provimento, jurimetria, estatística de julgamento ou ranking de relator e câmara. Acione para: divórcio, guarda compartilhada, alimentos, união estável, partilha, inventário, testamento, herança, curatela, reconhecimento de paternidade, regime de bens.
---

# Família e Sucessões — Jurisprudência Cível do TJMG

Base com **119.898 acórdãos** de família e sucessões do 2º grau cível do Tribunal de Justiça de Minas Gerais, julgados entre
01/01/2020 e 01/12/2026, com **ementa integral**, voto vencido, câmara, relator e o resultado do julgamento. Fica na
base única do TJMG (as nove áreas), atualizada no servidor do Órbita a cada nova carga do tribunal (a coleta do TJMG é
manual, com CAPTCHA). Responda **a partir desta base**. Cite sempre número do acórdão, número CNJ, câmara, relator e
data de julgamento — é o que permite ao usuário localizar o original.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_tjmg(area="familia-sucessoes", texto="divórcio")` |
| Frase exata | `texto='"boa-fé objetiva"'` |
| Só de uma câmara | `texto="guarda compartilhada", orgao="1-5"` (códigos em `references/orgaos.md`) |
| Só provimentos | `texto="guarda compartilhada", resultado="provimento"` |
| Com voto vencido | `texto="guarda compartilhada", voto_vencido=true` |
| Por relator | `texto="guarda compartilhada", relator="Vilas Boas"` |
| Por classe ou assunto CNJ | `classe="Agravo"`, `assunto="..."` (aceitam trecho) |
| Recorte de período | `texto="guarda compartilhada", ano="2023-2026"` |
| Os mais novos primeiro | `ordem="recente"` (ou `"antiga"`) |
| Mais resultados | `max=30` (padrão 10) |
| Ficha e ementa integral de um acórdão | `obter_acordao_tjmg(acordao="1.0000.26.139839-0/002")` |
| Todas as decisões de um processo | `obter_acordao_tjmg(cnj="5093850-45.2022.8.13.0024")` |

## O que não cobre

**Só família e sucessões.** Este é um recorte por área. Pergunta de outra matéria não
tem resposta aqui — avise, em vez de responder de memória. As demais áreas têm
skills próprias (as outras skills de jurisprudência do TJMG, uma por área, e a
`orbita-fiscal:jurisprudencia-tjmg-residual`), e `pesquisar_tjmg` sem
`area` alcança o acervo cível inteiro do TJMG, de todas as áreas.

**Só o 2º grau cível.** Não há criminal, 1º grau, Turmas Recursais, decisões
monocráticas nem súmulas.

**Começa em 2020**, e **2026 é parcial** (até 01/12/2026).

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
