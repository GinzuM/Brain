# Nmap na Prática (Auditoria e Troubleshooting)

O Nmap não serve só para pentest — ele é uma das ferramentas mais rápidas para auditar o que está exposto na sua rede e provar se uma porta está aberta, fechada ou sendo filtrada por um firewall.

*(Regra básica: só rode varreduras em redes e ativos que você tem autorização para administrar ou testar).*

---

## Entendendo os 3 Estados de Porta

* **`open`:** Tem um serviço escutando ali e aceitando conexão.
* **`closed`:** O pacote chegou no host, mas não tem nada rodando naquela porta (o sistema devolveu um `TCP RST`). Isso prova que **não há firewall dando drop** no caminho.
* **`filtered`:** O Nmap não recebeu resposta nenhuma (ou recebeu um ICMP unreachable). Sinal clássico de **firewall dando `DROP`** ou blacklist no meio do caminho.

---

## Comandos Essenciais

Descobrir quais hosts estão ativos em uma sub-rede sem varrer portas (Ping Scan):
```bash
nmap -sn 192.168.1.0/24
```

Testar portas específicas com `--reason` (mostra *por que* o Nmap classificou como open/closed/filtered) e `-Pn` (não desiste se o host bloquear ping):
```bash
nmap -Pn -sT -p 80,443,8080,22 --reason 203.0.113.10
```

Varredura SYN (mais rápida e padrão quando roda com `sudo`) + detecção de versão dos serviços (`-sV`):
```bash
sudo nmap -sS -sV -p 22,80,443,3389 203.0.113.10
```

Varrer as 1000 portas mais comuns rapidamente (`-F` varre só as 100 mais comuns):
```bash
sudo nmap -sS -F 192.168.1.10
```

Testar portas **UDP** (ex: DNS 53, NTP 123, SNMP 161, SIP 5060 — UDP é mais lento, então sempre especifique as portas):
```bash
sudo nmap -sU -p 53,123,161,5060 192.168.1.10
```

Auditoria rápida de vulnerabilidades/informações com scripts padrão (`-sC`) + versão (`-sV`):
```bash
sudo nmap -sC -sV -p 80,443 203.0.113.10
```

---

## Conexões
* Fluxo completo para investigar bloqueios: [Investigação de Bloqueios e Blacklist](./investigacao-bloqueios-blacklist.md)
* Outros comandos de rede no Linux: [Diagnóstico de Rede no Linux (CLI)](../../Redes/Troubleshooting-CLI/diagnostico-rede-linux.md)