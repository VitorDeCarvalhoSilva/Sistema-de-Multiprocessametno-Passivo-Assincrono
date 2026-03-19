REGRA DE GERAÇÃO PARA A IA: Este plano foi desenhado para contornar limites de tokens. Ao receber o comando para codificar, você DEVE executar APENAS o subtópico específico (ex: "Fase 3, item 2") solicitado pelo usuário. É terminantemente proibido tentar resolver uma Fase inteira de uma vez ou antecipar arquivos de fases futuras. Termine a sua resposta perguntando se pode prosseguir para o próximo subtópico.

# Plano de Execução (Execution Plan) - SMPA

Este documento define a sequência lógica e detalhada para a implementação ponta a ponta do **Sistema de Processamento Massivo Assíncrono (SMPA)**. O plano foi desenhado para maximizar a eficiência, garantindo que as dependências de infraestrutura e domínio estejam sólidas antes da construção do Worker e da API.

---

## Fase 1: Fundação e Infraestrutura Base

**Objetivo:** Preparar o ambiente de desenvolvimento, tipagem estrutural e os serviços externos (containers).

1. **Setup do Repositório (Node.js + TypeScript)**
   - Inicializar `package.json`.
   - Instalar dependências de produção: `pg`, `amqplib`, `ioredis`, `minio`, `pino`, `zod`, `csv-parse`, `helmet`, `cors`, `express`.
   - Instalar dependências de desenvolvimento: `typescript`, `vitest`, `supertest`, `testcontainers`, `@types/*`, `eslint`, `prettier`.
   - Configurar `tsconfig.json` (Strict mode obrigatório).

2. **Orquestração Local (Docker Compose)**
   - Criar `docker-compose.yml` para o ambiente de desenvolvimento.
   - Serviços: PostgreSQL (porta 5432), RabbitMQ com Management Plugin (portas 5672, 15672), Redis (porta 6379), MinIO (portas 9000, 9001).

3. **Bootstrap de Infraestrutura (Scripts)**
   - Criar script de migração DDL do banco de dados (conforme `database_schema.md`).
   - Criar script de setup do RabbitMQ (conforme `messaging_contracts.md`): Declaração de Exchanges (`reconciliation.exchange`, `reconciliation.dlx`), Filas (`file_processing_queue`, `file_processing_dlq`) e bindings.
   - Criar script para inicializar o bucket padrão no MinIO (`financial-uploads`).
4. **Testes de Carga e Profiling de Memória**
   - Criar um script para gerar um arquivo CSV com **1 Milhão de linhas** (`test/generate_large_csv.js`).

---

## Fase 2: Core Domain e Rastreabilidade (TDD)

**Objetivo:** Implementar as regras de negócio puras (sem I/O) e o sistema de logs.

1. **Contratos de Dados (Zod)**
   - Implementar o schema do CSV (`technical_data_contract.md`).
   - Implementar a lógica de conversão de valores decimais para centavos (inteiros).

2. **Regras de Agregação Financeira (Reducers em Memória)**
   - Desenvolver, guiado por testes unitários (`Vitest`), a lógica descrita em `domain_aggregation_rules.md`.
   - Garantir matematicamente que a agregação de múltiplas linhas com `status=succeeded` ou `status=chargeback` atualiza corretamente os totalizadores, sem _Float Drift_.

3. **Configuração de Logs (Pino)**
   - Criar o módulo de logger (`structured_logging_strategy.md`), garantindo o suporte a _Child Loggers_ para injeção de `taskId` e `Correlation ID`.

---

## Fase 3: Adapters de Infraestrutura

**Objetivo:** Encapsular as conexões com o mundo externo, respeitando a injeção de dependências.

1. **Database Adapter (`pg`)**
   - Configurar o Pool de conexões do PostgreSQL (`DB_POOL_MAX=20`).
   - Implementar os repositórios (Query Builders) para `UPSERT` em lote (`ON CONFLICT DO UPDATE`).

