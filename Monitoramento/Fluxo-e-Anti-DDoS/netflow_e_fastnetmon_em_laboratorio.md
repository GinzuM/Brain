# NetFlow e FastNetMon Community (Alternativa Open-Source / Lab)

Se você quiser estudar detecção de ataques DDoS e análise de NetFlow/sFlow/IPFIX no seu laboratório (sem precisar da licença comercial do Wanguard), o **FastNetMon Community** é a melhor ferramenta gratuita para isso.

---

## O que o FastNetMon faz

Ele escuta fluxos (NetFlow v5/v9, IPFIX, sFlow) ou pacotes espelhados de um roteador (ex: MikroTik) e calcula em tempo real quantos **Mbps** e **PPS (pacotes por segundo)** cada IP da sua rede está recebendo ou enviando.

Se um IP estourar o limite configurado:
1. Ele dispara um script customizado (ex: mandar alerta no Telegram, adicionar o IP numa *Address List* do MikroTik ou anunciar em Blackhole via ExaBGP).
2. Registra o dump dos pacotes do ataque para você analisar depois.

---

## Instalação Rápida no Ubuntu/Debian

O projeto oferece um instalador oficial para a versão Community:
```bash
wget https://install.fastnetmon.com/installer -O installer
chmod +x installer
sudo ./installer -install_community_edition
```

---

## Comandos Essenciais de Operação

Abrir o monitor em tempo real no terminal (mostra o ranking de IPs consumindo mais banda e PPS no segundo):
```bash
sudo fastnetmon_client
```

Ver status do serviço:
```bash
sudo systemctl status fastnetmon
```

Arquivo principal de configuração (onde você ativa `netflow = on`, define a porta `2055`, cadastra suas sub-redes em `/etc/networks_list` e ajusta os limiares de PPS/Mbps):
```bash
sudo nano /etc/fastnetmon.conf
```

*(Sempre adicione os blocos de IP da sua rede em `/etc/networks_list` — ex: `192.168.88.0/24` — senão o FastNetMon ignora os fluxos por não saber quais IPs pertencem a você).*

---

## Conexões
* Versão comercial usada em provedores: [Wanguard - Arquitetura e Operação](./wanguard-arquitetura-e-operacao.md)
* Analisar tráfego em tempo real direto no roteador: [Diagnóstico MikroTik](../../Redes/MikroTik/diagnostico-mikrotik.md)