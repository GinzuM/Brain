# Redes, VLANs e Planejamento Wi-Fi (UniFi)

Como configurar SSIDs, amarrar VLANs (quando o roteador é MikroTik/OPNsense) e ajustar canais/potência para o Wi-Fi não ficar lento nem caindo.

---

## 1. Criando VLANs (Quando o roteador NÃO é UniFi)
Se você usa só os APs da Ubiquiti, mas o roteador principal é um MikroTik ou OPNsense:
1. Vá em **Settings → Networks → Create New Network**.
2. Dê um nome (ex: `VLAN-Visitantes` ou `VLAN-IoT`).
3. Em **Router**, selecione **Third-party Gateway** (nas versões antigas chamava *VLAN-Only*).
4. Coloque exatamente o mesmo **VLAN ID** que você criou no MikroTik/OPNsense (ex: `50`) e salve.

*(Lembrete: a porta do switch onde o AP está ligado precisa ter a VLAN de gerência como **Untagged/Native** e as VLANs dos SSIDs como **Tagged**).*

---

## 2. Criando os SSIDs (Redes Wi-Fi)
Vá em **Settings → WiFi → Create New**:
* **Name:** Nome da rede que aparece no celular.
* **Password:** Senha forte (use **WPA2** ou **WPA2/WPA3**; evite WPA3 puro se tiver impressora ou IoT velho).
* **Network:** Escolha a rede/VLAN que você criou no passo 1.
* **Broadcasting APs:** Dá pra escolher se esse Wi-Fi sai em todos os APs ou só em um grupo (ex: só no Galpão).

### Dicas para Rede de Visitantes (Guest)
* Marque **Client Device Isolation** (impede que um celular enxergue o outro na rede).
* Crie um **WiFi Speed Limit** (Profile) em *Settings → Profiles* (ex: 15 Mbps down / 5 Mbps up) e aplique no SSID de visitantes pra ninguém derrubar o link da empresa.

---

## 3. Planejamento de Canais e Potência (O que realmente resolve lentidão)

Deixar tudo em `Auto` na Ubiquiti costuma ser receita pra dor de cabeça: o `Auto` joga a potência no talo (High) e faz os APs gritarem um por cima do outro, além de causar *sticky clients* (o celular não solta do AP longe).

### Banda 2.4 GHz (Alcance maior, menos velocidade, muita interferência)
* **Canais:** Use **SOMENTE 1, 6 ou 11**. Nunca use canais intermediários (como 3 ou 8), porque eles sobrepõem e sujam os dois lados.
* **Largura (Channel Width):** Travado em **20 MHz**. Nunca use 40 MHz em 2.4 GHz.
* **Potência (Transmit Power):** Coloque em **Low** ou **Medium**.

### Banda 5 GHz (Mais velocidade, menos alcance, mais canais limpos)
* **Largura (Channel Width):**
  * **40 MHz:** Melhor escolha para escritórios/ambientes com vários APs perto um do outro (mais estabilidade).
  * **80 MHz:** Só use se tiver poucos APs e o ambiente estiver limpo (dá mais velocidade de pico, mas ocupa muito espectro).
* **Canais:** Alterne canais diferentes entre APs vizinhos (ex: AP1 no canal 36, AP2 no 44, AP3 no 149). Evite canais DFS (52 a 144) se tiver radar/aeroporto perto e os APs ficarem derrubando o 5 GHz sozinhos.
* **Potência:** **Medium** ou **High** (sempre um degrau acima do 2.4 GHz para incentivar os celulares a preferirem o 5 GHz).

---

## 4. Recursos extras (Usar ou desligar?)
* **Fast Roaming (802.11r):** Ajuda na troca rápida entre APs (ótimo pra VoIP no Wi-Fi), mas pode dar bug com alguns aparelhos antigos. Teste antes de deixar ligado pra todo mundo.
* **Band Steering:** Prefira deixar desligado e resolver com ajuste de potência (5 GHz mais forte que 2.4 GHz).
* **Wireless Meshing (Uplink sem fio):** Se todos os seus APs estão ligados no cabo de rede, **desative o Meshing** em *Settings → System → Advanced*. Isso evita que um AP tente conectar no outro via Wi-Fi quando dá uma piscada no cabo e cause loop.