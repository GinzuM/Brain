# Grafana - Dashboards e Alertas

Como conectar o Grafana ao Zabbix, importar dashboards prontos sem perder horas desenhando do zero e configurar alertas úteis (sem gerar spam).

---

## 1. Conectar o Grafana no Zabbix

1. No Grafana, vá em **Administration → Plugins** e confirme que o plugin **Zabbix** está ativado (se subiu com o `docker-compose.yml` da nota de instalação, ele já vem instalado).
2. Vá em **Connections → Data sources → Add data source → Zabbix**.
3. Preencha:
   * **URL:** `http://zabbix-web:8080/api_jsonrpc.php` (se estiver na mesma rede Docker) ou `http://<IP-ZABBIX>:8081/api_jsonrpc.php`.
   * **Username / Password:** Crie um usuário **somente leitura** no Zabbix só para o Grafana (ex: `grafana-ro`) — nunca use o `Admin`.
4. Clique em **Save & test**. Se ficar verde mostrando a versão da API do Zabbix, tá pronto.

---

## 2. O que realmente vale colocar num Dashboard de NOC

Não entupa a tela de gráfico inútil. Um bom painel de operação mostra em 3 segundos se tem incêndio:
* **Links de Uplink / Borda:** Tráfego In/Out (Mbps/Gbps), perda de pacote (ICMP) e latência.
* **Saúde de Equipamentos Críticos:** CPU, temperatura e uptime de OLTs, roteadores de borda e servidores Proxmox.
* **Resumo de Problemas Ativos:** Painel de *Zabbix Problems* filtrado apenas por severidade **High** e **Disaster** (deixe *Information/Warning* fora da TV principal).

---

## 3. Alertas no Telegram (Sem Fadiga de Alerta)

O lugar mais confiável para disparar alertas de infraestrutura continua sendo o **Zabbix** (em *Alerts → Media types → Telegram*), usando um Bot criado no `@BotFather`:

* **Regra contra spam:** Não mande alerta no Telegram toda vez que um ping falhar 1 segundo. Configure a trigger para só disparar após **3 falhas seguidas** (ex: `max(/host/icmpping,#3)=0`).
* **Separe canais:** Um grupo só para **Crítico/Queda de Link** (com som ligado) e outro para **Avisos/Disco enchendo** (silenciado para ver no horário comercial).

---

## Conexões
* Instalação da stack: [Arquitetura e Instalação](./arquitetura-e-instalacao.md)
* Coleta via SNMP e Agent: [SNMP em OLT, MikroTik e Agentes](./snmp-olt-mikrotik-e-agentes.md)