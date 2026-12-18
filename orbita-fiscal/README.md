# Órbita Fiscal

Pesquisa tributária e jurídica brasileira no Claude, com fonte: STF, STJ, TRFs e TJs, CARF e contencioso administrativo dos estados, Soluções de Consulta da Receita e consultas das Fazendas estaduais, pareceres da PGFN, normas da Receita, Reforma Tributária, CONFAZ, legislação federal e estadual, liminares e controle externo (TCU e TCE-MG). Os dados vêm do conector Órbita, com login e assinatura em orbitafiscal.com.br.

O plugin traz 111 skills que ensinam o Claude a pesquisar nas bases do Órbita Fiscal pelo conector
`https://api.orbitafiscal.com.br/mcp` (declarado no `.mcp.json`). Todas as ferramentas são de leitura.

## Conectar e entrar

Na primeira consulta (ou em *Conectores › Órbita › Conectar*), o Claude abre a página de entrada do
orbitafiscal.com.br: entre com a conta do site (senha e código enviado por e-mail) e clique em **Conectar o Claude**.
Quem ainda não tem conta cria na mesma página. Sem assinatura ativa, ou depois do limite de consultas do mês, o Claude
recebe a mensagem do Órbita com o link para assinar ou mudar de plano.

## Privacidade e suporte

O servidor registra cada consulta (ferramenta, termos pesquisados, filtros, conta, data e hora) como descrito na
política de privacidade: https://orbitafiscal.com.br/privacidade. Suporte: suporte@orbitafiscal.com.br. O plugin não lê nem envia
arquivos, conversas ou dados do seu computador.

As respostas citam a fonte e avisam quando ela não é oficial. O Órbita Fiscal é ferramenta de pesquisa e não substitui
a análise de um profissional. Versão 1.0.2; skills sob a licença MIT (arquivo `LICENSE`).
