# Contrato de Eventos SSE e Respostas do Dashboard

Define a comunicação de tempo real entre o Worker e o Frontend (via API) e o formato de dados do dashboard.

## 1. Eventos de Progresso (SSE)
- **Endpoint**: `GET /api/uploads/status/:taskId`
- **Intervalo Heartbeat**: Enviar um comentário `: \n\n` a cada 15 segundos se não houver progresso.
- **Formato da Mensagem**:
```text
event: progress
data: {
  "taskId": "uuid-v4",
  "status": "PROCESSING",
  "processedLines": 450000,
  "totalLines": 1000000,
  "percentage": 45.0,
  "failedCount": 12
}
```

## 2. Resposta de Métricas (Dashboard BFF)
- **Endpoint**: `GET /api/dashboard/metrics`
- **Cache**: Esta rota deve possuir um cache de 30 segundos no Redis para evitar sobrecarga no Postgres OLAP em acessos simultâneos.
- **Regra Financeira**: O campo `total_revenue` no banco é `INTEGER` (centavos). A API deve retornar:
```json
{
  "kpis": {
    "totalVolume": 1500450.50, // Convertido de centavos para float no retorno
    "totalTransactions": 15000000,
    "chargebackRate": 1.25
  },
  "charts": {
    "dailyRevenue": [
      { "date": "2023-10-27", "approved": 45000.00, "refused": 1200.00 }
    ],
    "salesByState": [
      { "state": "SP", "volume": 500200.00 },
      { "state": "RJ", "volume": 300150.00 }
    ]
  }
}
```
