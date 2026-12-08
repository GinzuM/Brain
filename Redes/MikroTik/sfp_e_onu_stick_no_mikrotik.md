# SFP e ONU Stick no MikroTik

Dicas práticas para quando você espeta um módulo SFP GPON (ONU Stick) direto no MikroTik (como no **hEX S** ou RB4011/RB5009) e o link não sobe ou fica oscilando.

---

## Problema clássico
Módulos ONU Stick frequentemente encrencam com a **auto-negociação** da porta SFP do MikroTik: a porta fica em `no-link`, demora para subir ou cai depois de um reboot.

---

## Comandos de Diagnóstico (RouterOS)

Ver leitura óptica (Rx/Tx em dBm), temperatura, voltagem, status do link e velocidade negociada na `sfp1`:
```routeros
/interface ethernet monitor sfp1 once
```

Ver contadores de erro físico (pacotes corrompidos, drops, FCS errors) na porta SFP:
```routeros
/interface ethernet print stats where name=sfp1
```

---

## Ajustes para estabilizar o Link

Se o link ficar oscilando ou não subir:

1. **Desative o Auto-Negotiation** e force a velocidade manualmente para `1Gbps full-duplex` (só use `2.5G` se o modelo do MikroTik tiver porta **SFP+** compatível).
   * **WinBox:** **Interfaces → `sfp1` → aba Ethernet** → desmarque *Auto Negotiation* e marque `1G baseT full` / `1G baseX`.
   * **Terminal:**
```routeros
/interface ethernet set sfp1 auto-negotiation=no speed=1Gbps full-duplex=yes
```

2. **Acessar a tela de gerência do ONU Stick:**
   * Como o stick geralmente tem um IP próprio de gerência (ex: `192.168.1.1`), basta adicionar temporariamente um IP na mesma faixa direto na interface `sfp1` (ex: `192.168.1.2/24`) e criar um masquerade para a `sfp1` para conseguir abrir o painel web/SSH dele pelo seu PC.