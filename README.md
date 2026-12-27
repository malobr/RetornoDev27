# Retorno Dev 2027 — Plano Intensivo de 37 Dias (Nível de Mercado)

> **Período:** 27/12/2026 a 01/02/2027 (37 dias consecutivos, sem exceções)  
> **Foco:** PHP/Laravel (Core), JavaScript/TypeScript + React (Front-end), Python (Automação & Microsserviço), Docker, MySQL, Redis e Testes.  
> **Objetivo:** Voltar ao mercado de desenvolvimento com portfólio auditável, domínio de arquitetura real e histórico consistente de commits.

## Regras de Execução

1. **Zero código pronto copiado:** consulte documentação oficial, escreva na mão, depure erros lendo o stack trace.
2. **Um commit por dia, no mínimo:** siga o padrão Conventional Commits (`feat`, `fix`, `refactor`, `test`, `docs`).
3. **Definition of Done (DoD):** o dia só conta como concluído quando o código rodar localmente, o checklist estiver marcado `[x]` e o `push` tiver subido para o GitHub.
4. **Sem pulo de etapa:** se travar em um dia, reduza o escopo mínimo funcional, mas entregue e anote o gargalo no `dia-XX/README.md`.

## Estrutura do Repositório

```text
retorno-dev-2027/
├── README.md
├── .gitignore
├── 01-fundamentos-e-algoritmos/   # Dias 01–07 (Python & Lógica de Entrevista)
├── 02-php-core-poo-sql/           # Dias 08–15 (PHP 8.3+ puro, PDO, HTTP, Arquitetura)
├── 03-laravel-producao/           # Dias 16–26 (API REST, Queues, Cache, Testes, Docker)
├── 04-frontend-js-ts-react/       # Dias 27–32 (ES6+, TypeScript, React, Consumo de API)
└── 05-projeto-final-deploy/       # Dias 33–37 (Integração Python + Laravel + React + CI/CD)
```

---

## Fase 1 — Fundamentos de Mercado & Algoritmos (Dias 01 a 07)
*Objetivo: destravar raciocínio algorítmico, complexidade de tempo/espaço e Python moderno sem depender de frameworks.*

- [ ] **Dia 01 — 27/12/2026 (Dom)** | **Validador & Normalizador de Documentos**  
  Implemente em Python um validador de CPF/CNPJ sem regex pronto de biblioteca: limpe entrada, valide dígitos verificadores e rejeite sequências repetidas. Adicione testes com `pytest` cobrindo casos inválidos e de borda.
- [ ] **Dia 02 — 28/12/2026 (Seg)** | **Parser de Logs HTTP (Streaming)**  
  Leia um arquivo de log no formato Nginx/Apache linha a linha (sem carregar o arquivo inteiro na RAM). Gere um relatório com: Top 10 IPs, contagem por Status Code (`2xx`, `4xx`, `5xx`) e rotas mais lentas.
- [ ] **Dia 03 — 29/12/2026 (Ter)** | **Rate Limiter em Memória (Algorithm Challenge)**  
  Implemente um limitador de requisições por IP usando a estratégia *Sliding Window* ou *Token Bucket* em Python puro. Deve suportar expiração de janela e retornar o tempo de espera (`retry_after`).
- [ ] **Dia 04 — 30/12/2026 (Qua)** | **Estruturas de Dados: LRU Cache do Zero**  
  Implemente uma classe `LRUCache(capacidade)` com operações `get(key)` e `put(key, value)` em complexidade $O(1)$ usando dicionário + lista duplamente ligada (sem usar `OrderedDict`).
- [ ] **Dia 05 — 31/12/2026 (Qui)** | **Concorrência & Consumo de API Assíncrono**  
  Usando `asyncio` + `httpx`, faça um script que consulte 20 URLs simultaneamente com limite de concorrência (`Semaphore`), *timeout* configurável e *retry* com *exponential backoff* em erros `5xx`.
