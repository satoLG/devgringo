# Componentes do quadro

Um bloco por card do quadro do system_design_me. Cada afirmação aponta para a seção da base que a sustenta.
IDs: `APR`, `SCL`, `NET`, `DB`, `CCH`, `ASY`, `NUM` = arquivos em `primer/`; `SOL-*` = `primer/solucoes/`; `CPL` = `complementos.md`.

## [CMP-client] Cliente
- Quem usa o sistema: navegador, app ou outro serviço. Todo desenho precisa mostrar o caminho do cliente até os dados [APR-03].
- O cliente também pode guardar cache [CCH-02], fazer debounce e repetir com backoff e jitter [CPL-03].

## [CMP-dns] DNS
- Traduz nomes em IPs; pode rotear por latência, peso ou geolocalização [NET-01].
- Contras: atraso na propagação por TTL e risco de ataques ao DNS [NET-02].

## [CMP-cdn] CDN
- Rede de servidores próximos do usuário que serve conteúdo estático; push ou pull [NET-04], [NET-05], [NET-06].
- Reduz carga na origem e latência; é uma forma de cache [CCH-03].
- Contras: custo, conteúdo velho até expirar o TTL, URLs precisam apontar para a CDN [NET-07].
- Vídeo: segmentos HLS servidos pela CDN [CPL-17].

## [CMP-lb] Load balancer
- Distribui requisições entre servidores, evita mandar para servidores com problema e elimina ponto único de falha quando redundante [NET-09].
- Camada 4 (transporte) ou camada 7 (aplicação) [NET-10], [NET-11].
- Exige servidores sem estado para escalar horizontalmente: sessão vai para cache ou banco [NET-12], [NET-13].
- Contras: pode virar gargalo e é mais um componente para ficar redundante [NET-14].

## [CMP-gw] API gateway
- Ponto de entrada das APIs; parecido com um reverse proxy, que centraliza segurança, terminação TLS, compressão e cache [NET-16], [NET-17].
- Lugar natural para o rate limiting [CPL-01], [CPL-02].

## [CMP-svc] Serviço
- Camada de aplicação separada da web, que escala de forma independente; microsserviços e service discovery [NET-20], [NET-21], [NET-22].
- Deve ser sem estado para escalar atrás do load balancer [NET-12].
- Contras: mais complexidade de deploy e operação [NET-23].

## [CMP-ws] WebSocket
- Conexão persistente nos dois sentidos para entregar eventos na hora (chat, motorista) [CPL-15].
- É preciso saber em qual servidor cada usuário está conectado (registro de sessão em cache) e rotear entre servidores [CPL-07], [CPL-05].

## [CMP-worker] Worker
- Consome tarefas de uma fila e faz trabalho pesado fora do caminho da requisição [ASY-02], [ASY-03].
- Pode receber a mesma tarefa duas vezes: precisa ser idempotente [CPL-04].

## [CMP-cron] Scheduler
- Dispara jobs periódicos (recrawl, limpeza de expirados, recálculo de índices) [SOL-URL-13].
- Rodar duas vezes ou perder execução: lock ou lease para uma só instância rodar, e jobs idempotentes [CPL-09], [CPL-04]. Jitter em jobs periódicos espalha picos [CPL-03].

## [CMP-cache] Cache
- Guarda resultados em memória para ler mais rápido e absorver picos e partições quentes [CCH-01], [CCH-06].
- Estratégias: cache-aside, write-through, write-behind, refresh-ahead [CCH-09] a [CCH-13].
- Invalidação: apagar a chave depois de escrever no banco; leases contra efeito manada [CPL-12].
- Contras: consistência com a fonte, invalidação é difícil, mais um componente [CCH-14].

## [CMP-sql] Banco SQL
- Transações ACID, joins e consultas flexíveis [DB-02].
- Escala com réplicas de leitura, federação, sharding, desnormalização e tuning [DB-03] a [DB-08].
- Quando escolher SQL ou NoSQL [DB-15].

## [CMP-nosql] Banco NoSQL
- Key-value, documento, wide-column ou grafo; costuma priorizar disponibilidade e consistência eventual (BASE) [DB-09] a [DB-13], [SCL-12].
- Particionamento por consistent hashing, replicação e quórum [CPL-08].
- A chave de partição segue o padrão de acesso e precisa espalhar a carga; buckets de tempo limitam o tamanho das partições [CPL-14].

## [CMP-obj] Object storage
- Guarda arquivos grandes (vídeo, foto, páginas baixadas) fora do banco [SOL-URL-09].
- Upload direto pelo cliente com URL pré-assinada e multipart [CPL-18]; servido pela CDN [NET-06].

## [CMP-search] Índice de busca
- Índice especializado em busca textual ou por prefixo e geoespacial [CPL-21], [CPL-16].
- Atualizado de forma assíncrona a partir do banco, por eventos ou CDC [CPL-13].

## [CMP-queue] Fila / stream
- Desacopla produtor e consumidor; trabalho lento sai do caminho crítico [ASY-01], [ASY-02].
- Back pressure quando a fila cresce demais [ASY-04].
- Entrega pelo menos uma vez, visibility timeout e dead-letter queue [CPL-04]; ordem por partição em logs [CPL-05], [CPL-06].
- Contras: complexidade e latência para tarefas simples [ASY-05].

## [CMP-pubsub] Pub/Sub
- Um evento publicado chega a vários assinantes (fan-out entre servidores) [CPL-05].
- Sem persistência, quem está fora perde o evento; para não perder, use log durável ou grupo de consumidores [CPL-07], [CPL-06].

## [CMP-note] Nota
- Anotação livre no quadro; não conta como componente da arquitetura.

## [CMP-async] Ligação assíncrona
- O usuário recebe confirmação na hora e o resultado chega depois; o sistema passa a ter consistência eventual [ASY-01], [SCL-12].
