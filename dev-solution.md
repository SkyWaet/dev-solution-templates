# Техническое решение проекта «Электронный кошелек»

## 1. Введение

«Электронный кошелек» — это концепт распределённой системы для управления балансом пользователей и выполнением финансовых операций (пополнение, переводы). Проект спроектирован с учетом требований к высоким нагрузкам (Highload), обеспечения строгой финансовой консистентности и отказоустойчивости. Архитектура построена на базе Ledger-модели, гарантируя, что источником правды по деньгам является иммутабельный журнал операций, что предотвращает "двойные списания" и обеспечивает надежность даже при сбоях и параллельных запросах.

---

## 2. Глоссарий
| Термин        | Определение |
|---------------|-------------|
| User (Пользователь) | Зарегистрированный клиент системы. |
| Account (Счет/Кошелек) | Учетная запись пользователя, предназначенная для управления денежными средствами. | 
| Balance (Баланс) | Текущее финансовое состояние счёта |
| Ledger (Журнал операций) | Иммутабельный источник правды, хранящий записи всех финансовых транзакций в системе. |
| Idempotency Key (Ключ идемпотентности) | Уникальный идентификатор запроса от клиента, обеспечивающий безопасный повтор операций без риска дублирования. |
| Top-up (Пополнение) | Пополнение счета через внешний платежный сервис. |
| Transfer (Перевод) | Операция списания средств со счета одного пользователя с зачислением другому. |
| Transaction (Транзакция) | Атомарная последовательность операций над балансами. |
| API Gateway (Шлюз API) | Точка входа для всех клиентских запросов. |
| Replica (Реплика) | Копия данных, поддерживаемая для отказоустойчивости и чтения. |
| Consistency (Консистентность) | Свойство, гарантирующее финансовую согласованность состояния данных между репликами и отсутствие аномалий. |

---

## 3. Функциональные требования
Система должна предоставлять следующие функции:
1. **Top-up (Пополнение):** Пополнение счёта через внешнего провайдера (коллбек асинхронный).
2. **Transfer (Перевод):** P2P переводы денег между пользователями системы. Пользователь не может уйти в минус (отсутствие овердрафта).
3. **History & Balance (Просмотр):** Запрос текущего баланса и постраничной истории операций пользователя.

### Архитектурные ограничения и принципы
1. **Ledger as a Source of Truth:** Баланс пользователя опирается на журнал операций (Ledger), который хранит иммутабельную (неизменяемую) историю перемещения средств.
2. **Идемпотентность:** Все конечные точки API, изменяющие баланс, требуют передачи `Idempotency-Key` для защиты от двойных списаний/начислений при сетевых повторах (retries) и дубликатах вебхуков.
3. Система работает только с одной валютой (Российский Рубль).
4. Для упрощения архитектуры не используются механики холдирования (Hold -> Capture) и фоновые сверки транзакций с провайдером (Reconciliation).

---

## 4. Нефункциональные требования
- **Высокие нагрузки (Highload Metric Targets):**
  - Аудитория: 3 млн MAU, 400 тыс DAU.
  - Пиковая нагрузка на запись (операции и коллбеки): до 5 000 RPS.
  - Пиковая нагрузка на чтение (баланс, история): 20 000 – 30 000 RPS (Read-heavy).
- **Надежность и корректность:**
  - Нулевая терпимость к потере подтвержденной операции (гарантия сохранности денег).
  - Устойчивость баланса к состояниям гонки (race conditions) при параллельных запросах.
  - Доступность API: 99.9%.
- **Время отклика (P95 Latency):**
  - Чтение баланса: ≤ 100–150 мс.
  - Инициация транзакции: < 300 мс (не учитывая время ответа внешнего провайдера).

---

## 5. Пользовательские сценарии

### Сценарий: просмотр баланса
1. Пользователь запрашивает баланс своего аккаунта через клиентское приложение.
2. Система возвращает баланс аккаунта пользователя.

### Сценарий: пополнение счёта через банковскую карту

1. Пользователь выбирает пополнение счёта в клиентском приложении и вводит сумму и данные банковской карты.
2. Клиентское приложение отправляет запрос на пополнение в систему.
3. Система проводит операцию в сторонней платежной системе и в случае успеха пополняет баланс пользователя
4. Пользователь видит обновлённый баланс в приложении.

### Сценарий: перевод денег
1. Пользователь A инициирует перевод 100₽ пользователю B.  
2. Система проверяет баланс A.  
3. Если средств достаточно — выполняется транзакция, увеличивающая баланс B и уменьшающая баланс А.  
4. Пользователь B видит пополнение, пользователь А - списание.  

