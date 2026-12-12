# Complementos: o que o Primer não cobre

Texto escrito pelo devgringo, com base nas fontes indicadas em cada tópico. Cada fonte foi lida para escrever o tópico.
Tópicos marcados **[nota própria]** não têm fonte verificada: use com cautela e prefira as seções do Primer quando existirem.

---

## [CPL-01] Algoritmos de rate limiting
- **Token bucket:** cada cliente tem um balde de fichas; cada requisição consome uma ficha, as fichas voltam aos poucos no tempo e a requisição é recusada quando o balde está vazio. Permite rajadas curtas. A Stripe usa esse algoritmo com Redis.
- **Contador por janela fixa:** uma chave por cliente e por segundo (`ip:timestamp`), com `INCR` e `EXPIRE` na mesma transação (`MULTI/EXEC`) para que a chave sempre expire. Recusa quando passa do limite.
- **Contador com expiração:** `INCR` e, quando o valor é 1, `EXPIRE`. Se o cliente cair entre os dois comandos, a chave nunca expira; a correção é rodar os dois num script Lua (`EVAL`), que é atômico.
- **Condição de corrida:** checar (`GET`) e depois incrementar (`INCR`) em comandos separados deixa requisições concorrentes passarem do limite por um instante. Operação atômica (Lua ou `INCR` direto comparando o retorno) evita isso.
- **Lista por cliente:** guardar cada requisição numa lista (`RPUSH`) e comparar `LLEN` com o limite; também mostra quem está chamando a API.
- Fontes: https://redis.io/docs/latest/commands/incr/ (seção de padrões de rate limiter) e https://stripe.com/blog/rate-limiters

## [CPL-02] Tipos de limitador, load shedding e fail-open
- **Limitador de taxa:** N requisições por segundo por usuário, com rajadas curtas permitidas.
- **Limitador de concorrência:** limita quantas requisições de um usuário estão em andamento ao mesmo tempo; protege endpoints pesados.
- **Load shedding:** reservar parte da capacidade para requisições críticas e recusar as não críticas com 503 quando a cota acaba; em incidentes, descartar primeiro o tráfego de menor prioridade, de forma gradual.
- **Fail-open:** se o limitador ou o Redis falhar, a API deve continuar funcionando; erros do limitador são capturados em todas as camadas.
- Fonte: https://stripe.com/blog/rate-limiters

## [CPL-03] Retries, idempotência, backoff e jitter
- **Chave de idempotência:** o cliente gera um ID único por operação e reenvia o mesmo ID nos retries; o servidor reconhece a repetição e devolve o resultado guardado em vez de executar de novo (ex.: header `Idempotency-Key` da Stripe).
- **Só repetir o que é idempotente** ou o que aceita chave de idempotência; repetir erros do servidor, não erros do cliente.
- **Backoff exponencial:** esperar cada vez mais entre tentativas, com teto de espera e limite de tentativas.
- **Jitter:** aleatoriedade na espera, para que muitos clientes não repitam ao mesmo tempo (evita o efeito manada).
- **Amplificação:** retries somam carga justamente quando a dependência está sofrendo. Repetir em um único ponto da pilha (não em todas as camadas) e limitar retries localmente, por exemplo com token bucket.
- **Timeouts:** toda chamada remota precisa de timeout de conexão e de requisição, escolhido pelo percentil de latência da dependência.
- Fontes: https://stripe.com/blog/idempotency e https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter

## [CPL-04] Entrega pelo menos uma vez em filas
- Ao ser recebida, a mensagem fica escondida dos outros consumidores pelo **visibility timeout**; o consumidor precisa processar e apagar dentro desse prazo.
- Se não for apagada (erro, queda, rede), ela **volta a ficar visível** e é entregue de novo.
- A garantia é **pelo menos uma vez**, não exatamente uma vez; filas padrão podem entregar duplicado. Por isso o consumidor precisa ser **idempotente** (ex.: registrar IDs processados, restrição de unicidade no banco).
- Mensagens que falham sempre vão para uma **dead-letter queue**.
- Fonte: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html

## [CPL-05] Logs de eventos (Kafka)
- Eventos ficam em **tópicos** duráveis, divididos em **partições** em brokers diferentes.
- Eventos com a **mesma chave vão para a mesma partição**; a ordem é garantida **dentro de uma partição**, não entre partições.
- Consumir não apaga o evento: pode ser relido; cada tópico tem seu tempo de **retenção**.
- Partições são **replicadas** entre brokers (fator 3 é comum em produção).
- Fonte: https://kafka.apache.org/intro

