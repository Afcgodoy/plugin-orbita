---
name: precedentes-tce-mg
description: >-
  teses e súmulas do TCE-MG (Tribunal de Contas do Estado de Minas Gerais): 671 entendimentos fixados em consulta — 124 súmulas e 547 prejulgamentos de tese —, cada um com a VIGÊNCIA declarada pelo próprio Tribunal (vigente, revogada ou eficácia suspensa), a árvore de assunto (área, tema, subtema), o título e o texto integral do entendimento: a sistematização oficial do MapJuris. Use SEMPRE que perguntarem o que o TCE-MG já decidiu ou orientou, o que pode um município ou uma câmara municipal em Minas, ou tratarem de repasse de duodécimo, subsídio de agente político, concurso e contratação temporária, licitação e contrato, convênio, previdência municipal (RPPS), gasto com pessoal e limites da LRF, renúncia de receita, Cosip, ISSQN e receitas tributárias municipais, prestação de contas.
---

# Teses e súmulas do TCE-MG (MapJuris)

Base com **671 teses e súmulas** do TCE-MG (sem data: o MapJuris publica a vigência, não o dia da tese), atualizada
toda semana no servidor do Órbita, inclusive nas mudanças de vigência. Responda **a partir desta base**. Cite sempre o
título, a área/tema e a VIGÊNCIA — é o que permite ao usuário localizar o original e saber se ele ainda vale.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_contas(base="tcemgteses", texto="duodecimo camara repasse")` |
| Frase exata | `texto='"contratacao temporaria"'` |
| Excluir termo | `texto="subsidio", sem=["vereador"]` |
| Só as vigentes (ou só as revogadas) | `texto="subsidio", vigencia="VIGENTE"` (ou `"REVOGADA"`, `"EFICÁCIA SUSPENSA"`) |
| Uma área, tema ou subtema (trecho) | `texto="cosip", assunto="financas"` |
| Só súmulas (ou só teses) | `texto="subsidio", tipo="SUMULA"` (ou `tipo="TESE"`) |
| Mais resultados | `max=30` (padrão 10) |
| Um entendimento pelo identificador | `obter_contas(base="tcemgteses", documento="TCEMG-958")` |
| O que a base cobre (vigência, tipos, filtros) | `cobertura_contas(base="tcemgteses")` |

## Hierarquia

- **Vale para a Administração municipal e estadual mineira**, não para o Judiciário: é controle externo. Tese do
  TCE-MG orienta prefeitura, câmara e autarquia; não decide litígio tributário do contribuinte.
- **Súmula pesa mais que tese**: quando `tipo` começa com SÚMULA, é posição sumulada.
- **A vigência manda.** Antes de citar, leia o campo: REVOGADA e EFICÁCIA SUSPENSA aparecem com aviso no resultado.
- `orbita-fiscal:precedentes-tcu` traz os 17.836 enunciados do TCU (controle externo federal); `orbita-fiscal:legislacao-tributaria-mineira` e
  `orbita-fiscal:consultas-contribuinte-icms-mg` cobrem o lado tributário estadual.

## Limites

- **Entendimento, não acórdão.** Cada linha é a tese como o Tribunal a redigiu na sistematização; o caso concreto está
  na consulta de origem, que se alcança pelo `url` ou pela busca do TC Juris no portal do TCE-MG.
- **Não há data nesta base.** O MapJuris publica a vigência, não a data em que a tese foi fixada: por isso não há
  filtro por ano nem ordenação por data.
- **Só o que o MapJuris sistematiza.** Entendimento que o Tribunal não sistematizou não está aqui: procure o tema em
  `orbita-fiscal:deliberacoes-tce-mg`.
- **LGPD:** os documentos citam nomes de gestores, responsáveis e interessados. Pseudonimize pessoas físicas em texto
  que circule fora do escritório.

Regras comuns de busca, citação, data e hierarquia, e o que fazer sem acesso: `orbita-fiscal:como-pesquisar`.
