---
titulo: "Ubuntu — Scripts Bash Seguros, Auditoria e systemd-oomd"
area: "infra"
tags: [ubuntu, bash, linux, systemd, oomd, automacao, infra]
---

# Ubuntu — Automação Bash & Estabilidade

## 1. Cabeçalho Padrão de Hardening em Bash
Sempre iniciar scripts de provisionamento/automação em modo estrito para abortar imediatamente em caso de erro ou variável não declarada:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

## 2. Auditoria Rápida Pós-Provisionamento
```bash
# Listar unidades systemd com falha
systemctl --failed

# Exibir apenas erros críticos do boot atual
journalctl -p 3 -xb

# Verificar integridade de pacotes .deb e listar snaps ativos
sudo apt --fix-broken install
snap list
```

## 3. Proteção de Memória (`systemd-oomd`)
Atua antes do travamento total por exaustão de RAM (OOM Killer do kernel), encerrando apenas o cgroup/processo problemático.

```bash
# Status do serviço e estado atual dos grupos monitorados
systemctl status systemd-oomd
oomctl

# Revisar limites configurados
cat /etc/systemd/oomd.conf
```

## Notas Relacionadas
* [[proxmox-dell-perc-h700]]
* [[mikrotik-vpn-l2tp-ipsec]]
