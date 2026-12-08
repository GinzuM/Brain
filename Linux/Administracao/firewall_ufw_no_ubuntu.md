# Firewall UFW (Ubuntu / Debian)

O **UFW** (*Uncomplicated Firewall*) é a forma mais rápida e limpa de configurar regras de firewall local em servidores Linux sem precisar brigar direto com a sintaxe crua do `iptables`/`nftables`.

---

## 1. Configuração Inicial Segura

*(Regra de ouro: **sempre libere o SSH antes de ativar o UFW** para não derrubar o seu próprio acesso remoto!)*

Definir política padrão (nega tudo que entra, libera tudo que sai):
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Liberar SSH (ou restringir só para a sua rede/VPN):
```bash
sudo ufw allow 22/tcp
```

Liberar SSH **apenas** vindo de uma sub-rede específica (mais seguro):
```bash
sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp
```

Ativar o firewall:
```bash
sudo ufw enable
```

---

## 2. Liberar e Remover Portas

Liberar HTTP e HTTPS:
```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Ver todas as regras ativas numeradas (facilita na hora de apagar):
```bash
sudo ufw status numbered
```

Apagar uma regra pelo número exibido no comando acima:
```bash
sudo ufw delete <NUMERO>
```

Recarregar regras sem derrubar conexões:
```bash
sudo ufw reload
```

---

## Conexões
* Proteger o serviço SSH além da porta: [SSH, Chaves e Hardening](./ssh-chaves-e-hardening.md)
* Exemplo de portas UFW para controladora: [Subir a UniFi Controller](../../Redes/UniFi/subir-controller-unifi.md)