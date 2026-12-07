# Busca e Descoberta de ONUs (OLT Huawei)

Lista todas as ONUs ligadas na fibra que estão com sinal mas ainda não foram provisionadas:
```text
display ont autofind all
```

Busca uma ONU em toda a OLT pelo Serial Number (retorna Frame/Slot/Port, ONT-ID e status):
```text
display ont info by-sn <SERIAL>
```

Busca uma ONU pela descrição cadastrada (nome do cliente ou código):
```text
display ont info by-desc <DESCRICAO>
```

Descobre qual ONU está aprendendo um endereço MAC específico (formato `xxxx-xxxx-xxxx`):
```text
display ont info by-mac <MAC>
```

Entra na placa GPON do slot desejado para rodar comandos diretos nas portas:
```text
interface gpon 0/<SLOT>
```

*(Dentro da interface GPON)* Lista o resumo de todas as ONUs da porta (ID, status, último motivo de queda e descrição):
```text
display ont info summary <PORTA>
```

*(Dentro da interface GPON)* Mostra todas as informações detalhadas de uma ONU específica (SN, perfis, status de controle e execução):
```text
display ont info <PORTA> <ONT-ID>
```

Lista um resumo de todas as ONUs da placa/porta filtrando apenas as que estão offline (use fora ou dentro do config):
```text
display ont info 0 <SLOT> <PORTA> all | include offline
```
