# Política de segurança

## Sobre este projeto

Este repositório publica uma página web **estática e pública** com as 50 CVEs mais
recentes de severidade Critical (CVSS 9.0–10.0).

- **Sem backend:** a página é um único `index.html`, com CSS e JavaScript embutidos.
  Não há servidor, banco de dados, API própria, login ou sessão.
- **Sem dependências externas:** nenhum script, folha de estilo ou fonte de terceiros
  é carregado. Os únicos links externos são para o NVD (`nvd.nist.gov`), abertos
  em nova aba (`rel="noopener noreferrer"`).
- **Sem coleta de dados:** a página não usa cookies, analytics, rastreadores nem
  formulários. A busca e os filtros rodam 100% no navegador do visitante.
- **Sem segredos:** o repositório não contém senhas, tokens, chaves de API,
  credenciais ou dados pessoais. Todos os dados exibidos são públicos, vindos do
  NVD e da CISA.
- **Hospedagem:** GitHub Pages, com deploy automático a cada push na branch `main`.
  Somente o mantenedor do repositório pode publicar alterações.

## Como reportar uma vulnerabilidade neste site

Se você encontrar um problema de segurança **nesta página ou neste repositório**
(por exemplo, um link malicioso, um script injetado ou um dado incorreto que
possa induzir a uma correção errada), abra uma issue no repositório
`geovanidps/top-50-cves` com o título `[SECURITY]` e descreva o problema.

Não inclua dados sensíveis no relato. O mantenedor vai avaliar e corrigir na
próxima atualização semanal, ou antes, se o risco justificar.

## Sobre os dados de CVE

As vulnerabilidades listadas são dados públicos do NVD e da CISA. Elas descrevem
falhas em produtos de terceiros — este projeto apenas as agrega e resume.
A correção indicada deve sempre ser confirmada no link oficial do NVD de cada
CVE antes de ser aplicada em qualquer ambiente.
