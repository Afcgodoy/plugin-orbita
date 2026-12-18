---
name: solucoes-consulta-rfb
description: >-
  Soluções de Consulta da Receita Federal: 16,4 mil atos de 1987 a 2026 (SC, SD e SCI), com ementa e inteiro teor pesquisáveis por texto, assunto, órgão, ano e norma citada, e avisos de reforma, vinculação e ineficácia. Use SEMPRE que perguntarem o entendimento da Receita Federal, Solução de Consulta, SC Cosit nº tal, Solução de Divergência, consulta fiscal federal, ou como a RFB interpreta tributo federal (IRPJ, CSLL, PIS/Pasep, Cofins, IRPF, IRRF, IPI, IOF, ITR, CIDE, contribuição previdenciária, Simples Nacional, classificação de mercadorias/NCM, retenção na fonte, lucro presumido, regime aduaneiro, obrigação acessória, PER/DCOMP, consulta ineficaz).
---

# Soluções de Consulta — Receita Federal do Brasil

Cerca de **16,4 mil atos** do sistema Normas da RFB (`normas.receita.fazenda.gov.br`), atualizados no servidor do
Órbita; `cobertura_solucoes_rfb()` dá os números do dia e a data da última carga (`ultima_carga`).

| Espécie | Atos (29/09/2026) | O que é |
|---|---|---|
| Solução de Consulta (SC) | ~15,6 mil | Resposta a consulta formulada por sujeito passivo |
| Solução de Divergência (SD) | ~370 | Uniformiza entendimento quando SCs divergem |
| Solução de Consulta Interna (SCI) | ~260 | Consulta formulada por unidade da própria RFB |

Responda a partir desta base. Ela guarda o **inteiro teor** — ementa, relatório, fundamentos e conclusão — de ~90% dos
atos, o que torna desnecessário e arriscado reconstruir de memória a ementa ou o raciocínio de uma SC. Números de SC
são fáceis de confundir: há sequências numéricas paralelas por órgão, e o mesmo número reaparece a cada ano.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (acentos são ignorados) | `pesquisar_solucoes_rfb(texto="credito presumido agroindustria")` |
| Frase exata | `pesquisar_solucoes_rfb(texto='"lucro presumido"')` |
| Ficha de um ato | `obter_solucao_rfb(identificador="SC Cosit nº 160/2026")` |
| Desempatar identificador repetido | `obter_solucao_rfb(id_ato="80297")` |
| Inteiro teor | `obter_solucao_rfb(identificador="SC Cosit nº 160/2026", texto=true)` |
| Atos posteriores sobre o mesmo assunto | `solucoes_rfb_posteriores(identificador="SC Cosit nº 35/2025")` |
| Só o que não foi reformado | `pesquisar_solucoes_rfb(texto="pis cofins insumo", situacao="vigente")` |
| Só as reformadas | `listar_solucoes_rfb(situacao="reformada")` |
| Só as consultas declaradas ineficazes | `listar_solucoes_rfb(situacao="ineficaz")` |
| Vinculadas a Cosit reformada | `listar_solucoes_rfb(situacao="vinculada")` |
| Recorte de período | `pesquisar_solucoes_rfb(texto="difal", ano_de=2020, ano_ate=2026)` |
| Quem citou uma norma | `solucoes_rfb_por_norma(norma="Lei nº 9.430")` (também `"IN RFB 2.058"`, `"LC 123"`, `"Decreto-Lei 1.598"`, `"CTN"`) |

## O que não cobre

- **~1,7 mil atos (~10%) só têm ementa**: em ~1,6 mil a própria fonte não tem nada além da ementa; em 76 o PDF usa
  fontes Type3 sem mapa Unicode e nenhuma extração o recupera (a íntegra existe no portal: abra o link). A ficha
  avisa; nesses casos, não afirme o que o relatório ou os fundamentos diriam.
- **Quase nada antes de 2001.** O portal indexa SC a partir de 2001; há um único ato de 1987.
- **~450 atos sem campo de situação** — os que só existem na página legada do portal ("Não informada").
- **O consulente nunca é identificado** (sigilo fiscal).
- Atos publicados depois da última carga não estão na base (`cobertura_solucoes_rfb()` mostra a data).

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
