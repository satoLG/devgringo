# [DES-feed] Feed de notícias

Base principal: solução do Primer para a timeline do Twitter (`primer/solucoes/twitter.md`, [SOL-FEED-*]).

## Escopo
- Publicar post, seguir, ver timeline paginada, curtidas e contadores [SOL-FEED-03].

## Estimativas (conta esperada)
- Leituras de feed: 500 M usuários × 10 aberturas = 5 bi/dia ÷ 86.400 ≈ **58 mil/s** em média (picos de 2x ou mais).
- Posts: 100 M/dia ≈ **1,2 mil/s**.
- Fan-out na escrita: com média suposta de 200 seguidores, 100 M × 200 = 20 bi inserções/dia ≈ **230 mil/s**. O Primer faz a mesma conta com 10 entregas por tweet [SOL-FEED-06], [SOL-FEED-07].

## Arquitetura base
- Cliente → load balancer → API de escrita e API de leitura [SOL-FEED-08].
- Post salvo no banco; serviço de fan-out grava o ID do post na timeline de cada seguidor, guardada em memória (listas de IDs) [SOL-FEED-10], [SOL-FEED-11].
- Grafo social (quem segue quem) em serviço próprio [SOL-FEED-10].
- Fotos em object storage servidas por CDN [NET-04].
- Fan-out assíncrono por fila [ASY-02], [SOL-FEED-18].

## Aprofundamento
- **Fan-out na escrita x na leitura:** na escrita a leitura fica barata, mas contas com milhões de seguidores demoram minutos; o Primer sugere não fazer fan-out dessas contas e juntar os posts delas na leitura, reordenando na hora de servir (modelo híbrido) [SOL-FEED-14].
- **Cache da timeline** e só para usuários ativos [SOL-FEED-17], [CCH-08].
- **Paginação por cursor**, estável com posts novos chegando [CPL-11].
- **Consistência eventual** é aceitável: o post aparece em segundos [SCL-12].
- **Contadores** aproximados ou agregados em lote para não travar escritas [ASY-01].
- **Ranking** como etapa separada depois de buscar os candidatos [nota própria].

## Alternativas aceitas
- Fan-out puro na leitura para sistemas menores, desde que justifique a latência.
- Banco wide-column ou chave-valor para timelines [DB-10], [DB-12].

## Sinais de alerta
- Fan-out síncrono para 100 M de seguidores.
- Montar a timeline com join no banco relacional a cada abertura.
- Paginação por offset em feed com muitas escritas.

## Leitura recomendada
- Alex Xu, vol. 1, "Design a News Feed System". Kleppmann, DDIA (1ª ed.), cap. 1, exemplo da timeline do Twitter.
