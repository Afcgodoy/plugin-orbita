---
name: respostas-consulta-sefaz-sp
description: >-
  Respostas de Consulta Tributária (RC) da SEFAZ-SP: 16,2 mil respostas de 2012 a 2026, com ementa, relato e interpretação integrais, pesquisáveis por texto, tema, tributo, ano e norma citada, e avisos de resposta sem efeitos. Use SEMPRE que o usuário perguntar sobre o entendimento ou a posição da fazenda paulista, Resposta de Consulta, RC nº tal, consulta tributária de SP, ou quiser saber como São Paulo interpreta um tema de ICMS (substituição tributária, crédito, diferimento, alíquota, base de cálculo, isenção, obrigações acessórias, NF-e, CFOP, CST/CSOSN, importação, DIFAL, Simples Nacional, armazém geral, industrialização por conta de terceiro, MVA/IVA-ST) ou de ITCMD, IPVA e ITBI paulistas.
---

# Respostas de Consulta Tributária — SEFAZ-SP

Cerca de **16,2 mil respostas** publicadas pela Consultoria Tributária da Secretaria da Fazenda e Planejamento de São
Paulo entre **2012 e 2026** (`legislacao.fazenda.sp.gov.br`), atualizadas no servidor do Órbita;
`cobertura_respostas_sp()` dá os números do dia e a data da última carga. A base guarda o **inteiro teor** — ementa,
relato e interpretação —, o que torna desnecessário e arriscado reconstruir de memória a ementa ou o raciocínio de uma
RC.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (acentos são ignorados) | `pesquisar_respostas_sp(texto="substituicao tributaria autopecas")` |
| Frase exata | `pesquisar_respostas_sp(texto='"armazem geral"')` |
| Vários termos, frase entre eles | `pesquisar_respostas_sp(texto='transferencia "mesmo titular" credito')` |
| Ficha de uma resposta | `obter_resposta_sp(identificador="RC 33903/2026")` |
| Texto integral | `obter_resposta_sp(identificador="RC 33903/2026", texto=true)` |
| Respostas posteriores sobre o mesmo assunto | `respostas_sp_posteriores(identificador="RC 25909/2022")` |
| Só as **não modificadas pela SEFAZ** (não é o mesmo que "atuais") | `pesquisar_respostas_sp(texto="difal", situacao="vigente")` |
| Só as sem efeitos | `listar_respostas_sp(situacao="sem-efeitos")` |
| Recorte de período | `pesquisar_respostas_sp(texto="arla 32", ano_de=2020, ano_ate=2026)` (ou `desde`/`ate`, AAAA-MM-DD, pela data do ato) |
| Quem citou uma norma | `respostas_sp_por_norma(norma="artigo 313-W")` |
| Um número e suas modificativas | `listar_respostas_sp(numero=25909)` |
| Restringir a um campo | `pesquisar_respostas_sp(texto="paletes", campo="ementa")` (ou `assunto`, `relato`, `interpretacao`, `corpo_integral`, `normas_citadas`, `texto_sem_efeitos`) |

## O que não cobre

- **Nada anterior a 2012.** O portal removeu do índice as RCs mais antigas.
- **Só o que a SEFAZ publicou.** Cerca de metade dos números da sequência nunca foi ao ar — se o usuário citar um número
  ausente, diga que ele não consta da base publicada, em vez de supor teor.
- **O consulente nunca é identificado** ("a Consulente").
- 449 respostas antigas em texto corrido: o corpo fica em `corpo_integral`, sem relato/interpretação separados.
- Respostas publicadas depois da última carga (`cobertura_respostas_sp()`).

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
