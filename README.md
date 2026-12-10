# Top 50 CVEs mais recentes

Lista semanal das 50 CVEs mais recentes com severidade **Critical (CVSS 9.0–10.0)**.

- **Site:** https://geovanidps.github.io/top-50-cves/
- **Atualização:** toda segunda-feira às 05h (America/Sao_Paulo)
- **Fontes:** NVD (National Vulnerability Database), CISA KEV e advisories dos fornecedores
- **Método:** ranking por dia de publicação mais recente, depois CVSS decrescente

## O que a página oferece

- **Cabeçalho** com data da última atualização (10 dez 2026, 12:00 UTC) e da próxima
- **Cartões de estatísticas:** 50 CVEs no total — 3 com 10,0 · 7 com 9,9 · 25 com 9,8 · 21 de 10 dez · 29 de 9 dez
- **Alerta de exploração confirmada:** CVE-2026-145717 (F5 BIG-IP, CISA KEV) e CVE-2026-147577 (Fortinet FortiManager)
- **Busca** por CVE, produto ou palavra, **filtros** por CVSS mínima e por data, e **ordenação** por mais recentes, maior CVSS, data ou CVE
- **Cartões expansíveis** por CVE, com produto, data, CVSS, CWE, descrição, impacto, correção e link para o NVD
- **Seção “Quase entraram”:** CVE-2026-142748 (NemesIIS) e CVE-2026-145693 (Microsoft Exchange), relevantes por exploração, fora do top 50 pela data
- **Design responsivo**, tema claro/escuro automático (`prefers-color-scheme`) e rótulos acessíveis

## Arquivos

| Arquivo | Descrição |
|---|---|
| `index.html` | Página completa — HTML, CSS e JS embutidos, sem dependências externas |
| `README.md` | Este arquivo |
| `SECURITY.md` | Política de segurança do projeto |
| `build_professional.py` | Script que gera o `index.html` a partir dos dados do NVD |

## Como funciona

Toda segunda às 05h o Top 50 é refeito a partir do NVD. Entram as CVEs Critical mais recentes, cada uma com CVE, data, CVSS, produto, descrição, impacto, correção e link para o NVD. A página é então republicada no GitHub Pages — o deploy é automático a cada push na branch `main`, sem nenhuma ação manual.

## Ressalvas

- Os scores misturam CVSS v3.1 e v4.0; o valor exibido é o maior entre as métricas do NVD.
- Para itens sem advisory detalhado, a correção é a genérica do fornecedor.
- Confira a versão exata do patch no link NVD de cada CVE antes de aplicar.

## Segurança

Site estático e público: sem backend, login, cookies, coleta de dados ou segredos. Os dados de CVE são públicos, do NVD. Veja [`SECURITY.md`](SECURITY.md).
