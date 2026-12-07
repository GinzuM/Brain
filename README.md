# Ginzu Brain

> *Segundo cérebro técnico: runbooks de operação, comandos rápidos, labs de redes, cibersegurança e anotações de estudo.*

Organizado com **notas atômicas** (um assunto por arquivo) e compatível com **Obsidian** via links internos (`[[nota]]`).

---

## Mapa do Cofre

```mermaid
graph LR
    BRAIN((GINZU BRAIN)) --> R[01-redes]
    BRAIN --> S[02-seguranca]
    BRAIN --> I[03-infra-linux]
    BRAIN --> D[04-dev-automacao]

    R --> R1[MikroTik SFP / ONU]
    R --> R2[VPN L2TP/IPsec]
    R --> R3[UniFi Discovery & Wi-Fi]
    R --> R4[OLT Huawei GPON]

    S --> S1[OPNsense VLAN IoT]
    S --> S2[Bloqueios Nmap/Wireshark]

    I --> I1[Proxmox Dell PERC H700]
    I --> I2[IPMI / iDRAC]
    I --> I3[Ubuntu Bash & OOMD]

    D --> D1[Vercel & Supabase RLS]
```

---

## Estrutura de Diretórios

```text
Brain/
├── .gitignore
├── README.md
├── _templates/
│   └── nota-tecnica.md
├── 01-redes/
│   ├── huawei-olt-diagnostico-onu.md
│   ├── mikrotik-sfp-e-onu-stick.md
│   ├── mikrotik-vpn-l2tp-ipsec.md
│   └── unifi-discovery-e-canais.md
├── 02-seguranca/
│   ├── diagnostico-bloqueios-nmap-wireshark.md
│   └── opnsense-isolamento-vlan-iot.md
├── 03-infra-linux/
│   ├── ipmitool-idrac-gerenciamento.md
│   ├── proxmox-dell-perc-h700.md
│   └── ubuntu-bash-hardening-e-oomd.md
└── 04-dev-automacao/
    └── vercel-supabase-hardening-rls.md
```

---

## Índice Rápido

### `01-redes/`
* [`huawei-olt-diagnostico-onu.md`](./01-redes/huawei-olt-diagnostico-onu.md) — Modos de privilégio, consulta de ONUs e referência de sinal óptico GPON.
* [`mikrotik-sfp-e-onu-stick.md`](./01-redes/mikrotik-sfp-e-onu-stick.md) — Troubleshooting de SFP, auto-negociação e ONU Stick no RouterOS.
* [`mikrotik-vpn-l2tp-ipsec.md`](./01-redes/mikrotik-vpn-l2tp-ipsec.md) — Alinhamento de cifras Phase 1/2 e debug entre Ubuntu e MikroTik.
* [`unifi-discovery-e-canais.md`](./01-redes/unifi-discovery-e-canais.md) — Localização de APs offline via Layer 2 e planejamento de canais 2.4/5 GHz.

### `02-seguranca/`
* [`diagnostico-bloqueios-nmap-wireshark.md`](./02-seguranca/diagnostico-bloqueios-nmap-wireshark.md) — Fluxo prático de diagnóstico com `mtr`, `nmap`, `tcpdump` e filtros Wireshark.
* [`opnsense-isolamento-vlan-iot.md`](./02-seguranca/opnsense-isolamento-vlan-iot.md) — Regras Top-Down com alias RFC1918 para bloquear movimentação lateral.

### `03-infra-linux/`
* [`ipmitool-idrac-gerenciamento.md`](./03-infra-linux/ipmitool-idrac-gerenciamento.md) — Controle de energia, sensores e boot direto para BIOS sem expor senha no shell.
* [`proxmox-dell-perc-h700.md`](./03-infra-linux/proxmox-dell-perc-h700.md) — Cuidados com RAID de hardware vs. ZFS e ajuste de rede CIDR no Proxmox VE.
* [`ubuntu-bash-hardening-e-oomd.md`](./03-infra-linux/ubuntu-bash-hardening-e-oomd.md) — Modo estrito em scripts Bash, auditoria pós-boot e proteção de RAM com `systemd-oomd`.

### `04-dev-automacao/`
* [`vercel-supabase-hardening-rls.md`](./04-dev-automacao/vercel-supabase-hardening-rls.md) — Separação de chaves `.env`, Row Level Security (RLS) e validação server-side.
