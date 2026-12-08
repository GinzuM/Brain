# Básico e Menus do RouterOS (WinBox)

Guia rápido de como se localizar na interface gráfica do MikroTik (WinBox) e os comandos essenciais de terminal para o dia a dia.

---

## Mapa dos Menus no WinBox (O que cada parte faz)

* **Interfaces:** Onde ficam todas as portas físicas (ether1, sfp1), Wi-Fi, VLANs e túneis. É aqui que você vê tráfego passando e se o cabo está conectado.
* **Bridge:** Onde você "junta" várias portas físicas para elas funcionarem como um switch (mesma rede/mesmo domínio de broadcast).
* **PPP:** Tudo que envolve discagem e túneis ponto a ponto (PPPoE Client pra receber internet de operadora, servidor L2TP/PPTP, Secrets que são os usuários de VPN).
* **IP:** O coração do roteador. Aqui dentro ficam:
  * **Addresses:** IPs configurados nas interfaces.
  * **DHCP Client:** Pega IP automático do modem/operadora (Uplink).
  * **DHCP Server:** Entrega IP pros computadores da sua rede local.
  * **DNS:** Servidores DNS (ex: `1.1.1.1`, `8.8.8.8`) e cache.
  * **Firewall:** Regras de segurança (Filter), saída pra internet (NAT) e marcação de pacotes (Mangle).
  * **Routes:** Tabela de rotas (pra onde o pacote vai; `0.0.0.0/0` é a rota padrão pra internet).
  * **Services:** Portas de acesso ao próprio MikroTik (WinBox, SSH, WebFig, API).
* **System:** Configurações do aparelho em si:
  * **Identity:** Nome do roteador (mude sempre pra não se perder com vários abertos).
  * **Users:** Onde cria e gerencia quem pode logar no MikroTik.
  * **Clock / SNTP Client:** Data, hora e fuso horário.
  * **Resources:** Uso de CPU, RAM, disco e uptime.
  * **Packages / RouterBOARD:** Atualização do RouterOS e do firmware da placa.
* **Files:** Armazenamento interno do roteador (onde ficam salvos os backups e scripts).
* **Log:** Tudo o que acontece no roteador em tempo real (login, queda de link, erro de VPN).
* **Tools:** Caixa de ferramentas de diagnóstico (Ping, Traceroute, Torch, E-mail, Netwatch).

---

## Como criar um Usuário (e desativar o `admin`)

Nunca deixe o usuário padrão `admin` ativo em produção.

**Pelo WinBox:**
1. Vá em **System → Users**.
2. Clique no botão **`+`**.
3. Preencha **Name** (ex: `ginzu`) e **Password**.
4. Em **Group**, escolha `full` (acesso total), `write` (altera quase tudo, menos usuários) ou `read` (só leitura).
5. Salve, deslogue, entre com o usuário novo para testar e depois volte em **System → Users** e desative (`X`) o `admin`.

**Pelo Terminal:**
```routeros
/user add name=ginzu group=full password="SuaSenhaForteAqui"
```

Desativar o `admin` depois de testar o novo acesso:
```routeros
/user disable admin
```

---

## Comandos básicos de CLI

Ver uso de CPU, memória, uptime e versão do RouterOS:
```routeros
/system resource print
```

Ver os últimos logs em tempo real (igual um `tail -f`):
```routeros
/log print follow
```

Mudar o nome (Identity) do MikroTik:
```routeros
/system identity set name="MK-Borda-01"
```

---

## Diferenças rápidas: RouterOS v6 vs v7

* **NTP:** Na v6 era `/system ntp client`; na v7 continua ali, mas o cliente SNTP foi unificado direto no NTP padrão (não precisa mais instalar pacote extra).
* **Rotas / BGP:** A v7 reescreveu toda a engine de roteamento (menus de BGP e OSPF mudaram bastante e ficaram mais modulares).
* **WireGuard & Containers:** Só existem nativamente a partir da v7.