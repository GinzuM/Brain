# VLAN, MAC e Tráfego (OLT Huawei)

Mostra os endereços MAC aprendidos atrás de uma ONU específica (roteador do cliente, PPPoE, etc.):
```text
display mac-address port 0/<SLOT>/<PORTA> ont <ONT-ID>
```

Mostra os endereços MAC aprendidos dentro de um `service-port` específico (use o índice do `display service-port`):
```text
display mac-address service-port <INDEX>
```

Mostra todos os endereços MAC aprendidos em uma VLAN específica:
```text
display mac-address vlan <VLAN>
```

Lista todas as VLANs configuradas na OLT:
```text
display vlan all
```

Mostra os detalhes de uma VLAN específica (incluindo em quais portas de uplink ela está passando):
```text
display vlan <VLAN>
```

*(Dentro da interface GPON)* Mostra contadores de pacotes enviados/recebidos e erros (CRC/BIP/descartes) da ONU:
```text
display statistics ont <PORTA> <ONT-ID>
```

Mostra o tráfego em tempo real (kbps) passando em um `service-port` específico:
```text
display traffic service-port <INDEX>
```

Mostra a configuração completa em execução filtrada apenas para uma ONU específica:
```text
display current-configuration ont 0/<SLOT>/<PORTA> <ONT-ID>
```
