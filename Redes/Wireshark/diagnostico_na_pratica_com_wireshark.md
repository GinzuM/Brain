# Diagnóstico na Prática com Wireshark

Cenários reais de troubleshooting onde abrir uma captura no Wireshark mata a dúvida em minutos.

---

## Cenário 1: Provar se um bloqueio é Firewall local ou Blacklist externa

Quando um site ou serviço externo simplesmente não abre a partir de um IP/prefixo:

1. Capture o tráfego tentando acessar o destino (`tcpdump` ou direto no Wireshark).
2. Aplique o filtro `ip.addr == <IP-DESTINO>`.
3. Observe o que acontece logo após o seu computador mandar o primeiro **`SYN`**:
   * **Só sai `SYN` e depois vários `[TCP Retransmission]` sem nenhuma resposta:** Alguém no meio do caminho (ou o firewall de destino/blacklist) está dando **`DROP` silencioso**.
   * **Volta um `RST` imediatamente (em menos de 1ms):** Provavelmente é um firewall **local** (ou o próprio servidor na LAN) recusando a porta.
   * **O 3-way handshake (`SYN` → `SYN,ACK` → `ACK`) fecha normal, você manda o `TLS Client Hello` (com o domínio no SNI) e aí vem um `RST`:** Bloqueio por inspeção de conteúdo / filtro de domínio (NGFW / IPS / bloqueio judicial).

---

## Cenário 2: Rede interna lenta ou "engasgando"

1. Abra a captura na interface da rede e vá no menu **Statistics → Conversations** (aba IPv4 ou TCP) e ordene por **Bytes** para ver na hora qual IP está sugando toda a banda.
2. Filtre por `tcp.analysis.retransmission || tcp.analysis.lost_segment`. Se a tela ficar cheia de linhas pretas/vermelhas, há perda de pacote real na rede (cabo ruim, Wi-Fi saturado ou gargalo de link).
3. Se o problema for demora só pra *começar* a abrir os sites, filtre por `dns` e veja o tempo entre a *Query* e a *Response*.

---

## Cenário 3: Dispositivo causando loop ou inundando a LAN (Broadcast / ARP)

1. Filtre por `arp`.
2. Se aparecer o mesmo MAC perguntando freneticamente *"Who has 192.168.x.x?"* dezenas de vezes por segundo, pode ser um equipamento fazendo varredura (malware/scanner) ou um dispositivo bugado.
3. Vá em **Statistics → Protocol Hierarchy** para ver rapidamente se Broadcast/ARP/STP estão consumindo uma fatia absurda dos pacotes.

---

## Cenário 4: Auditar o que um dispositivo IoT ou câmera está acessando

1. Capture o tráfego filtrando pelo IP do dispositivo (`ip.addr == 192.168.50.20`).
2. Filtre por `dns || tls.handshake.type == 1`.
3. Você vê exatamente todos os domínios na nuvem (às vezes servidores estranhos fora do país) com os quais o aparelho tenta falar, e descobre quais portas precisa liberar ou bloquear na VLAN de IoT.

---

## Conexões
* Lista de filtros usados aqui: [Filtros Essenciais](./filtros-essenciais.md)
* Como investigar no terminal antes de capturar: [Diagnóstico de Rede no Linux (CLI)](../Troubleshooting-CLI/diagnostico-rede-linux.md)