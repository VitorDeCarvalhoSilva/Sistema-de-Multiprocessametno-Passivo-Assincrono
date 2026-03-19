# Regras de Agregação de Domínio e Matemática (Worker)

Este documento define estritamente COMO o Worker deve transformar uma linha crua do CSV nos totais que serão enviados para o banco de dados.

## 1. Regra de Limpeza e Condição Base

- **Status Válidos para Faturamento:** Apenas transações com status `succeeded` devem somar `volume`, `revenue` ou `count` de aprovação.
- **Status de Fraude:** Transações com status `chargeback` contabilizam APENAS para as métricas de chargeback.
- **Precisão Matemática:** Todos os cálculos monetários devem converter `valor_bruto` e `taxa_gateway` para **Centavos (Inteiro)** antes de somar, dividindo por 100 apenas se estritamente necessário na saída, garantindo zero _Float Drift_.

## 2. Mapa de Agregação (Reducers em Memória)

Para cada Lote (Chunk) de 10.000 linhas, o Worker deve construir um mapa de agregação na memória RAM seguindo esta lógica exata:

### A. Tabela `daily_metrics` (Agrupado por: `data_hora` truncado para o Dia)

- `transactions_count`: Soma +1 para QUALQUER linha (independente do status).
- `approved_count`: Soma +1 SE status == `succeeded`.
- `refused_count`: Soma +1 SE status == `failed`.
- `chargeback_count`: Soma +1 SE status == `chargeback`.
- `total_revenue`: Soma o `valor_bruto` SE status == `succeeded`.
- `total_gateway_fees`: Soma a `taxa_gateway` SE status == `succeeded`.
- `net_revenue`: (`total_revenue` - `total_gateway_fees`) SE status == `succeeded`.

### B. Tabela `payment_method_metrics` (Agrupado por: `data_hora` truncado para o Dia + `metodo_pagamento`)

- Condição Base: Apenas avaliar SE status == `succeeded`.
- `volume`: Soma o `valor_bruto`.
- `count`: Soma +1.

### C. Tabela `brand_metrics` (Agrupado por: `data_hora` truncado para o Dia + `bandeira_cartao`)

- Condição Base: Apenas avaliar SE status == `chargeback` E `bandeira_cartao` não for nulo/vazio.
- `chargeback_count`: Soma +1.

### D. Tabela `regional_metrics` (Agrupado por: `estado_cliente`)

- Condição Base: Apenas avaliar SE status == `succeeded`.
- `total_volume`: Soma o `valor_bruto`.

## 3. Preparação para o Commit (O Array Final)

Após varrer as 10.000 linhas e preencher os mapas em memória com as regras acima, o Worker deve extrair os valores agrupados de cada mapa (`Object.values()`) e formatá-los nos arrays exatos que o comando `pg-format` ou `$1, $2...` do driver `pg` utilizará no `UPSERT`.
