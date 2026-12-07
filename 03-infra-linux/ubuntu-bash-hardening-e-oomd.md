# Ubuntu - Scripts Bash, checagem de erros e OOMD

Em qualquer script Bash de automação, colocar no topo pra ele parar se der erro ou variável vazia em vez de sair quebrando o resto:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

Checagem rápida depois de configurar máquina ou subir serviço:

```bash
systemctl --failed
journalctl -p 3 -xb
sudo apt --fix-broken install
snap list
```

Sobre travamento por falta de RAM (`systemd-oomd`):
O OOMD mata o processo/cgroup que está comendo toda a memória antes de travar o desktop inteiro.

```bash
systemctl status systemd-oomd
oomctl
cat /etc/systemd/oomd.conf
```

Ver também: [[proxmox-dell-perc-h700]] [[mikrotik-vpn-l2tp-ipsec]]
#infra #ubuntu #bash #linux
