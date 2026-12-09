# Связи между темами

[К содержанию](../README.md)

Связи в карточках тематические, а не всегда обязательные зависимости. Например, DNS может использовать TCP и UDP; HTTP/3 работает поверх QUIC; DHCP необязателен при ручной настройке.

| Откуда | Куда | Смысл |
|---|---|---|
| DHCP | IP, DNS | Передаёт параметры подключения и адреса DNS-серверов. |
| BGP | IP | Обменивается маршрутами к IP-префиксам. |
| IP | TCP, UDP, ICMP | Переносит сообщения верхних протоколов. |
| TCP | HTTP, TLS, SMTP, IMAP, FTP, SSH | Предоставляет поток байтов. |
| UDP | DNS, DHCP, NTP, QUIC | Предоставляет дейтаграммы. |
| TLS | HTTPS, защищённая почта | Защищает прикладные данные. |
| QUIC | HTTP/3 | Предоставляет защищённые потоки. |
| DNS | HTTP, SMTP | Помогает определить адрес назначения, в том числе через MX для почты. |
| DNSSEC | DNS | Проверяет подлинность подписанных данных. |
| WPA3 | Wi-Fi | Защищает подключение и кадры. |
| 802.1X | RADIUS | Часто использует сервер AAA для допуска. |
| IPsec, WireGuard | IP | Защищают IP-трафик в соответствующих конфигурациях. |

## Полный перечень тематических связей

