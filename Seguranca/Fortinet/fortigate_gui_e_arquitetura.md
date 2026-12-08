# FortiGate - GUI e Arquitetura (FortiOS)

Visão geral de como o FortiOS organiza menus, objetos e zonas para quem está estudando para certificações Fortinet (FCF/FCA/FCP) ou operando no dia a dia.

---

## Mapa dos Menus no FortiOS

* **Dashboard:** Visão geral de saúde do equipamento (CPU, RAM, sessões ativas, status de licenças FortiGuard e interfaces).
* **Network:**
  * **Interfaces:** Portas físicas, VLANs, agregação (LACP) e zonas.
  * **SD-WAN:** Gerenciamento inteligente de múltiplos links de internet (failover, balanceamento e SLA por latência/perda).
  * **Static Routes:** Rotas manuais (incluindo a rota padrão `0.0.0.0/0`).
* **Policy & Objects:** Onde o trabalho pesado acontece:
  * **Firewall Policy:** As regras que liberam ou bloqueiam tráfego entre interfaces/zonas.
  * **Addresses / Services:** Objetos de IPs, sub-redes, FQDNs (domínios) e portas.
  * **Virtual IPs (VIPs):** É como a Fortinet chama o **Port Forward (DNAT)**.
  * **IP Pools:** Usado para **SNAT** (quando você quer sair pra internet usando um IP público específico diferente do IP da interface WAN).
* **Security Profiles:** Os recursos de NGFW (Antivirus, Web Filter, DNS Filter, Application Control, IPS, SSL/SSH Inspection).
* **VPN:** Túneis IPsec (Site-to-Site ou Dialup) e SSL-VPN.
* **Log & Report:** Logs de tráfego (*Forward Traffic*), eventos do sistema e bloqueios de segurança.

---

## Conceitos-chave da Arquitetura Fortinet

* **Implicit Deny:** No final de toda lista de *Firewall Policies* existe uma regra invisível/fixa que **bloqueia tudo** que não deu match lá em cima.
* **Zones (Zonas):** Agrupam várias interfaces sob um mesmo nome (ex: zona `LAN_CORP` juntando `port2` e `VLAN10`). Facilita muito na hora de trocar uma porta física sem precisar refazer 50 políticas de firewall.
* **Inspeção Flow-based vs. Proxy-based:**
  * **Flow-based (padrão):** Mais rápido, inspeciona os pacotes conforme eles passam (menor uso de CPU/RAM).
  * **Proxy-based:** Segura o tráfego, remonta o conteúdo completo para analisar mais fundo (mais pesado, mas permite recursos avançados de filtragem).

---

## Conexões
* Próximo passo: [Políticas, NAT e Perfis de Segurança](./politicas-nat-e-perfis.md)
* Comandos de terminal: [CLI e Diagnóstico FortiGate](./cli-diagnostico-fortigate.md)