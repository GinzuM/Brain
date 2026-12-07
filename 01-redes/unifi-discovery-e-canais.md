---
titulo: "UniFi — Descoberta de APs Offline & Planejamento Wi-Fi"
area: "redes"
tags: [unifi, wifi, troubleshooting, lldp, arp, redes]
---

# UniFi — Descoberta de APs Offline & Planejamento Wi-Fi

## 1. Localizar APs Offline na Rede (Layer 2)
Quando um AP some da controladora, validar conectividade física e descoberta local antes de resetar o equipamento:

```bash
# Verificar vizinhança LLDP/CDP em host Linux ou switch
lldpcli show neighbors

# Varredura ARP na sub-rede local filtrando fabricante Ubiquiti
sudo arp-scan --localnet | grep -iE "ubiquiti|ui"
```

## 2. Reapontar Controladora via SSH no AP
```bash
# Ver status atual e URL de inform
info

# Forçar reconexão com a controladora
set-inform http://<IP-CONTROLLER>:8080/inform
```

## 3. Planejamento de Canais e Potência (Mitigação de Interferência)
* **2.4 GHz:**
  * Usar exclusivamente canais **1, 6 ou 11**.
  * Largura fixa em **20 MHz** (40 MHz em 2.4 GHz gera sobreposição severa).
  * Potência em **Low** ou **Medium** (evitar `Auto`, que normalmente fixa em High e causa sticky clients).
* **5 GHz:**
  * Largura em **40 MHz** (alta densidade de APs) ou **80 MHz** (ambientes limpos).
  * Alternar canais não sobrepostos entre APs fisicamente próximos.

## Notas Relacionadas
* [[opnsense-isolamento-vlan-iot]]
