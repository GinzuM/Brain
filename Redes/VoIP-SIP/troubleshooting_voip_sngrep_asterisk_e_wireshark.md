# Troubleshooting VoIP (sngrep, Asterisk e Wireshark)

Comandos diretos para investigar chamadas em tempo real no servidor Linux/PABX e analisar capturas no Wireshark.

---

## 1. `sngrep` (A melhor ferramenta de terminal pra SIP)

O `sngrep` mostra o diagrama de setas (`INVITE -> 200 OK -> ACK -> BYE`) ao vivo no terminal. Vale muito instalar em qualquer servidor Asterisk/FreePBX.

Instalar no Debian/Ubuntu:
```bash
sudo apt install sngrep
```

Abrir capturando todo o tráfego SIP na interface padrão:
```bash
sudo sngrep
```

Filtrar apenas chamadas envolvendo um ramal ou número específico:
```bash
sudo sngrep -c port 5060
```
*(Dentro do `sngrep`, aperte `F7` para filtrar por texto/ramal/IP e `Enter` em cima de uma chamada para ver o fluxo completo de pacotes e o SDP).*

---

## 2. Comandos na CLI do Asterisk

Entrar no console do Asterisk com nível de log útil (`rvvv`):
```bash
sudo asterisk -rvvv
```

### Se o PABX usa PJSIP (padrão mais novo)
Listar todos os ramais/endpoints e ver quem tá `Avail` (online) ou `Unavail` (offline):
```text
pjsip show endpoints
```

Ver status dos registros de troncos na operadora:
```text
pjsip show registrations
```

Ligar debug de pacotes SIP no console (para desligar, troque `on` por `off`):
```text
pjsip set logger on
```

### Se o PABX usa chan_sip (mais antigo / Issabel)
Listar ramais e latência (ms):
```text
sip show peers
```

Ver status dos troncos registrados:
```text
sip show registry
```

Ligar debug SIP no console (desligar com `sip set debug off`):
```text
sip set debug on
```

### Geral (funciona nos dois)
Ver todas as chamadas ativas no momento:
```text
core show channels
```

---

## 3. Captura com `tcpdump` para abrir no Wireshark

Capturar SIP (5060) e RTP (10000-20000) em um arquivo `.pcap`:
```bash
sudo tcpdump -i any -s 0 -w /tmp/debug_voip.pcap udp port 5060 or portrange 10000-20000
```

---

## 4. Filtros e Análise no Wireshark

* **`sip`** — Mostra só a sinalização (ótimo pra achar `401`, `403`, `488` ou falta de `ACK`).
* **`rtp`** — Mostra os pacotes de áudio passando (se não aparecer pacote nos dois sentidos, tá aí o áudio mudo).
* **`sip || rtp`** — Mostra sinalização e áudio juntos.
* **Menu `Telephony → VoIP Calls`:** Lista todas as chamadas da captura. Selecione uma e clique em **Flow Sequence** (desenha o fluxo inteiro) ou **Play Streams** (dá até pra ouvir o áudio da ligação pra ver se tá picotando).