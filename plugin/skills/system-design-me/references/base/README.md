# Base de conhecimento do system_design_me

Material de referência para conduzir e avaliar entrevistas de system design. Toda avaliação deve se apoiar nesta base, citando o ID da seção de onde veio cada ponto.

## Estrutura

| Pasta ou arquivo | Conteúdo | Origem |
|---|---|---|
| `primer/01` a `07` | Fundamentos: abordagem, escala, CAP, consistência, disponibilidade, DNS, CDN, load balancer, reverse proxy, microsserviços, bancos, cache, filas, protocolos, segurança, números de latência | The System Design Primer (CC BY 4.0) |
| `primer/solucoes/` | Soluções completas: Pastebin/Bit.ly, timeline do Twitter, web crawler, escalar na AWS, cache de consultas, grafo social | The System Design Primer (CC BY 4.0) |
| `complementos.md` | 23 tópicos que o Primer não cobre: rate limiting, idempotência, filas pelo menos uma vez, Kafka, consistent hashing, locks, IDs, paginação, leases de cache, CDC, WebSocket, geoespacial, HLS, upload multipart, Bloom filter, robots.txt, trie | Escrito pelo devgringo a partir das fontes citadas em cada tópico |
| `componentes.md` | Um bloco por card do quadro, apontando para as seções acima | devgringo |
| `desafios/` | Um aprofundamento por desafio: escopo, contas esperadas, arquitetura base, aprofundamento, alternativas aceitas, sinais de alerta | devgringo |

## IDs

- `APR`, `SCL`, `NET`, `DB`, `CCH`, `ASY`, `NUM`: seções de `primer/01` a `07`.
- `SOL-URL`, `SOL-FEED`, `SOL-CRAWL`, `SOL-AWS`, `SOL-QC`, `SOL-SG`: soluções do Primer.
- `CPL-nn`: complementos. Os marcados **[nota própria]** não têm fonte verificada.
- `CMP-*`: componentes. `DES-*`: desafios.

## Regras para avaliar com esta base

1. Cada elogio, lacuna ou correção cita pelo menos um ID desta base.
2. Se um ponto não está na base, ele não entra na avaliação, ou entra marcado como "fora da base".
3. Avalie o que o candidato escreveu e desenhou; não presuma o que não aparece.
4. As "alternativas aceitas" de cada desafio valem tanto quanto a solução base, desde que justificadas.
5. Pontos sustentados só por **[nota própria]** pesam menos e devem ser ditos com cautela.

## Leitura recomendada (fora da base)

Livros com direitos autorais: não são copiados aqui. Servem de indicação de estudo para o candidato, nunca de fonte da avaliação.

- **Martin Kleppmann, Designing Data-Intensive Applications (1ª ed.):** cap. 5 Replication, cap. 6 Partitioning, cap. 7 Transactions, cap. 8 The Trouble with Distributed Systems, cap. 9 Consistency and Consensus, cap. 11 Stream Processing.
- **Alex Xu, System Design Interview vol. 1:** Scale from Zero to Millions of Users, Back-of-the-envelope Estimation, Design a Rate Limiter, Design Consistent Hashing, Design a Unique ID Generator, Design a URL Shortener, Design a Web Crawler, Design a News Feed System, Design a Chat System, Design a Search Autocomplete System, Design YouTube.
- **Alex Xu e Sahn Lam, System Design Interview vol. 2:** Proximity Service, Nearby Friends.

## Créditos e licença

Os arquivos em `primer/` são adaptados de "The System Design Primer", de Donne Martin (https://github.com/donnemartin/system-design-primer), sob a licença Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Mudanças: divisão em arquivos, remoção de imagens, inclusão de IDs de seção e links relativos apontados para o repositório original.
