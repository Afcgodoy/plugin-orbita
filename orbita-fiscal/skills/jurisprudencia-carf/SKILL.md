---
name: jurisprudencia-carf
description: >-
  jurisprudência do contencioso administrativo fiscal FEDERAL: 473 mil acórdãos do CARF, da Câmara Superior (CSRF) e dos antigos Conselhos de Contribuintes, 1973 a 2026, com ementa, dispositivo, resultado, colegiado, relator e INTEIRO TEOR pesquisável. Use SEMPRE que perguntarem como o CARF ou a CSRF decidem tema de tributo federal, pedirem acórdão ou jurisprudência administrativa federal, citarem número de acórdão (ex.: 9101-006.636, 3402-002.172, CSRF/01-03.281), ou tratarem de ágio, trava de 30%, planejamento tributário, preços de transferência, crédito de PIS/Cofins, conceito de insumo, IRPJ, CSLL, IRPF, omissão de receitas, contribuição previdenciária, IPI, aduaneiro, compensação, multa isolada, decadência, voto de qualidade ou súmula CARF.
---

# Jurisprudência do CARF

Cerca de **473 mil acórdãos** do índice público do CARF (`acordaos.economia.gov.br`), atualizados toda noite no
servidor do Órbita; `cobertura_carf()` dá os números do dia e a data da última carga. Três eras institucionais: os
antigos Conselhos de Contribuintes (até 2008), o CARF (2009 em diante) e a Câmara Superior de Recursos Fiscais.

Responda a partir desta base. Números, ementas e relatores de acórdão são fáceis de confundir — são quase meio
milhão de decisões, com numeração que mudou três vezes em cinquenta anos. Reconstruir de memória é o erro mais caro
possível aqui.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (acentos ignorados) | `pesquisar_acordaos_carf(texto="insumo credito")` |
| Frase exata | `pesquisar_acordaos_carf(texto='"trava de 30"')` |
| **Procurar na fundamentação (inteiro teor)** | `pesquisar_acordaos_carf(texto="conceito de insumo", campo="inteiro_teor")` |
| Ementa + dispositivo + inteiro teor | `campo="tudo"` |
| Só Câmara Superior | `orgao="CSRF"` |
| Colegiado específico | `colegiado="9101"` |
| Recorte temporal | `de=2020, ate=2026` ou `ano=2025` (ano da sessão) |
| Por resultado | `resultado="dado provimento"` |
| Por critério de votação | `votacao="voto de qualidade"` |
| **Dimensionar a jurisprudência** | `contar_acordaos_carf(por="resultado", texto="agio amortizacao", orgao="CSRF")` |
| Quem mais relatou o tema | `contar_acordaos_carf(por="relator", texto="...")` |
| Ficha completa | `obter_acordao_carf(numero="9101-006.636")` |

## Limites

- **Cerca de 110 mil acórdãos do índice do CARF não têm ementa** e ficam fora (582 mil no índice → 474 mil na base).
- **~9,7 mil registros (2%) têm conflito de origem**: a seção indexada contradiz o número. A base confia no número e
  marca `origem_conflito`.
- **~16,6 mil acórdãos não têm texto de dispositivo** e ficam sem `resultado`; ~4 mil não têm ementa (achados pelo
  dispositivo ou pelo inteiro teor).
- **~9,3 mil acórdãos não têm inteiro teor extraível** (PDF digitalizado sem camada de texto; `tem_inteiro_teor`):
  use a ementa e o PDF.
- **O inteiro teor dos acórdãos antigos vem de OCR** e tem erros em nomes e números; para antes de ~2005, prefira a
  ementa.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