- [ ] **Dia 06 — 01/01/2027 (Sex)** | **SQL Avançado & Otimização (MySQL)**  
  Crie um schema de e-commerce (`users`, `orders`, `order_items`, `products`), popule com pelo menos 5.000 registros fictícios via script Python e escreva 5 queries com `JOIN`, `GROUP BY`, `HAVING` e subqueries. Analise uma query lenta com `EXPLAIN` e otimize usando índice composto.
- [ ] **Dia 07 — 02/01/2027 (Sáb)** | **Revisão & Refatoração da Fase 1**  
  Adicione tipagem estática (`typing`) e validação com `Pydantic v2` no parser de logs do Dia 02. Documente no `README` da Fase 1 a complexidade Big-O de cada solução.

---

## Fase 2 — PHP 8.3+ Puro, POO, HTTP & Arquitetura (Dias 08 a 15)
*Objetivo: dominar o que existe por baixo do Laravel para não ser apenas "usuário de framework".*

- [ ] **Dia 08 — 03/01/2027 (Dom)** | **Autoload PSR-4 & Mini Container de Dependências**  
  Configure `composer.json` com autoload PSR-4 e escreva um *Dependency Injection Container* simples em PHP capaz de resolver classes com dependências no construtor via `ReflectionClass`.
- [ ] **Dia 09 — 04/01/2027 (Seg)** | **Roteador HTTP do Zero**  
  Construa um mini-router PHP que suporte `GET`, `POST`, `PUT`, `DELETE`, parâmetros dinâmicos na URL (ex.: `/users/{id}`) e retorno padronizado em JSON com status HTTP corretos.
- [ ] **Dia 10 — 05/01/2027 (Ter)** | **PDO Seguro & Transações Atômicas**  
  Implemente uma classe de transferência financeira entre contas usando `PDO` + *Prepared Statements* e transações (`beginTransaction`, `commit`, `rollBack`) com bloqueio de linha (`SELECT ... FOR UPDATE`) para evitar *race condition*.
- [ ] **Dia 11 — 06/01/2027 (Qua)** | **Design Patterns Práticos: Strategy + Factory**  
  Modele um módulo de cálculo de frete/pagamento onde adicionar um novo provedor (ex.: Pix, Cartão, Boleto) não exija alterar código existente (princípio Aberto/Fechado — OCP).
- [ ] **Dia 12 — 07/01/2027 (Qui)** | **Autenticação JWT Manual (Sem Pacotes Externos)**  
  Implemente geração e validação de tokens JWT (header, payload, assinatura HMAC-SHA256) com checagem de expiração (`exp`) e proteção contra *timing attacks* (`hash_equals`).
- [ ] **Dia 13 — 08/01/2027 (Sex)** | **CRUD Completo em PHP Puro (API REST)**  
  Junte o roteador (Dia 09), o container (Dia 08) e o PDO (Dia 10) em uma API REST de Gestão de Chamados/Tickets com validação de entrada e tratamento global de exceções.
- [ ] **Dia 14 — 09/01/2027 (Sáb)** | **Segurança Web Aplicada (OWASP Top 10)**  
  Audite a própria API do Dia 13: blinde contra SQL Injection, Mass Assignment, IDOR (usuário A acessando ticket do usuário B) e adicione rate limiting básico.
- [ ] **Dia 15 — 10/01/2027 (Dom)** | **Dockerização do Ambiente PHP + MySQL**  
  Escreva um `Dockerfile` (PHP-FPM) e um `docker-compose.yml` com Nginx + PHP + MySQL rodando a API do Dia 13 com um único comando `docker compose up -d`.

---

## Fase 3 — Laravel em Nível de Produção (Dias 16 a 26)
*Objetivo: construir o núcleo da plataforma principal (**Hub de Gestão de Tarefas & SLA / Webhook Engine**).*

- [ ] **Dia 16 — 11/01/2027 (Seg)** | **Bootstrap & Arquitetura em Camadas**  
  Suba a API Laravel dockerizada (Nginx, PHP, MySQL, Redis, Mailpit). Estruture o projeto separando Controllers enxutos, `FormRequests`, `Actions/Services`, `DTOs` e `API Resources`.
