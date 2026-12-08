# Immich (Google Fotos Self-Hosted) e Rotina de Backup

O **Immich** é a melhor alternativa self-hosted ao Google Fotos: tem app nativo para Android/iOS, backup automático em segundo plano, busca inteligente e linha do tempo super rápida.

---

## 1. Subindo o Immich (Jeito Oficial)

Como o Immich usa 4 containers (servidor, machine learning, Redis e PostgreSQL com `pgvecto`), o jeito mais seguro é baixar o `docker-compose.yml` e o `.env` oficiais direto do repositório deles:

```bash
mkdir -p /opt/stacks/immich && cd /opt/stacks/immich
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
```

Edite o `.env` para definir onde as fotos serão salvas e uma senha forte para o banco:
```text
UPLOAD_LOCATION=/mnt/dados/immich-library
DB_PASSWORD=TroqueEssaSenhaForteSemCaracteresEspeciais
TZ=America/Sao_Paulo
```

Subir a stack:
```bash
docker compose up -d
```

Acesse em `http://<IP-DO-SERVIDOR>:2283`.

---

## 2. Regra de Backup 3-2-1 (Não confie em um único HD)

RAID (no Proxmox/PERC) garante **disponibilidade** (o servidor não para se 1 disco queimar), mas **RAID não é backup** (se você apagar sem querer, pegar ransomware ou queimar a fonte/placa-mãe, perde tudo).

A regra **3-2-1**:
* **3** cópias dos dados importantes (o original + 2 backups).
* **2** mídias/locais diferentes (ex: servidor principal + HD externo ou outro PC/NAS).
* **1** cópia **fora de casa** (nuvem criptografada como Backblaze B2, Google Drive com `rclone crypt` ou casa de parente).

---

## 3. Backup Rápido com `rsync` (Servidor → HD Externo / NAS)

Sincronizar as pastas críticas do homelab (ex: Vaultwarden, Immich, configs do Docker) mantendo permissões:

```bash
rsync -avh --delete /opt/stacks/vaultwarden/vw-data/ /mnt/hd-backup/vaultwarden/
```

*(Sempre teste restaurar um backup pelo menos uma vez — backup que nunca foi testado é só esperança).*

---

## Conexões
* Armazenamento e RAID no servidor: [Dell PowerEdge e PERC H700](../../Linux/Proxmox-e-Servidores/dell-poweredge-perc-h700.md)
* Agendar o script de backup automático: [Bash Scripts e Automação](../../Linux/Administracao/bash-scripts-e-automacao.md)