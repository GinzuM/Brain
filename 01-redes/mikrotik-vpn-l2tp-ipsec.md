---
titulo: "VPN L2TP/IPsec — Ubuntu <-> MikroTik"
area: "redes"
tags: [mikrotik, vpn, l2tp, ipsec, ubuntu, redes]
---

# VPN L2TP/IPsec — Ubuntu <-> MikroTik

## Causa Comum de Falha na Autenticação
Falhas de conexão entre cliente Linux (`network-manager-l2tp` / `strongSwan` / `Libreswan`) e RouterOS geralmente decorrem de divergência nas propostas criptográficas de **Phase 1 (IKE)** e **Phase 2 (ESP)**.

## Hardening de Propostas (Evitar Cifras Legadas)
* Desativar algoritmos fracos/obsoletos (`3DES`, `MD5`, `DH Group 2` / `modp1024` quando houver suporte a grupos maiores).
* Alinhar ambos os lados explicitamente:
  * **Phase 1 (IKE):** `aes256-sha256-modp2048`
  * **Phase 2 (ESP):** `aes256-sha256`

## Debug em Tempo Real
**No Ubuntu (cliente):**
```bash
journalctl -u NetworkManager -f
```

**No MikroTik (servidor):**
```routeros
/log print follow where topics~"ipsec|l2tp"
```

## Notas Relacionadas
* [[ubuntu-bash-hardening-e-oomd]]
* [[diagnostico-bloqueios-nmap-wireshark]]