### Сценарий: просмотр истории операций
1. Пользователь запрашивает историю операций через клиентское приложение
2. Система возвращает пользователю историю операций

---

## 6. Модель данных (Data Model & Ledger)

В основе финансовой системы лежит **Ledger (Журнал операций)**. Мы используем модель двойной записи (Double-entry) как наиболее надежный паттерн для финтеха, либо упрощенный Account-based ledger, где каждая транзакция порождает две проводки счета отправителя и получателя (при внутренних переводах) или системного транзитного счета при внешних пополнениях/списаниях.

### 6.1. Основные сущности (Схема БД)

```mermaid
erDiagram
    direction LR
    ACCOUNT {
        id uuid PK
        user_id uuid
        balance decimal "Denormalized for fast read"
        created_at timestamp
        updated_at timestamp
    }
    
    TRANSACTION {
        id uuid PK
        type varchar "TOPUP, TRANSFER"
        status varchar "PENDING, SUCCEEDED, FAILED"
        source_account_id uuid
        target_account_id uuid
        amount decimal
        idempotency_key varchar "UNIQUE INDEX"
        created_at timestamp
    }

    LEDGER_ENTRY {
        id uuid PK
        transaction_id uuid FK
        account_id uuid FK
        amount decimal "Negative if DEBIT, Positive if CREDIT"
        created_at timestamp
    }

    ACCOUNT ||--o{ TRANSACTION : "initiates"
    TRANSACTION ||--|{ LEDGER_ENTRY : "generates"
    ACCOUNT ||--o{ LEDGER_ENTRY : "has"
```

1. **`ACCOUNT`**: Хранит текущий баланс пользователя. Это *денормализованное* значение, которое обновляется синхронно или асинхронно после записи в Ledger. Позволяет быстро отдавать ответ на GET `/balance`.
2. **`TRANSACTION`**: Фиксирует бизнес-смысл операции (списание, пополнение). Статусная модель: `PENDING` (ожидаем провайдера) -> `SUCCEEDED` / `FAILED`.
3. **`LEDGER_ENTRY`**: Финансовые проводки. Для каждой успешной транзакции создается минимум 2 записи (например, -100 со счета A, +100 на счет B). 

### 6.2. Идемпотентность и дедупликация
На таблице `TRANSACTION` создается **Unique Constraint** по полям `(source_account_id, idempotency_key)`. При попытке повторного (retry) запроса от клиента или платформы, база вернёт ошибку дубликата (Duplicate Key Error), и система просто вернет ранее зафиксированный статус операции, избегая "двойного списания".

### 6.3. Шардирование для балансировки нагрузки
При целевой нагрузке (3 млн MAU, 30k RPS SELECT, 5k RPS INSERT) одна реляционная БД (например, PostgreSQL) не справится с I/O в таблице Ledger.
*   **Стратегия распределения**: Round-robin распределение аккаунтов при их создании. Это упрощает добавление новых шардов в будущем по сравнению с классическим hash-шардированием.
*   **Структура `account_id`**: Используется кастомный UUID-v7 like формат. Первые биты, как в спецификации UUIDv7, содержат timestamp для лексикографической сортировки (улучшает индексы B-Tree). В одну из последующих групп бит зашивается (инкапсулируется) **идентификатор физического шарда**, на котором создан аккаунт. 
*   **Роутинг операций**: Любые изменения баланса или истории записей (`LEDGER_ENTRY`) всегда сохраняются на том же сервере, что и сам аккаунт. Для этого приложение (Wallet Service) на этапе роутинга на лету извлекает номер шарда прямо из `account_id` клиента.
*   *Особенность P2P-переводов*: Если переводится сумма между аккаунтами, находящимися на разных физических шардах (разные ID внутри uuid), транзакция должна выполняться с использованием **паттерна 2PC (Two-Phase Commit)** или **Saga / Transactional Outbox**, чтобы гарантировать распределенную консистентность записей.

---

## 7. Архитектура (Highload Architecture)

Архитектура системы построена на микросервисах с акцентом на высокую доступность, быстрое чтение и надежную асинхронную обработку (CQRS и Event-Driven).

Основные компоненты:

