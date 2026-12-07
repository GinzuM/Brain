---
titulo: "Diagnóstico de Bloqueios — MTR, Nmap & Wireshark"
area: "seguranca"
tags: [nmap, wireshark, tcpdump, mtr, firewall, troubleshooting, seguranca]
---

# Diagnóstico de Bloqueios — MTR, Nmap & Wireshark

## Fluxo de Investigação (Prefixo / Serviço Inacessível)
Usar IPs de exemplo RFC 5737 (`203.0.113.10`) substituindo pelo destino investigado:

```bash
# 1. Identificar em qual salto o tráfego para ou sofre perda de pacotes
mtr -rwzc 10 203.0.113.10

# 2. Verificar se a porta retorna open, filtered (silent drop) ou closed (RST)
nmap -Pn -sT -p 80,443 --reason 203.0.113.10

# 3. Capturar pacotes para análise de handshake no Wireshark
sudo tcpdump -i eth0 host 203.0.113.10 -w /tmp/debug_bloqueio.pcap
```

> **Segurança:** Nunca commitar arquivos `.pcap` em repositórios públicos (já bloqueado no `.gitignore`).

## Filtros Essenciais no Wireshark
* `tcp.flags.reset == 1` — Conexão encerrada ativamente (RST) por firewall/IPS ou host destino.
* `tcp.analysis.retransmission` — Pacotes enviados sem ACK (indício típico de `DROP` silencioso / blacklist).
* `tls.handshake` — Verificar se o bloqueio ocorre somente após o envio do SNI no `Client Hello`.

## Notas Relacionadas
* [[opnsense-isolamento-vlan-iot]]
* [[mikrotik-vpn-l2tp-ipsec]]
