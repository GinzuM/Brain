---
titulo: "MikroTik — Troubleshooting SFP & ONU Stick"
area: "redes"
tags: [mikrotik, routeros, sfp, onu-stick, redes]
---

# MikroTik — Troubleshooting SFP & ONU Stick

## Contexto
Módulos SFP GPON (ONU Stick) em roteadores como o **MikroTik hEX S** frequentemente falham na auto-negociação de link ou não sobem interface após reboot.

## Comandos de Diagnóstico (RouterOS)
```routeros
# Checar leitura do módulo SFP, link, velocidade e potência óptica
/interface ethernet monitor sfp1 once

# Listar status físico e contadores de erro na porta SFP
/interface ethernet print stats where name=sfp1
```

## Ajustes Comuns de Estabilidade
Se o link oscilar ou permanecer em `no-link`:
1. Desabilitar `auto-negotiation` na interface `sfp1`.
2. Forçar manualmente `1Gbps full-duplex` (ou testar `2.5G` apenas em modelos com porta SFP+ compatível).
3. Verificar se a interface de gerência do ONU Stick responde via sub-rede estática configurada temporariamente na `sfp1`.

```routeros
/interface ethernet set sfp1 auto-negotiation=no speed=1Gbps full-duplex=yes
```

## Notas Relacionadas
* [[huawei-olt-diagnostico-onu]]
* [[mikrotik-vpn-l2tp-ipsec]]
