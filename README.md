# Helpdesk SLA Hub — Retorno Dev 2027

> **Período:** 27/12/2026 a 01/02/2027 (37 dias consecutivos)  
> **Projeto Principal:** Sistema de Chamados (Helpdesk) com controle de prazos (SLA), alertas automáticos em segundo plano e detecção de anomalias.  
> **Stack:** Python (FastAPI) · PHP 8.3+ / Laravel · JavaScript / TypeScript (React) · MySQL · Redis · Docker

## Como as 3 tecnologias se conectam no projeto

- **React + TypeScript (Front-end):** Interface onde clientes abrem chamados e o suporte filtra, responde e acompanha gráficos de prazos.
- **PHP / Laravel + MySQL + Redis (Back-end principal):** Regras de negócio, autenticação, permissões (Admin/Suporte/Cliente), cálculo de SLA e disparo de alertas/webhooks via filas.
- **Python / FastAPI (Microsserviço de Analytics):** Lê o histórico de atendimentos e sinaliza anomalias (ex.: aumento repentino no tempo médio de resposta).

## Regras de Execução

1. **Zero código pronto:** consulte documentação oficial, escreva na mão e leia o stack trace ao errar.
2. **Commits diários:** pelo menos 1 commit por dia no padrão Conventional Commits (`feat`, `fix`, `refactor`, `test`, `docs`).
3. **Escopo controlado:** primeiro faça funcionar (MVP), depois refine. Se travar, entregue a menor parte funcional e registre o gargalo.

## Estrutura do Repositório

```text
helpdesk-sla-hub/
├── README.md
├── .gitignore
├── challenges/          # Desafios pequenos de aquecimento (Python / PHP / JS)
├── api-laravel/         # Back-end principal (Laravel, MySQL, Redis, Pest)
├── web-react/           # Front-end (React + Vite + TypeScript)
├── analytics-python/    # Microsserviço FastAPI de análise de SLA
└── docker-compose.yml   # Orquestração completa da stack
```

---

## Fase 1 — Lógica, Dados & Aquecimento (Dias 01 a 07 | Python + SQL)
*Desafios pequenos que treinam raciocínio e preparam a base de dados do Helpdesk.*

- [ ] **Dia 01 — 27/12 (Dom):** Validador de CPF/CNPJ do zero em Python + testes com `pytest`.
- [ ] **Dia 02 — 28/12 (Seg):** Parser de logs HTTP linha a linha (streaming) para achar erros `4xx/5xx` e rotas lentas.
- [ ] **Dia 03 — 29/12 (Ter):** Rate Limiter em memória (*Sliding Window* ou *Token Bucket*).
- [ ] **Dia 04 — 30/12 (Qua):** `LRU Cache` em O(1) feito na mão (dicionário + lista duplamente ligada).
- [ ] **Dia 05 — 31/12 (Qui):** Script assíncrono (`asyncio` + `httpx`) testando múltiplas URLs com limite de concorrência e *retry*.
- [ ] **Dia 06 — 01/01 (Sex):** Modelagem do banco do Helpdesk (`users`, `tickets`, `comments`, `sla_rules`) + script Python gerando 5.000 chamados + análise de queries com `EXPLAIN`.
- [ ] **Dia 07 — 02/01 (Sáb):** Refatoração com `typing` + validação com Pydantic v2 no código da semana.

## Fase 2 — Base Web por Baixo dos Panos (Dias 08 a 15 | PHP 8.3+ puro)
*Entender na mão o que o Laravel faz automaticamente.*

- [ ] **Dia 08 — 03/01 (Dom):** Autoload PSR-4 + mini *DI Container* usando `ReflectionClass`.
- [ ] **Dia 09 — 04/01 (Seg):** Roteador HTTP puro (`GET`, `POST`, `PUT`, `DELETE`, rotas dinâmicas `/tickets/{id}`).
- [ ] **Dia 10 — 05/01 (Ter):** Camada PDO segura + transações atômicas (`SELECT ... FOR UPDATE`).
- [ ] **Dia 11 — 06/01 (Qua):** Padrões `Strategy` + `Factory` para calcular prazo de SLA por prioridade (Baixa, Média, Alta, Crítica).
- [ ] **Dia 12 — 07/01 (Qui):** Geração e validação de JWT na mão (HMAC-SHA256 + expiração + `hash_equals`).
- [ ] **Dia 13 — 08/01 (Sex):** Mini-API REST de Tickets em PHP puro juntando os dias anteriores.
- [ ] **Dia 14 — 09/01 (Sáb):** Auditoria OWASP na própria API (SQLi, Mass Assignment, IDOR).
- [ ] **Dia 15 — 10/01 (Dom):** Dockerizar essa API (Nginx + PHP-FPM + MySQL).

