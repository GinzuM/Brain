# Provisionamento e Service-Port (OLT Huawei)

Lista os perfis de linha (line-profile) cadastrados na OLT:
```text
display ont-lineprofile gpon all
```

Lista os perfis de serviço (srv-profile) cadastrados na OLT:
```text
display ont-srvprofile gpon all
```

Lista os perfis de banda (DBA profile) cadastrados na OLT:
```text
display dba-profile all
```

*(Dentro da interface GPON)* Provisiona/autoriza uma nova ONU via Serial Number vinculando line-profile, srv-profile e descrição:
```text
ont add <PORTA> sn-auth <SERIAL> omci ont-lineprofile-id <ID-LINE> ont-srvprofile-id <ID-SRV> desc "<DESCRICAO>"
```

*(Dentro da interface GPON)* Configura a VLAN nativa na porta LAN 1 da ONU (usado quando a ONU trabalha em modo Bridge):
```text
ont port native-vlan <PORTA> <ONT-ID> eth 1 vlan <VLAN> priority 0
```

*(Dentro da interface GPON)* Altera a descrição (nome/contrato) de uma ONU já cadastrada:
```text
ont modify <PORTA> <ONT-ID> desc "<NOVA-DESCRICAO>"
```

*(No modo config)* Cria o `service-port` vinculando a VLAN, a porta GPON, o ONT-ID e o GEM port:
```text
service-port vlan <VLAN> gpon 0/<SLOT>/<PORTA> ont <ONT-ID> gemport <GEM> multi-service user-vlan <USER-VLAN> tag-transform translate
```

Mostra os `service-ports` criados para uma ONU específica (índice, VLANs, GEM port e status UP/DOWN):
```text
display service-port port 0/<SLOT>/<PORTA> ont <ONT-ID>
```
