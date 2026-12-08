# Conceitos e Arquitetura (VoIP / SIP)

Resumo direto de como uma ligação VoIP funciona por baixo dos panos — essencial pra entender por que o áudio fica mudo ou a ligação cai.

---

## A regra de ouro: Sinalização vs. Áudio

Muita gente acha que tudo passa na porta `5060`, mas o VoIP divide o trabalho em **dois protocolos diferentes**:

* **SIP (Sinalização):** É o "porteiro" que toca o telefone, avisa quem tá ligando, negocia o codec e desliga a chamada.
  * Portas padrão: **UDP/TCP `5060`** (SIP normal) ou **TCP `5061`** (SIP com TLS/criptografia).
* **RTP (Mídia / Áudio):** É onde a voz realmente trafega depois que a pessoa atende.
  * Portas padrão: **UDP `10000` a `20000`** (padrão do Asterisk/FreePBX; alguns provedores usam outras faixas altas).

*(É por isso que às vezes o telefone toca normal, você atende, mas não ouve nada: o SIP na porta 5060 passou, mas o RTP nas portas altas foi bloqueado pelo firewall ou deu problema de NAT).*

---

## Como uma ligação acontece (Fluxo básico)

1. **`REGISTER`:** O telefone IP (ou softphone) avisa o PABX: *"Oi, sou o ramal 1001, tô ligado nesse IP aqui"*.
2. **`INVITE`:** Você disca; o telefone manda um convite pro PABX dizendo quem quer chamar e quais codecs de áudio aceita (isso vai dentro do **SDP**).
3. **`100 Trying` / `180 Ringing`:** O PABX avisa que tá tentando completar e que o outro telefone tá tocando.
4. **`200 OK`:** A pessoa atendeu.
5. **`ACK`:** Confirmação de que o `200 OK` chegou (se o `ACK` não chegar, a ligação cai em ~30 segundos!).
6. **Fluxo RTP:** Áudio rolando nos dois sentidos.
7. **`BYE`:** Alguém desligou o telefone.

---

## Codecs de áudio mais usados

O codec define a qualidade da voz e quanta banda ela consome:

* **`alaw` (G.711a) / `ulaw` (G.711u):** Áudio sem compressão, qualidade excelente (padrão no Brasil é `alaw`, mas deixar os dois habilitados evita dor de cabeça). Consome ~80–100 kbps por chamada.
* **`g729`:** Muito comprimido (~30 kbps), bom pra links ruins/rádio, mas exige licença em alguns sistemas ou consome mais CPU pra transcodificar.
* **`opus`:** Moderno, excelente qualidade e se adapta bem à perda de pacote (muito usado em WebRTC e softphones novos).