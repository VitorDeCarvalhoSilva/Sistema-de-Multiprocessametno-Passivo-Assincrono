# Mapa de Integração de Sistemas e Fronteiras de Rede

Este documento define estritamente como os componentes da arquitetura se comunicam. É **PROIBIDO** acoplar serviços de forma síncrona se a especificação exigir mensageria assíncrona.

## 1. Fronteiras de Aplicação (Node.js)

A aplicação possui dois pontos de entrada lógicos, que não se comunicam diretamente via HTTP:

- **API (Client-Facing):** Atende requisições HTTP do Frontend. Apenas escreve no Postgres (estado da tarefa), escreve no RabbitMQ e lê do Redis (Pub/Sub).
- **Worker (Background Process):** Não possui portas HTTP abertas. Apenas lê do RabbitMQ, lê do MinIO, escreve no Postgres (métricas) e publica no Redis.

## 2. Os 4 Pipelines de Integração (Fluxo de Dados)

### Pipeline A: Ingestão de Arquivo (Frontend -> API -> MinIO)

1. **Frontend -> API:** Envia requisição `POST /api/uploads/presigned-url` com o tamanho e hash do arquivo.
2. **API -> Postgres:** Cria o registro na tabela `processing_tasks` com status `PENDING`.
3. **API -> MinIO:** Solicita URL pré-assinada via AWS SDK / MinIO Client.
4. **API -> Frontend:** Devolve a URL.
5. **Frontend -> MinIO:** Faz o upload binário (PUT) **diretamente** para o Storage, burlando a API.

### Pipeline B: Hand-off Assíncrono (Frontend -> API -> RabbitMQ)

1. **Frontend -> API:** O upload terminou. Dispara `POST /api/uploads/trigger` com o `taskId`.
2. **API -> Postgres:** Muda o status da tarefa para `PROCESSING`.
3. **API -> RabbitMQ:** Publica o JSON de contrato na exchange `reconciliation.exchange`.
4. **API -> Frontend:** Responde `HTTP 202 Accepted` e encerra a conexão.

### Pipeline C: Processamento Core (RabbitMQ -> Worker -> MinIO -> Postgres)

1. **RabbitMQ -> Worker:** O Worker consome a mensagem obedecendo ao `prefetch(1)`.
2. **Worker -> MinIO:** O Worker abre uma `Readable Stream` para baixar os bytes do CSV sob demanda.
3. **Worker (Memória):** Agrega os dados em lotes de 10.000 linhas usando as regras de negócio.
4. **Worker -> Postgres:** O Lote é comitado via transação `UPSERT` usando `pg-format` ou query bruta.

### Pipeline D: Telemetria e Push Notifications (Worker -> Redis -> API -> Frontend)

Esta é a integração de Tempo Real (Push-based).

1. **Worker -> Redis (Pub):** Imediatamente após o `commit` no Postgres, o Worker faz um `redisClient.publish('worker_events', JSON)` informando que X linhas foram processadas.
2. **API -> Redis (Sub):** A API, que tem um listener assinado neste canal, recebe o evento em memória.
3. **API -> Frontend (SSE):** A API empurra esse evento de texto para a conexão HTTP aberta (`text/event-stream`) do cliente correspondente. A barra de progresso no Front-end avança automaticamente, sem requisições adicionais.

## 3. Tratamento de Desconexões

- Se a conexão SSE (Pipeline D) cair por oscilação de rede do usuário, o Worker (Pipeline C) **NÃO** deve ser interrompido. O processamento assíncrono é agnóstico ao cliente.
- Quando o Frontend reconectar, ele baterá na rota `GET /dashboard/metrics` e verá as métricas calculadas até aquele milissegundo.
