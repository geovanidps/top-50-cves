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
- **Consultar qualquer CVE** (nova): busca ao vivo na base pública do NVD — digite um ID (ex.: `CVE-2026-142748`) ou uma palavra-chave (ex.: `Fortinet`) e veja o registro completo, mesmo fora do Top 50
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
| `build_v2.py` | Script atual que gera o `index.html` (Top 50 + consulta ao vivo) |

## Consultar qualquer CVE (busca ao vivo no NVD)

A seção **“Consultar qualquer CVE”**, no topo da página, consulta a API pública do NVD 2.0 diretamente do navegador do visitante:

- **Por ID:** digite `CVE-2026-142748` (ou cole o link `?cve=CVE-2026-142748`) — a página chama `services.nvd.nist.gov/rest/json/cves/2.0?cveId=…` e mostra o registro exato.
- **Por palavra-chave:** digite um produto ou termo (ex.: `Fortinet`, `WordPress`) — primeiro busca instantaneamente no Top 50 embutido na página; se não houver nada lá, chama `?keywordSearch=…&resultsPerPage=5` e mostra até 5 resultados, com debounce de 250 ms (não dispara a cada tecla).
- **O que é exibido:** CVE, data de publicação, CVSS (a maior métrica disponível, com a versão v3.1/v4.0), produto/fornecedor (CPE), descrição, CWE, referências e link para o NVD.
- **Limite do NVD sem chave de API: 5 consultas a cada 30 segundos.** A página mostra esse limite na tela, trava consultas acima dele e explica os erros: não encontrada (ID inexistente ou ainda não publicado), limite atingido (403/429 — aguardar 30 s) e falha de rede.
- **Sem backend e sem chave:** nenhuma chave de API, login ou servidor próprio. Os servidores contatados além do GitHub Pages são o NVD e, como fallback, a API da MITRE (CVE API).

## Velocidade da busca (otimizada)

- **Resposta instantânea no Top 50:** se o ID digitado (ex.: `CVE-2026-148955`) ou a palavra-chave estiver entre as 50 CVEs da página, o resultado aparece na hora, sem nenhuma chamada de rede.
- **Cache de 24h:** resultados da API ficam em memória e no `localStorage` do navegador (chave por ID ou palavra-chave, validade de 24h). Uma busca repetida é instantânea e vem marcada com o selo **“em cache”**. Nada é enviado a nenhum servidor — o cache é só local.
- **Disparo mais rápido:** palavra-chave com debounce de 250 ms (antes 600 ms); um ID de CVE completo é consultado na hora, sem esperar, e Enter dispara na hora.
- **Sem buscas travadas:** cada nova busca cancela a anterior (`AbortController`), então digitar rápido não acumula requisições lentas.
- **NVD + MITRE em paralelo:** para um ID, a página consulta ao mesmo tempo a API do NVD e a API da MITRE (`cveawg.mitre.org/api/cve/…`) e usa a primeira que responder com dados válidos, com timeout de 8 s por consulta. O NVD continua sendo a fonte principal de exibição; a MITRE é só fallback quando o NVD está lento ou indisponível.
- **Menos dados por busca:** palavra-chave traz 5 resultados por vez (antes 10), e um esqueleto de carregamento aparece imediatamente, então a página parece instantânea mesmo quando a rede demora.
- **Exemplo:** `CVE-2026-142748` (NemesIIS) não está no Top 50, então vai para a API — em geral responde via NVD ou MITRE em poucos segundos, e na segunda vez vem do cache, na hora.

## Como funciona

Toda segunda às 05h o Top 50 é refeito a partir do NVD. Entram as CVEs Critical mais recentes, cada uma com CVE, data, CVSS, produto, descrição, impacto, correção e link para o NVD. A página é então republicada no GitHub Pages — o deploy é automático a cada push na branch `main`, sem nenhuma ação manual. A consulta ao vivo não depende dessa atualização: ela sempre traz o dado atual do NVD.

## Ressalvas

- Os scores misturam CVSS v3.1 e v4.0; o valor exibido é o maior entre as métricas do NVD.
- Para itens sem advisory detalhado, a correção é a genérica do fornecedor.
- Confira a versão exata do patch no link NVD de cada CVE antes de aplicar.

## Design

Front-end suave e moderno: gradiente no cabeçalho, cartões em vidro (glass) com sombra e elevação ao passar o mouse, animações suaves de abertura, tema claro/escuro automático (`prefers-color-scheme`) e respeito a `prefers-reduced-motion`. Responsivo e com rótulos acessíveis.

## Segurança

Site estático e público: sem backend, login, cookies, coleta de dados ou segredos. A única chamada de rede feita pela página, além dos links para o NVD, é a consulta à API pública do NVD, direto do navegador. Os dados de CVE são públicos, do NVD. Veja [`SECURITY.md`](SECURITY.md).
