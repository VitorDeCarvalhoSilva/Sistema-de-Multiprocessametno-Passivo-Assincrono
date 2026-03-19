# Contrato de Dados e Validação de Esquema (Zod)

Define a estrutura rigorosa de cada linha do CSV e a transformação necessária para garantir precisão financeira absoluta.

## 1. Esquema de Validação (Zod Schema)
O Worker deve utilizar o seguinte esquema `Zod` para validar cada objeto extraído do CSV:

```typescript
const csvLineSchema = z.object({
  id_transacao: z.string().uuid(),
  data_hora: z.string().datetime(), // ISO 8601
  valor_bruto: z.coerce.number().finite(),
  taxa_gateway: z.coerce.number().finite(),
  status: z.enum(['succeeded', 'failed', 'refunded', 'chargeback']),
  metodo_pagamento: z.enum(['credit_card', 'pix', 'boleto']),
  parcelas: z.coerce.number().int().min(1).max(12),
  bandeira_cartao: z.string().nullable().optional().transform(v => v || 'n/a'),
  estado_cliente: z.string().length(2).transform(v => v.toUpperCase())
});
```

## 2. Tratamento de Falhas na Linha (Drop & Continue)
- Se `csvLineSchema.safeParse()` retornar `success: false`:
    - Incrementar `failed_lines_count` na tabela `processing_tasks`.
    - Se `failed_lines_count <= 100`, salvar o erro no JSONB `error_log`: `{ "line": currentLine, "errors": validationErrors }`.
    - Pular para a próxima linha sem interromper o Worker.

## 3. Precisão Financeira (Regra de Conversão)
- **Obrigatório**: Imediatamente após o `safeParse()`, converter os valores decimais para centavos (Inteiros).
- **Fórmula**: `const valorCentavos = Math.round(data.valor_bruto * 100)`.
- **Agregação**: Todas as somas nos Reducers de memória (daily_metrics, etc.) devem ser feitas usando esses inteiros. A divisão por 100 ocorre **apenas** no momento do retorno da API de Dashboard para o Frontend.
