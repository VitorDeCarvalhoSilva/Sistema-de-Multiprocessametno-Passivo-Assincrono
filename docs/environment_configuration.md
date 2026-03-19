# Manifesto de Configuração e Infraestrutura

Este arquivo lista todas as variáveis necessárias para o funcionamento do sistema. Nenhuma credencial deve ser injetada fora do `process.env`.

| Variável | Descrição | Exemplo / Padrão |
| :--- | :--- | :--- |
| `PORT` | Porta de escuta da API | `3000` |
| `NODE_ENV` | Ambiente de execução | `production` |
| `DATABASE_URL` | String de conexão Postgres | `postgres://user:pass@host:5432/db` |
| `DB_POOL_MAX` | Limite de conexões no Pool | `20` (Crítico para concorrência do Worker) |
| `REDIS_URL` | Conexão para Locks e Pub/Sub | `redis://localhost:6379` |
| `RABBITMQ_URL` | Conexão com o Broker | `amqp://guest:guest@localhost:5672` |
| `PREFETCH_COUNT` | Qtd de mensagens por Worker | `1` (Obrigatório para Backpressure) |
| `MINIO_ENDPOINT` | Endpoint do Object Storage | `localhost` |
| `MINIO_PORT` | Porta do MinIO | `9000` |
| `MINIO_ACCESS_KEY` | Chave de acesso MinIO | `minioadmin` |
| `MINIO_SECRET_KEY` | Chave secreta MinIO | `minioadmin` |
| `MINIO_BUCKET` | Bucket de uploads | `financial-uploads` |
| `FRONTEND_URL` | URL permitida no CORS | `https://dashboard.smpa.com` |
| `LOG_LEVEL` | Nível de verbosidade Pino | `info` |

## Notas de Tuning:
- `DB_POOL_MAX` deve ser alto o suficiente para que o Worker não espere conexões livres durante o `UPSERT` massivo, mas baixo o suficiente para não esgotar o `max_connections` do PostgreSQL.
