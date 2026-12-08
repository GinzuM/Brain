# OPNsense - Conceitos e Interface

Guia rápido para se localizar na interface web do OPNsense e entender como ele pensa na hora de filtrar tráfego.

---

## Mapa dos Menus Principais

* **System:** Configurações do sistema em si (usuários, certificados, backups em XML, atualizações de firmware e rotas estáticas).
* **Interfaces:** Onde você cadastra placas físicas (`WAN`, `LAN`), cria **VLANs** (*Other Types → VLAN*) e atribui IPs para cada rede.
* **Firewall:** O coração do OPNsense:
  * **Aliases:** Grupos reutilizáveis de IPs, redes ou portas (ex: um alias `RFC1918` com todas as redes privadas). Use sempre aliases em vez de ficar digitando IP solto nas regras.
  * **NAT:** Redirecionamento de portas (*Port Forward*) e saída para internet (*Outbound*).
  * **Rules:** Regras de liberação/bloqueio separadas por interface (uma aba para `WAN`, uma para `LAN`, uma para cada VLAN).
  * **Log Files → Live View:** O melhor amigo do troubleshooting — mostra em tempo real o que está sendo bloqueado (vermelho) ou liberado (verde).
* **Services:** DHCP Server, Unbound DNS (resolvedor local), NTP e serviços extras.
* **VPN:** WireGuard, OpenVPN e IPsec.

---

## Como o OPNsense lê as regras (Regra de Ouro)

1. **Top-Down (De cima para baixo):** O firewall lê as regras da primeira até a última. Assim que um pacote dá *match* em uma regra, ele executa a ação (`Pass`, `Block` ou `Reject`) e **para de ler o resto** (a menos que você desmarque a opção *Quick*, o que raramente se faz).
2. **Stateful (Com estado):** Se você liberou a LAN acessar a WAN, não precisa criar regra na WAN liberando a volta — o firewall lembra da conexão aberta e deixa a resposta voltar sozinha.
3. **Bloqueio padrão (Default Deny):** Tudo que não bater em nenhuma regra lá em cima é **bloqueado automaticamente** no final.
4. **Direção (In):** As regras nas abas das interfaces sempre olham o tráfego **entrando** naquela interface do ponto de vista do firewall (ex: tráfego saindo do seu PC para a internet *entra* na interface `LAN` do OPNsense).

---

## Conexões
* Próximo passo: [Isolamento de VLAN IoT](./isolamento-vlan-iot.md)
* NAT e Backup: [NAT, Backup e Hardening](./nat-backup-e-hardening.md)