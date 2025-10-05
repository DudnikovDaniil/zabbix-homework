# Доказательства работы Zabbix Agent

## Статус агентов:
- Ubuntu-Agent-1 (172.18.0.5): ✅ Online
- Simple-Agent-2 (172.18.0.6): ✅ Online

## Собираемые метрики:
- system.uptime - время работы системы
- agent.ping - доступность агента
- agent.version - версия агента
- system.cpu.util - использование CPU
- vm.memory.size - использование памяти
- vfs.fs.size - использование диска

## Скриншоты для отчета:
1. Configuration → Hosts - список агентов
2. Monitoring → Latest data - собираемые данные
3. Monitoring → Problems - текущие проблемы
4. Терминал - проверка подключения

## Команды проверки:
```bash
# Проверка подключения
sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "agent.ping"
sudo docker exec zabbix-server zabbix_get -s 172.18.0.6 -k "agent.ping"

# Проверка данных
sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "system.uptime"
sudo docker exec zabbix-server zabbix_get -s 172.18.0.6 -k "system.uptime"
