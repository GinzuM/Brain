# Jellyfin (Servidor de Mídia Self-Hosted)

O **Jellyfin** é a alternativa 100% gratuita e open-source ao Plex/Netflix para organizar seus filmes, séries e músicas no servidor local e assistir na TV, celular ou navegador — sem assinatura nem paywall para transcodificação por hardware.

---

## 1. Subindo o Jellyfin com Docker Compose

Crie `/opt/stacks/jellyfin/compose.yaml`:

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    restart: unless-stopped
    user: 1000:1000
    ports:
      - "8096:8096"
    volumes:
      - ./config:/config
      - ./cache:/cache
      - /mnt/midia/filmes:/media/filmes:ro
      - /mnt/midia/series:/media/series:ro
    # Descomente abaixo para habilitar aceleracao por GPU Intel/AMD (VA-API)
    # devices:
    #   - /dev/dri:/dev/dri
```

*(Montar as pastas de mídia com `:ro` — read-only — é uma boa prática para garantir que o Jellyfin nunca apague seus arquivos por acidente).*

Subir o container:
```bash
docker compose up -d
```

Acesse em `http://<IP-DO-SERVIDOR>:8096` para fazer o setup inicial e apontar as bibliotecas `/media/filmes` e `/media/series`.

---

## 2. Aceleração por Hardware (Transcoding sem Fritar a CPU)

Quando um celular ou TV não suporta o formato original do vídeo (ex: 4K HEVC ou legenda pesada), o Jellyfin precisa converter o vídeo em tempo real (*transcoding*). Na CPU pura isso trava tudo; na GPU integrada (Intel QuickSync / VA-API) roda liso.

1. Verifique no host Linux se o dispositivo de vídeo existe:
```bash
ls -la /dev/dri
```
2. Descomente a seção `devices: - /dev/dri:/dev/dri` no `compose.yaml`.
3. No painel do Jellyfin, vá em **Painel → Reprodução → Transcodificação** e selecione **Intel QuickSync (QSV)** ou **VAAPI**.

---

## 3. Dica de Organização de Pastas

Para o Jellyfin baixar capas, sinopses e notas automaticamente sem errar:
* **Filmes:** `/media/filmes/Nome do Filme (2024)/Nome do Filme (2024).mkv`
* **Séries:** `/media/series/Nome da Serie (2023)/Season 01/Nome da Serie S01E01.mkv`

---

## Conexões
* Publicar com HTTPS interno (`jellyfin.casa...`): [Proxy Reverso NPM e SSL](../Infra-Base/proxy-reverso-npm-e-ssl.md)
* Assistir fora de casa com segurança: [Acesso Remoto - WireGuard e Tailscale](../Infra-Base/acesso-remoto-wireguard-tailscale.md)