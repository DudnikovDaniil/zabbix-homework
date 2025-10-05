# Домашнее задание: Установка Zabbix Server
# Dudnikov Daniil
## Задание 1: Установка Zabbix Server с веб-интерфейсом
### Выполненные действия:

1. **Установка Docker** на Ubuntu 24.04
2. **Создание Docker сети** для контейнеров Zabbix
3. **Запуск контейнеров**:
   - PostgreSQL база данных
   - Zabbix Server 
   - Zabbix Web Interface

### Использованные команды:

```bash
# Создание сети
sudo docker network create zabbix-net

# Запуск PostgreSQL
sudo docker run -d --name zabbix-db --network zabbix-net \
  -e POSTGRES_USER=zabbix -e POSTGRES_PASSWORD=zabbix123 \
  -e POSTGRES_DB=zabbix -v zabbix_db:/var/lib/postgresql/data \
  postgres:15-alpine

# Запуск Zabbix Server
sudo docker run -d --name zabbix-server --network zabbix-net \
  -e DB_SERVER_HOST=zabbix-db -e POSTGRES_USER=zabbix \
  -e POSTGRES_PASSWORD=zabbix123 -e POSTGRES_DB=zabbix \
  -p 10051:10051 zabbix/zabbix-server-pgsql:alpine-6.4-latest

# Запуск Zabbix Web Interface
sudo docker run -d --name zabbix-web --network zabbix-net \
  -e DB_SERVER_HOST=zabbix-db -e POSTGRES_USER=zabbix \
  -e POSTGRES_PASSWORD=zabbix123 -e POSTGRES_DB=zabbix \
  -e ZBX_SERVER_HOST=zabbix-server -e PHP_TZ=Europe/Moscow \
  -p 8080:8080 zabbix/zabbix-web-nginx-pgsql:alpine-6.4-latest
