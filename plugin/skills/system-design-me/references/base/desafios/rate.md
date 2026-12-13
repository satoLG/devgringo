# [DES-rate] Rate limiter distribuído

## Escopo
- Limitar por usuário, IP e API key; regras por endpoint; responder 429 com limite restante; mudar regra sem deploy.

## Estimativas (conta esperada)
- 1 M requisições/s, cada uma com uma checagem.
- Memória: 10 M chaves × ~100 bytes ≈ **1 GB**, cabe em memória num cluster pequeno.
- Latência: ida e volta dentro do mesmo datacenter ≈ 0,5 ms [NUM-03], compatível com o limite de 5 ms.

## Arquitetura base
- Cliente → API gateway, onde o limite é aplicado [CMP-gw], [NET-16].
- Contadores compartilhados num cache central (Redis) com operação atômica [CPL-01].
- Regras em banco, propagadas aos gateways por pub/sub ou leitura periódica com cache local [CPL-07], [CCH-06].

## Aprofundamento
- **Algoritmo:** token bucket (permite rajadas), janela fixa com `INCR` + `EXPIRE`, janela deslizante com log [CPL-01].
- **Corrida entre gateways:** checar e incrementar em comandos separados deixa passar do limite; usar operação atômica ou script Lua [CPL-01].
- **Hot keys e sharding:** espalhar chaves por consistent hashing [CPL-08].
- **Latência:** contadores locais com sincronização em lote trocam precisão por velocidade.
- **Redis fora do ar:** decidir fail-open (deixar passar) ou fail-closed; a Stripe recomenda que falhas do limitador não derrubem a API [CPL-02].
- **Load shedding** para proteger requisições críticas [CPL-02].

## Alternativas aceitas
- Limitador em cada instância com cota dividida, aceitando imprecisão.
- Cota por região somando o limite global.

## Sinais de alerta
- Contador em banco relacional a cada requisição.
- Nenhuma decisão sobre o que fazer quando o armazenamento dos contadores cai.

## Leitura recomendada
- Alex Xu, vol. 1, "Design a Rate Limiter".
