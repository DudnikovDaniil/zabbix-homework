# Команды для установки Zabbix Agent

## Установка и запуск Zabbix Agent

### Первый агент (Ubuntu-Agent-1)
```bash
sudo docker run -d --name zabbix-agent1 \
  --network zabbix-net \
  -e ZBX_HOSTNAME="Ubuntu-Agent-1" \
  -e ZBX_SERVER_HOST="zabbix-server" \
  -p 10050:10050 \
  zabbix/zabbix-agent:alpine-6.4-latest
