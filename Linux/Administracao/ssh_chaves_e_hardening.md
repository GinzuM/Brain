# SSH, Chaves e Hardening

Como configurar acesso SSH sem senha usando chaves `ed25519`, criar atalhos para servidores no `~/.ssh/config` e travar o SSH contra ataques de força bruta.

---

## 1. Gerar e Copiar Chave SSH (No seu PC)

Gerar um par de chaves moderno (`ed25519`):
```bash
ssh-keygen -t ed25519 -C "ginzu@notebook"
```

Enviar a chave pública para o servidor remoto (pede a senha só essa última vez):
```bash
ssh-copy-id usuario@192.0.2.10
```

---

## 2. Criar Atalhos no `~/.ssh/config`

Em vez de ficar digitando `ssh -p 2222 raphael@192.0.2.10` toda hora, crie/edite `~/.ssh/config` no seu PC:

```text
Host proxmox
    HostName 192.0.2.10
    User root
    Port 22
    IdentityFile ~/.ssh/id_ed25519

Host servidor-web
    HostName 203.0.113.50
    User raphael
    Port 2222
```

Depois disso, basta conectar com:
```bash
ssh proxmox
```

---

## 3. Hardening do Servidor SSH (`/etc/ssh/sshd_config`)

*(Só faça isso **depois** de testar e confirmar que o login com chave está funcionando!)*

Edite `/etc/ssh/sshd_config` (ou crie um arquivo em `/etc/ssh/sshd_config.d/99-hardening.conf`) com:
```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
```

Testar se a sintaxe está certa antes de reiniciar (evita se trancar fora):
```bash
sudo sshd -t
```

Aplicar as mudanças:
```bash
sudo systemctl restart ssh
```

---

## 4. Proteção contra Força Bruta (`fail2ban`)

O `fail2ban` lê os logs de erro de login e bane automaticamente no firewall quem ficar tentando adivinhar senha:

Instalar e ativar:
```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
```

Ver quantos IPs já foram banidos no SSH:
```bash
sudo fail2ban-client status sshd
```

---

## Conexões
* Liberar/restringir a porta do SSH no firewall local: [Firewall UFW](./firewall-ufw.md)
* Conceitos de menor privilégio: [Hardening e Defesa](../../Seguranca/Fundamentos-IBSEC/hardening-e-defesa.md)