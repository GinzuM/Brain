# Manutenção e Ações em ONUs (OLT Huawei)

*(Dentro da interface GPON)* Reinicia remotamente a ONU (equivalente a tirar da tomada):
```text
ont reset <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Desativa logicamente a ONU sem apagar o cadastro (útil para testes ou isolar ONU gerando loop):
```text
ont deactivate <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Reativa uma ONU que foi desativada:
```text
ont activate <PORTA> <ONT-ID>
```

*(No modo config)* Remove um `service-port` pelo índice (obrigatório fazer antes de deletar a ONU):
```text
undo service-port <INDEX>
```

*(No modo config)* Remove todos os `service-ports` de uma ONU de uma vez só:
```text
undo service-port port 0/<SLOT>/<PORTA> ont <ONT-ID>
```

*(Dentro da interface GPON)* Apaga completamente o cadastro da ONU na OLT:
```text
ont delete <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Desliga o laser da porta GPON inteira (cuidado: derruba todos os clientes da porta; para religar use `on`):
```text
port laser-switch <PORTA> off
```
