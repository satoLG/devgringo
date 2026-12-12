# [DES-type] Autocomplete de busca

## Escopo
- Top 10 sugestões por prefixo, ordenadas por popularidade, atualização com tendências, filtro de termos impróprios.

## Estimativas (conta esperada)
- 10 bi buscas/dia × 6 requisições = 60 bi/dia ÷ 86.400 ≈ **700 mil requisições/s**.
- Leitura extremamente dominante; as sugestões podem ser pré-calculadas.

## Arquitetura base
- Cliente com debounce → CDN/cache para prefixos curtos → serviço de sugestões → índice de prefixos pré-calculado [CCH-02], [CCH-03].
- Pipeline offline: logs de busca → fila → agregação → construção do índice [ASY-02], [CMP-worker].
- Cache de consultas na frente do serviço [SOL-QC-09], [SOL-QC-10].

## Aprofundamento
- **Estrutura:** trie com top-k guardado em cada nó, ou mapa prefixo → top-k [CPL-21].
- **Sharding por prefixo** e réplicas de leitura [DB-06], [DB-03].
- **Tendências:** camada com janela recente mesclada ao índice offline [CPL-05].
- **Cache no navegador e na CDN** para prefixos de 1 ou 2 letras [CCH-02], [CCH-03].
- **Atualização em horas:** reconstrução periódica do índice por job agendado [CMP-cron].

## Alternativas aceitas
- Índice de busca com suporte a prefixo em vez de trie própria.
- Personalização reordenando o top-k global com sinais do usuário.

## Sinais de alerta
- Consulta `LIKE 'prefixo%'` no banco a cada tecla.
- Recalcular sugestões no caminho da requisição.

## Leitura recomendada
- Alex Xu, vol. 1, "Design a Search Autocomplete System".
