# Acesso Remoto ao Homelab (WireGuard e Tailscale)

Nunca abra portas administrativas (Proxmox `8006`, SSH `22`, Portainer, Pi-hole) direto para a internet. O jeito certo de acessar seu homelab da rua (4G/5G ou outro Wi-Fi) é fechando uma **VPN**.

---

## Qual escolher?

* **WireGuard (`wg-easy`):** Melhor opção se você tem **IP público** (ou DDNS) e consegue abrir 1 porta UDP (`51820`) no roteador. É super rápido, leve e 100% independente de terceiros.
* **Tailscale:** Melhor opção se a sua operadora te coloca atrás de **CGNAT** (você não tem IP público válido) ou se você quer zero trabalho com firewall/DDNS. Ele cria uma malha WireGuard automática entre seus dispositivos.

---

## Opção 1: WireGuard com Interface Web (`wg-easy`)

O `wg-easy` sobe o servidor WireGuard + uma telinha web onde você cria clientes e já escaneia o **QR Code** direto no app do celular.

Crie `/opt/homelab/wireguard/docker-compose.yml`:

```yaml
services:
  wg-easy:
    image: ghcr.io/wg-easy/wg-easy:latest
    container_name: wg-easy
    restart: unless-stopped
    environment:
      - LANG=pt
      - WG_HOST=seu-ddns.duckdns.org
      - PASSWORD_HASH=$$2a$$12$$GERE_UM_HASH_BCRYPT_AQUI
      - WG_PORT=51820
      - WG_DEFAULT_DNS=192.168.1.50
    volumes:
      - ./etc-wireguard:/etc/wireguard
    ports:
      - "51820:51820/udp"
      - "51821:51821/tcp"
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    sysctls:
      - net.ipv4.ip_forward=1
      - net.ipv4.conf.all.src_valid_mark=1
```

*(Abra **apenas** a porta `51820/udp` no roteador apontando para o servidor. A porta `51821/tcp` da interface web deve ficar restrita apenas à sua rede local).*

---

## Opção 2: Tailscale no Servidor Linux (Funciona atrás de CGNAT)

Instalar no Ubuntu/Debian:
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

Subir o Tailscale anunciando a sua rede local inteira (Subnet Router — assim você acessa Proxmox, roteador e câmeras pelo IP interno de casa):
```bash
sudo tailscale up --advertise-routes=192.168.1.0/24
```

Depois, basta entrar no painel web do Tailscale (*Machines*), clicar nos 3 pontinhos do servidor e aprovar a rota (`Edit route settings`).

---

## Conexões
* Alternativa corporativa no roteador: [VPN L2TP/IPsec no MikroTik](../../Redes/MikroTik/vpn-l2tp-ipsec.md)
* Redução de superfície de ataque: [Hardening e Defesa](../../Seguranca/Fundamentos-IBSEC/hardening-e-defesa.md)