2. **Message Broker Adapter (`amqplib`)**
   - Implementar o Publisher (para a API enviar tarefas).
   - Implementar o Consumer (para o Worker ler tarefas com `prefetch(1)`).

3. **Cache & Locks Adapter (`ioredis`)**
   - Implementar funções de Lock Distribuído (`SETNX`).
   - Implementar Pub/Sub para emissão e consumo de eventos de progresso.

4. **Storage Adapter (`minio`)**
   - Implementar geração de Pre-signed URL.
   - Implementar recuperação de Stream de leitura de arquivos.

---

## Fase 4: O Worker (Processamento Massivo)

**Objetivo:** Implementar o coração do sistema: leitura, processamento, backpressure e persistência.

1. **Setup do Pipeline de Stream**
   - Criar a orquestração descrita em `worker_pipeline_flow.md`.
   - Inicializar a stream do MinIO, verificar _Magic Numbers_ (segurança), e encadear no `csv-parse`.

2. **Lógica de Backpressure e Lotes**
   - Configurar a pausa da stream (`stream.pause()`) ao atingir 10.000 linhas no _chunk_.
   - Executar o `UPSERT` transacional no PostgreSQL.
   - Retomar a stream (`stream.resume()`).
   - Gerenciar adequadamente a limpeza do array (`chunk.length = 0`) para evitar _Memory Leaks_.

3. **Fast-Forward e Resiliência**
   - Implementar a leitura do `offset` no banco para retomar processamentos falhos (Idempotência).
   - Implementar o _Graceful Shutdown_ (captura de `SIGINT`/`SIGTERM`) para não perder dados em andamento.

4. **Notificações de Progresso**
   - A cada lote processado com sucesso, emitir evento no canal Redis Pub/Sub (`api_sse_contracts.md`).

---

## Fase 5: A API e Proteção de Borda (Client-Facing)

**Objetivo:** Construir as rotas HTTP, aplicando rigorosamente as políticas de segurança.

1. **Setup do Servidor (Express)**
   - Configurar `Helmet` e `CORS` restrito (`network_and_edge_security.md`).
   - Configurar middleware global de tratamento de erros.

2. **Rate Limiting**
   - Implementar limitador de requisições baseado em IP usando o Redis.

3. **Rotas de Upload e Orquestração**
   - `POST /api/uploads/presigned-url`: Validar hash do arquivo, verificar duplicidade (Lock no Redis), criar registro `PENDING` no PostgreSQL e retornar URL do MinIO.
   - `POST /api/uploads/trigger`: Alterar status no PostgreSQL para `PROCESSING` e publicar a mensagem no RabbitMQ.

4. **Rota SSE (Server-Sent Events)**
   - `GET /api/uploads/status/:taskId`: Inscrever o cliente no canal Redis, enviar updates em tempo real e manter conexão viva (Heartbeat).

5. **Rota de Métricas (Dashboard BFF)**
   - `GET /api/dashboard/metrics`: Consultar tabelas de métricas agregadas, formatar respostas convertendo centavos para decimais float e aplicar cache de 30s.

---

## Fase 6: Validação, Testes de Integração e Sandbox

**Objetivo:** Comprovar a estabilidade do sistema com cargas massivas.

1. **Testes de Integração (`Testcontainers`)**
   - Escrever testes que sobem PostgreSQL, MinIO e RabbitMQ reais e injetam um CSV de teste, validando todo o fluxo de ponta a ponta.

2. **Criação do Sandbox ("Under the Hood")**
   - Subir instâncias pré-configuradas no bucket MinIO para simulação.
   - Preparar o endpoint de _Replay_ (`/api/admin/dlq/replay`) para demonstrar o consumo da Fila Morta (DLQ).

---

_Este plano deve ser seguido sequencialmente. A próxima etapa natural após a aprovação deste documento é o início da Fase 1 (Setup do Repositório e Docker Compose)._
