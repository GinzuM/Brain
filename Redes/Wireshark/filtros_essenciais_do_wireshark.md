# Filtros Essenciais do Wireshark (Display Filters)

Cola rápida dos filtros que mais resolvem problemas no dia a dia. É só colar na barra de filtro no topo do Wireshark e apertar Enter (se a barra ficar verde, a sintaxe tá certa; se ficar vermelha, tem erro).

---

## 1. Isolar IPs, Sub-redes e Portas

Tudo que entra ou sai de um IP específico:
```text
ip.addr == 203.0.113.10
```

Apenas tráfego saindo de uma origem (`src`) para um destino (`dst`):
```text
ip.src == 192.168.1.50 && ip.dst == 203.0.113.10
```

Filtrar uma sub-rede inteira (ex: VLAN de IoT):
```text
ip.addr == 192.168.50.0/24
```

Filtrar por porta TCP ou UDP:
```text
tcp.port == 443
```

Combinar IP + Porta + excluir tráfego chato (ex: tirar SSH da tela):
```text
ip.addr == 203.0.113.10 && !(tcp.port == 22)
```

---

## 2. Caçar Bloqueios, Quedas e Lentidão (TCP)

Conexões derrubadas à força com **RST** (muito comum em bloqueio ativo de firewall/IPS ou porta fechada):
```text
tcp.flags.reset == 1
```

Pacotes sendo reenviados sem resposta (**Retransmissão** — indício clássico de perda de pacote, link ruim ou `DROP` silencioso/blacklist):
```text
tcp.analysis.retransmission
```

Ver só o início de novas conexões (pacote **SYN** sem ACK):
```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Ver todos os alertas de problema que o próprio Wireshark detectou (pacotes fora de ordem, janela zerada, retransmissões):
```text
tcp.analysis.flags
```

---

## 3. DNS, HTTPS (TLS) e Web

Ver todas as consultas e respostas de DNS:
```text
dns
```

Ver apenas consultas DNS que falharam (domínio não existe = `NXDOMAIN` / código 3, ou erro de servidor = `SERVFAIL` / código 2):
```text
dns.flags.rcode != 0
```

Ver o aperto de mão HTTPS/TLS (ótimo para conferir o domínio no campo **SNI** dentro do `Client Hello`):
```text
tls.handshake.type == 1
```

Filtrar tráfego HTTP (texto claro) buscando apenas requisições GET ou POST:
```text
http.request.method == "GET" || http.request.method == "POST"
```

---

## 4. Rede Local (Layer 2: ARP, DHCP e ICMP)

Ver apenas requisições/respostas ARP (achar conflito de IP ou tempestade ARP):
```text
arp
```

Ver negociação de IP automático (DHCP Discover / Offer / Request / ACK):
```text
dhcp
```

Ver apenas pings (ICMP):
```text
icmp
```

---

## Dica de ouro: Follow Stream
Clicar com o botão direito em cima de qualquer pacote TCP/UDP/HTTP e escolher **Follow → TCP Stream** (ou **HTTP Stream**) junta toda a conversa daquela conexão numa janela limpa e já aplica o filtro automático daquele fluxo pra você.

---

## Conexões
* Voltar para o básico: [O que é e como funciona](./o-que-e-e-como-funciona.md)
* Casos reais de uso: [Diagnóstico na Prática](./diagnostico-na-pratica.md)
* Filtros específicos de telefonia: [Troubleshooting VoIP](../VoIP-SIP/troubleshooting-sngrep-wireshark.md)