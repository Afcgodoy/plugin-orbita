---
name: acordaos-crf-am
description: >-
  acórdãos do CRF/AM (Conselho de Recursos Fiscais da SEFAZ-AM), a 2ª instância do contencioso administrativo tributário amazonense: 9.680 acórdãos de 2001 a 2026 das Câmaras de Julgamento e do Conselho Pleno, com número, processo, AINF, recurso, interessado, relator, sessão, desfecho e votação. Use SEMPRE que perguntarem como o CRF do Amazonas decide um tema de ICMS, IPVA ou ITCMD, pedirem acórdão, ementa ou precedente do CRF/AM, citarem número de acórdão (043/2017-2ªC), de processo ou de AINF, perguntarem sobre recurso de ofício, voluntário, revisão de ofício, recurso de revista ou extraordinário, ou tratarem de Zona Franca de Manaus, incentivos fiscais, ICMS antecipado, substituição tributária, crédito, decadência, nulidade ou multa no Amazonas.
---

# Acórdãos do CRF/AM

Base com os **acórdãos do Conselho de Recursos Fiscais da SEFAZ-AM (CRF/AM)**: 9.680 acórdãos, atualizada no servidor
do Órbita. Por órgão: 1ª Câmara (4.855), 2ª Câmara (4.260), 3ª Câmara (16), Conselho Pleno (549). Por recurso: De
ofício (4.781), Revisão de ofício (2.494), Voluntário (1.915), Revista (180). Responda **a partir desta base**. Cite
sempre o número (`Acórdão 043/2017-2ªC`), a data da sessão e o relator — é o que permite ao usuário localizar o
original.

A fonte é a **SEFAZ-AM**: o sistema de decisões do CRF (sistemas.sefaz.am.gov.br/crf) — o legado, um HTML por acórdão,
e o novo, o PDF assinado no e-Doc, com o número, o órgão, o recurso, o interessado e o relator da lista do site; cada
ficha traz o link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_am(base="crfam", texto="credito estimulo")` |
| Frase exata | `texto='"substituicao tributaria" decadencia'` |
| Excluir termo | `texto="multa", sem=["decadencia"]` |
| Um período | `texto="decadencia", ano="2022-2025"` |
| Um órgão | `texto="decadencia", orgao="Conselho Pleno"` |
| Pelo recurso | `texto="nulidade", recurso="Revisão de ofício"` |
| Pelo resultado do recurso | `texto="antecipado", resultado="provido"` |
| Pelo desfecho do AINF | `pesquisar_am(base="crfam", lancamento="nulo", ordem="recente")` |
| Um processo (e a decisão da Auditoria em `orbita-fiscal:decisoes-primeira-instancia-am`) | `pesquisar_am(base="crfam", processo="16576/99")` |
| Um AINF | `pesquisar_am(base="crfam", auto="088.941-5")` |
| Um interessado | `pesquisar_am(base="crfam", parte="Mercantil Nova Era")` |
| Um relator | `texto="decadencia", relator="Eva Simone"` |

## Limites

- **O texto é o publicado pelo CRF**: de 2001 a 2020, o HTML do sistema legado (8.799 acórdãos, `sistema="legado"`); de
  2020 a 2026, o PDF assinado do sistema novo (881, `sistema="novo"`; OCR só nas páginas sem texto, com aviso). 131
  acórdãos vêm sem ementa no texto e 49 são só o modelo vazio que o site publica (a ficha avisa: veja o processo no
  CRF); 365 vêm sem data (nem a sessão nem a publicação no texto).
- **O órgão** é o do texto quando a pasta do site diverge (a ficha avisa).
- **Só o que o CRF publica**, e a ausência de resultado não prova ausência de julgado.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
