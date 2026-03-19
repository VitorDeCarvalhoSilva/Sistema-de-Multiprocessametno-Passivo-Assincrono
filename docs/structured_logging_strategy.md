# Estratégia de Observabilidade e Logging Estruturado

A rastreabilidade do sistema depende da injeção correta do `taskId` em todos os contextos de execução.

## 1. Configuração do Logger (Pino)
- O logger deve ser configurado para saída em JSON.
- **Proibido**: Uso de `console.log`.

## 2. Correlation ID (Contextual Logging)
Ao consumir uma mensagem do RabbitMQ, o Worker **deve** criar uma instância filha:
```typescript
const taskLogger = logger.child({ 
  taskId: message.taskId,
  context: 'worker-pipeline',
  fileHash: message.fileHash 
});
```

## 3. Tracepoints Obrigatórios
Para cada arquivo processado, o log **deve** registrar:
1. **[INFO]** Inicio do Stream (MinIO -> Worker).
2. **[DEBUG]** Chunk de 10.000 linhas processado (incluir `memoryUsage` e `timeElapsed`).
3. **[WARN]** Linha do CSV inválida (incluir detalhes do Zod).
4. **[ERROR]** Falha crítica no PostgreSQL (incluir stack trace).
5. **[INFO]** EOF atingido e ACK enviado para RabbitMQ.

## 4. Monitoramento de Memória
A cada 10 batches (100k linhas), o Worker deve logar o estado da Heap do Node.js (`process.memoryUsage()`) para validar a ausência de Memory Leaks.
