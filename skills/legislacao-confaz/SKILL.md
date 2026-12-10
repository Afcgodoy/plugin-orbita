---
name: legislacao-confaz
description: >-
  legislação do CONFAZ (Conselho Nacional de Política Fazendária): 18.904 atos de 1966 a 2026 — Convênios ICMS,
  Protocolos, Ajustes SINIEF, Atos COTEPE, Atos Declaratórios, Despachos e Resoluções — com ementa e TEXTO INTEGRAL de
  todos, data, publicação no DOU, RATIFICAÇÃO NACIONAL e marca de vigência (revogado ou alterado, com o ato que revogou
  ou alterou; efeitos suspensos; inconstitucional). Use SEMPRE que perguntarem sobre convênio ou protocolo de ICMS,
  benefício fiscal de ICMS (isenção, redução de base de cálculo, crédito outorgado ou presumido, diferimento),
  substituição tributária interestadual, MVA, PMPF, guerra fiscal, LC 24/1975, LC 160/2017 ou o Convênio ICMS 190/17,
  ou citarem um ato do CONFAZ pelo número. Atenção: convênio do CONFAZ quase sempre AUTORIZA o Estado, não concede o
  benefício ao contribuinte — confira a internalização na legislação estadual. Responda A PARTIR DESTA BASE, não de
  memória nem da web.
---

# Legislação do CONFAZ

