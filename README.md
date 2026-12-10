# Orbita Fiscal

Pesquisa tributária no Claude, com fonte: CARF e contencioso administrativo dos estados (TIT-SP, CCMG, CONSEF-BA e outros), Soluções de Consulta da Receita e consultas das Fazendas estaduais, pareceres da PGFN, normas da Receita, CONFAZ e legislação tributária estadual, jurisprudência tributária do STF, do STJ, dos TRFs e dos TJs, e liminares tributárias. Os dados vêm do conector Orbita, com login e assinatura.

97 skills de pesquisa com fonte, que consultam as bases do Orbita pelo conector MCP `orbita`
(`https://api.orbitafiscal.com.br/mcp`). O plugin não traz dados nem chave: o acesso vem do login de cada
usuário no conector, e só assinantes ativos consultam as bases.

## Instalar no Claude Code

```
/plugin marketplace add Afcgodoy/plugin-orbita-fiscal
/plugin install orbita-fiscal@plugin-orbita-fiscal
```

Na primeira consulta, conecte o Orbita (`/mcp` › orbita › autenticar) e entre com a sua conta.

Todos os direitos reservados.
