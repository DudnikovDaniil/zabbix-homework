Zabbix Agents Installation Commands

sudo docker run -d --name zabbix-agent1 \
  --network zabbix-net \
  -e ZBX_HOSTNAME="Ubuntu-Agent-1" \
  -e ZBX_SERVER_HOST="zabbix-server" \
  -p 10050:10050 \
  zabbix/zabbix-agent:alpine-6.4-latest

sudo docker run -d --name zabbix-agent2 \
  --network zabbix-net \
  -e ZBX_HOSTNAME="Simple-Agent-2" \
  -e ZBX_SERVER_HOST="zabbix-server" \
  -p 10052:10050 \
  zabbix/zabbix-agent:alpine-6.4-latest

sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "agent.ping"
sudo docker exec zabbix-server zabbix_get -s 172.18.0.6 -k "agent.ping"

sudo docker exec zabbix-server zabbix_get -s 172.18.0.5 -k "system.uptime"
sudo docker exec zabbix-server zabbix_get -s 172.18.0.6 -k "system.uptime"

sudo docker logs zabbix-agent1 | tail -5
sudo docker logs zabbix-agent2 | tail -5
