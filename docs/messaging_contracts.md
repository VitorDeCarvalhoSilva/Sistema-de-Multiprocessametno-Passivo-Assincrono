# Contratos de Mensageria e Topologia (RabbitMQ)

## 1. Topologia da Rede (Broker Setup)

A IA deve utilizar a biblioteca `amqplib` para Node.js e garantir que toda a infraestrutura abaixo seja criada no momento do _bootstrap_ da aplicação (usando `channel.assertExchange` e `channel.assertQueue`).

- **Exchange Principal:** `reconciliation.exchange`
  - **Tipo:** `direct`
  - **Durable:** `true` (Sobrevive ao reinício do RabbitMQ).
- **Fila de Processamento (Main Queue):** `file_processing_queue`
  - **Durable:** `true`
  - **Routing Key:** `process.file`
  - **Argumentos Obrigatórios (Dead Lettering):**
    - `x-dead-letter-exchange`: `reconciliation.dlx`
    - `x-dead-letter-routing-key`: `process.file.failed`
- **Exchange de Falhas:** `reconciliation.dlx` (Tipo: `direct`, Durable: `true`)
- **Fila Morta (Dead Letter Queue - DLQ):** `file_processing_dlq`
  - **Durable:** `true`
  - **Routing Key:** `process.file.failed`
  - **Argumentos da DLQ:** `x-message-ttl: 604800000` (7 dias em milissegundos. Após isso, a mensagem é deletada para proteger o disco).

## 2. Contrato de Payload (JSON Estrito)

O Produtor (API) e o Consumidor (Worker) devem compartilhar a exata mesma interface (em TypeScript: `type FileProcessingMessage`).
É **ESTRITAMENTE PROIBIDO** alterar a nomenclatura destas chaves.

```json
{
  "taskId": "550e8400-e29b-41d4-a716-446655440000",
  "minioObjectKey": "uploads/a2b4c6d8_vendas.csv",
  "fileHash": "a2b4c6d8e29b41d4a716446655440000",
  "datasetType": "custom",
  "attempt": 1
}
```
