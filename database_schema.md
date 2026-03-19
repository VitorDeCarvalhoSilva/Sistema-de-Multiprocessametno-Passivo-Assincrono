# Esquema de Banco de Dados e Regras de I/O (PostgreSQL)

## 1. Ferramental Exigido

- **Driver:** `pg` (node-postgres) puro.
- **Proibido:** Prisma, TypeORM, Sequelize ou qualquer ORM pesado.
- **Conexão:** Uso obrigatório de `Pool` de conexões (não usar `Client` solto) para suportar concorrência na API.

## 2. DDL - Definição de Tabelas e Constraints

As queries de criação (`CREATE TABLE`) devem seguir estritamente esta estrutura.

```sql
-- 1. Tabela de Controle de Tarefas
CREATE TABLE IF NOT EXISTS processing_tasks (
    id UUID PRIMARY KEY,
    file_hash VARCHAR(64) UNIQUE NOT NULL, -- Lock contra duplicidade de arquivo
    original_filename VARCHAR(255) NOT NULL,
    minio_object_key VARCHAR(255) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING', -- PENDING, PROCESSING, COMPLETED, FAILED
    total_lines INTEGER DEFAULT 0,
    processed_lines INTEGER DEFAULT 0,
    failed_lines_count INTEGER DEFAULT 0,
    error_log JSONB DEFAULT '[]'::jsonb, -- Armazena até 100 erros estruturados [{line, error}]
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Índices B-Tree para controle rápido de filas e buscas da API
CREATE INDEX IF NOT EXISTS idx_tasks_status ON processing_tasks(status);
CREATE INDEX IF NOT EXISTS idx_tasks_hash ON processing_tasks(file_hash);

-- 2. Tabela de Métricas Diárias (Dashboard Macro)
CREATE TABLE IF NOT EXISTS daily_metrics (
    metric_date DATE PRIMARY KEY, -- PK atua como UNIQUE CONSTRAINT para o Upsert
    total_revenue DECIMAL(15,2) DEFAULT 0,
    total_gateway_fees DECIMAL(15,2) DEFAULT 0,
    net_revenue DECIMAL(15,2) DEFAULT 0,
    transactions_count INTEGER DEFAULT 0,
    approved_count INTEGER DEFAULT 0,
    refused_count INTEGER DEFAULT 0,
    chargeback_count INTEGER DEFAULT 0
);

-- 3. Tabela de Métodos de Pagamento (Dashboard Pizza)
CREATE TABLE IF NOT EXISTS payment_method_metrics (
    metric_date DATE,
    payment_method VARCHAR(50),
    volume DECIMAL(15,2) DEFAULT 0,
    count INTEGER DEFAULT 0,
    PRIMARY KEY (metric_date, payment_method) -- PK Composta para o Upsert
);

-- 4. Tabela de Análise de Bandeiras (Dashboard Risco/Fraude)
CREATE TABLE IF NOT EXISTS brand_metrics (
    metric_date DATE,
    bandeira_cartao VARCHAR(50),
    chargeback_count INTEGER DEFAULT 0,
    PRIMARY KEY (metric_date, bandeira_cartao) -- PK Composta para o Upsert
);

-- 5. Tabela Regional (Dashboard Mapa)
CREATE TABLE IF NOT EXISTS regional_metrics (
    estado_cliente VARCHAR(2),
    total_volume DECIMAL(15,2) DEFAULT 0,
    PRIMARY KEY (estado_cliente) -- PK atuando como UNIQUE
);
```
