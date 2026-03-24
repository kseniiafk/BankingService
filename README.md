<img width="1420" height="661" alt="image" src="https://github.com/user-attachments/assets/5aea8407-00d7-48d5-8784-7351db4e6ebd" />
<img width="1231" height="656" alt="image" src="https://github.com/user-attachments/assets/7bb16323-a198-4572-ba3c-4e4c51812a97" />
<img width="1273" height="595" alt="image" src="https://github.com/user-attachments/assets/c908f716-8e02-4d21-8fca-a8b37210497b" />

# Secure Banking Service — CoreWCF с JWT-аутентификацией и ролевой авторизацией

## Описание

Сервис управления банковскими счетами на базе CoreWCF. Реализована JWT-аутентификация, ролевая авторизация (Client, Operator, Administrator), поддержка протоколов HTTP и TCP, а также аудит всех операций.

## Структура проекта

    BankingService.sln
    ├── Contracts/                  — контракты данных и служб
    │   ├── BankAccount.cs          — [DataContract] банковский счёт
    │   ├── Transaction.cs          — [DataContract] транзакция
    │   ├── AuthToken.cs            — [DataContract] JWT-токен
    │   └── IBankService.cs         — [ServiceContract] интерфейс службы
    ├── BankingService/             — серверное приложение (ASP.NET Core + CoreWCF)
    │   ├── Program.cs              — настройка хоста, HTTP и TCP эндпоинтов
    │   ├── BankServiceImpl.cs      — реализация службы с авторизацией и аудитом
    │   └── Security/
    │       ├── JwtHelper.cs        — генерация/валидация JWT (HMAC-SHA256)
    │       └── UserStore.cs        — хранилище пользователей и ролей
    ├── ClientApp/                  — клиент с ролью Client
    ├── OperatorApp/                — клиент с ролью Operator
    └── AdminApp/                   — клиент с ролью Administrator (HTTP + TCP)

## Контракт службы

    [ServiceContract]
    public interface IBankService
    {
        string GetServiceInfo();                                          // Публичный
        AuthToken Authenticate(string username, string password);         // Аутентификация
        AuthToken RefreshToken(string token);                             // Обновление токена
        BankAccount GetMyAccount(string token);                           // Client+
        List<BankAccount> GetAllAccounts(string token);                   // Operator, Admin
        bool BlockAccount(string token, string accountNumber, bool block);// Admin only
        List<Transaction> GetMyTransactions(string token, DateTime from, DateTime to); // Client+
    }

## Система безопасности

### JWT-аутентификация

- Токен выдаётся методом `Authenticate(username, password)`
- Формат: `header.payload.signature` (HMAC-SHA256)
- Срок действия: 2 часа
- Передаётся как параметр SOAP-метода (работает через HTTP и TCP)

### Ролевая авторизация

| Роль | GetServiceInfo | Authenticate | GetMyAccount | GetMyTransactions | GetAllAccounts | BlockAccount |
|------|----------------|--------------|--------------|-------------------|----------------|--------------|
| Anonymous | + | + | - | - | - | - |
| Client | + | + | + | + | - | - |
| Operator | + | + | + | + | + | - |
| Administrator | + | + | + | + | + | + |

### Пользователи для тестирования

| Логин | Пароль | Роль |
|-------|--------|------|
| client | client123 | Client |
| operator | oper123 | Operator |
| admin | admin123 | Administrator |

### Аудит

Все операции фиксируются на сервере: указывается, кто, когда и какое действие выполнил, включая попытки несанкционированного доступа.

## Эндпоинты

| Протокол | Binding | Адрес |
|----------|--------|-------|
| HTTP | BasicHttpBinding | `http://localhost:5000/BankService/http` |
| TCP | NetTcpBinding | `net.tcp://localhost:8090/BankService/tcp` |
| WSDL | Metadata | `http://localhost:5000/BankService/http?wsdl` |

## Запуск

### Требования

- .NET 8.0 SDK

### 1. Сборка

    dotnet build

### 2. Запуск сервиса

    dotnet run --project BankingService

### 3. Запуск клиентов (в отдельных терминалах)

    dotnet run --project ClientApp      # Клиент (Client)
    dotnet run --project OperatorApp    # Оператор (Operator)
    dotnet run --project AdminApp       # Администратор (Administrator)

## Примеры работы

### Запуск сервиса

    === Secure Banking Service ===
    HTTP endpoint: http://localhost:5000/BankService/http
    TCP endpoint:  net.tcp://localhost:8090/BankService/tcp
    Users: client/client123, operator/oper123, admin/admin123