## Fase 3 — O Cérebro do Helpdesk (Dias 16 a 26 | Laravel)
*Construção da API oficial do projeto em nível de produção.*

- [ ] **Dia 16 — 11/01 (Seg):** Setup do `api-laravel/` em camadas (`FormRequests`, `Services/Actions`, `API Resources`).
- [ ] **Dia 17 — 12/01 (Ter):** Migrations definitivas com chaves estrangeiras, índices, `softDeletes` e UUID/ULID.
- [ ] **Dia 18 — 13/01 (Qua):** Autenticação com Sanctum + permissões por papel via `Policies`/`Gates`.
- [ ] **Dia 19 — 14/01 (Qui):** CRUD de Chamados e Comentários com filtros, ordenação segura e paginação por cursor.
- [ ] **Dia 20 — 15/01 (Sex):** Eliminação de problema N+1 no Eloquent (`with()`, `select()`, checagem de queries).
- [ ] **Dia 21 — 16/01 (Sáb):** Filas (Queues) com Redis para enviar alerta quando um chamado estiver perto de vencer o SLA.
- [ ] **Dia 22 — 17/01 (Dom):** Events & Listeners gravando histórico imutável de auditoria (`audit_logs`).
- [ ] **Dia 23 — 18/01 (Seg):** Webhooks de saída assinados com HMAC-SHA256 + proteção de idempotência (`Idempotency-Key`).
- [ ] **Dia 24 — 19/01 (Ter):** Endpoint de métricas/resumo de chamados com cache no Redis e invalidação automática.
- [ ] **Dia 25 — 20/01 (Qua):** Testes automatizados com Pest (`Feature` e `Unit`, `Queue::fake()`, `Event::fake()`).
- [ ] **Dia 26 — 21/01 (Qui):** Documentação interativa OpenAPI/Swagger + endpoint `/api/health`.

## Fase 4 — A Interface do Usuário (Dias 27 a 32 | JS / TypeScript + React)
*Dar cara real ao sistema consumindo a API Laravel.*

- [ ] **Dia 27 — 22/01 (Sex):** Desafios em JS puro: implementar `debounce`, `throttle` e `fetch` com retry + `AbortController`.
- [ ] **Dia 28 — 23/01 (Sáb):** Setup do `web-react/` (Vite + TypeScript + `axios` com interceptors para token e erro `401`).
- [ ] **Dia 29 — 24/01 (Dom):** Tela de Login, sessão e rotas protegidas.
- [ ] **Dia 30 — 25/01 (Seg):** Listagem de chamados com busca, paginação e filtros salvos na URL.
- [ ] **Dia 31 — 26/01 (Ter):** Formulário de abertura e edição de chamado integrando erros `422` do Laravel.
- [ ] **Dia 32 — 27/01 (Qua):** Painel com cards e gráficos simples (chamados abertos, vencidos e tempo médio de resposta).

## Fase 5 — Analytics Python, Docker & Deploy (Dias 33 a 37 | Tudo Integrado)

- [ ] **Dia 33 — 28/01 (Qui):** Criar o serviço `analytics-python/` (FastAPI) que analisa tempos de resposta e retorna anomalias em JSON para o Laravel.
- [ ] **Dia 34 — 29/01 (Sex):** `docker-compose.yml` unificando tudo (Nginx, Laravel, Worker, MySQL, Redis, FastAPI e React).
- [ ] **Dia 35 — 30/01 (Sáb):** CI no GitHub Actions rodando testes Pest, build TypeScript e `pytest`.
- [ ] **Dia 36 — 31/01 (Dom):** Deploy em produção (VPS/Cloud) com HTTPS e worker de fila ativo.
- [ ] **Dia 37 — 01/02 (Seg):** `README` final de portfólio com diagrama simples, prints/GIF e link no ar; atualizar LinkedIn e currículo.
