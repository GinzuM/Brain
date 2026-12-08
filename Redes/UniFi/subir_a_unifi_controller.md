# Subir a UniFi Controller (UniFi Network Server)

Como subir a controladora da Ubiquiti num servidor Linux (Ubuntu/Debian) ou via Docker, e quais portas liberar no firewall para os APs conseguirem conversar com ela.

---

## O que é a Controller?
Os APs UniFi não têm uma interface web própria pra você entrar pelo IP deles. Tudo é gerenciado por uma controladora central (o **UniFi Network Server**), que pode rodar num Cloud Key, num PC/VM Linux, em Docker ou num servidor na nuvem.

*(Dica: depois que os APs estão configurados, a rede Wi-Fi continua funcionando mesmo se a controladora cair; você só perde o gerenciamento, os gráficos e o Captive Portal de visitantes).*

---

## Jeito mais rápido no Ubuntu/Debian (Script da comunidade)
Instalar na mão às vezes dá dor de cabeça com versão de Java e MongoDB. O jeito mais limpo e usado em produção é o script mantido pela comunidade (Glenn R.), que já resolve todas as dependências:

Atualizar o sistema e instalar o básico:
```bash
sudo apt update && sudo apt install -y ca-certificates curl
```

Baixar e rodar o instalador da última versão estável:
```bash
curl -sO https://get.glennr.nl/unifi/install/install_latest/unifi-latest.sh
sudo bash unifi-latest.sh
```

Depois de terminar, acesse pelo navegador:
```text
https://<IP-DO-SERVIDOR>:8443
```

---

## Subindo via Docker Compose (Mais fácil de fazer backup/migrar)
Se você já usa Docker no servidor, usar a imagem da `linuxserver/unifi-network-application` (com MongoDB separado) ou `jacobalberty/unifi` facilita muito a vida na hora de atualizar ou mover de máquina.

Exemplo rápido de `docker-compose.yml` (imagem all-in-one `jacobalberty/unifi`):
```yaml
services:
  unifi:
    image: jacobalberty/unifi:stable
    container_name: unifi-controller
    restart: unless-stopped
    ports:
      - "8080:8080/tcp"   # Inform (comunicacao dos APs)
      - "8443:8443/tcp"   # Interface Web (HTTPS)
      - "3478:3478/udp"   # STUN (obrigatorio pra evitar aviso de erro)
      - "10001:10001/udp" # Descoberta de APs na rede local
      - "8880:8880/tcp"   # Portal de Visitantes (HTTP)
      - "8843:8843/tcp"   # Portal de Visitantes (HTTPS)
    volumes:
      - ./unifi-data:/unifi
    environment:
      - TZ=America/Sao_Paulo
```

Subir o container:
```bash
docker compose up -d
```

---

## Portas que precisam estar abertas no Firewall (UFW / MikroTik / OPNsense)

Se a controladora estiver em outra VLAN ou na nuvem, libere essas portas:

| Porta | Protocolo | Para que serve |
| :--- | :---: | :--- |
| **`8080`** | TCP | **Inform:** é por aqui que os APs mandam status e recebem configuração. |
| **`8443`** | TCP | **Painel Web:** onde você acessa a interface da controladora. |
| **`3478`** | UDP | **STUN:** comunicação em tempo real; se fechar, aparece um alerta amarelo chato nos APs. |
| **`10001`** | UDP | **Discovery:** descoberta de APs na mesma rede (L2). |
| **`8880` / `8843`** | TCP | **Guest Portal:** só precisa se você usar tela de login/voucher para visitantes. |

Liberando rapidinho no UFW (Ubuntu):
```bash
sudo ufw allow 8080/tcp
sudo ufw allow 8443/tcp
sudo ufw allow 3478/udp
sudo ufw allow 10001/udp
```

---

## Backup e Migração
* Sempre ative o **Auto Backup** em **Settings → System → Backups** (semanal ou mensal).
* Para migrar de servidor sem ter que subir no teto pra resetar AP:
  1. Baixe o arquivo `.unf` do servidor antigo e restaure no novo.
  2. No servidor antigo, vá em **Settings → System → Advanced → Inform Host** (ou Override Inform Host) e coloque o IP/domínio do **servidor novo**. Os APs vão migrar sozinhos.