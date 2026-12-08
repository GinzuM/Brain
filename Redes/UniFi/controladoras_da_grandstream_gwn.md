# Controladoras da Grandstream (Linha GWN)

A Grandstream (série GWN76xx) tem uma vantagem bem legal sobre a Ubiquiti: você tem **3 jeitos diferentes** de gerenciar os APs, e não é obrigado a ter um servidor ligado só pra isso se a rede for pequena.

---

## Os 3 Modos de Gerenciamento

### 1. Controladora Embutida (Master / Slave) — *Sem servidor extra*
Todo AP Grandstream GWN já vem com uma controladora web embutida dentro dele.
* **Como funciona:** Você acessa o IP do primeiro AP pelo navegador, configura ele como **Master** e adota os outros APs da mesma rede como **Slaves** (suporta até ~30 a 50 APs dependendo do modelo).
* **Quando usar:** Empresas pequenas, comércios locais ou clientes onde você não quer manter VM nem depender de nuvem.
* **Atenção:** Se o AP Master queimar, você precisa promover outro AP pra Master (sempre guarde o backup da config!).

### 2. GWN.Cloud (Nuvem oficial da Grandstream) — *Grátis e sem limite*
É a controladora em nuvem oficial da Grandstream (`https://www.gwn.cloud`).
* **Como funciona:** Você cria uma conta gratuita, cria um "Site" para cada cliente e adiciona os APs digitando o **MAC Address** e a **Senha** que vem na etiqueta atrás do AP (ou escaneando o QR Code pelo app no celular).
* **Quando usar:** O melhor custo-benefício para quem gerencia vários clientes/filiais. Não precisa abrir porta no firewall do cliente (o AP conecta de dentro pra fora na nuvem).

### 3. GWN Manager (Servidor Local On-Premise)
É o software da Grandstream para você instalar no seu próprio servidor Linux (Ubuntu/CentOS), parecido com a UniFi Controller.
* **Quando usar:** Ambientes corporativos grandes (suporta até 3.000 APs) ou lugares que não podem/não querem gerenciar equipamentos pela nuvem.

---

## Subindo o GWN Manager no Ubuntu (Resumo)

1. Baixe o pacote oficial do **GWN Manager** no site da Grandstream (seção *Resources / Firmware & Tools*).
2. Extraia o arquivo `.tar.gz` no servidor Ubuntu:
```bash
tar -zxvf GWN_Manager-*.tar.gz
cd GWN_Manager-*
```

3. Rode o instalador como root:
```bash
sudo ./install
```

4. Depois de instalar, acesse pelo navegador:
```text
https://<IP-DO-SERVIDOR>:8443
```

---

## Portas do GWN Manager (Firewall)
Se for usar o GWN Manager local com APs em outras VLANs ou filiais:
* **TCP `8443`:** Interface Web de gerenciamento.
* **TCP `10014`:** Comunicação/adoção dos APs com o GWN Manager.
* **UDP `10014`:** Descoberta/status dos dispositivos.