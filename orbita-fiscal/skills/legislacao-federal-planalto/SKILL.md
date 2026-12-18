---
name: legislacao-federal-planalto
description: >-
  legislação federal do acervo oficial do Planalto: 75.405 normas de 1808 a 2026 — Constituição, emendas, leis complementares e ordinárias, MPs, decretos-leis, decretos, leis delegadas e resoluções — com espécie, número, data, ementa, SITUAÇÃO DE VIGÊNCIA, norma revogadora e o TEXTO INTEGRAL em vigor de TODAS, pesquisável e legível por artigo. Use SEMPRE que perguntarem se uma lei federal está em vigor, quando e por qual norma foi revogada, o que diz um artigo de lei federal, qual norma rege um tributo federal, em que lei ou decreto aparece um tema, ou citarem número de lei, decreto, MP, lei complementar ou emenda; também para reforma tributária (IBS, CBS, IS), CTN, prescrição e decadência, processo administrativo fiscal e execução fiscal.
---

# Legislação federal — acervo do Planalto

Duas camadas, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Catálogo + texto | **75.405 normas** (1808–2026), uma por norma, com espécie, número, ano, data, ementa, **situação de vigência**, norma revogadora e o texto integral em vigor | `pesquisar_normas_planalto` | "Essa lei existe? de quando é? ainda vale? quem a revogou? em que norma aparece este tema?" |
| Texto de uma norma | O texto de **qualquer** norma do catálogo: o artigo, os trechos com um termo ou o texto inteiro | `texto_norma_planalto` | "O que diz o artigo?" |

`cobertura_planalto()` diz o que a base contém hoje: normas por década, espécie e situação, quantas têm texto
compilado, redação superada ou revogação parcial, o núcleo tributário e a última carga.

## Cronologia

O catálogo traz **48.466 normas sem nota de revogação** e **26.939 marcadas como revogadas**, com o número da norma
revogadora. Ao responder:

1. **Diga a situação.** Nunca cite norma como aplicável sem conferir a situação e os `avisos`. Se veio `⚠ REVOGADA`,
   vá à norma revogadora antes de responder.

## Hierarquia

Constituição → emenda constitucional → **lei complementar** → lei ordinária, medida provisória, lei delegada,
decreto-lei → **decreto** (regulamento) → portaria, resolução, instrução normativa → parecer e orientação.

O que essa ordem decide na prática, em matéria tributária:

- **Só lei complementar** pode fixar normas gerais de direito tributário (CF, art. 146), instituir empréstimo
  compulsório, IGF, contribuição residual e disciplinar o ICMS nacional. Decreto que crie obrigação nova é ilegal, não
  apenas irregular.
- **Decreto regulamenta, não institui.** RIR, RIPI e Regulamento Aduaneiro consolidam o que a lei já disse; ao
  citá-los, aponte também a lei de origem.

## Limites

- **Uma linha por norma.** O acervo bruto do Planalto tem 106.261 páginas, incluindo versões de impressão, anexos
  avulsos e a página compilada ao lado da original; a base tem uma linha por norma, com a maior versão de texto, e o
  endereço do compilado quando existe.
- **O texto é o da página na data da coleta**, não uma consolidação oficial: a página baixada não é baixada de novo
  quando a norma é alterada depois. Para norma alterada recentemente, confira o endereço oficial.
- **A situação vem do Planalto**, que é a fonte oficial, mas não é registro de vigência: ver **Cronologia**.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
