# Gerenciamento do Homelab (Dockge e Homepage)

Depois que você passa de 5 ou 6 containers, ficar lembrando em qual pasta cada `docker-compose.yml` está e qual porta cada serviço usa cansa rápido. Essa dupla resolve a organização.

---

## 1. Dockge (Gerenciador de `docker-compose.yml`)

Diferente do Portainer (que é bem completo, mas mais pesado e esconde os arquivos dentro do banco dele), o **Dockge** é leve e trabalha direto com arquivos `compose.yaml` reais numa pasta do seu servidor. Você edita, sobe, vê logs e atualiza tudo pelo navegador.

Crie `/opt/stacks/dockge/compose.yaml`:

```yaml
services:
  dockge:
    image: louislam/dockge:1
    container_name: dockge
    restart: unless-stopped
    ports:
      - "5001:5001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/data
      - /opt/stacks:/opt/stacks
    environment:
      - DOCKGE_STACKS_DIR=/opt/stacks
```

Subir o Dockge:
```bash
mkdir -p /opt/stacks/dockge && cd /opt/stacks/dockge
docker compose up -d
```

Acesse em `http://<IP-DO-SERVIDOR>:5001` e crie sua conta de admin.

---

## 2. Homepage (Dashboard Inicial do Homelab)

O **Homepage** é uma página inicial limpa e rápida com os atalhos de todos os seus serviços + widgets em tempo real (uso de CPU/RAM do servidor, quantos anúncios o Pi-hole bloqueou, status do Jellyfin, Proxmox, etc.).

```yaml
services:
  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    restart: unless-stopped
    ports:
      - "3005:3000"
    volumes:
      - ./config:/app/config
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      PUID: 1000
      PGID: 1000
```

Os arquivos de configuração (`services.yaml`, `bookmarks.yaml`, `widgets.yaml`) ficam dentro da pasta `./config` em formato YAML bem fácil de editar.

---

## Conexões
* Comandos CLI de Docker: [Docker e Docker Compose](../../Linux/Administracao/docker-e-compose.md)
* Colocar domínios bonitos no painel: [Proxy Reverso NPM e SSL](./proxy-reverso-npm-e-ssl.md)