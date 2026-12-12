# [DES-url] Encurtador de URL

Base principal: solução do Primer para Pastebin/Bit.ly (`primer/solucoes/pastebin.md`, [SOL-URL-*]).

## Escopo
- Criar link curto, redirecionar, alias opcional, expiração, contagem de cliques [SOL-URL-03].
- Fora do escopo típico: contas de usuário, edição de links, analytics em tempo real [SOL-URL-04].

## Estimativas (conta esperada)
- Escritas: 100 M/mês ÷ ~2,6 M s/mês ≈ **40 escritas/s**.
- Leituras: 100 × 40 ≈ **4 mil leituras/s** (picos maiores).
- Total em 5 anos: 100 M × 60 = **6 bi links**; com ~500 bytes por link ≈ **3 TB**.
- Espaço de códigos: base62 com 7 caracteres = 62^7 ≈ 3,5 trilhões, folga grande para 6 bi.
- Método de conta e tabela de potências: [APR-06], [NUM-01]; exemplo de conta do Primer: [SOL-URL-07].

## Arquitetura base
- Cliente → load balancer → serviço de escrita e serviço de leitura (redirect) → banco chave-valor/NoSQL particionado pelo código [SOL-URL-08], [SOL-URL-09], [DB-10].
- Cache dos links quentes na frente do banco, read-through/cache-aside [CCH-10], [SOL-URL-17].
- Contagem de cliques fora do caminho do redirect: evento numa fila, workers agregam [ASY-02], [SOL-URL-12].
- Limpeza de expirados por job periódico [SOL-URL-13].

## Aprofundamento
- **Geração do código:** hash (MD5 de dados aleatórios ou IP + timestamp) codificado em base62 e cortado em 7 caracteres, com checagem de colisão [SOL-URL-10]; ou contador/ID único (Snowflake, faixas por servidor) codificado em base62 [CPL-10]. Contador puro gera códigos sequenciais e fáceis de adivinhar; misturar ou embaralhar resolve.
- **Alias duplicado:** escrita condicional (só grava se a chave não existe).
- **301 ou 302:** 301 fica em cache no navegador e reduz carga, mas perde contagem de cliques; 302 conta todo acesso [CPL-22].
- **Leitura domina:** réplicas de leitura e cache absorvem picos [DB-03], [CCH-01].
- **Escala:** dados chave-valor espalhados por particionamento/consistent hashing [DB-06], [CPL-08].
- **Links maliciosos:** checar na criação e reavaliar de forma assíncrona; o redirect só lê a marca [ASY-01].

## Alternativas aceitas
- SQL com sharding pelo código também funciona no volume dado [DB-06], [DB-15].
- Cache local no serviço ou CDN para links muito quentes [CCH-03], [NET-04].

## Sinais de alerta
- Sem estimativas ou sem chave de acesso definida.
- Analytics síncrono no caminho do redirect.
- Banco único sem réplica nem cache para 4 mil leituras/s com p99 < 50 ms.

## Leitura recomendada
- Alex Xu, System Design Interview vol. 1, capítulo "Design a URL Shortener".
