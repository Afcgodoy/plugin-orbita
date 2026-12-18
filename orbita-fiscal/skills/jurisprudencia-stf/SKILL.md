---
name: jurisprudencia-stf
description: >-
  jurisprudência do STF (Supremo Tribunal Federal): TODOS os 371 mil acórdãos desde 1892 com ementa integral, tese, tema, relator, datas e link; os 1.487 temas de repercussão geral com tese, situação e vigência; as 799 súmulas (63 vinculantes); as 753 mil decisões monocráticas com o texto inteiro; o inteiro teor de 119 mil acórdãos; o Informativo; e os precedentes qualificados com o voto vencedor. Use SEMPRE que perguntarem como o STF decide um tema, pedirem precedente, tese, ementa ou acórdão do Supremo, citarem tema de RG (ex. Tema 69), ADI, ADC, ADO, ADPF, RE, ARE, súmula ou súmula vinculante, ou tratarem de controle de constitucionalidade, repercussão geral, modulação de efeitos, tributário constitucional ou direitos fundamentais.
---

# Jurisprudência do STF

Extraída da API de jurisprudência do Supremo Tribunal Federal (`jurisprudencia.stf.jus.br`) e do portal de
repercussão geral, atualizada toda noite no servidor do Órbita. **Sem recorte**: a base inteira.

| Base (`base=`) | Conteúdo | Registros | Período |
|---|---|---|---|
| `acordaos` (padrão) | acórdãos com ementa integral, classe, relator, órgão, datas, tese e tema de RG quando há, link do PDF; inteiro teor de 119 mil (com `integral=true` e `integral_stf`) | **371.655 (todos)**, inclusive os anteriores à CF/88 | 1892–2026 |
| `rg` | temas de repercussão geral: título, descrição, leading case, situação, tese integral, acórdão vinculado com ementa, avisos de vigência | 1.487 (todos) | 2007–2026 |
| `sumulas` | súmulas e súmulas vinculantes: enunciado, situação, legislação, observações | 799 (736 + 63 vinculantes, todas) | 1963–2025 |
| `decisoes` | decisões monocráticas, **todas as classes** (RE, ARE, HC, Rcl, MS, ADI...): início do texto na ficha, texto inteiro com `integral_stf` | **753.435 (todas)** | 1968–2026 |

## Chamadas

| Objetivo | Chamada |
|---|---|
| Tema de RG pelo número | `pesquisar_stf(base="rg", tema=69)` |
| Temas de RG por assunto, texto inteiro | `pesquisar_stf(base="rg", texto="iptu", texto_inteiro=true)` |
| Temas pendentes de mérito | `pesquisar_stf(base="rg", texto="servidor", situacao="repercussao geral publicado")` |
| Acórdãos que fixaram ou citam um tema | `pesquisar_stf(tema=69, ano="2024-2026")` |
| Só por data, sem ordenar por força | `pesquisar_stf(texto='"coisa julgada"', ordem="recente")` |
| Uma ADI específica, ementa integral | `pesquisar_stf(classe="ADI", numero=6688, texto_inteiro=true)` |
| Só cautelares em ADI | `pesquisar_stf(classe="ADI-MC", texto='"efeito suspensivo"')` |
| Controle concentrado num período | `pesquisar_stf(texto="modulacao de efeitos", classe="ADPF", ano="2020-2026")` |
| Por relator e órgão | `pesquisar_stf(texto="imunidade", relator="Dias Toffoli", orgao="pleno")` |
| Súmula vinculante por palavra | `pesquisar_stf(base="sumulas", vinculante=true, texto="algemas")` |
| Súmula pelo número | `pesquisar_stf(base="sumulas", numero=473, texto_inteiro=true)` |
| Decisões monocráticas numa ADC | `pesquisar_stf(base="decisoes", classe="ADC", numero=99)` |

## O que não cobre

**Não se sabe, para a esmagadora maioria dos acórdãos, se um precedente posterior os superou.** A linha
`Precedente:` — com `acórdão ANTERIOR à tese: confira se foi superado` — depende de o acórdão dizer a que tema ele
pertence ou de citar o número do tema no texto. Nos **acórdãos desta base não existe campo de tema**: há só o
booleano `is_rg_merito` (marcado em 401 dos 62.415 acórdãos da faixa de 2020 em diante) e o `rg_tema_numero` dos
próprios julgados de repercussão geral. No STJ o quadro é o mesmo: `temas_numeros` está preenchido em 2.703 de 117.814
acórdãos (2,29%), só nos que fixaram a tese. O cruzamento, portanto, é impossível para **100% dos acórdãos do STF** e
para **97,7% dos do STJ**. A promessa "Precedente: acórdão ANTERIOR à tese" só opera quando a consulta é feita por
`tema=N` ou quando o número do tema foi **casado no texto** da citação. **A ausência dessa linha não atesta que o
acórdão continua válido** — para saber o que vale hoje, consulte a base `rg` e a base `qualificados`.

## Hierarquia

A base guarda tudo o que o STF publicou, inclusive decisões que o próprio Tribunal depois superou. Contradições
aparecem em quatro formas, e a ficha ajuda a detectar cada uma:

1. **Órgão.** Tese de repercussão geral e súmula vinculante obrigam todos os juízos; acórdão do Plenário sem tese vale
   como jurisprudência do Tribunal; acórdão de Turma é a posição de 5 ministros e pode divergir da outra Turma; decisão
   monocrática é a posição de um ministro. O desempate da ordem padrão, o `ordem="hierarquia"` e o rótulo no fim da
   primeira linha (`★ fixa tese…`, `Plenário`, `Turma`) seguem essa escala. Nunca apresente decisão de Turma como
   "entendimento do STF" quando o Plenário decidiu em sentido contrário.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
