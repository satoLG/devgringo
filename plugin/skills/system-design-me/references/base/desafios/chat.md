# [DES-chat] Chat em tempo real

## Escopo
- Mensagens 1:1 e em grupos, status enviado/entregue/lido, presença, histórico em vários dispositivos, entrega para quem estava offline.

## Estimativas (conta esperada)
- Mensagens: 100 bi/dia ÷ 86.400 ≈ **1,16 M/s**.
- Armazenamento bruto: 100 bi × 100 bytes = **10 TB/dia** (sem metadados nem réplicas).
- Conexões: 500 M simultâneas; supondo ~500 mil por gateway, **~1.000 gateways** [suposição a justificar].

## Arquitetura base
- Cliente ↔ gateways WebSocket com conexão persistente [CPL-15].
- Registro de sessão (usuário → gateway) num cache rápido [CCH-06].
- Roteamento entre gateways por pub/sub ou log de eventos [CPL-05], [CPL-07].
- Histórico em banco wide-column particionado por conversa e ordenado por ID [CPL-14], [DB-12].
- Push notification para quem está offline [ASY-01].

## Aprofundamento
- **Ordem por conversa:** ID ordenável (Snowflake) ou sequência por conversa; ordenação só é garantida dentro da partição [CPL-10], [CPL-05].
- **Não perder mensagem:** ack do cliente, reenvio do que não teve ack e escrita idempotente com ID da mensagem [CPL-03], [CPL-04].
- **Vários dispositivos:** sessão por dispositivo e cursor da última mensagem lida em cada um [nota própria].
- **Queda de gateway:** clientes reconectam com backoff e jitter em outro gateway e o registro de sessão é atualizado [CPL-03].
- **Grupos:** fan-out para os membros; grupos limitados (500) permitem fan-out na escrita.
- **Presença:** heartbeat com TTL no cache [CCH-06].

## Alternativas aceitas
- Long polling em vez de WebSocket, se justificar o custo.
- Banco chave-valor com chave composta (conversa, tempo).

## Sinais de alerta
- Clientes consultando o servidor em loop.
- Sem forma de achar em qual servidor o destinatário está.
- Histórico num banco único sem particionamento para 10 TB/dia.

## Leitura recomendada
- Alex Xu, vol. 1, "Design a Chat System".
