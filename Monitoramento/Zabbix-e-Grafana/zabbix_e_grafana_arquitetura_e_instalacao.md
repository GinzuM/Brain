# Zabbix e Grafana - Arquitetura e Instalação

Como funciona a dupla Zabbix + Grafana na prática e um jeito limpo de subir os dois juntos usando Docker Compose (ideal para laboratório ou servidor Linux dedicado).

---

## Como a dupla trabalha junta

* **Zabbix:** É o motor de coleta e alertas. Ele conversa com switches, OLTs, MikroTiks e servidores (via SNMP, ICMP ou Zabbix Agent), guarda o histórico no banco de dados e dispara alertas quando algo cai ou passa do limite.
* **Grafana:** É a vitrine. Ele lê os dados direto do Zabbix (usando o plugin oficial `alexanderzobnin-zabbix-app`) e monta dashboards muito mais bonitos e rápidos para deixar na TV do NOC ou consultar no dia a dia.

---

## Subindo Zabbix + PostgreSQL + Grafana com Docker Compose

Crie uma pasta (ex: `/opt/monitoramento`) e um arquivo `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: zabbix-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: TroqueEssaSenhaForte
      POSTGRES_DB: zabbix
    volumes:
      - ./pgdata:/var/lib/postgresql/data

  zabbix-server:
    image: zabbix/zabbix-server-pgsql:alpine-7.0-latest
    container_name: zabbix-server
    restart: unless-stopped
    depends_on:
      - postgres
    ports:
      - "10051:10051"
    environment:
      DB_SERVER_HOST: postgres
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: TroqueEssaSenhaForte
      POSTGRES_DB: zabbix

  zabbix-web:
    image: zabbix/zabbix-web-nginx-pgsql:alpine-7.0-latest
    container_name: zabbix-web
    restart: unless-stopped
    depends_on:
      - postgres
      - zabbix-server
    ports:
      - "8081:8080"
    environment:
      ZBX_SERVER_HOST: zabbix-server
      DB_SERVER_HOST: postgres
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: TroqueEssaSenhaForte
      POSTGRES_DB: zabbix
      PHP_TZ: America/Sao_Paulo

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      GF_INSTALL_PLUGINS: alexanderzobnin-zabbix-app
    volumes:
      - ./grafana-data:/var/lib/grafana
```

Subir toda a stack:
```bash
docker compose up -d
```

---

## Primeiro Acesso

* **Zabbix Web:** `http://<IP-DO-SERVIDOR>:8081`
  * Usuário padrão: `Admin` | Senha padrão: `zabbix` *(troque imediatamente após logar!)*.
* **Grafana:** `http://<IP-DO-SERVIDOR>:3000`
  * Usuário padrão: `admin` | Senha padrão: `admin` *(ele obriga a trocar no primeiro login)*.

---

## Conexões
* Próximo passo (coleta de equipamentos): [SNMP em OLT, MikroTik e Agentes](./snmp-olt-mikrotik-e-agentes.md)
* Montando os painéis: [Grafana - Dashboards e Alertas](./grafana-dashboards-e-alertas.md)
* Comandos básicos de Docker: [Docker e Docker Compose](../../Linux/Administracao/docker-e-compose.md)