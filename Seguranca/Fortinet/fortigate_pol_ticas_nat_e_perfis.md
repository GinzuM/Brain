# FortiGate - Políticas, NAT e Perfis de Segurança

Como montar uma política de firewall no FortiGate entendendo cada bloco (NAT, perfis NGFW e logging).

---

## Anatomia de uma Firewall Policy

Em **Policy & Objects → Firewall Policy → Create New**, você sempre preenche:

1. **Incoming Interface:** De onde o tráfego vem (ex: `LAN` ou `VLAN-IoT`).
2. **Outgoing Interface:** Para onde o tráfego vai (ex: `WAN` ou `SD-WAN`).
3. **Source:** Quem pode passar (use objetos de *Address* ou grupos de usuários, evite deixar `all` quando puder restringir).
4. **Destination:** Para onde pode ir (`all` para internet, ou um objeto específico).
5. **Service:** Quais portas/protocolos (`HTTP`, `HTTPS`, `DNS`, etc.).
6. **Action:** `ACCEPT` ou `DENY`.
7. **NAT:**
   * Para saída da LAN para a internet, ligue **NAT** usando *Use Outgoing Interface Address* (ou escolha um *IP Pool* se tiver vários IPs públicos).
   * Para tráfego entre duas redes internas (ex: `LAN` → `VLAN-Servidores`), deixe o **NAT desligado**.

---

## Perfis de Segurança (Security Profiles)

É aqui que o FortiGate deixa de ser um firewall comum (L3/L4) e vira um **NGFW (L7)**:

* **Web Filter:** Bloqueia sites por categoria (redes sociais, malware, apostas) ou URL específica.
* **Application Control:** Identifica e bloqueia aplicativos mesmo que tentem burlar porta (ex: Torrent, AnyDesk, jogos, streaming).
* **IPS (Intrusion Prevention):** Detecta e bloqueia tentativas de exploração de vulnerabilidades conhecidas (CVEs) passando pelo tráfego.
* **SSL/SSH Inspection:**
  * **Certificate Inspection:** Olha apenas o certificado e o SNI (não precisa instalar certificado nos PCs; suficiente para Web Filter básico).
  * **Deep Inspection:** Abre o tráfego HTTPS para o Antivírus/IPS lerem por dentro (exige instalar o certificado CA do FortiGate nos computadores da rede para não dar alerta de site inseguro).

---

## Dica de Logging
Sempre ligue **Log Allowed Traffic → All Sessions** nas políticas importantes durante testes ou auditorias (e ligue **Log Violation Traffic** nas regras de bloqueio). Sem log ativo, você fica cego na hora de descobrir por que algo parou de funcionar.

---

## Conexões
* Como debugar se uma política está bloqueando: [CLI e Diagnóstico FortiGate](./cli-diagnostico-fortigate.md)
* Voltar para a visão geral: [GUI e Arquitetura](./gui-e-arquitetura-fortigate.md)