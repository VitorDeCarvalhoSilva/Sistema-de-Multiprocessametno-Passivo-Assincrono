# Fluxo de Execução do Worker e Gerenciamento de Memória

## 1. Regra de Ouro (Proibição Absoluta)

É **ESTRITAMENTE PROIBIDO** utilizar métodos que carreguem o arquivo inteiro na memória (ex: `fs.readFileSync`, `.on('data')` sem controle de pausa, ou acumular o arquivo em uma única string/array). O processamento deve respeitar uma pegada de memória (RAM footprint) plana e previsível usando o padrão de **Backpressure**.

## 2. O Pipeline Sequencial Obrigatório

A implementação do Worker (Consumidor) deve seguir EXATAMENTE este ciclo de vida para cada mensagem recebida do RabbitMQ:

### Passo 1: Ingestão, Traceability e Setup de Stream

- O Worker lê o payload da mensagem e imediatamente instancia um Child Logger (`logger.child({ taskId })`) para garantir rastreabilidade (Correlation ID).
- O Worker solicita a Stream de leitura do MinIO (`minioClient.getObject()`).
- **Sanitização Obrigatória (Pipe 1):** A stream original DEVE ser canalizada (`.pipe()`) por um removedor de BOM (ex: biblioteca `strip-bom-stream`) para evitar falhas no mapeamento de cabeçalhos.
- **Parser (Pipe 2):** A stream sanitizada é canalizada para o parser de CSV (ex: `csv-parse`), configurado estritamente com: `columns: true`, `skip_empty_lines: true` e `trim: true` (para remover espaços em branco invisíveis nas strings de bandeiras e estados).

### Passo 2: O Lote (RAM Bucket) e Agregação

- O Worker inicializa um array vazio: `const chunk = []`.
- Para cada objeto JavaScript (linha parseada) que sai do CSV, o Worker aplica a validação de domínio.
- Linhas inválidas sofrem _Drop & Continue_ (são ignoradas, o contador de falhas sobe, e o erro é logado se o limite de 100 erros não foi atingido).
- Linhas válidas sofrem agregações financeiras em memória e são empurradas para o array (`chunk.push(linhaProcessada)`).

### Passo 3: Gatilho de Backpressure (CRÍTICO)

- Assim que o `chunk.length` atingir exatamente **10.000 registros**, o Worker **DEVE** pausar o fluxo de dados imediatamente chamando `stream.pause()`.
- Isso impede que a RAM continue enchendo enquanto o banco de dados trabalha.

### Passo 4: Operação de I/O (Commit & PubSub)

- Com a stream pausada, o Worker abre uma transação com o PostgreSQL via `pg`.
- Executa a query de `UPSERT` em lote (Batch Insert com `ON CONFLICT DO UPDATE`) para as tabelas `daily_metrics`, `payment_method_metrics`, `brand_metrics` e `regional_metrics`.
- Atualiza a coluna `processed_lines` na tabela `processing_tasks` (o nosso Checkpoint).
- Faz o commit da transação do banco.
- Publica um evento no Redis (Pub/Sub) no canal `progress_updates` com o payload: `{ "taskId": "uuid", "processed": X, "total": Y }`.

### Passo 5: Garbage Collection e Retomada

- O Worker esvazia o array em memória. **Obrigatório usar `chunk.length = 0`** (não usar `chunk = []`, pois a reatribuição cria lixo desnecessário para o _Garbage Collector_ do Node.js).
- O Worker retoma o fluxo de dados chamando `stream.resume()`.
- O ciclo se repete até o evento `end` (EOF) da Stream.

### Passo 6: Finalização (EOF)

- Ao receber o evento `end`, se houver linhas residuais no `chunk` (ex: arquivo terminou com 3.000 linhas), o Worker faz um último commit no banco.
- Altera o status da tarefa para `COMPLETED`.
- Envia o `channel.ack(msg)` para o RabbitMQ, finalizando o ciclo.

## 3. Desligamento Seguro (Graceful Shutdown)

O Worker DEVE interceptar SIGINT e SIGTERM. Quando acionado:

Parar de aceitar novas mensagens (channel.cancel).

Aguardar o processamento do chunk em andamento (drain).

Fechar conexões limpas do PostgreSQL (pool.end()) e RabbitMQ (connection.close()).

Sair (process.exit(0)).

## 4. Matemática Segura

O acúmulo de valores em memória no chunk não pode gerar inconsistência IEEE 754. Use big.js ou converta valor_bruto e taxa_gateway para Inteiros (centavos) antes de somar.

## 5. Mecânica de Resumption (Recuperação de Falhas Parciais)

Se o Worker receber uma mensagem cujo arquivo já começou a ser processado anteriormente (tarefa no status `PROCESSING` mas que falhou antes do `COMPLETED`), ele DEVE implementar a mecânica de "Fast-Forward" para evitar duplicidade de dados (Idempotência).

**Fluxo Obrigatório de Retomada:**

1. **Recuperação de Estado:** Antes de abrir a Stream do MinIO, o Worker faz um `SELECT processed_lines FROM processing_tasks WHERE id = taskId`. Este valor será o nosso `offset`.
2. **Setup do Contador:** O Worker inicializa um contador local `let currentLine = 0`.
3. **Fase de Descarte (Fasst-Forward):** - Ao receber cada objeto do `cv-parse`, o Worker incrementa o `currentLine`.
   - Se `currentLine <= offset`, o Worker aplica um `continue` imediato (Drop). **Nenhuma** lógica de agregação ou alocação em array deve ser executada.
4. **Fase de Retomada:** Assim que `currentLine > offset`, o Worker processa a linha normalmente, inserindo-a no `chunk` de agregação (iniciando o Passo 2 do pipeline normal).
