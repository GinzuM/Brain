# OLT Huawei - Comandos de ONU (GPON)

Entrar no modo privilegiado e de configuração:

```text
enable
config
```

Ver ONUs esperando provisionamento:

```text
display ont autofind all
```

Checar as ONUs em uma placa/porta específica (ex: frame 0, slot 1, porta 0):

```text
interface gpon 0/1
display ont info summary 0
display ont info 0 <ont-id>
```

Conferir sinal óptico, temperatura e firmware:

```text
display ont optical-info <porta> <ont-id>
display ont version <porta> <ont-id>
```

Referência rápida de sinal Rx:
- -15 dBm a -24 dBm: de boa
- -25 dBm a -27 dBm: já merece checar conector, fusão ou fibra dobrada
- abaixo de -28 dBm: crítico, vai cair ou perder pacote

Ver também: [[mikrotik-sfp-e-onu-stick]]
#redes #huawei #olt #gpon