Atos extraídos do portal do CONFAZ (`confaz.fazenda.gov.br/legislacao`, as 20 famílias do menu LEGISLAÇÃO),
atualizados toda noite no servidor do Orbita.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_atos_confaz`, `obter_ato_confaz` e `cobertura_confaz`).
Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações
› Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a
assinatura não está ativa, diga isso ao usuário — não responda de memória.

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

O **texto integral** está em todos os atos. Ano do ato de 1966 a 2026; data de celebração de 08/03/1968 a 2026 (1.797
atos não têm data no portal, 31 nem ano). Ratificação nacional registrada em 5.330. Situação: vigente 17.378; alterado
1.290; revogado 231; efeitos suspensos 2; inconstitucional 3. Esses números são da carga de setembro de 2026 e crescem
toda noite: `cobertura_confaz()` dá os de hoje (atos por ano, espécie e situação, ratificações, última carga e
ressalvas).

Responda a partir desta base. Números e anos de convênio são fáceis de confundir de memória: o mesmo número se repete
a cada ano e entre espécies (Convênio ICMS 52/91 ≠ Protocolo ICMS 52/91).

## Fluxo

1. Ache o ato: pelo número e ano quando ele foi citado (`pesquisar_atos_confaz(numero="190", ano="2017")` ou direto
   `obter_ato_confaz(numero="190", ano=2017, especie="Convênio ICMS")`), senão pelas palavras do tema
   (`pesquisar_atos_confaz(texto="credito outorgado", especie="Convênio ICMS")`).
2. Leia os **`avisos`** de cada ato antes de citar: `⚠ REVOGADO` e `⚠ ALTERADO depois` trazem o ato que revogou ou
   alterou (`revogado_por`, `alterado_por` — leia a redação em vigor nele); `⚠ EFEITOS SUSPENSOS` e `⚠
   INCONSTITUCIONAL` tiram o ato do direito vigente; a nota `⚠ AAAA-MM-DD` (campo `notas`) é prazo já vencido achado no
   próprio texto.
3. Leia o texto antes de afirmar o alcance (cláusulas, prazo, Estados signatários): `obter_ato_confaz` traz o texto
   integral em `texto`, e `pesquisar_atos_confaz(..., texto_integral=true)` o traz na própria lista. O `texto_trecho`
   da busca é a passagem que casou.
4. Cite espécie, número/ano e data de celebração; a publicação no DOU (`publicacao`) e a ratificação (`ratificacao`)
   vêm em cada ato, e o endereço do ato no portal (`url`) é o identificador.

## Chamadas

`pesquisar_atos_confaz(texto="credito outorgado", especie="Convênio ICMS", ano="2020-2026")`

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

Filtros: `especie` e `situacao` aceitam trecho, sem acento (`especie="protocolo"` pega Protocolo ICMS, ICM, ECF e
IPVA); `numero` compara o número inteiro (`numero="8"` acha o "08"). `ano` é o **ano do ato**, não o da publicação: o
Convênio ICMS 190/17 saiu no DOU em 2018 e é de 2017. `max` muda o número de resultados. Não há exclusão de termo:
refine com mais palavras ou com os filtros.

`obter_ato_confaz` pelo número pode devolver mais de um registro em `atos`: o mesmo número se repete entre espécies (por
isso passe `especie`) e o portal às vezes publica o ato e a retificação em páginas separadas (`… - RETIFICAÇÃO`).
Leia o título de cada um.

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata (`credito outorgado` acha mais que `"credito outorgado"`). A busca varre o título (peso 4), a ementa (peso 3) e
o texto integral (peso 1).

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três atos, a
busca recua sozinha para a **ampla**: passam a valer os atos com **pelo menos uma** das palavras, descartadas as de
ligação; os que casaram com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais.
O campo `busca_ampla` da resposta diz quantos casaram com tudo e quais palavras entraram — **diga isso ao usuário**,
senão a lista se leria como casamento exato. `estrito=true` desliga o recuo, e é o que se usa para conferir se um termo
existe mesmo na base; `amplo=true` o força, inclusive na ordem por data, onde o recuo não entra sozinho. Ele também
não entra quando a consulta traz **número** ou **frase curta entre aspas**: nesses casos a resposta diz qual campo
usar.

**Ordenação.** Com `texto` o padrão é **relevância**: vem primeiro o ato em que os termos pesam mais, não o mais
recente. `ordem="recente"` e `ordem="antiga"` ordenam pela data de celebração; numa consulta só de filtro, sem texto, o
padrão é a data. **O ato recente que não coube na lista vem à parte**, em `anexo_recentes`; a lista principal não é
reordenada. O campo `mais_recente` (`↻ a mais recente sobre este tema é …`) diz qual é o ato mais novo que casou e onde
ele está. A `cauda` lista só o título e o endereço dos resultados seguintes: para ver um deles, aumente `max` ou abra-o
com `obter_ato_confaz(url=...)`. Atos de texto idêntico (duas páginas do mesmo ato, como o original e o compilado) saem
agrupados, e o campo `agrupamento` diz quantos.

## Hierarquia: onde este ato pesa

- **Convênio do CONFAZ é quase sempre AUTORIZATIVO, não impositivo.** Ele permite que a unidade federada conceda o
  benefício; quem concede é o Estado, na sua própria legislação. Nunca responda que o contribuinte tem direito ao
  benefício só porque existe o convênio: confira a internalização no Estado (em `orbita-fiscal:legislacao-tributaria-mineira` para
  MG, em `orbita-fiscal:respostas-consulta-sefaz-sp` para a leitura paulista, e nas skills de legislação dos outros Estados). Quando o
  texto diz "ficam as unidades federadas autorizadas a", é autorizativo; quando diz "fica concedida" ou "os Estados
  concederão", é impositivo — e essa diferença muda a resposta.
- **Ratificação nacional é condição de eficácia** (art. 4º da LC 24/1975): o convênio só produz efeito depois do Ato
  Declaratório que o ratifica, publicado no DOU. O campo `ratificacao` traz a data; convênio sem ela pode ser recente
  demais ou não ter sido ratificado, e a ficha não afirma vigência que a fonte não declara.
- **A escala é esta**: Constituição e LC 24/1975 → Convênio ICMS (todos os Estados, unanimidade para benefício) →
  Protocolo ICMS (só entre os Estados signatários, e **não pode** criar benefício fiscal) → Ajuste SINIEF (obrigação
  acessória, documento e escrituração) → Ato COTEPE (operacionaliza) → Despacho (publica). Benefício concedido por
  protocolo, sem convênio, é inválido — diga isso quando aparecer.
- **Prorrogação é a regra, não a exceção.** Benefício de ICMS costuma ter prazo e ser prorrogado por convênio
  posterior. Antes de afirmar que um benefício acabou, procure a prorrogação pelo número do convênio de origem
  (`pesquisar_atos_confaz(texto="prorroga 52/91", ordem="recente")`); o campo `altera` de cada ato diz qual ato ele
  modifica.
- Para a norma estadual que internaliza o convênio, `orbita-fiscal:legislacao-tributaria-mineira` (MG) e as demais skills de
  legislação estadual; para a interpretação do fisco, `orbita-fiscal:consultas-contribuinte-icms-mg` e `orbita-fiscal:respostas-consulta-sefaz-sp`;
  para a lei federal (LC 24/1975, LC 87/1996, LC 160/2017, LC 214/2025 e a EC 132/2023), `orbita-fiscal:legislacao-federal-planalto`;
  para o contencioso, `orbita-fiscal:acordaos-ccmg` e `orbita-fiscal:jurisprudencia-tjmg-tributario`.

## Limites

- **O que está aqui é o texto publicado pelo CONFAZ, não a legislação do seu Estado.** A base traz o acordo entre as
  unidades federadas; o que vale para o contribuinte é a norma estadual que o internalizou, com a redação e o prazo que
  aquele Estado adotou. Um convênio vigente pode não ter sido internalizado, e um Estado pode ter internalizado com
  prazo menor.
- **A marca de vigência é piso, não teto.** `revogado` e `alterado` saem de remissão expressa de outro ato do próprio
  acervo; acordo sem marca pode ter sido alterado por ato que não o cita pelo link, ou ter perdido eficácia pelo decurso
  do prazo. O campo `notas` sinaliza prazo já vencido encontrado no próprio texto. A `ressalva` de cada resposta repete
  isso.
- **Reforma tributária.** A EC 132/2023 e a LC 214/2025 extinguem o ICMS em degraus até 2033. Os convênios seguem
  operando na transição, e o Convênio ICMS 190/17 (LC 160/2017) rege a convalidação dos benefícios da guerra fiscal e
  os prazos de fruição. Ao citar benefício de ICMS para o futuro, diga em que degrau da transição ele está.
- **O texto é o da página do portal, sem a compilação das alterações.** Quando o ato foi alterado, a redação em vigor
  está no ato alterador (o aviso diz qual); algumas páginas trazem só a retificação ou o anexo publicado depois —
  confira o original pelo `url` quando o texto parecer curto demais para o ato.
- **Só o que o portal publica.** Ato que o portal não lista não está aqui, e a ausência de resultado não prova ausência
  de norma.