- [ ] **Dia 17 — 12/01/2027 (Ter)** | **Modelagem Relacional & Migrations Avançadas**  
  Crie migrations com chaves estrangeiras, índices, `softDeletes` e UUID/ULID como identificadores públicos (para evitar enumeração de IDs).
- [ ] **Dia 18 — 13/01/2027 (Qua)** | **Autenticação & Autorização Granular**  
  Implemente login/logout/refresh via **Laravel Sanctum** e controle de acesso por papéis/permissões usando `Policies` e `Gates` (ex.: Admin, Operador, Viewer).
- [ ] **Dia 19 — 14/01/2027 (Qui)** | **CRUD Avançado com Filtros, Ordenação e Paginação**  
  Crie endpoints com busca dinâmica, múltiplos filtros combinados, ordenação segura (whitelist de colunas) e paginação por cursor (*cursor pagination*).
- [ ] **Dia 20 — 15/01/2027 (Sex)** | **Eliminando Problema N+1 & Performance de Eloquent**  
  Identifique queries duplicadas usando `DB::listen` ou Debugbar/Telescope. Otimize com `with()`, `select()` específico e adicione testes que garantam o limite máximo de queries por endpoint.
- [ ] **Dia 21 — 16/01/2027 (Sáb)** | **Filas (Queues), Redis & Processamento Assíncrono**  
  Configure worker do Redis e crie Jobs com *tries*, *backoff* exponencial e tratamento de falha (`failed()`) para envio de notificações e geração de relatórios em CSV.
- [ ] **Dia 22 — 17/01/2027 (Dom)** | **Events, Listeners & Trilha de Auditoria**  
  Dispare eventos de domínio (`TicketStatusChanged`, `PaymentConfirmed`) e grave automaticamente um log de auditoria imutável (`audit_logs`) com autor, estado anterior e novo estado em JSON.
- [ ] **Dia 23 — 18/01/2027 (Seg)** | **Webhooks de Saída com Assinatura HMAC & Idempotência**  
  Implemente um sistema onde clientes cadastram URLs de webhook. Dispare payloads via Queue assinados com HMAC-SHA256 e adicione chave de idempotência (`Idempotency-Key`) em endpoints de criação crítica.
- [ ] **Dia 24 — 19/01/2027 (Ter)** | **Estratégia de Cache com Redis**  
  Implemente cache para dashboards/listagens pesadas com invalidação inteligente via Observers/Events quando registros forem criados, atualizados ou removidos.
- [ ] **Dia 25 — 20/01/2027 (Qua)** | **Testes Automatizados com Pest (Feature & Unit)**  
  Escreva testes cobrindo autenticação, autorização (403), validação (422), fluxo feliz (200/201), disparo de Jobs (`Queue::fake()`) e eventos (`Event::fake()`). Meta: cobertura acima de 80% no módulo core.
- [ ] **Dia 26 — 21/01/2027 (Qui)** | **Documentação OpenAPI / Swagger & Health Check**  
  Gere a documentação interativa da API (Scramble ou L5-Swagger) e crie um endpoint `/api/health` verificando conexão real com MySQL e Redis.

---

## Fase 4 — JavaScript Moderno, TypeScript & React (Dias 27 a 32)
*Objetivo: construir uma interface rápida, tipada e resiliente consumindo a API Laravel.*

- [ ] **Dia 27 — 22/01/2027 (Sex)** | **JavaScript Assíncrono & Manipulação de Dados (ES6+)**  
  Sem React ainda: resolva 3 desafios reais em JS — implementar `debounce`, `throttle` e uma função de retry para `fetch` usando `Promise`, `async/await` e `AbortController`.
- [ ] **Dia 28 — 23/01/2027 (Sáb)** | **Setup React + Vite + TypeScript & Client HTTP**  
  Configure o projeto front-end, defina interfaces TypeScript espelhando os `API Resources` do Laravel e configure `axios` com interceptors para injetar token e tratar `401` (redirecionamento para login).
