# Первичное получение адреса DHCPv4
[К сценариям](../knowledge/scenarios.md)

```mermaid
sequenceDiagram
 participant C as DHCP-клиент
 participant S as DHCP-сервер
 C->>S: Discover
 S-->>C: Offer
 C->>S: Request
 S-->>C: ACK
```

Релей, несколько серверов и обновление аренды не показаны.
