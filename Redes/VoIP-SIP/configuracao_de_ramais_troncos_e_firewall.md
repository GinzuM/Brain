# Configuração de Ramais, Troncos e Firewall (VoIP)

O que você precisa preencher na hora de subir um ramal, um tronco de operadora e o ajuste obrigatório de firewall pra não quebrar o SIP.

---

## 1. Configurando um Ramal (Telefone IP / Softphone)

Seja num Grandstream, Yealink, Intelbras ou MicroSIP/Zoiper, os campos básicos são sempre os mesmos:

* **SIP Server / Host:** IP ou domínio do PABX (ex: `192.168.10.10` ou `pabx.empresa.com.br`).
* **User ID / Username:** Número do ramal (ex: `1001`).
* **Authenticate ID:** Geralmente igual ao número do ramal (`1001`).
* **Password / Secret:** Senha forte do ramal (nunca use `1234` ou igual ao ramal, robôs varrem a porta 5060 o dia inteiro).
* **Transport:** `UDP` (mais comum), `TCP` ou `TLS`.
* **Codecs:** Priorize `alaw` (G.711a) e `ulaw` (G.711u).

---

## 2. Configurando um Tronco SIP (Operadora)

Existem dois jeitos comuns da operadora entregar o tronco pro seu PABX:

* **Por Registro (Usuário e Senha):** Seu PABX manda `REGISTER` pra operadora (comum quando você tem IP dinâmico ou link comum).
* **Por IP Fixo (IP Auth):** A operadora libera as chamadas vindas direto do seu IP público fixo, sem precisar de senha.

**O que sempre conferir no PABX (Asterisk / FreePBX / Issabel):**
* **External Address (IP Externo):** Colocar o IP público real da internet.
* **Local Networks:** Declarar todas as redes internas (ex: `192.168.0.0/16`, `10.0.0.0/8`) para o PABX saber quando usar IP privado e quando colocar o IP público no cabeçalho SIP/SDP.

---

## 3. Regra nº 1 de Firewall: DESATIVE O SIP ALG

O **SIP ALG** (Application Layer Gateway) é um recurso de roteadores que tenta "ajudar" reescrevendo os pacotes SIP no NAT, mas na prática ele corrompe o cabeçalho e causa áudio mudo ou queda de chamada.

Desativar SIP ALG no **MikroTik**:
```routeros
/ip firewall service-port disable sip
```

Conferir se realmente ficou desativado (`X` na frente):
```routeros
/ip firewall service-port print
```

---

## 4. Portas para liberar no Firewall (se o PABX estiver atrás de NAT)

Nunca abra a porta `5060` para o mundo inteiro (`0.0.0.0/0`). Restrinja a origem **apenas para os IPs da sua operadora VoIP** (e da sua VPN/filiais):

* **SIP:** UDP `5060` (somente IPs da operadora / filiais).
* **RTP:** UDP `10000-20000` (pode liberar mais aberto se os ramais forem externos, ou restrito aos IPs de mídia da operadora).