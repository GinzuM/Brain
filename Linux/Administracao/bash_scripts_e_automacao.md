# Bash Scripts e Automação

Boas práticas para escrever scripts Bash limpos no Ubuntu (provisionamento de máquina, backups, rotinas de rede) sem risco de o script continuar rodando e quebrar tudo quando um comando falha.

---

## 1. Cabeçalho Obrigatório (Modo Estrito)

Sempre comece qualquer script sério com essas duas linhas no topo:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

O que cada letra faz:
* **`-e`:** Para o script na hora se qualquer comando retornar erro.
* **`-u`:** Dá erro se você tentar usar uma variável que não foi definida (evita tragédias como `rm -rf "$PASTA_VAZIA/"`).
* **`-o pipefail`:** Se um comando no meio de um pipe (`cmd1 | cmd2`) falhar, o script inteiro falha em vez de ignorar o erro.

---

## 2. Estrutura Básica de Script de Provisionamento

Exemplo limpo de estrutura com variáveis, checagem de root e log simples:

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ $EUID -ne 0 ]]; then
  echo "Rode este script com sudo."
  exit 1
fi

echo "[1/2] Atualizando pacotes..."
apt update && apt upgrade -y

echo "[2/2] Instalando ferramentas base..."
apt install -y curl git htop mtr-tiny nmap tcpdump

echo "Concluido!"
```

Dar permissão e rodar:
```bash
chmod +x setup.sh
sudo ./setup.sh
```

---

## 3. Agendamento de Tarefas (`cron`)

Abrir a tabela de tarefas agendadas do seu usuário (ou com `sudo crontab -e` para tarefas de sistema):
```bash
crontab -e
```

Listar o que já está agendado:
```bash
crontab -l
```

Formato rápido do Cron (`minuto hora dia mes dia-da-semana comando`):
```text
# Exemplo: rodar backup todo dia as 03:00 da manha
0 3 * * * /usr/local/bin/backup-diario.sh >> /var/log/backup.log 2>&1
```

---

## Conexões
* Comandos básicos usados dentro de scripts: [Comandos Essenciais de Sistema](./comandos-essenciais-sistema.md)
* Segurança em scripts e credenciais: [Hardening e Defesa](../../Seguranca/Fundamentos-IBSEC/hardening-e-defesa.md)