# Comandos Úteis do Linux

Cola rápida e direta dos comandos que mais uso no dia a dia no Ubuntu/Debian — arquivos, busca, discos, processos, permissões e pacotes.

*(Para comandos focados em rede, veja [Diagnóstico de Rede no Linux (CLI)](../../Redes/Troubleshooting-CLI/diagnostico-rede-linux.md)).*

---

## 1. Arquivos e Pastas

Lista tudo (inclusive arquivos ocultos) com tamanho legível e permissões:
```bash
ls -lah
```

Cria pastas aninhadas de uma vez só (sem dar erro se já existir):
```bash
mkdir -p pasta/subpasta/outra
```

Copia uma pasta inteira preservando permissões e atributos:
```bash
cp -a origem/ destino/
```

Move ou renomeia arquivo/pasta:
```bash
mv antigo.txt novo.txt
```

Apaga pasta e tudo dentro dela (cuidado!):
```bash
rm -rf nome-da-pasta
```

Procura um arquivo pelo nome a partir da pasta atual:
```bash
find . -iname "*termo*"
```

---

## 2. Texto, Busca e Logs

Mostra as últimas 50 linhas de um arquivo em tempo real:
```bash
tail -n 50 -f /var/log/syslog
```

Procura uma palavra dentro de todos os arquivos de uma pasta (ignorando maiúsculas/minúsculas):
```bash
grep -rnwi "palavra" /caminho/da/pasta
```

Mostra um arquivo ignorando comentários (`#`) e linhas em branco (ótimo para ler configs longas):
```bash
grep -Ev '^\s*#|^\s*$' /etc/ssh/sshd_config
```

Conta quantas linhas tem um arquivo ou a saída de um comando:
```bash
wc -l arquivo.txt
```

---

## 3. Disco e Espaço

Ver todos os discos e partições conectados (ótimo pra achar HD/pendrive novo):
```bash
lsblk -f
```

Ver quanto espaço livre tem em cada partição (em GB/MB legível):
```bash
df -h
```

Descobrir qual pasta está comendo todo o espaço do disco (ordenado do maior pro menor):
```bash
du -h --max-depth=1 | sort -hr
```

---

## 4. Processos e Recursos

Monitor interativo de CPU, RAM e processos (mais amigável que o `top`):
```bash
htop
```

Procurar um processo específico rodando na máquina:
```bash
ps aux | grep -i nginx
```

Matar um processo travado pelo PID (tente primeiro sem `-9` pra fechar limpo):
```bash
kill <PID>
```

Forçar o encerramento imediato de um processo travado:
```bash
kill -9 <PID>
```

---

## 5. Permissões e Donos de Arquivos

Dar permissão de execução para um script:
```bash
chmod +x meu-script.sh
```

Ajustar permissão padrão segura de arquivo (dono lê/escreve, resto só lê; para pastas use `755`):
```bash
chmod 644 arquivo.txt
```

Mudar o dono e o grupo de uma pasta inteira recursivamente:
```bash
sudo chown -R usuario:grupo /caminho/da/pasta
```

---

## 6. Compactação e Transferência

Compacta uma pasta em `.tar.gz`:
```bash
tar -czvf backup.tar.gz pasta/
```

Extrai um arquivo `.tar.gz`:
```bash
tar -xzvf backup.tar.gz
```

Sincroniza arquivos entre pastas ou servidores (só copia o que mudou, com progresso):
```bash
rsync -avh --progress origem/ usuario@ip:/destino/
```

Baixa um arquivo direto pela URL:
```bash
curl -LO https://exemplo.com/arquivo.tar.gz
```

---

## 7. Pacotes (`apt` e `snap`)

Atualizar lista e instalar atualizações do sistema:
```bash
sudo apt update && sudo apt upgrade -y
```

Corrigir pacotes quebrados ou dependências pendentes:
```bash
sudo apt --fix-broken install
```

Limpar cache e pacotes órfãos que ninguém mais usa:
```bash
sudo apt autoremove --purge -y && sudo apt autoclean
```

Ver quais pacotes Snap estão instalados:
```bash
snap list
```

---

## 8. Sistema, Hardware e Usuários

Mostra há quanto tempo a máquina está ligada e a carga média (load average):
```bash
uptime
```

Mostra versão do kernel e arquitetura do sistema:
```bash
uname -a
```

Mostra qual distro e versão exata está rodando:
```bash
cat /etc/os-release
```

Mostra quem está logado na máquina agora:
```bash
w
```

Mostra os últimos comandos executados no terminal filtrando por palavra:
```bash
history | grep -i "docker"
```

---

## Conexões
* Diagnóstico de rede no terminal: [Diagnóstico de Rede no Linux (CLI)](../../Redes/Troubleshooting-CLI/diagnostico-rede-linux.md)
* Serviços e logs: [Systemd, Logs e Serviços](./systemd-logs-e-servicos.md)
* Otimização de memória: [Memória, ZRAM e OOMD](./memoria-zram-e-oomd.md)