1. **API Gateway** — входная точка, обеспечивает роутинг, Rate Limiting (защита от фрода/DDoS) и аутентификацию.
2. **Wallet Service** — основной сервис (Core Domain) для валидации операций, изменения баланса и записи в Ledger.
3. **Payment Provider Adapter** — интеграционный микросервис. Принимает коллбеки (вебхуки) от внешних платёжных шлюзов, нормализует их и перекладывает в очередь (или напрямую вызывает Wallet Service, если синхронно).
4. **History & Analytics Service** — CQRS read-модель. Отдает клиенту историю транзакций, разгружая основную пишущую базу данных.
5. **Sharded Ledger DB (PostgreSQL / CockroachDB)** — кластер транзакционной БД, разбитый на шарды по `account_id`. Содержит иммутабельный источник правды о деньгах.
6. **Balance Cache (Redis Cluster)** — In-Memory кэш для денормализованных балансов. Позволяет мгновенно отвечать на GET `/balance` (выдерживает > 30k RPS) без нагрузки на базу данных.
7. **Message Broker (Kafka)** — обеспечивает асинхронную доставку потока событий: от `Wallet Service` (Ledger-события) в `History Service`, а также используется для асинхронного процессинга коллбеков.

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%    
graph LR
  subgraph Client
    UserApp[Клиентское приложение]
  end
  
  subgraph Gateway
    APIGateway[API Gateway & Rate Limiter]
  end
  
  subgraph Core Services
    WalletService[Wallet Service]
    HistoryService[History Service]
    PaymentAdapter[Payment Provider Adapter]
  end
  
  subgraph Caching & Queues
    RedisCluster[(Balance Cache - Redis)]
    KafkaQueue[[Message Broker - Kafka]]
  end

  subgraph Persistence
    LedgerDB[(Sharded Ledger DB)]
    HistoryDB[(History DB)]
  end
  
  subgraph External
    PaymentProvider[Платёжный провайдер]
  end

  UserApp-->|HTTP|APIGateway
  APIGateway-->|gRPC/HTTP|WalletService
  APIGateway-->|gRPC/HTTP|HistoryService
  PaymentProvider-->|API Webhook|PaymentAdapter
  
  %% Wallet Service interactions
  WalletService-->|Read/Update|RedisCluster
  WalletService-->|Transactions|LedgerDB
  WalletService-->|"Publish events (Outbox)"|KafkaQueue
  
  %% Payment webhooks flow
  PaymentAdapter-->|"Publish normalized callback"|KafkaQueue
  WalletService-->|Initiate Payment|PaymentProvider
  
  %% CQRS History flow
  KafkaQueue-->|Consume CDC/Events|HistoryService
  HistoryService-->|Read/Write|HistoryDB
```

### 7.1. Гарантии доставки и паттерн Transactional Outbox
Для надежной пересылки бизнес-событий в Kafka используется паттерн **Transactional Outbox**. `Wallet Service` в рамках одной атомарной СУБД-транзакции пишет и изменения в Ledger-таблицы, и событие перевода в связанную таблицу `outbox_events`. Затем фоновый процесс (или CDC система типа Debezium) вычитывает эти записи и публикует в `Kafka`. Это даёт гарантию **At-least-once** доставки и защищает от сетевых «разрывов» между БД и Message Broker'ом.

---

## 8. Контракты API и Технические сценарии

### Сценарий: просмотр баланса (Read-Heavy 30k RPS)

1. Клиент отправляет в API Gateway запрос GET /accounts/{accountId}/balance.
2. API Gateway перенаправляет запрос в сервис Wallet Service.
3. Wallet Service обращается к Redis (Balance Cache), чтобы мгновенно получить денормализованный баланс.
4. В случае отсутствия кэша (Cache Miss), актуальный баланс считывается из базы (в идеале вычисляется на основе Ledger DB) и сохраняется в кэш.
5. Запрос возвращается клиенту.

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
sequenceDiagram
  participant Client
  participant APIGateway
  participant WalletService
  participant BalanceCache as Redis (Cache)
  participant LedgerDB

  Client->>APIGateway: GET /accounts/{accountId}/balance
  APIGateway->>WalletService: Получить баланс {accountId}
  WalletService->>BalanceCache: GET balance:{accountId}
  
  alt Cache Hit
    BalanceCache-->>WalletService: Баланс (value)
  else Cache Miss
    WalletService->>LedgerDB: Прочитать баланс (из денормализованной Account)
    LedgerDB-->>WalletService: Баланс (value)
    WalletService->>BalanceCache: SET balance:{accountId} (value, TTL)
  end
  
  WalletService-->>APIGateway: Баланс (value)
  APIGateway-->>Client: 200 OK (balance)
```

### Сценарий: пополнение счёта (Top-up через Webhook)

