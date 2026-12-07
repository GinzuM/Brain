# Sinal Óptico e Diagnóstico (OLT Huawei)

*(Dentro da interface GPON)* Mostra os parâmetros ópticos em tempo real da ONU (Rx, Tx, OLT Rx, temperatura e voltagem):
```text
display ont optical-info <PORTA> <ONT-ID>
```

> Referência rápida de sinal Rx na ONU:
> - `-15 dBm` a `-24 dBm`: Ideal
> - `-25 dBm` a `-27 dBm`: Atenção (conector, fusão ou fibra dobrada)
> - Abaixo de `-28 dBm`: Crítico (perda de pacote ou queda)

*(Dentro da interface GPON)* Lista o sinal óptico de todas as ONUs online daquela porta de uma vez (bom para saber se o problema é na porta/splitter ou só em um cliente):
```text
display ont optical-info <PORTA> all
```

*(Dentro da interface GPON)* Mostra o histórico das últimas quedas e reconexões com data, hora e motivo (`dying-gasp` = falta de energia; `LOSi/LOBi` = rompimento ou perda de sinal):
```text
display ont register-info <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Mostra fabricante (Vendor ID), modelo exato, hardware e versão de firmware da ONU:
```text
display ont version <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Verifica o estado físico das portas LAN (Ethernet) da ONU (cabo conectado `up/down`, velocidade e duplex):
```text
display ont port state <PORTA> <ONT-ID> eth-port all
```

*(Dentro da interface GPON)* Mostra as interfaces WAN configuradas quando a ONU opera em modo router (IP recebido, gateway e status):
```text
display ont wan-info <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Exibe o IP de gerência da ONU (DHCP ou estático):
```text
display ont ipconfig <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Verifica o estado físico da porta GPON na placa da OLT (laser ligado/desligado e potência do módulo SFP):
```text
display port state <PORTA>
```
