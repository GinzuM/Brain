# IPMI / iDRAC via ipmitool

Nunca passar a senha com `-P` direto no comando porque fica gravada no `~/.bash_history` e aparece no `ps aux`. Usa `-a` pra digitar na hora (ou `-E` pegando de variável de ambiente).

```bash
# forçar o próximo boot direto na BIOS
ipmitool -I lanplus -H 192.0.2.50 -U <usuario> -a chassis bootdev bios

# ver status de energia
ipmitool -I lanplus -H 192.0.2.50 -U <usuario> -a chassis power status

# reset remoto
ipmitool -I lanplus -H 192.0.2.50 -U <usuario> -a chassis power reset

# checar temperatura
ipmitool -I lanplus -H 192.0.2.50 -U <usuario> -a sdr type temperature
```

Ver também: [[proxmox-dell-perc-h700]]
#infra #ipmi #idrac #dell