## [CPL-06] Redis Streams e grupos de consumidores
- Stream é um log só de inserção (`XADD`), com IDs `<ms>-<seq>` e leitura por intervalo.
- **Grupo de consumidores:** cada mensagem vai para um consumidor do grupo (`XREADGROUP`); `XACK` marca como processada.
- Mensagens entregues e não confirmadas ficam na **lista de pendentes** (`XPENDING`); mensagens paradas podem ser transferidas para outro consumidor (`XCLAIM`, `XAUTOCLAIM`).
- Fonte: https://redis.io/docs/latest/develop/data-types/streams/

## [CPL-07] Pub/Sub sem persistência **[nota própria]**
- Pub/Sub clássico (como o do Redis) entrega a quem está conectado no momento e descarta: se o assinante estiver fora, perde a mensagem.
- Quando a entrega precisa sobreviver a quedas, use um log durável com offset ou grupo de consumidores ([CPL-05], [CPL-06]).

## [CPL-08] Consistent hashing, replicação e quórum (Dynamo)
- Chaves e nós são colocados num **anel de hash**; a chave pertence ao primeiro nó no sentido horário. Entrada ou saída de um nó afeta só os vizinhos.
- **Nós virtuais:** cada máquina ocupa várias posições do anel, espalhando a carga.
- Cada chave é replicada no nó coordenador e nos **N-1 seguintes** (N=3 típico), em máquinas físicas distintas.
- **Quórum:** leituras precisam de R respostas e escritas de W; **R + W > N** dá consistência parecida com quórum (configuração comum: N=3, R=2, W=2).
- **Sloppy quorum e hinted handoff:** com um nó fora, outro guarda a réplica com uma dica e devolve quando o dono volta; o sistema continua aceitando escritas.
- **Consistência eventual** com vector clocks; versões concorrentes voltam ao cliente para reconciliação.
- Fonte: https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf

## [CPL-09] Locks distribuídos e leases
- Lock em uma instância: `SET recurso valor_aleatorio NX PX 30000`. `NX` garante exclusão, `PX` libera sozinho se o cliente cair.
- Liberar só se o valor ainda for o seu (script Lua que compara e apaga); `DEL` puro pode apagar o lock de outro cliente.
- Réplicas não deixam o lock seguro, porque a replicação é assíncrona; Redlock usa maioria de N instâncias independentes.
- A exclusão só vale enquanto o trabalho termina dentro do prazo do lock; use **fencing tokens**, porque um processo pausado pode voltar depois de o lock expirar.
- Fonte: https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/

## [CPL-10] Geração de IDs únicos (Snowflake)
- ID de 64 bits = timestamp + número do worker + sequência.
- Cada worker gera sem coordenação central; os IDs ficam **aproximadamente ordenados por tempo**.
- Fonte: https://blog.x.com/engineering/en_us/a/2010/announcing-snowflake

## [CPL-11] Paginação por offset ou por cursor
- **Offset:** permite total e pular para uma página, mas offsets grandes leem todas as linhas puladas e itens podem repetir ou sumir quando há muitas escritas.
- **Cursor:** filtra por coluna indexada, escala bem e a janela fica estável com itens novos; não dá total nem pulo de página, e exige coluna única e sequencial.
- Fonte: https://slack.engineering/evolving-api-pagination-at-slack/

## [CPL-12] Cache look-aside em escala: invalidação e efeito manada (Facebook)
- Leitura: cache primeiro; no miss, lê o banco e preenche. Escrita: atualiza o banco e **apaga** a chave do cache (apagar é idempotente).
- **Leases:** no miss, o cache entrega um token; só quem tem o token grava o valor, e um delete invalida o token (evita gravar dado velho). Um token por chave a cada ~10 s faz os outros esperarem e tentarem de novo, o que segura o **efeito manada** em chaves quentes.
- Deletes podem ser extraídos dos commits do banco e enviados em lote aos clusters.
- Fonte: https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf

## [CPL-13] Change data capture (CDC)
- Lê o log de transações do banco (binlog do MySQL, replicação lógica do PostgreSQL) e publica cada mudança como evento, por padrão num tópico Kafka por tabela.
- Consumidores levam esses eventos a índices de busca e caches, mantendo-os atualizados de forma assíncrona.
- Fonte: https://debezium.io/documentation/reference/stable/architecture.html