- [ ] **Dia 29 — 24/01/2027 (Dom)** | **Fluxo de Autenticação & Rotas Protegidas**  
  Crie tela de Login, persistência segura de sessão, proteção de rotas privadas e tratamento claro de mensagens de erro vindas do back-end (422 e 401).
- [ ] **Dia 30 — 25/01/2027 (Seg)** | **Listagem Profissional com Filtros na URL**  
  Implemente a tabela principal com paginação, busca com *debounce* e filtros sincronizados com a *query string* da URL (compartilhar o link mantém exatamente o mesmo filtro).
- [ ] **Dia 31 — 26/01/2027 (Ter)** | **Formulários Complexos & Optimistic UI**  
  Construa o modal/página de criação e edição com validação client-side sincronizada com erros do Laravel (`422`), estados de *loading/disabled* e feedback visual via toast.
- [ ] **Dia 32 — 27/01/2027 (Qua)** | **Dashboard em Tempo Real & Polling Inteligente**  
  Crie cards e gráfico de métricas (volume por status, tempo médio de resolução, fila de webhooks) consumindo o endpoint cacheado em Redis.

---

## Fase 5 — Integração Python, CI/CD & Deploy de Produção (Dias 33 a 37)
*Objetivo: entregar o sistema rodando de verdade na nuvem, pronto para mandar o link no currículo e entrevistas.*

- [ ] **Dia 33 — 28/01/2027 (Qui)** | **Microsserviço / Worker de Analytics em Python (FastAPI)**  
  Crie um serviço pequeno em FastAPI que recebe lotes de dados (ou lê eventos) e gera análise estatística / detecção de anomalias de SLA em JSON, integrado via HTTP interno com a API Laravel.
- [ ] **Dia 34 — 29/01/2027 (Sex)** | **Orquestração Completa com Docker Compose**  
  Suba a stack inteira (Nginx, Laravel API, Queue Worker, Scheduler, MySQL, Redis, FastAPI e Front-end React) com *healthchecks*, volumes persistentes e `.env.example` completo.
- [ ] **Dia 35 — 30/01/2027 (Sáb)** | **Pipeline CI com GitHub Actions**  
  Configure `.github/workflows/ci.yml` para rodar automaticamente a cada *push* ou *Pull Request*: lint/análise estática (PHPStan/Pint), testes Pest do Laravel, build do TypeScript/React e testes `pytest` do Python.
- [ ] **Dia 36 — 31/01/2027 (Dom)** | **Deploy em Produção & Observabilidade**  
  Faça o deploy da aplicação em VPS/cloud com HTTPS ativo, variáveis de ambiente protegidas, supervisor/container para manter o worker da fila vivo e teste ponta a ponta de criação de registro até entrega de webhook.
- [ ] **Dia 37 — 01/02/2027 (Seg)** | **Showcase de Empregabilidade & Entrevista Simulada**  
  Escreva o `README` final do projeto com: diagrama de arquitetura, instruções de setup em 3 comandos, decisões técnicas (por que Redis, por que filas, como resolveu N+1), GIF/prints da interface e link de produção. Atualize LinkedIn e currículo com o projeto.

---

## Checklist Semanal de Progresso

| Semana | Dias | Meta Principal | Status |
|---|---|---|---|
| Semana 1 | 01 – 07 | Lógica avançada, Big-O, Python assíncrono & SQL | `[ ]` |
| Semana 2 | 08 – 15 | PHP 8.3+ puro, DI Container, JWT, OWASP & Docker | `[ ]` |
| Semana 3 | 16 – 22 | API Laravel, Sanctum, Policies, Queues & Events | `[ ]` |
| Semana 4 | 23 – 29 | Webhooks, Redis Cache, Pest, OpenAPI & React Auth | `[ ]` |
| Semana 5 | 30 – 37 | Front-end completo, FastAPI, GitHub Actions & Deploy | `[ ]` |
