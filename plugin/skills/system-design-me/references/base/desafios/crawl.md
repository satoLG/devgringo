# [DES-crawl] Web crawler

Base principal: solução do Primer para web crawler (`primer/solucoes/web_crawler.md`, [SOL-CRAWL-*]).

## Escopo
- Rastrear a partir de sementes, respeitar robots.txt, extrair links e conteúdo, evitar duplicadas, recrawl [SOL-CRAWL-03].

## Estimativas (conta esperada)
- 1 bi páginas/mês ÷ ~2,6 M s ≈ **400 páginas/s**.
- 1 bi × 500 KB = **500 TB/mês**; banda ≈ 400 × 500 KB = 200 MB/s ≈ 1,6 Gbps.
- Conta parecida do Primer: [SOL-CRAWL-07].

## Arquitetura base
- Frontier de URLs a visitar, com prioridade [SOL-CRAWL-10].
- Fetchers distribuídos e parsers separados, ligados por filas [SOL-CRAWL-10], [ASY-02].
- Páginas em object storage; registro de páginas visitadas e assinaturas em NoSQL [SOL-CRAWL-10], [SOL-CRAWL-17].
- Cache de DNS e de robots.txt [NET-01], [CPL-20].

## Aprofundamento
- **Polidez:** fila por host com intervalo mínimo; robots.txt em cache por no máximo 24 h; erro 5xx no robots.txt = não rastrear [CPL-20].
- **Duplicadas:** URL já vista (Bloom filter ou registro em NoSQL) e conteúdo parecido por assinatura da página [CPL-19], [SOL-CRAWL-11], [CPL-23].
- **Armadilhas:** limite de profundidade e de páginas por host, normalização de URL, reduzir prioridade de links repetidos [SOL-CRAWL-10].
- **Recrawl:** frequência pela taxa de mudança de cada página [SOL-CRAWL-12].
- **Escala:** particionar o frontier por host [SOL-CRAWL-14].

## Alternativas aceitas
- Frontier em banco em vez de fila, se justificar a prioridade.

## Sinais de alerta
- Um único fetcher sequencial.
- Ignorar robots.txt ou polidez.
- Nenhuma deduplicação.

## Leitura recomendada
- Alex Xu, vol. 1, "Design a Web Crawler".
