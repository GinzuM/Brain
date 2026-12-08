# Firewall e Hardening Básico (MikroTik)

Checklist de proteção mínima para qualquer MikroTik que tenha acesso à internet (evitar invasão, ataque de DNS Amplification e acesso indevido).

---

## 1. Fechar Serviços Inseguros

Desative tudo o que não usa (Telnet, FTP, WWW/HTTP, API) e restrinja o WinBox e SSH apenas para a sua rede interna (ou VPN).

* **WinBox:** **IP → Services** → selecione `telnet`, `ftp`, `www`, `api`, `api-ssl` e clique no `X` (Disable). No `winbox` e `ssh`, dê dois cliques e em **Available From** coloque só a faixa da sua LAN (ex: `192.168.88.0/24`).

* **Terminal:**
```routeros
/ip service disable telnet,ftp,www,api,api-ssl
/ip service set winbox address=192.168.88.0/24
/ip service set ssh address=192.168.88.0/24
```

---

## 2. Entendendo as Chains do Firewall (Filter Rules)

* **`input`:** Tráfego destinado **ao próprio MikroTik** (WinBox, SSH, Ping no roteador, VPN).
* **`forward`:** Tráfego que **atravessa** o MikroTik (da LAN para a Internet, ou de uma VLAN para outra).
* **`output`:** Tráfego que **nasce** no MikroTik saindo pra fora (ex: o roteador consultando NTP ou mandando e-mail).

---

## 3. Regras Essenciais de Borda (Input)

A ordem importa (o firewall lê de cima para baixo):

1. Aceitar conexões já estabelecidas/relacionadas (não derrubar o que já está aberto).
2. Dropar pacotes inválidos.
3. Aceitar o que vem da sua LAN (`bridge-lan`).
4. **Dropar todo o resto que vem da WAN (`ether1` / `pppoe-out1`)**.

```routeros
/ip firewall filter add chain=input connection-state=established,related action=accept comment="Aceita conexoes estabelecidas"
/ip firewall filter add chain=input connection-state=invalid action=drop comment="Drop pacotes invalidos"
/ip firewall filter add chain=input in-interface=bridge-lan action=accept comment="Libera acesso da LAN ao MK"
/ip firewall filter add chain=input in-interface=ether1 action=drop comment="Bloqueia tudo vindo da WAN"
```

---

## 4. Isolar uma VLAN (Ex: IoT / Visitantes) na Chain `forward`

Para impedir que a rede de visitantes ou IoT enxergue a sua rede principal:

```routeros
/ip firewall filter add chain=forward src-address=192.168.50.0/24 dst-address=192.168.88.0/24 action=drop comment="Bloqueia VLAN IoT de acessar LAN principal"
```

*(Dica de ouro: sempre clique no botão **Safe Mode** no topo esquerdo do WinBox antes de mexer em regras de firewall remotamente. Se você se trancar pra fora, o MikroTik desfaz tudo sozinho em alguns segundos).*