# Ubuntu no Active Directory (Ingresso em Domínio)

Passo a passo enxuto para ingressar estações ou servidores Ubuntu em um domínio Active Directory usando `realmd` + `sssd`.

---

## 1. Pré-requisitos (90% dos erros acontecem aqui)

* **DNS:** O Ubuntu precisa estar usando o **Controlador de Domínio (AD)** como servidor DNS primário. Se estiver apontando pro `8.8.8.8`, ele nunca vai achar o domínio.
* **Horário (NTP):** O relógio do Ubuntu não pode ter mais de 5 minutos de diferença pro servidor AD, senão o **Kerberos** recusa a autenticação na hora.

Conferir resolução do domínio antes de começar:
```bash
dig _ldap._tcp.dc._msdcs.empresa.local SRV +short
```

---

## 2. Instalar Pacotes e Descobrir o Domínio

Instalar os pacotes necessários no Ubuntu:
```bash
sudo apt update && sudo apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
```

Testar se o Ubuntu enxerga o domínio:
```bash
realm discover empresa.local
```

---

## 3. Ingressar no Domínio

Fazer o ingresso usando uma conta do AD com permissão para adicionar máquinas (vai pedir a senha no prompt):
```bash
sudo realm join -U administrador empresa.local
```

Ativar a criação automática da pasta `/home` quando um usuário do AD logar pela primeira vez:
```bash
sudo pam-auth-update --enable mkhomedir
```

---

## 4. Menor Privilégio (Quem pode logar e quem tem `sudo`)

Por padrão, qualquer usuário do AD pode conseguir logar na máquina. Restrinja o acesso apenas a quem precisa:

Negar todos primeiro e liberar só um grupo específico do AD:
```bash
sudo realm deny --all
sudo realm permit -g "TI-Admins@empresa.local"
```

Para dar permissão de `sudo` apenas a um grupo do AD, crie um arquivo com `sudo visudo -f /etc/sudoers.d/ad-admins`:
```text
%TI-Admins@empresa.local ALL=(ALL) ALL
```

---

## 5. Troubleshooting Rápido

Testar se o Linux está puxando o usuário do AD corretamente:
```bash
id usuario@empresa.local
```

Ver status do domínio ingressado:
```bash
realm list
```

Reiniciar o SSSD e olhar logs se o login falhar:
```bash
sudo systemctl restart sssd
journalctl -u sssd -n 50 --no-pager
```

---

## Conexões
* Princípio de menor privilégio: [Hardening e Defesa](../../Seguranca/Fundamentos-IBSEC/hardening-e-defesa.md)
* Logs de serviço: [Systemd, Logs e Serviços](../Administracao/systemd-logs-e-servicos.md)