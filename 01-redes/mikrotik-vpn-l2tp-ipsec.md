# VPN L2TP/IPsec - Ubuntu no MikroTik

Quando a VPN não fecha entre o Ubuntu (`network-manager-l2tp` / strongSwan) e o MikroTik, quase sempre é divergência de algoritmo na Fase 1 (IKE) ou Fase 2 (ESP).

Evita deixar cifra velha ligada (3DES, MD5, DH Group 2). Alinha os dois lados igual:
- Phase 1 (IKE): `aes256-sha256-modp2048`
- Phase 2 (ESP): `aes256-sha256`

Pra ver exatamente onde está barrando na hora da conexão:

```bash
# no Ubuntu
journalctl -u NetworkManager -f
```

```routeros
# no MikroTik
/log print follow where topics~"ipsec|l2tp"
```

Ver também: [[diagnostico-bloqueios-nmap-wireshark]]
#redes #mikrotik #vpn #ubuntu
