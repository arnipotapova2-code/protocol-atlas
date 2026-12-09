# Protocol Atlas

**Учебная база знаний о сетевых протоколах**

Проект систематизирует темы ресурса [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/) по назначению, месту в сетевом стеке и взаимосвязям. Основная идея — разобрать не только отдельные протоколы, но и их совместную работу при открытии сайта, подключении к сети, обмене почтой и файлами.

В базе 32 тематических карточек, из них 14 относятся к первоначальному каталогу, описанному в двух независимых обзорах. Остальные темы обнаружены в более позднем описании того же адреса. Точный текущий состав интерактивного каталога не подтверждён: исходная страница требует JavaScript. Подробности и границы проверки приведены в [источниках](knowledge/sources.md).

## Как пользоваться

Откройте `index.html` в браузере для поиска, фильтрации, карточек и переходов между связанными понятиями. Установка и сервер не нужны. В GitHub все Markdown-файлы читаются непосредственно через интерфейс репозитория. Для изучения начните с [сетевого стека](knowledge/fundamentals.md), затем перейдите к [сценариям](knowledge/scenarios.md) и [сравнению](knowledge/comparison.md).

## Навигация по темам

### Сетевой уровень

[IP (IPv4)](protocols/ip.md) · [IPv6](protocols/ipv6.md) · [BGP](protocols/bgp.md) · [ICMP](protocols/icmp.md)

### Транспорт

[TCP](protocols/tcp.md) · [UDP](protocols/udp.md) · [QUIC](protocols/quic.md)

### Веб

[HTTP](protocols/http.md) · [HTTPS](protocols/https.md) · [WebSocket](protocols/websocket.md) · [WebRTC](protocols/webrtc.md)

### Сетевые службы

[DNS](protocols/dns.md) · [DNS over HTTPS (DoH)](protocols/doh.md) · [DNSSEC](protocols/dnssec.md) · [DHCP](protocols/dhcp.md) · [NTP](protocols/ntp.md)

### Доступ к сети

[Wi-Fi](protocols/wifi.md) · [WPA3](protocols/wpa3.md) · [RADIUS / IEEE 802.1X](protocols/radius.md) · [Captive portal](protocols/captive.md)

### Почта

[SMTP](protocols/smtp.md) · [POP3](protocols/pop3.md) · [IMAP](protocols/imap.md)

### Файлы и удалённый доступ

[FTP](protocols/ftp.md) · [SMB](protocols/smb.md) · [SSH](protocols/ssh.md)

### Безопасность

[TLS](protocols/tls.md) · [HTTP-прокси](protocols/proxy.md) · [SOCKS5](protocols/socks5.md) · [WireGuard](protocols/wireguard.md) · [IPsec](protocols/ipsec.md)

### Промышленные сети

[Modbus](protocols/modbus.md)

## Карта связей

```mermaid
flowchart TD
  WIFI[Wi-Fi] --> DHCP[DHCP]
  DHCP --> IP[IP / IPv6]
  BGP[BGP] --> IP
  IP --> TCP[TCP]
  IP --> UDP[UDP]
  IP --> ICMP[ICMP]
  UDP --> DNS[DNS]
  TCP --> DNS
  TCP --> HTTP[HTTP]
  TCP --> TLS[TLS]
  TLS --> HTTPS[HTTPS]
  HTTP --> HTTPS
  HTTPS --> DOH[DoH]
  UDP --> QUIC[QUIC]
  QUIC --> H3[HTTP/3]
  TCP --> MAIL[SMTP / POP3 / IMAP]
  TCP --> FILE[FTP / SMB / SSH]
  UDP --> WG[WireGuard]
  IP --> IPS[IPsec]
```

Стрелки обозначают использование, зависимость или переход к следующему этапу сценария; точный смысл отношений приведён в [карте связей](knowledge/relationships.md).

## Материалы

- [Основы и модель TCP/IP](knowledge/fundamentals.md)
- [Сравнительная таблица](knowledge/comparison.md)
- [Прикладные сценарии](knowledge/scenarios.md)
- [Карта зависимостей](knowledge/relationships.md)
- [Глоссарий](knowledge/glossary.md)
- [Самопроверка](knowledge/review.md)
- [Источники и ограничения](knowledge/sources.md)

## Структура проекта

```text
protocol-knowledge-base/
├── README.md
├── index.html
├── style.css
├── app.js
├── data/          # структурированные данные JSON и JS
├── protocols/     # отдельные Markdown-карточки
├── knowledge/     # тематические материалы
└── diagrams/      # схемы обмена Mermaid
```

Текст написан в учебном стиле. Схемы составлены самостоятельно на основе стандартных сценариев; это не копия интерфейса Protocol Explorer.
