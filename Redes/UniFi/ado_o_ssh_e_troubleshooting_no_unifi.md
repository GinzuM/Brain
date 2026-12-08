# Adoção, SSH e Troubleshooting (UniFi)

O que fazer quando um AP UniFi fica *Offline*, *Adoption Failed* ou some da controladora — sem precisar sair correndo pra pegar escada.

---

## 1. Achar o IP do AP na Rede (Layer 2)

Antes de qualquer coisa, confirma se o AP tá vivo na rede e qual IP ele pegou no DHCP:

Varredura ARP na rede local filtrando equipamentos da Ubiquiti:
```bash
sudo arp-scan --localnet | grep -iE "ubiquiti|ui"
```

Se tiver LLDP ativo no Linux/switch, ver vizinhos diretos:
```bash
lldpcli show neighbors
```

*(Também dá pra olhar direto na tabela de Leases do DHCP no MikroTik/OPNsense procurando o MAC do AP).*

---

## 2. Entrar no AP via SSH

* **AP zerado de fábrica (nunca adotado):** usuário `ubnt`, senha `ubnt`.
* **AP já adotado:** a senha fica configurada na controladora em **Settings → System → Advanced → Device Authentication**.

Conectar via SSH:
```bash
ssh ubnt@<IP-DO-AP>
```

---

## 3. Comandos essenciais dentro do AP (SSH)

Ver o status completo do AP (modelo, versão, uptime e pra qual URL de controladora ele está tentando falar):
```bash
info
```

Reapontar o AP para a controladora (adoção em Layer 3 ou quando o IP do servidor mudou):
```bash
set-inform http://<IP-DA-CONTROLADORA>:8080/inform
```
*(Dica: rode o `set-inform`, clique em **Adopt** lá na controladora, e se ficar travado em "Adopting", rode o `set-inform` uma segunda vez).*

Reiniciar o AP remotamente:
```bash
reboot
```

Resetar o AP para padrão de fábrica (limpa tudo e volta pro usuário/senha `ubnt`):
```bash
set-default
```

Atualizar o firmware do AP manualmente via SSH (muito útil quando o AP é muito antigo e não consegue adotar na controladora nova):
```bash
upgrade https://dl.ui.com/unifi/firmware/LINK-DO-FIRMWARE.bin
```

---

## 4. Cores do LED (Cola rápida)
* **Branco fixo:** Zerado de fábrica, esperando adoção.
* **Azul fixo:** Adotado e funcionando normal.
* **Azul piscando:** Provisionando, atualizando ou sendo localizado (Locate).
* **Branco/Azul alternando:** Atualizando firmware (NÃO tire da tomada!).
* **Apagado:** Sem energia PoE ou LED desligado nas configurações da controladora.