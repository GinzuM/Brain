---
titulo: "IPMI / iDRAC — Gerenciamento Remoto via ipmitool"
area: "infra"
tags: [ipmitool, idrac, dell, bios, linux, infra]
---

# IPMI / iDRAC — Gerenciamento Remoto via `ipmitool`

## Regra de Segurança no Terminal
Nunca passar a senha com `-P <senha>` na linha de comando (ela fica exposta no `ps aux` e no `~/.bash_history`). Use **`-a`** para digitar a senha de forma interativa ou **`-E`** lendo de uma variável de ambiente segura (`IPMITOOL_PASSWORD`).

## Comandos Essenciais
```bash
# Forçar o próximo boot a entrar direto na tela da BIOS
ipmitool -I lanplus -H 192.0.2.50 -U <USUARIO> -a chassis bootdev bios

# Verificar estado atual de energia
ipmitool -I lanplus -H 192.0.2.50 -U <USUARIO> -a chassis power status

# Reiniciar o servidor remotamente (hard reset)
ipmitool -I lanplus -H 192.0.2.50 -U <USUARIO> -a chassis power reset

# Consultar sensores de temperatura e ventilação (fans)
ipmitool -I lanplus -H 192.0.2.50 -U <USUARIO> -a sdr type temperature
```

## Notas Relacionadas
* [[proxmox-dell-perc-h700]]
