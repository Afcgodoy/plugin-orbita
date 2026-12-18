---
name: legislacao-confaz
description: >-
  legislação do CONFAZ (Conselho Nacional de Política Fazendária): 18.904 atos de 1966 a 2026 — Convênios ICMS, Protocolos, Ajustes SINIEF, Atos COTEPE, Atos Declaratórios, Despachos e Resoluções — com ementa e TEXTO INTEGRAL de todos, data, publicação no DOU, RATIFICAÇÃO NACIONAL e marca de vigência (revogado ou alterado, com o ato que revogou ou alterou; efeitos suspensos; inconstitucional). Use SEMPRE que perguntarem sobre convênio ou protocolo de ICMS, benefício fiscal de ICMS (isenção, redução de base de cálculo, crédito outorgado ou presumido, diferimento), substituição tributária interestadual, MVA, PMPF, guerra fiscal, LC 24/1975, LC 160/2017 ou o Convênio ICMS 190/17, ou citarem um ato do CONFAZ pelo número.
---

# Legislação do CONFAZ

Atos extraídos do portal do CONFAZ (`confaz.fazenda.gov.br/legislacao`, as 20 famílias do menu LEGISLAÇÃO),
atualizados toda noite no servidor do Órbita.

| Conteúdo | Atos |
|---|---|
| Convênio ICMS (e os antigos Convênio ICM, Convênio, Convênio ECF, de Arrecadação) | 7.012 |
| Despacho (publica os convênios e protocolos aprovados) | 4.118 |
| Protocolo ICMS (e Protocolo ICM, Protocolo, ECF, IPVA) | 3.306 |
| Ato COTEPE/ICMS e Ato COTEPE | 2.724 |
| Ajuste SINIEF | 816 |
| Ato Declaratório (ratificação nacional dos convênios) | 623 |
| Resolução e páginas sem espécie (credenciamentos, manuais) | 305 |
| **Total** | **18.904** |

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (acentos ignorados, todas as palavras) | `pesquisar_atos_confaz(texto="isencao medicamentos")` |
| Frase exata | `pesquisar_atos_confaz(texto='"reducao da base de calculo"')` |
| Um ato pelo número e ano (o ano do ato) | `pesquisar_atos_confaz(numero="190", ano="2017")` |
| Só uma espécie | `pesquisar_atos_confaz(texto="pmpf", especie="Ato COTEPE")` |
| Por situação | `pesquisar_atos_confaz(situacao="revogado", especie="Protocolo")` |
| Período (ano do ato) | `pesquisar_atos_confaz(texto='"substituicao tributaria"', ano="2023-2026")` |
| Texto integral, por número | `obter_ato_confaz(numero="142", ano=2018, especie="Convênio ICMS")` |
| Texto integral, pelo endereço | `obter_ato_confaz(url="https://www.confaz.fazenda.gov.br/legislacao/convenios/2018/CV142_18")` |
| Texto integral na própria lista | `pesquisar_atos_confaz(numero="142", ano="2018", texto_integral=true, max=1)` |
| Os mais novos primeiro | `pesquisar_atos_confaz(texto='"fundo de combate a pobreza"', ordem="recente")` |
| O que a base cobre hoje | `cobertura_confaz()` |

## Hierarquia

- **Convênio do CONFAZ é quase sempre AUTORIZATIVO, não impositivo.** Ele permite que a unidade federada conceda o
  benefício; quem concede é o Estado, na sua própria legislação. Nunca responda que o contribuinte tem direito ao
  benefício só porque existe o convênio: confira a internalização no Estado (em `orbita-fiscal:legislacao-tributaria-mineira` para
  MG, em `orbita-fiscal:respostas-consulta-sefaz-sp` para a leitura paulista, e nas skills de legislação dos outros Estados). Quando o
  texto diz "ficam as unidades federadas autorizadas a", é autorizativo; quando diz "fica concedida" ou "os Estados
  concederão", é impositivo — e essa diferença muda a resposta.

## Limites

- **O que está aqui é o texto publicado pelo CONFAZ, não a legislação do seu Estado.** A base traz o acordo entre as
  unidades federadas; o que vale para o contribuinte é a norma estadual que o internalizou, com a redação e o prazo que
  aquele Estado adotou. Um convênio vigente pode não ter sido internalizado, e um Estado pode ter internalizado com
  prazo menor.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
