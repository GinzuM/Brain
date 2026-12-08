# Wanguard - Arquitetura e Operação (Anti-DDoS / ISP)

O **Wanguard** (da Andrisoft) é uma plataforma comercial muito usada em provedores de internet (ISPs) para visibilidade de tráfego (NetFlow/sFlow/IPFIX) e detecção/mitigação automática de ataques DDoS.

*(Nota: diferente de Zabbix/Grafana, o Wanguard é software proprietário pago sob licença — normalmente instalado via pacotes em Debian/Ubuntu/RHEL em servidor dedicado, não em container aberto para homelab).*

---

## 1. Os 3 Componentes da Arquitetura

* **Wanguard Console:** A interface web onde você configura limiares, vê gráficos de tráfego em tempo real, analisa ataques e gerencia o sistema.
* **Wanguard Sensor:** Quem recebe os dados de fluxo (**NetFlow, sFlow, IPFIX** ou espelhamento de porta/SPAN) vindos dos roteadores de borda (MikroTik, Huawei NE40/NE8000, Cisco, Juniper) e detecta anomalias (ex: pico súbito de pacotes UDP/SYN em um IP).
* **Wanguard Filter (ou BGP Connector):** Quem age quando um ataque é detectado:
  * Pode anunciar o IP atacado via **BGP** para **Blackhole (RTBH)** na operadora de trânsito (derruba o IP alvo para salvar o resto da rede do provedor).
  * Pode anunciar regras **BGP FlowSpec** (bloqueia só a porta/protocolo do ataque sem derrubar o cliente inteiro).
  * Ou desviar o tráfego do IP atacado para um centro de limpeza (**Scrubbing Center**).

---

## 2. Como o Fluxo Chega no Wanguard (Exemplo MikroTik)

Para o Sensor enxergar o tráfego, o roteador de borda precisa exportar **Traffic Flow (NetFlow/IPFIX)** para o IP do servidor Wanguard (geralmente porta UDP `2055` ou `5678`):

```routeros
/ip traffic-flow set enabled=yes interfaces=ether1-uplink cache-entries=64k
/ip traffic-flow target add dst-address=192.0.2.200 port=2055 version=ipfix
```

---

## 3. Boas Práticas de Operação

* **Baseline antes de automatizar:** Nunca ligue mitigação automática (Blackhole/FlowSpec) no primeiro dia. Deixe o Sensor rodando em modo *apenas detecção/alerta* por 1 a 2 semanas para calibrar os limiares (pps e Mbps) e evitar derrubar cliente legítimo (ex: servidor de jogo ou streaming).
* **Segurança da gerência:** O servidor do Wanguard tem acesso BGP/API na borda da rede. Mantenha-o em VLAN de gerência isolada, sem exposição direta na internet.

---

## Conexões
* Alternativa gratuita para testar NetFlow e detecção em lab: [NetFlow e FastNetMon (Lab)](./netflow-e-fastnetmon-lab.md)
* Hardening de borda: [Hardening e Defesa](../../Seguranca/Fundamentos-IBSEC/hardening-e-defesa.md)