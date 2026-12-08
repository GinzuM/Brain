# O que é e como funciona o Wireshark

O Wireshark é um analisador de pacotes (sniffer) que mostra, em tempo real ou a partir de um arquivo gravado (`.pcap`), tudo o que está entrando e saindo de uma interface de rede. Ele é o "microscópio" de redes: quando ping e traceroute não respondem o *porquê* de algo estar falhando, o Wireshark mostra a conversa exata pacote por pacote.

---

## O que dá para descobrir usando ele

* **Onde uma conexão está morrendo:** Ver se o destino nem responde (perda de pacote / `DROP` silencioso) ou se recusa na hora (`TCP RST`).
* **Causas de lentidão:** Achar retransmissões TCP, janelas cheias (*Zero Window*) ou DNS demorando para responder.
* **Tráfego em texto claro e vazamentos:** Protocolos sem criptografia (HTTP, FTP, Telnet, SNMP v1/v2, DNS comum) aparecem totalmente legíveis.
* **Para onde o tráfego HTTPS está indo:** Mesmo com HTTPS criptografado, você ainda consegue ver o IP de destino, a consulta DNS e o domínio no **SNI** (*Server Name Indication*) durante o aperto de mão TLS (`Client Hello`).
* **Problemas na rede local (Layer 2):** Tempestades de broadcast, loop de rede, conflito de IP (ARP) ou servidor DHCP intruso entregando IP errado.
* **Qualidade de VoIP:** Inspecionar sinalização SIP e até reconstruir e ouvir o áudio RTP de chamadas.

*(Limite importante: se o tráfego for HTTPS/TLS ou VPN, o Wireshark mostra quem falou com quem e quando, mas **não** mostra o conteúdo interno criptografado — a menos que você tenha a chave de sessão).*

---

## Como ler as 3 telas principais

Quando você abre uma captura, a interface se divide em três painéis:

1. **Lista de Pacotes (Topo):** Cada linha é um pacote capturado, mostrando tempo, IP de origem, IP de destino, protocolo e um resumo rápido (*Info*).
2. **Detalhes do Pacote (Meio):** Abre o pacote selecionado camada por camada (Modelo OSI/TCP-IP): Ethernet (MAC) → IPv4/IPv6 → TCP/UDP → Aplicação (HTTP, DNS, SIP, TLS).
3. **Bytes Brutos (Fundo):** O pacote em hexadecimal e ASCII puro.

---

## Capture Filter vs. Display Filter (Não confunda!)

* **Capture Filter (Filtro de Captura):** Aplicado *antes* de começar a gravar (usa sintaxe BPF, a mesma do `tcpdump`, ex: `host 203.0.113.10 and port 443`). Serve para não encher a RAM/disco capturando lixo. O que ficar de fora **não é salvo**.
* **Display Filter (Filtro de Visualização):** Aplicado *depois* na barra lá no topo (ex: `ip.addr == 203.0.113.10 && tcp.port == 443`). Ele só esconde o que você não quer ver naquele momento; os pacotes continuam no arquivo.

---

## Permissão no Ubuntu (Rodar sem abrir como `root`)

Nunca abra a interface gráfica do Wireshark com `sudo wireshark` (risco de segurança desnecessário). O jeito certo no Ubuntu é permitir que o seu usuário use o `dumpcap`:

Instalar e configurar a permissão de captura para usuários comuns (selecione **Sim/Yes** na tela azul):
```bash
sudo apt install wireshark
sudo dpkg-reconfigure wireshark-common
```

Adicionar o seu usuário ao grupo `wireshark` (depois faça logout e login de novo):
```bash
sudo usermod -aG wireshark $USER
```

---

## Conexões
* Próximo passo: [Filtros Essenciais](./filtros-essenciais.md)
* Captura em servidores sem tela: [tcpdump para Wireshark](./tcpdump-para-wireshark.md)
* Uso em telefonia: [Troubleshooting VoIP (sngrep e Wireshark)](../VoIP-SIP/troubleshooting-sngrep-wireshark.md)
* *Link futuro:* Administração geral e permissões em `Infra/Linux`