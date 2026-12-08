# Systemd, Logs e Serviços

Como gerenciar serviços (daemon) e investigar erros de boot ou falhas de aplicação no Ubuntu/Debian usando `systemctl` e `journalctl`.

---

## 1. Gerenciando Serviços (`systemctl`)

Ver o status atual de um serviço (se tá rodando, há quanto tempo e as últimas linhas de log):
```bash
systemctl status nginx
```

Iniciar, parar ou reiniciar um serviço:
```bash
sudo systemctl restart nginx
```

Fazer o serviço subir automaticamente toda vez que o servidor ligar (ou desligar com `disable`):
```bash
sudo systemctl enable nginx
```

Recarregar o `systemd` depois de criar ou editar um arquivo `.service`:
```bash
sudo systemctl daemon-reload
```

Ver rapidamente se algum serviço falhou na inicialização da máquina:
```bash
systemctl --failed
```

---

## 2. Investigando Logs (`journalctl`)

Ver apenas erros críticos (`-p 3`) do boot atual (`-b`) com explicação extra (`-x`):
```bash
journalctl -p 3 -xb
```

Acompanhar o log de um serviço específico em tempo real (igual um `tail -f`):
```bash
journalctl -u NetworkManager -f
```

Ver as últimas 100 linhas de log de um serviço específico:
```bash
journalctl -u ssh -n 100 --no-pager
```

Ver logs de um intervalo de tempo específico:
```bash
journalctl --since "1 hour ago"
```

---

## 3. Modelo Rápido de Unit Própria (`.service`)

Quando você quer que um script ou app seu (Python, Node, Java) rode em segundo plano e reinicie sozinho se cair, crie um arquivo em `/etc/systemd/system/meu-app.service`:

```ini
[Unit]
Description=Meu Servico Customizado
After=network.target

[Service]
Type=simple
User=raphael
WorkingDirectory=/opt/meu-app
ExecStart=/usr/bin/python3 /opt/meu-app/app.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Depois de salvar, recarregue e ative:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now meu-app.service
```

---

## Conexões
* Voltar ao básico: [Comandos Essenciais de Sistema](./comandos-essenciais-sistema.md)
* Proteção de memória com systemd: [Memória, ZRAM e OOMD](./memoria-zram-e-oomd.md)