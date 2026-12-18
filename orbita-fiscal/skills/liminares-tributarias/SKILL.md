---
name: liminares-tributarias
description: >-
  liminares e tutelas de urgência em matéria tributária publicadas no DJEN: 89.186 decisões de TJs e TRFs de 01/2026 a 10/2026, atualizadas toda semana, cada uma com o DISPOSITIVO, o desfecho (deferida, indeferida, parcial), o tema, o tribunal, o órgão, a classe, o número do processo, a data e o link do inteiro teor. Use SEMPRE que perguntarem como os tribunais vêm decidindo pedidos de urgência, qual a chance ou a taxa de deferimento de uma tese, o que se decide AGORA em 1º e 2º graus, em que vara ou tribunal uma tese passa, ou tratarem de liminar, tutela de urgência, tutela antecipada, efeito suspensivo, medida cautelar fiscal, DIFAL, protesto de CDA, CND, parcelamento, Simples Nacional, PIS/COFINS, execução fiscal, DJEN.
---

# Liminares e tutelas de urgência em matéria tributária (DJEN)

Base com **89.186 decisões de 01/2026 a 10/2026** — liminares, tutelas de urgência e efeitos suspensivos em matéria
tributária publicados no DJEN por TJs e TRFs —, atualizada toda semana no servidor do Órbita. Responda **a partir
desta base**. Cite sempre tribunal, órgão, classe, número do processo e data — é o que permite ao usuário localizar o
original.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_liminares(texto="execucao fiscal prescricao")` |
| Frase exata | `texto='"prescricao intercorrente"'` |
| Excluir termo | `texto="icms", sem=["penal"]` |
| Um período | `texto="iptu", ano="2026"` |
| Um órgão (vara, câmara, turma) | `texto="", orgao="1º Juizado Especial de Fazenda Pública"` |
| Um tribunal | `texto="difal", tribunal="TRF3"` |
| Só um desfecho | `texto="protesto cda", desfecho="deferida"` |
| Um tema, os mais novos primeiro | `texto="", tema="difal", ordem="recente"` |
| Os mais novos primeiro | `texto="icms", ordem="recente"` |
| Um julgado por processo | `texto="certidao negativa", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as decisões de urgência de um processo | `obter_liminares(documento="0052133-45.2026.8.27.2729")` |

## Cronologia

Liminar não se lê sem data. Ao citar qualquer decisão desta base:

1. **Informe a data.** A desta base é a da disponibilização no DJEN (o `ano` e a ordenação usam ela); a decisão é de
   poucos dias antes. Uma liminar pode ter sido revogada na sentença ou reformada no agravo: a base guarda o que foi
   publicado naquele dia, não o que vale hoje — `obter_liminares` com o número do processo traz as outras decisões do
   mesmo processo que estejam na base.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância (o documento em que os termos
   pesam mais vem primeiro, não o mais recente): `ordem="recente"` mostra o que se decide agora.

## Hierarquia

- **Não é jurisprudência, é publicação.** O DJEN traz o texto que o tribunal publicou para intimar; não há ementa nem
  tese. Serve para ver COMO se está decidindo e com que argumento, não para citar precedente consolidado — para isso,
  `orbita-fiscal:jurisprudencia-stf` e `orbita-fiscal:jurisprudencia-stj` (com `base="qualificados"`, os precedentes qualificados).
- **STF não está aqui** (não publica no DJEN) e o **STJ quase não decide liminar** — a base é de instâncias
  ordinárias: TJs e TRFs.
- **`desfecho` é inferido do dispositivo** (deferida, indeferida, parcial, ambíguo, sem verbo). Medido: 66,8% saem
  claros; o resto é o que o texto não permite classificar. Leia o dispositivo antes de afirmar o resultado.

## Limites

- **Cobertura é por dia coletado, não por período contínuo.** O DJEN começa em 2021 e a cobertura de 2021-24 é <8% da
  de 2025-26. Esta base traz uma semana útil de cada mês de janeiro/2026 a julho/2026 e, desde agosto de 2026, quase
  todo dia útil (a coleta, aos domingos, traz os 14 dias anteriores) — a ficha diz a data, e `cobertura_liminares()`
  mostra os dias com publicação de cada mês; ausência de um dia não é ausência de decisão.
- **Só o dispositivo.** O relatório e a fundamentação longa ficaram de fora por tamanho; a ficha mostra a janela
  inteira que a base guarda, e o `url` leva ao documento no tribunal.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
