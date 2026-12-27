# Escopo do Projeto — Helpdesk SLA Hub

## 1. Visão Geral

O **Helpdesk SLA Hub** é um sistema de gestão de chamados (helpdesk) projetado para operações B2B que precisam controlar prazos de atendimento (**SLA — Service Level Agreement**), disparar alertas automáticos em segundo plano e identificar anomalias no tempo de resposta.

Em vez de tratar chamados como uma lista simples de mensagens, o sistema centraliza regras de prioridade, cálculo automático de vencimento, trilha de auditoria imutável e integração com serviços externos via webhooks.

---

## 2. Arquitetura e Tecnologias

O sistema é dividido em três camadas principais que se comunicam via HTTP/JSON e processamento assíncrono:

- **Front-end (`web-react/`):** React + Vite + TypeScript. Interface para abertura, triagem, acompanhamento de chamados e visualização de métricas de SLA.
- **Back-end Principal (`api-laravel/`):** PHP 8.3+ / Laravel + MySQL + Redis. Responsável por regras de negócio, autenticação (Sanctum), controle de acesso (Policies), cálculo de prazos, cache de dashboards, filas (Queues), eventos de auditoria e envio de webhooks assinados.
- **Serviço de Analytics (`analytics-python/`):** Python / FastAPI. Microsserviço focado na análise estatística do histórico de atendimentos para detectar desvios e anomalias no tempo médio de resposta.

---

## 3. Papéis e Permissões (RBAC)

| Papel | Responsabilidades e Acesso |
|---|---|
| **Cliente** | Abre novos chamados, escolhe assunto/descrição/prioridade, acompanha o status e troca mensagens exclusivamente nos próprios chamados. Não pode visualizar nem acessar registros de terceiros. |
| **Agente de Suporte** | Visualiza a fila priorizada por proximidade de vencimento do SLA, assume chamados, responde clientes, atualiza status (`aberto`, `em_andamento`, `aguardando_cliente`, `resolvido`) e registra o fechamento. |
| **Administrador / Gestor** | Configura regras de SLA por nível de prioridade, gerencia URLs e segredos de webhooks externos, consulta logs de auditoria e acompanha o dashboard de métricas e anomalias. |

---

## 4. Ciclo de Vida de um Chamado (Exemplo Prático)

1. **Abertura (14:00):** Um cliente abre um chamado com prioridade **Crítica** (*"Checkout retornando erro 500"*).
   - O Laravel consulta a regra de SLA correspondente (ex.: primeira resposta em 15 min, resolução em 2 h) e persiste o chamado com identificador público não sequencial (UUID/ULID) e os timestamps de vencimento calculados.
   - Um evento interno registra a criação na tabela `audit_logs`.
2. **Monitoramento em Segundo Plano (14:12):**
   - Workers em fila (Redis) verificam chamados próximos de estourar o SLA. Sem resposta do agente até o limite de alerta, o sistema dispara uma notificação e, se configurado, envia um **webhook assinado com HMAC-SHA256** para a URL externa.
3. **Primeiro Atendimento (14:25):**
   - Um agente assume o chamado e responde. O status muda para `em_andamento`, o relógio de primeira resposta é encerrado (indicando cumprimento ou violação do SLA) e a transição é gravada na auditoria.
4. **Resolução (15:10):**
   - O chamado é marcado como `resolvido`. O tempo total é consolidado, o cache de métricas no Redis é invalidado para refletir os números atualizados no dashboard e o webhook final de encerramento é enfileirado.

---

## 5. Detecção de Anomalias (Microsserviço Python)

Para não sobrecarregar as requisições transacionais da API principal com cálculos estatísticos, o Laravel envia/expõe resumos agregados ao serviço `analytics-python` (FastAPI).

- **Exemplo:** se a média histórica de resolução de chamados de prioridade **Alta** for de 45 minutos nos últimos 7 dias, mas saltar para 2 horas nas últimas 3 horas, o serviço retorna um JSON sinalizando a anomalia.
- O painel React exibe esse alerta ao gestor no dashboard.

---

## 6. Limites do Escopo (MVP)

Para garantir entrega completa e qualidade técnica dentro do cronograma de 37 dias, o escopo **inclui**:
- Autenticação, autorização granular por papel e proteção contra IDOR/SQLi/Mass Assignment.
- Entidades principais: `users`, `tickets`, `comments`, `sla_rules`, `audit_logs` e `webhooks`.
- Filas (Redis), cache com invalidação inteligente, webhooks com HMAC-SHA256 e idempotência.
- Testes automatizados (Pest e `pytest`), documentação OpenAPI, CI via GitHub Actions e Docker Compose.

O escopo **não inclui** nesta versão:
- Chat em tempo real via WebSocket.
- Upload e processamento de anexos pesados.
- Múltiplos departamentos ou hierarquias complexas de atendimento.
