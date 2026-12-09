# HTTPS через TCP и TLS 1.3
[К сценариям](../knowledge/scenarios.md)

```mermaid
sequenceDiagram
 participant C as Клиент
 participant D as DNS-резолвер
 participant S as Веб-сервер
 C->>D: DNS-запрос
 D-->>C: IP-адрес
 C->>S: SYN
 S-->>C: SYN-ACK
 C->>S: ACK
 C->>S: ClientHello
 S-->>C: ServerHello и защищённые сообщения handshake
 C->>S: Finished
 C->>S: Защищённый HTTP-запрос
 S-->>C: Защищённый HTTP-ответ
```

Упрощённый пример без кеша, возобновления TLS и необязательных этапов. Сообщения не обязательно соответствуют отдельным IP-пакетам.
