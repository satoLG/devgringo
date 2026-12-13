# [DES-video] Plataforma de vídeo

## Escopo
- Upload de vídeos grandes, transcodificação em várias resoluções, reprodução adaptativa, metadados, busca e visualizações.

## Estimativas (conta esperada)
- Upload: 500 h/min × 1.440 min = **720 mil horas/dia**. Supondo ~3 GB por hora somando todas as resoluções, ≈ **2 PB/dia** [suposição a justificar].
- Reprodução: 1 bi views/dia ≈ 11,6 mil inícios/s. Com 5 min médios, ≈ 3,5 M espectadores simultâneos; a 3 Mbps ≈ **10 Tbps** de saída, o que obriga o uso de CDN.

## Arquitetura base
- Cliente envia direto ao object storage com URL pré-assinada e multipart [CPL-18].
- Fila de processamento e workers de transcodificação [ASY-03], [CMP-worker].
- Segmentos HLS em várias variantes no object storage, servidos pela CDN [CPL-17], [NET-04].
- Banco de metadados separado da mídia [DB-02], [DB-09].

## Aprofundamento
- **Upload resumível:** multipart, só a parte que falhou é reenviada [CPL-18].
- **Transcodificação em paralelo** por segmentos; tarefas idempotentes porque podem rodar duas vezes [CPL-04].
- **Início < 2 s:** segmentos curtos, playlist multivariante e começar numa variante de bitrate baixo [CPL-17].
- **Vídeo viral sem cache na CDN:** juntar requisições iguais e cache na frente da origem, para cada segmento sair uma vez; mesmo princípio dos leases contra efeito manada [CPL-12].
- **Contagem de views** agregada em lote, aproximada [ASY-01].
- **Custo de banda:** CDN pull, TTL longo para segmentos imutáveis [NET-06].

## Alternativas aceitas
- DASH em vez de HLS.
- Upload pelo serviço com streaming para o storage, se justificar.

## Sinais de alerta
- Arquivo passando inteiro pela memória do servidor de API.
- Servir vídeo direto da origem sem CDN.
- Uma única resolução.

## Leitura recomendada
- Alex Xu, vol. 1, "Design YouTube".