## [CPL-14] Mensagens em banco wide-column (Discord)
- Chave de partição **(canal, bucket de tempo)**: toda consulta é de um canal, e o bucket (~10 dias) limita o tamanho da partição.
- Ordenação na partição pelo **ID da mensagem (Snowflake)**, único e ordenável por tempo, permitindo varrer por intervalo.
- Leitura percorre buckets do mais recente para trás até juntar mensagens suficientes.
- Fonte: https://discord.com/blog/how-discord-stores-billions-of-messages

## [CPL-15] WebSocket
- Comunicação nos dois sentidos sobre **uma única conexão TCP**, em vez de várias requisições HTTP ou long polling.
- Começa com um handshake HTTP Upgrade (resposta 101) e depois troca frames; ping e pong são frames de controle do protocolo.
- Fonte: https://www.rfc-editor.org/rfc/rfc6455

## [CPL-16] Índices geoespaciais
- **H3:** divide o mundo em células hexagonais hierárquicas; converte latitude e longitude na célula, dá centro, borda e vizinhos da célula. Contenção entre níveis é exata logicamente, mas só aproximada geometricamente.
- **Redis GEO:** `GEOADD` guarda pontos e `GEOSEARCH` busca por raio (`BYRADIUS`) ou retângulo (`BYBOX`), com distância. Serve para casos simples.
- Fontes: https://h3geo.org/docs/ e https://redis.io/docs/latest/develop/data-types/geospatial/

## [CPL-17] Streaming adaptativo (HLS)
- O vídeo é dividido em **segmentos** curtos servidos por HTTP comum.
- **Playlist de mídia** lista os segmentos em ordem; a **playlist multivariante** aponta para versões do mesmo conteúdo em bitrates e resoluções diferentes.
- O player troca de variante conforme a rede: sobe quando há banda, desce quando falta.
- Fonte: https://www.rfc-editor.org/rfc/rfc8216

## [CPL-18] Upload de arquivos grandes
- **URL pré-assinada:** acesso temporário a um objeto específico, para upload (`PUT`) ou download (`GET`), sem o cliente ter credenciais; funciona como token ao portador e expira.
- **Multipart upload:** recomendado a partir de 100 MB; partes enviadas em paralelo e em qualquer ordem; se uma falha, só ela é reenviada; dá para pausar e retomar. Uploads incompletos custam armazenamento até serem concluídos ou abortados.
- Fontes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html e https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html

## [CPL-19] Bloom filter
- Estrutura compacta e probabilística para testar se um item está num conjunto: pode dar **falso positivo**, nunca **falso negativo**.
- A taxa de falso positivo cresce com o número de itens; a forma padrão não permite remover.
- Uso em cache: a Akamai só guarda um objeto na segunda requisição, usando Bloom filter para lembrar a primeira.
- Fonte: https://en.wikipedia.org/wiki/Bloom_filter

## [CPL-20] robots.txt
- Arquivo `/robots.txt` na raiz do host, com grupos por user-agent e regras Allow e Disallow por prefixo de caminho; vale a regra mais específica.
- Pode ser guardado em cache, mas não por mais de 24 horas (salvo se ficar inacessível).
- Erro 5xx ao buscar o arquivo = tratar como **proibido tudo**; 4xx = arquivo inexistente, pode acessar.
- Fonte: https://www.rfc-editor.org/rfc/rfc9309

## [CPL-21] Trie e busca por prefixo
- Árvore em que cada aresta é um caractere; palavras com prefixo comum compartilham nós.
- Busca por prefixo: desce pelos caracteres do prefixo; todas as palavras com aquele prefixo estão na subárvore. É a base de autocomplete.
- Implementações simples gastam muita memória; árvores radix comprimem.
- Fonte: https://en.wikipedia.org/wiki/Trie

## [CPL-22] Redirect 301 ou 302 **[nota própria]**
- 301 é permanente e pode ficar em cache no navegador, o que tira requisições do servidor mas impede contar cliques depois do primeiro.
- 302 é temporário e não fica em cache por padrão, então todo acesso passa pelo servidor e pode ser contado.

## [CPL-23] Detecção de páginas quase duplicadas **[nota própria]**
- Fingerprints como simhash geram assinaturas parecidas para conteúdos parecidos; páginas com assinaturas a poucos bits de distância são tratadas como duplicadas. Referência: Manku, Jain e Das Sarma, "Detecting near-duplicates for web crawling", WWW 2007.
