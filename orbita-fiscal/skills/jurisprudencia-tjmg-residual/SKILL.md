---
name: jurisprudencia-tjmg-residual
description: >-
  fecha a cobertura da jurisprudência cível do TJMG: 320.054 acórdãos de 2020 a novembro de 2026 que não receberam área do direito ou cuja ementa só fala do recurso — embargos de declaração e agravos internos —, com a ementa integral. Encontra por palavra na ementa e no assunto, por câmara, relator, classe, assunto CNJ, ano, resultado e número de acórdão ou CNJ, e faz jurimetria desses recortes. Use quando a busca nas skills de área do TJMG vier vazia, quando um número de acórdão do TJMG não for achado nelas, ou para perguntas por metadado (quantos agravos internos a 5ª Câmara julgou em 2025). Para matéria definida, a skill da área responde melhor.
---

# Residual — Jurisprudência Cível do TJMG

**320.054 acórdãos** do 2º grau cível do TJMG, em duas fatias: os que **não
receberam área do direito** — o que sobra depois de classificar o acervo por três
sinais (marcador do próprio tribunal, assunto CNJ do DataJud e regras sobre a
ementa), mais a herança pelo processo — e **101.453 acórdãos de consumidor cuja
ementa só fala do recurso** (embargos de declaração, agravos), sem matéria.

Esta skill fecha a cobertura: com ela, **todo acórdão do acervo é alcançável por
alguma skill**. Os dados ficam na base única do TJMG (as nove áreas), atualizada no
servidor do Órbita a cada nova carga do tribunal (a coleta do TJMG é manual, com
CAPTCHA).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Recorte por câmara e ano | `pesquisar_tjmg(area="residual", orgao="1-5", ano="2025")` |
| Por classe e assunto CNJ | `pesquisar_tjmg(area="residual", assunto="Embargos", classe="Agravo")` |
| Por palavra | `pesquisar_tjmg(area="residual", texto="fornecimento medicamento oncologico")` |
| Por relator ou resultado | `relator="..."`, `resultado="nao_provimento"` |
| Os mais novos primeiro / mais resultados | `ordem="recente"`, `max=30` (padrão 10) |
| Um acórdão pelo número | `obter_acordao_tjmg(acordao="1.0000.19.066667-7/002")` |
| Todas as decisões de um processo | `obter_acordao_tjmg(cnj="0005941-66.2019.8.13.0473")` |
| Composição de um recorte | `jurimetria_tjmg(comando="perfil", area="residual", orgao="1-5", ano="2025")` |
| Volume e taxa ano a ano | `jurimetria_tjmg(comando="serie", area="residual", classe="Agravo Interno", orgao="1-5")` |
| O que a base cobre | `cobertura_tjmg()` |

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
