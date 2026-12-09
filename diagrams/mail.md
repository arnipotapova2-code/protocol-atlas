# Отправка и получение почты
[К сценариям](../knowledge/scenarios.md)

```mermaid
sequenceDiagram
 participant A as Отправитель
 participant M as Почтовый сервер A
 participant D as DNS
 participant N as Почтовый сервер B
 participant B as Получатель
 A->>M: SMTP submission
 M->>D: Запрос MX
 D-->>M: Сервер домена
 M->>N: SMTP delivery
 B->>N: IMAP или POP3
 N-->>B: Письма
```

Аутентификация и TLS не показаны; схема иллюстрирует распределение ролей.
