# SNMP (OLT / MikroTik) e Zabbix Agent

Como habilitar a coleta de métricas nos equipamentos de rede via SNMP e em servidores Linux via Zabbix Agent 2.

---

## 1. SNMP v2c vs. SNMP v3

* **SNMP v2c:** Usa uma "community" (tipo uma senha em texto claro, ex: `public` — **nunca deixe `public`**). Muito comum em redes internas isoladas e OLTs antigas, mas restrinja sempre o acesso apenas ao IP do servidor Zabbix.
* **SNMP v3:** Tem autenticação e criptografia. Sempre que o equipamento suportar bem, prefira v3.

Testar se o servidor Zabbix está conseguindo ler o SNMP de um equipamento antes de cadastrar na interface web:
```bash
snmpwalk -v2c -c SUA_COMMUNITY 192.0.2.1 1.3.6.1.2.1.1.1
```

---

## 2. Habilitar SNMP no MikroTik

Criar uma community segura (somente leitura) restrita ao IP do seu Zabbix (`192.0.2.100`) e desativar a `public`:
```routeros
/snmp community add name=comunidade-noc addresses=192.0.2.100/32 read-access=yes write-access=no
/snmp community disable public
/snmp set enabled=yes contact="NOC" location="POP-01"
```

*(No Zabbix, cadastre o host usando o template oficial **MikroTik by SNMP** e defina a macro `{$SNMP_COMMUNITY}` com o nome da sua community).*

---

## 3. Habilitar SNMP na OLT Huawei (Resumo)

No modo `config` da OLT, configure a community de leitura e o versão SNMP:
```text
snmp-agent sys-info version v2c
snmp-agent community read comunidade-noc
```

*(Dica: em OLTs com muitas ONUs, evite intervalos de coleta muito curtos tipo 10s para não estourar a CPU da placa controladora. Use 1m a 5m para sinal óptico e status de ONU).*

---

## 4. Instalar Zabbix Agent 2 em Servidores Linux (Ubuntu)

Para monitorar CPU, RAM, disco, serviços e containers em servidores Linux (Proxmox, Ubuntu Server), o **Zabbix Agent 2** é muito melhor que SNMP:

```bash
sudo apt update && sudo apt install -y zabbix-agent2
```

Edite `/etc/zabbix/zabbix_agent2.conf` e ajuste as 3 linhas principais:
```text
Server=192.0.2.100
ServerActive=192.0.2.100
Hostname=srv-ubuntu-01
```

Reinicie e ative no boot:
```bash
sudo systemctl enable --now zabbix-agent2
```

Liberar a porta `10050/tcp` apenas para o IP do Zabbix no UFW:
```bash
sudo ufw allow from 192.0.2.100 to any port 10050 proto tcp
```

---

## Conexões
* Subindo a stack: [Arquitetura e Instalação](./arquitetura-e-instalacao.md)
* Comandos básicos de OLT: [Sistema e Navegação OLT](../../Redes/OLT%20Huawei/basic-olt.md)
* Firewall local no Ubuntu: [Firewall UFW](../../Linux/Administracao/firewall-ufw.md)