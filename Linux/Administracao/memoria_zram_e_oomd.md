# Memória, ZRAM e `systemd-oomd`

Como monitorar, otimizar a RAM e evitar que o Ubuntu/GNOME congele completamente quando a memória enche (muito comum com navegador + IDE + VMs abertos ao mesmo tempo).

---

## 1. Checar Memória e Swap

Ver uso atual de RAM, cache e swap de forma legível:
```bash
free -h
```

Ver quais dispositivos de swap (disco ou ZRAM) estão ativos e a prioridade de cada um:
```bash
swapon --show
```

---

## 2. Swap em Disco vs. ZRAM

* **Swap tradicional (disco/SSD):** Quando a RAM acaba, joga dados pro disco. É lento e, se o sistema começar a fazer muito *thrashing*, a máquina trava inteira.
* **ZRAM:** Cria um bloco de swap **comprimido dentro da própria RAM** (usando algoritmo rápido como `zstd`). Como comprimir na CPU é muito mais rápido que gravar em disco, você ganha fôlego extra de memória sem travar o sistema.
* **`vm.swappiness=10`:** Diz pro kernel segurar o máximo possível na RAM física antes de começar a jogar coisas pro swap.

---

## 3. Script Completo de Otimização de RAM (`otimizar-ram.sh`)

Salve o conteúdo abaixo como `otimizar-ram.sh` para atualizar pacotes, limpar cache de RAM, instalar o `zram-tools`, configurar ZRAM em 25% com `zstd` e travar o `swappiness=10` de forma permanente:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Script para limpeza de pacotes, configuracao de ZRAM (25% com zstd)
# e ajuste de swappiness=10 no Ubuntu/Debian.

if [[ $EUID -ne 0 ]]; then
  echo "Erro: rode este script com sudo (ex: sudo bash otimizar-ram.sh)"
  exit 1
fi

echo "[1/6] Atualizando sistema e removendo pacotes orfaos..."
apt update -y
apt upgrade -y
apt autoremove --purge -y

echo "[2/6] Limpando cache de RAM e reiniciando swap..."
sync
sysctl -w vm.drop_caches=3 >/dev/null
swapoff -a && swapon -a

echo "[3/6] Instalando zram-tools..."
apt install -y zram-tools

echo "[4/6] Configurando /etc/default/zramswap (ALGO=zstd, PERCENT=25)..."
ZRAM_CONF="/etc/default/zramswap"
if [[ -f "$ZRAM_CONF" ]]; then
  sed -i -E 's/^#?\s*ALGO=.*/ALGO=zstd/' "$ZRAM_CONF"
  sed -i -E 's/^#?\s*PERCENT=.*/PERCENT=25/' "$ZRAM_CONF"
else
  printf "ALGO=zstd\nPERCENT=25\n" > "$ZRAM_CONF"
fi

echo "[5/6] Reiniciando servico zramswap..."
systemctl restart zramswap

echo "[6/6] Aplicando vm.swappiness=10 de forma permanente..."
sysctl -w vm.swappiness=10 >/dev/null
if grep -qE '^vm\.swappiness=' /etc/sysctl.conf; then
  sed -i -E 's/^vm\.swappiness=.*/vm.swappiness=10/' /etc/sysctl.conf
else
  echo "vm.swappiness=10" >> /etc/sysctl.conf
fi

echo ""
echo "Concluido! Estado atual da memoria e swap:"
free -h
swapon --show
```

Para dar permissão e rodar o script:
```bash
chmod +x otimizar-ram.sh
sudo ./otimizar-ram.sh
```

---

## 4. Proteção contra Travamento (`systemd-oomd`)

O **`systemd-oomd`** monitora a pressão de memória (PSI) no espaço de usuário. Antes do sistema inteiro congelar e precisar segurar o botão power, ele mata o processo/cgroup que está devorando a RAM (geralmente uma aba pesada do navegador ou build travado).

Ver se o `systemd-oomd` está ativo:
```bash
systemctl status systemd-oomd
```

Ver quais cgroups estão sendo monitorados pelo OOMD no momento:
```bash
oomctl
```

Ver a configuração atual de limites:
```bash
cat /etc/systemd/oomd.conf
```

---

## Conexões
* Investigar se o OOMD matou algum processo nos logs: [Systemd, Logs e Serviços](./systemd-logs-e-servicos.md)
* Comandos gerais do sistema: [Comandos Úteis do Linux](./comandos-uteis-linux.md)