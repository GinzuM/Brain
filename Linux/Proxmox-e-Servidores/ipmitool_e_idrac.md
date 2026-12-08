# Gerenciamento Remoto via `ipmitool` (iDRAC / IPMI)

Comandos para ligar, desligar, checar temperatura e forçar boot direto na BIOS de servidores (como Dell PowerEdge com iDRAC) sem precisar estar na frente da máquina ou abrir o console web Java antigo.

---

## Regra de Segurança Obrigatória
**Nunca** passe a senha direto no comando com `-P SuaSenha`. Se fizer isso, a senha fica gravada em texto claro no `~/.bash_history` e aparece para outros usuários no `ps aux`.

* Use **`-a`** para o `ipmitool` pedir a senha de forma oculta na hora.
* Ou exporte a variável `IPMI_PASSWORD` e use **`-E`**.

---

## Comandos Essenciais

Instalar no Ubuntu:
```bash
sudo apt install ipmitool
```

Ver se o servidor está ligado ou desligado:
```bash
ipmitool -I lanplus -H 192.0.2.50 -U <usuario> -a chassis power status
```

Forçar o próximo boot a entrar direto na **BIOS** (muito útil para mexer na PERC ou ordem de boot):
```bash
ipmitool -I lanplus -H 192.0.2.50 -U <usuario> -a chassis bootdev bios
```

Dar um reset remoto (equivalente a apertar o botão reset):
```bash
ipmitool -I lanplus -H 192.0.2.50 -U <usuario> -a chassis power reset
```

Ligar (`on`) ou desligar suavemente pelo ACPI (`soft` — prefira `soft` antes de usar `off`):
```bash
ipmitool -I lanplus -H 192.0.2.50 -U <usuario> -a chassis power soft
```

Checar sensores de temperatura e ventoinhas:
```bash
ipmitool -I lanplus -H 192.0.2.50 -U <usuario> -a sdr type temperature
```

---

## Conexões
* Servidor onde isso é aplicado: [Dell PowerEdge e PERC H700](./dell-poweredge-perc-h700.md)
* Boas práticas de credenciais: [Hardening e Defesa](../../Seguranca/Fundamentos-IBSEC/hardening-e-defesa.md)