Для обеспечения надежности и P95 Latency < 300ms для инициации операции используется асинхронное зачисление средств:
1. Клиент запрашивает пополнение (POST /topups) с ключом идемпотентности.
2. Wallet Service создает запись в БД (статус `PENDING`) и инициирует платеж у провайдера.
3. Клиент получает статус инициации (200 OK pending) и Payment URL.
4. При успешной оплате провайдер присылает асинхронный Webhook.
5. Payment Provider Adapter нормализует коллбек и отправляет в Kafka.
6. Wallet Service, как консьюмер топика, обрабатывает вебхук идемпотентно и совершает проводку двойной записи в Ledger DB, переводя статус в `SUCCEEDED`. Кэш баланса сбрасывается.

```mermaid
sequenceDiagram
  participant Client
  participant Gateway as API Gateway
  participant Wallet as Wallet Service
  participant Ledger as Ledger DB
  participant PaymentProvider as Payment Provider
  participant Adapter as Payment Adapter
  participant Kafka as Kafka
  
  Client->>Gateway: POST /topups (amount, Idempotency-Key)
  Gateway->>Wallet: Инициация пополнения
  Wallet->>Ledger: INSERT transaction (status=PENDING)
  Wallet->>PaymentProvider: Создать платеж (amount)
  PaymentProvider-->>Wallet: payment_url / payment_id
  Wallet-->>Client: 200 OK (status=PENDING, checkout_url)
  
  note over Client, PaymentProvider: Пользователь оплачивает на стороне провайдера...
  
  PaymentProvider->>Gateway: Webhook (payment_id, status=SUCCESS)
  Gateway->>Adapter: Обработать webhook
  Adapter->>Kafka: Publish Normalized PayEvent
  Kafka->>Wallet: Consume PayEvent
  
  Wallet->>Ledger: UPDATE transaction (status=SUCCEEDED)
  Wallet->>Ledger: INSERT ledger_entries (+amount)
  note over Wallet, Ledger: Транзакция БД + Transactional Outbox
  Wallet-->>Adapter: ACK (OK)
```

### Сценарий: выполнение P2P перевода

Перевод — это синхронная операция, требующая гарантии защиты от двойного списания (race condition), поэтому требует блокировок СУБД на уровне строки.
1. Шлюз валидирует запрос клиента и направляет в Wallet Service.
2. Wallet Service открывает системную транзакцию (`BEGIN`).
3. Берется блокировка `SELECT FOR UPDATE` на счет отправителя, проверяется достаточность средств.
4. Вносятся изменения: запись в `TRANSACTION`, 2 проводки в `LEDGER_ENTRY`, денормализованные обновления балансов счетов A и B. Также пишется Outbox-событие в `outbox_events`. Транзакция коммитится (COMMIT).
5. Кэш сбрасывается. Успех отдается пользователю.

```mermaid
sequenceDiagram
  participant Client
  participant Gateway as API Gateway
  participant Wallet as Wallet Service
  participant Ledger as Ledger DB
  participant Redis as Balance Cache
  participant Kafka as Kafka (Outbox)
  participant History as History Service

  Client->>Gateway: POST /transfers (toAccountId, amount, Idempotency-Key)
  Gateway->>Wallet: Запрос перевода
  
  Wallet->>Ledger: BEGIN TRANSACTION
  Wallet->>Ledger: SELECT account_A FOR UPDATE (Проверка баланса)
  Wallet->>Ledger: INSERT transaction (SUCCEEDED)
  Wallet->>Ledger: INSERT ledger_entries (A: -amount, B: +amount)
  Wallet->>Ledger: UPDATE accounts balance
  Wallet->>Ledger: INSERT outbox_event (TransferCreated)
  Ledger-->>Wallet: COMMIT
  
  Wallet->>Redis: Invalidate/Update Cache: A and B
  Wallet-->>Client: 200 OK / 201 Created
  
  note over Wallet, History: Асинхронный CQRS / Outbox flow
  Wallet->>Kafka: CDC / Outbox Relay -> Publish Event
  Kafka->>History: Consume Transfer Event
  History->>HistoryDB: Обогащение и сохранение
```

### Сценарий: просмотр истории (CQRS Read Model)
Для снятия нагрузки с транзакционной базы история читается из аналитической.
1. Пользователь запрашивает свою историю (используя cursor-based пагинацию).
2. Запрос уходит в History Service, который оптимизирован для сложных WHERE выборок.
3. Отдается список операций.

```mermaid
sequenceDiagram
  participant Client
  participant APIGateway
  participant History as History Service
  participant HistoryDB

  Client->>APIGateway: GET /transactions?limit=10&cursor={cursor}
  APIGateway->>History: Запрос операций
  History->>HistoryDB: SELECT * FROM transactions WHERE account_id={...}
  HistoryDB-->>History: Список операций
  History-->>APIGateway: (transactions, next_cursor)
  APIGateway-->>Client: 200 OK
```
