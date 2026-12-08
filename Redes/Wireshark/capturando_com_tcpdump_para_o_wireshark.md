# Capturando com `tcpdump` para abrir no Wireshark

Em servidores Linux (Proxmox, Ubuntu Server, PABX, firewall) você quase nunca tem interface gráfica. O fluxo padrão é capturar os pacotes pelo terminal usando `tcpdump`, salvar num `.pcap` e puxar o arquivo para abrir no Wireshark do seu notebook.

---

## 1. Comandos de captura no servidor

Capturar tudo de um IP específico na interface `eth0` sem cortar o tamanho dos pacotes (`-s 0`) e salvar em `/tmp/captura.pcap`:
```bash
sudo tcpdump -i eth0 -s 0 -w /tmp/captura.pcap host 203.0.113.10
```

Capturar apenas um IP e portas específicas (ex: HTTP e HTTPS):
```bash
sudo tcpdump -i any -s 0 -w /tmp/debug_web.pcap host 203.0.113.10 and '(port 80 or port 443)'
```

Capturar tráfego excluindo a sua própria sessão SSH (evita gravar um milhão de pacotes da sua própria tela):
```bash
sudo tcpdump -i eth0 -s 0 -w /tmp/sem_ssh.pcap not port 22
```

Limitar a quantidade de pacotes (ex: parar sozinho após 500 pacotes pra não encher o disco):
```bash
sudo tcpdump -i eth0 -c 500 -w /tmp/amostra.pcap
```

Ver rápido na tela sem salvar arquivo (`-n` não resolve DNS, deixa bem mais rápido):
```bash
sudo tcpdump -i eth0 -n host 203.0.113.10
```

*(Aperte `Ctrl + C` para parar a captura a qualquer momento).*

---

## 2. Puxar o `.pcap` para o seu notebook via `scp`

Rode no terminal do **seu notebook** para baixar o arquivo do servidor:
```bash
scp usuario@<IP-DO-SERVIDOR>:/tmp/captura.pcap ~/Downloads/
```

Depois é só abrir direto no Wireshark:
```bash
wireshark ~/Downloads/captura.pcap &
```

---

## 3. Boas práticas de segurança

* **Apague o `.pcap` do servidor** depois de baixar (`rm /tmp/captura.pcap`) para não deixar lixo ocupando disco nem dados sensíveis soltos.
* **Nunca suba `.pcap` pro GitHub:** Um arquivo de captura pode conter senhas em texto claro, tokens de sessão, IPs internos e dados de clientes.

---

## Conexões
* Como filtrar o arquivo depois de abrir: [Filtros Essenciais](./filtros-essenciais.md)
* Outros comandos de rede no terminal: [Diagnóstico de Rede no Linux (CLI)](../Troubleshooting-CLI/diagnostico-rede-linux.md)
* Captura nativa no roteador: [Packet Sniffer no MikroTik](../MikroTik/diagnostico-mikrotik.md)