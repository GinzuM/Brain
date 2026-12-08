# Investigação de Bloqueios e Blacklist

Roteiro passo a passo para quando um site, API ou serviço externo para de abrir e você precisa provar com evidência técnica se o problema é na sua rede, na operadora ou um bloqueio/blacklist no destino.

---

## Passo 1: Confirmar se não é DNS

Antes de culpar rota ou firewall, veja se o nome está resolvendo direito e compare com um DNS público:
```bash
dig +short exemplo.com.br
dig @1.1.1.1 +short exemplo.com.br
```

---

## Passo 2: Rastrear o caminho (`mtr`)

Veja até qual salto o pacote chega e se existe perda de pacote ou loop de rota no meio do caminho:
```bash
mtr -rwzc 10 203.0.113.10
```
* Se o tráfego morre logo nos primeiros saltos (IPs internos ou da sua operadora): problema de rota local/ISP.
* Se chega até a borda do destino (ou morre só no último salto): pode ser apenas ICMP bloqueado ou bloqueio de IP no destino.

---

## Passo 3: Testar a porta com `--reason` (`nmap`)

```bash
nmap -Pn -sT -p 80,443 --reason 203.0.113.10
```
* **`filtered` (no-response):** O destino (ou um firewall no caminho) está ignorando seus pacotes (`DROP` silencioso — muito comum em blacklist de IP).
* **`closed` (reset):** Alguém devolveu `RST` ativamente.

---

## Passo 4: Validar no nível de pacote (`tcpdump` + Wireshark)

Se o `nmap` deu `open` mas o site ainda não carrega, ou se você precisa de prova irrefutável:

```bash
sudo tcpdump -i eth0 -s 0 -w /tmp/debug_bloqueio.pcap host 203.0.113.10
```

Abra no Wireshark e verifique:
* Só sai `SYN` seguido de `tcp.analysis.retransmission` → **`DROP` / Blacklist**.
* Fecha o handshake TCP, manda o `TLS Client Hello` (SNI) e recebe `tcp.flags.reset == 1` → **Bloqueio por domínio/SNI ou WAF**.

---

## Passo 5: Teste de contraprova (Outro IP público)

Teste o mesmo destino saindo de outro link (ex: 4G do celular ou outra VPN). Se abrir normal no outro IP e falhar só no seu IP fixo, consulte se o seu bloco/IP caiu em alguma lista de reputação (AbuseIPDB, Spamhaus, Talos).

---

## Conexões
* Detalhes de análise de pacotes: [Diagnóstico na Prática com Wireshark](../../Redes/Wireshark/diagnostico-na-pratica.md)
* Comandos do Nmap: [Nmap na Prática](./nmap-na-pratica.md)
* Comandos de terminal: [Diagnóstico de Rede no Linux (CLI)](../../Redes/Troubleshooting-CLI/diagnostico-rede-linux.md)