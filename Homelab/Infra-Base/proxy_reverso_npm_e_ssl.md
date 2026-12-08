# Nginx Proxy Manager (NPM) e SSL Local

Em vez de decorar `192.168.1.50:8096`, `192.168.1.50:3001`, `192.168.1.50:8080` para cada serviço do homelab, o **Nginx Proxy Manager (NPM)** dá uma interface web simples para apontar domínios bonitos (`jellyfin.seudominio.com`, `kuma.seudominio.com`) com certificado **HTTPS (Let's Encrypt)** automático.

---

## 1. Subindo o NPM com Docker Compose

Crie `/opt/homelab/npm/docker-compose.yml`:

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "81:81"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

Subir o container:
```bash
docker compose up -d
```

* **Painel Admin:** `http://<IP-DO-SERVIDOR>:81`
* **Login inicial:** `admin@example.com` | **Senha:** `changeme` *(o sistema obriga a trocar no primeiro acesso)*.

---

## 2. Como ter HTTPS Real sem Abrir Porta no Roteador (DNS Challenge)

O melhor truque de homelab para ter cadeado verde (HTTPS válido) **100% interno**, sem expor nada para a internet:

1. Tenha um domínio barato (ex: `seudominio.com.br`) gerenciado na **Cloudflare** (plano gratuito).
2. No **Pi-hole** (em *Local DNS → DNS Records*), aponte `*.casa.seudominio.com.br` (ou cada subdomínio) para o **IP interno** do seu servidor NPM.
3. No **NPM**, vá em **SSL Certificates → Add SSL Certificate → Let's Encrypt**:
   * Coloque `*.casa.seudominio.com.br`.
   * Marque **Use a DNS Challenge**.
   * Escolha **Cloudflare** e cole um **API Token** com permissão apenas de `Zone:DNS:Edit`.
4. Pronto: você gera um certificado wildcard válido para todos os seus serviços locais sem abrir a porta 80/443 na WAN.

---

## 3. Criando um Proxy Host

1. Vá em **Hosts → Proxy Hosts → Add Proxy Host**.
2. **Domain Names:** `jellyfin.casa.seudominio.com.br`
3. **Forward Hostname / IP:** IP do servidor (ou nome do container se estiver na mesma rede Docker).
4. **Forward Port:** `8096`
5. Marque **Websockets Support** (importante para Jellyfin, Uptime Kuma, Home Assistant e Dockge).
6. Na aba **SSL**, selecione seu certificado wildcard e marque **Force SSL**.

---

## Conexões
* Entender o Nginx por baixo dos panos: [Nginx - Proxy Reverso e SSL](../../Dev/Web-e-Deploy/nginx-proxy-reverso-e-ssl.md)
* DNS local para apontar os subdomínios: [Pi-hole e Unbound DNS](./pihole-e-unbound-dns.md)