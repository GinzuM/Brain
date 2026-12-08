# Interfaces, Portas e Uplink

Como configurar portas, entender aquelas letrinhas que aparecem na frente de cada interface e subir o link de internet (Uplink).

---

## O que significam as letras (Flags) nas Interfaces

Quando você abre **Interfaces** no WinBox (ou roda `/interface print`), aparecem umas letras na esquerda. Elas te dizem na hora o estado da porta:

* **`R` (Running):** Tem link físico ativo (cabo conectado e negociando velocidade com o outro lado). Se não tem `R`, o cabo está solto, rompido ou o aparelho do outro lado está desligado.
* **`S` (Slave):** Essa porta faz parte de uma **Bridge** (ou Bonding). Ou seja, ela é "escrava" da bridge — você não coloca IP direto nela, e sim na bridge.
* **`RS` (Running + Slave):** A combinação mais comum nas portas de rede local: o cabo está conectado e dando link (`R`) e a porta está dentro de uma bridge (`S`).
* **`X` (Disabled):** A porta está desativada manualmente (fica cinza claro).
* **`D` (Dynamic):** Interface criada automaticamente pelo sistema (ex: uma conexão VPN ativa ou interface temporária).

---

## Como configurar Portas e Bridge (WinBox)

A boa prática é deixar a `ether1` (ou `sfp1`) fora da bridge para ser o seu **Uplink (WAN)** e colocar as outras portas (`ether2` a `ether5`) dentro de uma bridge chamada `bridge-lan`.

1. Vá em **Bridge → aba Bridge** → clique em **`+`**, dê o nome `bridge-lan` e clique em OK.
2. Vá na aba **Ports** → clique em **`+`**, escolha a interface (ex: `ether2`) e a bridge (`bridge-lan`). Repita para as outras portas de LAN.
3. Para dar nome/comentário nas portas (ajuda demais no futuro), vá em **Interfaces**, dê dois cliques na porta ou clique no botão de comentário (ícone de folha amarela) e escreva ex: `Uplink-Operadora` ou `Switch-Sala`.

---

## Como ativar o Uplink (Link de Internet)

Existem 3 jeitos padrão de receber internet na `ether1` (ou `sfp1`):

### 1. Via DHCP (Modem em modo Router / IP dinâmico)
* **WinBox:** Vá em **IP → DHCP Client** → clique em **`+`** → escolha `ether1` → deixe **Add Default Route** em `yes` e dê OK.
* **Terminal:**
```routeros
/ip dhcp-client add interface=ether1 disabled=no add-default-route=yes
```

### 2. Via PPPoE (Modem/ONU em modo Bridge)
* **WinBox:** Vá em **PPP → aba Interface** → clique em **`+`** → escolha **PPPoE Client**.
  * Na aba **General**, escolha `ether1` em *Interfaces*.
  * Na aba **Dial Out**, coloque *User* e *Password* da operadora, marque **Add Default Route** e **Use Peer DNS**, e dê OK.
* **Terminal:**
```routeros
/interface pppoe-client add name=pppoe-out1 interface=ether1 user="usuario" password="senha" add-default-route=yes use-peer-dns=yes disabled=no
```

### 3. Via IP Fixo (Link Dedicado)
1. **Colocar o IP na porta:** **IP → Addresses → `+`** (ex: `203.0.113.2/30` na `ether1`).
2. **Criar a Rota Padrão:** **IP → Routes → `+`** → *Dst. Address*: `0.0.0.0/0` → *Gateway*: `203.0.113.1`.
3. **Configurar DNS:** **IP → DNS** → adicione `1.1.1.1` e `8.8.8.8` e marque **Allow Remote Requests** (só se o firewall estiver bloqueando DNS vindo da WAN!).

---

## Não esqueça do NAT (Masquerade)
Sem essa regra, o MikroTik navega, mas os computadores da LAN ficam sem internet:

* **WinBox:** **IP → Firewall → aba NAT → `+`**.
  * *Chain:* `srcnat`
  * *Out. Interface:* `ether1` (ou `pppoe-out1`)
  * *Aba Action:* `masquerade`

* **Terminal:**
```routeros
/ip firewall nat add chain=srcnat out-interface=ether1 action=masquerade comment="NAT Saida Internet"
```