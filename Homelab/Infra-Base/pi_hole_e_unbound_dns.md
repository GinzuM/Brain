# Pi-hole + Unbound (DNS Local e Bloqueio de Anúncios)

O **Pi-hole** funciona como um servidor DNS na sua rede que bloqueia anúncios, rastreadores e telemetria para todos os dispositivos (TVs, celulares, PCs) antes mesmo de o conteúdo baixar. Junto com o **Unbound**, você passa a ter seu próprio resolvedor DNS recursivo, sem depender de Google (`8.8.8.8`) ou Cloudflare (`1.1.1.1`).

---

## 1. Antes de Subir no Ubuntu (Liberar a porta 53)

O Ubuntu vem com o `systemd-resolved` ocupando a porta `53`. Se você subir o Pi-hole sem liberar essa porta, o container vai dar erro de *port already in use*.

Desativar o stub listener do `systemd-resolved`:
```bash
sudo sed -i 's/#DNSStubListener=yes/DNSStubListener=no/' /etc/systemd/resolved.conf
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

Confirmar que nada mais está ocupando a porta 53:
```bash
sudo ss -tulpn | grep :53
```

---

## 2. Subindo Pi-hole + Unbound com Docker Compose

Crie `/opt/homelab/pihole/docker-compose.yml`:

```yaml
services:
  unbound:
    image: mvance/unbound:latest
    container_name: unbound
    restart: unless-stopped
    networks:
      dns_net:
        ipv4_address: 172.30.0.2

  pihole:
    image: pihole/pihole:latest
    container_name: pihole
    restart: unless-stopped
    depends_on:
      - unbound
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "8080:80/tcp"
    environment:
      TZ: America/Sao_Paulo
      FTLCONF_webserver_api_password: "TroqueEssaSenhaForte"
      FTLCONF_dns_upstreams: "172.30.0.2#5335"
      FTLCONF_dns_listeningMode: "all"
    volumes:
      - ./etc-pihole:/etc/pihole
    networks:
      dns_net:
        ipv4_address: 172.30.0.3

networks:
  dns_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.30.0.0/24
```

Subir a stack:
```bash
docker compose up -d
```

Acesse o painel em `http://<IP-DO-SERVIDOR>:8080/admin`.

---

## 3. Aplicando na Rede Local

* No seu servidor **DHCP** (MikroTik ou OPNsense), aponte o **DNS Server** entregue aos clientes para o IP do servidor do Pi-hole.
* **Regra de segurança obrigatória:** **NUNCA** abra a porta `53/UDP` ou `53/TCP` na WAN (internet). Um DNS aberto para a internet vira amplificador de ataque DDoS em minutos.

---

## Conexões
* Criar nomes locais bonitos (`jellyfin.casa.lan`): [Proxy Reverso NPM e SSL](./proxy-reverso-npm-e-ssl.md)
* Comandos básicos de Docker: [Docker e Docker Compose](../../Linux/Administracao/docker-e-compose.md)
* Isolamento e DNS para IoT: [Isolamento de VLAN IoT no OPNsense](../../Seguranca/OPNsense/isolamento-vlan-iot.md)