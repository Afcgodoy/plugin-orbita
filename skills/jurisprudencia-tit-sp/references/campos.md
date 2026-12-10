# Campos (TIT-SP)

Cada acórdão devolvido por `pesquisar_acordaos_tit` e `obter_acordao_tit` vem da Consulta de Acórdãos do Tribunal de
Impostos e Taxas (`https://www.fazenda.sp.gov.br/VDTIT/ConsultarVotos.aspx`), com estes campos:

| Campo | Conteúdo |
|---|---|
| `processo` | número do processo administrativo (sem DV), como aparece na consulta |
| `ano` | ano do processo |
| `recurso` | `ORDINARIO`, `ESPECIAL`, `OFICIO`, `ORDINARIO / OFICIO`, `REFORMA`, `RETIFICACAO`, `REVISAO`, `EXTRAORDINARIO`, `DILIGENCIA`, `RECONSIDERACAO` |
| `drt` | Delegacia Regional Tributária de origem (`01` a `16`, `1A`, `1B`, `1C`…) |
| `aiim` | número do Auto de Infração e Imposição de Multa |
| `data_publicacao` | data de publicação do acórdão no site |
| `ementa` | ementa integral, como publicada |
| `resultado` | desfecho lido do fim da ementa (com a votação, quando declarada) |
| `arquivo` / `pdf` | nome do PDF do voto/acórdão no site; o download exige um postback na página de consulta (filtro pelo processo ou pela data) |

Estrutura do TIT: Câmaras Julgadoras (recursos ordinários e de ofício) e Câmara
Superior (recursos especiais, de reforma, revisão e retificação). O tipo de
recurso indica o nível: `ESPECIAL` e `REFORMA` são da Câmara Superior, que
uniformiza a jurisprudência administrativa paulista.
