# Top 50 CVEs mais recentes

Lista semanal das 50 CVEs mais recentes, só Critical, CVSS 9.0 a 10.0.

- **Site:** https://geovanidps.github.io/top-50-cves/
- **Atualização:** toda segunda-feira às 05h (America/Sao_Paulo)
- **Fontes:** NVD, CISA KEV e advisories dos fornecedores
- **Método:** ranking por dia de publicação mais recente, depois CVSS decrescente

## O que tem aqui

- `index.html` — página com as 50 CVEs, busca e filtros por nota e data
- `README.md` — este arquivo

## Como funciona

Toda segunda às 05h o Top 50 é refeito a partir do NVD. Entram as CVEs Critical mais recentes, com CVE, data, CVSS, produto, descrição, impacto, correção e link para o NVD.

## Ressalvas

- Scores misturam CVSS v3.1 e v4.0; o valor exibido é o maior entre as métricas do NVD.
- Para itens sem advisory detalhado, a correção é a genérica do fornecedor.
- Confira a versão exata do patch no link NVD de cada CVE antes de aplicar.

## Segurança

Este repositório é só leitura para consulta. Não contém credenciais, chaves ou dados sensíveis.
