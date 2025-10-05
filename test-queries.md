# Тестовые запросы для Zabbix Agent

## Системная информация
```bash
# Проверка доступности агентов
sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "agent.ping"
sudo docker exec zabbix-server zabbix_get -s 172.18.0.6 -k "agent.ping"

# Информация о системе
sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "system.uptime"
sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "system.hostname"
sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "system.uname"

# Версия агента
sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "agent.version"
sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "agent.hostname"
