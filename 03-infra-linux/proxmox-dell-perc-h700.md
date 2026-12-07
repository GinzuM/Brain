---
titulo: "Proxmox VE em Dell PowerEdge — PERC H700 e Rede CIDR"
area: "infra"
tags: [proxmox, dell, poweredge, perc-h700, virtualizacao, infra]
---

# Proxmox VE em Dell PowerEdge

## 1. Controladora RAID PERC H700
* A **PERC H700** opera exclusivamente como controladora RAID de hardware (não possui modo HBA / IT Mode nativo).
* **Evitar ZFS sobre RAID de hardware:** O ZFS precisa de acesso direto aos discos (SMART e controle de cache) para garantir integridade.
  * Com PERC H700: criar o array na controladora e usar **`LVM-Thin`** ou **`ext4`** no Proxmox.
  * Para usar ZFS corretamente: migrar para uma HBA em IT Mode (ex: PERC H310/HBA330 flasheada).
* Atualizar firmware da PERC e BIOS antes do deploy evita erros de detecção de discos e instabilidade no boot.

## 2. Configuração de Rede (CIDR)
Arquivo: `/etc/network/interfaces`
```text
auto vmbr0
iface vmbr0 inet static
    address 192.0.2.10/24
    gateway 192.0.2.1
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0
```

Aplicar alteração sem reiniciar o host (requer pacote `ifupdown2`):
```bash
ifreload -a
```

## Notas Relacionadas
* [[ipmitool-idrac-gerenciamento]]
* [[ubuntu-bash-hardening-e-oomd]]
