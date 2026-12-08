# Proxmox VE - Básico e Rede

Anotações rápidas sobre arquitetura de rede (`vmbr0`), diferença entre VM e Container LXC e comandos úteis no shell do host Proxmox.

---

## 1. VM vs. Container (LXC)

* **VM (KVM):** Virtualiza hardware completo (kernel próprio). Use para Windows, OPNsense/pfSense, Docker em produção (mais isolado) ou qualquer SO que precise de isolamento total.
* **LXC (Container):** Compartilha o kernel do próprio Proxmox. Muito mais leve (sobe em 2 segundos e usa pouquíssima RAM). Ótimo para serviços Linux simples como Pi-hole, UniFi Controller, Zabbix, Nginx ou servidores de teste.

---

## 2. Configuração de Rede Estática (`/etc/network/interfaces`)

No Proxmox, a placa física (ex: `eno1`) geralmente fica ligada a uma Linux Bridge (`vmbr0`), que é onde o IP de gerência do Proxmox e as placas das VMs se conectam.

Exemplo de `/etc/network/interfaces` com IP estático em formato CIDR:
```text
auto lo
iface lo inet loopback

iface eno1 inet manual

auto vmbr0
iface vmbr0 inet static
    address 192.0.2.10/24
    gateway 192.0.2.1
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0
```

Aplicar alteração de rede **sem precisar reiniciar o servidor** (requer `ifupdown2` instalado, padrão nas versões novas):
```bash
ifreload -a
```

*(Dica: se precisar passar várias VLANs pras VMs na mesma bridge, marque **VLAN aware** na `vmbr0` pela interface web ou adicione `bridge-vlan-aware yes` no arquivo).*

---

## 3. Comandos Rápidos no Shell do Proxmox

Listar todas as VMs e seus IDs/status:
```bash
qm list
```

Listar todos os containers LXC:
```bash
pct list
```

Entrar direto no terminal de um container LXC pelo ID (sem precisar de SSH):
```bash
pct enter <CT-ID>
```

Destravar uma VM que ficou presa em `lock` depois de um backup interrompido:
```bash
qm unlock <VM-ID>
```

---

## Conexões
* Hardware Dell e controladora RAID: [Dell PowerEdge e PERC H700](./dell-poweredge-perc-h700.md)
* Gerência remota fora de banda: [ipmitool e iDRAC](./ipmitool-e-idrac.md)