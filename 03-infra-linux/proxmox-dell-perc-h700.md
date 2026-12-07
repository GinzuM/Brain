# Proxmox em Dell PowerEdge (PERC H700 e Rede)

Sobre a controladora PERC H700:
- Ela é RAID de hardware puro, não tem modo HBA / IT Mode.
- Não inventar de subir ZFS em cima do RAID dela porque o ZFS perde controle direto de SMART e cache. Com a H700, cria o RAID na controladora e usa `LVM-Thin` ou `ext4` no Proxmox.
- Sempre atualizar firmware da PERC e da BIOS antes de colocar em produção pra não dar erro bobo de disco ou boot.

Ajuste de rede estática em `/etc/network/interfaces`:

```text
auto vmbr0
iface vmbr0 inet static
    address 192.0.2.10/24
    gateway 192.0.2.1
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0
```

Aplicar sem derrubar o servidor (precisa do `ifupdown2` instalado):

```bash
ifreload -a
```

Ver também: [[ipmitool-idrac-gerenciamento]] [[ubuntu-bash-hardening-e-oomd]]
#infra #proxmox #dell
