# Política de segurança

## Sobre este projeto

Este repositório publica uma página web **estática e pública** com as 50 CVEs mais
recentes de severidade Critical (CVSS 9.0–10.0).

- **Sem backend:** a página é um único `index.html`, com CSS e JavaScript embutidos.
  Não há servidor, banco de dados, API própria, login ou sessão.
- **Sem dependências externas:** nenhum script, folha de estilo ou fonte de terceiros
  é carregado. Os únicos links externos são para o NVD (`nvd.nist.gov`), abertos
  em nova aba (`rel="noopener noreferrer"`).
- **Consulta ao vivo (nova):** a seção “Consultar qualquer CVE” faz `fetch` direto
  do navegador para a API pública do NVD
  (`services.nvd.nist.gov/rest/json/cves/2.0`), sem chave de API, sem backend e
  sem enviar dados a nenhum outro servidor. Nenhum dado digitado é armazenado:
  a consulta vai só para o NVD e o resultado some ao recarregar a página.
- **Sem injeção de HTML:** os resultados da API do NVD são montados com
  `textContent` / `createElement`, nunca com `innerHTML` sobre dados vindos da
  rede — o conteúdo de uma CVE não pode injetar script na página.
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


## v4 (homologação)

## v3 (homologação)

- O mapa mundial usa apenas dados públicos de país do fornecedor (sede/origem, aproximado). Não coleta localização do visitante.
- "Adicionar CVE e domínio" salva apenas no navegador do visitante (localStorage). Nada é enviado a nenhum servidor. O visitante pode apagar a qualquer momento removendo os itens da lista.
- A consulta ao vivo continua usando apenas a API pública do NVD (e a MITRE CVE API como fallback), sem chave.
- **Dados ao vivo (opcional):** se o visitante colar a chave da API de contagem de hosts expostos, a página chama o endpoint de contagem de hosts (`host/count`, com `facets=country`) para a CVE pesquisada. A chave fica salva só no navegador do visitante (localStorage) e pode ser apagada no botão "Apagar chave"; nunca é enviada a nenhum outro servidor nem incluída no repositório. As contagens ao vivo são hosts expostos por país (geolocalização por IP), não vulnerabilidade confirmada — alguns hosts já podem estar corrigidos.