- [IP (IPv4)](../protocols/ip.md): [IPv6](../protocols/ipv6.md), [TCP](../protocols/tcp.md), [UDP](../protocols/udp.md), [ICMP](../protocols/icmp.md), [BGP](../protocols/bgp.md)
- [IPv6](../protocols/ipv6.md): [IP (IPv4)](../protocols/ip.md), [ICMP](../protocols/icmp.md), [TCP](../protocols/tcp.md), [UDP](../protocols/udp.md), [BGP](../protocols/bgp.md)
- [BGP](../protocols/bgp.md): [IP (IPv4)](../protocols/ip.md), [IPv6](../protocols/ipv6.md), [TCP](../protocols/tcp.md)
- [ICMP](../protocols/icmp.md): [IP (IPv4)](../protocols/ip.md), [IPv6](../protocols/ipv6.md)
- [TCP](../protocols/tcp.md): [IP (IPv4)](../protocols/ip.md), [IPv6](../protocols/ipv6.md), [UDP](../protocols/udp.md), [HTTP](../protocols/http.md), [TLS](../protocols/tls.md), [QUIC](../protocols/quic.md)
- [UDP](../protocols/udp.md): [IP (IPv4)](../protocols/ip.md), [TCP](../protocols/tcp.md), [DNS](../protocols/dns.md), [DHCP](../protocols/dhcp.md), [QUIC](../protocols/quic.md), [WebRTC](../protocols/webrtc.md)
- [QUIC](../protocols/quic.md): [UDP](../protocols/udp.md), [TLS](../protocols/tls.md), [HTTPS](../protocols/https.md)
- [HTTP](../protocols/http.md): [TCP](../protocols/tcp.md), [HTTPS](../protocols/https.md), [DNS](../protocols/dns.md), [WebSocket](../protocols/websocket.md), [HTTP-прокси](../protocols/proxy.md)
- [HTTPS](../protocols/https.md): [HTTP](../protocols/http.md), [TLS](../protocols/tls.md), [TCP](../protocols/tcp.md), [QUIC](../protocols/quic.md), [DNS](../protocols/dns.md)
- [WebSocket](../protocols/websocket.md): [HTTP](../protocols/http.md), [HTTPS](../protocols/https.md), [TCP](../protocols/tcp.md), [TLS](../protocols/tls.md)
- [WebRTC](../protocols/webrtc.md): [UDP](../protocols/udp.md), [TLS](../protocols/tls.md), [WebSocket](../protocols/websocket.md)
- [DNS](../protocols/dns.md): [UDP](../protocols/udp.md), [TCP](../protocols/tcp.md), [HTTPS](../protocols/https.md), [DNS over HTTPS (DoH)](../protocols/doh.md), [DNSSEC](../protocols/dnssec.md)
- [DNS over HTTPS (DoH)](../protocols/doh.md): [DNS](../protocols/dns.md), [HTTPS](../protocols/https.md), [TLS](../protocols/tls.md), [DNSSEC](../protocols/dnssec.md)
- [DNSSEC](../protocols/dnssec.md): [DNS](../protocols/dns.md), [DNS over HTTPS (DoH)](../protocols/doh.md)
- [DHCP](../protocols/dhcp.md): [UDP](../protocols/udp.md), [IP (IPv4)](../protocols/ip.md), [DNS](../protocols/dns.md)
- [NTP](../protocols/ntp.md): [UDP](../protocols/udp.md), [TLS](../protocols/tls.md)
- [Wi-Fi](../protocols/wifi.md): [WPA3](../protocols/wpa3.md), [RADIUS / IEEE 802.1X](../protocols/radius.md), [DHCP](../protocols/dhcp.md), [IP (IPv4)](../protocols/ip.md)
- [WPA3](../protocols/wpa3.md): [Wi-Fi](../protocols/wifi.md), [RADIUS / IEEE 802.1X](../protocols/radius.md)
- [RADIUS / IEEE 802.1X](../protocols/radius.md): [Wi-Fi](../protocols/wifi.md), [WPA3](../protocols/wpa3.md), [DHCP](../protocols/dhcp.md)
- [Captive portal](../protocols/captive.md): [Wi-Fi](../protocols/wifi.md), [DHCP](../protocols/dhcp.md), [HTTP](../protocols/http.md), [HTTPS](../protocols/https.md)
- [SMTP](../protocols/smtp.md): [TCP](../protocols/tcp.md), [TLS](../protocols/tls.md), [DNS](../protocols/dns.md), [POP3](../protocols/pop3.md), [IMAP](../protocols/imap.md)
- [POP3](../protocols/pop3.md): [SMTP](../protocols/smtp.md), [IMAP](../protocols/imap.md), [TLS](../protocols/tls.md), [TCP](../protocols/tcp.md)
- [IMAP](../protocols/imap.md): [SMTP](../protocols/smtp.md), [POP3](../protocols/pop3.md), [TLS](../protocols/tls.md), [TCP](../protocols/tcp.md)
- [FTP](../protocols/ftp.md): [TCP](../protocols/tcp.md), [TLS](../protocols/tls.md), [SSH](../protocols/ssh.md), [SMB](../protocols/smb.md)
- [SMB](../protocols/smb.md): [TCP](../protocols/tcp.md), [FTP](../protocols/ftp.md)
- [SSH](../protocols/ssh.md): [TCP](../protocols/tcp.md), [TLS](../protocols/tls.md), [FTP](../protocols/ftp.md)
- [TLS](../protocols/tls.md): [TCP](../protocols/tcp.md), [QUIC](../protocols/quic.md), [HTTPS](../protocols/https.md), [SSH](../protocols/ssh.md), [DNS over HTTPS (DoH)](../protocols/doh.md), [SMTP](../protocols/smtp.md)
- [HTTP-прокси](../protocols/proxy.md): [HTTP](../protocols/http.md), [HTTPS](../protocols/https.md), [SOCKS5](../protocols/socks5.md)
- [SOCKS5](../protocols/socks5.md): [HTTP-прокси](../protocols/proxy.md), [TCP](../protocols/tcp.md), [UDP](../protocols/udp.md)
- [WireGuard](../protocols/wireguard.md): [UDP](../protocols/udp.md), [IP (IPv4)](../protocols/ip.md), [IPsec](../protocols/ipsec.md), [TLS](../protocols/tls.md)
- [IPsec](../protocols/ipsec.md): [IP (IPv4)](../protocols/ip.md), [WireGuard](../protocols/wireguard.md), [TLS](../protocols/tls.md)
- [Modbus](../protocols/modbus.md): [TCP](../protocols/tcp.md), [IP (IPv4)](../protocols/ip.md)
