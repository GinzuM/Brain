# Configuração e Troubleshooting (Grandstream GWN)

Como organizar grupos, SSIDs e VLANs na interface da Grandstream (vale tanto para o GWN.Cloud, GWN Manager quanto para a controladora embutida) e comandos rápidos de troubleshooting.

---

## 1. Estrutura da Interface (Diferença pro UniFi)
Na Grandstream, a lógica gira em torno de **Network Groups** (Grupos de Rede) ou **SSIDs**:
* **Access Points:** Onde você vê os APs online/offline, adota novos, atualiza firmware e mexe no canal/potência individual de cada um.
* **SSIDs:** Onde você cria as redes Wi-Fi, define senha, amarra a **VLAN**, liga o **Client Isolation** (pra visitantes) e configura limite de banda (*Bandwidth Rules*).
* **Captive Portal:** Tela de login, voucher ou termo de uso para visitantes (funciona super bem nativamente sem precisar de servidor externo).
* **Clients:** Lista de celulares/notebooks conectados, sinal (RSSI) e opção de bloquear algum dispositivo.

---

## 2. Configurando SSID com VLAN (Com MikroTik / OPNsense)
1. Vá no menu **SSIDs → Add**.
2. Coloque o nome da rede (**SSID**) e marque **Enable**.
3. Em **Wi-Fi Security**, escolha **WPA2** ou **WPA2/WPA3** e defina a senha.
4. Marque a opção **Enable VLAN** e digite o **VLAN ID** (ex: `50` para Visitantes ou `30` para IoT).
5. Em **Device Membership**, selecione em quais APs esse Wi-Fi vai ser transmitido e clique em **Save** (e depois em **Apply** no topo).

*(Assim como no UniFi, a porta do switch onde o AP Grandstream está ligado precisa ter a VLAN de gerência sem tag e as VLANs dos SSIDs com tag).*

---

## 3. Ajuste de Canais e Potência
As mesmas regras de ouro de RF valem aqui (vá em **Access Points → Edit → Configuration**):
* **2.4 GHz:** Canal fixo **1, 6 ou 11**, largura **20 MHz**, potência **Low** ou **Medium**.
* **5 GHz:** Largura **40 MHz** (alta densidade) ou **80 MHz** (poucos APs), potência **Medium** ou **High**, alternando canais entre APs próximos.
* **Minimum RSSI:** A Grandstream tem uma opção fácil de *Minimum RSSI* (ex: `-75 dBm` ou `-78 dBm`) que ajuda a "chutar" celulares que ficam grudados num AP longe pra eles pularem pro AP mais perto.

---

## 4. Acesso SSH e Troubleshooting

Por padrão, o usuário de acesso (Web e SSH) de um AP Grandstream zerado é `admin`, e a **senha única** vem impressa na etiqueta atrás do equipamento.

Conectar via SSH no AP:
```bash
ssh admin@<IP-DO-AP>
```

Comandos úteis dentro da CLI do AP (modo `GWN>`):

Ver status geral, IP, versão de firmware e modo (Master/Slave/Cloud):
```text
status
```

Reiniciar o AP:
```text
reboot
```

Resetar para padrão de fábrica:
```text
factory_reset
```

Apontar o AP manualmente para um GWN Manager local (quando está em outra rede/VLAN):
```text
set_gwn_manager <IP-DO-GWN-MANAGER>:10014
```

---

## 5. Dica de ouro quando o AP não sobe no GWN.Cloud
* Confira se o AP está pegando **DNS válido** e conseguindo sair pra internet (porta `443/TCP` liberada).
* Se o AP já estava configurado como **Master** local antes, às vezes é mais rápido dar um `factory_reset` (ou segurar o botão de reset por 7 segundos até o LED piscar) para ele limpar o modo Master e aceitar a adoção limpa no GWN.Cloud.