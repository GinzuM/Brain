# OPNsense - Isolamento de VLAN IoT e Câmeras

Dispositivos IoT (lâmpadas, TVs, Alexa) e câmeras IP costumam ter firmware desatualizado e inseguro. Eles nunca devem ficar na mesma rede dos seus computadores ou servidores — se um deles for invadido, o atacante não pode conseguir pular para a sua LAN principal (movimentação lateral).

---

## 1. Criar o Alias `RFC1918`

Em vez de criar uma regra de bloqueio para cada VLAN da empresa, crie um grupo com todas as faixas de IP privado:

1. Vá em **Firewall → Aliases → `+`**.
2. **Name:** `RFC1918_Privadas`
3. **Type:** `Network(s)`
4. **Content:** adicione as três faixas:
   * `10.0.0.0/8`
   * `172.16.0.0/12`
   * `192.168.0.0/16`
5. Salve e clique em **Apply**.

---

## 2. Ordem das Regras na Interface `VLAN_IoT`

Vá em **Firewall → Rules → VLAN_IoT** e monte exatamente nesta ordem (de cima para baixo):

| Ordem | Ação | Origem (Source) | Destino (Destination) | Porta | Para que serve |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **1** | **Pass** | `VLAN_IoT net` | `VLAN_IoT address` | UDP/TCP `53`, UDP `123` | Permite que os aparelhos consultem DNS e hora (NTP) no próprio firewall. |
| **2** | **Block** | `VLAN_IoT net` | `RFC1918_Privadas` | Any | **A trava principal:** impede o IoT de enxergar qualquer outra VLAN interna e bloqueia acesso à tela web do OPNsense. |
| **3** | **Pass** | `VLAN_IoT net` | `Any` | Any (ou só `443`/`80`) | Libera saída para a internet (WAN), já que tudo que era interno foi barrado na regra 2. |

*(Dica: se for uma VLAN só de câmeras locais que gravam num NVR interno e não precisam de nuvem, **não crie a regra 3**. Elas ficam 100% isoladas da internet).*

---

## 3. Como liberar sua LAN para acessar as câmeras (mão única)

Como o OPNsense é *stateful*, você pode deixar a sua `LAN` principal iniciar conexões para a `VLAN_IoT` (para você abrir o app da câmera ou o painel dela), enquanto a `VLAN_IoT` continua impedida de iniciar conexões para a `LAN`.
* Na aba **LAN**, a regra padrão (`LAN net → Any`) já permite isso automaticamente.

---

## Conexões
* Como configurar a VLAN nos APs: [Redes, VLANs e Canais no UniFi](../../Redes/UniFi/redes-wifi-canais-unifi.md)
* Como auditar o que o IoT está acessando: [Diagnóstico na Prática com Wireshark](../../Redes/Wireshark/diagnostico-na-pratica.md)