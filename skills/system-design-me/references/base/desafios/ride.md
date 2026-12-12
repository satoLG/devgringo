# [DES-ride] Pareamento de corridas

## Escopo
- Motorista envia localização a cada 4 s, passageiro pede corrida, pareamento com motorista próximo, acompanhamento ao vivo, estados até o pagamento.

## Estimativas (conta esperada)
- Localização: 5 M motoristas ÷ 4 s = **1,25 M escritas/s**; com ~50 bytes cada ≈ 62 MB/s.
- Pedidos: 1 M/hora ≈ **280/s** no pico.
- Conclusão: o desafio é a escrita de localização, não os pedidos.

## Arquitetura base
- Cliente → load balancer → serviço de localização (otimizado para escrita) e serviço de corridas [NET-09], [NET-21].
- Localização atual em memória num índice geoespacial [CPL-16], [CCH-06].
- Estado da corrida em banco transacional [DB-02].
- Conexão persistente para avisar motorista e passageiro [CPL-15].
- Stream de localizações para ETA, preço dinâmico e analytics [CPL-05].

## Aprofundamento
- **Achar motoristas próximos:** células H3 ou geohash e busca nas células vizinhas; Redis GEOSEARCH por raio [CPL-16].
- **Não dar duas corridas ao mesmo motorista:** lock ou lease atômico com expiração; só quem pega o lock confirma [CPL-09].
- **Consistência forte** no estado da corrida, eventual na localização [SCL-13], [SCL-12].
- **Particionar por região ou cidade** e dividir células em picos locais [DB-06].
- **Só guardar a última posição** no índice quente; o histórico vai para o stream.

## Alternativas aceitas
- Quadtree em memória em vez de H3 ou geohash.
- Fila de ofertas sequenciais para motoristas em vez de lock, com timeout.

## Sinais de alerta
- Gravar cada atualização de localização num banco relacional.
- Buscar motoristas próximos varrendo todos.
- Nenhum mecanismo contra dupla atribuição.

## Leitura recomendada
- Alex Xu e Sahn Lam, System Design Interview vol. 2, capítulos "Proximity Service" e "Nearby Friends".
