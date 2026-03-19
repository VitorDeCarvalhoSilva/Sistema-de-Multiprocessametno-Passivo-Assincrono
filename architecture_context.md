# Contexto Arquitetural: Sistema de Processamento Massivo Assíncrono

## Fase 1: Domínio e Volumetria

**Objetivo:** Plataforma interna de reconciliação financeira (padrão Gateway/Stripe). Processamento de arquivos CSV (500MB a 1GB, ~10 a 15 milhões de linhas) para extração de métricas de BI sem bloquear a API e com tolerância extrema a falhas.

**Estrutura do Arquivo de Origem (CSV):**
Padrão simples, separado por vírgula. Tipagem rigorosa:

- `id_transacao` (String/UUID)
- `data_hora` (ISO 8601)
- `valor_bruto` (Decimal)
- `taxa_gateway` (Decimal)
- `status` (String: succeeded, failed, refunded, chargeback)
- `metodo_pagamento` (String: credit_card, pix, boleto)
- `parcelas` (Int: 1 a 12)
- `bandeira_cartao` (String: visa, mastercard, amex, etc | null se não for cartão)
- `estado_cliente` (String: UF com 2 caracteres)

---

## Fase 2: Arquitetura de Solução e Topologia

### 1. Stack Tecnológica Obrigatória e Papéis

- **MinIO:** Object Storage para arquivos físicos.
- **RabbitMQ:** Fila de tarefas (`file_processing_queue`) e DLQ.
- **PostgreSQL:** Máquina de estado e métricas agregadas (OLAP).
- **Redis:** Locks distribuídos (Hash) e checkpoints de offset.
- **Backend (Node.js):** API para gerenciamento e Worker para processamento.

### 2. Padrões Arquiteturais Exigidos

- **Valet Key (Pre-signed URLs):** API gera URL temporária; cliente sobe direto pro MinIO. **PROIBIDO** receber arquivo no Node.js.
- **Leitura via Streams:** Worker baixa via Stream. **PROIBIDO** carregar arquivo inteiro na RAM.
- **Materialized Aggregations (Upserts em Batch):** Worker agrupa e persiste via `INSERT ... ON CONFLICT DO UPDATE`.

### 3. Modelagem de Dados (PostgreSQL)

1. `processing_tasks`: Estado do arquivo.
   - Colunas: `id` (UUID PK), `file_hash` (VARCHAR UNIQUE), `original_filename`, `minio_object_key`, `status`, `total_lines`, `processed_lines`, `failed_lines_count`, `error_log`, `created_at`, `updated_at`.
2. `daily_metrics`: Consolidado financeiro por dia.
   - Colunas: `metric_date` (DATE PK), `total_revenue`, `total_gateway_fees`, `net_revenue`, `transactions_count`, `approved_count`, `refused_count`, `chargeback_count`.
3. `payment_method_metrics`: Distribuição por método.
   - Colunas: `metric_date` (PK), `payment_method` (PK), `volume`, `count`.
4. `brand_metrics` (BI): Análise de fraude por bandeira.
   - Colunas: `metric_date` (PK), `bandeira_cartao` (PK), `chargeback_count`.
5. `regional_metrics` (BI): Volume de vendas por estado.
   - Colunas: `estado_cliente` (PK), `total_volume`.

---

## Fase 3: Core Engineering & Resiliência

- **Batch Size:** Lotes de **10.000 linhas**. Comita no Postgres e atualiza Redis.
- **Tolerância a Falhas:** Linhas inválidas são ignoradas (Drop & Continue). Incrementa `failed_lines_count`. Registra no `error_log` apenas as primeiras 100 ocorrências.
- **Retries e DLQ:** Falhas de infra = 3 retries (Exponential Backoff). 4ª falha = DLQ e status `FAILED`.

---

## Fase 4 e 5: Tempo Real, Concorrência e Observabilidade

- **Progresso:** SSE (Server-Sent Events) via Redis Pub/Sub.
- **Prevenção de Duplicidade:** O front-end gera **Hash (SHA-256)** do arquivo. API usa como Lock. Se hash já processado, retorna `409 Conflict`.
- **Logs:** Estritamente **JSON estruturado** (Pino). **PROIBIDO** `console.log`. Uso de `Correlation ID`.
- **Segurança:** Validação de cabeçalho do CSV antes do stream (Magic Numbers).

---

## Fase 6: Sandbox de Portfólio e UI ("Under the Hood")

- **Datasets Pré-Carregados:** Arquivos fixos no MinIO para simulação rápida.
- **Gatilho de UI:** Botões que disparam mensagens pro RabbitMQ apontando arquivos existentes.
- **Terminal "Under the Hood":** Log viewer em tempo real via SSE provando a mensageria e checkpoints.

---

## Fase 7: Contratos de API (Endpoints)

O sistema possui duas categorias de rotas: as voltadas para o Front-end (BFF) e as rotas Administrativas.

### 7.1. BFF (Backend-for-Frontend)

Front-end "burro". Backend entrega dados prontos para gráficos.
**Endpoint:** `GET /api/dashboard/metrics`
**Response:**

- `kpis`: `{ totalVolume, netVolume, totalTransactions, chargebackRate }`
- `charts.dailyRevenue`: `[{ date, approved, refused }]`
- `charts.paymentDistribution`: `[{ method, volume, percentage }]`
- `charts.fraudByBrand`: `[{ brand, chargebackCount, percentage }]`
- `charts.salesByState`: `[{ state, volume }]`

### 7.2. Administração Interna

**Endpoint:** `POST /api/admin/dlq/replay`
**Objetivo:** Rota de "botão de pânico" (Engenharia). Consome todas as mensagens paradas na `file_processing_dlq`, reseta o contador `attempt` para `1`, e as publica de volta na `reconciliation.exchange` para reprocessamento.
**Response (200 OK):** `{ "requeuedMessages": 15 }`

---

## Fase 8: Segurança e Proteção de Borda

1. **Rate Limiting:** `/presigned-url` limitado a 5 reqs/min por IP.
2. **CORS Estrito:** Apenas a origem do Front-end é permitida. `*` é proibido.
3. **Sanitização de Payload:** Validação rigorosa de tipos e formatos (ex: UUID v4 para IDs) antes de qualquer operação de banco ou fila.

- Prevenção de Duplicidade (Redis Lock): Uso estrito de comando atômico no Redis (SETNX) associado ao Hash do arquivo, garantindo um TTL (Time-To-Live) de segurança de 1 hora para evitar deadlocks caso o sistema crashe.

SSE (Server-Sent Events) Heartbeat: A rota de eventos deve emitir um sinal de Keep-Alive (ex: : \n\n) a cada 15 segundos para evitar que firewalls/proxies matem a conexão ociosa.
