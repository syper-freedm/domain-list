# Конфигурации и правила Shadowrocket

Файлы, публикуемые в репозитории:

- **`srocket-domains.conf`** — основной конфиг Shadowrocket (выборочное проксирование: домены и IP из списков правил идут через PROXY, весь остальной трафик — DIRECT).
  https://raw.githubusercontent.com/syper-freedm/domain-list/refs/heads/main/srocket-domains.conf  
- **`srocket-reg.conf`** — альтернативный конфиг Shadowrocket (региональный режим: Россия и Беларусь — внешний список российских сервисов, домены .ru/.by и др., GEOIP,RU/GEOIP,BY и локальные сети идут DIRECT, остальной мир — FINAL,PROXY).  
  https://raw.githubusercontent.com/syper-freedm/domain-list/refs/heads/main/srocket-reg.conf
- **`srocket-domains.list`** — пользовательский список доменов, подсетей (IP-CIDR) и автономных систем (IP-ASN) для маршрутизации через PROXY, подключаемый в конфигах как удалённый RULE-SET.
  https://raw.githubusercontent.com/syper-freedm/domain-list/refs/heads/main/srocket-domains.list
