# Segurança de Borda e Políticas de Rede

Este documento define a camada de proteção da API e do Worker, substituindo sistemas de autenticação por controles de tráfego e integridade.

## 1. Rate Limiting (Proteção contra Abuso de I/O)
A API deve implementar um limitador de taxa utilizando **Redis** como storage para garantir consistência entre múltiplas instâncias da API.
- **Endpoint `POST /api/uploads/presigned-url`**: 5 reqs/min por IP.
- **Endpoint `POST /api/uploads/trigger`**: 10 reqs/min por IP (evita re-enfileiramento massivo).
- **Tratamento de Excesso**: Retornar `HTTP 429 Too Many Requests` com o header `Retry-After`.

## 2. CORS e Segurança de Headers
- **CORS**: Permitir apenas a origem definida na variável `FRONTEND_URL`. Métodos permitidos: `GET, POST, OPTIONS`.
- **Helmet**: Utilizar o middleware `Helmet` para:
    - Ocultar o header `X-Powered-By`.
    - Ativar `HSTS` (Strict-Transport-Security).
    - Configurar `X-Content-Type-Options: nosniff`.

## 3. Validação de Integridade do Stream (Magic Numbers)
O Worker, ao abrir a stream do MinIO, **não deve** confiar apenas na extensão `.csv`.
- **Ação**: Ler os primeiros 8 bytes da stream. Se o conteúdo for binário incompatível com texto/csv, abortar imediatamente o processamento, marcar a tarefa como `FAILED` e registrar erro de "Invalid File Signature" no `error_log`.

## 4. Prevenção de Injeção de Cabeçalhos
- O parser de CSV deve ser configurado para ignorar colunas extras que não constam no contrato de dados (Strict Mode), prevenindo ataques de *Mass Assignment* nas queries de banco.
