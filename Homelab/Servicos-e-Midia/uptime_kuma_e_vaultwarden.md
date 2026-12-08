# Uptime Kuma e Vaultwarden

Dois serviços levíssimos que trazem um ganho absurdo de utilidade no homelab: monitoramento simples com alerta no Telegram e seu próprio cofre de senhas compatível com Bitwarden.

---

## 1. Uptime Kuma (Monitoramento Simples e Bonito)

O **Uptime Kuma** checa se seus sites, containers, roteadores, DNS ou portas TCP estão no ar e te avisa na hora no Telegram/Discord se algo cair (ótimo complemento leve ao Zabbix).

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - ./data:/app/data
```

Acesse em `http://<IP-DO-SERVIDOR>:3001`.

---

## 2. Vaultwarden (Cofre de Senhas Bitwarden Self-Hosted)

O **Vaultwarden** é uma implementação leve em Rust do servidor Bitwarden. Funciona com os apps oficiais do Bitwarden no celular, navegador e desktop.

**Requisito obrigatório:** O navegador **exige HTTPS** para o Vaultwarden funcionar (a Web Crypto API não roda em HTTP comum). Coloque-o atrás do [Nginx Proxy Manager](../Infra-Base/proxy-reverso-npm-e-ssl.md) com SSL válido.

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    ports:
      - "8085:80"
    environment:
      DOMAIN: "https://cofre.casa.seudominio.com.br"
      SIGNUPS_ALLOWED: "true" # Mude para "false" logo apos criar sua conta!
    volumes:
      - ./vw-data:/data
```

### Checklist de Segurança do Vaultwarden
* Crie sua conta e **mude `SIGNUPS_ALLOWED` para `"false"`** imediatamente, depois reinicie o container (`docker compose up -d`).
* Ative **2FA (Autenticador TOTP)** na sua conta.
* **Backup da pasta `./vw-data` é sagrado:** se perder esse servidor sem backup, você perde todas as suas senhas. Inclua essa pasta na sua rotina de backup criptografado (regra 3-2-1).

---

## Conexões
* HTTPS obrigatório pro Vaultwarden: [Proxy Reverso NPM e SSL](../Infra-Base/proxy-reverso-npm-e-ssl.md)
* Monitoramento avançado (SNMP/ISP): [Zabbix e Grafana](../../Monitoramento/Zabbix-e-Grafana/arquitetura-e-instalacao.md)
* Rotina de backup: [Immich e Rotina de Backup](./immich-e-rotina-de-backup.md)