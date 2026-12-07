# MikroTik - SFP e ONU Stick

Em roteadores como o hEX S, módulos ONU Stick costumam encrencar na auto-negociação da porta SFP (fica sem link ou cai depois de reiniciar).

Ver leitura óptica, status e erros da porta:

```routeros
/interface ethernet monitor sfp1 once
/interface ethernet print stats where name=sfp1
```

Se ficar em `no-link` ou oscilando, tira o auto-negotiation e força 1Gbps full-duplex:

```routeros
/interface ethernet set sfp1 auto-negotiation=no speed=1Gbps full-duplex=yes
```

Se precisar acessar a gerência do stick, sobe um IP temporário na mesma faixa dele direto na `sfp1`.

Ver também: [[huawei-olt-diagnostico-onu]] [[mikrotik-vpn-l2tp-ipsec]]
#redes #mikrotik #sfp
