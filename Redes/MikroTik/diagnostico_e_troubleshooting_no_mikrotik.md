# Diagnóstico e Troubleshooting (MikroTik)

Ferramentas nativas do RouterOS para descobrir rapidamente quem está consumindo banda, se um pacote está passando ou qual equipamento está conectado na rede.

---

## 1. Torch (Ver tráfego em tempo real)

O **Torch** é o "raio-X" de banda do MikroTik. Mostra exatamente qual IP está puxando download/upload naquele segundo e em qual porta.

* **WinBox:** **Tools → Torch** → escolha a interface (ex: `ether1` ou `bridge-lan`), marque *Src. Address*, *Dst. Address*, *Protocol* e *Port* e clique em **Start**.
* **Terminal:**
```routeros
/tool torch interface=ether1 src-address=0.0.0.0/0 dst-address=0.0.0.0/0 port=any
```

---

## 2. Ping e Traceroute

Testar conectividade básica saindo de uma interface específica (útil quando você tem 2 links):
```routeros
/ping 1.1.1.1 count=5 interface=ether1
```

Rastrear o caminho até um destino para ver em qual salto o pacote morre:
```routeros
/tool traceroute 8.8.8.8
```

---

## 3. Tabela ARP e Vizinhança (Achar equipamentos na rede)

Ver todos os IPs e endereços MAC que o MikroTik está enxergando na rede local:
```routeros
/ip arp print
```

Descobrir outros MikroTiks, switches ou equipamentos com CDP/LLDP/MNDP ligados diretamente nas portas:
```routeros
/ip neighbor print
```

---

## 4. Packet Sniffer (Captura de pacotes para Wireshark)

Quando precisa provar se um pacote chegou ou saiu da interface (equivalente ao `tcpdump`):

* **WinBox:** **Tools → Packet Sniffer** → em *Settings* escolha o nome do arquivo (ex: `captura.pcap`), na aba *Filter* filtre pela interface ou IP e clique em **Start**. Depois arraste o `.pcap` da aba **Files** para abrir no Wireshark.

* **Terminal:**
```routeros
/tool sniffer set filter-interface=ether1 filter-ip-address=203.0.113.10/32 file-name=captura.pcap
/tool sniffer start
```

Para parar a captura depois de alguns segundos:
```routeros
/tool sniffer stop
```