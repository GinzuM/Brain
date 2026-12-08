# Fundamentos de Hardening e Defesa

Resumo prático dos pilares de cibersegurança defensiva para aplicar no dia a dia de infraestrutura, redes e desenvolvimento (base de revisão para estudos IBSEC).

---

## 1. Menor Privilégio (Least Privilege)
Cada usuário, serviço ou dispositivo deve ter acesso **apenas** ao mínimo necessário para fazer o trabalho dele — nada além disso.
* Não usar conta `root`/`admin` no dia a dia.
* Não deixar usuário de banco de dados ou API com permissão de superusuário se ele só precisa ler uma tabela.
* No firewall, liberar apenas as portas específicas em vez de `Any`.

---

## 2. Redução de Superfície de Ataque
Tudo que está aberto, instalado ou rodando sem necessidade é uma porta de entrada a mais para ser explorada.
* Desativar serviços legados e em texto claro (`Telnet`, `FTP`, `HTTP` sem TLS, `SNMP v1/v2`).
* Fechar portas administrativas (`SSH`, `WinBox`, `RDP`, `WebGUI`) para a internet — acesso remoto administrativo sempre via **VPN**.
* Manter firmware (roteadores, APs, BIOS/PERC) e pacotes do SO atualizados.

---

## 3. Segmentação de Rede
Se um atacante conseguir entrar por um ponto fraco (ex: uma câmera IP ou um PC que clicou em phishing), a rede não pode ser um "salão aberto" onde tudo conversa com tudo.
* Separar por **VLANs**: Corporativa/LAN, Visitantes (com *Client Isolation*), IoT/Câmeras, Servidores e Gerência.
* Aplicar regras de firewall entre as VLANs para impedir **movimentação lateral**.

---

## 4. Defesa em Profundidade (Defense in Depth)
Nunca depender de uma única camada de proteção. Se uma falhar, a próxima segura:
* **Perímetro:** Firewall (OPNsense/FortiGate) + IPS.
* **Rede:** VLANs + Wi-Fi WPA2/WPA3 com senhas fortes.
* **Host/Endpoint:** Atualizações, firewall local (`ufw`), permissões corretas.
* **Identidade:** Senhas únicas, MFA/2FA obrigatório em contas críticas e chaves SSH.
* **Dados/Recuperação:** Backups testados e isolados (regra 3-2-1).

---

## 5. Gestão de Credenciais e Segredos
* Nunca colocar senhas, tokens ou chaves de API direto no código-fonte ou em repositórios Git (usar `.env` + `.gitignore`).
* Nunca passar senha em texto claro na linha de comando (ex: evitar `-pSenha` ou `-P Senha` que ficam salvos no `~/.bash_history`).

---

## Conexões
* Aplicando segmentação na prática: [Isolamento de VLAN IoT no OPNsense](../OPNsense/isolamento-vlan-iot.md)
* Hardening em roteadores: [Firewall e Hardening no MikroTik](../../Redes/MikroTik/firewall-hardening.md)