### ClientApp (роль: Client)

    === CLIENT APP (Role: Client) ===

    --- GetServiceInfo (public, no auth) ---
      Secure Bank Service v2.0 | JWT Auth | Roles: Client, Operator, Administrator

    --- Authenticate (client / client123) ---
      Token received! Expires: 13:32:58
      Roles: Client

    --- GetMyAccount ---
      Account: ACC004
      Balance: 50000 EUR
      Blocked: True

    --- GetMyTransactions (last 30 days) ---
      Found 3 transactions:
        #1: ACC001 -> ACC002 | 5000 | Перевод за услуги
        #2: ACC003 -> ACC001 | 15000 | Возврат средств
        #3: ACC001 -> ACC004 | 2000 | Пополнение EUR счёта

    --- GetAllAccounts (should FAIL - Client has no access) ---
      ACCESS DENIED (expected): Access denied. Required roles: Operator, Administrator. Your roles: Client

    --- BlockAccount (should FAIL - Client has no access) ---
      ACCESS DENIED (expected): Access denied. Required roles: Administrator. Your roles: Client

    --- RefreshToken ---
      New token received! Expires: 13:32:58

### OperatorApp (роль: Operator)

    === OPERATOR APP (Role: Operator) ===

    --- Authenticate (operator / oper123) ---
      Token received! Roles: Operator

    --- GetAllAccounts (Operator has access) ---
      Total accounts: 4
        ACC004 |        50000 EUR | Owner: client | Blocked: True
        ACC003 |      1000000 USD | Owner: admin | Blocked: False
        ACC002 |       320000 RUB | Owner: operator | Blocked: False
        ACC001 |       150000 RUB | Owner: client | Blocked: False

    --- GetMyAccount ---
      My account: ACC002, Balance: 320000 RUB

    --- BlockAccount (should FAIL - Operator has no access) ---
      ACCESS DENIED (expected): Access denied. Required roles: Administrator. Your roles: Operator

### AdminApp (роль: Administrator, HTTP + TCP)

    === ADMIN APP (Role: Administrator) ===

    --- Authenticate via HTTP (admin / admin123) ---
      [14:33:10] Authenticated OK. Roles: Administrator

    --- GetAllAccounts via HTTP ---
      [14:33:10] Retrieved 4 accounts via HTTP
        ACC004 |        50000 EUR | Owner: client | Blocked: True
        ACC003 |      1000000 USD | Owner: admin | Blocked: False

    --- BlockAccount ACC001 (block=true) via HTTP ---
      [14:33:10] BLOCKED ACC001 via HTTP

    --- GetAllAccounts via TCP (verify block) ---
      [14:33:12] Retrieved 4 accounts via TCP
        ACC001 Blocked = True (expected: True)

    --- UnblockAccount ACC001 (block=false) via TCP ---
      [14:33:12] UNBLOCKED ACC001 via TCP

    === PERFORMANCE COMPARISON: HTTP vs TCP ===
      [14:33:12] HTTP: 50 calls in 26 ms (0.5 ms/call)
      [14:33:12] TCP:  50 calls in 14 ms (0.3 ms/call)

    === ADMIN ACTION JOURNAL ===
      [14:33:10] Authenticated OK. Roles: Administrator
      [14:33:10] Retrieved 4 accounts via HTTP
      [14:33:10] BLOCKED ACC001 via HTTP
      [14:33:12] Retrieved 4 accounts via TCP
      [14:33:12] UNBLOCKED ACC001 via TCP
      [14:33:12] UNBLOCKED ACC004 via HTTP
      [14:33:12] HTTP: 50 calls in 26 ms (0.5 ms/call)
      [14:33:12] TCP:  50 calls in 14 ms (0.3 ms/call)
      [14:33:12] Token refreshed, expires: 13:33:12

### Серверный аудит-лог (фрагмент)

    AUDIT: [2026-03-23 11:32:58] Anonymous -> GetServiceInfo()
    AUDIT: [2026-03-23 11:32:58] client [roles=Client] -> Authenticate() OK
    AUDIT: [2026-03-23 11:32:58] client -> GetMyAccount() => ACC004
    AUDIT: [2026-03-23 11:32:58] ACCESS DENIED: client [roles=Client] tried to access [Operator,Administrator]
    AUDIT: [2026-03-23 11:33:05] operator [roles=Operator] -> Authenticate() OK
    AUDIT: [2026-03-23 11:33:05] operator -> GetAllAccounts() => 4 accounts
    AUDIT: [2026-03-23 11:33:05] ACCESS DENIED: operator [roles=Operator] tried to access [Administrator]
    AUDIT: [2026-03-23 11:33:10] admin [roles=Administrator] -> Authenticate() OK
    AUDIT: [2026-03-23 11:33:10] admin -> BlockAccount(ACC001, block=True)
    AUDIT: [2026-03-23 11:33:12] admin -> BlockAccount(ACC001, block=False)

## Используемые пакеты

| Проект | Пакеты |
|--------|--------|
| Contracts | System.ServiceModel.Primitives |
| BankingService | CoreWCF.Primitives, CoreWCF.Http, CoreWCF.NetTcp |
| ClientApp | System.ServiceModel.Http |
| OperatorApp | System.ServiceModel.Http |
| AdminApp | System.ServiceModel.Http, System.ServiceModel.NetTcp |
