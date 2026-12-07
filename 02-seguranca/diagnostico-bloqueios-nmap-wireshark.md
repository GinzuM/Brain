# Diagnosticar bloqueio de acesso (MTR, Nmap e Wireshark)

Quando um site ou IP para de responder e precisa descobrir se é rota, firewall nosso ou blacklist no destino (usando `203.0.113.10` só como exemplo):

```bash
# 1. ver em qual salto o pacote morre
mtr -rwzc 10 203.0.113.10

# 2. ver se a porta tá open, filtered (drop silencioso) ou closed (RST)
nmap -Pn -sT -p 80,443 --reason 203.0.113.10

# 3. capturar o tráfego pra abrir no Wireshark (nunca commitar .pcap)
sudo tcpdump -i eth0 host 203.0.113.10 -w /tmp/debug.pcap
```

Filtros que mais uso no Wireshark:
- `tcp.flags.reset == 1` -> conexão derrubada com RST (bloqueio ativo)
- `tcp.analysis.retransmission` -> pacote indo sem resposta (cheiro forte de DROP/blacklist)
- `tls.handshake` -> checar se só morre depois de mandar o SNI no Client Hello

Ver também: [[opnsense-isolamento-vlan-iot]] [[mikrotik-vpn-l2tp-ipsec]]
#seguranca #nmap #wireshark #troubleshooting
