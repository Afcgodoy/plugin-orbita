---
name: resolucoes-conat-ce
description: >-
  resoluções do CONAT (Contencioso Administrativo Tributário do Ceará), o contencioso administrativo tributário cearense: 6.034 documentos — as resoluções das Câmaras de Julgamento (1ª a 4ª, 2ª instância) e da Câmara Superior do Conselho de Recursos Tributários de 2009 a 2023 e as súmulas do CONAT —, com ementa, texto, número, Câmara, sessão, relator, processo, auto de infração, contribuinte, recurso e resultado.
---

# Resoluções do CONAT do Ceará

Base com as **resoluções do Conselho de Recursos Tributários (CRT) do Contencioso Administrativo Tributário do Ceará
(CONAT)**: 6.034 documentos — 2ª instância (5.765), Câmara Superior (234), 1ª instância (21), súmula (14). Por ano:
2009 (1), 2011 (1), 2016 (49), 2017 (971), 2018 (956), 2019 (1.007), 2020 (596), 2021 (1.119), 2022 (993), 2023 (306).
As fontes públicas (a página do Conat, a numeração das resoluções) são conferidas toda semana, e o que muda é carregado
no servidor do Órbita. Responda **a partir desta base**. Cite sempre o número com a Câmara (`Resolução 63/2021 da 4ª
Câmara`, `Resolução 5/2019 da Câmara Superior`, `Súmula CONAT nº 11`), a data da sessão e o relator — é o que permite
ao usuário localizar o original.

A fonte é a **SEFAZ-CE**: os PDFs das resoluções do Conselho de Recursos Tributários que o servidor público de arquivos
da SEFAZ guarda (servicos.sefaz.ce.gov.br) e o PDF das Súmulas do CONAT (página "Legislação Conat"); cada ficha traz o
link do original (`url`).

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_ce(base="conatce", texto="omissao vendas levantamento estoque")` |
| Frase exata | `texto='"icms antecipado" transferencia'` |
| Excluir termo | `texto="credito indevido", sem=["energia"]` |
| Um período | `texto="decadencia", ano="2021-2023"` |
| Só a Câmara Superior | `texto='"recurso extraordinario"', instancia="Câmara Superior"` |
| As súmulas | `pesquisar_ce(base="conatce", instancia="súmula")` |
| Uma Câmara | `texto="nulidade", orgao="2ª Câmara"` |
| Pelo recurso | `texto="estoque", recurso="reexame necessário"` |
| Pelo resultado do lançamento | `texto="antecipado", lancamento="improcedente"` |
| Um processo (Câmara e Câmara Superior) | `obter_ce(base="conatce", documento="1/3464/2018")` ou `pesquisar_ce(base="conatce", processo="1/3464/2018")` |
| Um auto de infração | `pesquisar_ce(base="conatce", auto="1/201806808-6")` (ou um trecho dele) |
| Um contribuinte | `pesquisar_ce(base="conatce", sujeito="BOMPREÇO")` |

## Cronologia

1. **Informe a data da sessão** e a norma da época: até 2023 o ICMS era a Lei 12.670/1996 (hoje a Lei 18.665/2023) e o
   RICMS era o Decreto 24.569/1997 (hoje o Decreto 33.327/2019 e o 34.605/2022) — as resoluções antigas citam os textos
   antigos.
2. **Desconfie do primeiro resultado**: com texto, a ordem é por relevância; para a posição mais nova,
   `ordem="recente"` com termos precisos ou filtros.
3. **A base vai de 2009 a 2023**: as resoluções de 2024 em diante estão só no Conat Juris
   (conatjuris.sefaz.ce.gov.br), que exige captcha e ainda não entrou. Para a posição de agora, diga isso ao usuário.

## Limites

- **O texto é o PDF publicado pela SEFAZ-CE.** O número, a Câmara e o ano vêm do nome do arquivo (o do sistema);
  sessão, processo, auto, partes e relator, do cabeçalho do próprio PDF. Os PDFs de 2017 a 2019 são digitalizados com
  OCR: nomes e números podem sair com erro de leitura (a ficha avisa ⚠ quando o número impresso difere do arquivo);
  97 resoluções são só imagem, sem texto (a ficha avisa) — para elas, abra o PDF (`url`).
- **Só o que a SEFAZ publica**, e a ausência de resultado não prova ausência de julgado.
- **LGPD:** as resoluções citam nomes de contribuintes (empresas e, às vezes, pessoas físicas). Pseudonimize pessoas
  físicas em texto que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
