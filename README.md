# Top 50 CVEs mais recentes

Atualizado em 21/12/2026 (segunda-feira, 05h America/Sao_Paulo).

- **Site:** https://geovanidps.github.io/top-50-cves/
- **Atualização do Top 50:** toda segunda-feira às 05h (America/Sao_Paulo)
- **Fontes:** NVD, CISA KEV e advisories dos fornecedores
- **Método:** ranking por dia de publicação mais recente, depois CVSS decrescente

## O que tem na v4

## O que tem na v4

- **Tema:** o tema original da página de produção (v2), sem alterações de fundo/cores
- `index.html` — Top 50 + consulta ao vivo de qualquer CVE no NVD
- **Estatísticas:** por CVSS, por data, por tipo de produto e por CWE, com barras em CSS puro
- **Mapa mundial:** mapa escuro, marcadores com brilho em vermelho/laranja por quantidade e painel lateral "Top países" com contagem e barra. Ao pesquisar uma CVE, o mapa atualiza para ela. Os números são uma ESTIMATIVA: país de origem / sede do fornecedor (aproximado), não hosts ao vivo. Países sem identificação não aparecem no mapa e são listados à parte
- **Adicionar CVE e domínio:** formulário que salva só no navegador (localStorage), com lista "Minhas CVEs monitoradas" e remoção
- **Consulta ao vivo:** API pública do NVD direto do navegador, sem chave, sem backend; limite de 5 consultas a cada 30 segundos
- **Dados ao vivo (opcional):** com a chave da API de contagem de hosts expostos (salva só no navegador do visitante), ao pesquisar uma CVE o mapa mostra as contagens reais de hosts expostos por país; sem chave, mostra a estimativa por origem do fornecedor

## Ressalvas

- Scores misturam CVSS v3.1 e v4.0; o valor exibido é o maior entre as métricas do NVD.
- O país no mapa é o país do fornecedor (sede/origem), aproximado — não é a localização de um ataque, de uma vítima, nem uma contagem de hosts.
- Confira a versão exata do patch no link NVD de cada CVE antes de aplicar.

## Segurança

Página 100% estática e pública. Sem backend, login, cookies, coleta de dados ou segredos. Veja `SECURITY.md`.
