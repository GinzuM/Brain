# Códigos SIP e Erros Comuns

Tradução rápida das saídas SIP que aparecem nos logs/sngrep e como resolver os 4 problemas mais clássicos do dia a dia.

---

## Códigos de Resposta SIP (Os que mais aparecem)

* **`100 Trying`** — O servidor recebeu o pedido e está processando.
* **`180 Ringing`** — O telefone do destino está tocando.
* **`183 Session Progress`** — Áudio antecipado (ex: mensagem da operadora "este número não existe" antes de atender).
* **`200 OK`** — Deu certo (registro aceito ou chamada atendida).
* **`401 Unauthorized` / `407 Proxy Auth Required`** — Normal na primeira tentativa (o servidor está pedindo o hash da senha). Se ficar em loop infinito de 401/407, a **senha ou usuário estão errados**.
* **`403 Forbidden`** — Acesso negado (IP não autorizado na operadora, conta bloqueada ou sem saldo/rota).
* **`404 Not Found`** — Número discado não existe ou não bateu em nenhuma rota de saída/entrada.
* **`408 Request Timeout`** — Sem resposta do outro lado (firewall bloqueando, IP errado ou telefone offline).
* **`486 Busy Here`** — Ocupado (ou o ramal está com "Não Perturbe / DND" ativado).
* **`488 Not Acceptable Here`** — Incompatibilidade de **Codec** ou criptografia (um lado só aceita um codec que o outro não tem).
* **`503 Service Unavailable`** — Operadora fora do ar, tronco caiu ou limite de canais simultâneos estourou.
* **`603 Decline`** — A pessoa rejeitou a chamada manualmente.

---

## Os 4 Erros Clássicos de VoIP (e onde mexer)

### 1. Telefone toca, atende, mas fica mudo (ou só um lado ouve)
* **Causa:** Problema de **NAT** no SDP (o PABX mandou o IP privado `192.168.x.x` pro lado de fora), **SIP ALG** ligado no roteador ou portas **RTP (`10000-20000 UDP`)** bloqueadas no firewall.
* **Onde checar:** Desative SIP ALG, confira *External Address* e *Local Networks* no PABX e veja no `sngrep` qual IP está indo no campo `c=IN IP4` dentro do SDP.

### 2. A ligação funciona normal, mas cai cravado em 30 (ou 32) segundos
* **Causa:** O pacote **`ACK`** (confirmação do `200 OK`) não chegou de volta no PABX. O protocolo espera ~32 segundos e derruba a chamada por segurança.
* **Onde checar:** Quase sempre é NAT mal configurado (cabeçalho `Contact:` indo com IP privado) ou SIP ALG estragando o roteamento do `ACK`.

### 3. Ramal não registra (`401` em loop ou `408 Timeout`)
* **`408`:** Firewall bloqueando a porta `5060`, IP do servidor errado ou Fail2Ban do próprio PABX bloqueou o IP do cliente por tentativas erradas.
* **`401` infinito:** Senha errada ou *Authenticate ID* diferente do cadastro.

### 4. Voz robotizada, picotando ou com eco
* **Causa:** **Jitter** (variação de latência) ou **perda de pacote** na rede, ou falta de QoS (alguém baixando arquivo pesado e sufocando o link).
* **Onde checar:** Roda `mtr` pro IP da operadora/PABX pra ver se tem perda de pacote e confere se o telefone não tá num Wi-Fi ruim.